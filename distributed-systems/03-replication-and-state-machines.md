---
format: 2
course: distributed-systems
order: 3
slug: replication-and-state-machines
title: Replication and state machines
promise: Explain why replicas that apply the same commands in the same order stay identical, what conditions that needs, what breaks it, and what a primary loses at a crash when it acknowledges before replicating.
visibility: public
video: false
minutes: 50
objectives:
  - "State the state machine replication rule and the conditions that make it work: same start, deterministic commands, agreement and order, and a failure model."
  - "Show with an example that two orders of the same commands can give different states, and test which commands commute."
  - "Name three sources of nondeterminism that split replicas, say how a leader removes them, and test a state machine for replay and snapshot errors."
  - "Compare asynchronous and synchronous replication by the acknowledged writes lost at a crash and the extra wait, and say what a failover leaves behind."
  - "Say how many replicas a cluster needs for a number of failures, and what a real three-member cluster does when one, then two members are gone."
prerequisites: [partitioning-replication-consistency, partial-failure-and-clocks, rpc-and-retries]
sources:
  - { id: Schneider, title: "Schneider, Implementing Fault-Tolerant Services Using the State Machine Approach: A Tutorial (ACM Computing Surveys 22(4), December 1990)", url: "https://www.cs.cornell.edu/fbs/publications/SMSurvey.pdf", used_for: "the state machine definition; the rule for replicas; Agreement and Order; stable requests and logical clocks; the failure detection assumption; t+1 replicas for fail-stop; commuting requests" }
  - { id: Raft, title: "Ongaro and Ousterhout, In Search of an Understandable Consensus Algorithm (extended version), section 2 and section 8", url: "https://raft.github.io/raft.pdf", used_for: "replicated state machines built on a replicated log; the four practical properties of consensus; client serial numbers" }
  - { id: Ongaro14, title: "Ongaro, Consensus: Bridging Theory and Practice (Stanford PhD dissertation, 2014), section 6.3", url: "https://web.stanford.edu/~ouster/cgi-bin/papers/OngaroPhD.pdf", used_for: "sessions in the replicated state; session expiry must be deterministic; the leader's time in the log" }
  - { id: PGReplication, title: "PostgreSQL 19 documentation, 26.2 Log-Shipping Standby Servers (including 26.2.8 Synchronous Replication)", url: "https://www.postgresql.org/docs/current/warm-standby.html", used_for: "WAL shipping; asynchronous by default; data loss proportional to replication delay; synchronous options" }
  - { id: PGRewind, title: "PostgreSQL 19 documentation, pg_rewind", url: "https://www.postgresql.org/docs/current/app-pgrewind.html", used_for: "bringing an old primary back after failover when timelines have diverged" }
  - { id: EtcdFailures, title: "etcd v3.7 documentation, Operations guide: Failure modes (opened 2026-11-26)", url: "https://etcd.io/docs/v3.7/op-guide/failures/", used_for: "minority failure, leader failure and majority failure; committed writes are never lost" }
  - { id: EtcdFAQ, title: "etcd v3.7 documentation, FAQ: why an odd number of members, failure tolerance (opened 2026-11-26)", url: "https://etcd.io/docs/v3.7/faq/", used_for: "quorum is (n/2)+1; the table of cluster sizes; even sizes buy no tolerance" }
  - { id: EtcdAPI, title: "etcd v3.7 documentation, KV API guarantees (opened 2026-11-26)", url: "https://etcd.io/docs/v3.7/learning/api_guarantees/", used_for: "linearizable by default through Raft; serializable reads may be stale" }
  - { id: Hypothesis, title: "Hypothesis 6.170.17 documentation and the docstring of hypothesis.find in that release", url: "https://hypothesis.readthedocs.io/en/latest/reference/api.html", used_for: "find returns the minimal value that satisfies a predicate; derandomize for repeatable runs" }
  - { id: NetReliable, title: "Bailis and Kingsbury, The Network is Reliable (aphyr.com post of 2013-06-02)", url: "https://aphyr.com/posts/288-the-network-is-reliable", used_for: "a 2012 failover incident in which two masters were elected" }
  - { id: PyHash, title: "Python 3.15 documentation, Data model: object.__hash__, and Command line: PYTHONHASHSEED", url: "https://docs.python.org/3/reference/datamodel.html#object.__hash__", used_for: "str hashes are salted per process; hash values affect set iteration order" }
checked: 2026-11-26
---

## In brief

Picture a chain of bakeries that all want to sell the same cake. The head office does not ship cakes. It sends each bakery the same numbered list of instructions: 1, cream the butter; 2, add the sugar; 3, fold in the flour; and so on. Every bakery follows the list, in order, and does nothing else. Every bakery ends with the same cake.

That is the whole idea of keeping copies of a program's state equal. You do not copy the state around. You send everyone the same ordered list of commands and make each copy run them in order. Five conditions matter. Every bakery must start with the same kitchen. Every bakery must receive every instruction. The order must be the same everywhere: add the flour before the butter and you get a different cake. The steps must not depend on anything local: "add salt to taste" or "write today's date on the box" makes each bakery do something different. And there must be a rule for what happens when a bakery closes.

The list also gives you a cheap way to catch up. A bakery that was closed for a day reads the instructions it missed and replays them. And there must be exactly one list. If two head offices each sent their own, the bakeries would split into two kinds of cake, and nobody would know which was right. One more question is about the office: when may it tell a customer "your order is in" — before or after a second bakery has the instruction?

Where the analogy breaks: a real head office can phone each bakery and hear for sure that it has the list. Computers can only send messages, and a message, or the machine that should answer it, can fail without any notice. Getting the same list, in the same order, into every machine, while some machines crash and some messages get lost, is the hard part. The next lecture is entirely about that.

## 1. Copy the commands, not the state

To keep several copies of a service's state identical, do not copy the state. Copy the commands. A **state machine** is a program whose state changes only when it applies a command, deterministically. Schneider's 1990 tutorial defines the approach. A state machine "specifies a deterministic computation that reads a stream of requests and processes each, occasionally producing output". Run a replica of it on each of several processors; "provided each replica being run by a nonfaulty processor starts in the same initial state and executes the same requests in the same order, then each will do the same thing and produce the same output" [Schneider]. The Raft paper puts it the same way: replicated state machines "compute identical copies of the same state and can continue operating even if some of the servers are down", and because the machines are deterministic each computes "the same state and the same sequence of outputs" [Raft].

Read that sentence as a list of conditions, because each one is a way to break the system.

1. **Same initial state.** Every replica starts from the same state, or from a snapshot of it (section 6).
2. **Deterministic commands.** The same command on the same state gives the same state and output on every machine (section 5).
3. **Agreement.** Schneider's name for the requirement that "every nonfaulty state machine replica receives every request" [Schneider].
4. **Order.** "Every nonfaulty state machine replica processes the requests it receives in the same relative order" [Schneider] (sections 3 and 4).
5. **A failure model.** Schneider defines a system as $t$ fault tolerant if it meets its specification as long as no more than $t$ components become faulty in the interval of interest. He distinguishes **fail-stop** failures, where "the component changes to a state that permits other components to detect that a failure has occurred and then stops", from **Byzantine** ones, which are arbitrary and malicious [Schneider]. This course assumes the first. Note what that assumes: other components can detect the failure. Lecture 1 showed that in an asynchronous network no timeout detector can promise that. Section 10 returns to what real systems do instead.

The tutorial calls the key requirement Replica Coordination: all replicas "receive and process the same sequence of requests", which Agreement and Order decompose [Schneider]. Everything in this lecture is a way to build, test or relax one of the five.

## 2. The log is the input

A **replicated log** is each server's copy of the same ordered list of commands. Each server's state machine executes its log in order [Raft]. Two numbers describe a replica. The **commit index** is how far the log is known to be safely agreed. The **applied index** is how far this replica's state machine has run it. A replica can be behind on applying and still hold the right log.

![[diagram: 03-shared-log | The same eight log entries on every replica. At one moment the three replicas have applied three, seven and four entries. Each state is the result of exactly its prefix, so they agree once they catch up.]]

A state machine is a function from (state, command) to a new state. Everything the replicas need is in that function, so it can be tested alone. The program below is a replay: three replicas apply the same eight-command log at their own speeds (my simulation, seed 8), and then it checks a property that log compaction depends on, that a snapshot at any index plus the rest of the log gives the same state as replaying everything. The `digest` column is a short hash of each state, so two replicas can be compared without printing them. Each block of this lecture is a complete program; none needs an earlier one.

```python
import hashlib, json, random

LOG = [("put", "a", 1), ("put", "b", 5), ("inc", "a", 2), ("del", "b", None),
       ("put", "c", 7), ("inc", "c", 1), ("put", "b", 9), ("inc", "a", 10)]

def apply(state, cmd):
    """Deterministic key-value state machine. Returns a new dict; the old one is not changed."""
    op, key, arg = cmd
    s = dict(state)
    if op == "put": s[key] = arg
    elif op == "inc": s[key] = s.get(key, 0) + arg
    elif op == "del": s.pop(key, None)
    return s

def digest(state):
    return hashlib.sha256(json.dumps(state, sort_keys=True).encode()).hexdigest()[:6]

def replay(log, state=None):
    state = state or {}
    for cmd in log:
        state = apply(state, cmd)
    return state

# Three replicas read the same committed log, each at its own speed (seeded; 0 to 3 entries per tick).
rnd = random.Random(8)
applied, states = [0, 0, 0], [{}, {}, {}]
print("tick  applied index (r1 r2 r3)   state digests")
for tick in range(1, 7):
    for i in range(3):
        for _ in range(rnd.randint(0, 3)):
            if applied[i] < len(LOG):
                states[i] = apply(states[i], LOG[applied[i]])
                applied[i] += 1
    print(f"{tick:4d}  {applied[0]:6d} {applied[1]:3d} {applied[2]:3d}              {' '.join(digest(s) for s in states)}")
full = replay(LOG)
print("final state:", full, "digest", digest(full))

# A snapshot at index k plus the log after k must equal a full replay, for every k.
ok = all(replay(LOG[k:], replay(LOG[:k])) == full for k in range(len(LOG) + 1))
print("snapshot at every index k + replay of the rest equals the full replay:", ok)
```

Output:

```text
tick  applied index (r1 r2 r3)   state digests
   1       1   2   3              f9d860 96ad89 dfeac8
   2       2   3   3              96ad89 dfeac8 dfeac8
   3       2   4   4              96ad89 779599 779599
   4       3   7   4              dfeac8 1502f9 779599
   5       6   8   7              4cccae fe8881 1502f9
   6       8   8   8              fe8881 fe8881 fe8881
final state: {'a': 13, 'c': 8, 'b': 9} digest fe8881
snapshot at every index k + replay of the rest equals the full replay: True
```

After tick 4 the replicas had applied 3, 7 and 4 entries and held three different states. After tick 6 all three had applied all 8 entries and held `{a: 13, b: 9, c: 8}`, digest `fe8881`. Between those ticks the replicas disagree about "now", but never about history: each state is a prefix of the same story. That distinction, between a lag and a split, is the one to keep. A replica that cannot keep up serves stale reads but is never wrong about the past. The consistency models of Lecture 5 are, in large part, rules for what a reader may see from a replica at an index behind the leader's.

## 3. Order is part of the input

Agreement alone is not enough. Take four commands on one number: set it to 10, add 5, multiply by 2, add 1. In that order the result is 31. Swap the middle two, and it is 26. Over all 24 orders of those four commands there are 13 different final values.

![[diagram: 03-order-matters | The same four commands in two orders end at 31 and 26. Across all 24 orders there are 13 different results.]]

```python
import itertools

def apply(state, cmd):
    """A deterministic state machine: one register x. The same command on the same state gives the same state."""
    op, n = cmd
    if op == "set": return n
    if op == "add": return state + n
    if op == "mul": return state * n
    raise ValueError(op)

def run(log, start=0):
    state = start
    for cmd in log:
        state = apply(state, cmd)
    return state

log = [("set", 10), ("add", 5), ("mul", 2), ("add", 1)]
show = lambda cmds: ", ".join(f"{op} {n}" for op, n in cmds)

# Three replicas, same start, same log in the same order: same state, every time.
print("same log, same order, three replicas:", [run(log) for _ in range(3)])

# The same four commands in every possible order.
finals = {}
for order in itertools.permutations(log):
    finals.setdefault(run(order), []).append(order)
print(f"{len(list(itertools.permutations(log)))} orders give {len(finals)} different final values: {sorted(finals)}")
print("log order:            ", show(log), "->", run(log))
swapped = [log[0], log[2], log[1], log[3]]
print("two commands swapped: ", show(swapped), "->", run(swapped))
```

Output:

```text
same log, same order, three replicas: [31, 31, 31]
24 orders give 13 different final values: [10, 11, 15, 16, 20, 21, 22, 25, 26, 27, 30, 31, 32]
log order:             set 10, add 5, mul 2, add 1 -> 31
two commands swapped:  set 10, mul 2, add 5, add 1 -> 26
```

Schneider also notes that Order can be relaxed for requests that **commute**: two requests commute if the outputs and final state are the same in either order [Schneider]. Add 5 and add 1 commute here. Multiply and add do not. Most systems do not try to find which commands commute. They put everything in one order, because being wrong about one pair, ever, as the code changes, splits the replicas.

You can ask a tool which pairs commute. The block below uses Hypothesis (version 6.170.17; `pip install hypothesis==6.170.17`). Its `find` returns "the minimal value" that satisfies a predicate [Hypothesis]; here the predicate is "these two orders give different states". The same block also tests the snapshot rule of section 6, so run it once and read both halves.

```python
# Two properties of a state machine, tested with Hypothesis 6.170.17 (pip install hypothesis==6.170.17).
import itertools
from hypothesis import find, given, settings, strategies as st
from hypothesis.errors import NoSuchExample

def apply(state, cmd):
    """The state machine of the earlier blocks: returns a NEW dict and leaves the old one alone."""
    op, key, arg = cmd
    s = dict(state)
    if op == "put": s[key] = arg
    elif op == "inc": s[key] = s.get(key, 0) + arg
    elif op == "del": s.pop(key, None)
    return s

def apply_in_place(state, cmd):
    """The same machine with a classic bug: it changes the dict it was given."""
    op, key, arg = cmd
    if op == "put": state[key] = arg
    elif op == "inc": state[key] = state.get(key, 0) + arg
    elif op == "del": state.pop(key, None)
    return state

def replay(log, state, step):
    for cmd in log:
        state = step(state, cmd)
    return state

commands = st.tuples(st.sampled_from(["put", "inc", "del"]), st.sampled_from("ab"), st.integers(0, 3))
logs_and_cuts = st.lists(commands, max_size=8).flatmap(lambda log: st.tuples(st.just(log), st.integers(0, len(log))))   # a log and a cut point inside it

def snapshot_restores_agree(case, step):
    """Take a snapshot after k commands, restore it TWICE (two followers catching up), and compare with a full replay."""
    log, k = case
    snapshot = replay(log[:k], {}, step)
    full = replay(log, {}, step)
    first = replay(log[k:], snapshot, step)
    second = replay(log[k:], snapshot, step)
    return first == full == second

runs = {"n": 0}
@settings(max_examples=2000, derandomize=True, database=None, deadline=None)
@given(logs_and_cuts)
def good_machine(case):
    runs["n"] += 1
    assert snapshot_restores_agree(case, apply)
good_machine()
print(f"snapshot plus the rest of the log equals a full replay, restored twice: {runs['n']} random logs, no counterexample")
bad = find(logs_and_cuts, lambda c: not snapshot_restores_agree(c, apply_in_place), settings=settings(derandomize=True, database=None))
print(f"with the in-place bug, the smallest failing case is: log={bad[0]}, snapshot after {bad[1]} commands")

print("\nwhich pairs of commands on the same key commute? (Order only matters for pairs that do not)")
states = st.dictionaries(st.just("a"), st.integers(0, 3), max_size=1)
for x, y in itertools.combinations_with_replacement(["put", "inc", "del"], 2):
    cx = st.tuples(st.just(x), st.just("a"), st.integers(0, 3))
    cy = st.tuples(st.just(y), st.just("a"), st.integers(0, 3))
    differ = lambda t: apply(apply(t[0], t[1]), t[2]) != apply(apply(t[0], t[2]), t[1])
    try:
        s, a, b = find(st.tuples(states, cx, cy), differ, settings=settings(derandomize=True, database=None, max_examples=2000))
        r1, r2 = apply(apply(s, a), b), apply(apply(s, b), a)
        print(f"  {x:3s} and {y:3s}: do not commute, e.g. from {s} the order {a[0]} {a[2]} then {b[0]} {b[2]} gives {r1}, the other order gives {r2}")
    except NoSuchExample:
        print(f"  {x:3s} and {y:3s}: commute (no counterexample in 2,000 tries)")
```

Output:

```text
snapshot plus the rest of the log equals a full replay, restored twice: 2000 random logs, no counterexample
with the in-place bug, the smallest failing case is: log=[('inc', 'a', 1)], snapshot after 0 commands

which pairs of commands on the same key commute? (Order only matters for pairs that do not)
  put and put: do not commute, e.g. from {} the order put 0 then put 1 gives {'a': 1}, the other order gives {'a': 0}
  put and inc: do not commute, e.g. from {} the order put 0 then inc 1 gives {'a': 1}, the other order gives {'a': 0}
  put and del: do not commute, e.g. from {} the order put 0 then del 0 gives {}, the other order gives {'a': 0}
  inc and inc: commute (no counterexample in 2,000 tries)
  inc and del: do not commute, e.g. from {} the order inc 0 then del 0 gives {}, the other order gives {'a': 0}
  del and del: commute (no counterexample in 2,000 tries)
```

For commands on one key, only `inc` with `inc` and `del` with `del` commute. A `put` commutes with nothing that touches its key. If most of a workload were increments, the relaxation would pay. The price is a test like this one, kept forever, for every pair, and it covers only two commands at a time.

## 4. Who decides the order?

Somebody has to produce one order. Schneider describes the requirement as assigning unique identifiers to requests and having every replica process them by a total order on the identifiers. Equivalently, a replica "next processes the stable request with the smallest unique identifier", where a request is **stable** once no request from a correct client with a lower identifier can still be delivered to it [Schneider]. There are three ways to get there.

- **A single sequencer.** One process, a leader or primary, picks the position of every request and sends it out. Raft's log index is this. It is cheap, and everything depends on there being exactly one such process (section 9).
- **Logical clocks with stability.** Clients stamp requests with a Lamport clock (the rules LC1 and LC2 in the tutorial, as in Lecture 1), ties broken by a process identifier, and a replica waits until a request is stable before it applies it [Schneider]. A request is stable only when the replica knows nothing smaller can still arrive, which means it has heard from every client, or knows that client has failed. The tutorial's rule for that knowledge is its failure detection assumption: a processor detects that a fail-stop processor has failed "only after p has received the last message sent to p by q" [Schneider]. A silent client that is merely slow stalls every replica. That is my reading of the rule, and it is why practical systems do not order by stability.
- **Agreement on each position.** Replicas run a consensus protocol to choose the command for each log slot, which tolerates a failed or slow leader. That is Lecture 4.

All three produce the same object, an ordered log. The rest of this lecture assumes it exists.

## 5. The machine must be deterministic

If one replica's command reads the clock, rolls a die or picks "any free seat", the same log can produce different states. In my simulation with replica clocks 0, +3 and -2 ms apart, a command that stored "the current time" produced the values 1000000, 1000003 and 999998 on the three replicas, and three different state digests. The fix is to move the choice out of the state machine. The leader reads the clock once and writes the value into the log entry. Then the command is "set `created_at` to 1000000", which every replica can run alike. The same goes for random numbers and generated IDs. This is Lecture 1's rule applied: two machines' clocks disagree, so no replica may use its own clock as input.

![[diagram: 03-determinism | Left, each replica reads its own clock and the states split. Right, the leader stamps the entry once and the replicas stay equal.]]

The Raft dissertation uses exactly this device where a state machine needs time. To expire client sessions (Lecture 2, section 6), the leader puts its current time into each log entry it appends; servers agree on that time by committing the entry, and the state machines use it deterministically to expire idle sessions. Session expiry "must be deterministic, just as normal state machine operations must be", or replicas that expire a session at different moments would apply different duplicates and diverge [Ongaro14].

Clocks are the obvious source. The quiet ones sit inside the language. Python's documentation says the hash values of `str` and `bytes` are "salted" with an unpredictable random value: constant inside one process, but "not predictable between repeated invocations", and that "changing hash values affects the iteration order of sets" [PyHash]. A replica is a process, so a state machine that iterates a set of strings can differ between replicas. The demo runs the command "give this buyer any free seat" in three processes with three hash seeds:

```python
import os, subprocess, sys

# The command "give this buyer any free seat", written two ways. Each runs in its own process, as a replica would.
SNIPPETS = {
    "first item of a set    ": "free = {'A1', 'A2', 'A3', 'A4', 'A5'}; print(next(iter(free)))",
    "lowest seat, explicitly ": "free = {'A1', 'A2', 'A3', 'A4', 'A5'}; print(min(free))",
}
for name, code in SNIPPETS.items():
    picks = []
    for seed in (1, 2, 3):                       # three replicas = three processes with different hash seeds
        env = dict(os.environ, PYTHONHASHSEED=str(seed))
        picks.append(subprocess.run([sys.executable, "-c", code], env=env, capture_output=True, text=True).stdout.strip())
    print(f"{name} -> replicas assign {picks}   {'DIVERGED' if len(set(picks)) > 1 else 'agree'}")
```

Output:

```text
first item of a set     -> replicas assign ['A5', 'A2', 'A4']   DIVERGED
lowest seat, explicitly  -> replicas assign ['A1', 'A1', 'A1']   agree
```

The first command, which takes the first item of a set, assigned three different seats. The second, which takes the minimum, assigned the same one. The exact seats depend on the Python version (this ran on 3.12.10); the divergence does not. The rule: inside `apply`, never depend on iteration order of a hash-based collection, on the clock, on a random generator, on the process ID, or on floating-point behavior that can differ between machines (that last item is my own warning, which I did not test). Anything that must vary is decided before the entry is logged.

A nondeterministic command may work in every test: the three seats differed only because the hash seeds differed, and replicas that happen to share a seed and an insertion history keep the bug asleep. Two defenses, both my suggestions. In a test, replay the same log in several fresh processes with different `PYTHONHASHSEED` values and compare the digest of the final state; any difference means `apply` depends on something local. In production, periodically hash each replica's state at the same applied index and compare, which the log makes possible.

## 6. Snapshots: state and index together

A log cannot grow forever. A replica that has a snapshot of the state at index $k$ may discard the log before $k$, because replaying from the snapshot gives what a full replay would [Raft]. The property was checked by the replay block in section 2. A snapshot is only valid with the index it was taken at. Raft's Figure 2 lists `commitIndex` and `lastApplied` under "volatile state": both start at 0 after a restart, and the state machine is rebuilt from the log or from a snapshot, whose metadata records the last index it includes [Raft]. Consider the alternative. A state machine keeps its state on disk but loses track of how far it had applied. After a restart it replays from the wrong place, and the commands between the two points run twice. In the eight-command example, running `inc a 2` twice leaves `a` at 5 instead of 3. The rule is the same as for the dedup record in Lecture 2: the effect and the record of the effect must be written in one atomic step.

A subtler snapshot bug is in the second half of the property block in section 3. A snapshot is handed to a follower that is catching up, and another follower asks for the same snapshot. If `apply` changes the dict it is given, the first follower's replay changes the snapshot, and the second starts from a state that is no longer the snapshot. Hypothesis found the smallest case without being told what to look for: a log of one `inc` command and a snapshot taken after zero commands. The copy-on-write `apply` passed 2,000 random logs. This is the kind of bug the "same input, same output" rule is meant to rule out, and a purity test catches it where a single replay does not.

## 7. Commands or effects?

There are two things a primary can send to its backups: the commands, or their effects. State machine replication ships commands, and it requires determinism, so the replicas can re-execute them. PostgreSQL's physical replication ships a different thing: WAL records, the write-ahead log, and a standby "continuously applies WAL received from the primary" [PGReplication]. Those records are low-level: `pg_rewind` reads each WAL record to find "each data block that was touched" [PGRewind]. So the standby replays changes to data blocks, not SQL statements.

![[diagram: 03-commands-or-effects | Two designs: the leader sends a command and every replica runs it, or the primary runs it once and sends the changes. The first needs determinism, the second ties the log to the storage format.]]

Shipping effects avoids the determinism problem: the primary decides what happened, and the backups copy the result. The price is that only the primary computes, and (my inference) the log is tied to the storage format. This lecture's rule, "same commands, same order", is the right tool when you want every replica to compute. When one machine can decide and the rest only need the outcome, shipping effects is the simpler one. The choice is a design axis, not a ranking. Both need the next two sections' questions answered: when is a write acknowledged, and what happens to writes that were not yet shipped?

## 8. When may the primary say "done"? The loss window, measured

The simplest arrangement is a **primary** that takes writes and sends them to **backups**. The question is when the primary tells the client the write is done. If it answers at once, the client may be told "done" about a write that no backup has when the primary crashes. PostgreSQL's documentation states it directly: streaming replication "is asynchronous by default. If the primary server crashes then some transactions that were committed may not have been replicated to the standby server, causing data loss. The amount of data loss is proportional to the replication delay at the time of failover" [PGReplication]. Waiting for a backup fixes the loss and costs time: "The minimum wait time is the round-trip time between primary and standby" [PGReplication].

This is the code behind the numbers. A primary takes a Poisson stream of writes for one second and crashes. A backup is promoted: the one that has the write. A write is lost if it was acknowledged and no backup has it at the crash instant. The rates are my assumptions: 1,000 writes a second, a backup receiving each write 5 ms later on average.

```python
import random

RATE, MEAN_LAG = 1000.0, 0.005       # assumptions: 1,000 writes a second; a backup gets each write 5 ms later on average

def crash_run(rnd, policy, horizon=1.0):
    """The primary takes writes for one second and then crashes. A backup is promoted: the one that has the write.
    Returns the acknowledged writes the promoted backup does not have, and the delay each write waited for its ack."""
    t, lost, delays = 0.0, 0, []
    while True:
        t += rnd.expovariate(RATE)
        if t > horizon: break
        lags = [rnd.expovariate(1 / MEAN_LAG) for _ in range(2 if policy == "majority of 3" else 1)]
        wait = 0.0 if policy == "async" else min(lags)           # sync waits for the first backup that has it
        delays.append(wait)
        acked = t + wait <= horizon
        on_a_backup = t + min(lags) <= horizon                    # some backup has it when the primary dies
        lost += acked and not on_a_backup
    return lost, delays

def pct(xs, q):
    xs = sorted(xs); return xs[int(q * (len(xs) - 1))]

print(f"{'ack policy':16s} {'lost: mean':>10s} {'p99':>5s} {'max':>5s}   {'ack delay (ms): mean':>20s} {'p99':>6s}   (2,000 crashes, seed 4)")
for policy in ("async", "sync one backup", "majority of 3"):
    rnd = random.Random(4)
    runs = [crash_run(rnd, policy) for _ in range(2000)]
    lost = [r[0] for r in runs]
    delays = [d for r in runs for d in r[1]]
    print(f"{policy:16s} {sum(lost) / len(lost):10.2f} {pct(lost, 0.99):5d} {max(lost):5d}   {sum(delays) / len(delays) * 1000:20.2f} {pct(delays, 0.99) * 1000:6.1f}")
```

Output:

```text
ack policy       lost: mean   p99   max   ack delay (ms): mean    p99   (2,000 crashes, seed 4)
async                  4.88    10    14                   0.00    0.0
sync one backup        0.00     0     0                   5.00   23.0
majority of 3          0.00     0     0                   2.50   11.5
```

![[diagram: 03-async-loss | Acknowledged writes lost at a primary crash, and the extra wait, for three policies. My simulation, 2,000 crashes, seed 4.]]

Acknowledging at once lost 4.88 acknowledged writes per crash on average (99th percentile 10, worst case 14). Waiting for one backup lost none and added 5.00 ms of wait on average. Waiting for the first of two backups, a majority of three, lost none and added 2.50 ms. The average of the asynchronous loss is about the write rate times the mean lag, $1000 \times 0.005 = 5$.

For the majority row, the model says a write is acknowledged once the faster of two backups has it, and that the new primary is one that has the write. Whether the real election finds that backup is the subject of Lecture 4: a candidate needs votes from a majority, and a voter refuses a candidate whose log is less up to date than its own. Any majority contains a server that holds every committed write, so the winner must hold it too. In this program that is an assumption about the promotion, not something it simulates.

PostgreSQL exposes the same trade-off as configuration. Synchronous replication is requested with `synchronous_standby_names`, and a commit then waits for the standby's confirmation. It can name a priority list (`FIRST`) or a quorum (`ANY`), for example commits waiting for any two of three standbys. And `synchronous_commit` "can be set by individual users... on a per-transaction basis", so the important 10% of changes can wait while the bulk does not [PGReplication]. The documentation warns that waiting "doesn't utilize system resources, but transaction locks continue to be held until the transfer is confirmed" [PGReplication]. That is the cost of synchrony in locks, not just latency. Database Systems, lecture 6 measures these settings on a real PostgreSQL.

## 9. Failover leaves two histories

After an asynchronous failover, the old primary may hold writes that it acknowledged and that the new primary never received. When the old primary comes back, its history has diverged.

![[diagram: 03-two-histories | The old primary has three acknowledged entries the new primary never received; they are overwritten when it returns. The entry counts are illustrative.]]

PostgreSQL's `pg_rewind` is the repair tool for this exact case: it synchronizes a cluster with another copy "after the clusters' timelines have diverged", and its typical use is "to bring an old primary server back online after failover as a standby that follows the new primary" [PGRewind]. It finds the point of divergence from the timeline histories, and copies from the new primary the data blocks that the old primary changed after that point. Two details matter. The old primary's extra writes are overwritten, which is exactly the loss of acknowledged writes from the previous section, made permanent. And restarting the old primary without recovery configured means "the target may again diverge from the primary" [PGRewind].

In Raft the same situation is handled inside the protocol: a follower whose log conflicts with the leader's has its extra entries overwritten, and an entry that the cluster never committed was never acknowledged to a client in the first place. etcd's documentation states the consequence for a leader failure: "Writes already sent to the old leader but not yet committed may be lost." The new leader "has the power to rewrite any uncommitted entries from the previous leader", but "no committed writes are ever lost" [EtcdFailures]. Synchronous replication to a majority is what moves the system from the first world to the second.

Nothing in this lecture so far chooses the primary. If two machines each believe they are primary, both accept writes, and the copies diverge for real. The reports collected in Lecture 1 include a case of this: after a cluster-manager failure, two master elections were attempted without proper coordination, and the partition "caused inconsistency in the MySQL database", both between the secondary and the primary and between MySQL and other data stores [NetReliable]. A replication scheme that has a failure detector and no agreement on who leads can end up with two leaders. The next lecture's terms and majority votes exist to rule that out.

## 10. How many replicas

Schneider's count is about masking failures: if processors only fail by stopping, "an ensemble containing t + 1 replicas suffices, and the output of the ensemble can be the output produced by any of its members", since after $t$ failures one correct replica remains. With Byzantine failures, an ensemble must have at least $2t + 1$ replicas and its output is the majority's [Schneider]. That is a statement about outputs. Getting the replicas to agree on the order, with no trusted orderer, is a separate cost. The Raft paper's rule is that the cluster works "as long as any majority of the servers are operational and can communicate with each other and with clients", so five servers tolerate two failures [Raft]. Both facts hold. The first says how many copies you need to keep a correct one. The second says how many you need so that the survivors can still agree.

The majority rule explains why clusters have odd sizes. etcd's FAQ gives quorum as $(n/2)+1$ for $n$ members, says that for an odd-sized cluster adding one member increases the number needed for quorum, and says that an odd-size cluster "tolerates the same number of failures as an even-size cluster but with fewer nodes" [EtcdFAQ]. The block computes the table from the majority rule. It agrees with the FAQ's table.

```python
# Majority size and failures tolerated for a cluster of n members. The formula is the majority rule; compare the etcd FAQ table.
print("members  majority  failures tolerated")
for n in range(1, 10):
    majority = n // 2 + 1
    print(f"{n:7d}  {majority:8d}  {n - majority:18d}")
```

Output:

```text
members  majority  failures tolerated
      1         1                   0
      2         2                   0
      3         2                   1
      4         3                   1
      5         3                   2
      6         4                   2
      7         4                   3
      8         5                   3
      9         5                   4
```

![[diagram: 03-quorum-size | Members that must be up and members that may fail, for clusters of 1 to 9. An even size adds a member and no tolerance.]]

Back to the failure model. Schneider's replication count assumes that a failed processor can be detected. The Raft paper makes no such assumption: it needs only that a majority is up and can talk, and it uses timeouts only for liveness (Lecture 4). That is the practical answer to the first lecture's warning that no timeout detector is perfect.

## 11. A real replicated state machine: etcd

etcd keeps its data in a Raft-replicated state machine. The block starts three real members on this machine (etcd 3.7.4, Windows, 127.0.0.1 only; download etcd from its releases page and set `ETCD_DIR`) and asks the questions of the last sections: is the applied index the same on every member, what happens when one member, then two, are gone, and what does a read do without a majority. It prints facts that do not depend on timing, so its output reproduces. It is my run on one machine, not a benchmark.

```python
# A real replicated state machine: a three-member etcd cluster (v3.7.4, Raft) on this machine. Download etcd from github.com/etcd-io/etcd/releases/tag/v3.7.4
# and unzip it; set ETCD_DIR to the folder with etcd and etcdctl. Everything listens on 127.0.0.1 only (ports 48650 to 48655).
import json, os, shutil, subprocess, tempfile, time

ETCD_DIR = os.environ.get("ETCD_DIR", "etcd-v3.7.4-windows-amd64")
EXE = ".exe" if os.name == "nt" else ""
CLIENT = {n: 48650 + i for i, n in enumerate(("n1", "n2", "n3"))}           # client ports
PEER = {n: 48653 + i for i, n in enumerate(("n1", "n2", "n3"))}             # peer ports
DATA = tempfile.mkdtemp()
procs = {}

def start(name):
    cluster = ",".join(f"{n}=http://127.0.0.1:{p}" for n, p in PEER.items())
    procs[name] = subprocess.Popen(
        [os.path.join(ETCD_DIR, "etcd" + EXE), "--name", name, "--data-dir", os.path.join(DATA, name), "--log-level", "error",
         "--listen-client-urls", f"http://127.0.0.1:{CLIENT[name]}", "--advertise-client-urls", f"http://127.0.0.1:{CLIENT[name]}",
         "--listen-peer-urls", f"http://127.0.0.1:{PEER[name]}", "--initial-advertise-peer-urls", f"http://127.0.0.1:{PEER[name]}",
         "--initial-cluster", cluster, "--initial-cluster-token", "demo"], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)

def stop(name):
    procs.pop(name).kill()

def ctl(*args, endpoints=None, timeout=3):
    eps = ",".join(f"127.0.0.1:{CLIENT[n]}" for n in (endpoints or procs))
    return subprocess.run([os.path.join(ETCD_DIR, "etcdctl" + EXE), f"--endpoints={eps}", f"--command-timeout={timeout}s", *args],
                          capture_output=True, text=True)

def put(key, value, endpoints=None, timeout=3):
    return ctl("put", key, value, endpoints=endpoints, timeout=timeout).returncode == 0

def status(name):
    out = ctl("endpoint", "status", "-w", "json", endpoints=[name])
    return json.loads(out.stdout)[0]["Status"] if out.returncode == 0 else None

def wait(cond, seconds=15):
    end = time.time() + seconds
    while time.time() < end:
        try:
            if cond(): return True
        except Exception:
            pass
        time.sleep(0.3)
    return False

try:
    for n in CLIENT: start(n)
    print("cluster of 3 started:", wait(lambda: all(status(n) for n in CLIENT)))
    wait(lambda: put("warmup", "1"))
    print("20 writes acknowledged:", all(put(f"key{i}", str(i)) for i in range(20)))
    same = lambda: len({status(n)["raftAppliedIndex"] for n in CLIENT}) == 1
    print("all three members have applied the same log index:", wait(same))
    s = status("n1")
    print("applied index <= committed index on a member:", s["raftAppliedIndex"] <= s["raftIndex"])

    leader_id = status("n1")["leader"]
    leader = next(n for n in CLIENT if status(n)["header"]["member_id"] == leader_id)
    follower = next(n for n in CLIENT if n != leader)
    stop(follower)
    print("one follower down, 2 of 3 up: 10 writes acknowledged:", all(put(f"down{i}", "x") for i in range(10)))
    start(follower)
    caught_up = wait(lambda: status(follower)["raftAppliedIndex"] == status(leader)["raftAppliedIndex"])
    print("restarted follower caught up by replaying the log it missed:", caught_up)

    stop(leader)
    survivors = [n for n in CLIENT if n in procs]
    print("leader killed: a new leader is elected and a write is acknowledged:", wait(lambda: put("after-crash", "1", endpoints=survivors)))
    got = ctl("get", "key7", "--print-value-only", endpoints=survivors)
    print("a write acknowledged before the crash is still readable:", got.stdout.strip() == "7")

    stop(survivors[0])
    last = survivors[1]
    print("only 1 of 3 members up: a write is acknowledged:", put("lonely", "1", endpoints=[last], timeout=3))
    default_read = ctl("get", "key7", "--print-value-only", endpoints=[last])             # the default is a linearizable read
    print("only 1 of 3 up: a default (linearizable) read from that member is answered:", default_read.returncode == 0)
    stale = ctl("get", "key7", "--consistency=s", "--print-value-only", endpoints=[last])
    print("only 1 of 3 up: a serializable read from that member still answers:", stale.stdout.strip() == "7")
    start(survivors[0])
    print("one member restarted, 2 of 3 up: a write is acknowledged again:", wait(lambda: put("back", "1", endpoints=[last, survivors[0]])))
finally:
    for n in list(procs): stop(n)
    time.sleep(0.5)
    shutil.rmtree(DATA, ignore_errors=True)
```

Output:

```text
cluster of 3 started: True
20 writes acknowledged: True
all three members have applied the same log index: True
applied index <= committed index on a member: True
one follower down, 2 of 3 up: 10 writes acknowledged: True
restarted follower caught up by replaying the log it missed: True
leader killed: a new leader is elected and a write is acknowledged: True
a write acknowledged before the crash is still readable: True
only 1 of 3 members up: a write is acknowledged: False
only 1 of 3 up: a default (linearizable) read from that member is answered: False
only 1 of 3 up: a serializable read from that member still answers: True
one member restarted, 2 of 3 up: a write is acknowledged again: True
```

The first three lines are Section 2 in a live system: after quiet, all three members have applied the same log index, and the applied index never passes the committed index. A follower killed and restarted caught up by replaying the log it had missed. A write acknowledged before the leader was killed survived the election. With one member left, a write was not acknowledged, and neither was a default read: "a default (linearizable) read" is the one the etcd documentation says "must go through the Raft consensus process". The serializable read, the mode that the same page says "may access stale data with respect to quorum", still answered from the lone member [EtcdAPI]. When a second member came back, the majority was restored and writes resumed. The documentation says the same in prose: with a minority of followers failed the cluster keeps going; with a leader failure it takes "about an election timeout" to elect a new one and "no committed writes are ever lost"; with a majority failure it "cannot accept more writes" until a majority is back [EtcdFailures].

## 12. Reads, duplicates and who answers

Reads need less than writes. Schneider points out that knowing the commands lets you weaken the rules. Agreement "can be relaxed for read-only requests when fail-stop processors are being assumed": a request that "does not modify state variables need only be sent to a single nonfaulty state machine replica", because that replica's answer is correct by definition and the request changes nothing [Schneider]. This is the formal version of "read from any replica". Its limit is the one section 2 showed: the replica you ask may be at an earlier applied index, so the answer is correct for some prefix of history, which may not be the latest one. A fast follower is not a fresh follower. PostgreSQL's documentation notes the consequence: with asynchronous replication, "there is always a short window where changes on the primary may not yet be visible on the standby", and an application that writes on the primary and then reads on the standby can see inconsistencies. The same section of the version 19 manual goes on to describe a way to read your own writes on a standby without making replication synchronous, by waiting until the standby has replayed the write's WAL position [PGReplication]. The log makes the staleness precise: a read is as stale as the number of committed entries its replica has not applied. Whether that is acceptable is the subject of Lecture 5.

Duplicates belong in the state. A client that retries can put the same command in the log twice. The log does not know. The state machine must: Raft's rule is that the state machine "tracks the latest serial number processed for each client, along with the associated response", so a repeat gets the stored answer without executing again [Raft]. That puts the dedup table of Lecture 2 inside the replicated state, where every replica has it and every snapshot includes it. A retry that lands on a new leader is therefore still recognized.

Every replica computes the same output, so only one needs to send it. Raft has clients send requests to the leader and the leader reply after the command is committed [Raft]. A client that hears nothing retries, perhaps against a new leader, and the dedup record in the replicated state ensures the answer is the stored one and not a second execution.

## Worked example

All figures come from my simulations and runs; the code is in the blocks above.

1. **Replay.** Three replicas apply an 8-entry log at random speeds. At tick 4 they have applied 3, 7 and 4 entries and hold `{a: 3, b: 5}`, `{a: 3, b: 9, c: 8}` and `{a: 3}`. At tick 6 all hold `{a: 13, b: 9, c: 8}`, digest `fe8881`.
2. **Order.** The log set 10, add 5, multiply 2, add 1 gives 31; swapping the middle two gives 26; the 24 orders give 13 different results. Hypothesis finds that, on one key, only `inc` with `inc` and `del` with `del` commute.
3. **Determinism.** Three replicas reading their own clocks hold three digests; with the leader's stamp they hold one.
4. **Acknowledgment.** A primary that acknowledges before replicating loses 4.88 acknowledged writes per crash on average. A primary that waits for a backup loses none, at 5.00 ms; waiting for the faster of two backups costs 2.50 ms.
5. **A snapshot restored twice.** With copy-on-write `apply`, 2,000 random logs: no counterexample. With in-place `apply`: a log of one `inc` and a snapshot at 0.
6. **A real cluster.** Three etcd members: the same applied index everywhere; 2 of 3 up still accepts 10 of 10 writes; 1 of 3 up accepts none and answers only a serializable read.

The numbers say the same thing three ways: copies stay equal only if order, determinism, the start state and the moment of acknowledgment are all handled.

## Limits and open questions

**Established by the sources:** the state machine replication rule, the two requirements and the failure model; the commuting relaxation; the $t + 1$ count for fail-stop outputs; stable requests and logical clocks as one way to order; Raft's account of the replicated log, the majority rule and sessions with deterministic expiry; PostgreSQL's asynchronous default and its stated loss window; the existence and purpose of `pg_rewind`; etcd's documented behavior in minority, leader and majority failure; salted string hashes in Python.

**Mine:** every figure from the simulations (the replay, the 24 orders, the clock offsets, the 1,000 writes a second and 5 ms lag, the 2,000 crashes); the hash-seed seats; the Hypothesis properties and their findings; the etcd run, which is one version on one machine; the suggestion to compare state digests across replicas; the floating-point warning; the reading that logical-clock ordering stalls on a slow client. They show the shape of each failure, not the rates of a real system.

**Open.** How much of a real service can be made deterministic, and who checks. Replicated services in practice move the nondeterministic work (time, randomness, calls to the outside world) to before the log and keep only deterministic work inside it. How much real code manages to keep that line is an empirical question I cannot answer from these sources. A second open point is the trade between the two ways to replicate (commands or effects): which is better depends on how expensive the command is to recompute and how stable the storage format is, and I opened no source that compares them. What I did not cover: chain replication and other primary-backup variants, and Byzantine agreement; reconfiguration (adding and removing replicas) is the subject of Lecture 8. Each of the others deserves its own lecture; chain replication would change the counts of section 10.

## In practice

**Decisions this informs.**

- *Command or effect.* Ship commands only if you can keep `apply` deterministic and you want every replica to compute. Otherwise ship the effects, and accept that the log is tied to your storage format.
- *Acknowledgment.* Decide per kind of write when it may be acknowledged. A seat hold or a payment: after a majority has it. A counter or a cache: asynchronous is fine, and you accept losing about the write rate times the lag.
- *Cluster size.* Odd, and sized by the failures you must survive: 3 for one, 5 for two. Spread members over failure domains.

**In a code review, look for:** an `apply` that reads a clock, a random generator, an environment variable, a set or dict whose order matters, or calls another service; an `apply` that changes its input; a snapshot written without the index it was taken at; a state kept on disk with a separate, non-atomic record of the applied index; a read served by a follower with no staleness rule; a dedup table kept outside the replicated state.

**Metrics:** the applied index of every replica against the leader's commit index (the lag, in entries and in seconds); a periodic digest of every replica's state at the same applied index; the acknowledged-but-unreplicated window of an asynchronous primary; the time to elect a new leader; the number of members up against the quorum.

**A test worth writing.** Replay the same log through `apply` in fresh processes with different `PYTHONHASHSEED` values and compare digests; take a snapshot at every index and restore it twice; check which command pairs commute before anyone relaxes the order.

**Common mistakes.** Putting `datetime.now()` inside a command. Acknowledging before replicating and calling it "durable". Adding a fourth member to a three-member cluster to "be safer". Reading from a follower and expecting your own write. Writing the state and the applied index in two steps.

## Explain it back

<details><summary>Prompt: Explain state machine replication and the conditions that make replicas stay identical.</summary>

A good explanation covers:
- Copy the commands, not the state: replicas that start in the same state and apply the same commands in the same order end in the same state and give the same outputs.
- The conditions: same initial state (or snapshot), deterministic commands, agreement, order, and a failure model; which of them each later section protects.
- Lag versus split: replicas at different applied indexes hold prefixes of the same history.
- Why the log is the unit: catching up is replaying what you missed, and a snapshot plus the rest of the log equals a full replay.
</details>

<details><summary>Prompt: Why must a state machine be deterministic? Give three sources of nondeterminism and say how to remove them.</summary>

A good explanation covers:
- The same log must produce the same state on every machine; the demonstration of three clocks giving three digests.
- Sources: the clock, random numbers and generated IDs, iteration order of hash-based collections (the PYTHONHASHSEED demo), calls outside the system.
- The fix: decide before logging. The leader stamps the time into the entry; the same device expires sessions deterministically in Raft.
- How to test: replay in fresh processes with different hash seeds and compare digests; compare replicas' digests at the same index in production.
</details>

<details><summary>Prompt: A primary acknowledges a write and then crashes. When is the write lost? What does the old primary do when it returns?</summary>

A good explanation covers:
- Lost when no backup had it: asynchronous replication; in the simulation about 5 acknowledged writes per crash at 1,000 writes a second and 5 ms lag, and loss is about rate times lag.
- Waiting for a backup removes the loss and costs a round trip (5.00 ms for one backup, 2.50 ms for the first of two).
- The old primary holds extra acknowledged entries that conflict with the new history; pg_rewind overwrites them; Raft overwrites uncommitted entries and never acknowledged them.
- Nothing here chooses the primary: two primaries is split brain, which is what majority votes prevent.
</details>

<details><summary>Prompt: How many replicas do you need, and why odd numbers?</summary>

A good explanation covers:
- Schneider: $t + 1$ replicas keep a correct output under fail-stop; the replicas also need to agree on the order, which needs a majority: $2f + 1$ for $f$ failures.
- Quorum is $(n/2) + 1$; 3 tolerates 1, 5 tolerates 2; 4 tolerates 1, like 3.
- What the live cluster did: 2 of 3 up keeps writing; 1 of 3 up refuses writes and linearizable reads, and a serializable read may be stale.
- The assumption that Schneider's fail-stop model hides: perfect detection; Raft needs only a majority and uses timeouts only for liveness.
</details>

## Interview questions

<details><summary>Question: What is state machine replication, and what makes the replicas stay identical?</summary>

Model answer. You replicate a deterministic state machine by sending every replica the same commands in the same order. If every replica starts in the same state, executes the same requests in the same order, each does the same thing and gives the same output (Schneider). So five things must hold: the same start, deterministic commands, agreement (every replica gets every request), order, and a failure model that says what may fail. Lag is not divergence: a replica that has applied fewer entries holds a prefix of the same history. A snapshot at index $k$ plus the log after $k$ equals a full replay, which is how a replica catches up. The simulation showed three replicas at 3, 7 and 4 applied entries all ending at the same digest.

Weak answer: "Every replica has a copy of the data." That describes the result, not how it is kept equal, and says nothing about order or determinism.

Follow-up: How is a snapshot tested? Take a snapshot at every index, restore it twice, and compare with a full replay. A state machine that changes its input fails (the lecture's in-place bug, found with one `inc` command).
</details>

<details><summary>Question: Why does the state machine have to be deterministic? Where does nondeterminism come from, and how do you handle time?</summary>

Model answer. The guarantee "same log, same state" only holds if the same command on the same state gives the same result on every machine. A command that reads the local clock gave three values on three replicas (1000000, 1000003, 999998) and three digests. A command that takes the first item of a set picked three different seats under three Python hash seeds. Other sources: random numbers, generated IDs, process IDs, and calls to outside systems. The fix is to decide before logging: the leader reads the clock once and writes the value into the entry, so the command becomes "set created_at to 1000000". Raft does the same to expire client sessions, using the leader's time carried in the log. I test it by replaying the same log in fresh processes with different hash seeds and comparing digests.

Weak answer: "Use synchronized clocks on all replicas." Clocks differ by an unknown amount, and the hash-order problem has nothing to do with clocks.

Follow-up: Does shipping effects (as PostgreSQL does) avoid this? Yes, the primary decides what happened and standbys copy the result; the price is that only the primary computes and the log is tied to the storage format.
</details>

<details><summary>Question: The replicas all receive every command. Why is that not enough, and who decides the order?</summary>

Model answer. Order is part of the input. Set 10, add 5, multiply by 2, add 1 gives 31; swapping the middle two gives 26; over all 24 orders there are 13 results. Only commuting commands can be reordered safely, and on one key only `inc` with `inc` and `del` with `del` commute, so systems order everything. Schneider's requirement is unique identifiers and a total order, with each replica taking the next stable request. Three ways: a single sequencer (a leader assigns positions, as Raft's log index does); logical clocks with stability, which stalls when one client is silent, because the replica cannot know nothing smaller will arrive; or consensus on each slot, which survives a failed leader (Lecture 4).

Weak answer: "Timestamp the commands and sort them." Wall-clock timestamps from different machines do not order anything (Lecture 1), and even logical timestamps need a rule for when it is safe to apply.

Follow-up: Could you let replicas apply commuting commands in different orders? Yes, Schneider allows it, at the price of being right about every pair of commands, forever.
</details>

<details><summary>Question: Compare asynchronous and synchronous replication. What do you lose when the primary crashes?</summary>

Model answer. Asynchronous: the primary acknowledges at once, so a crash loses the acknowledged writes no backup has yet; PostgreSQL's manual says the loss is proportional to the replication delay. In my simulation at 1,000 writes a second and 5 ms lag: about 5 writes per crash (4.88 mean, 99th percentile 10). Synchronous: wait for a backup, lose none, pay a round trip (5.00 ms mean for one backup; waiting for the first of two backups, a majority of three, cost 2.50 ms). Locks stay held during the wait. The choice is per kind of write: payments and holds after a majority, counters and caches asynchronous. After an asynchronous failover the old primary has acknowledged entries the new one lacks; they are overwritten when it returns (pg_rewind).

Weak answer: "Synchronous is always better because it is safer." It costs a round trip on every commit and holds locks while it waits.

Follow-up: Why does a majority wait lose nothing? Any majority contains a server holding every committed write, so a candidate that needs a majority of votes, and is not behind the voter, must hold it too (Lecture 4).
</details>

<details><summary>Question: How many replicas do you need to tolerate $f$ failures? Why do clusters have odd sizes?</summary>

Model answer. To keep one correct copy under fail-stop, $f + 1$ replicas suffice (Schneider), but the replicas must also agree on the order of commands without a trusted orderer, and that needs a majority: $2f + 1$ members, quorum $(n/2) + 1$. Three members tolerate one failure, five tolerate two. A fourth member raises the quorum to three and still tolerates one failure, so it adds a machine that can fail and no tolerance; etcd's FAQ says an odd-size cluster tolerates the same failures as an even-size one with fewer nodes. In my run of three etcd members, 2 of 3 up kept accepting writes, and 1 of 3 up accepted none. With Byzantine failures the output vote needs $2t + 1$ replicas.

Weak answer: "More replicas is always safer." Beyond the majority rule, extra members add load, latency and a larger quorum.

Follow-up: What does Schneider's fail-stop model assume that real networks do not give you? That a failure can be detected. Raft needs only a majority and uses timeouts for liveness, not safety.
</details>

<details><summary>Question: The leader crashes while a client's write is in flight. What can have happened to the write, and what should the client do?</summary>

Model answer. Three cases. The entry was committed (a majority had it): it is never lost, the new leader has it, and the client may see a timeout although the write happened. The entry was on the old leader only: the new leader can rewrite it, so the write is lost, and it was never acknowledged. The entry is on some followers but not committed: it may commit or be overwritten, depending on who wins the election. etcd's documentation says writes sent to the old leader but not yet committed may be lost and that no committed writes are ever lost. So the client cannot tell from the timeout; it retries with a serial number, and the state machine, which holds a session table in the replicated state, answers a repeat from the stored response (Raft; Lecture 2). In my etcd run, a write acknowledged before the leader was killed was still readable after the election.

Weak answer: "The client retries and it works." A retry without a stored serial number can execute the command twice.

Follow-up: Why must session expiry be deterministic? Replicas that expire a session at different times would filter out different duplicates and diverge; the leader's time carried in the log gives every replica the same input.
</details>

<details><summary>Question: Replicate by shipping commands or by shipping the log of changes? When do you read from a follower?</summary>

Model answer. Shipping commands (state machine replication) makes every replica compute and requires determinism; it suits small deterministic commands and consensus-based services. Shipping effects (PostgreSQL's WAL shipping) lets the primary decide and standbys copy block changes: no determinism requirement, but only the primary computes and the log is tied to the storage format. Reads: Schneider allows a read-only request to go to a single replica, but that replica may be at an earlier applied index, so the answer is right for some prefix and may be stale. PostgreSQL's manual notes the short window on asynchronous standbys and describes waiting for a WAL position to read your own writes. In etcd, reads are linearizable by default through Raft, and a serializable read from a lone member answered but may be stale.

Weak answer: "Read from any replica; they are all the same." They are the same only once caught up.

Follow-up: How would you give a user read-your-writes from a follower? Carry the commit position of their write and read from a replica whose applied position has passed it, or route that user to the primary for a short time.
</details>

## Check yourself

<details><summary>Why is it enough to send replicas the same commands rather than the same state?</summary>If each replica starts in the same state and runs the same commands in the same order with deterministic code, it must reach the same state. The commands are small, and a replica that fell behind can catch up by replaying the commands it missed. Copying the state would need the whole state, or a diff against a state the replica may not have.</details>

<details><summary>Four commands are applied in two different orders and give 31 and 26. What does this show about replication?</summary>Agreement on the set of commands is not enough: replicas must also agree on their order. Over all 24 orders of those four commands there were 13 different final states. A replicated system therefore needs a single agreed order for the log, not just delivery of every command to every replica.</details>

<details><summary>A command says "set created_at to the current time". Why does this split the replicas, and how is it fixed?</summary>Each replica reads its own clock, and the clocks differ by a few milliseconds, so each stores a different value. The fix is for the leader to read the clock once and put that value into the log entry. The command then carries the value, and every replica applies the same one.</details>

<details><summary>A primary acknowledges a write and crashes. When can the write be lost?</summary>When it acknowledged before any backup had it, which is what asynchronous replication does. In my simulation that lost about five acknowledged writes per crash at 1,000 writes a second and 5 ms of lag. If the primary waits until a backup has the write, the write survives a primary crash at the price of that wait.</details>

<details><summary>A replica has applied 3 of 8 entries and another has applied 7. Has either diverged?</summary>No. Both states are results of a prefix of the same log, so they differ only in how far each has applied. Divergence would mean two different logs or a non-deterministic command. The slower replica will reach the same state when it catches up.</details>

## References
