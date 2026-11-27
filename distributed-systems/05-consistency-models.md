---
format: 2
course: distributed-systems
order: 5
slug: consistency-models
title: Consistency models
promise: Say what a reader may see under linearizable, sequential, session and eventual consistency, check a history against each by hand and by code, say exactly what the CAP theorem rules out, and choose the cheapest read policy that keeps a client's promises.
visibility: public
video: false
minutes: 55
objectives:
  - State what linearizability, sequential consistency, causal consistency, read-your-writes, monotonic reads and eventual consistency each promise.
  - Classify a short history of reads and writes against those models, by hand and with a checker, and explain why linearizability is local and sequential consistency is not.
  - Say what the CAP theorem states and what it does not, and what PACELC adds.
  - Choose among read policies by their stale reads, session violations and load on the leader.
  - Show with a counter why last-write-wins converges but loses updates, and what a merge-based design does instead.
prerequisites: [partitioning-replication-consistency, replication-and-state-machines, consensus-and-raft]
sources:
  - { id: JepsenModels, title: "Jepsen, Consistency models (jepsen.io/consistency): Linearizability, Sequential Consistency, Causal Consistency, Read Your Writes, Monotonic Reads; read 2026-11-25", url: "https://jepsen.io/consistency/models", used_for: "plain definitions; which models can stay available during a partition" }
  - { id: Viotti, title: "Viotti and Vukolic, Consistency in Non-Transactional Distributed Storage Systems (arXiv 1512.00168v4, 2016)", url: "https://arxiv.org/abs/1512.00168", used_for: "the formal decomposition of the models; the scale of the zoo of definitions" }
  - { id: HerlihyWing, title: "Herlihy and Wing, Linearizability: A Correctness Condition for Concurrent Objects (ACM TOPLAS 12(3), July 1990)", url: "https://cs.brown.edu/~mph/HerlihyW90/p463-herlihy.pdf", used_for: "the definition; linearizability is local and nonblocking; sequential consistency is not local" }
  - { id: Lamport79, title: "Lamport, How to Make a Multiprocessor Computer That Correctly Executes Multiprocess Programs (IEEE Transactions on Computers, 1979)", url: "https://lamport.azurewebsites.net/pubs/multi.pdf", used_for: "the definition of sequential consistency" }
  - { id: GL12, title: "Gilbert and Lynch, Perspectives on the CAP Theorem (author copy; the 2012 article in IEEE Computer)", url: "https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer2.pdf", used_for: "the statement of the CAP theorem, its three terms and the proof sketch" }
  - { id: GL02, title: "Gilbert and Lynch, Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services (SIGACT News, 2002; author copy)", url: "https://www.comp.nus.edu.sg/~gilbert/pubs/BrewersConjecture-SigAct.pdf", used_for: "the original statement; availability means every request received by a non-failing node gets a response" }
  - { id: Abadi, title: "Abadi, Consistency Tradeoffs in Modern Distributed Database System Design (IEEE Computer, February 2012)", url: "https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf", used_for: "PACELC; a quorum protocol alone is not enough for the consistency of Gilbert and Lynch" }
  - { id: Vogels, title: "Vogels, Eventually Consistent - Revisited (All Things Distributed, 2008-12-23)", url: "https://www.allthingsdistributed.com/2008/12/eventually_consistent.html", used_for: "eventual consistency, session guarantees, the inconsistency window" }
  - { id: CRDT, title: "Preguica, Baquero and Shapiro, Conflict-free Replicated Data Types (arXiv 1805.06358v1, 2018)", url: "https://arxiv.org/abs/1805.06358", used_for: "definition of a CRDT; counters converge because increments commute" }
  - { id: DynamoDBReads, title: "Amazon DynamoDB Developer Guide, DynamoDB read consistency (read 2026-11-25)", url: "https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html", used_for: "eventually consistent default, strongly consistent reads, global secondary indexes, global table modes" }
  - { id: EtcdAPI, title: "etcd v3.7 documentation, KV API guarantees (opened 2026-11-26)", url: "https://etcd.io/docs/v3.7/learning/api_guarantees/", used_for: "strict serializability for the KV API; linearizable by default; serializable reads may be stale" }
  - { id: Spanner, title: "Corbett et al., Spanner: Google's Globally Distributed Database (OSDI 2012)", url: "https://research.google.com/archive/spanner-osdi2012.pdf", used_for: "external consistency, which the paper calls equivalent to linearizability" }
  - { id: Raft, title: "Ongaro and Ousterhout, In Search of an Understandable Consensus Algorithm (extended version), section 8", url: "https://raft.github.io/raft.pdf", used_for: "linearizable reads through the leader" }
checked: 2026-11-26
---

## In brief

A big station has three departure boards, in the hall, on the platform and at the café. One office sends them every change, one change at a time, in the same order. But each board receives the messages a little later or earlier than the others.

You can ask different things of those boards. The strictest: whichever board you look at shows the latest change, as if there were only one board. That needs the boards to check with each other before they show anything, and a board cut off from the others must stay blank rather than show something old. A weaker promise: the boards may lag, but they all go through the same changes in the same order. A weaker still: whichever board you look at, you never see the time go backwards. And the weakest: if the office stops sending changes, the boards will eventually agree.

None of these is the right one in general. Stricter promises cost waiting and availability; looser ones cost surprises. A passenger glancing at a board wants speed and can live with a few seconds of lag. A conductor checking whether a platform changed a moment ago cannot. Choosing a consistency model is choosing which of the promises each reader needs, and paying only for those.

Where the analogy breaks: station passengers only read. In a computer system the same person often writes and then reads, and expects to see what they just wrote. That promise, "read your own writes", costs something different from "all boards identical", and it is the one users notice first. And a station has a way out of a cut-off board that a database does not: the board can show a sign saying "no information". A database that must answer cannot, and that is the whole content of the CAP theorem.

## 1. A history, and what a model allows

When data is copied, a read may return an older value than the latest write. A **consistency model** says exactly which values a read is allowed to return. In Jepsen's words, "a consistency model is a set of histories", used "to define which histories are “good”, or “legal” in a system" [JepsenModels]. A **history** is a record of operations, each with the time it started, the time it finished, which client issued it and what it returned. A model is a rule that accepts some histories and rejects others. The question "is this system consistent?" has no answer until you say which model; the same system can pass one and fail another.

The strongest models make the copies behave like one: linearizable reads always see the latest completed write, at the cost of waiting for a leader or a quorum. Weaker models let readers see stale data but keep promises that users notice: you see your own writes, your reads never go backwards. The weakest, eventual consistency, promises only that copies converge if writes stop.

## 2. The models

The definitions below are from Jepsen's reference guide and its sources, which I read on 2026-11-25 [JepsenModels].

**Linearizability.** Every operation "appears to take place atomically, in some order, consistent with the real-time ordering of those operations: e.g., if operation A completes before operation B begins, then B should logically take effect after A." Herlihy and Wing defined it in 1990 [HerlihyWing]. It cannot be "totally or sticky available": in a partition, some or all nodes will be unable to make progress. Spanner's paper calls its guarantee external consistency, "or equivalently, linearizability": if one transaction commits before another starts, its commit timestamp is smaller [Spanner]. That is the TrueTime and commit wait of Lecture 1, section 11.

**Sequential consistency.** Lamport's 1979 definition: "the result of any execution is the same as if the operations of all the processors were executed in some sequential order, and the operations of each individual processor appear in this sequence in the order specified by its program" [Lamport79]. It drops the real-time requirement. A process "may read arbitrarily stale state", but once it has observed another process's operation "it can never observe a state prior to" it [JepsenModels].

**Causal consistency.** Operations that are causally related "should appear in the same order on all processes", though processes may disagree about the order of unrelated ones. Jepsen's example is a chat: nobody ever sees the answers "yes" or "no" before the question "lunch?", but two people may see the two answers in different orders [JepsenModels]. It is sticky available: clients that keep talking to the same server can make progress during a partition.

**Session guarantees.** Promises made to one client. *Read your writes*: after a client writes, its later reads observe the write. *Monotonic reads*: "reads cannot go backwards". Read-your-writes is sticky available, and monotonic reads can be "totally available" [JepsenModels]. Vogels describes the same set, as variations of eventual consistency [Vogels].

**Eventual consistency.** "If no new updates are made to the object, eventually all accesses will return the last updated value" [Vogels]. It promises nothing while updates continue, and nothing about how long "eventually" takes: the promise is conditional on updates stopping, and in a busy system they may never stop. Vogels notes that "if no failures occur, the maximum size of the inconsistency window can be determined based on factors such as communication delays, the load on the system, and the number of replicas involved". The condition, no failures, matters: Vogels gives no bound for the case with failures [Vogels].

There are many more models. Viotti and Vukolić survey "more than 50 different consistency notions" and say the word "consistency" has been "both weakened and blurred". Many exist because each captures a promise that a particular application needed. The zoo records the fact that every system paid for something with something else, and the models are the price tags. You need the one a feature depends on, and a sentence in the product's documentation that says it [Viotti]. All of this is about single objects: one register, one key. Viotti and Vukolić limit their scope the same way. Transactions add a second axis, the isolation level, and the two meet in strict serializability; Jepsen's advice: "When you need linearizability across multiple objects, try strict serializability" [JepsenModels]. Lecture 6 is what it costs to get that across machines.

## 3. Checking a history: by hand, and with a program

To check a history by hand, do what a checker does. List the operations with their start and end times. For each model, draw the arrows that any valid order must respect: for linearizability, an arrow from A to B whenever A ended before B started; for sequential consistency, only an arrow between two operations of the same client, in that client's order. Then try to place all operations in one line that respects the arrows and in which every read returns the value of the latest write before it (or the initial value). If there is such a line, the history is allowed. If every line breaks a read, it is not.

Take H2: client 1's write of 1 ends at time 10; client 2 starts a read at time 12 and gets 0. For linearizability the write must come first, so the read must see 1, not 0: no line works. For sequential consistency the only arrows are within one client, and client 2 has a single operation, so the read can go before the write and returns 0: allowed.

The program below does the same search. It looks for one total order of all operations, such that each read returns the latest preceding write to its register. A depth-first search picks, at each step, an operation whose required predecessors are done, applies it, and backs up if it dead-ends. Memoizing on the set of finished operations and the current values keeps it fast for these sizes. It is exponential in general, and fine for teaching. Only the ordering rule differs between the two models, and that is the whole difference: real-time order or per-client order. `session_ok` checks the two session promises by scanning each client's operations in order: for read-your-writes, a read may not return less than the client has written; for monotonic reads, less than it has already read. It assumes the values are growing version numbers. This is the first program of the lecture; the blocks of sections 8 and 9 that say "continues" are appended to it and run as one file.

```python
import random
from functools import lru_cache

# An operation: (client, object, start, end, kind, value). Every register starts at 0. A client's operations do not overlap.
def check(ops, model):
    """Is there ONE total order of all operations that a single copy of every register could have produced?
    'linearizable': the order must respect real time (a ends before b starts => a comes first).
    'sequential':   the order must respect only each client's own order."""
    n = len(ops)
    def must_precede(a, b):
        if model == "linearizable": return ops[a][3] < ops[b][2]
        return ops[a][0] == ops[b][0] and ops[a][2] < ops[b][2]
    before = [[j for j in range(n) if j != i and must_precede(j, i)] for i in range(n)]
    objects = sorted({o[1] for o in ops})

    @lru_cache(maxsize=None)
    def search(done, values):
        if done == (1 << n) - 1: return True
        for i in range(n):
            if done >> i & 1 or any(not done >> j & 1 for j in before[i]): continue
            _, obj, _, _, kind, v = ops[i]
            k = objects.index(obj)
            if kind == "W": nxt = values[:k] + (v,) + values[k + 1:]
            elif values[k] == v: nxt = values
            else: continue
            if search(done | 1 << i, nxt): return True
        return False
    return search(0, (0,) * len(objects))

def session_ok(ops, rule):
    """Read-your-writes / monotonic reads, for histories where every written value is a version number that only grows."""
    for c in {o[0] for o in ops}:
        mine = sorted((o for o in ops if o[0] == c), key=lambda o: o[2])
        wrote = seen = 0
        for _, _, _, _, kind, v in mine:
            if kind == "W": wrote = max(wrote, v)
            elif v < (wrote if rule == "read-your-writes" else seen): return False
            else: seen = max(seen, v)
    return True

HISTORIES = {
    "H1 read sees the write":        [("c1", "x", 0, 10, "W", 1), ("c2", "x", 12, 14, "R", 1)],
    "H2 stale read, other client":   [("c1", "x", 0, 10, "W", 1), ("c2", "x", 12, 14, "R", 0)],
    "H3 own write not seen":         [("c1", "x", 0, 10, "W", 1), ("c1", "x", 12, 14, "R", 0)],
    "H4 read goes backwards":        [("c1", "x", 0, 5, "W", 1), ("c2", "x", 10, 12, "R", 1), ("c2", "x", 20, 22, "R", 0)],
}
print(f"{'history':30s} {'linearizable':>13s} {'sequential':>11s} {'read-your-writes':>17s} {'monotonic reads':>16s}")
for name, h in HISTORIES.items():
    yes = lambda b: "yes" if b else "NO"
    print(f"{name:30s} {yes(check(h, 'linearizable')):>13s} {yes(check(h, 'sequential')):>11s} "
          f"{yes(session_ok(h, 'read-your-writes')):>17s} {yes(session_ok(h, 'monotonic reads')):>16s}")

# Locality (Herlihy and Wing): is a history linearizable exactly when each object's own sub-history is? Is that true for sequential consistency?
litmus = [("c1", "x", 0, 5, "W", 1), ("c1", "y", 10, 15, "R", 0), ("c2", "y", 0, 5, "W", 1), ("c2", "x", 10, 15, "R", 0)]
by_object = lambda h, o: [op for op in h if op[1] == o]
print("\nlitmus: c1 writes x then reads y=0; c2 writes y then reads x=0")
print("  sequential: x alone", check(by_object(litmus, "x"), "sequential"), " y alone", check(by_object(litmus, "y"), "sequential"),
      " both together", check(litmus, "sequential"))

def random_history(rnd):
    ops = []
    for c in ("c1", "c2"):
        t = rnd.uniform(0, 5)
        for _ in range(3):
            start, end = t, t + rnd.uniform(1, 6)
            ops.append((c, rnd.choice("xy"), start, end, *rnd.choice([("W", rnd.randint(1, 2)), ("R", rnd.randint(0, 2))])))
            t = end + rnd.uniform(0.5, 4)
    return ops

rnd, mismatch = random.Random(7), {"linearizable": 0, "sequential": 0}
N = 3000
for _ in range(N):
    h = random_history(rnd)
    for model in mismatch:
        parts = all(check(by_object(h, o), model) for o in "xy")
        mismatch[model] += parts != check(h, model)
print(f"{N} random 2-client, 2-register histories (seed 7): whole history differs from 'every register alone':")
print("  linearizable:", mismatch["linearizable"], "   sequential:", mismatch["sequential"])
```

Output:

```text
history                         linearizable  sequential  read-your-writes  monotonic reads
H1 read sees the write                   yes         yes               yes              yes
H2 stale read, other client               NO         yes               yes              yes
H3 own write not seen                     NO          NO                NO              yes
H4 read goes backwards                    NO          NO               yes               NO

litmus: c1 writes x then reads y=0; c2 writes y then reads x=0
  sequential: x alone True  y alone True  both together False
3000 random 2-client, 2-register histories (seed 7): whole history differs from 'every register alone':
  linearizable: 0    sequential: 30
```

![[diagram: 05-model-matrix | Four histories against four checks. The stale read of H2 is allowed by sequential consistency; H3 breaks a client's own order; H4 shows reads going backwards.]]

H1 (a read sees the write) passes all four checks. H2 (a stale read by another client) fails linearizability only: sequential consistency lets a reader be behind other clients, and linearizability does not. H3 breaks even sequential consistency, since a client may not fail to see its own earlier write; it fails read-your-writes too. H4 (a read goes backwards) fails linearizability, sequential consistency and monotonic reads. The checker accepts histories with any values, and it can say a history is not sequentially consistent only when no valid order exists. That is a statement about the history, not about the system that produced it: a system could have produced a consistent run by luck.

## 4. Locality: linearizable composes, sequential consistency does not

Herlihy and Wing prove a useful property of their definition. Unlike sequential consistency or serializability, "linearizability is a local property: a system is linearizable if each individual object is linearizable" [HerlihyWing]. Locality "enhances modularity and concurrency, since objects can be implemented and verified independently". They also give a history of two queues that is sequentially consistent on each queue alone and not together. The same shape works with two registers:

![[diagram: 05-litmus | Client 1 writes x then reads y; client 2 writes y then reads x. Both reads return 0. Each register alone has a valid order, but together the requirements form a cycle.]]

The litmus lines in the output of the checker show it: x alone is sequentially consistent, y alone is too, and the pair is not. Then the experiment at the bottom generates 3,000 random histories of two clients and two registers (seed 7) and compares, for each model, the verdict on the whole history with the verdict that each register alone passes. For linearizability the answers matched in every case. For sequential consistency, 30 histories passed per object and failed as a whole. The experiment illustrates Herlihy and Wing's theorem: linearizability can be built and tested one object at a time, and sequential consistency cannot. It is why a store can offer linearizability per key and the pieces still compose. An operation that reads or writes several keys at once needs more (Jepsen calls that strict serializability [JepsenModels]).

## 5. What replicas show, and what each read policy costs

Take one leader and two followers that receive the log a little later. A client writes at the leader and then reads three times, from three different replicas.

![[diagram: 05-replica-timelines | One write reaches the leader at once and the followers later. Three reads of one client: the first and the third miss the write.]]

The first read, 50 ms after the write, goes to a follower that has not applied it: the client has missed its own write. The second goes to the leader and sees it. The third goes to the other follower, which still lacks it, so the client's reads went backwards. One replica set, one write, and the client has seen two different broken promises. Which of them counts as a bug depends on the model you promised.

Which read policy is cheapest for the promise a client needs? I simulated 11,831 client sessions on three replicas: a client writes, then reads 50 ms and 150 ms later. Followers apply the log in order; each write takes on average 100 ms longer to reach a follower, and because a slow write holds up the ones behind it, the followers ran about 175 ms behind the leader on average (the code prints the measured lag). There are 20 writes a second from all clients (all my assumptions). Five ways to choose a replica for each read. The block is a complete program.

```python
import bisect, random

MEAN_LAG, WRITES_PER_S, SECONDS = 0.100, 20, 600      # assumptions: followers apply a write ~100 ms after the leader; 20 writes/s
READ1, READ2 = 0.050, 0.150                            # each client writes, then reads 50 ms and 150 ms later

rnd = random.Random(5)
t, write_times = 0.0, []
while t < SECONDS:
    t += rnd.expovariate(WRITES_PER_S)
    write_times.append(t)                              # write k (1-based) creates version k at the leader at this time
apply_times = [write_times]                            # replica 0 is the leader: it applies at once
for _ in range(2):                                     # two followers receive the log in order, each write a random time later
    prev, times = 0.0, []
    for w in write_times:
        prev = max(prev, w + rnd.expovariate(1 / MEAN_LAG))
        times.append(prev)
    apply_times.append(times)

for r in (1, 2):                                      # the measured lag: it is larger than the mean delay of one write, because writes apply in order
    lags = sorted(a - w for a, w in zip(apply_times[r], write_times))
    print(f"follower {r}: lag behind the leader, mean {sum(lags) / len(lags) * 1000:.1f} ms, median {lags[len(lags) // 2] * 1000:.1f} ms")

def version(replica, at):                              # the newest version this replica has applied at time `at`
    return bisect.bisect_right(apply_times[replica], at)

def session(policy, k, rnd):
    """The client wrote version k at time w, then reads twice. Returns, per read, (version read, served by leader, newest version)."""
    w, reads, sticky, seen = write_times[k - 1], [], rnd.randrange(3), 0
    for delay in (READ1, READ2):
        at = w + delay
        if policy == "leader only": r = 0
        elif policy == "any replica": r = rnd.randrange(3)
        elif policy == "sticky replica": r = sticky
        else:                                          # a version token: never read from a replica behind it
            need = k if policy == "any replica, not behind my write" else max(k, seen)
            r = rnd.randrange(3)
            if version(r, at) < need: r = 0            # that replica is behind the token: ask the leader instead
        seen = version(r, at)
        reads.append((seen, r == 0, version(0, at)))
    return reads

N = len(write_times) - 20                              # every write but the last few is a client session
print(f"{N:,} sessions (a write, then two reads)")
print(f"{'read policy':36s} {'stale reads':>11s} {'read-your-writes':>17s} {'monotonic reads':>16s} {'served by leader':>17s}")
print(f"{'':36s} {'':>11s} {'violations':>17s} {'violations':>16s}")
for policy in ("leader only", "any replica", "sticky replica", "any replica, not behind my write", "any replica, not behind my session"):
    rnd2 = random.Random(9)
    stale = ryw = mr = leader = reads_total = 0
    for k in range(1, N + 1):
        (v1, l1, latest1), (v2, l2, latest2) = session(policy, k, rnd2)
        stale += (v1 < latest1) + (v2 < latest2)
        ryw += (v1 < k) + (v2 < k)
        mr += v2 < v1
        leader += l1 + l2
    n = N
    print(f"{policy:36s} {stale / (2 * n) * 100:10.1f}% {ryw / (2 * n) * 100:16.1f}% {mr / n * 100:15.1f}% {leader / (2 * n) * 100:16.1f}%")
```

Output:

```text
follower 1: lag behind the leader, mean 172.6 ms, median 150.2 ms
follower 2: lag behind the leader, mean 178.2 ms, median 154.7 ms
11,831 sessions (a write, then two reads)
read policy                          stale reads  read-your-writes  monotonic reads  served by leader
                                                        violations       violations
leader only                                 0.0%              0.0%             0.0%            100.0%
any replica                                61.0%             45.9%            18.3%             33.6%
sticky replica                             61.1%             46.4%             0.0%             33.9%
any replica, not behind my write           15.0%              0.0%             7.3%             79.6%
any replica, not behind my session         11.4%              0.0%             0.0%             83.2%
```

![[diagram: 05-policy-results | Five read policies. Only the leader gives no stale reads. A version token for the client's session removes both client violations, and sends 83% of reads to the leader.]]

Reading only from the leader never returns stale data and puts all reads on one machine. Reading from any replica returned a stale read 61.0% of the time, and in 45.9% of reads a client missed its own write. A sticky replica, one per session, stopped reads going backwards (0.0%) and nothing else. A **version token**, the version number the client's write returned, sent with each read so that a replica behind it is skipped, cut own-write misses to 0.0% but left reads going backwards in 7.3% of sessions. A token that covers everything the session has seen fixed both, at the price of sending 83.2% of reads to the leader. None of the session policies removed stale reads of other clients' writes (11.4% still stale): those are reads that were behind the leader's latest version because of other clients' writes, and a session token cannot prevent them without making the read go through the leader. At this lag, a token is nearly the same as "read from the leader". A lower lag should lower that share, though I did not run it; I would expect the token to suit rarely written data and to be a poor fit for hot keys, which is my untested expectation.

A session guarantee holds for a session, and a session is a thing the system has to know about. Vogels's session consistency guarantees read-your-writes only while a session lasts: "if the session terminates because of a certain failure scenario, a new session needs to be created and the guarantees do not overlap the sessions". A user who writes on a phone and reads on a laptop is two sessions, with no promise between them, unless the application carries the token across devices. Jepsen's wording says the same about servers: read-your-writes is sticky available only "so long as clients never change which server they talk to" [Vogels] [JepsenModels].

## 6. Convergence is not correctness

Eventual consistency says copies converge. It does not say they converge to something sensible. Here are two designs for a counter on two replicas that were cut off from each other, each taking 50 increments. The block is a complete program.

```python
# Two replicas of a counter are cut off from each other. Each takes 50 increments, then they exchange state and merge.

# Design 1: a register holding (value, timestamp). An increment reads the value and writes value + 1. Merge keeps the later timestamp.
def lww_replica(start_clock):
    return {"value": 0, "ts": 0.0, "clock": start_clock}
def lww_increment(r):
    r["clock"] += 1.0                         # this replica's own clock ticks; the two clocks are 0.3 apart
    r["value"], r["ts"] = r["value"] + 1, r["clock"]
def lww_merge(a, b):
    return (a["value"], a["ts"]) if a["ts"] >= b["ts"] else (b["value"], b["ts"])

a, b = lww_replica(0.0), lww_replica(0.3)
for _ in range(50):
    lww_increment(a); lww_increment(b)
va, vb = lww_merge(a, b), lww_merge(b, a)
print("last-write-wins register: both replicas converge to", va[0], "and", vb[0], "- but 100 increments were made")

# Design 2: a grow-only counter. Each replica counts only its own increments. Merge takes the larger count for each replica.
def g_increment(state, me): state[me] = state.get(me, 0) + 1
def g_merge(x, y): return {k: max(x.get(k, 0), y.get(k, 0)) for k in x.keys() | y.keys()}
def g_value(state): return sum(state.values())

x, y = {}, {}
for _ in range(50):
    g_increment(x, "a"); g_increment(y, "b")
mx, my = g_merge(x, y), g_merge(y, x)
print("grow-only counter:        both replicas converge to", g_value(mx), "and", g_value(my), "- and 100 increments were made")
print("merging again changes nothing:", g_merge(mx, my) == mx, "; merge order does not matter:", g_merge(x, y) == g_merge(y, x))
```

Output:

```text
last-write-wins register: both replicas converge to 50 and 50 - but 100 increments were made
grow-only counter:        both replicas converge to 100 and 100 - and 100 increments were made
merging again changes nothing: True ; merge order does not matter: True
```

A register that stores a value and a timestamp, merged by keeping the later timestamp (last-write-wins), converges on both replicas, to 50. One replica's 50 increments vanished, and nothing reported an error (the clocks of Lecture 1, section 7, are why). A grow-only counter in which each replica counts only its own increments, and merge takes the larger count for each replica, also converges, and gets 100. The paper on conflict-free replicated data types states the principle: a CRDT is replicated so that "any replica can be modified without coordinating with another replicas", and "when any two replicas have received the same set of updates, they reach the same state, deterministically". For a counter the reason is that increments commute: "executing them in any order yields the same result" [CRDT]. For an assignment, such as setting a cell to 1 and to 2 concurrently, "the correct outcome ... is not well defined" and you must choose a rule [CRDT]. The checks at the end of the output show the properties a merge needs: merging again changes nothing, and the order of merging does not matter.

## 7. Real systems: what their words mean

A system built on Raft can make every read linearizable by sending it through the leader, which first commits an entry of its own term and then exchanges heartbeats with a majority to confirm that it is still the leader [Raft]. Lecture 4, section 11, runs that procedure. The etcd documentation describes the trade. Its key-value API "ensures durability and strict serializability", and of linearized reads it says that linearizability "comes with a cost, however, because linearized requests must go through the Raft consensus process". For lower latency a client can ask for a **serializable** read, which "may access stale data with respect to quorum" [EtcdAPI]. In this API the word means a read that skips the consensus round, and so may be stale. It is not the transaction isolation level of the database lectures.

The words "strong", "consistent" and "serializable" are used by products with their own meanings, and the documentation is where to look. DynamoDB offers two read modes. Eventually consistent is the default, and the response "might not reflect the results of a recently completed write operation"; setting `ConsistentRead` returns "the most up-to-date data, reflecting the updates from all prior write operations that were successful". Strongly consistent reads "are only supported on tables and local secondary indexes", not on global secondary indexes, and eventually consistent reads cost half as much. For global tables it has two modes, eventual by default and a strong one in which changes "are synchronously replicated to another Region before the write returns" [DynamoDBReads]. The vendor's own description there is of read behavior, and it does not use the word "linearizable". When a document says "consistent", find the sentence that says what a read after a write returns.

## 8. A partition forces a choice: CAP and PACELC

The CAP theorem is often quoted as "pick two of three". The statement is narrower. Gilbert and Lynch define the three terms for a read/write register. *Consistency* is atomicity, that is linearizability: there is a single instant between request and response at which each operation appears to occur. *Availability*: each request eventually receives a response; the 2002 note says "every request received by a non-failing node in the system must result in a response" [GL02]. *Partition tolerance*: communication among servers is unreliable and the servers may split into groups that cannot talk. The theorem: "In a network subject to communication failures, it is impossible for any web service to implement an atomic read/write shared memory that guarantees a response to every request" [GL12].

Their proof sketch is short. Split the servers into $\{p_1\}$ and the rest. A client writes through $p_1$ and gets an answer. Another client reads at $p_2$. Since every message from $p_1$ is lost, $p_2$ cannot tell whether a write happened, so it must either answer, and risk being wrong, or never answer [GL12]. They also note that in an asynchronous network the same confusion arises with no message lost, if delays are long enough. Two readings follow. The choice is made when a partition happens, and between those events a system can have both. And "available" in the theorem means every request is answered, even by a node on the minority side, which is stricter than "mostly up".

The block below makes the choice concrete with the checker. Three replicas of a register; A cannot reach B or C. A client writes through B, and another reads at A. The "CP" service needs a majority of the three replicas to serve a request; the "AP" service always answers from the replica it reaches. It is a result of my toy, not of a product, and it continues the program of section 3.

```python
# continues the first program of this lecture (the checker): run them as one file
# Three replicas of a register x. A and the other two (B, C) cannot talk to each other. A client writes through B, then another reads at A.
def run(policy):
    value, group = {"A": 0, "B": 0, "C": 0}, {"A": {"A"}, "B": {"B", "C"}, "C": {"B", "C"}}     # who each replica can reach
    history, refused = [], 0
    def write(via, v, t0, t1):
        nonlocal refused
        if policy == "CP" and len(group[via]) < 2:           # a consistent service needs a majority of the 3 replicas
            refused += 1; return
        for r in group[via]: value[r] = v                    # copy to everyone it can reach
        history.append(("c1", "x", t0, t1, "W", v))
    def read(at, t0, t1):
        nonlocal refused
        if policy == "CP" and len(group[at]) < 2:
            refused += 1; return
        history.append(("c2", "x", t0, t1, "R", value[at]))
    write("B", 1, 0, 5)                                      # c1's write completes at time 5, on the majority side
    read("A", 10, 12)                                        # c2 reads at A, which cannot hear B or C
    return history, refused

for policy in ("CP", "AP"):
    h, refused = run(policy)
    print(f"{policy}: requests refused: {refused}; the read returned {[o[5] for o in h if o[4] == 'R'] or 'nothing'}; "
          f"history linearizable: {check(h, 'linearizable')}")
```

Output:

```text
CP: requests refused: 1; the read returned nothing; history linearizable: True
AP: requests refused: 0; the read returned [0]; history linearizable: False
```

The consistent policy refused the read on the minority side, and its history is linearizable. The available policy answered, with the old value 0 after the write of 1 had completed, and its history is not linearizable. Section 5 priced the same choice outside a partition.

![[diagram: 05-cap-partition | Three replicas, one cut off. The service that needs a majority refuses the read at the cut-off replica; the service that always answers returns 0 after a completed write of 1. Results of my toy.]]

Abadi's PACELC reads the choice more completely: if there is a partition (P), how does the system trade availability and consistency (A and C); else (E), when running normally, how does it trade latency (L) and consistency (C)? He argues that the second trade is present at all times while CAP is relevant only in the "arguably rare" partition, and that Dynamo, Cassandra and Riak by default are PA/EL systems [Abadi]. The same paper makes a point that is easy to miss: "simply using a quorum protocol is not sufficient to guarantee consistency to the level defined by Gilbert and Lynch" [Abadi]. A read quorum that overlaps a write quorum is a necessary ingredient for linearizability, not a sufficient one (System Design, lecture 5, section 7 shows a toy). Jepsen's availability table is the practical reading: linearizable and sequential consistency "cannot be totally or sticky available". Causal consistency and read-your-writes are sticky available. Monotonic reads can be totally available [JepsenModels]. A system that must answer during a partition has a ceiling, and the models above it are served through a majority, as Raft does in Lecture 4.

## 9. Testing a real system: record a history and check it

To use the checker on a real system, wrap each client call so that it records a start time, an end time, the client's name, the key, whether it was a read or a write, and the value. Time the call with the monotonic clock of one machine, as the first lecture advised, so the intervals are trustworthy; a history recorded with skewed clocks can look linearizable when it is not, or the reverse. Make every written value unique, so each read tells you which write it saw. Run many clients while injecting faults. Then feed each recorded history to a checker. A failure gives you a concrete history to debug. A pass tells you nothing about runs you did not record. This is my description of the method and not a documented procedure from a source here.

The block below does it on a real three-member etcd cluster (v3.7.4, 127.0.0.1 only; download etcd and set `ETCD_DIR`). History 1: three clients write and read one key at the same time, 24 operations, default reads, recorded with the monotonic clock. History 2 is the same check on an unhappy ending. One member is down when a write of 5 is acknowledged by the other two. Then both of those are lost for good, and an operator revives the lagging member as a new one-member cluster with etcd's `--force-new-cluster` flag, which etcd 3.7.4 lists under "Unsafe feature" in its `--help` output. A read from the revived member returns the old value. It continues the program of section 3, and its output is the verdict of the checker on each history, from my run on one machine.

```python
# continues the first program of this lecture (the checker): run them as one file
# Two histories recorded from a real three-member etcd cluster (v3.7.4), 127.0.0.1 only, ports 48650 to 48655.
# Download etcd from github.com/etcd-io/etcd/releases/tag/v3.7.4, unzip it, and set ETCD_DIR to the folder with etcd and etcdctl.
import json, os, shutil, subprocess, tempfile, threading, time

ETCD_DIR = os.environ.get("ETCD_DIR", "etcd-v3.7.4-windows-amd64")
EXE = ".exe" if os.name == "nt" else ""
CLIENT = {n: 48650 + i for i, n in enumerate(("n1", "n2", "n3"))}
PEER = {n: 48653 + i for i, n in enumerate(("n1", "n2", "n3"))}
DATA, procs = tempfile.mkdtemp(), {}

def start(name, extra=()):
    cluster = ",".join(f"{n}=http://127.0.0.1:{p}" for n, p in PEER.items())
    procs[name] = subprocess.Popen(
        [os.path.join(ETCD_DIR, "etcd" + EXE), "--name", name, "--data-dir", os.path.join(DATA, name), "--log-level", "error",
         "--listen-client-urls", f"http://127.0.0.1:{CLIENT[name]}", "--advertise-client-urls", f"http://127.0.0.1:{CLIENT[name]}",
         "--listen-peer-urls", f"http://127.0.0.1:{PEER[name]}", "--initial-advertise-peer-urls", f"http://127.0.0.1:{PEER[name]}",
         "--initial-cluster", cluster, "--initial-cluster-token", "demo", *extra], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)

def ctl(*args, endpoints=None, timeout=3):
    eps = ",".join(f"127.0.0.1:{CLIENT[n]}" for n in (endpoints or procs))
    return subprocess.run([os.path.join(ETCD_DIR, "etcdctl" + EXE), f"--endpoints={eps}", f"--command-timeout={timeout}s", *args],
                          capture_output=True, text=True)

def wait(cond, seconds=20):
    end = time.monotonic() + seconds
    while time.monotonic() < end:
        try:
            if cond(): return True
        except Exception:
            pass
        time.sleep(0.2)
    return False

def verdicts(history):
    return {m: check(history, m) for m in ("linearizable", "sequential")}

try:
    for n in CLIENT: start(n)
    wait(lambda: ctl("put", "x", "0").returncode == 0)                      # the register x starts at 0
    # History 1: three clients write and read x at the same time. Every value written is new, so a read says which write it saw.
    history, counter, lock = [], iter(range(1, 1000)), threading.Lock()
    def client(name, seed):
        import random
        rnd = random.Random(seed)
        for _ in range(8):
            if rnd.random() < 0.5:
                with lock: v = next(counter)
                t0 = time.monotonic(); r = ctl("put", "x", str(v)); t1 = time.monotonic()
                assert r.returncode == 0
                history.append((name, "x", t0, t1, "W", v))
            else:
                t0 = time.monotonic(); r = ctl("get", "x", "--print-value-only"); t1 = time.monotonic()
                assert r.returncode == 0
                history.append((name, "x", t0, t1, "R", int(r.stdout.strip())))
    threads = [threading.Thread(target=client, args=(f"c{i}", i)) for i in range(3)]
    [t.start() for t in threads]; [t.join() for t in threads]
    overlap = sum(1 for a in history for b in history if a[0] < b[0] and a[2] < b[3] and b[2] < a[3])
    print(f"history 1: {len(history)} operations by 3 concurrent clients, default (linearizable) reads; some operations overlapped: {overlap > 0}")
    print("  checker:", verdicts(history))

    # History 2: one member is down when a write is acknowledged by the other two. Then both of those are lost for good, and an operator
    # revives the lagging member as a new one-member cluster with etcd's flag "--force-new-cluster", which etcd lists under "Unsafe feature".
    wait(lambda: ctl("put", "y", "0").returncode == 0)                                          # a fresh register y, starting at 0
    wait(lambda: all(ctl("endpoint", "status", endpoints=[n]).returncode == 0 for n in CLIENT))
    time.sleep(1)
    status = lambda n: json.loads(ctl("endpoint", "status", "-w", "json", endpoints=[n]).stdout)[0]["Status"]
    follower = next(n for n in CLIENT if status(n)["leader"] != status(n)["header"]["member_id"])
    procs.pop(follower).kill()
    t0 = time.monotonic(); ok = wait(lambda: ctl("put", "y", "5").returncode == 0); t1 = time.monotonic()      # t0 is before the first try
    for n in list(procs): procs.pop(n).kill()
    start(follower, ["--force-new-cluster"])
    wait(lambda: ctl("endpoint", "status", endpoints=[follower]).returncode == 0)
    t2 = time.monotonic(); r = ctl("get", "y", "--print-value-only", endpoints=[follower]); t3 = time.monotonic()
    read = int(r.stdout.strip())
    print(f"history 2: write of 5 acknowledged by a majority: {ok}; after the revival, a default read returned {read}")
    print("  checker:", verdicts([("c1", "y", t0, t1, "W", 5), ("c2", "y", t2, t3, "R", read)]))
finally:
    for n in list(procs): procs.pop(n).kill()
    time.sleep(0.5)
    shutil.rmtree(DATA, ignore_errors=True)
```

Output:

```text
history 1: 24 operations by 3 concurrent clients, default (linearizable) reads; some operations overlapped: True
  checker: {'linearizable': True, 'sequential': True}
history 2: write of 5 acknowledged by a majority: True; after the revival, a default read returned 0
  checker: {'linearizable': False, 'sequential': True}
```

History 1 is linearizable, as etcd's default read promises; passing says only that this run was fine. History 2 is not: the write of 5 had completed before the read started, and the read returned 0. It is sequentially consistent, since the reader never saw anything out of its own order, which is the same verdict as H2 in section 3. It is also the lesson of Lecture 3: a majority-acknowledged write survives only while a member that holds it survives; reviving a stale member by force discards it. The history would look the same if a stale replica had answered a read.

The checker here is exponential and handles one register. Production checkers use smarter search and richer models, and generators that inject faults on a schedule; model checking the protocol itself with TLA+ is the other established tool (Lecture 4 reports the Raft authors' specification). Neither is taught in this course yet. They should be a lecture of their own, and the checker of this one is the way into it.

Real tests produce operations whose outcome is unknown: the client timed out, and the write may or may not have happened. The checker already handles a write like that if you give it an end time of infinity. The search may then place it anywhere after its start, including after every read, which is the same as the write never taking effect. A read whose result is unknown tells the checker nothing and is left out. The block continues the program of section 3 and prints five small cases:

```python
# continues the first program of this lecture (the checker): run them as one file
# A write whose outcome is unknown (the client timed out) gets an end time of infinity: the search may put it anywhere after its start,
# including after every read, which is the same as it never taking effect. A read with an unknown result is left out.
INF = float("inf")
CASES = {
    "pending write of 1; a later read sees 1":                     [("c1", "x", 0, INF, "W", 1), ("c2", "x", 5, 6, "R", 1)],
    "pending write of 1; a later read sees 0":                     [("c1", "x", 0, INF, "W", 1), ("c2", "x", 5, 6, "R", 0)],
    "pending write of 1; one client sees 1, then 0":               [("c1", "x", 0, INF, "W", 1), ("c2", "x", 5, 6, "R", 1), ("c2", "x", 7, 8, "R", 0)],
    "completed write of 1, pending write of 2; reads see 1, then 2": [("c1", "x", 0, 2, "W", 1), ("c1", "x", 3, INF, "W", 2), ("c2", "x", 5, 6, "R", 1), ("c2", "x", 7, 8, "R", 2)],
    "a read returns 7, which nobody wrote":                        [("c1", "x", 0, 5, "W", 1), ("c2", "x", 6, 7, "R", 7)],
}
for name, history in CASES.items():
    print(f"{name:64s} linearizable: {'yes' if check(history, 'linearizable') else 'NO'}")
```

Output:

```text
pending write of 1; a later read sees 1                          linearizable: yes
pending write of 1; a later read sees 0                          linearizable: yes
pending write of 1; one client sees 1, then 0                    linearizable: NO
completed write of 1, pending write of 2; reads see 1, then 2    linearizable: yes
a read returns 7, which nobody wrote                             linearizable: NO
```

The first two cases are both allowed: the pending write may already have happened, or not yet. The third is not: once a client has seen the write, a later read by the same client cannot unsee it. The fourth shows that a pending write does not block later checks, and the fifth that a value nobody wrote is still caught.

## 10. Causal consistency as a delivery rule

Causal consistency is easy to implement in outline. Give each update the set of updates it depends on, for example a vector clock as in the first lecture, and let a replica apply an update only after it has applied everything the update depends on. A replica that receives the chat answer "yes" before the question "lunch?" holds the answer back. The definition on Jepsen's page asks for exactly this visibility rule [JepsenModels]. What the rule cannot do is order two unrelated updates, which is why two replicas may legitimately show "yes" and "no" in different orders. I describe the mechanism from the definition. I did not open an implementation. Jepsen's causal page also quotes a result I have not opened: a slightly stronger version, real-time causal consistency, "is proven to be the strongest consistency model in an always-available, one-way convergent system" [JepsenModels].

## 11. Choosing

Match the model to what a wrong answer costs. A seat held by a buyer must not be sold to a second buyer: that needs a linearizable decision, which Raft serves through the leader [Raft]. A "my orders" page must show the order the user just placed: read-your-writes, through a token. A seat map that is a second behind is harmless: any replica. The mistake is to apply the strongest model everywhere, since it costs a round trip to a quorum, or the weakest everywhere, since users then see their own changes vanish.

## Worked example

Numbers are from the code above; the timeline simulation uses my assumptions; the etcd lines are my run.

1. **Checker.** H1 passes all four checks. H2 fails linearizability only. H3 fails linearizability, sequential consistency and read-your-writes. H4 fails linearizability, sequential consistency and monotonic reads.
2. **Policies.** Leader only: 0.0% stale, 100% of reads on the leader. Any replica: 61.0% stale, 45.9% own-write misses, 18.3% backward sessions, 33.6% on the leader. Session token: 11.4% stale, 0.0% own-write misses, 0.0% backward sessions, 83.2% on the leader.
3. **Locality.** On 3,000 random histories with two registers, checking each register alone agreed with checking the whole history for linearizability every time (0 differences). For sequential consistency they differed in 30 of the 3,000.
4. **A partition.** With one register on three replicas and A cut off: the consistent policy refused the read at A (history linearizable); the available policy returned 0 after a completed write of 1 (history not linearizable).
5. **A real cluster.** 24 operations by three concurrent clients on three etcd members: linearizable. After a write acknowledged by a majority and a forced revival of a lagging member: a read of 0, not linearizable, sequentially consistent.
6. **A counter.** Last-write-wins on two partitioned replicas converged to 50 of 100 increments; the grow-only counter to 100.

## Limits and open questions

**Established by the sources:** the definitions of linearizability, sequential consistency, causal consistency, the session guarantees and eventual consistency; the locality theorem and the queue example; the statement and proof sketch of the CAP theorem and PACELC as their authors state them; the availability classification as stated by Jepsen; the documented behavior of DynamoDB's and etcd's read modes at the time I read them; the CRDT definition.

**Mine:** the checker, the histories, the 3,000 random histories, the replica model and every number from it (100 ms lag applied in order, 20 writes a second, 11,831 sessions), the counter demonstration, the CP and AP toy, and the etcd histories. They illustrate the rules. They are not measurements of any product, and the etcd runs are one version on one machine.

**Limits of the checker.** It says whether one history is allowed, not whether a system is. It assumes the start and finish times were recorded faithfully. With timeouts and crashes an operation may have an unknown outcome: a write whose outcome is unknown can still be checked by giving it an end time of infinity, as in the printed test above, and a read whose result is unknown is left out. What it cannot do is the richer cases that production checkers handle, such as an operation whose effect is only partly known. It is exponential in the number of operations.

**Open.** How often real applications can use weaker reads safely. The sources define the models and do not say how to find which one a feature needs. The test is to ask what a wrong read costs, and to write the check as a test. Also open: whether "pick two" is a useful teaching summary at all; the paper's authors qualify it, and I report their statement. Testing with TLA+ and with fault-injecting history checkers is established practice that Lecture 9 covers, using this lecture's checker on a real etcd cluster. Lecture 8 uses this lecture's checker on the histories left by recovery from a lost majority.

## In practice

**Decisions this informs.**

- *Per feature, name the model.* "Reads may be one second stale" and "a user always sees their own change" are different promises with different costs. Write the one you need next to the read.
- *Choose the read path:* leader or quorum for a decision that must be current; a token for "my own data"; any replica for display. Know what your datastore calls each (`ConsistentRead` in DynamoDB, linearizable and serializable in etcd).
- *Choose what happens in a partition:* refuse (and say what the user sees) or answer and reconcile later. Write down which operations may do which.
- *Merging:* for counters and sets, use a type whose merge is defined; do not let last-write-wins decide values that were incremented.

**In a code review, look for:** a read after a write that may go to a replica; a decision (is the seat free?) taken from a stale read; a retry or cache that returns an older value than the client has seen; last-write-wins on data that is added to; a document that says "consistent" without saying what a read after a write returns.

**Metrics:** replication lag per replica and its tail; the share of reads served by the leader or a quorum; the rate of requests refused during a partition; and, from a recorded sample of operations, the checker's verdict as a regression test.

**A test worth writing:** record unique-valued reads and writes from several clients under injected faults and run them through a checker; keep every failing history as a test case.

**Common mistakes.** Asking "is it consistent?" without naming the model. Using a serializable read in etcd and expecting a fresh one. Believing CAP means one of three must always be given up. Treating a quorum read as linearizable. Using timestamps from different machines to decide which write wins.

## Explain it back

<details><summary>Prompt: Explain the difference between linearizability and sequential consistency with a history.</summary>

A good explanation covers:
- Linearizability respects real time: if A ends before B starts, B takes effect after A; sequential consistency keeps only each client's own order.
- H2: client 1's write ends at 10, client 2 reads 0 at 12: not linearizable, sequentially consistent (the reader is ordered before the write).
- H3, a client missing its own write, breaks both.
- Locality: linearizable per object composes; sequential consistency does not (the x and y litmus, 30 of 3,000 random histories).
</details>

<details><summary>Prompt: A client writes and then reads from a replica and does not see its write. Name the guarantee, and compare the ways to provide it.</summary>

A good explanation covers:
- Read-your-writes; monotonic reads is a different promise (a sticky replica gave 0.0% backward reads and 46.4% own-write misses).
- Policies and costs from the simulation: leader only, any replica (45.9% own-write misses), token (0.0% misses, 7.3% backward sessions), session token (both fixed, 83.2% of reads on the leader).
- Sessions end: a phone and a laptop are two sessions.
- What a token does not give: linearizability; other clients' writes can still be missed.
</details>

<details><summary>Prompt: What does the CAP theorem say, and what does it not say?</summary>

A good explanation covers:
- The statement for a read/write register: in a network with communication failures, no service can both guarantee a response to every request and be atomic (linearizable).
- The proof sketch: the isolated side cannot tell which write happened, so it must answer and risk error, or not answer.
- Not "always lose one of three": the choice is made during a partition; PACELC adds the latency and consistency trade when there is none.
- The toy: the consistent policy refused the read; the available policy answered 0 after a completed write.
</details>

<details><summary>Prompt: Two partitioned replicas of a counter each take 50 increments, then merge. What do last-write-wins and a CRDT give?</summary>

A good explanation covers:
- Last-write-wins converges to 50 and silently loses 50 increments.
- A grow-only counter keeps a count per replica and merges by the maximum per replica; it gives 100.
- Why: increments commute; merge is idempotent and order-independent (the two checks in the output).
- Convergence is not correctness; for assignments the right outcome is not defined and a rule must be chosen.
</details>

## Interview questions

<details><summary>Question: What is linearizability, and how does it differ from serializability?</summary>

Model answer. Linearizability is a property of operations on single objects: each operation appears to take place atomically at some instant between its start and its end, in an order consistent with real time (if A completes before B begins, B takes effect after A). Serializability is about transactions: the result equals some one-at-a-time order, with no real-time requirement. Strict serializability is both: transactions in an order that respects real time, a multi-object property. Spanner calls its version external consistency, "or equivalently, linearizability". Linearizability is local: if each object is linearizable the system is, which my 3,000 random histories agreed with and sequential consistency did not (30 of 3,000 differed). It cannot be totally or sticky available.

Weak answer: "Strong consistency: all replicas are always the same." Linearizability constrains what reads return, and a replica may be behind as long as no read exposes it.

Follow-up: What does etcd call a read that skips the consensus round? A serializable read; it may be stale, and the word does not mean transaction isolation here.
</details>

<details><summary>Question: Give a history that is sequentially consistent but not linearizable.</summary>

Model answer. Client 1 writes x=1 and finishes at time 10; client 2 starts a read of x at time 12 and gets 0. Linearizability needs the write to take effect before the read because it finished before the read started, so the read must return 1: not linearizable. Sequential consistency keeps only each client's own order, and client 2 has one operation, so the read can be ordered before the write: allowed. A client cannot fail to see its own earlier write: that history (H3) breaks both.

Weak answer: "Sequential consistency is weaker, so it allows stale reads." True but it does not give the history or say which stale reads: only those not constrained by the same client's own order.

Follow-up: How would you check it with a program? Search for one total order of all operations in which each read returns the latest preceding write, with real-time arrows for linearizability and per-client arrows for sequential consistency.
</details>

<details><summary>Question: A user saves a profile and the next page load shows the old data. Which guarantee is missing and how do you provide it cheaply?</summary>

Model answer. Read-your-writes. Options: read from the leader (always fresh, all reads on one machine); a version token (the write returns a version, reads skip replicas behind it) which gave 0.0% own-write misses in my simulation; or a sticky replica, which does not help here (46.4% misses). A token alone left 7.3% of sessions with reads going backwards, so a session token that tracks the newest version seen was needed, and it sent 83.2% of reads to the leader at 175 ms of lag. The token covers one session: a phone and a laptop are two sessions unless the token travels. It does not make reads linearizable.

Weak answer: "Add a cache" or "make replication faster". Neither gives a guarantee.

Follow-up: What would you do for the seat that must not be sold twice? A linearizable decision: read through the leader or a quorum, or a conditional write.
</details>

<details><summary>Question: What does the CAP theorem say?</summary>

Model answer. For a read/write register, atomic (linearizable) consistency, availability (every request to a non-failed server gets an answer) and tolerance of an unreliable network cannot all hold: in a network with communication failures, no service can implement an atomic register that guarantees a response to every request. Sketch: partition one server from the rest; a read on the other side cannot tell which write happened, so it either answers and may be wrong or does not answer. It is not "pick two at design time": the choice arises during a partition. PACELC adds that without a partition there is still a latency against consistency trade. In my toy, the consistent policy refused the read and stayed linearizable; the available policy answered 0 after a completed write of 1.

Weak answer: "You can only have two of consistency, availability and partition tolerance." Partitions are not optional, and the statement is about a specific consistency and availability definition.

Follow-up: Is a quorum read linearizable? Not by itself: Abadi notes a quorum protocol is not sufficient for Gilbert and Lynch's consistency; extra protocol such as write-back is needed.
</details>

<details><summary>Question: How do you test whether a datastore is linearizable?</summary>

Model answer. Record a history from many concurrent clients while injecting faults: for every call, the client, key, kind, value, and start and end times from one machine's monotonic clock, with unique written values. Feed each history to a checker that searches for one order respecting real time in which each read returns the latest write. A failure is a concrete history to debug; a pass says nothing about unrecorded runs. In the lecture's check, 24 operations from three concurrent clients on etcd were linearizable, and a write acknowledged by a majority followed by a forced revival of a stale member gave a read of 0, not linearizable. Limits: the simple search is exponential; operations with unknown outcomes need a richer model; model checking with TLA+ and fault-injecting test frameworks are the next tools.

Weak answer: "Run it and see if reads look right." A single run proves nothing, and without unique values and real-time intervals the history cannot be checked.

Follow-up: Why unique values? So each read tells the checker which write it saw.
</details>

<details><summary>Question: How do systems built on Raft or Spanner give linearizable reads, and what does it cost?</summary>

Model answer. In Raft the leader commits an entry of its own term, saves its commit index, confirms leadership with a heartbeat round to a majority, waits to apply to that index, and answers (Lecture 4). etcd does this by default; its serializable reads skip the round and may be stale, at lower latency. A lease-based read skips the heartbeat round and relies on bounded clock drift. Spanner's external consistency, equivalent to linearizability, orders transactions by commit timestamps from TrueTime and waits out the clock uncertainty (commit wait, at least twice the error bound). The cost is a round trip to a quorum, or waiting out clock error, and, in a partition, availability on the minority side.

Weak answer: "Reads are always linearizable in a consensus system." Only if they go through the leader with a leadership check; a local or follower read may be stale.

Follow-up: Where does a linearizable read get the most expensive? Across regions: the quorum round trip crosses them.
</details>

<details><summary>Question: Two replicas of a counter were partitioned and both took increments. How do you merge?</summary>

Model answer. Not with last-write-wins: it converges but keeps one side's value, so 50 of 100 increments vanished in my example, silently. Use a type whose merge is defined: a grow-only counter that keeps one count per replica and merges by the larger count per replica gives 100, because increments commute and the merge is idempotent and order-independent. For an assignment (set to 1 and set to 2 concurrently) there is no right answer; you choose a rule or keep both versions. "Converges" is not "correct".

Weak answer: "Use timestamps and keep the latest." Timestamps from different machines do not order concurrent updates (Lecture 1), and the latest wins by dropping the other.

Follow-up: What properties must a merge have? Idempotent, commutative and associative: merging again changes nothing and the order does not matter.
</details>

## Check yourself

<details><summary>Client 1's write finishes at time 10. Client 2 starts a read at time 12 and gets the old value. Which models rule this out?</summary>Linearizability, since the write completed before the read began, so the read must see it. Sequential consistency allows it, because client 2 can be ordered before the write; it has no real-time rule. Read-your-writes and monotonic reads are about one client's own operations, so they say nothing about it.</details>

<details><summary>What does a version token do, and what does it not do?</summary>The write returns a version number, and the client sends it with later reads so that a replica that is behind it is skipped, or the read goes to the leader. It guarantees read-your-writes. It does not stop reads going backwards between two replicas, unless the token also covers the newest version the session has seen, and it does not make reads linearizable: other clients' writes can still be missed.</details>

<details><summary>Why does a sticky replica fix monotonic reads but not read-your-writes?</summary>One replica applies the log in order, so its own state never goes backwards, and the client's reads from it never go backwards. But that replica may still be behind the client's write when the client reads it. In the simulation, sticky sessions had 0.0% backward reads and 46.4% own-write misses.</details>

<details><summary>In a partition, a service answers a read on the minority side from its local copy. Which CAP property did it keep, and which did it give up?</summary>It kept availability: every request gets an answer. It gave up consistency in the sense of the theorem, linearizability: the answer can be older than a write that already completed on the other side. In the lecture's toy, the read returned 0 after a completed write of 1.</details>

<details><summary>You need to decide whether a seat is still free before selling it. Which read policy do you use?</summary>A linearizable one: read from the leader or a quorum, or make the decision in a conditional write. A stale read can show a seat as free after it has been sold. A session token would not help, since the sale may have been made by another client.</details>

## References
