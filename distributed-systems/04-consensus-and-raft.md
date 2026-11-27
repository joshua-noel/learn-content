---
format: 2
course: distributed-systems
order: 4
slug: consensus-and-raft
title: Consensus and Raft
promise: Follow a Raft cluster through an election, a log repair, a commit and a linearizable read, and say which rule prevents each way the log could be lost or a stale answer given.
visibility: public
video: false
minutes: 55
objectives:
  - Explain why a candidate needs a majority, why a server votes once per term, and apply the election restriction to decide whether a server grants its vote.
  - Trace an AppendEntries consistency check that fails, backs up, and then overwrites a follower's conflicting entries.
  - Explain, with the paper's Figure 8, why a leader may not commit an earlier term's entry by counting copies.
  - Say what randomized election timeouts buy, and choose heartbeat and election timeouts from the round-trip time.
  - "List the steps of a linearizable read through the leader, say what each prevents, and say what a lease read assumes."
prerequisites: [partitioning-replication-consistency, partial-failure-and-clocks, replication-and-state-machines]
sources:
  - { id: Raft, title: "Ongaro and Ousterhout, In Search of an Understandable Consensus Algorithm (extended version)", url: "https://raft.github.io/raft.pdf", used_for: "sections 5.1 to 5.6, 6, 7, 8 and 9.2 to 9.3: terms, elections, the log, Figures 3, 4, 7 and 8, the election restriction, the commit rule, membership change, snapshots, the timing requirement, the paper's own measurements" }
  - { id: Ongaro14, title: "Ongaro, Consensus: Bridging Theory and Practice (Stanford PhD dissertation, 2014), sections 4.5, 6.4 and 6.4.1", url: "https://web.stanford.edu/~ouster/cgi-bin/papers/OngaroPhD.pdf", used_for: "read-only queries without the log (the five steps); follower reads; lease reads and their clock assumption; single-server membership changes" }
  - { id: FLP, title: "Fischer, Lynch and Paterson, Impossibility of Distributed Consensus with One Faulty Process (JACM 1985)", url: "https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf", used_for: "why liveness needs a timing assumption" }
  - { id: EtcdRaft, title: "etcd-io/raft README (main branch, last commit 2026-11-19)", url: "https://github.com/etcd-io/raft", used_for: "features of a widely used implementation; reads that rely on clocks; stepping down when quorum is lost; deterministic design" }
  - { id: EtcdTuning, title: "etcd v3.7 documentation, Tuning (opened 2026-11-26)", url: "https://etcd.io/docs/v3.7/tuning/", used_for: "heartbeat interval near the round-trip time; election timeout at least 10 times the round-trip time; defaults of 100 ms and 1000 ms" }
  - { id: EtcdFailures, title: "etcd v3.7 documentation, Operations guide: Failure modes (opened 2026-11-26)", url: "https://etcd.io/docs/v3.7/op-guide/failures/", used_for: "a leader failure takes about an election timeout to repair; no committed write is lost" }
  - { id: EtcdAPI, title: "etcd v3.7 documentation, KV API guarantees (opened 2026-11-26)", url: "https://etcd.io/docs/v3.7/learning/api_guarantees/", used_for: "linearizable by default through Raft; serializable reads may be stale" }
  - { id: Spanner, title: "Corbett et al., Spanner: Google's Globally Distributed Database (OSDI 2012), section 4.1", url: "https://research.google.com/archive/spanner-osdi2012.pdf", used_for: "Paxos leader leases and the disjointness invariant" }
checked: 2026-11-26
---

## In brief

Five people form a committee to keep one set of minutes. They live in different towns and talk by phone, and any of them can be unreachable. They want two things: every member's copy of the minutes says the same, and nothing that was agreed ever disappears.

Their rules are simple. There is one chair at a time, and each chair serves a numbered **term**: term 1, term 2, and so on. Only the chair adds lines to the minutes, and a line the current chair added counts as agreed once a majority of the five have written it down. If the members stop hearing from the chair, one of them calls an election for the next term number. Nobody votes twice in a term, and you need three votes of five to win. And you may only vote for someone whose copy of the minutes is at least as complete as your own.

Why does that work? Any two groups of three out of five share a member. A line agreed by one majority is therefore known to somebody in every later majority, and that somebody will refuse to vote for a candidate who has not heard it. Nothing agreed can be lost, even though members crash and phone lines fail. A member who is asked a question about the minutes has one more duty: before answering "what is the latest decision?", the chair must check that the other members still accept her as chair.

Where the analogy breaks: a real committee can see who is in the room. A Raft server cannot tell a dead chair from a slow phone line, so "I have not heard from the chair" only starts an election; it never proves the chair is gone. The old chair may still be talking, and the term number is how everyone else knows to ignore it. And a real server does not compare minutes line by line: it compares only the last line, which is why Raft needs one more rule for lines written by an earlier chair.

## 1. What the algorithm promises

**Consensus** is getting several machines to agree on one sequence of commands, so that a replicated state machine (Lecture 3) can run it. Raft does it with a leader. Raft's own list of properties for a practical consensus algorithm is the best summary. It is safe, "never returning an incorrect result", under all non-Byzantine conditions, "including network delays, partitions, and packet loss, duplication, and reordering". It is available "as long as any majority of the servers are operational and can communicate with each other and with clients", so five servers tolerate two failures. It does not "depend on timing to ensure the consistency of the logs: faulty clocks and extreme message delays can, at worst, cause availability problems". And in the common case a command can complete "as soon as a majority of the cluster has responded to a single round of remote procedure calls" [Raft]. The paper says Raft "produces a result equivalent to (multi-)Paxos" and is as efficient, with a different structure: it separates election, log replication and safety, and it uses a strong leader, so log entries flow only from the leader to the others [Raft]. Those are the authors' claims; this lecture teaches Raft, not a comparison.

The first lecture explained why timing has to appear somewhere: in a fully asynchronous system no process can tell a dead server from a slow one, and no deterministic protocol can then guarantee to finish [FLP]. Raft puts the timing in exactly one place, the decision to start an election. Timeouts decide when to start an election; they never decide what is safe.

## 2. Terms are a logical clock

Raft divides time into **terms**, numbered with consecutive integers. Each term begins with an election. If a candidate wins, it is leader for the rest of the term; if the vote splits, the term ends with no leader and a new one begins. The paper calls terms a "logical clock": every message carries the sender's term, and "if one server's current term is smaller than the other's, then it updates its current term to the larger value". A candidate or leader that finds its term out of date "immediately reverts to follower state", and a server that receives a request with a stale term number rejects it [Raft]. This is the Lamport clock from Lecture 1, used for one purpose: telling a current leader from an old one.

![[diagram: 04-states | The five transitions between the three states of a server, as in Figure 4 of the Raft paper.]]

## 3. Elections

A follower that hears nothing from a leader for an **election timeout** increments its term, votes for itself and sends RequestVote to the others. It wins with votes from "a majority of the servers in the full cluster for the same term". Each server votes for at most one candidate in a term, first come, first served, and "the majority rule ensures that at most one candidate can win the election for a particular term" [Raft]. Two majorities of five share a server, and that server voted once.

If several followers time out together, the votes can split, nobody gets three, and "without extra measures split votes could repeat indefinitely". Raft's remedy is that each server picks its timeout at random from an interval such as 150 to 300 ms, "so that in most cases only a single server will time out" [Raft]. Section 10 measures what that buys.

## 4. The log and its consistency check

Each log entry holds a command and the term in which the leader received it, and an index. When a leader sends AppendEntries, it includes the index and term of the entry just before the new ones. "If the follower does not find an entry in its log with the same index and term, then it refuses the new entries." That check "acts as an induction step", and it gives the **Log Matching Property**: if two logs have an entry with the same index and term, the logs are identical up to that index [Raft].

Leader crashes leave followers with logs that differ from the new leader's: missing entries, extra entries from a dead leader, or both. The paper's Figure 7 shows six such logs. The leader "handles inconsistencies by forcing the followers' logs to duplicate its own". It keeps a `nextIndex` per follower, starts just after its own last entry, and when a check fails it "decrements nextIndex and retries" until the logs match, and then the follower's conflicting entries are deleted and replaced [Raft].

![[diagram: 04-log-repair | The six follower logs of the paper's Figure 7 against a leader with eleven entries, and the AppendEntries rounds each needed in my replay.]]

I replayed the six cases with the code of section 7. The followers needed 2, 7, 1, 1, 6 and 8 rounds, and all six ended with exactly the leader's log. The extra entries in cases (c) to (f) were never committed, so no client was ever told they were done. That is the rule that the leader answers the client only after the entry is committed. Compare Lecture 3, where an asynchronous primary acknowledged writes that a backup never received: the difference between the two worlds is a single rule, to acknowledge only after a majority has the entry.

## 5. Who may lead: the election restriction

A new leader never has to fetch missing entries, because the vote makes sure it already has all committed ones. A RequestVote carries the candidate's last log index and term, and "the voter denies its vote if its own log is more up-to-date than that of the candidate". Up-to-date is defined exactly: if the last entries have different terms, the later term is more up to date. If they end in the same term, the longer log is [Raft]. A committed entry is on a majority. A winner needs a majority. The two share a voter, and that voter would not have voted for a candidate missing the entry.

The paper's proof is a contradiction. Suppose the leader of term $T$ committed an entry and the leader of some later term $U$ lacks it, with $U$ the smallest such term. The entry was on a majority, and $U$'s leader won a majority, so some server, the voter, held the entry and voted for $U$'s leader. The voter still had the entry when it voted, since leaders never delete entries and followers delete only on conflict with a leader. The voter granted its vote, so $U$'s leader's log was at least as up to date. If the last terms were equal, the log was at least as long and had the entry. If $U$'s leader's last term was larger, the leader that wrote that last entry had the entry too, and the Log Matching Property carries it forward. Either way a contradiction [Raft]. Every step uses a rule in the code of section 7: the vote comparison, the one-vote rule, the conflict-only deletion, and the consistency check.

Two design choices explain the shape. A replicated entry keeps the term it was created in. In other algorithms, the paper says, "if a new leader re-replicates entries from prior 'terms,' it must do so with its new 'term number.'" Raft's choice "makes it easier to reason about log entries, since they maintain the same term number over time and across logs"; the price is the commit rule of the next section. And the leader must already hold every committed entry. In some algorithms, such as Viewstamped Replication, a leader can be elected without all of them and the algorithms "contain additional mechanisms to identify the missing entries and transmit them to the new leader", which "results in considerable additional mechanism and complexity" [Raft]. Raft lets entries flow in one direction only and puts the work in the vote. A candidate whose log is behind a majority's can never win: a deliberate trade of a little availability for a simpler argument.

## 6. When an entry is committed

A leader may count copies of an entry from its **current** term, and when a majority has it, the entry is committed, along with everything before it. It may not commit an earlier term's entry by counting copies, since such an entry can sit on a majority and still be overwritten. The paper's Figure 8 shows how: S1 writes index 2 in term 2 and copies it to S2, then crashes. S5 wins term 3 with votes from S3, S4 and itself and writes its own index 2. S1 returns, wins term 4 and copies its term-2 entry to S3: now three of five hold it. If S1 crashes again, S5 can be elected for a later term with votes from S2, S3 and S4, because its last entry has term 3 and theirs have term 2 or 1, and it overwrites index 2 everywhere. "Raft never commits log entries from previous terms by counting replicas" [Raft].

![[diagram: 04-figure8 | The paper's Figure 8 replayed in code. In (c) the term-2 entry is on three servers but not committed. In (d) it is overwritten. In (e) a term-4 entry reaches a majority, so everything before it is committed too.]]

In practice a new leader first commits a blank no-op entry of its own term, and the older entries are committed along with it [Raft]. This is also what makes the leader's commit index trustworthy at the start of its term, which section 11 needs for reads.

## 7. A compact Raft you can run

This is a compact Raft: the two RPC handlers, the election, the leader's replication and commit rule, and the invariant checks. It calls the handlers directly, one at a time, so it can reproduce a schedule exactly. It leaves out timers, networking, persistence, snapshots and membership changes. The rule of paper section 5.4.2 can be switched off with a flag (a deliberate bug), so we can watch it matter. The two scenarios at the bottom replay the paper's Figures 7 and 8. This is the first program of the lecture: the blocks of sections 8, 9 and 11 that say "continues" are meant to be appended to it and run as one file.

```python
class Node:
    """One Raft server. Persistent: term, voted, log. Volatile: role, commit, next, match."""
    def __init__(self, i):
        self.id, self.term, self.voted, self.log = i, 0, None, []     # log: list of (term, command)
        self.role, self.commit, self.next, self.match = "follower", 0, {}, {}

    def last(self):                                  # (term, index) of the last entry
        return (self.log[-1][0] if self.log else 0, len(self.log))

    def see_term(self, term):                        # any message with a higher term makes us a follower of it
        if term > self.term:
            self.term, self.voted, self.role = term, None, "follower"

    def request_vote(self, term, cand, last_term, last_index):
        self.see_term(term)
        up_to_date = (last_term, last_index) >= self.last()           # the election restriction (paper, 5.4.1)
        grant = term == self.term and self.voted in (None, cand) and up_to_date
        if grant:
            self.voted = cand
        return self.term, grant

    def append_entries(self, term, prev_index, prev_term, entries, leader_commit):
        self.see_term(term)
        if term < self.term:
            return self.term, False                                    # a stale leader
        self.role = "follower"
        if prev_index > len(self.log) or (prev_index > 0 and self.log[prev_index - 1][0] != prev_term):
            return self.term, False                                    # the consistency check (paper, 5.3)
        for k, entry in enumerate(entries):
            i = prev_index + k
            if i < len(self.log) and self.log[i][0] != entry[0]:
                del self.log[i:]                                       # a conflict: drop it and everything after it
            if i >= len(self.log):
                self.log.append(entry)
        if leader_commit > self.commit:
            self.commit = min(leader_commit, prev_index + len(entries))
        return self.term, True

class Cluster:
    def __init__(self, n=5, count_old_terms=False):
        self.nodes, self.up, self.cut = [Node(i) for i in range(n)], set(range(n)), set()
        self.count_old_terms = count_old_terms     # True removes the rule of paper section 5.4.2 (a deliberate bug)
        self.leaders, self.committed, self.violations = {}, {}, []

    def reachable(self, a, b):
        return a in self.up and b in self.up and frozenset((a, b)) not in self.cut

    def elect(self, c):
        n = self.nodes[c]
        n.term, n.voted, n.role, votes = n.term + 1, c, "candidate", 1
        for p in range(len(self.nodes)):
            if p != c and self.reachable(c, p):
                term, grant = self.nodes[p].request_vote(n.term, c, *n.last())
                if term > n.term:
                    n.see_term(term); return False
                votes += grant
        if votes > len(self.nodes) // 2 and n.role == "candidate":
            n.role, n.next, n.match = "leader", {p: len(n.log) + 1 for p in range(len(self.nodes))}, {}
            if self.leaders.setdefault(n.term, c) != c:
                self.violations.append(f"two leaders in term {n.term}")
            return True
        return False

    def client(self, l, command):
        self.nodes[l].log.append((self.nodes[l].term, command))

    def replicate(self, l, p, limit=None):
        n, q = self.nodes[l], self.nodes[p]
        if n.role != "leader" or not self.reachable(l, p):
            return None
        ni = n.next[p]
        prev_term = n.log[ni - 2][0] if ni > 1 else 0
        entries = n.log[ni - 1:] if limit is None else n.log[ni - 1: ni - 1 + limit]
        term, ok = q.append_entries(n.term, ni - 1, prev_term, entries, n.commit)
        if term > n.term:
            n.see_term(term); return False
        if ok:
            n.match[p], n.next[p] = ni - 1 + len(entries), ni + len(entries)
        else:
            n.next[p] = max(1, ni - 1)                                 # back up one entry and try again
        self.advance_commit(l); self.record(p)
        return ok

    def advance_commit(self, l):
        n = self.nodes[l]
        for N in range(len(n.log), n.commit, -1):
            copies = 1 + sum(1 for p in n.match if n.match[p] >= N)
            if copies > len(self.nodes) // 2 and (self.count_old_terms or n.log[N - 1][0] == n.term):   # paper 5.4.2
                n.commit = N
                break
        self.record(l)

    def record(self, i):                      # State Machine Safety: nobody may commit a different entry at an index
        n = self.nodes[i]
        for idx in range(1, n.commit + 1):
            if self.committed.setdefault(idx, n.log[idx - 1]) != n.log[idx - 1]:
                self.violations.append(f"index {idx}: {self.committed[idx]} was committed, then S{i + 1} committed {n.log[idx - 1]}")

terms = lambda node: [t for t, _ in node.log]

# ---- Figure 7 of the paper: a new leader (term 8) and six possible follower logs --------------------
LEADER = [1, 1, 1, 4, 4, 5, 5, 6, 6, 6]
FOLLOWERS = {"a": [1, 1, 1, 4, 4, 5, 5, 6, 6], "b": [1, 1, 1, 4], "c": [1, 1, 1, 4, 4, 5, 5, 6, 6, 6, 6],
             "d": [1, 1, 1, 4, 4, 5, 5, 6, 6, 6, 7, 7], "e": [1, 1, 1, 4, 4, 4, 4], "f": [1, 1, 1, 2, 2, 2, 3, 3, 3, 3, 3]}
print("Figure 7: AppendEntries rounds until a follower's log equals the leader's (leader term 8)")
for name, flog in FOLLOWERS.items():
    c = Cluster(3)
    c.nodes[0].log, c.nodes[0].term = [(t, f"cmd{i}") for i, t in enumerate(LEADER)], 8
    c.nodes[1].log, c.nodes[1].term = [(t, f"x{i}") for i, t in enumerate(flog)], 7
    c.nodes[0].role, c.nodes[0].next = "leader", {1: 11, 2: 11}
    c.client(0, "new entry in term 8")                       # a new leader first appends an entry of its own term
    c.up = {0, 1}
    rounds = 0
    while terms(c.nodes[1]) != terms(c.nodes[0]):
        c.replicate(0, 1); rounds += 1
    print(f"  ({name}) follower {flog}  ->  {terms(c.nodes[1])}   rounds: {rounds}")

# ---- Figure 8 of the paper: why a leader must not count copies of an OLD-term entry --------------------
def figure8(branch, count_old_terms):
    c = Cluster(5, count_old_terms)
    S = c.nodes
    for n in S:
        n.log, n.term = [(1, "e1")], 1
    show = lambda tag: print(f"  {tag:50s}" + " ".join(f"S{n.id + 1}{terms(n)}" for n in S) + f"   commit {[n.commit for n in S]}")
    c.elect(0); c.client(0, "e2"); c.replicate(0, 1)                   # (a) S1 leads term 2; index 2 reaches S2 only
    c.up = {1, 2, 3, 4}; show("(a) S1 copies index 2 to S2")
    c.up = {2, 3, 4}; c.elect(4); c.client(4, "e2'")                   # (b) S1 is down; S5 wins term 3 with S3, S4
    c.up = {0, 1, 2, 3}; show("(b) S5 won term 3, wrote index 2")
    S[0].role, S[0].commit = "follower", 0                              # (c) S5 is down; S1 restarts and wins term 4
    while not c.elect(0): pass                                          # S1 needs two tries: S3 and S4 already voted in term 3
    c.client(0, "e3")
    c.replicate(0, 1, limit=0)                                          # S2 already has index 2
    c.replicate(0, 2); c.replicate(0, 2, limit=1)                       # S3 lacks it: back up one entry, send index 2 only
    show("(c) index 2 (term 2) on S1,S2,S3")
    if branch == "d":                                                   # (d) S1 crashes; S5 returns and is elected
        c.up = {1, 2, 3, 4}
        tries = 1
        while not c.elect(4): tries += 1
        c.client(4, "e4")
        for p in (1, 2, 3):
            while c.replicate(4, p) is False: pass
        show(f"(d) S5 won term {S[4].term} after {tries} tries")
    else:                                                               # (e) S1 first copies a term-4 entry to a majority
        c.replicate(0, 1); c.replicate(0, 2)
        c.up = {1, 2, 3, 4}
        ok = c.elect(4)
        show(f"(e) term-4 entry on a majority; S5 wins? {ok}")
    return c.violations

print("\nFigure 8: the leader counts copies of an entry from an earlier term as committed?")
for count_old in (False, True):
    for branch in ("d", "e"):
        print(f" rule of paper 5.4.2 {'REMOVED' if count_old else 'kept   '}, branch ({branch}):")
        v = figure8(branch, count_old)
        print("   safety violations:", f"{len(v)}, first: {v[0]}" if v else "none")
```

Output:

```text
Figure 7: AppendEntries rounds until a follower's log equals the leader's (leader term 8)
  (a) follower [1, 1, 1, 4, 4, 5, 5, 6, 6]  ->  [1, 1, 1, 4, 4, 5, 5, 6, 6, 6, 8]   rounds: 2
  (b) follower [1, 1, 1, 4]  ->  [1, 1, 1, 4, 4, 5, 5, 6, 6, 6, 8]   rounds: 7
  (c) follower [1, 1, 1, 4, 4, 5, 5, 6, 6, 6, 6]  ->  [1, 1, 1, 4, 4, 5, 5, 6, 6, 6, 8]   rounds: 1
  (d) follower [1, 1, 1, 4, 4, 5, 5, 6, 6, 6, 7, 7]  ->  [1, 1, 1, 4, 4, 5, 5, 6, 6, 6, 8]   rounds: 1
  (e) follower [1, 1, 1, 4, 4, 4, 4]  ->  [1, 1, 1, 4, 4, 5, 5, 6, 6, 6, 8]   rounds: 6
  (f) follower [1, 1, 1, 2, 2, 2, 3, 3, 3, 3, 3]  ->  [1, 1, 1, 4, 4, 5, 5, 6, 6, 6, 8]   rounds: 8

Figure 8: the leader counts copies of an entry from an earlier term as committed?
 rule of paper 5.4.2 kept   , branch (d):
  (a) S1 copies index 2 to S2                       S1[1, 2] S2[1, 2] S3[1] S4[1] S5[1]   commit [0, 0, 0, 0, 0]
  (b) S5 won term 3, wrote index 2                  S1[1, 2] S2[1, 2] S3[1] S4[1] S5[1, 3]   commit [0, 0, 0, 0, 0]
  (c) index 2 (term 2) on S1,S2,S3                  S1[1, 2, 4] S2[1, 2] S3[1, 2] S4[1] S5[1, 3]   commit [0, 0, 0, 0, 0]
  (d) S5 won term 5 after 2 tries                   S1[1, 2, 4] S2[1, 3, 5] S3[1, 3, 5] S4[1, 3, 5] S5[1, 3, 5]   commit [0, 0, 0, 3, 3]
   safety violations: none
 rule of paper 5.4.2 kept   , branch (e):
  (a) S1 copies index 2 to S2                       S1[1, 2] S2[1, 2] S3[1] S4[1] S5[1]   commit [0, 0, 0, 0, 0]
  (b) S5 won term 3, wrote index 2                  S1[1, 2] S2[1, 2] S3[1] S4[1] S5[1, 3]   commit [0, 0, 0, 0, 0]
  (c) index 2 (term 2) on S1,S2,S3                  S1[1, 2, 4] S2[1, 2] S3[1, 2] S4[1] S5[1, 3]   commit [0, 0, 0, 0, 0]
  (e) term-4 entry on a majority; S5 wins? False    S1[1, 2, 4] S2[1, 2, 4] S3[1, 2, 4] S4[1] S5[1, 3]   commit [3, 0, 0, 0, 0]
   safety violations: none
 rule of paper 5.4.2 REMOVED, branch (d):
  (a) S1 copies index 2 to S2                       S1[1, 2] S2[1, 2] S3[1] S4[1] S5[1]   commit [0, 0, 0, 0, 0]
  (b) S5 won term 3, wrote index 2                  S1[1, 2] S2[1, 2] S3[1] S4[1] S5[1, 3]   commit [0, 0, 0, 0, 0]
  (c) index 2 (term 2) on S1,S2,S3                  S1[1, 2, 4] S2[1, 2] S3[1, 2] S4[1] S5[1, 3]   commit [2, 0, 0, 0, 0]
  (d) S5 won term 5 after 2 tries                   S1[1, 2, 4] S2[1, 3, 5] S3[1, 3, 5] S4[1, 3, 5] S5[1, 3, 5]   commit [2, 0, 0, 3, 3]
   safety violations: 4, first: index 2: (2, 'e2') was committed, then S5 committed (3, "e2'")
 rule of paper 5.4.2 REMOVED, branch (e):
  (a) S1 copies index 2 to S2                       S1[1, 2] S2[1, 2] S3[1] S4[1] S5[1]   commit [0, 0, 0, 0, 0]
  (b) S5 won term 3, wrote index 2                  S1[1, 2] S2[1, 2] S3[1] S4[1] S5[1, 3]   commit [0, 0, 0, 0, 0]
  (c) index 2 (term 2) on S1,S2,S3                  S1[1, 2, 4] S2[1, 2] S3[1, 2] S4[1] S5[1, 3]   commit [2, 0, 0, 0, 0]
  (e) term-4 entry on a majority; S5 wins? False    S1[1, 2, 4] S2[1, 2, 4] S3[1, 2, 4] S4[1] S5[1, 3]   commit [3, 2, 2, 0, 0]
   safety violations: none
```

Read the handlers against the paper. `request_vote` implements the vote rule: one vote per term (`self.voted in (None, cand)`) and the comparison of `(last_term, last_index)` tuples, which is exactly the "later term, else longer log" definition of up to date. `append_entries` is the consistency check, the conflict deletion and the commit update. `advance_commit` is section 5.4.2: it counts copies only for entries of the leader's current term, unless the flag removes the rule.

The Figure 7 rounds follow from the leader's loop. The leader starts `next` at 11, just past its own last entry, as the paper says. Follower (b) has four entries, so the check fails at next 11, 10, 9, 8, 7 and 6 and succeeds at 5: seven rounds. Follower (c) holds an extra entry at index 11 from term 6. The leader's new entry at index 11 has term 8, so the first AppendEntries conflicts, deletes the follower's entry and appends the leader's: one round.

The Figure 8 lines show the commit rule at work. With the rule kept, S1's commit index in (c) is 0, although the term-2 entry is on three servers. In (d) S5 needed two tries, since S2, S3 and S4 had already voted in term 4, and won in term 5. With the rule removed, S1 commits index 2 in (c). When S5 and S4 later commit a different entry at index 2, the checker reports a State Machine Safety violation at index 2 (four reports of the same conflict): two servers applying different commands at one index, the one property Raft must never break. In branch (e) both versions are safe, because a term-4 entry on a majority commits the earlier entries and S5 cannot collect votes.

## 8. Persist before you answer

The paper's Figure 2 marks current term, voted-for and the log as state "updated on stable storage before responding to RPCs". The code above kept them in memory. This continuation shows what the vote rule is for: a server that forgets its vote across a restart can vote twice in one term.

```python
# continues the first program of this lecture (the Raft core): run them as one file
# A server must write its term, its vote and its log to disk BEFORE it answers an RPC (paper, Figure 2).
# What if S3 forgets its vote when it restarts?
for forgets in (True, False):
    c = Cluster(3)
    c.up = {0, 2}; c.elect(0)                    # S1 wins term 1 with S3's vote
    if forgets:
        c.nodes[2].voted = None                  # S3 restarts and has lost its vote
    c.up = {1, 2}; won = c.elect(1)              # S2 also stands in term 1 and asks S3
    print(f"S3 {'forgets' if forgets else 'remembers'} its vote: S2 wins term {c.nodes[1].term}? {won};  violations: {c.violations}")
```

Output:

```text
S3 forgets its vote: S2 wins term 1? True;  violations: ['two leaders in term 1']
S3 remembers its vote: S2 wins term 1? False;  violations: []
```

In the first run S3 voted for S1, restarted without its vote, and voted for S2 in the same term. Both won with S3's vote, and the cluster records two leaders in term 1. In the second run S3 remembers and refuses. Every "at most one" in the protocol depends on a write that reached disk before the reply left. Real servers pay for that with an fsync per vote and per batch of entries, which is part of the cost of consensus, and the reason a disk with an unreliable flush can break a correct protocol.

## 9. What a passing random test proves

The scripted schedules prove one thing each. A random search could in principle find bugs nobody thought of, so here is one, using the same classes. A schedule is 400 random steps: an election timer firing, a client write, an AppendEntries to a random peer (maybe a short batch), a crash, a restart, a cut or healed link. After every step it checks Election Safety (one leader per term), State Machine Safety (no index committed with two different entries), and Log Matching.

```python
# continues the first program of this lecture (the Raft core): run them as one file
import itertools, random

def log_matching_broken(c):
    """Paper Figure 3: if two logs have an entry with the same index and term, the logs agree up to that index."""
    for a, b in itertools.combinations(c.nodes, 2):
        for i in range(min(len(a.log), len(b.log))):
            if a.log[i][0] == b.log[i][0] and a.log[:i + 1] != b.log[:i + 1]:
                return f"S{a.id + 1} and S{b.id + 1} differ at or before index {i + 1} but share the term there"

def schedule(seed, count_old_terms, steps=400, n=5):
    """A random schedule of whole RPCs, crashes, restarts and cut links. Returns (first safety problem or None, highest committed index)."""
    rnd, c = random.Random(seed), Cluster(n, count_old_terms)
    for step in range(steps):
        a, i, j = rnd.random(), rnd.randrange(n), rnd.randrange(n)
        leaders = [k for k in c.up if c.nodes[k].role == "leader"]
        if a < (0.02 if leaders else 0.15) and i in c.up:       # an election timer fires (rarely while a leader exists)
            c.elect(i)
        elif a < 0.20 and leaders:
            c.client(rnd.choice(leaders), f"c{step}")            # a client writes to a server that believes it leads
        elif a < 0.75 and (leaders or i != j):
            sender = rnd.choice(leaders) if leaders and rnd.random() < 0.8 else i
            if sender != j:
                c.replicate(sender, j, limit=rnd.choice([None, 0, 1, 2]))   # AppendEntries, maybe a short batch
        elif a < 0.83:
            if i in c.up and len(c.up) > 2: c.up.discard(i)      # crash (a majority always stays up)
        elif a < 0.91:
            if i not in c.up: c.up.add(i); c.nodes[i].role, c.nodes[i].commit = "follower", 0   # restart: term, vote, log survive
        elif i != j:
            c.cut ^= {frozenset((i, j))}                         # cut or heal one link
        problem = (c.violations or [None])[0] or log_matching_broken(c)
        if problem:
            return problem, max(c.committed or [0])
    return None, max(c.committed or [0])

SEEDS = 3000
for count_old in (False, True):
    runs = [schedule(s, count_old) for s in range(SEEDS)]
    broken = [(s, p) for s, (p, _) in enumerate(runs) if p]
    mean_commit = sum(m for _, m in runs) / SEEDS
    print(f"rule of 5.4.2 {'REMOVED' if count_old else 'kept   '}: {len(broken)} of {SEEDS} random schedules broke a safety property; mean highest committed index {mean_commit:.1f}")
```

Output:

```text
rule of 5.4.2 kept   : 0 of 3000 random schedules broke a safety property; mean highest committed index 4.4
rule of 5.4.2 REMOVED: 0 of 3000 random schedules broke a safety property; mean highest committed index 4.4
```

Two things stand out. The checks are not vacuous: schedules commit entries (a mean highest committed index of 4.4). And the broken variant passes just as cleanly. Figure 8 needs a leader to crash at the right moment, another to win a term and write one entry without replicating it, a restart, and an election in the right order. A random walk through the same space is very unlikely to produce that order. The lesson for anyone testing a consensus implementation is that random fault injection finds some bugs but its silence is weak evidence, and the hard cases, such as the paper's own figures, should be written down as directed schedules.

What the checks cover: Election Safety is the `leaders` record in `Cluster.elect`. State Machine Safety is `Cluster.record`, which remembers the first entry committed at each index and flags any later server that commits a different one. Log Matching is `log_matching_broken`. Leader Completeness and Leader Append-Only are not checked on their own. A Leader Completeness violation is caught only if a server later commits a different entry at that index before the schedule ends. Nothing checks liveness: a schedule that never elects a leader passes. The paper reports a formal specification of the algorithm in TLA+, about 400 lines, and says the authors "mechanically proven the Log Completeness Property" (its name for Leader Completeness) with the TLA proof system, relying on invariants not mechanically checked, for example type safety; the informal proof of State Machine Safety "relies on the specification alone" [Raft]. Model checking and history testing under faults are not taught in this course yet; they would make a lecture of their own.

## 10. Election timing, in a simulation and in a real cluster

Here is the event-driven simulator behind the numbers of section 3. The leader of five crashes at time 0. Each follower's election timer was last reset when the final heartbeat reached it. A candidate votes for itself, asks the others, and wins at three votes. A server that grants a vote restarts its own timer. It is a separate program.

```python
import heapq, itertools, math, random

def election(rnd, tmin, tmax, cap=10.0):
    """The leader of 5 crashes at t = 0. Returns (seconds until a new leader wins, rounds it took) or (None, rounds) at the cap.
    My simplifications: all logs are equally up to date; one-way delay is lognormal with a 7.5 ms median."""
    delay = lambda: rnd.lognormvariate(math.log(0.0075), 0.4)
    timeout = lambda: rnd.uniform(tmin, tmax)
    term = {i: 1 for i in range(1, 5)}; voted = {i: None for i in range(1, 5)}
    votes, gen, events, tick = {}, {i: 0 for i in range(1, 5)}, [], itertools.count()
    push = lambda t, kind, *a: heapq.heappush(events, (t, next(tick), kind, a))
    def arm(i, now):                                     # (re)start follower i's election timer
        gen[i] += 1
        push(now + timeout(), "timer", i, gen[i])
    u = rnd.uniform(0, tmin / 2)                         # the last heartbeat went out u seconds before the crash
    for i in range(1, 5):
        gen[i] += 1
        push(-u + delay() + timeout(), "timer", i, gen[i])   # its arrival reset this follower's timer
    while events:
        now, _, kind, a = heapq.heappop(events)
        if now > cap: return None, max(term.values()) - 1
        if kind == "timer":
            i, g = a
            if g != gen[i]: continue                     # a stale timer: it was reset
            term[i] += 1; voted[i] = i; votes[i] = 1     # become a candidate for a new term
            arm(i, now)                                  # its own timer restarts, for the next split-vote retry
            for j in range(1, 5):
                if j != i: push(now + delay(), "ask", j, i, term[i])
        elif kind == "ask":
            j, cand, t = a
            if t > term[j]:                              # a newer term: step down and forget our vote
                term[j], voted[j] = t, None
                votes.pop(j, None)
            if t == term[j] and voted[j] in (None, cand):
                voted[j] = cand; arm(j, now)             # granting a vote resets the timer too
                push(now + delay(), "vote", cand, t)
        elif kind == "vote":
            cand, t = a
            if t == term[cand] and cand in votes:
                votes[cand] += 1
                if votes[cand] >= 3: return now, t - 1   # a majority of the 5 servers
    return None, 0

def pct(xs, q): xs = sorted(xs); return xs[min(len(xs) - 1, int(q * len(xs)))]

print("election timeout   finished in 10 s (of 2,000)   median   p99  (both count only the elections that finished)   share needing >1 round   (seed 6)")
for lo, hi in ((0.150, 0.150), (0.150, 0.155), (0.150, 0.200), (0.150, 0.300)):
    rnd = random.Random(6)
    res = [election(rnd, lo, hi) for _ in range(2000)]
    done = [t for t, _ in res if t is not None]
    label = f"{lo * 1000:.0f}-{hi * 1000:.0f} ms"
    print(f"{label:16s} {len(done):12d} {pct(done, 0.5) * 1000:10.0f} ms {pct(done, 0.99) * 1000:6.0f} ms {sum(r > 1 for t, r in res) / len(res) * 100:44.1f}%")
```

Output:

```text
election timeout   finished in 10 s (of 2,000)   median   p99  (both count only the elections that finished)   share needing >1 round   (seed 6)
150-150 ms                371        322 ms   8392 ms                                         93.8%
150-155 ms               1996       1195 ms   7460 ms                                         90.5%
150-200 ms               2000        154 ms    521 ms                                         21.6%
150-300 ms               2000        168 ms    423 ms                                          6.4%
```

With every timeout fixed at 150 ms, 93.8% of elections needed more than one round and 81.5% had no leader after 10 seconds. Randomizing between 150 and 300 ms cut the elections needing a second round to 6.4% and gave a median of 168 ms to a new leader (99th percentile 423 ms). The median and 99th-percentile columns count only the elections that finished within the 10-second cap. For the fixed 150 ms row that is 371 of the 2,000, so its 322 ms median describes the lucky ones, not the typical crash: most of those elections never finished, and the finished column says so beside each median.

![[diagram: 04-election-timeouts | Split votes and time to a new leader for four timeout ranges, in my simulation.]]

My model is simpler than the paper's experiment, so compare shapes, not numbers. The paper (Figure 16) used five real servers with a broadcast time of roughly 15 ms. It gave the servers different log lengths, so that some candidates were ineligible, and triggered a synchronized heartbeat before crashing the leader, to encourage split votes. Its results: without randomness, election "consistently took longer than 10 seconds"; with 5 ms of randomness, a median downtime of 287 ms; with 50 ms of randomness, a worst case of 513 ms over 1,000 trials [Raft]. My 150 to 155 ms row has a median of 1,195 ms, my 150 to 200 ms row a 99th percentile of 521 ms. The two agree that fixed timeouts are catastrophic and that a spread of 50 ms or more fixes most of it. They differ on the details; the setups differ, and I have not tested which difference explains the gap.

The timeout can be pushed down, to a point. With an election timeout of 12 to 24 ms, the paper's election took 35 ms on average, but "lowering the timeouts beyond this point violates Raft's timing requirement: leaders have difficulty broadcasting heartbeats before other servers start new elections". Its advice is a conservative 150 to 300 ms. The requirement is $\text{broadcastTime} \ll \text{electionTimeout} \ll \text{MTBF}$, where MTBF is the mean time between failures of a single server [Raft]. If message delays approach the time between crashes, "candidates will not stay up long enough to win an election" and the cluster stops making progress, though it never makes an incorrect decision [Raft]. etcd turns the inequality into advice: set the heartbeat interval near the round-trip time between members (0.5 to 1.5 times), and the election timeout at least 10 times the round-trip time; its defaults are 100 ms and 1000 ms, and a higher election timeout "takes longer time to detect a leader failure" [EtcdTuning]. Its failure-modes page says the same about repair: after a leader failure, it takes "about an election timeout to elect a new leader" [EtcdFailures].

The block below checks this on a real cluster. It starts three etcd members (v3.7.4, 127.0.0.1 only; download etcd and set `ETCD_DIR`) with an election timeout of 500 ms and a heartbeat of 50 ms, kills the leader three times, and in the last part freezes the leader (`NtSuspendProcess` on Windows, `SIGSTOP` elsewhere), as a long garbage-collection pause would. Its output is booleans, not timings, so it reproduces. It is a separate program, my run on one machine.

```python
# Elections and a paused leader in a real three-member etcd cluster (v3.7.4, Raft), 127.0.0.1 only, ports 48650 to 48655.
# Download etcd from github.com/etcd-io/etcd/releases/tag/v3.7.4, unzip it, and set ETCD_DIR to the folder with etcd and etcdctl.
import json, os, shutil, signal, subprocess, tempfile, time

ETCD_DIR = os.environ.get("ETCD_DIR", "etcd-v3.7.4-windows-amd64")
EXE = ".exe" if os.name == "nt" else ""
NAMES = ("n1", "n2", "n3")
CLIENT = {n: 48650 + i for i, n in enumerate(NAMES)}
PEER = {n: 48653 + i for i, n in enumerate(NAMES)}
ELECTION_MS, HEARTBEAT_MS = 500, 50                      # etcd's defaults are 1000 and 100
DATA, procs = tempfile.mkdtemp(), {}

def start(name):
    cluster = ",".join(f"{n}=http://127.0.0.1:{p}" for n, p in PEER.items())
    procs[name] = subprocess.Popen(
        [os.path.join(ETCD_DIR, "etcd" + EXE), "--name", name, "--data-dir", os.path.join(DATA, name), "--log-level", "error",
         "--heartbeat-interval", str(HEARTBEAT_MS), "--election-timeout", str(ELECTION_MS),
         "--listen-client-urls", f"http://127.0.0.1:{CLIENT[name]}", "--advertise-client-urls", f"http://127.0.0.1:{CLIENT[name]}",
         "--listen-peer-urls", f"http://127.0.0.1:{PEER[name]}", "--initial-advertise-peer-urls", f"http://127.0.0.1:{PEER[name]}",
         "--initial-cluster", cluster, "--initial-cluster-token", "demo"], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)

def ctl(*args, endpoints=None, timeout=1):
    eps = ",".join(f"127.0.0.1:{CLIENT[n]}" for n in (endpoints or procs))
    return subprocess.run([os.path.join(ETCD_DIR, "etcdctl" + EXE), f"--endpoints={eps}", f"--command-timeout={timeout}s", *args],
                          capture_output=True, text=True)

def status(name):
    out = ctl("endpoint", "status", "-w", "json", endpoints=[name])
    return json.loads(out.stdout)[0]["Status"] if out.returncode == 0 else None

def put(key, value, endpoints=None):
    return ctl("put", key, value, endpoints=endpoints).returncode == 0

def wait(cond, seconds=20):
    end = time.monotonic() + seconds
    while time.monotonic() < end:
        try:
            if cond(): return True
        except Exception:
            pass
        time.sleep(0.1)
    return False

def pause(name, on):                                     # the process freezes, as in a long garbage-collection pause, and then wakes
    if os.name == "nt":
        import ctypes
        handle = ctypes.windll.kernel32.OpenProcess(0x0800, False, procs[name].pid)      # PROCESS_SUSPEND_RESUME
        (ctypes.windll.ntdll.NtSuspendProcess if on else ctypes.windll.ntdll.NtResumeProcess)(handle)
        ctypes.windll.kernel32.CloseHandle(handle)
    else:
        procs[name].send_signal(signal.SIGSTOP if on else signal.SIGCONT)

def leader_of():
    for n in procs:
        s = status(n)
        if s and s["leader"] == s["header"]["member_id"]:
            return n, s["raftTerm"]
    return None

def settled():                                           # every member answers and they agree on the applied index
    ss = [status(n) for n in procs]
    return all(ss) and len({s["raftAppliedIndex"] for s in ss}) == 1

try:
    for n in NAMES: start(n)
    wait(lambda: leader_of() and put("warmup", "1"))
    print(f"three members, election timeout {ELECTION_MS} ms, heartbeat {HEARTBEAT_MS} ms")

    fast, terms_rose = [], []
    for trial in range(3):                               # kill the leader and time the next acknowledged write
        wait(settled)
        old, term = leader_of()
        t0 = time.monotonic()
        procs.pop(old).kill()
        ok = wait(lambda: put(f"after-{trial}", "1"), seconds=10)
        fast.append(ok and time.monotonic() - t0 < 5 * ELECTION_MS / 1000)
        new, term2 = leader_of()
        terms_rose.append(term2 > term and new != old)
        start(old)                                       # the old leader comes back as a follower
    print("3 leader crashes: a write was acknowledged within 5 election timeouts each time:", all(fast))
    print("3 leader crashes: a different server led, in a higher term, each time:", all(terms_rose))

    wait(settled)
    leader, term = leader_of()
    put("before-pause", "1")
    pause(leader, True)                                  # the leader freezes; it does not know
    others = [n for n in procs if n != leader]
    def new_leader():
        for n in others:
            s = status(n)
            if s and s["leader"] == s["header"]["member_id"] and s["raftTerm"] > term:
                return n, s["raftTerm"]
    elected = wait(lambda: new_leader() is not None)
    print("leader frozen: the other two elected a new leader in a higher term:", elected)
    print("leader frozen: a write was acknowledged by the new majority:", wait(lambda: put("during-pause", "1", endpoints=others)))
    pause(leader, False)                                 # the old leader wakes up
    ok = wait(lambda: (lambda s: s and s["raftTerm"] > term and s["leader"] != s["header"]["member_id"])(status(leader)))
    print("old leader wakes: it learns the higher term and is a follower again:", ok)
    print("old leader wakes: all three members end at the same applied index:", wait(settled))
    got = ctl("get", "during-pause", "--print-value-only", endpoints=[leader])
    print("old leader wakes: a read through it returns the write made while it was frozen:", got.stdout.strip() == "1")
finally:
    for n in list(procs):
        procs.pop(n).kill()
    time.sleep(0.5)
    shutil.rmtree(DATA, ignore_errors=True)
```

Output:

```text
three members, election timeout 500 ms, heartbeat 50 ms
3 leader crashes: a write was acknowledged within 5 election timeouts each time: True
3 leader crashes: a different server led, in a higher term, each time: True
leader frozen: the other two elected a new leader in a higher term: True
leader frozen: a write was acknowledged by the new majority: True
old leader wakes: it learns the higher term and is a follower again: True
old leader wakes: all three members end at the same applied index: True
old leader wakes: a read through it returns the write made while it was frozen: True
```

After each kill, a different server led in a higher term, and a write was acknowledged within 2.5 seconds, five election timeouts. The frozen leader is the first lecture's pause, now with a protocol around it. While it was frozen, the other two elected a leader in a higher term and acknowledged a write. When the old leader woke, it still believed it led its old term, until the first message carrying the higher term arrived. It then reverted to follower, caught up, and every member ended at the same applied index.

![[diagram: 04-paused-leader | A leader freezes, the others elect a leader in term 2 and commit a write, and the old leader wakes in term 1 and steps down on the first message with a higher term. What the old leader must not do in between is answer a read from its own state.]]

## 11. Reads: the leader must check that it is still the leader

A read changes no state, so it is tempting to skip the log and answer from the leader's own copy. Raft's paper warns against it: without extra measures a leader "might have been superseded by a newer leader of which it is unaware", and a stale read is not linearizable. The frozen leader of the last section is that leader. The paper's two precautions are the ones the dissertation spells out as five steps [Raft] [Ongaro14].

1. The leader must have committed an entry of its own term (the no-op of section 6). Until then it may not know which earlier entries are committed.
2. It saves its commit index as `readIndex`.
3. It sends a round of heartbeats and waits for a majority to acknowledge: no leader for a higher term can have existed when it sent them.
4. It waits for its state machine to apply at least up to `readIndex`.
5. It runs the query and replies.

This is cheaper than putting the read in the log, "since it avoids synchronous disk writes", and one round of heartbeats can serve any number of queued reads. A follower can serve reads if it asks the leader for a `readIndex` (steps 1 to 3) and then applies up to it (steps 4 and 5) [Ongaro14].

The block continues the program of section 7. It builds the schedule that breaks the naive read: S1 leads term 1 and commits `x=1`, then is cut off from the others without knowing it; S2 wins term 2, and a client writes `x=2` through S2. It also shows step 1 at work: S2, right after its election, has not yet learned that `x=1` is committed.

```python
# continues the first program of this lecture (the Raft core): run them as one file
# Read-only queries (Ongaro's dissertation, section 6.4). The state machine is one register x; a command is the string "x=<n>".
def value(node, upto):                                # the register after applying the first `upto` entries
    v = 0
    for _, cmd in node.log[:upto]:
        v = int(cmd.split("=")[1]) if cmd.startswith("x=") else v
    return v

def confirm_leadership(c, l):                         # one round of heartbeats: a majority must still accept this leader
    acks = 1 + sum(1 for p in range(len(c.nodes)) if p != l and c.replicate(l, p, limit=0) is True)
    return acks > len(c.nodes) // 2

def read(c, l, how):
    n = c.nodes[l]
    if how == "local":                                # answer from the leader's own state, no questions asked
        return value(n, n.commit)
    if not any(t == n.term for t, _ in n.log[:n.commit]):
        return "wait: no entry of my own term is committed yet"       # step 1: commit a no-op first
    read_index = n.commit                             # step 2: remember the commit index
    if not confirm_leadership(c, l):                  # step 3: a majority must still follow me
        return "refused: could not confirm leadership"
    return value(n, read_index)                       # steps 4 and 5: the state machine is at least this far; answer

def scenario(skip_noop=False):
    c = Cluster(3)
    c.elect(0); c.client(0, "x=1")                    # S1 leads term 1 and writes x=1
    c.replicate(0, 1); c.replicate(0, 2)              # a majority has it: committed. S2 has not yet heard the new commit index
    c.cut = {frozenset((0, 1)), frozenset((0, 2))}    # S1 is cut off from S2 and S3 but does not know it
    c.elect(1)                                        # S2 wins term 2 with S3's vote
    out = {}
    if skip_noop:
        out["new leader S2, read at its commit index, no no-op"] = value(c.nodes[1], c.nodes[1].commit)
    c.client(1, "no-op"); c.replicate(1, 2)           # S2 commits an entry of its own term; this commits everything before it
    c.client(1, "x=2"); c.replicate(1, 2)             # a client writes x=2 through the new leader: committed on S2 and S3
    out["old leader S1, local read"] = read(c, 0, "local")
    out["old leader S1, ReadIndex read"] = read(c, 0, "readindex")
    out["new leader S2, ReadIndex read"] = read(c, 1, "readindex")
    return out

print("S1 led term 1 and committed x=1, then was cut off. S2 won term 2. First row: a read right after the election.")
print("Other rows: after a client wrote x=2 through S2 (committed on S2 and S3).")
for what, answer in scenario(skip_noop=True).items():
    if "no no-op" in what:
        print(f"  {what:55s} -> {answer}   (but x=1 was committed: wrong)")
for what, answer in scenario().items():
    print(f"  {what:55s} -> {answer}")
```

Output:

```text
S1 led term 1 and committed x=1, then was cut off. S2 won term 2. First row: a read right after the election.
Other rows: after a client wrote x=2 through S2 (committed on S2 and S3).
  new leader S2, read at its commit index, no no-op       -> 0   (but x=1 was committed: wrong)
  old leader S1, local read                               -> 1
  old leader S1, ReadIndex read                           -> refused: could not confirm leadership
  new leader S2, ReadIndex read                           -> 2
```

![[diagram: 04-read-index | The five steps of a read through the leader, and the two stale answers they prevent. Step 1 prevents the 0 of a new leader that does not yet know its commit index; step 3 prevents the 1 of a deposed leader.]]

The local read at the cut-off S1 returned 1 after `x=2` had been committed: a stale read. The ReadIndex read refused, because it could not reach a majority. The new leader without the no-op returned 0, which is older than a committed write, and with the no-op it returned 2. Each step stops one wrong answer.

The alternative is a lease. The leader treats the heartbeats acknowledged by a majority as a lease: followers will not start an election for about an election timeout, so for that long it can answer reads with no communication. The dissertation says plainly that this "assumes a bound on clock drift across servers", that keeping the bound might be hard (it names scheduling and garbage collection pauses, virtual machine migrations and clock rate adjustments), that violating it "could return arbitrarily stale information", and that its author does not recommend it unless needed for performance [Ongaro14]. The etcd Raft library offers both kinds of read and says the lease kind "relies on the clock of the all the machines in raft group" [EtcdRaft]. Spanner uses leases for its Paxos leaders and states the rule it depends on, a disjointness invariant: each Paxos leader's lease interval is disjoint from every other leader's, which it enforces with TrueTime waits (for example, a leader must wait until TT.after(smax) is true before abdicating) [Spanner]. Lecture 1's pause is exactly the failure a lease must survive.

In etcd, "linearizability" is the default for reads and these go "through the Raft consensus process"; a serializable read skips it and "may access stale data with respect to quorum" [EtcdAPI]. What a client may then see is Lecture 5.

## 12. Changing the cluster, and trimming the log

Two operations every real cluster needs, summarized from the sources here; Lecture 8 runs them on a real etcd cluster. **Membership changes.** A new configuration changes the meaning of "majority", so the algorithm must take part in it. The paper's first answer is joint consensus: the cluster passes through a transitional configuration whose decisions need majorities of both the old and the new, so the two cannot decide independently [Raft]. The dissertation's simpler one adds or removes a single server at a time, which "preserve[s] safety simply, since at least one server overlaps any majority during the change", and says several single-server changes compose into a larger one. It also reports that the subtlest part was a server that is not in the new configuration disrupting a valid leader, which took "several insufficient solutions" before a working one based on heartbeats [Ongaro14]. **Log compaction.** A replica replaces the committed prefix of its log with a snapshot of the state and the last included index and term (Lecture 3, section 6). The paper adds a third RPC for sending a snapshot to a follower that has fallen behind the leader's retained log [Raft].

The etcd Raft library, in its README of the main branch (last commit 2026-11-19), calls itself the most widely used Raft library in production, a claim by its authors dated 2016. Its list goes past the paper: leadership transfer, "Automatic stepping down when the leader loses quorum", batching, pipelining and flow control of log replication, and the two kinds of read of section 11. It is built to be deterministic for testing: it models Raft as a state machine that takes a message, either a network message or a local timer tick, and returns messages, log entries and the next state, and the network and the disk belong to the caller [EtcdRaft]. That is the replicated-state-machine idea of Lecture 3 applied to the consensus module itself, and it is what lets a test script replay an exact schedule, as the code above does.

## Worked example

Every figure comes from my code in the blocks above; the real-cluster lines are my run of etcd 3.7.4.

1. **Election.** Fixed 150 ms timeouts: 93.8% of elections needed more than one round, and 81.5% had no leader after 10 s. Timeouts drawn from 150 to 300 ms: 6.4% needed a second round, and the median time to a new leader was 168 ms.
2. **Log repair.** The leader for term 8 has ten entries, `[1,1,1,4,4,5,5,6,6,6]`, and appends an eleventh of its own. The followers of Figure 7 needed 2, 7, 1, 1, 6 and 8 AppendEntries rounds. Follower (b), with four entries, took 7 because the leader backed up one entry at a time from index 11 to index 5.
3. **Commit rule.** In scenario (c), index 2 (term 2) is on S1, S2 and S3. With the rule kept, S1's commit index is 0, S5 later wins term 5 and overwrites index 2 on S2, S3 and S4, and there is no safety violation. With the rule removed, S1's commit index is 2, and the code reports a State Machine Safety violation at index 2.
4. **A random test.** In 3,000 random schedules with crashes, restarts and cut links, the kept rule gave 0 violations. With the rule removed, the same 3,000 schedules also gave 0.
5. **A read.** After x=2 was committed on the majority side, a local read at the cut-off leader returned 1, the ReadIndex read refused, and the read at the new leader returned 2. Without the no-op, the new leader's read returned 0.
6. **A real cluster.** Three leader kills: a different leader in a higher term every time, with a write acknowledged within five election timeouts. A frozen leader woke, stepped down and caught up.

The fourth result is the cautionary one: a clean random test did not tell the correct protocol from the broken one. The hand-built Figure 8 schedule did.

## Limits and open questions

**Established by the sources:** the properties of Figure 3, the algorithm of Figure 2, the proof sketch, the commit rule, and the authors' own timing measurements on their implementation; the five steps of a read through the leader and the clock assumption of lease reads (the dissertation); etcd's documented defaults and advice; the library authors' feature list.

**Mine:** the Raft code in this lecture and every number computed with it (the election timings under my delay model, the round counts, the violation counts, the 3,000 schedules, the read scenario). It is a teaching model: no persistence between calls, no network, one step at a time, no membership changes or snapshots, and a handful of choices I made that the paper leaves open. The etcd results are one version on one machine and report only yes or no facts.

**Contested or not opened.** I have not opened later verification work on Raft, so I make no statement about it beyond the paper's own TLA+ account. Whether lease reads are safe in practice depends on clock behavior in your deployment (Lecture 1); the dissertation advises against them unless needed. I did not run membership changes or snapshot transfer here; Lecture 8 runs them, and also covers a 2015 bug in the single-server method that this lecture does not.

**Open.** How to test a consensus implementation well. The sources here show that random schedules alone missed a known bug at the size I tried, and I have no source that says what mix of random and directed testing is enough. Model checking the specification, and checking recorded histories of a running cluster under injected faults, are the established answers in practice; Lecture 9 teaches them, building on the checker of Lecture 5.

Liveness is probabilistic. Safety is unconditional; progress is not. The paper says plainly that split votes "could repeat indefinitely" without randomization, and that with it they are made rare and quickly resolved [Raft]. Nothing in Raft makes a split vote impossible: that is the FLP result showing through [FLP]. Randomized timers, together with the timing requirement, make non-termination improbable, not impossible.

## In practice

**Decisions this informs.**

- *Cluster size and placement:* three or five members, in separate failure domains (Lecture 3, section 10). A leader failure costs about one election timeout of unavailability for writes.
- *Timeouts:* measure the round-trip time between members, set the heartbeat near it and the election timeout at least ten times it, and test with the slowest disk and the longest pause you have seen. A pause longer than the election timeout is a leader change.
- *Reads:* choose per call. Linearizable reads cost a heartbeat round; serializable ones may be stale. Do not enable lease reads unless you can state your clock-drift bound and monitor it.
- *Disks:* the term, the vote and the log must reach disk before a reply. A disk or a setting that lies about a flush can break a correct protocol.

**In a code review, look for:** a vote, term or log append answered before it is durable; a commit that counts replicas of an old-term entry; a read served from the leader's state with no leadership check; a lease read with no stated clock bound; a leader that does not commit a no-op in its new term; election timeouts of the same value on every server.

**Metrics to watch:** leader changes per hour (each one is a pause in writes); the term number (a rising term with no crash means pauses or timeouts set too low); the lag between commit and applied index; election duration; the time between heartbeats and its tail.

**A test worth writing:** the Figure 8 schedule, written by hand, against your implementation, and a frozen-leader test (a stop signal, a long wait, a resume) that asserts the old leader answers no read while it holds an old term.

**Common mistakes.** Treating a three-member cluster as safe when one member is down for maintenance. Putting the election timeout below the pause you can expect. Serving reads from followers without saying how stale. Believing a passing random test shows safety.

## Explain it back

<details><summary>Prompt: Walk a colleague through what happens from a leader crash to the next committed write.</summary>

A good explanation covers:
- A follower's election timeout fires; it increments the term, votes for itself, sends RequestVote; each server votes once per term; a majority wins.
- The election restriction: a voter refuses a candidate whose log is less up to date, so the winner holds every committed entry.
- Randomized timeouts and what they do to split votes (93.8% against 6.4% needing a second round in the simulation).
- The new leader's first act: replicate with AppendEntries, back up `nextIndex` until the logs match, overwrite conflicts, commit a no-op of its own term.
- Only then may it commit and acknowledge client writes.
</details>

<details><summary>Prompt: Explain Figure 8: why can an entry on a majority still be lost?</summary>

A good explanation covers:
- The sequence: term-2 entry copied to S2 only, S5 wins term 3, S1 returns in term 4 and copies the old entry to S3.
- The election restriction compares the last term, so S5, with a term-3 last entry, can still win and overwrite.
- The rule: count replicas only for entries of the current term; older entries are committed indirectly.
- The experiment: with the rule removed, a State Machine Safety violation at index 2; the random test did not find it.
</details>

<details><summary>Prompt: How do you serve a linearizable read through the leader without writing it to the log? What goes wrong at each step you skip?</summary>

A good explanation covers:
- The five steps: committed entry of own term (the no-op), save readIndex, heartbeat round to a majority, wait for apply, answer.
- Skip step 1: a new leader can return a value older than a committed write (0 against 1 in the toy).
- Skip step 3: a deposed leader returns a stale value (1 against 2 in the toy); the frozen leader of the real run is that case.
- The lease alternative: no messages, but it assumes bounded clock drift; arbitrarily stale if violated.
</details>

<details><summary>Prompt: A leader is paused for a minute and wakes up. What happens, and what must it not do?</summary>

A good explanation covers:
- The followers' election timeouts fire; they elect a new leader in a higher term; writes continue.
- The old leader wakes believing it leads the old term; the first message with a higher term makes it revert to follower and catch up.
- Until then it must not answer reads from local state and must not count itself as committing new writes: anything it acknowledges needs a majority, which it cannot get.
- In the real cluster all members ended at the same applied index, and the write made during the pause was visible through the old leader.
</details>

## Interview questions

<details><summary>Question: What does Raft guarantee, and what does it assume? How would you set its timeouts?</summary>

Model answer. Safety under all non-Byzantine conditions: it never returns an incorrect result despite delays, partitions, loss, duplication and reordering. Availability as long as a majority is up and can talk to each other and to clients, so five servers tolerate two failures. It does not depend on timing for safety, only for liveness: clock faults and long delays cause availability problems, not wrong answers. That is the FLP lesson: a timing assumption is added in one place, the election timeout. The paper requires broadcast time much smaller than the election timeout, itself much smaller than the mean time between failures. In practice etcd advises a heartbeat near the round-trip time and an election timeout at least ten times the round-trip time, defaults 100 ms and 1000 ms. Too low an election timeout makes leaders change on a pause.

Weak answer: "Raft is fault tolerant, it elects a leader when one fails." It does not say what is safe and what is only live, and gives no guidance on timeouts.

Follow-up: Why must the timeouts be randomized? With fixed timeouts, 93.8% of simulated elections needed more than one round and 81.5% had no leader after 10 s; with 150 to 300 ms, 6.4% needed a second round.
</details>

<details><summary>Question: The leader crashes. Describe everything until the next write is committed.</summary>

Model answer. Followers stop hearing heartbeats; the first election timeout to fire makes that server increment its term, vote for itself and send RequestVote. Each server votes once per term and only for a candidate whose log is at least as up to date (later last term, else longer). A majority wins, so the winner holds every committed entry. It starts `nextIndex` after its last entry and sends AppendEntries; a failed consistency check makes it back up one entry at a time until the logs match, then followers delete conflicting entries and take the leader's; the check gives Log Matching. It appends a no-op in its own term and commits it when a majority has it, which commits older entries with it. Only then are new client writes committed and acknowledged. Unavailability is about one election timeout.

Weak answer: "A new leader is elected and copies its log to the others." It omits the vote rules, the conflict repair and the no-op.

Follow-up: What happens to entries on the old leader that were never committed? They may be overwritten; no client heard "done" for them.
</details>

<details><summary>Question: Why does a candidate need a majority and an up-to-date log? Argue that no committed entry is lost.</summary>

Model answer. A committed entry is on a majority. A winner needs a majority. Two majorities share a server, and that server holds the entry and votes once per term; it denies the vote to a candidate that is less up to date, so a candidate lacking the entry cannot win. The paper's proof takes the smallest later term $U$ whose leader lacks the entry: the voter had the entry (leaders never delete, followers delete only on conflict), granted its vote, so the candidate's log was at least as up to date; with equal last terms it was at least as long, with a larger last term the earlier leader had the entry and Log Matching carries it. Contradiction. It uses the one-vote rule, the comparison and conflict-only deletion; a server that forgets its vote on restart breaks it (two leaders in a term, in the lecture's run).

Weak answer: "Majorities overlap, so it works." It leaves out why the overlapping server's vote protects the entry and what the up-to-date rule is.

Follow-up: Why must term, vote and log be on disk before replying? Otherwise a restart can vote twice in a term.
</details>

<details><summary>Question: An entry from an earlier term is on three of five servers. Is it committed?</summary>

Model answer. Not necessarily. Figure 8: S1 writes index 2 in term 2 and copies it to S2, S5 wins term 3 and writes its own index 2, S1 returns in term 4 and copies the term-2 entry to S3, so three of five hold it. If S1 crashes, S5 can still win a later term (its last term is 3, higher than 2 or 1) and overwrite index 2 everywhere. So a leader commits by counting replicas only for entries of its current term; an earlier entry is committed indirectly when a current-term entry after it reaches a majority. That is why a new leader commits a no-op. In my replay, removing the rule produced a State Machine Safety violation at index 2, which a random test of 3,000 schedules never found.

Weak answer: "Yes, a majority has it." Exactly the intuition Figure 8 refutes.

Follow-up: Why does the election restriction not fix this? It compares last term and length of the whole log, not the entries individually, so a candidate with a higher last term can win while missing an old-term entry that is on a majority but was never committed.
</details>

<details><summary>Question: How do you serve a linearizable read from a Raft cluster without putting it in the log?</summary>

Model answer. The leader (1) makes sure it has committed an entry of its own term, so its commit index is current (the no-op); (2) records its commit index as readIndex; (3) sends heartbeats and waits for a majority, which shows no leader of a higher term existed; (4) waits until its state machine has applied to readIndex; (5) runs the query. It avoids a disk write per read, and one heartbeat round can cover many reads; a follower can do 4 and 5 after asking the leader for a readIndex. In the lecture's toy, a local read at a cut-off old leader returned 1 after x=2 was committed; the ReadIndex read refused; skipping the no-op made a new leader return 0. A lease read skips step 3 and relies on bounded clock drift; the dissertation does not recommend it unless performance requires it. etcd serves linearizable reads through Raft by default and serializable reads, which may be stale, on request.

Weak answer: "Read from the leader." The leader may be a deposed one; that is the stale-read bug the dissertation says was found in real implementations.

Follow-up: What breaks a lease read? A paused leader or a clock beyond the drift bound: it answers from its state while another leader has been elected.
</details>

<details><summary>Question: A leader hits a one-minute garbage-collection pause and wakes up. What happens?</summary>

Model answer. During the pause its followers time out, elect a new leader in a higher term, and keep committing writes with a majority. When the old leader wakes, it still believes it leads its old term and may send AppendEntries or answer a read; the first message it receives carrying a higher term makes it revert to follower. Its appended-but-uncommitted entries are overwritten. What it must not do is answer reads from local state, or tell a client a write is committed without a majority; that is why reads need the heartbeat round. I tested it on a three-member etcd: the other two elected a new leader and acknowledged a write; the woken leader became a follower, caught up, and all members ended at the same applied index. A lease-based design would need the lease to expire first.

Weak answer: "The old leader is dead, so nothing happens." It is not dead; terms are how the cluster tells it so.

Follow-up: How is this related to the fencing token of Lecture 1? The term is the fencing token: a number that only grows and that lets receivers reject the old holder.
</details>

<details><summary>Question: How does a Raft cluster change its membership safely?</summary>

Model answer. A configuration changes what "majority" means, so the change goes through the log. The paper's joint consensus passes through a configuration where decisions need majorities of both the old and the new one, then switches to the new one; the dissertation's simpler method changes one server at a time, which is safe because at least one server overlaps any majority across the change, and composes into bigger changes. A subtle part is a server removed from the configuration disrupting a valid leader with its elections, which the dissertation fixed with a heartbeat-based rule. This lecture did not run membership changes, so I answer from the sources; Lecture 8 runs them, and adds the rule that a leader must commit an entry of its own term before it starts a change.

Weak answer: "Update the config file on every server and restart." Servers then briefly disagree on what a majority is, and two leaders can be elected in one term.

Follow-up: Why add a new member as a non-voter first? It catches up on the log without being counted, so a slow new member cannot stall commits (the dissertation describes catching a new server up before it counts).
</details>

## Check yourself

<details><summary>Why can two servers not both win the same term?</summary>Each wins with votes from a majority of the full cluster, and each server votes for at most one candidate per term. Any two majorities share at least one server, and that server's single vote can only have gone to one of the candidates.</details>

<details><summary>An AppendEntries succeeds. What does the leader now know?</summary>That the follower's log is identical to its own up through the new entries. The follower accepts only if it has an entry at the previous index with the previous term, and by induction the Log Matching Property then covers everything before it. A failure means the follower has no entry at the previous index with the previous term, so the leader backs up one entry and tries again.</details>

<details><summary>S5's log ends with an entry of term 3. S2's log ends with an entry of term 2. If S5 asks S2 for its vote in the same term, will S2 grant it?</summary>Yes, if S2 has not voted yet in that term. S5's last term, 3, is later than S2's last term, 2, so S5's log counts as more up to date. In the reverse direction, S2 asking S5, S5 would refuse.</details>

<details><summary>In Figure 8(c) the term-2 entry is on three of five servers. Why is it still not committed?</summary>A leader may commit an entry from an earlier term only indirectly, after an entry of its own term has reached a majority. Here S5, whose last entry has term 3, can still win a later election and overwrite the term-2 entry. In my replay, counting that entry as committed produced a State Machine Safety violation.</details>

<details><summary>Why must a leader exchange heartbeats with a majority before answering a read?</summary>Because it may have been deposed without knowing it. The majority's acknowledgments show that no leader of a higher term existed when the heartbeats were sent, so the commit index it saved is the newest. Without the round, the cut-off leader of the lecture's toy answered 1 after x=2 had been committed.</details>

## References
