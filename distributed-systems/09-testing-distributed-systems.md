---
format: 2
course: distributed-systems
order: 9
slug: testing-distributed-systems
title: Testing distributed systems
promise: Say what a test of a distributed system can and cannot prove, and find real bugs four ways. Check a protocol design exhaustively with a model checker you can read in one sitting and with TLA+, replay a failing run from its seed, record and check a history from a real cluster under injected faults, and let Hypothesis shrink a failing program. Then choose which tool answers which question.
visibility: public
video: false
minutes: 70
objectives:
  - Explain why a passing random test of a distributed system is weak evidence, and what each of four methods can and cannot prove.
  - Write and use a small explicit-state model checker, and read the counterexample it returns for two-phase commit and for Raft's single-server membership change.
  - Describe a TLA+ specification and what the TLC model checker reports, and say what it does not tell you about the code.
  - Run a deterministic simulation from a seed, find a stale read with it and replay it exactly.
  - Record a history from a real etcd cluster under faults, check it, and say what a pass does and does not prove.
prerequisites: [consensus-and-raft, consistency-models, distributed-transactions, recovery-and-operations]
sources:
  - { id: AWS, title: "Newcombe, Rath, Zhang, Munteanu, Brooker, Deardeuff, Use of Formal Methods at Amazon Web Services (29 September 2014)", url: "https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf", used_for: "the account of TLA+ and TLC at Amazon: what model checking found, why testing the code misses design errors, and what the specification does not prove" }
  - { id: TLAtools, title: "TLA+ tools, release v1.7.4 (tla2tools.jar; TLC version 2.19 of 08 August 2024), github.com/tlaplus/tlaplus (jar opened and run 2026-11-26)", url: "https://github.com/tlaplus/tlaplus/releases/tag/v1.7.4", used_for: "the model checker I ran on the two specifications, on Java 1.8.0_451" }
  - { id: RaftTLA, title: "Ongaro, raft.tla: TLA+ specification of Raft (README read 2026-11-26)", url: "https://github.com/ongardie/raft.tla", used_for: "the published TLA+ specification of Raft and where its proof and specification are described" }
  - { id: Bug2015, title: "Ongaro, bug in single-server membership changes (raft-dev mailing list, 2015-07-10; read 2026-11-26)", url: "https://groups.google.com/g/raft-dev/c/t4xj6dJTP6E", used_for: "the bug that the lecture's model checker finds, its scope and its fix" }
  - { id: FDB, title: "FoundationDB 8.0.1 documentation, Simulation and Testing (read 2026-11-26)", url: "https://apple.github.io/foundationdb/testing.html", used_for: "deterministic simulation of a whole cluster in one thread, repeatability, the failure modes it injects" }
  - { id: JepsenEtcd, title: "Kingsbury, Jepsen: etcd 3.4.3 (2020-01-30)", url: "https://jepsen.io/analyses/etcd-3.4.3", used_for: "the method (workloads, faults, checkers) and results of a published fault-injecting test of etcd; the stated limit of the method" }
  - { id: Elle, title: "Kingsbury and Alvaro, Elle: Inferring Isolation Anomalies from Experimental Observations (arXiv 2003.10554, 2020)", url: "https://arxiv.org/abs/2003.10554", used_for: "a checker that infers a dependency graph from histories; the properties the authors want from a checker" }
  - { id: HypStateful, title: "Hypothesis documentation, Stateful tests (6.x, read 2026-11-26)", url: "https://hypothesis.readthedocs.io/en/latest/stateful.html", used_for: "rule-based state machines, invariants, and the shrunk failing program" }
  - { id: Hypothesis, title: "Hypothesis 6.170.17 documentation and the docstring of hypothesis.find in that release", url: "https://hypothesis.readthedocs.io/en/latest/reference/api.html", used_for: "find returns the minimal value that satisfies a predicate; given and settings" }
  - { id: Ongaro14, title: "Ongaro, Consensus: Bridging Theory and Practice (Stanford PhD dissertation, 2014), section 4.1", url: "https://web.stanford.edu/~ouster/cgi-bin/papers/OngaroPhD.pdf", used_for: "the single-server membership change rule the model implements" }
checked: 2026-11-26
---

## In brief

A bridge is tested in two ways. Engineers load a model of it to find where it bends, and they calculate every load case the drawings allow. Nobody checks a bridge by driving a few thousand cars over it and declaring it safe, because the failure they fear is a rare combination of loads that a few thousand ordinary crossings will not contain.

A distributed system has the same problem, with a harder version of rarity. The bug is a particular order of events: a leader pauses, another is elected, a message arrives late, a member restarts. A test that runs the system and checks the answers samples a tiny part of the space of orders. Lecture 4 ran 3,000 random schedules against a Raft with its key safety rule removed, and every one passed.

This lecture shows four ways to look harder, each on a real bug from the course. A model checker, which you write here in 20 lines, visits every state of a small model and returns the shortest path to a violation: it finds the 2015 bug in Raft's membership change in six steps, and finds no violation with the fix in any run of up to eight steps, a bounded check and not a proof. TLA+ does the same on a written specification, and I ran its checker. A deterministic simulation drives the real code from a seed, so a failing run can be replayed exactly. A fault-injecting history check records what clients saw from a real etcd cluster while members were killed and paused, and checks it with lecture 5's checker. Property-based testing with Hypothesis gets a failing program and shrinks it. None of them proves the code correct, and the lecture says what each does prove.

Where the analogy breaks: a bridge model has the same physics as the bridge. A model of a protocol is another program, written by the same people who may have the same blind spot, and the question "does the code do what the model does" has no free answer.

## 1. What a test can prove, and why these bugs hide

A test runs a program on some inputs and checks the answers. It can show that a bug exists. It cannot show that no bug exists, unless it covers every input; for a function of two small integers it can, for a cluster it cannot. Kyle Kingsbury, whose Jepsen tests are the best known fault-injecting tests, ends his etcd report with the same limit: "we can prove the presence of bugs, but not their absence" [JepsenEtcd].

Two kinds of property are tested. A **safety** property says something bad never happens: two leaders in one term, a committed entry lost, a read older than an acknowledged write. A **liveness** property says something good eventually happens: a request is answered, a leader is elected. Safety fails in one finite run and a test can see it. Liveness fails only in an infinite run, so a test can only see "nothing happened for a long time". Most of this lecture is about safety.

Why do distributed bugs hide? Because the bug is not in a value; it is in an order. Lecture 4's Figure 8 needs a leader to crash at one moment, another to win a term and write without replicating, a restart, and an election in the right order. Its random test of 3,000 schedules of 400 steps passed with the rule removed and with the rule kept, 0 of 3,000 each. The authors of a large industrial use of formal methods say the same about code: they found "testing the code is inadequate as a method to find subtle errors in design, as the number of reachable states of the code is astronomical" [AWS]. They also write that human intuition is poor at estimating the probability of "extremely rare" combinations of events at the scale of millions of requests per second [AWS].

The four methods differ in what they search and how.

| Method | What it searches | What a pass means |
|---|---|---|
| Property test (section 7) | random inputs to a function or random programs of actions | no failure in this many random tries |
| Model checker (sections 2 to 4) | every state of a small model of the design | the design has no violation within the model's bounds |
| Deterministic simulation (section 5) | seeded random runs of the real code on a simulated network and clock | no failure in these seeds |
| History check on a real system (section 6) | one real run with faults | this run is allowed by the model |

Only the model checker is exhaustive, and only of a model. Every other row is a sample. The skill is knowing which sample answers which question.

## 2. Model checking: visit every state

A **model** is a description of a system as states and steps. A state is the values of all the variables. A step is an action that is allowed in a state and gives a new state. A model of a protocol has few states if you keep it small: three resource managers, four servers, terms up to three. A **model checker** explores every state reachable from the start by every sequence of steps, and checks an **invariant** (a condition that must hold in every state) in each. If one fails, it returns the sequence of steps that led there. Because it searches breadth first, the sequence is a shortest one, which makes it easy to read.

The program below is the whole checker. The model is two-phase commit (lecture 6): three resource managers that vote and a coordinator that decides. The invariant is atomicity: no manager has committed while another has aborted. The first run has the correct coordinator, which commits only when all three have voted. The second has a bug I put in on purpose: the coordinator commits as soon as one manager has voted.

```python
# A model checker in 20 lines: breadth-first search over every reachable state, with invariants and a shortest counterexample.
from collections import deque

def explore(init, actions, invariants, max_depth=None):
    """init: a hashable state. actions(state) yields (label, next state). invariants: {name: function(state) -> bool}.
    max_depth: stop expanding states that are this many steps from the start (None: search until nothing new is reachable).
    Returns (distinct states seen, name of the broken invariant or None, the labels of a shortest path to it)."""
    seen = {init: None}                                   # state -> (previous state, label of the action that led here, steps from the start)
    queue = deque([init])
    while queue:
        state = queue.popleft()
        depth = seen[state][2] if seen[state] else 0
        if depth == max_depth:
            continue
        for label, nxt in actions(state):
            if nxt in seen:
                continue
            seen[nxt] = (state, label, depth + 1)
            broken = next((name for name, holds in invariants.items() if not holds(nxt)), None)
            if broken:
                path, cur = [], nxt
                while seen[cur]:
                    path.append(seen[cur][1]); cur = seen[cur][0]
                return len(seen), broken, path[::-1]
            queue.append(nxt)
    return len(seen), None, []

# Two-phase commit (lecture 6) with three resource managers, the same model as the TLA+ one below.
RM = range(3)
def two_phase(buggy):
    # state: (each resource manager's state, the coordinator's state, which managers the coordinator heard from, messages sent)
    init = (("working",) * 3, "init", frozenset(), frozenset())
    def actions(s):
        rm, tm, heard, msgs = s
        set_rm = lambda r, v: rm[:r] + (v,) + rm[r + 1:]
        for r in RM:
            if rm[r] == "working":
                yield f"RM{r} prepares", (set_rm(r, "prepared"), tm, heard, msgs | {("Prepared", r)})
                yield f"RM{r} aborts by itself", (set_rm(r, "aborted"), tm, heard, msgs)
            if ("Commit",) in msgs: yield f"RM{r} gets Commit", (set_rm(r, "committed"), tm, heard, msgs)
            if ("Abort",) in msgs: yield f"RM{r} gets Abort", (set_rm(r, "aborted"), tm, heard, msgs)
            if tm == "init" and ("Prepared", r) in msgs: yield f"TM hears RM{r}", (rm, tm, heard | {r}, msgs)
        if tm == "init":
            if (len(heard) > 0) if buggy else (len(heard) == 3):
                yield "TM commits", (rm, "committed", heard, msgs | {("Commit",)})
            yield "TM aborts", (rm, "aborted", heard, msgs | {("Abort",)})
    atomic = lambda s: not any(s[0][a] == "aborted" and s[0][b] == "committed" for a in RM for b in RM)
    return init, actions, {"no manager commits while another aborted": atomic}

for buggy in (False, True):
    states, broken, path = explore(*two_phase(buggy))
    print(f"coordinator commits {'when ONE manager has voted' if buggy else 'when ALL managers have voted'}: {states} distinct states, " + (f"violated: {broken}" if broken else "invariant holds"))
    for step in path: print("   ", step)
```

Output:

```text
coordinator commits when ALL managers have voted: 288 distinct states, invariant holds
coordinator commits when ONE manager has voted: 161 distinct states, violated: no manager commits while another aborted
    RM0 prepares
    TM hears RM0
    RM1 aborts by itself
    TM commits
    RM0 gets Commit
```

The correct model has 288 distinct states and the invariant holds in every one. The checker did not run the protocol many times; it visited each reachable state once. The buggy model fails, and the checker prints the shortest path to the failure, five steps. Manager 0 prepares and the coordinator hears it, manager 1 decides by itself to abort, the coordinator commits on the strength of one vote, and manager 0 receives the commit. A reader of the code could miss it, and so could a test: it needs the abort of manager 1 to come between the vote of manager 0 and the commit, one order among several.

![[diagram: 09-counterexample | The shortest path to a state that breaks atomicity in the buggy two-phase commit model, five steps. Output of the block above.]]

Two things limit what this proves, and both are the model's. The model has three managers. A bug that needs five managers is invisible, so a model checker's claim is "no violation within these bounds". Practitioners rely on the fact that most protocol bugs show up in small instances, and that is an experience, not a theorem. And the model leaves things out: this one has no crashes and no lost messages. Adding them adds states.

## 3. A real bug on four servers: the 2015 membership change

Lecture 8 described a bug in Raft's single-server membership change that was found by hand and reported in 2015 [Bug2015]. Here it is found by a program. The model below is a reduction of the dissertation's rule [Ongaro14] to what the bug needs, and it is mine, not a published specification. The state is each server's term, log, whether it believes it leads, its commit index, and a record of every entry ever committed. A log entry is a term and a configuration. The steps are an election (a majority of the candidate's latest configuration must vote, and a voter's log may not be more up to date than the candidate's), a leader appending a configuration that differs by one server, and a leader sending its log to another server, after which it counts acknowledgements and may commit. The invariant is Leader Completeness: a leader of a later term holds every entry committed earlier. The block continues the model checker above; run them as one file.

I simplified in three ways that matter. A "send" copies the whole log, as a series of messages would. The leader counts the acknowledgement at once, which leaves out an acknowledgement that arrives late. And terms stop at 3 and logs at 4 entries. The model has two rules for when a leader may append a configuration: the dissertation's (the previous change is committed) and the 2015 fix (also: the leader has committed an entry of its own term).

```python
# continues the first program of this lecture (the model checker): run them as one file
# Raft single-server membership changes (lecture 8, section 4), reduced to what the 2015 bug needs: terms, elections, configuration entries,
# sending the log, committing. Servers S1..Sn, the first `initial` of them in the starting configuration; one more server may be added.
# A log entry is (term, configuration); a configuration is a bit mask of servers. An election appends an entry of its own term (the no-op).
# Simplifications: a "send" copies the whole log, as a series of AppendEntries would, and the leader counts the acknowledgement at once.
from itertools import combinations

def membership(initial, fixed, max_term=3, max_log=4):
    N = initial + 1
    ALL = range(N)
    size = lambda cfg: bin(cfg).count("1")
    names = lambda cfg: "{" + ",".join(f"S{i+1}" for i in ALL if cfg >> i & 1) + "}"
    majority = lambda cfg, group: 2 * sum(1 for i in group if cfg >> i & 1) > size(cfg)
    config = lambda log: log[-1][1]                                       # a server uses the latest configuration in its log, committed or not
    def last_change(log):                                                 # index of the newest entry that changed the configuration
        return max([1] + [i + 1 for i in range(1, len(log)) if log[i][1] != log[i - 1][1]])
    C0 = (1 << initial) - 1
    # state: (term of each server, log of each, believes it is leader, commit index of each, ghost = every entry ever committed with the term it was committed in)
    init = ((0,) * N, tuple(((0, C0),) if i < initial else () for i in ALL), (False,) * N, tuple(1 if i < initial else 0 for i in ALL), ((0, C0, 0),))
    put = lambda tup, i, v: tup[:i] + (v,) + tup[i + 1:]

    def actions(s):
        term, log, lead, commit, ghost = s
        for c in ALL:                                                     # S(c+1) starts an election in a later term
            if not log[c] or len(log[c]) >= max_log: continue
            for t in range(term[c] + 1, max_term + 1):
                may_vote = [v for v in ALL if v != c and term[v] < t and (log[v][-1][0] if log[v] else 0, len(log[v])) <= (log[c][-1][0], len(log[c]))]
                for k in range(len(may_vote) + 1):
                    for votes in combinations(may_vote, k):
                        group = {c, *votes}
                        if not majority(config(log[c]), group): continue
                        yield (f"S{c+1} wins term {t} with votes {names(sum(1 << g for g in group))}",
                               (tuple(t if i in group else term[i] for i in ALL), put(log, c, log[c] + ((t, config(log[c])),)),
                                tuple(i == c or (lead[i] and i not in group) for i in ALL), commit, ghost))
        for l in ALL:
            if not lead[l]: continue
            may_change = len(log[l]) < max_log and last_change(log[l]) <= commit[l]          # the rule of the dissertation: the previous change is committed
            if fixed:                                                                         # the fix of 2015: and the leader has committed an entry of its own term
                may_change = may_change and any(e[0] == term[l] for e in log[l][:commit[l]])
            if may_change:
                for x in ALL:                                             # add or remove one server
                    if config(log[l]) ^ (1 << x):
                        yield f"S{l+1} appends configuration {names(config(log[l]) ^ (1 << x))}", (term, put(log, l, log[l] + ((term[l], config(log[l]) ^ (1 << x)),)), lead, commit, ghost)
            for f in ALL:                                                 # S(l+1) sends its log to S(f+1)
                if f == l or term[f] > term[l]: continue
                keep = len(log[f]) > len(log[l]) and log[f][:len(log[l])] == log[l]
                nlog, nterm, nlead = put(log, f, log[f] if keep else log[l]), put(term, f, term[l]), put(lead, f, False)
                ncommit, nghost = (commit if keep else put(commit, f, commit[l])), ghost
                for i in range(len(log[l]), commit[l], -1):               # the leader commits the highest entry of its own term held by a majority
                    if log[l][i - 1][0] != term[l]: continue
                    have = {x for x in ALL if nlog[x][:i] == log[l][:i] and nterm[x] <= term[l]}
                    if majority(config(log[l]), have):
                        ncommit = put(ncommit, l, i)
                        mine = tuple(e[:2] for e in nghost[:i])
                        nghost = ((-1, -1, -1),) if mine != log[l][:len(mine)] else nghost + tuple(e + (term[l],) for e in log[l][len(nghost):i])
                        break
                if (nterm, nlog, nlead, ncommit, nghost) != s:
                    yield f"S{l+1} sends its log to S{f+1}", (nterm, nlog, nlead, ncommit, nghost)

    def committed_entries_survive(s):    # Leader Completeness: a leader of a later term holds every entry committed earlier; two different commits at one index also fail
        term, log, lead, commit, ghost = s
        return ghost[0][0] != -1 and all(k < len(log[i]) and log[i][k] == g[:2] for i in ALL if lead[i] for k, g in enumerate(ghost) if term[i] > g[2])
    return init, actions, {"committed entries survive": committed_entries_survive}

# the fix on 4 servers has too many states to exhaust here, so it is searched to a depth: every run of at most 8 steps (the bug needs 6)
for initial, fixed, depth in ((4, False, None), (4, True, 8), (3, False, None)):
    states, broken, path = explore(*membership(initial, fixed), max_depth=depth)
    scope = "searched to depth %d" % depth if depth else "searched until nothing new is reachable"
    print(f"{initial} servers, {'with the fix' if fixed else 'rule of the dissertation'}, {scope}: {states:,} distinct states, " + (f"VIOLATED: {broken}" if broken else "no violation"))
    for step in path: print("   ", step)
```

Output:

```text
4 servers, rule of the dissertation, searched until nothing new is reachable: 381,413 distinct states, VIOLATED: committed entries survive
    S1 wins term 1 with votes {S1,S2,S3}
    S2 wins term 2 with votes {S2,S3,S4}
    S1 appends configuration {S1,S3,S4}
    S1 wins term 3 with votes {S1,S3}
    S2 appends configuration {S2,S3,S4}
    S2 sends its log to S4
4 servers, with the fix, searched to depth 8: 1,982,105 distinct states, no violation
3 servers, rule of the dissertation, searched until nothing new is reachable: 1,013,283 distinct states, no violation
```

Read the output. With four servers and the dissertation's rule, the checker finds a violation after visiting 381,413 states, and the path has six steps. Server 1 wins term 1. Server 2 wins term 2 with the votes of servers 2, 3 and 4. Server 1, which has not heard of term 2, appends the configuration without server 2. Server 1 then wins term 3 with the votes of servers 1 and 3, which are a majority of its configuration. Server 2, still leader of term 2, appends the configuration without server 1, sends it to server 4 and commits it with servers 2 and 4, a majority of its configuration. Server 1 now leads without the entry that was committed. The mail has this as its third counter-example, two removals from a four-server cluster [Bug2015]. The model has one spare server, so it can also express the first counter-example (an add against a remove) but not the second, which adds two different servers. The program found the bug without being told what to look for.

![[diagram: 09-two-quorums | Two majorities that share no server: the votes that elected S1 in term 3 and the acknowledgements that committed an entry for S2 in term 2. Found by the model checker in six steps.]]

The second line is the check of the fix, and it is a bounded result, not a proof. The space with the fix is too large to exhaust here. In a one-off run of the same search, not printed, the number of states discovered by the end of each step was 12,891 at step 4, 199,149 at step 6, 1,982,105 at step 8 and 6,785,165 at step 10, and I stopped before the end. So the block searches to depth 8: every run of at most eight steps, which is two steps beyond what the bug needs. No violation was found among those 1,982,105 states. The claim is that no run that short breaks the invariant. A bug that needs longer runs, more terms or a bigger log is outside it, and the mail's own statement is that membership changes had no formal safety proof when the bug was reported [Bug2015].

The third line is the condition the mail gives: the bug needs a cluster that starts with an even number of servers. With three servers, searched until nothing new is reachable (1,013,283 states), the checker finds no violation in the dissertation's rule. That agrees with lecture 8's count of rival one-server changes: 0 of 10 pairs with disjoint majorities for three servers and 15 of 15 for four.

## 4. TLA+ and TLC: the same idea in a specification language

Writing the model as a Python generator works, and it ties the model to code you can step through. **TLA+** is a language for writing the same thing in a form meant for exhaustive checking: variables, an initial predicate, a next-state relation written as a disjunction of actions, and invariants. Its checker, **TLC**, explores every reachable state and reports an invariant violation with a trace. Amazon's engineers describe the TLC model checker as a tool that takes a specification and "exhaustively checks the desired correctness properties across all of the possible execution traces", and report using TLA+ on 10 large real-world systems, in every case finding subtle bugs they were sure they would not have found otherwise or gaining the confidence to optimize; one bug, in DynamoDB, had a shortest trace of 35 steps [AWS]. The published specification of Raft itself is Ongaro's `raft.tla`, described in the dissertation's chapter 8 and appendix B [RaftTLA].

I ran TLC for real. The tools release is v1.7.4 (TLC version 2.19 of 08 August 2024) on Java 1.8.0_451, one worker [TLAtools]. The block below holds two small specifications as strings, writes each to a file with a configuration, runs TLC, and prints what it reports. The first is the two-phase commit model of section 2, in TLA+. The second is a model of a leader's read, about 25 lines: servers have terms and a value; an election bumps the terms of a majority; a write commits through a majority; a read at a leader returns its value, and the invariant says no read is older than a committed write. Its constant `Confirm` switches the heartbeat round of lecture 4's ReadIndex on or off. In this model a server's value counts only committed writes, so a new leader always holds every committed write: ReadIndex's first step cannot matter here, and the model checks only the heartbeat round. Sections 5 and 7 find the new-leader case in code. Set `TLA2TOOLS` to the jar and put `java` on the path; the block does not use the network.

```python
# Two small TLA+ specifications checked with TLC 2.19 (tla2tools.jar of the TLA+ tools release v1.7.4, github.com/tlaplus/tlaplus/releases/tag/v1.7.4).
# Set TLA2TOOLS to the jar and have java (version 8 or later) on the PATH. Nothing here touches the network.
import os, re, subprocess, tempfile

TWO_PHASE = r"""---- MODULE TwoPhase ----
EXTENDS FiniteSets
CONSTANTS RM, Buggy
VARIABLES rmState, tmState, tmPrepared, msgs
vars == <<rmState, tmState, tmPrepared, msgs>>
Init == /\ rmState = [r \in RM |-> "working"] /\ tmState = "init" /\ tmPrepared = {} /\ msgs = {}
RMPrepare(r) == /\ rmState[r] = "working" /\ rmState' = [rmState EXCEPT ![r] = "prepared"]
                /\ msgs' = msgs \cup {[type |-> "Prepared", rm |-> r]} /\ UNCHANGED <<tmState, tmPrepared>>
RMChooseToAbort(r) == /\ rmState[r] = "working" /\ rmState' = [rmState EXCEPT ![r] = "aborted"] /\ UNCHANGED <<tmState, tmPrepared, msgs>>
RMRcvCommit(r) == /\ [type |-> "Commit"] \in msgs /\ rmState' = [rmState EXCEPT ![r] = "committed"] /\ UNCHANGED <<tmState, tmPrepared, msgs>>
RMRcvAbort(r) == /\ [type |-> "Abort"] \in msgs /\ rmState' = [rmState EXCEPT ![r] = "aborted"] /\ UNCHANGED <<tmState, tmPrepared, msgs>>
TMRcvPrepared(r) == /\ tmState = "init" /\ [type |-> "Prepared", rm |-> r] \in msgs /\ tmPrepared' = tmPrepared \cup {r} /\ UNCHANGED <<rmState, tmState, msgs>>
TMCommit == /\ tmState = "init" /\ IF Buggy THEN tmPrepared # {} ELSE tmPrepared = RM
            /\ tmState' = "committed" /\ msgs' = msgs \cup {[type |-> "Commit"]} /\ UNCHANGED <<rmState, tmPrepared>>
TMAbort == /\ tmState = "init" /\ tmState' = "aborted" /\ msgs' = msgs \cup {[type |-> "Abort"]} /\ UNCHANGED <<rmState, tmPrepared>>
Next == TMCommit \/ TMAbort \/ \E r \in RM : TMRcvPrepared(r) \/ RMPrepare(r) \/ RMChooseToAbort(r) \/ RMRcvCommit(r) \/ RMRcvAbort(r)
Spec == Init /\ [][Next]_vars
Consistent == \A r1, r2 \in RM : ~(rmState[r1] = "aborted" /\ rmState[r2] = "committed")
===="""

READ_INDEX = r"""---- MODULE ReadIndex ----
EXTENDS Naturals, FiniteSets
CONSTANTS S, MaxTerm, MaxVal, Confirm
VARIABLES term, leader, val, committed, stale
vars == <<term, leader, val, committed, stale>>
Majority(Q) == 2 * Cardinality(Q) > Cardinality(S)
Init == /\ term = [s \in S |-> 0] /\ leader = [s \in S |-> FALSE] /\ val = [s \in S |-> 0] /\ committed = 0 /\ stale = FALSE
Elect(s) == \E t \in 1..MaxTerm, Q \in SUBSET S :
    /\ s \in Q /\ Majority(Q) /\ \A q \in Q : term[q] < t /\ val[q] <= val[s]
    /\ term' = [q \in S |-> IF q \in Q THEN t ELSE term[q]]
    /\ leader' = [q \in S |-> IF q \in Q THEN q = s ELSE leader[q]] /\ UNCHANGED <<val, committed, stale>>
Write(s) == \E Q \in SUBSET S :
    /\ leader[s] /\ s \in Q /\ Majority(Q) /\ \A q \in Q : term[q] <= term[s] /\ val[s] < MaxVal
    /\ val' = [q \in S |-> IF q \in Q THEN val[s] + 1 ELSE val[q]] /\ committed' = val[s] + 1
    /\ term' = [q \in S |-> IF q \in Q THEN term[s] ELSE term[q]]
    /\ leader' = [q \in S |-> IF q \in Q /\ q # s THEN FALSE ELSE leader[q]] /\ UNCHANGED stale
Read(s) == /\ leader[s]
    /\ (Confirm => \E Q \in SUBSET S : Majority(Q) /\ \A q \in Q : term[q] <= term[s])
    /\ stale' = (stale \/ val[s] < committed) /\ UNCHANGED <<term, leader, val, committed>>
Next == \E s \in S : Elect(s) \/ Write(s) \/ Read(s)
Spec == Init /\ [][Next]_vars
NoStaleRead == ~stale
===="""

def tlc(module, spec, constants, invariant, name):
    work = tempfile.mkdtemp()
    open(os.path.join(work, module + ".tla"), "w").write(spec)
    cfg = "SPECIFICATION Spec\nINVARIANT " + invariant + "\nCONSTANTS\n" + "\n".join(f"  {k} = {v}" for k, v in constants.items()) + "\n"
    open(os.path.join(work, module + ".cfg"), "w").write(cfg)
    out = subprocess.run(["java", "-cp", os.environ["TLA2TOOLS"], "tlc2.TLC", "-workers", "1", "-deadlock", "-metadir", os.path.join(work, "states"), module], cwd=work, capture_output=True, text=True).stdout
    distinct = re.search(r"(\d+) distinct states found", out).group(1)
    if "is violated" in out:
        steps = re.findall(r"^State (\d+):", out, re.M)
        print(f"{name:34s} invariant {invariant} VIOLATED; error trace of {len(steps)} states; {distinct} distinct states when it stopped")
        return out
    print(f"{name:34s} invariant {invariant} holds in all {distinct} distinct states")
    return out

tlc("TwoPhase", TWO_PHASE, {"RM": "{r1, r2, r3}", "Buggy": "FALSE"}, "Consistent", "two-phase commit, 3 resource managers")
tlc("TwoPhase", TWO_PHASE, {"RM": "{r1, r2, r3}", "Buggy": "TRUE"}, "Consistent", "  coordinator commits on first vote")
tlc("ReadIndex", READ_INDEX, {"S": "{s1, s2, s3}", "MaxTerm": "2", "MaxVal": "2", "Confirm": "TRUE"}, "NoStaleRead", "leader read, heartbeat round kept")
trace = tlc("ReadIndex", READ_INDEX, {"S": "{s1, s2, s3}", "MaxTerm": "2", "MaxVal": "2", "Confirm": "FALSE"}, "NoStaleRead", "  heartbeat round removed")
print("\nthe error trace of the last run (values listed for s1, s2, s3):")
short = lambda v: ",".join(x.split(":>")[1].strip() for x in v.strip("()").split("@@")).replace("TRUE", "T").replace("FALSE", "F")
for block in re.split(r"^State \d+: ", trace, flags=re.M)[1:]:
    action = re.match(r"<(\w+)", block).group(1)
    f = {k: v for k, v in re.findall(r"^/\\ (\w+) = (.*)$", block, re.M)}
    print(f"  {action:8s} term {short(f['term']):6s} leader {short(f['leader']):6s} val {short(f['val']):6s} committed {f['committed']}")
```

Output:

```text
two-phase commit, 3 resource managers invariant Consistent holds in all 288 distinct states
  coordinator commits on first vote invariant Consistent VIOLATED; error trace of 6 states; 158 distinct states when it stopped
leader read, heartbeat round kept  invariant NoStaleRead holds in all 199 distinct states
  heartbeat round removed          invariant NoStaleRead VIOLATED; error trace of 5 states; 162 distinct states when it stopped

the error trace of the last run (values listed for s1, s2, s3):
  Initial  term 0,0,0  leader F,F,F  val 0,0,0  committed 0
  Elect    term 1,1,0  leader T,F,F  val 0,0,0  committed 0
  Elect    term 1,2,2  leader T,T,F  val 0,0,0  committed 0
  Write    term 1,2,2  leader T,T,F  val 0,1,1  committed 1
  Read     term 1,2,2  leader T,T,F  val 0,1,1  committed 1
```

How to read the specifications, which are written in standard TLA+ notation (I describe them from the text I wrote and ran). A specification describes behaviors as sequences of states. `Init` says which states can start a behavior. An action such as `TMCommit` is a predicate over a state and the next one: plain names are the current values, primed names such as `msgs'` the next values, and `UNCHANGED` lists the variables the action leaves alone. `Next` is the disjunction of the actions, and `Spec == Init /\ [][Next]_vars` says that every step is a `Next` step or changes nothing. `\E r \in RM : ...` means "there is some r in RM", and `SUBSET S` is the set of all subsets of `S`, which the read model uses to choose a majority. The configuration file the block writes names the specification, the invariant TLC checks in every reachable state, and the values of the constants: three resource managers, three servers, terms and values up to 2.

The first line agrees with section 2: TLC counts 288 distinct states for the correct two-phase commit, the number my Python checker found. Two programs, written in two languages, visited the same set of states, which is a good sign that the two models are the same model. With the coordinator that commits on the first vote, TLC finds the violation too, with a trace of six states (the initial state and five steps, the same length as before).

The second specification is where TLC shows its use on a read. With the heartbeat round kept, the invariant holds in all 199 distinct states. With it removed, TLC reports a violation in a five-state trace, printed in the last lines. Server s1 wins term 1 with the vote of s2, then s2 wins term 2 with the vote of s3, a write commits a value through s2 and s3, and s1, which still believes it leads in term 1, answers a read with 0. The read is a stale read from a deposed leader, the same bug that lecture 4's scenario built by hand and that sections 5 and 7 find in code. TLC found it after 162 distinct states, because it explores them all.

What TLC does not say is whether the code does this. Amazon's authors answer the question their own engineers always ask, "How do we know that the executable code correctly implements the verified design?", with "The answer is that we don't." They list what formal methods still give: a correct design, a clearer one, and better assertions, because a good invariant for the model is a good assertion for the code [AWS]. They also say what TLA+ is not good for: sustained emergent slowdowns from retries and queues, which are not logic errors [AWS]. A specification is a second program that you have to keep in step with the first.

## 5. Deterministic simulation: the real code, a fake world, a seed

Model checking finds design bugs and cannot see an implementation bug. **Deterministic simulation** runs the real implementation, with the world around it replaced by a simulated one that is driven by a seeded random number generator: the network, the clocks, the crashes. The same seed gives the same run, every time. A failure found at seed 5 is a failure you can replay at seed 5 under a debugger as often as you like.

FoundationDB built its engineering around this. Its documentation says its simulation runs "a deterministic simulation of an entire FoundationDB cluster within a single-threaded process", that determinism "allows perfect repeatability", that the simulation runs tens of thousands of runs every night, and that it injects failures at network, machine and datacenter level. It reports a favorite failure pattern, "swizzle-clogging", in which a random subset of connections is stopped one by one and restarted in random order [FDB]. These are the vendor's own statements about its own system.

First the checker, which this section and the next both use. It is lecture 5's search, repeated here so that this lecture runs by itself: is there one total order of all operations, respecting real time for linearizability or each client's own order for sequential consistency, in which every read returns the latest write? A write whose outcome is unknown has an end time of infinity, so the search may put it anywhere after its start. The three small histories are lecture 5's: H2, a stale read by another client, which sequential consistency allows and linearizability does not; H3, a client that misses its own write, which neither allows; and H5, a write of unknown outcome followed by a read of 0 and then a read of 1, which both allow.

```python
# The history checker of lecture 5, repeated so this lecture runs by itself (only the search; the session checks are not needed here).
from functools import lru_cache

# An operation: (client, object, start, end, kind, value). Every register starts at 0. A write whose outcome is unknown has end = infinity.
def check(ops, model="linearizable"):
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

HISTORIES = {
    "H2 stale read, other client": [("c1", "x", 0, 10, "W", 1), ("c2", "x", 12, 14, "R", 0)],
    "H3 own write not seen":       [("c1", "x", 0, 10, "W", 1), ("c1", "x", 12, 14, "R", 0)],
    "H5 write outcome unknown":    [("c1", "x", 0, float("inf"), "W", 1), ("c2", "x", 12, 14, "R", 0), ("c2", "x", 20, 22, "R", 1)],
}
for name, h in HISTORIES.items():
    print(f"{name:30s} linearizable: {check(h)!s:5s} sequential: {check(h, 'sequential')}")
```

Output:

```text
H2 stale read, other client    linearizable: False sequential: True
H3 own write not seen          linearizable: False sequential: False
H5 write outcome unknown       linearizable: True  sequential: True
```

The block below is a small version of the same idea, on lecture 4's Raft core (the `Cluster` of its section 7), and it is mine. The simulated network is the cluster's cut links and crashed nodes, the clock is the step number, and every random choice comes from the seed. A schedule of 150 steps mixes elections, client writes, reads, whole RPCs, crashes, restarts and cut links. Writes are acknowledged when some node has them committed, and a write never acknowledged ends at infinity, as lecture 5 does for an unknown outcome. The history goes to the checker. It runs three versions of the read: the leader answers from its own state; ReadIndex without its first step (commit an entry of your own term); and ReadIndex as lecture 4 gives it. Run the block after lecture 4's program and this lecture's checker, as one file.

```python
# continues lecture 4's Raft program (its section 7) and the checker program of this lecture: save the three, in that order, as one file
# Deterministic simulation: a seeded random schedule drives lecture 4's Cluster (the network is its cut links and crashed nodes, the clock is the step number).
# Clients write x=1, x=2, ... through a server that believes it leads and read x; every operation goes into a history that the checker judges.
import random

def value(node, upto):                                   # the register x after applying the first `upto` entries of the log
    v = 0
    for _, cmd in node.log[:upto]:
        v = int(cmd.split("=")[1]) if cmd.startswith("x=") else v
    return v

def read(c, l, how):
    n = c.nodes[l]
    if how == "local":                                   # bug 1: answer from the leader's own state, whatever it believes
        return value(n, n.commit)
    if how != "skip_noop" and not any(t == n.term for t, _ in n.log[:n.commit]):
        return None                                      # step 1 of ReadIndex (lecture 4): commit an entry of your own term first
    index = n.commit                                     # bug 2 is skipping the line above
    acks = 1 + sum(1 for p in range(len(c.nodes)) if p != l and c.replicate(l, p, limit=0) is True)
    return value(n, index) if acks > len(c.nodes) // 2 else None     # step 3: a majority must still follow this leader

def simulate(seed, how, steps=150, n=3):
    """Returns the history of one run: (client, 'x', start, end, 'W' or 'R', value). Every random choice comes from `seed`."""
    rnd, c = random.Random(seed), Cluster(n)
    ops, pending, nextval = [], {}, 1
    for step in range(steps):
        a, i, j = rnd.random(), rnd.randrange(n), rnd.randrange(n)
        leaders = [k for k in c.up if c.nodes[k].role == "leader"]
        if a < (0.03 if leaders else 0.2) and i in c.up:
            c.elect(i)                                   # an election timer fires
        elif a < 0.12 and leaders:
            l = rnd.choice(leaders)
            c.client(l, f"x={nextval}")                  # a write is appended; it is acknowledged only when some node has it committed
            pending[nextval] = (len(c.nodes[l].log), c.nodes[l].log[-1], step); nextval += 1
        elif a < 0.22 and leaders:
            l = rnd.choice(leaders); v = read(c, l, how)
            if v is not None: ops.append((f"reader{l}", "x", step, step + 0.5, "R", v))
        elif a < 0.70 and (leaders or i != j):
            sender = rnd.choice(leaders) if leaders and rnd.random() < 0.8 else i
            if sender != j: c.replicate(sender, j, limit=rnd.choice([None, 0, 1, 2]))
        elif a < 0.76:
            if i in c.up and len(c.up) > 2: c.up.discard(i)                                  # crash
        elif a < 0.82:
            if i not in c.up: c.up.add(i); c.nodes[i].role, c.nodes[i].commit = "follower", 0   # restart
        elif i != j:
            c.cut ^= {frozenset((i, j))}                 # cut or heal one link
        for v, (idx, entry, start) in list(pending.items()):
            if any(nd.commit >= idx and len(nd.log) >= idx and nd.log[idx - 1] == entry for nd in c.nodes):
                ops.append(("writer", "x", start, step, "W", v)); del pending[v]
    ops += [("writer", "x", start, float("inf"), "W", v) for v, (_, _, start) in pending.items()]   # never acknowledged: outcome unknown
    return ops

SEEDS = 1000
for how in ("local", "skip_noop", "readindex"):
    bad = [s for s in range(SEEDS) if not check(simulate(s, how))]
    print(f"reads: {how:9s} {len(bad):3d} of {SEEDS} seeds give a history that is not linearizable; first seeds {bad[:4]}")
    if bad:
        seed = bad[0]
        steps = next(k for k in range(1, 151) if not check(simulate(seed, how, k)))          # the shortest prefix of the run that already fails
        hist = sorted(simulate(seed, how, steps), key=lambda o: o[2])
        read_op = max((o for o in hist if o[4] == "R"), key=lambda o: o[2])
        newer = max((o for o in hist if o[4] == "W" and o[3] < read_op[2] and o[5] != read_op[5]), key=lambda o: o[3])
        print(f"   seed {seed} replayed twice gives the same history: {simulate(seed, how) == simulate(seed, how)}; it fails by step {steps}: "
              f"a read at step {read_op[2]} returned {read_op[5]}, but x={newer[5]} was acknowledged at step {newer[3]}")
```

Output:

```text
reads: local     218 of 1000 seeds give a history that is not linearizable; first seeds [5, 7, 11, 14]
   seed 5 replayed twice gives the same history: True; it fails by step 149: a read at step 148 returned 1, but x=2 was acknowledged at step 30
reads: skip_noop 116 of 1000 seeds give a history that is not linearizable; first seeds [7, 15, 18, 21]
   seed 7 replayed twice gives the same history: True; it fails by step 142: a read at step 141 returned 0, but x=3 was acknowledged at step 22
reads: readindex   0 of 1000 seeds give a history that is not linearizable; first seeds []
```

Of 1,000 seeds, the own-state read produced a history that was not linearizable in 218, ReadIndex without its first step in 116, and ReadIndex as lecture 4 gives it in none. The seeds that fail are different bugs. The first failing seed for the own-state read is seed 5. Replayed twice it gives the same history, which is the point, and it fails by step 149: a read at step 148 returned 1 although the write of 2 had been acknowledged at step 30. The first failing seed for the version without the first step is seed 7: a read at step 141 returned 0 although the write of 3 had been acknowledged at step 22, the kind of answer that step 1 of ReadIndex exists to prevent (lecture 4, section 11). I did not classify the other failing seeds by cause. A real engineer would now replay seed 5 under a debugger and watch each step; the history, the seed and the step number are all that is needed.

The block uses 1,000 seeds. A first version used 3,000, the number of lecture 4's test, and did not finish in ten minutes: the checker is exponential in the number of concurrent operations (lecture 5), and some histories had so many unacknowledged writes, each of which may sit anywhere after its start, that its memory grew past a gigabyte. A checker is part of the test and has a cost.

![[diagram: 09-seed-replay | A seed drives a random schedule of the Raft core, the schedule produces a history, and the checker judges it. Counts from the block above.]]

Two limits. The simulator is only as good as its coverage: it has whole RPCs and no message delay, reordering or duplication, so a bug that needs a message to arrive late is invisible to it. And it needs the code to run under it. FoundationDB wrote its own runtime so that the whole system could run in simulation [FDB]; a system that reads the wall clock and opens sockets directly cannot be dropped into one. Lecture 4's `Cluster` calls its handlers directly for the same reason.

## 6. History checking with faults: a real system

The simulation above checks a model of a network. To learn what a real implementation does, you test the real thing, and the Jepsen approach is the standard one. Its etcd analysis describes it: a test suite with a workload that does random reads, writes and compare-and-set on single keys, a **nemesis** that injects faults, and a checker that judges the recorded history. Kingsbury ran etcd 3.4.3 on five-node clusters and injected network partitions, process crashes and pauses, clock skew up to hundreds of seconds, and random membership changes. The register histories were judged with the Knossos linearizability checker. The result was that key-value operations "appear to be strict serializable", watches delivered every change in order, and etcd's locks were unsafe, with a bug that did not check lease validity after waiting for a lock [JepsenEtcd]. A different checker, Elle, infers a dependency graph between transactions from histories designed so that reads reveal version order, and checks it for cycles; its authors want a checker that is sound, informative and "efficient (polynomial in history length and concurrency)", which a general linearizability search is not [Elle].

The block below is a small Jepsen-style test of my own, on a real three-member etcd cluster (v3.7.4, 127.0.0.1 only), with lecture 5's checker. Three client threads each loop: choose key `a` or `b`, then either write a value nobody else writes or read, through all three endpoints, recording the start and end time from the monotonic clock. A write that fails or times out may still have taken effect, so it is recorded with an end time of infinity; a read that fails tells nothing and is left out. At the end every key is read once more. Since linearizability is local (lecture 5), each key's history is checked alone. A nemesis acts during the seven seconds of the workload. The block runs it twice. The first nemesis kills the leader, restarts it, pauses a random member with `psutil` (suspend and resume of the process) and resumes it. The second is the disaster of lecture 8: kill a follower, let the other two take writes, lose those two with their disks, and force the stale survivor to start a new cluster. It continues the checker program of this lecture. It needs `psutil` (`pip install psutil`, version 7.2.2 in my run).

```python
# continues the checker program of this lecture (run them as one file)
# A Jepsen-style test of a real three-member etcd cluster (v3.7.4), 127.0.0.1 only, ports 48650 to 48655: concurrent clients record a history
# while a "nemesis" injects faults, and the checker judges the history. Download etcd from github.com/etcd-io/etcd/releases/tag/v3.7.4, unzip it,
# set ETCD_DIR to the folder with etcd and etcdctl, and `pip install psutil` (it suspends and resumes a process on Windows and Linux).
import os, random, shutil, subprocess, tempfile, threading, time
import psutil

ETCD_DIR = os.environ.get("ETCD_DIR", "etcd-v3.7.4-windows-amd64")
EXE = ".exe" if os.name == "nt" else ""
NAMES = ("n1", "n2", "n3")
CLIENT = {n: 48650 + i for i, n in enumerate(NAMES)}
PEER = {n: 48653 + i for i, n in enumerate(NAMES)}

class Etcd:
    def __init__(self):
        self.root, self.procs = tempfile.mkdtemp(), {}
    def start(self, name, *extra):
        cluster = ",".join(f"{n}=http://127.0.0.1:{p}" for n, p in PEER.items())
        self.procs[name] = subprocess.Popen(
            [os.path.join(ETCD_DIR, "etcd" + EXE), "--name", name, "--data-dir", os.path.join(self.root, name), "--log-level", "error",
             "--listen-client-urls", f"http://127.0.0.1:{CLIENT[name]}", "--advertise-client-urls", f"http://127.0.0.1:{CLIENT[name]}",
             "--listen-peer-urls", f"http://127.0.0.1:{PEER[name]}", "--initial-advertise-peer-urls", f"http://127.0.0.1:{PEER[name]}",
             "--initial-cluster", cluster, "--initial-cluster-token", "jepsen", *extra], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
    def kill(self, name, wipe=False):
        self.procs.pop(name).kill(); time.sleep(0.3)
        if wipe: shutil.rmtree(os.path.join(self.root, name), ignore_errors=True)
    def ctl(self, *args, only=None, timeout=2):
        eps = ",".join(f"127.0.0.1:{CLIENT[n]}" for n in (only or NAMES))
        return subprocess.run([os.path.join(ETCD_DIR, "etcdctl" + EXE), f"--endpoints={eps}", f"--command-timeout={timeout}s", *args], capture_output=True, text=True)
    def leader(self):
        import json
        for n in self.procs:
            r = self.ctl("endpoint", "status", "-w", "json", only=[n])
            if r.returncode == 0:
                st = json.loads(r.stdout)[0]["Status"]
                if st["leader"] == st["header"]["member_id"]: return n
    def close(self):
        for n in list(self.procs): self.procs.pop(n).kill()
        time.sleep(0.5); shutil.rmtree(self.root, ignore_errors=True)

def run(seed, nemesis, seconds=7.0):
    """Three clients write and read keys a and b through all three endpoints for `seconds` while `nemesis(etcd, log)` injects faults."""
    etcd, history, applied, lock, counter = Etcd(), [], [], threading.Lock(), iter(range(1, 10**6))
    try:
        for n in NAMES: etcd.start(n)
        while etcd.ctl("put", "warmup", "0").returncode: time.sleep(0.2)
        stop, t_start = threading.Event(), time.monotonic()

        def client(cid):
            rnd = random.Random(f"{seed}-{cid}")
            while not stop.is_set():
                key, t0 = rnd.choice("ab"), time.monotonic()
                if rnd.random() < 0.5:                                           # a write of a value nobody else writes
                    with lock: v = next(counter)
                    ok = etcd.ctl("put", key, str(v)).returncode == 0
                    op = (f"c{cid}", key, t0, time.monotonic() if ok else float("inf"), "W", v)       # a failed or timed-out write MAY have happened
                else:
                    r = etcd.ctl("get", key, "--print-value-only")
                    if r.returncode: time.sleep(0.15); continue                  # a read that failed tells the checker nothing: leave it out
                    op = (f"c{cid}", key, t0, time.monotonic(), "R", int(r.stdout.strip() or 0))
                with lock: history.append(op)
                time.sleep(0.15)

        threads = [threading.Thread(target=client, args=(i,)) for i in range(3)]
        for t in threads: t.start()
        nemesis(etcd, applied, random.Random(seed))
        time.sleep(max(0, seconds - (time.monotonic() - t_start)))
        stop.set()
        for t in threads: t.join()
        for _ in range(60):                                                      # the faults are over: wait until the cluster answers again
            if etcd.ctl("get", "warmup", timeout=2).returncode == 0: break
            time.sleep(0.5)
        for key in "ab":                                                         # then read every key once more
            r = etcd.ctl("get", key, "--print-value-only", timeout=5)
            t = time.monotonic()
            if r.returncode == 0: history.append(("final", key, t, t, "R", int(r.stdout.strip() or 0)))
        return history, applied
    finally:
        etcd.close()

def verdict(history):
    return all(check([o for o in history if o[1] == k]) for k in "ab")           # linearizability is local: check each key alone

def kills_and_pauses(etcd, applied, rnd):
    time.sleep(1.0); victim = etcd.leader(); etcd.kill(victim); applied.append("kill the leader")
    time.sleep(2.0); etcd.start(victim); applied.append("restart it")
    time.sleep(1.0); paused = rnd.choice(NAMES); proc = psutil.Process(etcd.procs[paused].pid); proc.suspend(); applied.append("pause a member")
    time.sleep(2.0); proc.resume(); applied.append("resume it")

def lose_a_majority(etcd, applied, rnd):
    time.sleep(1.0); stale = etcd.leader(); stale = next(n for n in NAMES if n != stale); etcd.kill(stale); applied.append("kill one follower")
    time.sleep(2.0)                                                              # writes carry on, acknowledged by the other two
    for n in [m for m in NAMES if m != stale]: etcd.kill(n, wipe=True)
    applied.append("lose the other two members and their disks")
    etcd.start(stale, "--force-new-cluster"); applied.append("force the old follower to start a new cluster")
    time.sleep(1.0)

for title, nemesis in (("kill the leader, restart it, pause a member, resume it", kills_and_pauses), ("lose two of three members, force the stale survivor", lose_a_majority)):
    history, applied = run(seed=1, nemesis=nemesis)
    print(f"{title}:")
    print("   faults applied:", "; ".join(applied))
    print("   operations recorded:", "at least 20" if len(history) >= 20 else "FEWER than 20", "| acknowledged writes:", "some" if any(o[4] == "W" and o[3] < float("inf") for o in history) else "none")
    print("   every key's history is linearizable:", verdict(history))
```

Output:

```text
kill the leader, restart it, pause a member, resume it:
   faults applied: kill the leader; restart it; pause a member; resume it
   operations recorded: at least 20 | acknowledged writes: some
   every key's history is linearizable: True
lose two of three members, force the stale survivor:
   faults applied: kill one follower; lose the other two members and their disks; force the old follower to start a new cluster
   operations recorded: at least 20 | acknowledged writes: some
   every key's history is linearizable: False
```

The first run passes: with the leader killed and restarted and a member paused, every key's history of reads and writes is linearizable, which is what etcd documents for its default reads and what the Jepsen analysis found for 3.4.3. The second fails: reads after the forced restart returned values older than writes that had been acknowledged, the same loss as lecture 8's. So the harness is not blind. It passes a system that keeps its promise under kills and pauses and fails one that has lost acknowledged data.

![[diagram: 09-fault-loop | Clients, a nemesis, a history and a checker. Results of the two runs in the block above.]]

Read the pass carefully. It says this run, with this workload and these faults, was allowed by the model of a register. It does not say etcd is linearizable. The workload was seven seconds, three clients and two keys. A fault that the nemesis did not inject, such as a partition (my run is on one machine and Windows, and I injected none), or a bug that needs a thousand operations, is outside it. The checker's verdict rests on the recording: if a client's clock or a lost response is wrong, the verdict is wrong. And the checker found no violation does not mean there was none to find. The value of a test like this is cumulative and negative: every run that fails is a real finding with a concrete history to debug, and every pass narrows the space a little.

## 7. Property-based testing: random programs and shrinking

**Property-based testing** states a property and lets a library generate inputs. Lectures 1 and 3 used Hypothesis for functions: a vector-clock theorem and "snapshot plus the rest of the log equals a full replay". It extends in two directions that matter here.

The first is a design rule as a property. Lecture 8's overlap rule says that after a one-server change every majority of the old configuration meets every majority of the new. The block below states that as a property and asks Hypothesis for 2,000 random cases. It then asks the opposite question with `find`: which two-server change breaks it, and what is the smallest example? Hypothesis returns the minimal value that satisfies the predicate [Hypothesis].

The second is a **stateful** test of an implementation. Hypothesis chooses not data but "entire tests": a program of actions, checks the invariants after each step, and when one fails, shrinks the program to a short one [HypStateful]. The block drives lecture 4's `Cluster` with six actions (election timeout, client write, send, crash, restart, cut a link) and one more, a read. The invariants are the cluster's own State Machine Safety check and, for reads, that a read returns a value from a state at or after everything committed when the read began. It hunts three bugs: the leader reading from its own state, ReadIndex as in lecture 4, and the removal of rule 5.4.2 that lecture 4's random test could not find. It continues lecture 4's program.

```python
# continues lecture 4's Raft program (its section 7): save that program and this one, in that order, as one file
# Property-based tests with Hypothesis 6.170.17 (pip install hypothesis==6.170.17), as in lectures 1 and 3.
import itertools
from hypothesis import find, given, settings, strategies as st, HealthCheck
from hypothesis.stateful import RuleBasedStateMachine, rule, invariant, run_state_machine_as_test

# 1. A property of a DESIGN rule (lecture 8): after a change of ONE server, every majority of the old configuration meets every majority of the new one.
majorities = lambda s: [set(c) for r in range(len(s) // 2 + 1, len(s) + 1) for c in itertools.combinations(sorted(s), r)]
overlap = lambda old, new: all(a & b for a in majorities(old) for b in majorities(new))
configs = st.frozensets(st.integers(0, 5), min_size=1, max_size=6)

@given(configs, st.integers(0, 5))
@settings(max_examples=2000, derandomize=True, database=None)
def one_server_change_overlaps(old, x):
    if old ^ {x}: assert overlap(old, old ^ {x})
one_server_change_overlaps()
print("one server added or removed: every old majority meets every new majority, in 2,000 random cases")
old, new = find(st.tuples(configs, configs), lambda p: len(p[0] ^ p[1]) == 2 and not overlap(*p), settings=settings(derandomize=True, database=None))
print(f"two servers changed at once: the smallest counterexample Hypothesis finds is old {sorted(old)} to new {sorted(new)}")

# 2. A stateful test of the IMPLEMENTATION: Hypothesis chooses a program of cluster actions, checks after every step, and shrinks a failing program.
def value(node, upto):
    v = 0
    for _, cmd in node.log[:upto]:
        v = int(cmd.split("=")[1]) if cmd.startswith("x=") else v
    return v

def read_local(c, l):                                    # the bug under test: the leader answers from its own state
    return value(c.nodes[l], c.nodes[l].commit)

def read_index(c, l):                                    # lecture 4's rule: own-term entry committed, then a majority must still follow
    n = c.nodes[l]
    if not any(t == n.term for t, _ in n.log[:n.commit]): return None
    index = n.commit
    acks = 1 + sum(1 for p in range(len(c.nodes)) if p != l and c.replicate(l, p, limit=0) is True)
    return value(n, index) if acks > len(c.nodes) // 2 else None

def machine(read_fn, count_old_terms=False, n=3):
    class Raft(RuleBasedStateMachine):
        def __init__(self):
            super().__init__(); self.c = Cluster(n, count_old_terms); self.k = 0
        @rule(i=st.integers(0, n - 1))
        def timeout(self, i):
            if i in self.c.up: self.c.elect(i)
        @rule(i=st.integers(0, n - 1))
        def write(self, i):
            if self.c.nodes[i].role == "leader" and i in self.c.up: self.k += 1; self.c.client(i, f"x={self.k}")
        @rule(i=st.integers(0, n - 1), j=st.integers(0, n - 1), batch=st.sampled_from([None, 0, 1, 2]))
        def send(self, i, j, batch):
            if i != j: self.c.replicate(i, j, limit=batch)
        @rule(i=st.integers(0, n - 1))
        def crash(self, i):
            if i in self.c.up and len(self.c.up) > 2: self.c.up.discard(i)
        @rule(i=st.integers(0, n - 1))
        def restart(self, i):
            if i not in self.c.up: self.c.up.add(i); self.c.nodes[i].role, self.c.nodes[i].commit = "follower", 0
        @rule(i=st.integers(0, n - 1), j=st.integers(0, n - 1))
        def cut(self, i, j):
            if i != j: self.c.cut ^= {frozenset((i, j))}
        @rule(i=st.integers(0, n - 1))
        def get(self, i):
            if read_fn is None or i not in self.c.up or self.c.nodes[i].role != "leader": return
            done = max(self.c.committed or [0])          # entries already committed when this read starts
            got = read_fn(self.c, i)
            if got is None: return
            log = [self.c.committed[k] for k in sorted(self.c.committed)]
            allowed = {value(type("Prefix", (), {"log": log}), m) for m in range(done, len(log) + 1)}
            assert got in allowed, f"read {got} after entry {done} was committed"
        @invariant()
        def safety(self):
            assert not self.c.violations, self.c.violations[0]
    return Raft

def hunt(title, state_machine, examples):
    try:
        run_state_machine_as_test(state_machine, settings=settings(max_examples=examples, stateful_step_count=100, derandomize=True, database=None, deadline=None, suppress_health_check=list(HealthCheck)))
        print(f"{title}: no failure in {examples:,} random programs of 100 steps")
    except AssertionError as e:
        steps = [l.strip() for note in getattr(e, "__notes__", []) for l in note.splitlines() if l.strip().startswith("state.") and "teardown" not in l and "safety" not in l]
        print(f"{title}: FAILED ({str(e).splitlines()[0]}); the shrunk program has {len(steps)} steps:")
        for s in steps: print("    ", s)

hunt("leader reads from its own state", machine(read_local), 3000)
hunt("ReadIndex reads                ", machine(read_index), 1000)
hunt("rule of paper 5.4.2 removed    ", machine(None, count_old_terms=True), 1000)
```

Output:

```text
one server added or removed: every old majority meets every new majority, in 2,000 random cases
two servers changed at once: the smallest counterexample Hypothesis finds is old [0] to new [1]
leader reads from its own state: FAILED (read 0 after entry 1 was committed); the shrunk program has 5 steps:
     state.timeout(i=0)
     state.write(i=0)
     state.send(batch=None, i=0, j=1)
     state.timeout(i=1)
     state.get(i=1)
ReadIndex reads                : no failure in 1,000 random programs of 100 steps
rule of paper 5.4.2 removed    : no failure in 1,000 random programs of 100 steps
```

The first result is the property holding in 2,000 cases, and the second is Hypothesis's minimal counterexample for two changes at once: a one-server cluster replaced by another one-server cluster, old `[0]` and new `[1]`. It is a correct answer and a trivial one, which is what shrinking tends to give; it points at the cases that matter, such as three servers to five, which the exhaustive check of lecture 8 found.

The stateful test finds the bug in the leader's own-state read and shrinks it to a program of five steps: server 0 times out and wins, a client writes, the entry is sent to server 1, server 1 times out and wins a later term, and a read at server 1 returns 0 after the entry was committed. That is the new-leader case that ReadIndex's first step prevents: the new leader has not yet learned the commit index. It is a different stale read from the deposed leader of section 4, found by the same method. The two other hunts find nothing in 1,000 random programs of 100 steps each: ReadIndex as lecture 4 gives it is clean in that budget, and the removed rule is not found either. That is the lesson of lecture 4 again. Random programs find shallow bugs, even with shrinking, and a bug that needs a precise order of crashes and elections stays out of reach unless you write it down or let a model checker search for it.

## 8. What a pass means, and a test plan

Put the pieces side by side.

![[diagram: 09-tool-map | Four kinds of check and what each can and cannot tell you.]]

**What a pass means, by method.** A model checker's pass says no violation within the model and its bounds. Section 3's fix is a depth-8 statement about a reduced model. A simulation's pass says no failure in these seeds: 0 of the seeds for ReadIndex in section 5 is a count, not a guarantee, and lecture 4's 0 of 3,000 for the removed rule shows how empty a pass can be. A history check's pass says one run was allowed. A property test's pass says no failure in this many random tries. All four are sampling except the first, and the first samples the design, not the code.

**What each finds that the others miss.** The model checker finds design bugs before there is code, and its counterexample is the shortest explanation. The simulation finds implementation bugs in the logic you can run under it, and replays them. The history check finds what the real system does with its real disks, sockets and runtime, including bugs in the parts the simulation replaced. The property test is cheap enough to run on every commit and finds local bugs in functions and rules.

**A plan for a team** that builds or operates a replicated system, in the order the cost rises:

1. **On every commit:** unit and property tests of the pure parts (the state machine's `apply`, the quorum arithmetic, the encoding). Include replay and snapshot properties from lecture 3.
2. **For every protocol change:** a model of the change, checked before the code is written. Keep the model small, state the invariant in one line, and keep every counterexample as a regression test of the model. If a model is too much, write the directed schedule of the paper's hard cases (Figure 8) as a test. Run the model's invariants as assertions in the simulation and in the code, so that model and code are held to the same properties.
3. **On every merge:** a seeded simulation of the real code with a fixed set of seeds, plus a larger batch of new seeds nightly. Keep every failing seed forever as a test. Prove each harness can fail by injecting a known bug and requiring the test to fail, as the lecture does with the own-state read. Budget for the checker's cost as the nightly batch grows: a checker that is exponential in concurrent operations ran out of memory at 3,000 seeds here, so bound the concurrent operations per key or use a checker that scales.
4. **Before a release and after infrastructure changes:** a fault-injecting history test of the real system with the faults you rely on it to survive: process kills and pauses, partitions, disk loss, clock changes, membership changes. Keep failing histories as test cases. Run for longer than the last release did.
5. **Always:** the recovery drills of lecture 8. A backup that has not been restored is a claim.

The order is not a ladder where each step replaces the one before; each covers a gap the others leave. The model catches the design bug the simulation cannot see because the simulation uses the same wrong design. The simulation catches the coding mistake the model never contained. The real-system test catches the platform behavior neither modeled: in lecture 8, a Windows file rename that failed.

## Worked example

Every number comes from the blocks above. The checker is lecture 5's search, and the TLC lines are my runs of TLC 2.19.

1. **A model checker.** Two-phase commit, three managers: 288 distinct states, atomicity holds; with a coordinator that commits on the first vote, a five-step counterexample. TLC counts the same 288 states.
2. **The 2015 bug.** Four servers, the dissertation's rule: a violation of Leader Completeness after 381,413 states, in six steps (two removals; S1 wins term 3 with {S1,S3}; S2 commits with {S2,S4}). With the fix: no violation in 1,982,105 states searched to depth 8. Three servers, the dissertation's rule: no violation in 1,013,283 states, searched until nothing new was reachable.
3. **A stale read, three ways.** TLC: the leader read model without the heartbeat round fails in a five-state trace and holds in 199 states with it. Simulation: of 1,000 seeds, the own-state read failed 218, ReadIndex without its first step 116 and ReadIndex 0, and seed 5 replays the same history. Hypothesis: the own-state read shrunk to a program of five steps; ReadIndex and the removed rule 5.4.2 not found in 1,000 programs.
4. **A real cluster.** Kill and restart the leader and pause a member: linearizable. Lose two of three members and force the stale survivor: not linearizable.

## Limits and open questions

**Established by the sources:** the account of TLA+ and TLC at Amazon (what it found, and that the code is not verified by it), the FoundationDB documentation's description of its own simulation, the method and results of the Jepsen etcd analysis, the description of Elle and the Hypothesis stateful testing documentation, all as their authors state them, and the 2015 membership bug and its fix.

**Mine:** every program, model and number. The membership model is a reduction with whole-log sends, an immediate acknowledgement, terms up to 3 and logs up to 4, and its result for the fix is a depth-8 bound. The Raft simulation has whole RPCs only. The etcd test is seven seconds, three clients and two keys on one Windows machine, with no network partition (I did not inject one). My first version of the simulation harness lost writes that were pending at the same log index and flagged two of 3,000 seeds for ReadIndex, a bug in the test and not in the Raft core; I fixed it, and the printed counts are from the fixed harness.

**Not run:** the published Raft TLA+ specification (`raft.tla`), which I did not check; a specification of lecture 8's membership change in TLA+; liveness checking; a network partition test of etcd; Elle and Knossos themselves (I used the lecture 5 checker); and an exhaustive check of the fix on four servers (see section 3).

**Open.** How small a model can be and still find the bugs that matter. The practitioners' answer is that most bugs show in small instances; the sources I opened say so from experience and I opened no study that measures it. How to choose seeds, workloads and faults for the best coverage per hour: FoundationDB reports what it does, and I know no comparison of strategies. Whether a bounded check of a fix is enough to ship it: the mail's author asked for a formal proof for membership changes and none existed when it was reported [Bug2015]. And how much of a real system's behavior a simulator needs to model before its passes mean something.

## In practice

**Decisions this informs.**

- *Write the invariant first.* One line per property the system must keep: "no committed entry is lost", "no read is older than an acknowledged write". Every tool in this lecture checks an invariant of that kind.
- *Choose the tool by the question:* is the design right (model), is the code right in the logic (simulation, property test), does the real system keep its promise under faults (history test).
- *Make failures replayable.* Every random test prints its seed. A failure that cannot be replayed is an anecdote.
- *Keep every counterexample.* A failing seed, a shrunk program, a failing history and a model trace each become a permanent test.

**In a code review, look for:** a protocol change with no model or directed test; a test that passes because it checks nothing (lecture 4's checks showed commits happened: mean highest committed index 4.4); a random test with no seed in its failure message; a history test that retries a write silently, which changes the history; a fault list that omits the faults the system claims to survive; a "tested with a chaos tool" claim with no checker for what the clients saw.

**Metrics:** seeds or runs per night and how many failed; the age of the oldest failing seed that is still a test; the share of faults in the system's documentation that a test injects; the state count and depth of each model's check; the time since the last real-system fault test.

**A test worth writing.** A fixed-seed simulation of the replication layer that runs in under a minute on every merge, with a seed printed on failure and a flag that replays it.

**Common mistakes.** Reading a pass as a proof. Modeling the happy path and not the faults. Checking a model that is too big to finish and reporting that it found nothing. Testing only with clean restarts. Recording client histories with wall clocks from different machines. Retrying failed writes in the client and recording one operation. Forgetting that the checker and the test harness have bugs too.

## Explain it back

<details><summary>Prompt: A Raft implementation passed 3,000 random fault-injection runs. Is it correct?</summary>

A good explanation covers:
- No: a pass is a sample of the space of event orders. Lecture 4's own test passed 3,000 schedules with rule 5.4.2 removed, 0 of 3,000.
- Why: the bug needs a precise order (crash, election, write, restart, election), which a random walk rarely produces.
- What to add: a model checker over the design, directed schedules for the paper's hard cases, a replayable simulation, and a fault test of the real system.
- What a pass in each of those means.
</details>

<details><summary>Prompt: How does a model checker work, and how is it different from a test?</summary>

A good explanation covers:
- A model as states and steps, a breadth-first search of every reachable state, an invariant checked in each, and a shortest counterexample path.
- The two-phase commit example: 288 states for the correct coordinator, five steps for the bug; TLC counts the same 288.
- It checks a model within bounds, so its claim is "no violation within these bounds" and it says nothing about whether the code matches.
- The membership example: the 2015 bug found in six steps, the fix searched to depth 8.
</details>

<details><summary>Prompt: What is deterministic simulation, and what does it let you do that a normal test does not?</summary>

A good explanation covers:
- The real code, a simulated network and clock, all choices from a seed.
- A failing seed replays the same run exactly: the block's replay check, and why that makes failures debuggable.
- The results: the own-state read failed some of the seeds, ReadIndex without its first step failed fewer, ReadIndex failed none; the counts are from the block.
- What it needs (code that can run under the simulator) and what it misses (message delay and reordering in this version; anything the simulator does not model).
</details>

<details><summary>Prompt: Your history test of the datastore passed. What do you tell the team?</summary>

A good explanation covers:
- What was injected, for how long, with how many clients and keys; the verdict is for that run.
- Unknown outcomes: a write that timed out is recorded with an end time of infinity; reads that failed are left out.
- The harness must be able to fail: the second run lost acknowledged writes and failed.
- A pass narrows the space; a fail is a concrete history to debug. Jepsen's own limit: the method can prove the presence of bugs and not their absence.
</details>

## Interview questions

<details><summary>Question: Your team's Raft implementation passes 3,000 random schedules with fault injection. Is it safe to ship?</summary>

Model answer. No, not on that evidence. A random schedule samples the space of orders, and the bugs that matter need a specific order. Lecture 4's own test, 3,000 random schedules of 400 steps, passed a Raft with its commit rule of paper section 5.4.2 removed; the Figure 8 schedule needs a crash at one moment, another leader's write that is not replicated, a restart and an election in the right order. The pass was not vacuous (schedules committed entries), but it was silent about the one bug that mattered. I would add: a model check of the design for the properties that must never break; directed tests for the paper's hard cases; a seeded simulation of the code, with every failing seed kept; and a fault test of the real system whose histories go through a checker. And I would say what each pass means, in numbers.

Weak answer: "Run more schedules." More samples of the same walk have a vanishing chance of the rare order; the number of schedules grows faster than the budget. The fix is a different search or a directed schedule.

Follow-up: How would you know the random test could ever find the bug? Inject the known bug (remove the rule) and see whether the test fails. If it does not, the test cannot see that class of bug, which is what lecture 4 showed.
</details>

<details><summary>Question: What is model checking, and how does it differ from testing?</summary>

Model answer. A model checker takes a model of a design, states and the steps between them, and explores every reachable state from the start, checking an invariant in each. If one fails it returns the sequence of steps that led there, and a breadth-first search makes it a shortest one. A test runs the system on some inputs and samples. In the lecture's two-phase commit model with three managers, the checker visited 288 states for the correct coordinator and found no violation, and for the buggy coordinator (commit after one vote) it returned a five-step counterexample. TLC, TLA+'s checker, counted the same 288 distinct states. Its limits: it checks a model, so the claim is "no violation within these bounds", a bug needing five managers is outside a three-manager model, and nothing says the code matches the model.

Weak answer: "It proves the protocol correct." It proves the model correct within its bounds, and a protocol has more states than a model.

Follow-up: Safety against liveness? Safety (nothing bad happens, such as two leaders in one term) fails in a finite run and a checker finds it as a path. Liveness (something good eventually happens) needs infinite runs and fairness assumptions; the lecture checked only safety, and Amazon's report notes a liveness bug that was missed because they did not check liveness [AWS].
</details>

<details><summary>Question: How would you check that a Raft membership-change rule is safe?</summary>

Model answer. Write a model small enough to search and state the invariant: a leader of a later term holds every committed entry. I modeled terms, elections, configuration entries, sending and committing for four servers, with terms up to 3 and logs up to 4. With the dissertation's rule (add or remove one server once the previous change is committed), the checker found a violation after 381,413 states in six steps: two rival removals from the same four-server configuration, each with a majority that shares no server with the other's. That is the 2015 bug. With the fix (the leader must first commit an entry of its own term) a search to depth 8 visited 1,982,105 states and found nothing. I would say the claim is bounded: eight steps, a reduced model, three servers have no such bug, and the full space is too large to exhaust in my setup.

Weak answer: "Run the cluster with random membership changes." The bug needs two leaders in different terms to start rival changes from the same configuration and a lost leader, a combination random tests rarely hit.

Follow-up: Why does the bug need an even-sized cluster? From an odd size, two rival one-server changes cannot give majorities that miss each other; my check found none for three servers, which agrees with lecture 8's count of 0 of 10 pairs for three and 15 of 15 for four.
</details>

<details><summary>Question: What is deterministic simulation testing, and what does the system have to allow?</summary>

Model answer. The real code runs against a simulated network, clock and failures, driven by a seeded random generator, usually in one thread, so a run is a function of the seed. A failing seed replays exactly, which turns a flaky distributed failure into one you can debug. FoundationDB describes simulating a whole cluster this way and running tens of thousands of simulations every night [FDB]. In my version on lecture 4's Raft core, a schedule of 150 steps gave a history that the lecture-5 checker judged; with leader reads from its own state some seeds failed, with ReadIndex none did, and a failing seed replayed the same history. The system must let you replace its sources of nondeterminism (network, time, randomness, scheduling) with the simulated ones, so it needs to be written for it. And the simulator's model limits what it can find: mine had no delay or reordering.

Weak answer: "Seed the random generator in your tests." Seeding the schedule is the start; every source of nondeterminism in the system must go through the simulator, or the run will not repeat.

Follow-up: What does a pass mean? No failure in these seeds. It is a count; the harness's value depends on injecting bugs and checking that it fails.
</details>

<details><summary>Question: How do you test a datastore for linearizability under faults?</summary>

Model answer. The Jepsen method: concurrent clients run a workload of reads and writes with unique written values, a nemesis injects faults (kills, pauses, partitions, clock skew, membership changes), each call is recorded with start and end times from a monotonic clock, and a checker decides whether some order that respects real time explains the history. A write that failed or timed out may have happened, so it gets an end time of infinity; a read that failed is dropped; linearizability is local, so each key is checked alone. In my run on etcd 3.7.4, killing the leader and pausing a member gave a linearizable history, and losing two of three members and forcing the stale survivor gave a history that was not. Kingsbury's etcd 3.4.3 analysis used five-node clusters, partitions, crashes, pauses and clock skew, and found the key-value operations strict serializable [JepsenEtcd].

Weak answer: "Kill a node and see whether the reads look right." Without unique values, intervals and a checker, there is no way to say whether a read is wrong.

Follow-up: Why is the search a limit, and what do production checkers do? A general linearizability search is exponential in the number of concurrent operations (my 3,000-seed run showed it); Elle designs the workload so reads reveal version order and checks a dependency graph for cycles, aiming at a checker polynomial in history length and concurrency [Elle].
</details>

<details><summary>Question: The fault test passed. Can we ship?</summary>

Model answer. The pass means that this run, with these faults, this workload and this duration, was allowed by the model of the system. It does not mean the system is correct. I would ask what was injected (my run: a leader kill, a pause, no partition, seven seconds, three clients, two keys, one machine), whether the harness can fail (mine failed on the lost-majority run), and whether the checker's inputs are trustworthy (monotonic clocks, unknown outcomes recorded). Kingsbury's own statement is that the method can prove the presence of bugs, not their absence [JepsenEtcd]. The decision to ship rests on the whole plan: the model check of the design, the simulation seeds, the history tests over longer runs and more faults, and the recovery drills.

Weak answer: "Yes, it passed." A pass without its scope is not information.

Follow-up: What would you do next? Add the faults the system claims to survive and have not been injected (partitions), run longer and with more clients, and keep every failing history.
</details>

<details><summary>Question: Which testing tool would you use for which kind of bug?</summary>

Model answer. A design error in a protocol, such as the 2015 membership bug: a model checker, because it explores every order of a small model and gives a shortest trace, before there is code. A logic bug in the implementation that depends on timing of events: a deterministic simulation with a seed, since it runs the real code and replays failures. A bug in a function or a rule, such as majority overlap or replay equals snapshot: a property test with shrinking. A bug in how the real system behaves with real disks, sockets and a runtime, such as a failed file rename on one platform: a fault-injecting test with a history checker on the real system. None replaces the others, and the plan keeps each failing case as a permanent test.

Weak answer: "Integration tests." They show that the pieces connect, not that the system is correct under rare orders.

Follow-up: How would you know a model matches the code? You do not know it. You keep the model small, test the code against the same invariants (simulation, history tests), and treat a disagreement as a bug in one of them [AWS].
</details>

## Check yourself

<details><summary>A random test of a Raft implementation passes 3,000 runs. Why is that weak evidence?</summary>It samples the orders of events, and the bug needs a specific order. Lecture 4's test passed 3,000 schedules with the commit rule of section 5.4.2 removed. Run the same test with a known bug injected: if it does not fail, it cannot see that kind of bug.</details>

<details><summary>What does a model checker return when an invariant fails, and why is the path short?</summary>It returns the sequence of steps from the start to a state that breaks the invariant. Breadth-first search visits states in order of their distance from the start, so the first violation it finds is at the shortest distance.</details>

<details><summary>The fix of the 2015 membership bug was searched to depth 8. What does that tell you and what does it not?</summary>No run of at most eight steps in the model breaks the invariant. It does not say anything about longer runs, more terms or a longer log, or about the real code. The bug itself needed six steps.</details>

<details><summary>Why can a failing seed be replayed, and what must a system allow for that?</summary>Every random choice comes from the seed, and the network, clock and crashes are simulated, so the run is a function of the seed. The system must let those sources of nondeterminism be replaced by the simulated ones.</details>

<details><summary>In a history test, a client's write times out. What goes into the history, and why?</summary>The write is recorded with an end time of infinity, since it may or may not have taken effect, and the checker may put it anywhere after its start. A read that fails is left out, since it tells the checker nothing.</details>

## References
