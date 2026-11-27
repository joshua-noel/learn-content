---
format: 2
course: distributed-systems
order: 6
slug: distributed-transactions
title: Distributed transactions
promise: Explain two-phase commit step by step, say exactly why it blocks and what that costs in locks, compare the ways to avoid the blocking, and choose between an atomic commit and a saga.
visibility: public
video: false
minutes: 38
objectives:
  - Trace two-phase commit through a failure-free run, and say which writes to disk must happen before which messages.
  - Decide, for each moment the coordinator can crash, whether the surviving participants can finish alone or must wait.
  - Compute how long a participant holds locks in a failure-free commit, and how many transactions are in doubt at a given rate.
  - Explain how one in-doubt transaction stalls unrelated work, and compare Paxos Commit and Spanner's arrangement as ways to avoid it.
  - Choose between an atomic commit and a saga for a given operation, and say what a saga's compensations must guarantee.
prerequisites: [data-models-transaction-boundaries, partitioning-replication-consistency, rpc-and-retries, consensus-and-raft]
sources:
  - { id: MIT5840, title: "MIT 6.5840 (2026) Lecture 11 notes: Distributed Transactions (read 2026-11-25)", url: "https://pdos.csail.mit.edu/6.824/notes/l-2pc.txt", used_for: "the protocol without failures; what a participant and the coordinator must write to disk; unilateral abort before voting; blocking after voting; forgetting; Raft and 2PC solve different problems" }
  - { id: GrayLamport, title: "Gray and Lamport, Consensus on Transaction Commit (arXiv cs/0408036v1; MSR-TR-2003-96, 1 January 2004, revised 19 April 2004)", url: "https://arxiv.org/abs/cs/0408036", used_for: "the commit problem and its safety and liveness conditions; the cost of two-phase commit; why it blocks; Paxos Commit; Figure 4 message and write counts" }
  - { id: Spanner, title: "Corbett et al., Spanner: Google's Globally-Distributed Database (OSDI 2012)", url: "https://www.usenix.org/system/files/conference/osdi12/osdi12-final-16.pdf", used_for: "two-phase commit over Paxos groups; single-group transactions bypass it; prepare as a Paxos write; Table 4 latencies" }
  - { id: Sagas, title: "Garcia-Molina and Salem, Sagas (ACM SIGMOD 1987)", url: "https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf", used_for: "the definition of a saga; compensating transactions undo from a semantic point of view; partial results are visible" }
  - { id: PGPrepare, title: "PostgreSQL 18.7 documentation: PREPARE TRANSACTION and COMMIT PREPARED", url: "https://www.postgresql.org/docs/18/sql-prepare-transaction.html", used_for: "what a prepared transaction is; its warnings; XA" }
  - { id: PGResource, title: "PostgreSQL 18.7 documentation: Resource Consumption, max_prepared_transactions", url: "https://www.postgresql.org/docs/18/runtime-config-resource.html", used_for: "the default is zero, which disables prepared transactions" }
checked: 2026-11-25
---

## In brief

A bank transfer takes money from an account in one database and adds it to an account in another. Each database can make its own change atomic. Neither can see the other's. If the first commits and the second crashes, money has vanished.

**Atomic commit** is the agreement that prevents this: every database finishes the transaction, or none does. The standard protocol is **two-phase commit**. A coordinator asks every participant "can you commit?". Each one makes its change durable, locks the data, and answers yes or no. Only when all have said yes does the coordinator tell them to commit.

Think of a notary closing a house sale. The buyer, the seller and the bank each sign a page and hand it over, but no page takes effect until the notary has all of them and says "recorded". Nobody can back out after signing, and nobody acts until the notary speaks.

The protocol is correct, and it has one flaw that no cleverness inside it removes. A participant that has said yes cannot decide alone. If the coordinator disappears at that moment, the participant waits, holding its locks, until the coordinator returns. This lecture shows exactly when that happens, what it costs, how real systems avoid it, and when to skip atomic commit altogether and use a saga.

Where the analogy breaks: a notary's office is rarely closed for hours, and the parties can walk in and ask. A crashed coordinator may be gone for minutes, and a participant that asks the others learns something only if one of them already knows the decision.

## 1. The problem: one transaction, several owners of the data

On one machine a database gives a transaction its atomicity with a log: write the changes, write a commit record, and after a crash either the commit record is there or it is not. Once data is split over several machines, a single transaction can touch rows on two of them. The MIT 6.5840 notes name the two jobs this creates: "distributed transactions = concurrency control + atomic commit" [MIT5840]. Concurrency control, usually locking, makes concurrent transactions look serial. Atomic commit makes a transaction that touches several servers all happen or not happen at all, despite failures. This lecture is about the second job. The notes' running example is a transfer of \$1 from `y` to `x` where the two balances live on different servers. If the server for `x` adds 1 and the server for `y` cannot subtract, `x=11` and `y=10` is a result no serial order produces [MIT5840].

Gray and Lamport state the problem in a way that makes the requirements exact. There is a set of **resource managers**, the participants, each starting in a working state. The goal is that they all end committed or all end aborted. Two safety requirements: **stability**, "once an RM has entered the committed or aborted state, it remains in that state forever", and **consistency**, "it is impossible for one RM to be in the committed state and another to be in the aborted state" [GrayLamport]. Before the commit request any participant may abort its own part on its own. For the transaction to commit, every participant must be willing.

Safety alone is trivial to satisfy: abort everything, always. The paper adds two liveness requirements. **Non-triviality**: if the network behaves, then all participants prepared means all commit, and any abort means all abort. **Non-blocking**: if enough nodes are healthy for long enough, every participant reaches a decision [GrayLamport]. Two-phase commit meets the first and, as the next sections show, not the second.

> **Note.** Which databases are involved matters. If every row a transaction touches lives in one shard, none of this machinery is needed. Spanner's paper says of its own transactions that if one involves only one Paxos group, "as is the case for most transactions", it bypasses the transaction manager [Spanner]. The cheapest distributed transaction is the one you arranged not to have.

## 2. Two-phase commit with no failure

The cast, from the MIT notes: each transaction runs on a **transaction coordinator**. For each read or write the coordinator sends a remote call to the shard server that owns the data. Each such server is a **participant**, and it manages locks for its shard. Every message and every piece of state is tagged with a transaction ID so concurrent transactions do not mix [MIT5840]. Participants lock records as they touch them and keep changes tentative, on a copy, until the end.

When the coordinator reaches the end of the transaction, the protocol runs in two phases.

1. **Prepare (phase one).** The coordinator sends PREPARE to every participant. A participant that can commit saves its tentative changes and its locks to disk, enters the **prepared** state, and answers YES. One that cannot answers NO.
2. **Commit (phase two).** If every answer is YES, the coordinator writes COMMIT to its own log and sends COMMIT to everyone. If any answer is NO, it sends ABORT. A participant that receives COMMIT copies its tentative data into the real database, releases its locks, and sends ACK [MIT5840].

![[diagram: 06-two-phase | A failure-free two-phase commit. Each participant forces a record before it votes, and the coordinator forces its decision before it announces it. The highlighted bars mark the in-doubt window.]]

The diagram is my timeline of the protocol, with my assumptions: a message takes 1 ms one way, and a forced write to disk takes 5 ms. The numbers are not measurements of any system. Read it from the top. PREPARE arrives at 1 ms. Each participant forces its prepared record, done at 6 ms, and votes. The votes arrive at 7 ms. The coordinator forces COMMIT, done at 12 ms, and sends it. It arrives at 13 ms. Each participant forces a commit record, done at 18 ms, releases its locks, and acknowledges at 19 ms.

Count what the participants waited for. From PREPARE sent to locks released is three message delays (PREPARE, YES, COMMIT) and three forced writes (prepare, the coordinator's decision, commit): $3 \times 1 + 3 \times 5 = 18$ ms. The ACK at 19 ms does not hold locks. Gray and Lamport count the same costs for the protocol in their paper: "four message delays" before every participant knows the outcome, because in their version a participant starts the commit and the first message is one more hop, plus "three writes to stable storage", which "can be reduced to two writes by having all RMs prepare concurrently" [GrayLamport]. Their total for $N$ participants is $3N - 1$ messages, or $3N - 3$ when the coordinator shares a machine with one participant.

> **Note.** The ACK has a job even though it holds no locks. The coordinator may forget a committed transaction only after it has seen an ACK from every participant, because until then a participant might still ask for the decision. A participant may forget after it has sent its ACK. If it later receives a repeated COMMIT for a transaction it has no record of, it must have committed and forgotten, so it answers ACK again [MIT5840]. This is the same rule as lecture 2: a repeated message must be harmless.

## 3. Why each write to disk must come before the next message

Each forced write exists to close one specific hole. The MIT notes give the reasoning, and it is worth being able to repeat each step.

**The participant writes before it votes YES.** Suppose participant B votes YES and then crashes. If B had kept its tentative changes only in memory, it would restart knowing nothing. But A may by then have received COMMIT and committed. B must be able to commit too. So before saying YES, B saves the transaction's state to disk, "including locks and tentative data updates". After a reboot, B finds the record, and until it hears the decision it must "continue to hold the transaction's locks" [MIT5840]. A YES is a promise, and a promise has to survive a crash.

**The coordinator writes before it sends COMMIT.** If the coordinator sent COMMIT to A, then crashed before telling B, and then restarted with no memory, it could not tell B what it decided. So it writes COMMIT to disk first, repeats COMMIT after a restart, and answers when a participant asks [MIT5840]. Participants filter duplicate COMMITs by transaction ID.

**What may be decided without a write.** If B crashed before it received PREPARE, it may forget the transaction. If the coordinator never receives an answer from B, it may time out and tell everyone to abort, because it has not sent any COMMIT. If B times out while waiting for PREPARE, it has not voted, so the coordinator cannot have decided to commit, and B "can unilaterally abort, and release locks" and answer NO to any later PREPARE [MIT5840]. Aborting is always safe before a YES. Gray and Lamport make the same point: before voting, a participant in the working state may spontaneously abort [GrayLamport].

These three rules reduce to one: **a vote of YES gives up the right to abort alone, and the decision exists only once the coordinator has logged it.** Everything about blocking follows from that.

## 4. Where the coordinator can crash

Take the smallest interesting case: a coordinator C and two participants A and B. Ask of every moment at which C might crash, "what can A and B still conclude from each other?" I model the survivors' conversation with three facts. A participant that has not voted can safely abort, and from then on it answers NO. A participant that has already committed proves the decision was COMMIT. Two participants that are both merely prepared know nothing more than they did before.

This is my model of the termination step, not a quotation of a protocol. It follows from the rules of the previous section and is the best the survivors can do, because the coordinator's log is the only place the decision is recorded.

```python
NET, DISK = 1, 5                                    # ms, assumptions: one message delay, one forced disk write

# Two-phase commit with a coordinator C and two participants A and B, as a list of events. C crashes right after event k.
EVENTS = [
    "A receives PREPARE, forces its state to disk, votes YES",
    "B receives PREPARE, forces its state to disk, votes YES",
    "C has both YES votes, forces COMMIT to its log",
    "A receives COMMIT and commits",
    "B receives COMMIT and commits",
]

def states(k):
    """What A and B are at after the first k events. The coordinator's log is not visible to them."""
    a = "working" if k < 1 else "committed" if k >= 4 else "prepared"
    b = "working" if k < 2 else "committed" if k >= 5 else "prepared"
    return a, b

def survivors_can_decide(a, b):
    """A and B ask each other. A participant that has not voted can safely abort (it will answer NO from now on).
    One that has committed proves the decision was commit. Two prepared participants know nothing more."""
    if "committed" in (a, b): return "commit"
    if "working" in (a, b):   return "abort"
    return None

print(f"{'C crashes after...':60s} {'A':10s} {'B':10s} survivors")
for k in range(len(EVENTS) + 1):
    a, b = states(k)
    d = survivors_can_decide(a, b)
    what = "nothing" if k == 0 else EVENTS[k - 1]
    print(f"{k} {what:58s} {a:10s} {b:10s} {d or 'BLOCKED, locks held'}")

prepared_at, committed_at = NET + DISK, 3 * NET + 2 * DISK
print(f"\nA and B are prepared from {prepared_at} ms until COMMIT arrives at {committed_at} ms: an in-doubt window of {committed_at - prepared_at} ms")
print(f"at 500 transactions a second, the expected number of transactions in doubt at any instant: {500 * (committed_at - prepared_at) / 1000:.1f}")
```

Output:

```text
C crashes after...                                           A          B          survivors
0 nothing                                                    working    working    abort
1 A receives PREPARE, forces its state to disk, votes YES    prepared   working    abort
2 B receives PREPARE, forces its state to disk, votes YES    prepared   prepared   BLOCKED, locks held
3 C has both YES votes, forces COMMIT to its log             prepared   prepared   BLOCKED, locks held
4 A receives COMMIT and commits                              committed  prepared   commit
5 B receives COMMIT and commits                              committed  committed  commit

A and B are prepared from 6 ms until COMMIT arrives at 13 ms: an in-doubt window of 7 ms
at 500 transactions a second, the expected number of transactions in doubt at any instant: 3.5
```

![[diagram: 06-crash-points | Six moments at which the coordinator can crash. Only the two moments after both votes and before any participant has the decision leave the survivors unable to decide.]]

Rows 0 and 1 are harmless: some participant has not voted, so the survivors abort and release their locks. Rows 4 and 5 are harmless: a participant has committed, so everyone else may commit. Rows 2 and 3 are the problem. Both participants have voted YES, neither has received COMMIT, and the coordinator is gone. Row 3 is the cruel one: the coordinator did decide, and wrote the decision down, but the only copy is on its dead disk. The survivors cannot distinguish row 2 from row 3, and in row 2 an abort would have been right while in row 3 it would be a violation.

The last two lines of the output measure how long the exposure lasts. A participant is prepared from the moment it votes, at 6 ms, until COMMIT arrives, at 13 ms: an **in-doubt window** of 7 ms. At 500 transactions a second the expected number of transactions in doubt at any instant is $500 \times 0.007 = 3.5$. This is Little's law: the average number of things in a system equals the arrival rate times the time each spends there.

## 5. Why the participants cannot just decide

The two obvious ways out both fail. Gray and Lamport's abstract says it directly: "the classic Two-Phase Commit protocol blocks if the coordinator fails" [GrayLamport]. The MIT notes give the argument in two sentences. B cannot unilaterally abort, because the coordinator "might have gotten YES from both, and sent COMMIT to A, but crashed before sending to B. So then A would commit and B would abort: incorrect." B cannot unilaterally commit either: "A might have voted NO" [MIT5840]. So if B voted YES, it "must 'block': wait for TC decision".

![[diagram: 06-blocking-window | The coordinator crashes after both votes. Each participant is in doubt, with its locks held, until the coordinator returns.]]

Gray and Lamport add a remark on the usual fix, which is to elect another coordinator. Several such protocols exist, but the authors "know of none that provides a complete algorithm proven to satisfy a clearly stated correctness condition". The classic textbook treatment "fails to explain what a process should do if it receives messages from two different processes, both claiming to be the current TM". Making sure that cannot happen "is a problem that is as difficult as implementing a transaction commit protocol" [GrayLamport]. This is a hint at where the real answer lies: a new coordinator needs consensus on who it is, and on the decision it makes.

The MIT notes sum up the reputation: two-phase commit is slow (several rounds of messages, disk writes), "locks are held over the prepare/commit exchanges", and "TC crash can cause indefinite blocking, WITH LOCKS HELD". So it is "usually used only in a single small domain" and "not between banks, not between airlines, not over wide area" [MIT5840].

## 6. The cost of blocking: locks, and then everything behind them

An in-doubt transaction is not just one stuck transaction. It holds locks, and every other transaction that needs one of those rows must wait. Those waiting transactions often hold other locks of their own, which block still more. I measured how fast that grows with a small discrete-event simulation.

The model, all of it my assumption: 500 hot keys; each transaction locks two distinct random keys and holds them for 18 ms (the failure-free hold time of section 2); 500 transactions arrive per second, so the system runs at about 9 locks held at once. A transaction that finds a key taken waits for it, keeping any lock it already holds. At second 20 the coordinator of one transaction crashes after both of its participants voted YES. Those two keys stay locked until the coordinator is repaired, 30 seconds later in one run and 2 seconds later in another. A third run has no crash.

```python
import heapq, itertools, random

NET, DISK = 0.001, 0.005          # assumptions: 1 ms one-way delay, 5 ms for a forced disk write
HOLD = 3 * NET + 3 * DISK         # a participant holds its locks from PREPARE sent to its commit record forced: 3 message delays and 3 forced writes (my timeline of the protocol in the MIT 6.5840 notes)

def run(repair, seed=1, tps=500, keys=500, seconds=60, crash_at=20.0):
    """Transactions take 2 locks, hold them for HOLD seconds, release. One transaction is IN DOUBT when its coordinator
    crashes at crash_at: its two participants voted YES, so they keep its locks until the coordinator is back (repair s)."""
    rnd, events, tick = random.Random(seed), [], itertools.count()
    push = lambda t, kind, *a: heapq.heappush(events, (t, next(tick), kind, a))
    holder, waiting, done, queue_len = {}, {}, [0] * seconds, [0] * seconds
    in_doubt, stuck = ("stuck", 0), (keys // 2, keys // 2 + 1)
    push(crash_at, "lock_stuck", in_doubt, stuck)         # the transaction that is in doubt when its coordinator dies
    push(crash_at + repair + 0.012, "release", in_doubt, stuck)    # after recovery: COMMIT, then the participants release
    t = 0.0
    while t < seconds:
        t += rnd.expovariate(tps)
        k1, k2 = sorted(rnd.sample(range(keys), 2))
        push(t, "arrive", ("txn", next(tick)), (k1, k2))
    def acquire(now, txn, need, held):
        while need:
            k = need[0]
            if k in holder:
                waiting.setdefault(k, []).append((txn, need, held)); return    # wait, keeping the locks already held
            holder[k] = txn; held = held + (k,); need = need[1:]
        push(now + HOLD, "release", txn, held)                                # both locks held: run two-phase commit
    while events:
        now, _, kind, a = heapq.heappop(events)
        if now >= seconds: break
        queue_len[int(now)] = sum(len(v) for v in waiting.values())          # transactions waiting for a lock, last sample in this second
        if kind == "arrive":
            acquire(now, a[0], a[1], ())
        elif kind == "lock_stuck":
            for k in a[1]: holder[k] = in_doubt
        else:
            txn, held = a
            if txn != in_doubt: done[int(now)] += 1
            for k in held:
                del holder[k]
                if waiting.get(k):
                    w_txn, w_need, w_held = waiting[k].pop(0)
                    acquire(now, w_txn, w_need, w_held)
    return done, queue_len

print(f"lock hold time of one transaction with no failure: {HOLD * 1000:.0f} ms. 500 hot keys, 2 keys per transaction, 500 transactions arrive per second.")
print(f"{'second':>7s} {'no crash':>9s} {'repair 30 s':>12s} {'repair 2 s':>11s}   {'waiting for a lock, repair 30 s':>32s}")
runs = {"none": run(0, crash_at=10_000), "30": run(30.0), "2": run(2.0)}
for s in (10, 19, 20, 22, 25, 30, 35, 40, 45, 49, 50, 52, 55):
    print(f"{s:7d} {runs['none'][0][s]:9d} {runs['30'][0][s]:12d} {runs['2'][0][s]:11d}   {runs['30'][1][s]:32d}")
```

Output:

```text
lock hold time of one transaction with no failure: 18 ms. 500 hot keys, 2 keys per transaction, 500 transactions arrive per second.
 second  no crash  repair 30 s  repair 2 s    waiting for a lock, repair 30 s
     10       486          486         486                                  0
     19       524          524         524                                  1
     20       502          500         500                                  4
     22       528          484         548                                 64
     25       518          445         518                                253
     30       551          338         551                                974
     35       506          198         506                               2311
     40       500          150         500                               3950
     45       485          131         485                               5703
     49       468          132         468                               7100
     50       513         1048         513                               6547
     52       479          885         479                               5715
     55       512          892         512                               4178
```

![[diagram: 06-convoy | Left: transactions finished per second. Right: transactions waiting for a lock. One in-doubt transaction, coordinator repaired after 30 s, in my simulation.]]

Read the table down the "repair 30 s" column. Before the crash it matches the no-crash column. After it, throughput falls from about 500 a second to 131 by second 45, and the number of waiting transactions climbs to 7,100 at second 49. Then the coordinator returns at second 50. The stuck transaction commits, its locks release, and the queue drains: 1,048 transactions finish in second 50, 885 in second 52 and 892 in second 55. The run with a 2-second repair never shows a dip. The same crash costs almost nothing if the coordinator is back quickly, and nearly everything if it is not.

The worked example at the end of the lecture shows that the growth is not linear. Hold on to the shape: an in-doubt transaction is a small fixed cost for a short time and a **lock convoy** for a long one.

## 7. A real prepared transaction in PostgreSQL

Real databases expose the participant side of the protocol. PostgreSQL's `PREPARE TRANSACTION` "prepares the current transaction for two-phase commit": afterwards "its state is fully stored on disk, and there is a very high probability that it can be committed successfully, even if a database crash occurs before the commit is requested". The transaction is no longer attached to the session, and `COMMIT PREPARED` or `ROLLBACK PREPARED` can be issued "from any session" [PGPrepare]. PostgreSQL does not coordinate anything itself. Its documentation says that the purpose is "to allow an external transaction manager to perform atomic global transactions across multiple databases or other transactional resources" and that "unless you're writing a transaction manager, you probably shouldn't be using" it. Standards such as X/Open XA define the manager's side [PGPrepare].

The documentation warns about exactly the cost this lecture has been computing. A prepared transaction "continues to hold whatever locks it held", and leaving it for long "will interfere with the ability of `VACUUM` to reclaim storage, and in extreme cases could cause the database to shut down to prevent transaction ID wraparound". The feature is off by default: `max_prepared_transactions` is zero, which "disables the prepared-transaction feature" [PGPrepare, PGResource].

I ran a local PostgreSQL 16.2 (the server binaries that come with the `pgserver` Python package, on a throwaway data directory, listening on 127.0.0.1 only) to see it. The program prepares an update of one seat, drops the session, probes from another session, crashes the server without a clean shutdown, probes again, and finally releases the transaction.

```python
# A real prepared transaction in PostgreSQL 16, and what it does to other sessions and to a crash.
# Needs the PostgreSQL 16 binaries (initdb, pg_ctl) on PATH and `pip install psycopg[binary]`.
import shutil, subprocess, tempfile, time
import psycopg

PORT = 47901
data = tempfile.mkdtemp()
ctl = lambda *a: subprocess.run(["pg_ctl", "-D", data, "-o", f"-h 127.0.0.1 -p {PORT} -c max_prepared_transactions=5", "-w", "-l", f"{data}/log", *a],
                                check=True, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
subprocess.run(["initdb", "-D", data, "-U", "postgres", "--auth=trust"], check=True, capture_output=True)
ctl("start")
conn = lambda: psycopg.connect(f"host=127.0.0.1 port={PORT} user=postgres dbname=postgres", autocommit=True)

try:
    with conn() as c:
        c.execute("CREATE TABLE seat (id int PRIMARY KEY, holder text)")
        c.execute("INSERT INTO seat VALUES (7, NULL), (8, NULL)")

    # The coordinator's PREPARE: lock seat 7, write the change, and promise to commit. Then the connection goes away.
    with conn() as c:
        c.execute("BEGIN")
        c.execute("UPDATE seat SET holder = 'ana' WHERE id = 7")
        c.execute("PREPARE TRANSACTION 'order-1001'")
    print("after PREPARE the session is gone; prepared:", [r[0] for r in conn().execute("SELECT gid FROM pg_prepared_xacts")])

    def probe(label):
        with conn() as c:
            c.execute("SET lock_timeout = '300ms'")
            read = c.execute("SELECT holder FROM seat WHERE id = 7").fetchone()[0]
            try:
                c.execute("UPDATE seat SET holder = 'bo' WHERE id = 7"); write = "succeeded"
            except psycopg.errors.LockNotAvailable:
                write = "BLOCKED (lock timeout after 300 ms)"
            other = c.execute("UPDATE seat SET holder = 'bo' WHERE id = 8").rowcount
            print(f"{label:34s} read of seat 7: {read}; update of seat 7: {write}; update of seat 8: {other} row")

    probe("prepared, session gone:")
    ctl("restart", "-m", "immediate")                      # crash the server: no clean shutdown
    probe("after a crash and restart:")
    print("still prepared:", [r[0] for r in conn().execute("SELECT gid FROM pg_prepared_xacts")])
    with conn() as c:
        c.execute("ROLLBACK PREPARED 'order-1001'")         # the coordinator is back and says: abort
    probe("after ROLLBACK PREPARED:")
finally:
    ctl("stop", "-m", "immediate")
    shutil.rmtree(data, ignore_errors=True)
```

Output:

```text
after PREPARE the session is gone; prepared: ['order-1001']
prepared, session gone:            read of seat 7: None; update of seat 7: BLOCKED (lock timeout after 300 ms); update of seat 8: 1 row
after a crash and restart:         read of seat 7: None; update of seat 7: BLOCKED (lock timeout after 300 ms); update of seat 8: 1 row
still prepared: ['order-1001']
after ROLLBACK PREPARED:           read of seat 7: None; update of seat 7: succeeded; update of seat 8: 1 row
```

Read the four lines. After `PREPARE TRANSACTION` the session is gone and `pg_prepared_xacts` still lists `order-1001`. A second session reads seat 7 and sees the old value, `None`: the change is not visible, and a plain read is not blocked. Updating seat 7 waits and is cut off by the 300 ms lock timeout I set. Updating seat 8 works, so only the rows the transaction touched are held. After an immediate-mode crash and restart the picture is identical: the prepared transaction and its lock survived, which is the promise of the prepare record. Only `ROLLBACK PREPARED`, standing in for the coordinator's decision, frees seat 7. These are the behaviors of version 16.2 on my machine. The 18.7 documentation describes the same feature.

That is the in-doubt window in a real engine. For 7 ms it is a design detail. For a lost coordinator it is an incident, and the way to find it is a query against `pg_prepared_xacts`.

## 8. Avoiding the block: make the coordinator survive

The block exists because the decision lives in one place. Replicate that place and the block goes away. Gray and Lamport's **Paxos Commit** runs a Paxos consensus on each participant's prepared-or-aborted vote, using $2F + 1$ coordinators, so the protocol "makes progress if at least $F + 1$ of them are working". It keeps the same stable-storage write delay as two-phase commit, and the classic algorithm "is obtained as the special $F = 0$ case" [GrayLamport]. The price is messages. With the paper's accounting, with each acceptor on the same node as a participant, the counts are:

- Two-phase commit: $3N - 3$ messages, 4 message delays, $N + 1$ writes to stable storage.
- Paxos Commit: $N(F+3) - 3$ messages, 5 message delays, $N + F + 1$ writes.
- Faster Paxos Commit: $(N-1)(2F+3)$ messages, 4 message delays, $N + F + 1$ writes.

Here $N$ is the number of participants and $F$ the number of coordinator failures tolerated [GrayLamport, Figure 4]. The code prints the table for a few sizes.

```python
# The cost formulas from Figure 4 of Gray and Lamport, "Consensus on Transaction Commit", for N resource managers and F tolerated faults.
# 'With co-location': each acceptor shares a node with a participant, and the first participant shares a node with the leader.
def two_phase(n):         return dict(delays=4, messages=3 * n - 3, writes=n + 1)
def paxos_commit(n, f):   return dict(delays=5, messages=n * (f + 3) - 3, writes=n + f + 1)
def faster_paxos(n, f):   return dict(delays=4, messages=(n - 1) * (2 * f + 3), writes=n + f + 1)

print(f"{'N':>3s} {'F':>2s}   {'2PC messages':>12s} {'Paxos Commit':>13s} {'Faster Paxos Commit':>20s}   stable writes: 2PC / Paxos Commit")
for n in (3, 5, 10):
    for f in (1, 2):
        t, p, q = two_phase(n), paxos_commit(n, f), faster_paxos(n, f)
        print(f"{n:3d} {f:2d}   {t['messages']:12d} {p['messages']:13d} {q['messages']:20d}   {t['writes']:>6d} / {p['writes']}")
print("message delays: 2PC", two_phase(5)["delays"], ", Paxos Commit", paxos_commit(5, 1)["delays"], ", Faster Paxos Commit", faster_paxos(5, 1)["delays"])
```

Output:

```text
  N  F   2PC messages  Paxos Commit  Faster Paxos Commit   stable writes: 2PC / Paxos Commit
  3  1              6             9                   10        4 / 5
  3  2              6            12                   14        4 / 6
  5  1             12            17                   20        6 / 7
  5  2             12            22                   28        6 / 8
 10  1             27            37                   45       11 / 12
 10  2             27            47                   63       11 / 13
message delays: 2PC 4 , Paxos Commit 5 , Faster Paxos Commit 4
```

For 5 participants tolerating one fault, two-phase commit sends 12 messages, Paxos Commit 17 and the faster variant 20, matching the paper's own example. For large $N$ the paper says the three use about $3N$, $4N$ and $5N$ messages, so at $F = 1$ the non-blocking variants send about a third to two thirds more messages. The classic Paxos Commit needs one more message delay (5 against 4); the faster one buys the delay back with more messages. These are the paper's formulas, evaluated by my code, not a measurement.

A related point from the MIT notes, which prevents a common confusion: "Raft and two-phase commit solve different problems". Raft replicates the same thing on several servers so that a majority can carry on without the others. Two-phase commit coordinates servers that each do something different, where all of them must do their part. "2PC does not help availability since all servers must be up to get anything done. Raft does not ensure that all servers do something, since only requires a majority to execute" [MIT5840]. To get both, replicate each participant and the coordinator with Raft, and run two-phase commit among the replicated groups.

## 9. Spanner: two-phase commit over Paxos groups

Spanner is that plan, described in its OSDI 2012 paper. Data is split into groups of replicas, each a Paxos group with a leader. If a transaction touches more than one group, "those groups' leaders coordinate to perform two-phase commit", and one participant group is chosen as the coordinator. The state of each transaction manager "is stored in the underlying Paxos group (and therefore is replicated)" [Spanner]. My reading is that this is what lets a new leader of the coordinator's group take over without losing the decision. The authors state the argument for it: "Running two-phase commit over Paxos mitigates the availability problems" that others had used to argue against general two-phase commit [Spanner].

Several details of its protocol show where two-phase commit's costs go in a real system. The client drives the commit: it picks a coordinator group and sends each participant's leader the buffered writes, which "avoids sending data twice across wide-area links". A non-coordinator participant leader takes its write locks, picks a prepare timestamp, and "logs a prepare record through Paxos", so the prepare is itself a replicated write. The coordinator skips its own prepare and logs the commit record through Paxos [Spanner]. The paper points out that two-phase commit "generates a Paxos write for the prepare phase that has no corresponding Spanner client write" [Spanner]. Each forced write of section 3 became a majority write.

What does it cost? Spanner's Table 4 (a set of experiments over 3 zones with 25 spanservers each) reports the latency of two-phase commit by number of participants:

| Participants | Mean latency | 99th percentile |
|---:|---:|---:|
| 1 | 17.0 ms | 75.0 ms |
| 5 | 31.5 ms | 104.5 ms |
| 50 | 42.7 ms | 93.7 ms |
| 100 | 71.4 ms | 131.2 ms |
| 200 | 150.5 ms | 320.3 ms |

Those are the paper's numbers for its 2012 system, not a prediction for any other. The authors' reading is that "scaling up to 50 participants is reasonable in both mean and 99th-percentile, and latencies start to rise noticeably at 100 participants" [Spanner]. My 18 ms came from different assumptions (1 ms messages, 5 ms writes, no replication, no wide-area links), so the two are not comparable. What the table shows is how a commit across replicated groups behaves: tens of milliseconds, with a long tail at the 99th percentile.

Not even this removes every stall. In the paper's first definition of a replica's safe time for snapshot reads, a single prepared transaction prevents it from advancing, because "the state affected by those transactions is indeterminate" [Spanner]. The authors call this a weakness and describe a refinement that tracks it per key range. A prepared transaction is a drag on reads too. The in-doubt window never goes to zero. It is only no longer unbounded.

## 10. Sagas: give up atomicity, keep the work

A different answer is to decline atomic commit. A **saga**, in the 1987 paper by Garcia-Molina and Salem, is a long transaction written "as a sequence of transactions that can be interleaved with other transactions". The system guarantees that "either all the transactions in a saga are successfully completed or compensating transactions are run to amend a partial execution" [Sagas]. Each step is an ordinary local transaction that commits at once and releases its locks. No lock is held across steps, so there is nothing to block.

A **compensating transaction** undoes a step "from a semantic point of view" and "does not necessarily return the database to the state that existed when the execution of $T_i$ began". The paper's example is an airline seat: canceling a reservation cannot restore the old seat count, because other transactions may have changed it in between. If steps $T_1$ to $T_n$ have compensations $C_1$ to $C_{n-1}$, the system executes either $T_1 \dots T_n$ or $T_1 \dots T_j C_j \dots C_1$ for some $j$. And the cost is stated plainly: "other transactions might see the effects of a partial saga execution", and when a compensation runs, "no effort is made to notify or abort transactions that might have seen the results" of the step it undoes [Sagas]. A saga is not isolated.

The program runs a trip booking as a saga with three steps and one failure at each position. I made up the steps and the 30% chance that a compensation attempt fails, so the numbers are mine.

```python
import random

# A saga: a trip booking as three local transactions, each with a compensation. Local transactions commit one at a time.
STEPS = [("reserve seat", "release seat"), ("send confirmation email", None), ("charge card", "refund card")]   # an email cannot be undone

def run_saga(fail_at, rnd):
    log, done = [], []
    for i, (do, undo) in enumerate(STEPS):
        if i == fail_at:
            log.append(f"{do}: FAILS")
            break
        log.append(f"{do}: committed (visible to everyone now)")
        done.append((do, undo))
    else:
        return log, "all steps committed"
    if not done:
        return log, "nothing to undo"
    for do, undo in reversed(done):                  # run the compensations in reverse order
        attempts = 1
        while rnd.random() < 0.3:                    # a compensation can fail too; it must be retried, so it must be idempotent
            attempts += 1
        log.append(f"{undo}: done after {attempts} attempt(s)" if undo else f"{do} cannot be undone")
    return log, "rolled back by compensation" if all(u for _, u in done) else "rolled back, except what cannot be undone"

rnd = random.Random(2)
for fail_at in range(4):
    log, outcome = run_saga(fail_at, rnd)
    print(f"failure at step {fail_at + 1}: {outcome}" if fail_at < 3 else f"no failure: {outcome}")
    for line in log: print("    ", line)
```

Output:

```text
failure at step 1: nothing to undo
     reserve seat: FAILS
failure at step 2: rolled back by compensation
     reserve seat: committed (visible to everyone now)
     send confirmation email: FAILS
     release seat: done after 1 attempt(s)
failure at step 3: rolled back, except what cannot be undone
     reserve seat: committed (visible to everyone now)
     send confirmation email: committed (visible to everyone now)
     charge card: FAILS
     send confirmation email cannot be undone
     release seat: done after 3 attempt(s)
no failure: all steps committed
     reserve seat: committed (visible to everyone now)
     send confirmation email: committed (visible to everyone now)
     charge card: committed (visible to everyone now)
```

![[diagram: 06-saga | A saga of three local transactions. The third fails. The compensations run in reverse order. One step has no compensation.]]

Three things in that output carry the design. First, a failure at step 3 compensates step 2 and step 1 in reverse order, but the email has no compensation, so the saga ends "rolled back, except what cannot be undone". Order your steps so the ones that cannot be undone come last. Second, between step 1 and the end, every reader sees the seat held: that is the missing isolation, and your product must be able to show "held" as a real state. Third, the release of the seat took 3 attempts. A compensation can fail and must be retried, so it must be safe to run twice, which is the idempotence rule of lecture 2: give each compensation a request ID and record it with its effect.

> **Common mistake.** Treating the compensation as a rollback. A refund is a new, visible event: the customer's statement shows a charge and a refund. A seat released after 20 minutes might have been taken by someone else in the meantime. Design compensations as business operations, and decide what the user sees in between.

Sagas also need a way to survive a crash of whatever runs them: the orchestrator must write which step it has reached before it acts, which is the same write-before-act rule as section 3, now for the saga's own progress.

## Worked example

The arithmetic of the last three sections, in one program. It uses the same assumptions as the diagram: 1 ms per message, 5 ms per forced write, 500 transactions a second, 500 hot keys, two keys per transaction.

```python
from math import comb

NET, DISK = 1, 5                       # ms, my assumptions: one message delay, one forced disk write
TPS, KEYS = 500, 500                   # transactions started per second; hot keys; every transaction locks 2 distinct keys

hold = 3 * NET + 3 * DISK              # PREPARE sent -> commit record forced: 3 message delays (PREPARE, YES, COMMIT) + 3 forced writes
voted_at = NET + DISK                  # a participant has forced its prepared record and answers YES
commit_arrives = 3 * NET + 2 * DISK    # the COMMIT reaches it (its own forced write, the coordinator's forced write, 3 delays)
in_doubt = commit_arrives - voted_at

print(f"lock hold per participant: {hold} ms; in doubt from {voted_at} to {commit_arrives} ms = {in_doubt} ms")
print(f"Little's law, transactions holding locks at any instant: {TPS * hold / 1000:.1f}; of those in doubt: {TPS * in_doubt / 1000:.1f}")

# One transaction is stuck in doubt on 2 keys. What share of new transactions needs at least one of them?
p_hit = 1 - comb(KEYS - 2, 2) / comb(KEYS, 2)
print(f"a new transaction needs a stuck key with probability {p_hit:.4f}: {TPS * p_hit:.2f} blocked arrivals per second")
for t in (5, 10, 29):
    print(f"  if blocked transactions held no other locks, {t:2d} s after the crash {TPS * p_hit * t:6.0f} would be waiting")

# The same arithmetic for the in-doubt window of a failure-free run: how many participants wait for a decision the coordinator
# already made? A coordinator that takes 10 ms instead of 5 ms to force its commit record stretches every window.
for coordinator_write in (5, 10, 25):
    window = 2 * NET + coordinator_write         # YES travels to the coordinator, it forces its decision, COMMIT travels back
    print(f"coordinator log write {coordinator_write:2d} ms: in doubt {window:2d} ms, {TPS * window / 1000:.1f} in doubt at 500 per second")

print(f"one hot key, exclusive lock held {hold} ms per commit: at most {1000 / hold:.1f} commits per second")
# From the convoy table (repair 30 s run, crash at second 20): 253 waiting at second 25, 7,100 at second 49.
for waiting, t in ((253, 5), (7100, 29)):
    predicted = TPS * p_hit * t
    print(f"measured {waiting:5d} waiting {t:2d} s after the crash vs {predicted:5.0f} predicted without a cascade: {waiting / predicted:.1f} times")
```

Output:

```text
lock hold per participant: 18 ms; in doubt from 6 to 13 ms = 7 ms
Little's law, transactions holding locks at any instant: 9.0; of those in doubt: 3.5
a new transaction needs a stuck key with probability 0.0080: 4.00 blocked arrivals per second
  if blocked transactions held no other locks,  5 s after the crash     20 would be waiting
  if blocked transactions held no other locks, 10 s after the crash     40 would be waiting
  if blocked transactions held no other locks, 29 s after the crash    116 would be waiting
coordinator log write  5 ms: in doubt  7 ms, 3.5 in doubt at 500 per second
coordinator log write 10 ms: in doubt 12 ms, 6.0 in doubt at 500 per second
coordinator log write 25 ms: in doubt 27 ms, 13.5 in doubt at 500 per second
one hot key, exclusive lock held 18 ms per commit: at most 55.6 commits per second
measured   253 waiting  5 s after the crash vs    20 predicted without a cascade: 12.7 times
measured  7100 waiting 29 s after the crash vs   116 predicted without a cascade: 61.3 times
```

Step by step:

1. **Lock hold.** $3 \times 1 + 3 \times 5 = 18$ ms. A participant is prepared from 6 ms, when it has forced its prepare record, to 13 ms, when COMMIT arrives, so it is in doubt for 7 ms.
2. **How many.** At 500 transactions a second, $500 \times 0.018 = 9.0$ transactions hold locks at any instant, and $500 \times 0.007 = 3.5$ of them are in doubt. These are averages over time.
3. **Chance a new transaction needs a stuck key.** One in-doubt transaction holds 2 of 500 keys. A new transaction picks 2 distinct keys. The chance that it picks neither stuck key is $\binom{498}{2} / \binom{500}{2}$, so the chance of needing at least one is $1 - \binom{498}{2}/\binom{500}{2} = 0.0080$. At 500 arrivals a second, 4.00 of them per second block.
4. **A first-order prediction.** If those blocked transactions held no other locks, the queue would grow by 4 a second: 20 waiting 5 seconds after the crash and 116 after 29 seconds.
5. **The measurement.** The convoy table shows 253 waiting at second 25 (5 seconds after the crash) and 7,100 at second 49 (29 seconds after). That is 12.7 and 61.3 times the prediction. The difference is the convoy. Each blocked transaction already holds one lock, so it turns another key into a stuck one, and the next arrival needing that key blocks too.
6. **A slow coordinator without any crash.** If the coordinator takes 10 ms to force its decision, instead of 5, every transaction spends 12 ms in doubt and 6.0 are in doubt on average. At 25 ms the window is 27 ms and 13.5 are in doubt. A slow log on the coordinator costs every participant lock time, on every commit.
7. **A ceiling.** One hot key with an exclusive lock held 18 ms per commit can complete at most $1/0.018 = 55.6$ commits a second, whatever the hardware.


The lesson: the damage of an in-doubt transaction scales with how long the coordinator is gone and how much of the data is hot, not with the one transaction.

## Limits and open questions

**What is established.** The protocol, the reasoning for each forced write, the blocking argument and the Paxos Commit formulas come from the sources named in the text. The Spanner table is the paper's own measurement. The PostgreSQL behavior is the documentation's, and I reproduced a subset on version 16.2.

**What is mine.** Every number from the code in this lecture is the output of my simulations or arithmetic under my stated assumptions: 1 ms messages, 5 ms forced writes, 500 transactions a second on 500 keys, two keys per transaction, the 30% failure of compensations. The shape of the convoy is general. The size depends on how hot your keys are and how long your coordinator is away. My lock model is the simplest possible: exclusive locks only, no deadlock detection, no lock timeouts. A real database aborts waiters after a timeout, which bounds the convoy at the price of failing transactions. I did not model that.

**Not covered here.** Three-phase commit and other non-blocking protocols that need extra assumptions about timing. Gray and Lamport's remark quoted in section 5 is the only statement about them that I verified. Optimistic concurrency control and how it combines with atomic commit are a separate subject. Neither did I investigate how particular transaction managers (XA implementations, the cloud databases' internal protocols) resolve in-doubt transactions after a long outage; each has its own heuristic decisions, and you need to read its documentation.

**Open.** Whether to pay for atomic commit or to design around it is still contested; the MIT notes put it as "usually used only in a single small domain", and the Spanner authors argue the opposite, that it is better for application programmers to deal with performance problems "as bottlenecks arise, rather than always coding around the lack of transactions" [MIT5840, Spanner]. Both are experienced opinions about trade-offs, not theorems.

## In practice

**Decide whether you need it.** Ask first whether the data can live in one shard. Transactions confined to one shard keep a local commit. Choose the shard key so that the operations that must be atomic land together. Lecture 7 returns to this.

**If you use two-phase commit, treat the coordinator as the critical component.** Its log is the only record of the decision. Make it durable and replicated, put a bound on how long it can be away, and monitor the number and age of in-doubt transactions. In PostgreSQL that is `SELECT gid, prepared FROM pg_prepared_xacts` and an alert on the age of the oldest row. Keep `max_prepared_transactions` at zero unless a transaction manager is using it [PGResource].

**What to look for in a design review.** A single service that writes to two databases with no shared coordinator and no saga. A coordinator on one machine without replication. A distributed lock or a transaction held open while a call to a slow third service runs. Any prepared transaction with no timeout and no owner.

**If you use a saga,** write for each step: the compensation, whether the compensation is idempotent, and what a reader sees between the steps. Record the saga's progress durably before acting. Put the irreversible step last. Keep a business-level expiry for every intermediate state, such as a seat held for 10 minutes, so a saga that dies halfway cannot hold a resource forever.

**Common mistakes.** Assuming a timeout means "aborted". Retrying a COMMIT without a transaction ID. Holding a prepared transaction across a deployment. Adding a second participant to a hot path without measuring the lock hold time, which grows with every extra write and message.

**A number to carry.** Lock hold time is about three message delays plus three forced writes. If your disk write takes 5 ms and your network 1 ms, that is 18 ms, and the throughput on any single hot key is limited to about 55 commits a second, whatever your hardware. That number comes from my model, $1/0.018$. Check it with your own timings.

## Explain it back

<details><summary>Explain to a colleague why two-phase commit has two phases, and what would go wrong with one.</summary>

A good explanation covers:
- With one round, "commit now", a participant that cannot commit finds out too late, after others have already committed.
- The first phase asks every participant to make its change durable and promise it can commit, and lets any of them say no without harm.
- The second phase announces a decision that every participant is already able to carry out.
- The YES vote is a promise that survives a crash, which is why it needs a forced write.
- The coordinator's decision is final once logged, which is why it also needs a forced write.
</details>

<details><summary>Explain why a participant that voted YES cannot abort or commit by itself when the coordinator is silent.</summary>

A good explanation covers:
- It cannot abort: the coordinator may have decided COMMIT and told the other participant, which has committed.
- It cannot commit: another participant may have voted NO, so the decision may be ABORT.
- Before voting, it can abort alone, since no commit decision can exist yet.
- Asking the other participants helps only if one of them has committed or has not voted.
- So it waits, holding locks.
</details>

<details><summary>Explain how one crashed coordinator can freeze transactions that never touched its data.</summary>

A good explanation covers:
- The in-doubt transaction keeps its locks on its rows.
- A new transaction needing one of those rows waits, and keeps the locks it already holds.
- Those held locks block more transactions, so the queue grows faster than the arrival rate of directly affected transactions.
- My simulation: about 4 a second were directly affected, and 7,100 were waiting after 29 seconds.
- A quick repair avoids almost all of it, which is why coordinator recovery time matters.
</details>

<details><summary>Explain what Spanner changed about two-phase commit, and what it did not.</summary>

A good explanation covers:
- Each participant and the coordinator is a Paxos group, so the state of each transaction manager is replicated.
- A crashed coordinator leader can be replaced by another replica holding the same state (my reading of the paper), so the transaction is not stuck on a dead machine.
- Most transactions touch one group and bypass two-phase commit.
- The costs remain: prepare is a replicated write, there are several rounds, latency grows with participants.
- The in-doubt window still exists; it is no longer unbounded.
</details>

<details><summary>Explain when you would use a saga instead of two-phase commit, and what you must build for it.</summary>

A good explanation covers:
- Steps cross services or organizations, take long, or cannot share a coordinator.
- Each step commits locally and releases its locks, so nothing blocks.
- Every step needs a compensation that is safe to repeat; irreversible steps go last.
- Other readers see partial states, so the product must represent them.
- The saga's own progress must be durable before it acts.
</details>

## Interview questions

<details><summary>Warm-up: What does two-phase commit guarantee, and what are its two phases?</summary>

**Model answer.** It guarantees atomic commit across several participants: all commit or none does. In phase one the coordinator sends PREPARE, and each participant makes its changes and locks durable and votes YES or NO. In phase two the coordinator, having logged its decision, sends COMMIT if all voted YES and ABORT otherwise, and participants apply it and release locks.

**Common weak answer.** "It's a way to lock a distributed database." That names a side effect (locks) and not the guarantee (agreement on the outcome).

**Follow-up.** What must be written to disk before the YES vote? The prepared state: tentative changes and locks. After a crash the participant must still be able to commit, because another participant may already have.
</details>

<details><summary>Why must the coordinator write its decision to disk before sending COMMIT?</summary>

**Model answer.** If it sent COMMIT to one participant and crashed, then restarted with no memory, it could not tell the other participants what it had decided, and it might choose differently. The log record is the decision. After a restart the coordinator reads it and repeats COMMIT.

**Common weak answer.** "For durability of the data." The data is the participants' job. The coordinator's record is about the decision.

**Follow-up.** When may the coordinator forget the transaction? After every participant has acknowledged the commit. Before that a participant may still ask.
</details>

<details><summary>The coordinator crashes after collecting YES votes. What can the participants do?</summary>

**Model answer.** If they have all voted YES and none has received the decision, nothing safe: they must wait, holding locks, until the coordinator recovers or another process that knows the decision answers. A participant that has not voted may abort. One that has committed lets the rest commit.

**Common weak answer.** "They time out and abort." That is wrong after a YES, because the coordinator may already have told another participant to commit.

**Follow-up.** What does this cost in practice? Locks held on every row of the transaction, and everything that waits behind them: a convoy that grows with the coordinator's downtime.
</details>

<details><summary>How would you remove the blocking?</summary>

**Model answer.** Make the decision survive the coordinator: replicate the coordinator's state with consensus. Paxos Commit runs a consensus instance per participant's vote with $2F+1$ acceptors and tolerates $F$ failures. Spanner puts each participant and the coordinator in a Paxos group. Both pay in messages and latency.

**Common weak answer.** "Use three-phase commit." Without a statement of the timing and failure assumptions it needs, that is a claim and not an answer; and the sources of this lecture do not establish it.

**Follow-up.** Does Raft alone replace two-phase commit? No. Raft makes copies of one state machine agree. Two-phase commit makes different participants all do different parts. Spanner combines them.
</details>

<details><summary>Compare Paxos Commit and two-phase commit for 5 participants tolerating one failure.</summary>

**Model answer.** With the paper's co-located accounting: 12 messages for two-phase commit against 17 for Paxos Commit, or 20 for the faster variant that needs 4 message delays instead of 5. Writes to stable storage: 6 against 7. Two-phase commit cannot tolerate a coordinator failure without blocking. Paxos Commit makes progress with $F+1$ of $2F+1$ coordinators.

**Common weak answer.** "Paxos is slower." It adds messages, not necessarily write delay: the paper says the write delay is the same.

**Follow-up.** What does $F = 0$ give? The classic two-phase commit.
</details>

<details><summary>When is a saga a better choice than a distributed transaction, and what does it cost you?</summary>

**Model answer.** When steps are long, cross service boundaries, or involve a party that does not speak your commit protocol. Each step commits locally, so no locks are held across steps. The cost: no isolation, since other readers see partial results, and every step needs a compensation that is semantic, not a rollback, and idempotent because it may be retried.

**Common weak answer.** "A saga is just a distributed transaction with rollbacks." It is not atomic and the rollback is a new visible business event.

**Follow-up.** What goes last in the saga? The step that cannot be undone, such as sending an email.
</details>

<details><summary>Hard: a team reports that one stuck order service froze checkout for ten minutes. What do you check?</summary>

**Model answer.** Whether the service held prepared or open transactions: list prepared transactions and their age (in PostgreSQL, `pg_prepared_xacts`), and find sessions holding or awaiting locks on the hot rows. Identify the coordinator and whether it was down or slow. Resolve the oldest in-doubt transaction by asking the coordinator's log for the decision, then commit or roll back. Afterwards: bound the in-doubt time, add timeouts on lock waits, alert on the age of prepared transactions, and consider whether the work should be a saga.

**Common weak answer.** "Restart the database." Restarting does not release a prepared transaction: in my run it survived a crash.

**Follow-up.** What if the coordinator's log is lost? Then the decision is unknown. An operator must pick, per participant, with knowledge of what the others did, and a wrong pick breaks atomicity.
</details>

## Check yourself

<details><summary>How long does a participant hold its locks in a failure-free two-phase commit under the lecture's assumptions, and why?</summary>18 ms: three message delays (PREPARE, YES, COMMIT) at 1 ms plus three forced writes (the participant's prepare, the coordinator's decision, the participant's commit) at 5 ms. The final ACK does not hold locks.</details>

<details><summary>The coordinator crashes after one participant has received COMMIT. Can the other decide?</summary>Yes, it can commit. A participant that has committed proves the decision was COMMIT, so the other, if it can ask, learns it. The hard cases are the two moments before any participant has the decision.</details>

<details><summary>Why can a participant that has not voted abort alone, and one that has voted not?</summary>Before it votes, no commit decision can exist, since a commit needs every vote. After voting YES, the coordinator may have decided COMMIT and told another participant, so abort could contradict it.</details>

<details><summary>In the simulation, how many transactions per second were directly blocked by one stuck transaction, and how many were waiting after 29 seconds?</summary>4 per second were directly blocked, by arithmetic. After 29 seconds 7,100 were waiting, 61 times the 116 predicted without a cascade, because each blocked transaction holds a lock that blocks others.</details>

<details><summary>What must the compensation of a saga step guarantee?</summary>It must undo the step's effect from a business point of view, and it must be safe to run more than once, because a compensation can fail and be retried. It need not restore the exact previous state.</details>

## References
