---
format: 2
course: distributed-systems
order: 2
slug: rpc-and-retries
title: RPC and retries
promise: Design a remote call that can fail after it did the work, so that a retry never runs the effect twice and a late copy never undoes a newer write.
visibility: public
video: false
minutes: 50
objectives:
  - List the ways one call attempt can end, and compute how often a silent attempt hid a completed effect.
  - Distinguish at-most-once, at-least-once and effectively-once, say what a claim of "exactly once" must specify, and say what each costs.
  - Explain why an idempotent write can still go wrong when an old copy arrives late.
  - Say what a server's dedup table must record, when it must be written, how long it must live and how it can stay small.
  - Decide from where a call failed whether the client library may retry it on its own, and show what a deadline does and does not stop.
prerequisites: [api-contracts-safe-change, reliability-controls, partial-failure-and-clocks]
sources:
  - { id: BN84, title: "Birrell and Nelson, Implementing Remote Procedure Calls (ACM Transactions on Computer Systems 2(1), February 1984)", url: "https://www.cs.cornell.edu/courses/cs614/2004sp/papers/BN84.pdf", used_for: "the call guarantee; the call identifier; one table entry per caller; discarding state after an interval" }
  - { id: RFC8881, title: "RFC 8881, Network File System (NFS) Version 4 Minor Version 1 Protocol (August 2020), section 2.10.6", url: "https://www.rfc-editor.org/rfc/rfc8881", used_for: "exactly once semantics through sessions; slot table and sequence IDs; why even idempotent writes need them; persistence of the reply cache" }
  - { id: Ongaro14, title: "Ongaro, Consensus: Bridging Theory and Practice (Stanford PhD dissertation, 2014), section 6.3", url: "https://web.stanford.edu/~ouster/cgi-bin/papers/OngaroPhD.pdf", used_for: "sessions per client; deterministic expiry; concurrent requests; clients with an expired session" }
  - { id: MIT5840, title: "MIT 6.5840 (2026) Lecture 2 notes: Threads and RPC", url: "https://pdos.csail.mit.edu/6.824/notes/l-rpc.txt", used_for: "what a failure looks like to the RPC library; best-effort RPC; the Put(k,10), Put(k,20) problem; at-most-once" }
  - { id: GRPCRetry, title: "gRPC Retry Design (proposal A6, status Implemented, last updated 2024-08-23)", url: "https://github.com/grpc/proposal/blob/master/A6-client-retries.md", used_for: "four ways an RPC fails; transparent retries; retry policy parameters; hedging; retry throttling" }
  - { id: GRPCRetryGuide, title: "gRPC documentation: Retry (opened 2026-11-26)", url: "https://grpc.io/docs/guides/retry/", used_for: "retries are on by default but there is no default policy; the policy knobs" }
  - { id: GRPCStatus, title: "gRPC Core: Status codes and their use in gRPC (documentation generated 2026-10-26)", url: "https://grpc.github.io/grpc/core/md_doc_statuscodes.html", used_for: "DEADLINE_EXCEEDED may be returned after success; UNAVAILABLE and idempotency; no fixed list of retryable codes" }
  - { id: GRPCDeadlines, title: "gRPC documentation: Deadlines (last modified 2025-07-07)", url: "https://grpc.io/docs/guides/deadlines/", used_for: "deadline on the client, cancellation on the server, propagation by language, conversion to a timeout" }
  - { id: SRECascade, title: "Google SRE book, Chapter 22: Addressing Cascading Failures", url: "https://sre.google/sre-book/addressing-cascading-failures/", used_for: "deadline propagation and the scenario without it; cancelling work in the call tree" }
  - { id: HTTP9110, title: "RFC 9110, HTTP Semantics (June 2022), section 9.2.2", url: "https://www.rfc-editor.org/rfc/rfc9110", used_for: "idempotent methods; when a client may retry automatically; proxies and failed retries" }
  - { id: EndToEnd, title: "Saltzer, Reed and Clark, End-to-End Arguments in System Design (ACM Transactions on Computer Systems, 1984)", url: "https://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.pdf", used_for: "delivery acknowledgements; duplicate suppression belongs to the application" }
  - { id: Raft, title: "Ongaro and Ousterhout, In Search of an Understandable Consensus Algorithm (extended version), section 8", url: "https://raft.github.io/raft.pdf", used_for: "unique serial numbers; the state machine tracks the latest serial number and response for each client" }
checked: 2026-11-26
---

## In brief

You control a lamp in another building with a remote, and you cannot see the lamp. You press "power". Did the lamp change? You do not know. If the button toggles, pressing again might turn the lamp back off. If you have a button that says "set to ON", pressing it twice does no harm. That one is **idempotent**: doing it again leaves things as they are after doing it once.

Software calls other software the same way. The caller sends a request and waits. If no answer comes, the caller must decide whether to ask again, and the safe answer depends on the kind of button. Charging a card is worse than a toggle: a second press does not undo the first, it charges again. "Set the seat's holder to Ana" is the ON button.

A good design does four things. It gives each request a name, so the receiver can say "I already did this one". It makes the receiver remember the names and the answers, and write them down together with the work, so a crash cannot separate them. It decides how long to remember, because the memory costs space and the danger lasts only as long as a copy can still arrive. And it lets the caller retry only where a repeat cannot hurt, and gives a call a deadline so that nobody does work for a caller who has left.

Where the analogy breaks: with a remote, each press arrives quickly or not at all. On a network, a press can arrive late. Suppose you press "set to ON", then later press "set to OFF", and an old copy of the first press finally gets through. The lamp is on again, though you last said off. Being idempotent protects you from repeats. It does not protect you from old repeats arriving out of order.

## 1. A call that can fail after doing work

A remote procedure call looks like a function call and is not one. The request can be lost, the server can crash before or after doing the work, and the reply can be lost, and in four of those five cases the caller sees only silence. Birrell and Nelson's 1984 paper describes the RPC package built at Xerox PARC, and states what it guarantees: if the call returns to the user, the procedure in the server "has been invoked precisely once". Otherwise an exception is reported and the procedure "will have been invoked either once or not at all--the user is not told which" [BN84]. Every design in this lecture starts from that sentence.

The MIT distributed-systems notes describe the same thing from the library's side: it "never sees a response from the server" and does not know if the server saw the request. Maybe the server never saw it. Maybe the server executed it and crashed just before replying. Maybe it executed it, and the network died just before delivering the reply [MIT5840]. gRPC's documentation says the same of its deadline error: for operations that change state, `DEADLINE_EXCEEDED` "may be returned even if the operation has completed successfully" [GRPCStatus].

How often does silence hide finished work? I assumed, for each attempt: 5% chance the request is lost, a 1% chance the server crashes while handling it (half of those before the effect, half after), and 5% chance the reply is lost. These numbers are mine; any other rates change the proportions, not the shape. The five outcomes of one attempt:

![[diagram: 02-five-outcomes | One attempt under my assumptions: the reply arrives in 89.35% of attempts. In the other 10.65% the client sees only silence, and in 48.6% of those the work was done.]]

So when the client times out, it is close to a coin flip whether the effect happened. A client that treats a timeout as "failed" will sometimes tell users "failed" about things that worked. A client that retries blindly will sometimes do the work twice.

## 2. Three promises a call can make

The simplest scheme is "best-effort RPC" in the MIT notes: wait for a while, re-send if nothing arrives, do this a few times, then give up and return an error [MIT5840]. A caller can pick one of three behaviors:

- **At-most-once.** The work runs zero or one times. The simplest way is to send once and never retry: the MIT notes call Go's RPC package "a simple form of "at-most-once"", since it never re-sends a request and returns an error if no reply comes. The same notes point out that never retrying is too restrictive for replicated servers [MIT5840]. Birrell and Nelson's guarantee, with retransmission below the call, is at-most-once in my terms [BN84].
- **At-least-once.** Retry until a reply arrives. The work runs one or more times.
- **Effectively once.** Retry, and make the server drop repeats, so the effect runs once even if the request arrives many times. People call this "exactly-once", but it is at-least-once delivery plus a server that remembers.

I ran 200,000 simulated calls through four designs with up to 3 attempts, using the assumptions above and a server that restarts on a crash. The "ground truth" of how many times the effect ran is kept apart from what the client sees, which is what lets the simulation count the cases the client cannot. The dedup table is "recorded with the effect" in one step, as a database transaction would do; the memory variant loses the table on restart. The block is a complete program; run it as printed.

```python
import random

P_REQ_LOST, P_REPLY_LOST, P_CRASH = 0.05, 0.05, 0.01   # assumptions: per attempt, request / reply / server crash
MAX_ATTEMPTS = 3                                         # the same request id is sent on every attempt

class Server:
    def __init__(self, dedup):
        self.dedup = dedup            # None, "memory" or "durable"
        self.table = {}               # request id -> response
        self.effects = {}             # request id -> how many times the effect ran (the ground truth)

    def handle(self, rid, rnd):
        """Returns True if a reply is sent. Ground truth goes in self.effects."""
        if self.dedup and rid in self.table:
            return True                                  # duplicate: answer from the table, run nothing
        crash = rnd.random() < P_CRASH
        if crash and rnd.random() < 0.5:                 # crash before the effect: nothing happened
            self.restart()
            return False
        self.effects[rid] = self.effects.get(rid, 0) + 1 # the effect runs ...
        if self.dedup:
            self.table[rid] = "ok"                       # ... and is recorded with it (one atomic step)
        if crash:                                        # crash after the effect, before the reply
            self.restart()
            return False
        return True

    def restart(self):
        if self.dedup == "memory":
            self.table.clear()                           # an in-memory table does not survive a restart

def call(server, rid, rnd, attempts):
    for _ in range(attempts):
        if rnd.random() < P_REQ_LOST:
            continue                                     # request lost: the client times out
        if server.handle(rid, rnd) and rnd.random() >= P_REPLY_LOST:
            return True                                  # the client got a reply
    return False                                         # the client gave up: the outcome is unknown to it

def run(strategy, n=200_000, seed=11):
    attempts, dedup = strategy
    rnd, server = random.Random(seed), Server(dedup)
    told_failed_but_done = 0
    for rid in range(n):
        ok = call(server, rid, rnd, attempts)
        if not ok and server.effects.get(rid, 0) > 0:
            told_failed_but_done += 1
    counts = [sum(1 for rid in range(n) if server.effects.get(rid, 0) == k) for k in (0, 1)]
    many = sum(1 for rid in range(n) if server.effects.get(rid, 0) >= 2)
    return counts[0], counts[1], many, told_failed_but_done

strategies = {
    "send once, never retry (at-most-once)": (1, None),
    "retry, no dedup (at-least-once)":       (MAX_ATTEMPTS, None),
    "retry + dedup table in memory":         (MAX_ATTEMPTS, "memory"),
    "retry + dedup recorded with the effect": (MAX_ATTEMPTS, "durable"),
}
print(f"{'strategy':42s} {'ran 0x':>8s} {'ran 1x':>8s} {'ran 2x+':>8s} {'told failed, but it ran':>24s}   (200,000 calls, seed 11)")
for name, s in strategies.items():
    z, one, many, fb = run(s)
    print(f"{name:42s} {z:8d} {one:8d} {many:8d} {fb:24d}")

p_ok = (1 - P_REQ_LOST) * (1 - P_CRASH) * (1 - P_REPLY_LOST)
p_effect_and_timeout = (1 - P_REQ_LOST) * (P_CRASH * 0.5 + (1 - P_CRASH) * P_REPLY_LOST)
print(f"one attempt: P(timeout) = {1 - p_ok:.4f};  P(the effect happened | timeout) = {p_effect_and_timeout / (1 - p_ok):.3f}")
```

Output:

```text
strategy                                     ran 0x   ran 1x  ran 2x+  told failed, but it ran   (200,000 calls, seed 11)
send once, never retry (at-most-once)         10866   189134        0                    10291
retry, no dedup (at-least-once)                  26   189170    10804                      198
retry + dedup table in memory                    21   198948     1031                      178
retry + dedup recorded with the effect           21   199979        0                      176
one attempt: P(timeout) = 0.1065;  P(the effect happened | timeout) = 0.486
```

| Design | Work never ran | Ran once | Ran twice or more |
|---|---|---|---|
| Send once, never retry | 10,866 | 189,134 | 0 |
| Retry, no dedup | 26 | 189,170 | 10,804 |
| Retry, dedup table kept in memory | 21 | 198,948 | 1,031 |
| Retry, dedup recorded with the effect | 21 | 199,979 | 0 |

![[diagram: 02-strategies | The share of calls where the work ran twice or more, and where it never ran, for four designs. My simulation, 200,000 calls each, seed 11.]]

With a cap of three attempts, the "at-least-once" rows are at-least-once only until the cap; the MIT notes' "best-effort RPC" is this capped form. Retrying removes the lost work and adds duplicates. Dedup removes most of the duplicates. Only a dedup record that survives a crash removes all of them. The 21 calls that never ran are the ones where all three attempts failed: no design can do better than the network allows.

The last line of the output checks the arithmetic of section 1: $P(\text{timeout}) = 1 - 0.95 \times 0.99 \times 0.95 = 0.1065$, and the effect happened in $0.95 \times (0.01 \times 0.5 + 0.99 \times 0.05) = 0.0518$ of attempts, which is 48.6% of the timeouts. The no-retry design's "told failed, but it ran", 10,291 of 200,000 (5.1%), matches 0.0518 to within sampling noise. The best design still leaves 176 calls where the client was told "failed" and the effect ran. A client cannot remove that uncertainty, only reduce it: it can look the answer up later by request ID, if the server offers a lookup (section 10).

What should you make of a product's claim of "exactly once"? Read it as a statement about a boundary. The NFS version 4.1 standard requires "exactly once semantics" for requests on a session, and then says plainly that "true and complete EOS is not possible unless the server persists the reply cache in stable storage, and unless the server is somehow implemented to never require a restart" [RFC8881]. The effect runs once inside some boundary, under some assumption about the memory of the table. Ask which boundary, which key, how long, and whether it survives a crash. (The delivery guarantees of logs and queues are System Design, lecture 9; the retry policy of a web service is lecture 6.)

## 3. Idempotent is not enough

The MIT notes pose a case that looks harmless. A client runs `Put("k", 10)` and then `Put("k", 20)`, and both succeed. What will `Get("k")` return? If the first request timed out, was re-sent, and the original arrived late, the answer can be 10 [MIT5840]. `Put` is idempotent, and the answer is still wrong.

![[diagram: 02-late-copy | One run of my simulation, chosen because it shows the failure. The retry of Put(10) is acknowledged first, the client then sends Put(20), and the delayed first copy lands afterward and overwrites it.]]

A network file system standard describes the same trap. NFS 4.1 requires exactly-once handling even for idempotent writes. Its example: a client sends WRITE A and gets no reply, reconnects and re-sends A. The server executes the retry while the first A still waits in its I/O system. The client sees the reply, sends WRITE B over the same byte range, and then the original A is executed and "what has been written by B can be overwritten and thus corrupted" [RFC8881]. A repeated write has the same effect as one write. An old write that lands after a newer one does not.

I measured how often this happens, with a one-way delay that has a median of 20 ms and a heavy tail (parameter sigma), a 100 ms retry timeout, and no dedup. The client sends `Put(k, 10)`. If no reply comes within 100 ms it sends a second copy. It moves on at the first reply and sends `Put(k, 20)`. The server applies whatever arrives, in arrival order. This block is also a complete program.

```python
import math, random

TIMEOUT = 0.100                                          # the client resends after 100 ms of silence

def trial(rnd, sigma, dedup):
    """Put(k, 10) is retried; when it is acknowledged the client sends Put(k, 20). Returns the final value."""
    delay = lambda: rnd.lognormvariate(math.log(0.020), sigma)       # one-way delay, median 20 ms
    arrive = [delay()]                                   # arrival time of the first copy of Put(10)
    reply = [arrive[0] + delay()]
    if reply[0] > TIMEOUT:                               # no reply in time: the client sends a second copy
        arrive.append(TIMEOUT + delay())
        reply.append(arrive[1] + delay())
    done = min(reply)                                    # the client moves on at the first reply
    ops = [(t, 10) for t in arrive] + [(done + delay(), 20)]         # Put(20) leaves when the client is done
    value, seen10 = None, False
    for t, v in sorted(ops):                             # the server applies requests in arrival order
        if v == 10 and dedup and seen10:
            continue                                     # a copy of a request already applied: ignore it
        value, seen10 = v, seen10 or v == 10
    return value

print("tail of the delay (sigma)   final value is 10, not 20:   without dedup   with dedup by request id")
for sigma in (0.5, 1.0, 1.5):
    row = []
    for dedup in (False, True):
        rnd = random.Random(3)
        row.append(sum(trial(rnd, sigma, dedup) == 10 for _ in range(200_000)) / 200_000)
    print(f"{sigma:14.1f}{'':14s}{'':14s}{row[0] * 100:12.2f}%{row[1] * 100:20.2f}%")
```

Output:

```text
tail of the delay (sigma)   final value is 10, not 20:   without dedup   with dedup by request id
           0.5                                    0.25%                0.00%
           1.0                                    4.52%                0.00%
           1.5                                   11.00%                0.00%
```

The tail of the network delay, not the average, decides the damage: sigma 0.5 gives a wrong final value in 0.25% of runs, sigma 1.5 in 11.00%. Dedup by request ID drives the error to zero here for a reason that is easy to check: the client only sends `Put(20)` after some copy of `Put(10)` has been applied and acknowledged, so the first copy of `Put(10)` to arrive is always applied before `Put(20)`, and every later copy is ignored.

> **Common mistake.** "Our write is idempotent, so retries are safe." Idempotence covers a repeat that arrives next to the original. It does not cover an old copy that arrives after a newer operation.

A second defense does not need the table: a **conditional write**, where each write names the version it expects to replace and the server rejects a stale one. System Design, lecture 2 uses that for lost updates. Dedup answers "have I seen this request?". A version check answers "is this write still based on the current state?". The second also protects against a different client writing in between, which the first does not.

## 4. The server remembers by request ID

The fix is a **dedup table**: a record, keyed by the request ID the client generated, of the answer the server gave. When a request arrives, the server looks up its ID. If the ID is present, it returns the stored answer without running the work. The idea is old. Birrell and Nelson's call identifier "allows the callee to eliminate duplicate call packets (caused by retransmissions, for example)" and lets the caller tell that a result is not "a much delayed result of some previous call" [BN84]. The Raft paper describes the same device for replicated services: clients assign unique serial numbers to every command, and the state machine "tracks the latest serial number processed for each client, along with the associated response" and answers a repeat "without re-executing the request" [Raft].

Two rules decide whether the table works. First, the ID and the effect must be recorded together, in one atomic step. If the server runs the effect and crashes before recording the ID, the retry runs it again. If it records the ID first and crashes before the effect, the retry is answered from a record of work that never happened. System Design, lecture 2 shows how a database transaction does this. Second, the table must survive a restart. In the simulation, a table kept in memory still let 1,031 of 200,000 calls run twice, because every crash emptied it. That is about one call in 200, close to the 0.475% chance that a crash strikes after the effect and before the reply. The NFS standard draws the same line: the reply cache is bounded, so it can be persisted, and a server that persists it can give exactly-once handling for requests "sent and executed before the server restarted" [RFC8881].

## 5. Two copies at once

Dedup has one more way to fail: the two copies are in the server at the same time. If the server does "check the table, run the effect, record the ID" as three separate steps, both copies can pass the check before either records. gRPC's hedging policy sends copies on purpose. Its design document warns that hedged RPCs can run more than once on the server side, typically on different backends, so hedging is only for methods that are safe to execute more than once [GRPCRetry]. The program below enumerates every interleaving of two copies and counts the bad ones, instead of sampling.

```python
from itertools import combinations

# Two copies of one request reach the server at the same time. Each copy runs three steps:
#   check (is my id in the table?), apply (run the effect), record (put my id in the table).
def run(order, claim_first):
    table, applied = set(), 0
    pc = {0: 0, 1: 0}                       # next step of each copy
    passed = {0: False, 1: False}
    for who in order:
        step = pc[who]; pc[who] += 1
        if claim_first:                     # step 0: atomically insert my id if absent; step 1: apply only if I inserted
            if step == 0:
                passed[who] = "id" not in table
                table.add("id")
            elif step == 1 and passed[who]:
                applied += 1
        else:                               # step 0: check; step 1: apply if the check passed; step 2: record
            if step == 0:
                passed[who] = "id" not in table
            elif step == 1 and passed[who]:
                applied += 1
            elif step == 2:
                table.add("id")
    return applied

def all_orders(steps):                      # every way to interleave two copies of `steps` steps each
    n = 2 * steps
    for first in combinations(range(n), steps):
        yield [0 if i in first else 1 for i in range(n)]

for name, claim_first, steps in (("check, apply, record (not atomic)", False, 3),
                                 ("claim by atomic insert, then apply", True, 2)):
    orders = list(all_orders(steps))
    bad = sum(run(o, claim_first) >= 2 for o in orders)
    print(f"{name:38s} {len(orders):3d} interleavings, {bad:3d} apply the effect twice")
```

Output:

```text
check, apply, record (not atomic)       20 interleavings,  18 apply the effect twice
claim by atomic insert, then apply       6 interleavings,   0 apply the effect twice
```

Of the 20 ways to interleave two three-step copies, only the two fully serial ones are safe, so 18 apply the effect twice. When the first step is an atomic "insert my ID if absent", every one of the 6 interleavings is safe, because only one copy gets to insert. The remaining gap is a crash between the claim and the effect, which leaves an ID with no effect behind it. That is why System Design, lecture 2 stores a state per key (`started`, then `done`) when the effect is outside the database: a retry that finds `started` has to wait or check, not assume.

## 6. How long to remember, and how to stay small

A dedup table is state, and state needs a lifetime. Three primary sources give three answers, and together they are the practical design space.

Birrell and Nelson keep one table entry per calling "activity": the sequence number of the last call invoked. An activity has at most one outstanding call, and its sequence numbers only need to be monotonic. An idle connection costs the server one table entry, and the server "may discard its state information after an interval, when there is no longer any danger of receiving retransmitted call packets (say, after five minutes)". They rely on a unique identifier for each incarnation of the caller and each server restart, since without it duplicates could not be detected across a restart [BN84]. NFS 4.1 does the same with a **slot table**. Each session has a fixed number of slots. A request carries a slot ID and a sequence ID, and a slot holds the last sequence ID and its cached reply. If the sequence ID is one more than the slot's, the request is new and is executed. If it is equal, it is a retransmission and the cached reply is returned. If it is lower, or two or more higher, the server returns an error. The standard explains why it prefers this to a cache keyed by the RPC transaction ID: with request IDs alone "there is no bound on the number of requests that may be outstanding", so perfect handling would need every reply stored; with slots the number of outstanding requests is bounded by the table, and the sequence number tells the server when a cached reply may be deleted [RFC8881].

The Raft dissertation adds what the extended paper leaves out. The state machine keeps a **session** for each client, with its latest serial number and response. Sessions cannot be kept forever, and servers must agree on when to expire one, or their state machines would diverge: so expiry must be deterministic. One option is a bound on the number of sessions with a least-recently-used policy. Another is to expire on an agreed time source: in LogCabin, the leader puts its current time into each log entry, and the state machines use that to expire idle sessions. A client whose session expired must be told, not silently given a new one: a client registers once and receives an identifier, and a command whose session is unknown is refused with an error [Ongaro14]. For concurrent requests from one client, the session keeps a set of serial-number and response pairs, and each request carries the lowest serial number the client has not yet seen answered, so the server can discard everything below it [Ongaro14].

The block below is my implementation of the slot rule, run on the late-copy race of section 3 and then on 100,000 sequential requests. It is a separate program; it reuses the delay model of the late-copy block. The memory comparison is plain arithmetic made visible: a table keyed by request ID keeps every request until something expires it. At 5,000 charges a second and 24 hours of memory that is $5000 \times 86400 = 432$ million entries, 43.2 GB at 100 bytes an entry (my assumptions). A slot table holds one entry per slot.

```python
import math, random

class SlotTable:
    """My implementation of the sequence-ID rule of NFSv4.1 sessions (RFC 8881, section 2.10.6.1): one entry per slot, not per request."""
    def __init__(self, slots):
        self.last_seq, self.reply = [0] * slots, [None] * slots
    def handle(self, slot, seq, effect):
        if seq == self.last_seq[slot] + 1:             # a new request: run it and remember its reply
            self.last_seq[slot], self.reply[slot] = seq, effect()
            return "executed"
        if seq == self.last_seq[slot]:                 # a retransmission: answer from the cache, run nothing
            return "replayed"
        return "misordered"                            # an old copy (or a skipped one): refuse it

def final_value(rnd, sigma, policy):
    """Put(10) is retried after 100 ms; once acknowledged, the client sends Put(20). Same delays as the late-copy simulation."""
    delay = lambda: rnd.lognormvariate(math.log(0.020), sigma)
    arrive = [delay()]; reply = [arrive[0] + delay()]
    if reply[0] > 0.100:
        arrive.append(0.100 + delay()); reply.append(arrive[1] + delay())
    ops = [(t, 10, 1) for t in arrive] + [(min(reply) + delay(), 20, 2)]       # (arrival, value, sequence number)
    value, table, seen = None, SlotTable(1), set()
    for t, v, seq in sorted(ops):
        if policy == "id" and (v, seq) in seen: continue                         # a table keyed by request id
        seen.add((v, seq))
        if policy == "slot" and table.handle(0, seq, lambda: v) == "executed": value = v
        elif policy != "slot": value = v
    return value

print("final value is 10, not 20, in 200,000 runs (sigma 1.5):")
for policy in ("none", "id", "slot"):
    rnd = random.Random(3)
    wrong = sum(final_value(rnd, 1.5, policy) == 10 for _ in range(200_000))
    print(f"  {policy:5s} {wrong / 200_000 * 100:6.2f}%")

table, by_id = SlotTable(64), {}
for n in range(1, 100_001):                           # one client, 100,000 sequential requests on slot n mod 64
    slot = n % 64
    table.handle(slot, table.last_seq[slot] + 1, lambda: "ok")
    by_id[n] = "ok"
print(f"after 100,000 requests the table keyed by request id holds {len(by_id):,} entries; the slot table holds {len(table.reply)}")
```

Output:

```text
final value is 10, not 20, in 200,000 runs (sigma 1.5):
  none   11.00%
  id      0.00%
  slot    0.00%
after 100,000 requests the table keyed by request id holds 100,000 entries; the slot table holds 64
```

![[diagram: 02-slot-table | The three cases of the slot rule, and the size of a request-ID table against a slot table after 100,000 requests. The sizes are from my simulation.]]

The slot table refuses the late copy for the same reason the ID table does, and costs 64 entries instead of 100,000. The price is a rule on the client: one request in flight per slot. A client that sends `Put(20)` before `Put(10)` is acknowledged can have the two reordered by the network with no retry at all, and neither kind of table restores the order, because both requests are new. Ordered delivery needs one request in flight, or sequence numbers that the server checks. A server can keep a bound on memory, or accept more concurrency; it does not get both for free.

## 7. The client retries only where it is safe

The gRPC retry design lists four places an RPC can fail: during load balancing, after load balancing but before the request leaves the client, after the request reaches the server library but before the application sees it, and inside the application [GRPCRetry].

![[diagram: 02-failure-points | The first three failure points mean the application never ran. The fourth leaves the effect unknown.]]

In the first three cases the application never saw the request, so a retry cannot repeat an effect. gRPC retries the second and third cases automatically whatever the service owner configured, because "these request have not made it to the server application logic, and thus are always safe to retry"; the third is retried once at once and then left to the configured policy. A load-balancing failure, the first case, is not retried transparently: a dropped pick fails at once, and a transient one goes to the configured policy [GRPCRetry]. The fourth case is the one this lecture has been about. The design says that in general only status codes that "indicate the service did not process the request should be retried", with a more aggressive set allowed only when the owner knows a method is idempotent [GRPCRetry]. The retry guide adds that retries are enabled by default but there is no default policy, so without one "Only RPCs that failed due to low-level races are retried" [GRPCRetryGuide].

A status code is advice. The status-code documentation says that gRPC can generate the same code for different cases, so "there is no fixed list of status codes on which it is appropriate to retry in all applications" [GRPCStatus]. The retry design gives an example: if a delete-user call fails with `INTERNAL`, the user may already have been deleted before the failure, so a retry is only right if the method is idempotent [GRPCRetry]. `UNAVAILABLE` is described as most likely transient and fixable by retrying with a backoff, and in the same sentence the document adds that "it is not always safe to retry non-idempotent operations" [GRPCStatus]. The status code tells you what the server or library thought. It does not tell you what happened to your data.

HTTP states the same rule for methods. A method is idempotent if "the intended effect on the server of multiple identical requests with that method is the same as the effect for a single such request", and PUT, DELETE and the safe methods are. Such a request "can be repeated automatically if a communication failure occurs before the client is able to read the server's response". A client "SHOULD NOT automatically retry a request with a non-idempotent method unless it has some means to know that the request semantics are actually idempotent, regardless of the method, or some means to detect that the original request was never applied". A proxy "MUST NOT automatically retry non-idempotent requests", and a client "SHOULD NOT automatically retry a failed automatic retry" [HTTP9110]. That last sentence is the standard's rule against retrying at every layer.

A gRPC retry policy sets `maxAttempts` (values above 5 are treated as 5), an initial and maximum backoff, a multiplier and the status codes to retry. The delay before the nth retry is `min(initialBackoff * multiplier^(n-1), maxBackoff)`, multiplied by a random factor between 0.8 and 1.2. The call's deadline applies across all attempts: after it passes, the call fails "regardless of how many attempts were configured or attempted" [GRPCRetry]. The throttle works like a token bucket per server name: the count starts at `maxTokens`, each failed RPC removes 1, each success adds `tokenRatio`, and retries stop while the count is at or below half of `maxTokens` [GRPCRetry]. With the document's example values of `maxTokens` 10 and `tokenRatio` 0.1, the count falls on average whenever the failure fraction $f$ satisfies $f > 0.1(1-f)$, which is $f > 1/11 \approx 9.1\%$. That threshold is my own derivation from the document's rule, not a figure the document states. The transparent retries of the second and third failure points do not count against `maxAttempts`, and they do not count as failures for throttling, since they never reached the application [GRPCRetry]. Backoff with jitter, retry budgets, multiplication across layers and hedging for a web service are System Design, lecture 6; this lecture takes the semantics.

## 8. A real retry policy on a call that is not idempotent

Here is what the previous section means in running code. The block starts a real gRPC server on 127.0.0.1 (grpcio 1.85.4; `pip install grpcio==1.85.4`) with a `Charge` method that is not idempotent. The client channel carries a service config with a retry policy: up to 3 attempts, retry on `UNAVAILABLE`. The server is made to fail the first attempt of every request after it did the work, which is the case of a crash after the effect and before the reply. A second run adds a dedup table keyed by a `request-id` header, recorded with the effect. No protocol buffers are needed: the block uses generic handlers and bytes. The result is from my run of this block on one machine.

```python
# A real gRPC client retry policy on a call that is not idempotent. Needs grpcio: pip install grpcio==1.85.4. Server on 127.0.0.1 only.
import json, threading
from concurrent import futures
import grpc

PORT = 48640
charges = []                                       # the effect: one entry per time the server really charged
seen = {}                                          # request id -> reply, the dedup table (used in the second run)
lock = threading.Lock()
attempt_log = []

def make_servicer(dedup):
    def charge(request, context):
        rid = dict(context.invocation_metadata()).get("request-id")
        with lock:
            attempt_log.append(rid)
            if dedup and rid in seen:
                reply = seen[rid]                  # a repeat: answer from the table, run nothing
            else:
                charges.append(rid)                # the effect runs ...
                reply = b"charged"
                if dedup:
                    seen[rid] = reply              # ... and is recorded in the same step
            first_try = attempt_log.count(rid) == 1
        if first_try:
            context.abort(grpc.StatusCode.UNAVAILABLE, "crashed after the effect, before the reply")   # the reply is lost
        return reply
    return charge

def run(dedup):
    charges.clear(); seen.clear(); attempt_log.clear()
    server = grpc.server(futures.ThreadPoolExecutor(max_workers=4))
    handler = grpc.method_handlers_generic_handler("demo.Payments", {"Charge": grpc.unary_unary_rpc_method_handler(make_servicer(dedup))})
    server.add_generic_rpc_handlers((handler,))
    server.add_insecure_port(f"127.0.0.1:{PORT}")
    server.start()
    config = json.dumps({"methodConfig": [{"name": [{"service": "demo.Payments", "method": "Charge"}],
                                           "retryPolicy": {"maxAttempts": 3, "initialBackoff": "0.01s", "maxBackoff": "0.05s",
                                                           "backoffMultiplier": 2, "retryableStatusCodes": ["UNAVAILABLE"]}}]})
    with grpc.insecure_channel(f"127.0.0.1:{PORT}", options=[("grpc.service_config", config)]) as channel:
        call = channel.unary_unary("/demo.Payments/Charge")
        reply = call(b"10 dollars", metadata=(("request-id", "order-17"),), timeout=5)
    server.stop(0).wait()
    return reply, len(attempt_log), len(charges)

print(f"grpcio {grpc.__version__}; policy: maxAttempts 3, retry on UNAVAILABLE; the first attempt always fails AFTER the server did the work")
for dedup in (False, True):
    reply, attempts, effects = run(dedup)
    print(f"server dedups by request id: {dedup!s:5}  client got {reply.decode()!r}; attempts that reached the server: {attempts}; times the customer was charged: {effects}")
```

Output:

```text
grpcio 1.85.4; policy: maxAttempts 3, retry on UNAVAILABLE; the first attempt always fails AFTER the server did the work
server dedups by request id: False  client got 'charged'; attempts that reached the server: 2; times the customer was charged: 2
server dedups by request id: True   client got 'charged'; attempts that reached the server: 2; times the customer was charged: 1
```

The library did exactly what it was told: it retried an `UNAVAILABLE` and the client saw a success. The customer was charged twice. The retry policy cannot know that the first attempt had an effect. With the dedup table keyed by the same request ID on both attempts, the second attempt is answered from the table, and the customer is charged once. A retry policy is a promise about the method, and it is the service owner's to make; the ID has to be created once by the caller and sent unchanged on every attempt; in this run the library resent the same metadata on the retry, which is what let the table work.

## 9. Deadlines: they stop the waiting, not the work

A deadline is "a point in time past which a client is unwilling to wait for a response from a server" [GRPCDeadlines]. gRPC sets none by default, so a client can wait "effectively forever", and its guidance is to always set a realistic one. On the server, a deadline that passes cancels the call, with status `CANCELLED`, but the documentation adds that "the server application is responsible for stopping any activity it has spawned" and long work must check for cancellation itself [GRPCDeadlines]. So a deadline stops waiting. It does not undo work already done, which is why a call that ended in `DEADLINE_EXCEEDED` can still have changed state.

When one server calls another, the deadline should follow. The guide says that automatic propagation is supported by some implementations: enabled by default in Java and Go, to be enabled explicitly in C++. A deadline is a point in time and clocks differ between servers, so gRPC converts it to a timeout with the elapsed time already deducted [GRPCDeadlines]. This is the first lecture's rule in a product: durations travel between machines, instants do not. The Google SRE book describes what happens without propagation: if server A sets 30 seconds and spends 7, the call to B should carry 23, and the call from B to C 19; if B instead uses a hard-coded 20 seconds, C does work for a request that A has already abandoned. The same chapter says that canceling the other calls in the tree stops needless work when the request as a whole cannot succeed [SRECascade]. System Design, lecture 6 has the budget arithmetic; this section checks the behavior in a real library.

The block starts a real gRPC server with three methods, A, B and C, that call each other, and needing 0.2, 0.2 and 0.4 seconds of work. The client gives up after 0.5 seconds. It runs four versions of the chain, and for each says whether the last hop committed its effect after the client had gone. It is a result of my run with grpcio 1.85.4 and nothing more: I did not check other languages or versions.

```python
# Real gRPC: a deadline is not a rollback, and deadlines do not travel by themselves in Python. pip install grpcio==1.85.4. Server on 127.0.0.1 only.
import threading, time
from concurrent import futures
import grpc

PORT = 48641
WORK = {"A": 0.2, "B": 0.2, "C": 0.4}              # seconds of "work" each hop needs; the client's deadline is 0.5 s
effects, mode = [], {"v": None}

def hop(name, downstream=None):
    def handler(request, context):
        steps = int(WORK[name] / 0.02)
        for _ in range(steps):                     # the work, in small steps so that a server CAN notice a cancellation
            time.sleep(0.02)
            if mode["v"] == "checks" and not context.is_active():
                return b"stopped"                  # the caller is gone: stop spending resources
        if downstream:
            remaining = context.time_remaining()   # seconds until the caller's deadline
            if mode["v"] == "forwards":
                if remaining < WORK[downstream]:
                    context.abort(grpc.StatusCode.DEADLINE_EXCEEDED, f"{name}: {remaining:.2f} s left is not enough for {downstream}")
                timeout = remaining
            elif mode["v"] == "default":
                timeout = None                     # nothing set: does gRPC carry the deadline by itself?
            else:
                timeout = 5.0                      # a hard-coded timeout, as in the SRE book's scenario
            try:
                channels[downstream](request, timeout=timeout)
            except grpc.RpcError as e:
                context.abort(e.code(), e.details())   # pass the failure up with its status
        else:
            effects.append(name)                   # the last hop commits its effect
        return b"ok"
    return handler

server = grpc.server(futures.ThreadPoolExecutor(max_workers=8))
server.add_generic_rpc_handlers((grpc.method_handlers_generic_handler("demo.Chain", {
    "A": grpc.unary_unary_rpc_method_handler(hop("A", "B")), "B": grpc.unary_unary_rpc_method_handler(hop("B", "C")),
    "C": grpc.unary_unary_rpc_method_handler(hop("C"))}),))
server.add_insecure_port(f"127.0.0.1:{PORT}")
server.start()
channel = grpc.insecure_channel(f"127.0.0.1:{PORT}")
channels = {n: channel.unary_unary(f"/demo.Chain/{n}") for n in "ABC"}

print(f"grpcio {grpc.__version__}; the client waits 0.5 s; hops A -> B -> C need 0.2 + 0.2 + 0.4 s")
for v, what in (("hardcoded", "each hop calls the next with a hard-coded 5 s timeout"), ("default", "each hop calls the next with no timeout set"),
                ("forwards", "each hop forwards time_remaining() and refuses when it is not enough"),
                ("checks", "hard-coded timeouts, but each hop stops when its caller is gone")):
    mode["v"] = v; effects.clear()
    try:
        channels["A"](b"x", timeout=0.5)
        status = "OK"
    except grpc.RpcError as e:
        status = e.code().name
    time.sleep(2.0)                                # let any work that is still running finish
    print(f"{what:74s} client: {status:17s} effect committed after the client gave up: {bool(effects)}")
server.stop(0).wait()
```

Output:

```text
grpcio 1.85.4; the client waits 0.5 s; hops A -> B -> C need 0.2 + 0.2 + 0.4 s
each hop calls the next with a hard-coded 5 s timeout                      client: DEADLINE_EXCEEDED effect committed after the client gave up: True
each hop calls the next with no timeout set                                client: DEADLINE_EXCEEDED effect committed after the client gave up: True
each hop forwards time_remaining() and refuses when it is not enough       client: DEADLINE_EXCEEDED effect committed after the client gave up: False
hard-coded timeouts, but each hop stops when its caller is gone            client: DEADLINE_EXCEEDED effect committed after the client gave up: True
```

![[diagram: 02-deadline-chain | The ideal schedule of the chain: with hard-coded timeouts the last server does 0.3 seconds of work after the client left; when each hop forwards the time that remains, the second server refuses and nothing is wasted.]]

Four findings, all from this one run. The client sees `DEADLINE_EXCEEDED` every time, and in three of the four the effect was committed anyway: a deadline is not a rollback. A hop that sets no timeout does not inherit one: in this Python library the deadline did not travel by itself, as the guide says it does in Java and Go. Forwarding `context.time_remaining()` and refusing early when it is less than the work needs removed the wasted work. And checking `context.is_active()` in each hop's loop did not help here, because the callers of B and C were alive and waiting; only the first hop's caller had left. Cancellation has to be carried down the tree, as the SRE book says, by canceling the outgoing call when the incoming one is canceled. Work that is already running is the server's to stop.

## 10. Where the acknowledgment must come from, and settling an unknown outcome

You might ask why TCP's reliable delivery does not solve all this. The end-to-end paper from 1984 has the answer. A network can acknowledge that it delivered a message, but "what the application wants to know is whether or not the target host acted on the message; all manner of disaster might have struck after message delivery but before completion of the action requested by the message". The acknowledgment that is wanted "can be originated only by the target application – "I did it", or "I didn't."" [EndToEnd]. The same paper says duplicate suppression must be done by the application too, because the application's own retries "look like different messages to the communication system" [EndToEnd]. A load balancer, a proxy, a client library and the application's own code can each retry, and each layer's copy looks new to the layer below. Only the layer that knows what "the same request" means can suppress repeats: the one that issued the request ID, which must be created once by the original caller and carried unchanged through every layer. The modern versions of the ARPANET acknowledgment, "never found to be very helpful to applications", are the TCP acknowledgment, which says the kernel has the bytes, and the broker's acknowledgment, which says the queue has the message. Neither says the work was done.

The at-most-once design also rests on an assumption below it. The MIT notes say Go's RPC "never re-sends a request", "So server won't see duplicate requests" [MIT5840]. But the end-to-end paper points out that some networks deliver a message twice because of timeout-triggered retries inside the network [EndToEnd], and the Raft paper's failure model includes duplication [Raft]. Whether your transport hides duplicates inside one connection, and what happens when a client reconnects and sends again, are facts to check in its documentation; I did not verify them for any transport here. If a duplicate can reach the server, the dedup table is needed even when the caller never retries.

When the final attempt fails, the client holds an unknown. Two exits exist. It can retry with the same ID, relying on the dedup table. Or it can ask: a read by request ID that returns "done with this answer", "not done" or "in progress". The second has a trap: "not done" can mean "not yet", because the original request may still be queued at the server and will run later, and the client that moved on is back to the late-copy problem. A defense that follows from the sources, though it is my inference and not a quotation, is to make "not done" final by an expiry: the server refuses to start work on a request whose deadline has passed, as gRPC cancels it, so that once the deadline has passed with some margin for clock error, "not done" is permanent. The margin is where the first lecture's clock error comes back. And the table itself needs an answer for "unknown": the Raft dissertation's rule, an explicit error for an unknown session rather than a silent new one, keeps an expired client from running a command twice [Ongaro14].

## Worked example

A payment service makes 200,000 charge calls over a network with the assumptions in section 1: 5% request loss, 5% reply loss, 1% server crash, up to 3 attempts per call, one request ID per call. Results from the simulation in section 2:

1. With no retry, 10,866 charges (5.4%) never happen and 10,291 callers are told "failed" for charges that did happen. Single attempt: the client sees silence in 10.65% of attempts, and the work was done in 48.6% of those.
2. With retries and no dedup, 10,804 customers (5.4%) are charged twice or more.
3. With a dedup table in memory, 1,031 are charged twice (0.52%).
4. With the dedup record written together with the charge, 0 are charged twice, and 21 charges never ran because all three attempts failed. 176 callers were told "failed" about a charge that did happen.
5. The same call through a real gRPC channel with a retry policy of 3 attempts on `UNAVAILABLE`: 2 attempts reached the server, and the customer was charged 2 times without a dedup table and once with one.
6. Memory for the table: a request-ID table after 100,000 requests holds 100,000 entries; a 64-slot table holds 64.

Lesson: retries without memory trade lost work for double work. A durable dedup record turns the double work into zero, a bounded table keeps the memory small, and the client still has to treat a final failure as "unknown".

## Limits and open questions

**Established by the sources:** the failure cases of an RPC and Birrell and Nelson's guarantee; best-effort and at-most-once as described in the MIT notes; that `DEADLINE_EXCEEDED` can follow success; gRPC's transparent retry rules, the policy parameters and the throttle's token rule; the slot table and its persistence rule in the NFS 4.1 standard; Raft's sessions and their deterministic expiry in the dissertation; the end-to-end argument; the HTTP rules for retrying.

**Mine:** every probability and count in the simulations (5% loss each way, 1% crashes, 20 ms median delay, 100 ms timeout, 64 slots) and the results computed from them; the 9.1% threshold; the slot-table implementation; the expiry-based way to make "not done" final; the findings from my gRPC runs, which are one library version on one machine (grpcio 1.85.4, Python 3.12.10, Windows). I did not check other languages, and the gRPC guide itself says that propagation differs by language.

**Open and contested.** How long to keep a dedup table in a given system. The sources agree on the rule (as long as a copy can still arrive) and give three different mechanisms: five minutes in 1984, a bounded slot table, deterministic session expiry. The number that matters, how long a delayed copy can live in your network, is the one most systems do not measure. Whether a client should retry or query after a final timeout depends on whether the server offers a lookup. What a vendor means by "exactly once" is a claim to read, not a property to assume: the standards quoted here say that true exactly-once handling needs a persistent table and a server that never needs to restart. I did not open the claims of any specific log or queue product in this lecture; System Design, lecture 9 does for one.

## In practice

**Decisions this informs.**

- Which methods are safe to retry: write that down per method. Idempotent by construction (`PUT` with a client-chosen ID), idempotent with a key, or not retried at all.
- Where the request ID is created, and that it is created once: at the original caller, before the first attempt, and sent unchanged by every layer that retries.
- The server's table: keyed by ID, written in the same transaction as the effect, durable, with a stored response, with a lifetime longer than the longest retry window plus the longest delayed copy, and a documented answer for "unknown or expired".
- One deadline per call, forwarded as the time remaining, with cancellation carried down.

**In a code review, look for:** a retry policy on a method that is not idempotent; a retry at more than one layer; a request ID generated inside the retry loop; a dedup record written before or after the effect in a separate step; an in-memory table on a service that restarts; a hard-coded timeout in a handler that calls another service; a handler that ignores cancellation; a `DEADLINE_EXCEEDED` treated as "did not happen".

**Metrics:** the rate of replayed answers (requests answered from the table) and of duplicate effects found by a reconciliation job; requests refused as "in progress" or "unknown session"; the share of calls that end `DEADLINE_EXCEEDED` where the effect committed anyway (audit by ID); work done after the caller left (server time spent on cancelled calls).

**A configuration to read before you turn it on** (the shape from the gRPC retry guide; the values are examples):

```json
{"methodConfig": [{"name": [{"service": "demo.Payments", "method": "Charge"}],
  "retryPolicy": {"maxAttempts": 3, "initialBackoff": "0.1s", "maxBackoff": "1s",
                  "backoffMultiplier": 2, "retryableStatusCodes": ["UNAVAILABLE"]}}]}
```

Ask of it: is `Charge` idempotent, or does the server dedup by an ID? If neither, this configuration charges customers twice, as the run in section 8 shows.

**Common mistakes.** Putting the dedup check and the effect in two transactions. Generating a new ID for each retry. Treating a status code as proof of what happened to the data. Retrying at the load balancer, the client library and the application. Sizing the table by the typical case instead of the worst delay.

## Explain it back

<details><summary>Prompt: Explain to a colleague why a timeout leaves the outcome of a call unknown, and what at-most-once, at-least-once and "exactly-once" each mean.</summary>

A good explanation covers:
- Five outcomes of one attempt; silence in four of them; in the lecture's model the work was done in 48.6% of silent attempts.
- Birrell and Nelson's guarantee: if the call returns, the procedure ran precisely once; otherwise once or not at all, and the user is not told which.
- At-most-once (send once), at-least-once (retry), effectively once (retry plus a server that remembers); the table of 200,000 calls.
- What a claim of exactly once must say: the boundary, the key, the lifetime, and whether the table survives a crash (the NFS standard's own caveat).
</details>

<details><summary>Prompt: Design the server side of a charge endpoint that clients retry. What goes in the dedup table, when is it written, how long does it live?</summary>

A good explanation covers:
- Key: an ID created once by the original caller; stored with the response.
- One atomic step for the effect and the record; why two steps lose either way; claim-first with an atomic insert for concurrent copies (18 of 20 interleavings bad against 0 of 6).
- Durability: the in-memory table let 1,031 of 200,000 run twice.
- Lifetime: as long as a copy can still arrive (five minutes in Birrell and Nelson), and what an expired or unknown ID gets (an error, not a silent new run).
- Size: a slot table or per-client sessions instead of one entry per request.
</details>

<details><summary>Prompt: A deadline passes on a call. What has stopped, what has not, and how do you propagate it?</summary>

A good explanation covers:
- The client stops waiting and sees `DEADLINE_EXCEEDED`; the server's call is canceled, but work already running continues unless the server checks; the effect may be committed.
- Propagate the time remaining, not the instant (clocks differ); automatic in some languages, explicit in others; refuse early when the remaining time is less than the work needs.
- The run: with hard-coded timeouts the last server did 0.3 s of wasted work; with forwarding, none; checking cancellation only at the hop whose caller left is not enough.
- Cancel the outgoing calls when the incoming call is canceled.
</details>

<details><summary>Prompt: `Put` is idempotent. Show how a retry still leaves the old value, and give two defenses.</summary>

A good explanation covers:
- The timeline: Put(10) delayed, retry acknowledged, Put(20) sent, the first copy lands last.
- Idempotence covers a repeat next to the original, not an old copy after a newer operation; the NFS WRITE A and WRITE B example.
- Defense one: the server ignores a request ID it already applied (0.00% against 11.00% at sigma 1.5).
- Defense two: a conditional write that names the version it replaces.
- The limit: with several requests in flight, neither table orders them; one in flight per slot, or a checked sequence number.
</details>

## Interview questions

<details><summary>Question: A POST to a payment service times out. What might have happened, and how do you retry safely?</summary>

Model answer. Three things: the request never arrived, it arrived and the charge happened but the reply was lost, or it is still running. The client cannot tell. In the lecture's model the work was done in about half of the silent attempts. So I do not retry a bare POST. I send an idempotency key created once before the first attempt, the server records the key and the result in the same transaction as the charge, and a retry with the same key returns the stored answer. If the last attempt fails, I report "outcome unknown" and look it up by key. RFC 9110 says the same: a client should not automatically retry a non-idempotent method unless it knows the request is idempotent or can detect that the original was never applied.

Weak answer: "Retry three times with backoff." Backoff is about load. It does nothing about a charge that already happened; the lecture's simulation without dedup charged 10,804 of 200,000 customers twice.

Follow-up: What if the key is stored but the server crashes before the charge? Then the retry is answered from a record of work that never happened, which is why the record and the effect must be one atomic step, or the record must carry a state (`started`, then `done`).
</details>

<details><summary>Question: Explain at-most-once, at-least-once and exactly-once. What does a vendor mean by "exactly once"?</summary>

Model answer. At-most-once: send once, never retry; the work runs zero or one times (Birrell and Nelson's guarantee: if the call returns it ran once, otherwise once or not at all). At-least-once: retry until a reply; the work runs one or more times. Exactly-once is not a delivery property; it is at-least-once delivery plus a server that remembers request IDs so the effect runs once. A claim is a claim about a boundary: the NFS 4.1 standard requires exactly-once handling per session and states that true and complete exactly-once is not possible unless the reply cache is persisted and the server never needs to restart. So I ask which boundary, which key, how long it is kept, and whether it survives a crash. An in-memory table in my simulation let 1,031 of 200,000 run twice.

Weak answer: "Exactly-once means the network delivers each message once." No network can promise that when a request or reply can be lost.

Follow-up: Does exactly-once cover a side effect outside the system, like an email? Only if that effect can be made idempotent or recorded with the ID; otherwise the claim stops at the boundary.
</details>

<details><summary>Question: Your `Put` is idempotent. Can retries still produce a wrong result?</summary>

Model answer. Yes: an old copy of a retried request can arrive after a newer request. The client sends Put(10), times out and retries, is acknowledged, sends Put(20), and the delayed first copy lands afterward and sets 10. Idempotence only makes a repeat harmless when it arrives next to the original. In the simulation, with a heavy-tailed delay (sigma 1.5) the final value was wrong in 11.00% of runs. The NFS standard gives the same example with WRITE A and WRITE B and requires exactly-once handling even for idempotent writes. Defenses: the server ignores a request ID it already applied (0.00%), or a conditional write naming the version it replaces.

Weak answer: "Idempotent means safe to retry." It is safe against repeats, not against reordering.

Follow-up: Does dedup by ID fix a client that pipelines writes? No: with Put(20) sent before Put(10) is acknowledged, both are new and the network can reorder them. You need one request in flight, or a sequence number the server checks.
</details>

<details><summary>Question: How long must a server remember request IDs, and how can the table stay small?</summary>

Model answer. As long as a copy of a request can still arrive: the longest retry window plus the longest time a delayed copy can live in the network. A table with one entry per request grows without bound; at 5,000 requests a second and 24 hours that is 432 million entries, 43.2 GB at 100 bytes each. Real designs bound it. Birrell and Nelson keep one entry per caller, with at most one outstanding call, and discard idle state after about five minutes. NFS 4.1 uses a slot table with a sequence ID per slot: new request, retransmission, or old copy, and the number of outstanding requests is bounded by the table. Raft sessions per client expire deterministically (an LRU bound, or a leader time written into the log), and a command from an unknown session gets an error.

Weak answer: "Keep them for 24 hours" or "forever". It is a guess, and "forever" has a cost; neither ties the lifetime to the longest delayed copy.

Follow-up: Why must session expiry be deterministic in a replicated service? If replicas expire a session at different moments, one re-applies duplicates that another filters out, and their states diverge.
</details>

<details><summary>Question: A client's deadline passes while a server is working. What happens, and how should a deadline travel through three services?</summary>

Model answer. The client stops waiting and gets `DEADLINE_EXCEEDED`. The server's call is canceled, but gRPC leaves the work it has started to the application, so a handler that does not check keeps running and may commit its effect: in my run of the real library the last of three hops committed after the client had gone in three of four variants. The deadline should be forwarded as the time remaining (an absolute instant does not survive clock differences), each hop should refuse early when what remains is less than it needs, and canceling an incoming call should cancel the outgoing ones. In Java and Go propagation is automatic; in C++ explicit; in my Python run it did not happen by itself.

Weak answer: "Set a long timeout everywhere." A hard-coded timeout lets the last service work for a request that was abandoned, and a call with no deadline can wait effectively forever.

Follow-up: Does `DEADLINE_EXCEEDED` mean the work did not happen? No; the status documentation says it may be returned even if the operation completed.
</details>

<details><summary>Question: You turn on a gRPC retry policy for `UNAVAILABLE` on every method. What do you check first?</summary>

Model answer. Whether each method is idempotent or the server dedups by an ID. In my run, a retry on `UNAVAILABLE` after a server that had already done the work charged the customer twice, and with a dedup table once. The library only retries on its own when the request never reached the application (the transparent retries); everything else goes to the policy, which only the service owner can set safely. Then: one deadline across the attempts, `maxAttempts` (at most 5), backoff with jitter, the throttle, and retry at one layer only. HTTP says a client should not automatically retry a failed automatic retry, and a proxy must not retry non-idempotent requests.

Weak answer: "gRPC retries are safe because it only retries failures." A failure after the effect is still a failure, and the library cannot see the effect.

Follow-up: Which failures does gRPC retry with no policy at all? Those it knows never reached the server application: a request that never left the client, or one refused before the application saw it (the second and third failure points), the latter once.
</details>

## Check yourself

<details><summary>Under the assumptions in this lecture, a client times out. How likely is it that the work was done, and why?</summary>About 48.6%. The client is silent when the request is lost (work not done), the server crashes before the effect (not done), the server crashes after the effect (done) or the reply is lost (done). The done cases make up about half of the silent attempts. A timeout is therefore not evidence of failure.</details>

<details><summary>What does "exactly-once" really mean in these designs?</summary>It is the effect that runs once, not the message that arrives once. The client may send the request many times (at-least-once delivery), and the server drops the repeats by remembering request IDs. The guarantee ends where the server's memory ends: a table that does not survive a crash lets duplicates back in.</details>

<details><summary>`Put("k", 10)` is idempotent. How can retrying it still leave k at 10 after `Put("k", 20)`?</summary>The first request was delayed. The client re-sent it, got an answer, and sent Put(20). The original then arrived after Put(20) and overwrote it. Idempotence only makes repeats harmless when they arrive together. A server that remembers the request ID and ignores the late copy prevents it.</details>

<details><summary>Why must the dedup record and the effect be written in one atomic step?</summary>If the effect runs first and the server crashes before the record exists, the retry runs the effect again. If the record is written first and the server crashes before the effect, the retry is answered as done, and the work is lost. One atomic step leaves only two states: both happened, or neither did.</details>

<details><summary>gRPC retries some failures automatically and not others. Which, and why?</summary>It retries on its own when the request never reached the server application: a request that never left the client, or a request refused before the application saw it (retried once at once, then by the policy). No effect can have happened, so a retry is safe. A load-balancing failure is not retried on its own: depending on its cause, it fails at once or goes to the configured policy. When the application saw the request and failed, the effect is unknown, and only the service owner's retry policy, based on whether the method is idempotent, can decide.</details>

## References
