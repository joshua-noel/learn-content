---
format: 2
course: database-systems
order: 4
slug: isolation-anomalies
title: Isolation anomalies
promise: Reproduce each isolation anomaly with two real sessions, say which PostgreSQL isolation level stops it and with what error, and choose between a stronger level, a lock and a rewrite for a given rule.
visibility: public
video: false
minutes: 40
objectives:
  - Define dirty read, non-repeatable read, phantom, lost update, read skew, write skew and the read-only anomaly, and reproduce each with two sessions.
  - Say what the SQL standard's three phenomena leave out and why Berenson and co-authors called the definitions ambiguous.
  - Predict from the dependency graph of an interleaving whether any one-at-a-time order explains it.
  - Explain how PostgreSQL's Serializable level detects dangerous patterns, why it sometimes fails a transaction needlessly, and write the retry loop it requires.
  - Choose between Read Committed with a lock or atomic statement, Repeatable Read, and Serializable for a given rule.
prerequisites:
  - transactions-and-mvcc
  - data-models-transaction-boundaries
sources:
  - { id: Berenson1995, title: "H. Berenson, P. Bernstein, J. Gray, J. Melton, E. O'Neil, P. O'Neil, A Critique of ANSI SQL Isolation Levels, SIGMOD 1995 (arXiv cs/0701157)", url: "https://arxiv.org/abs/cs/0701157", used_for: "definitions of P0 to P4, A5A, A5B, histories H1 to H4, Snapshot Isolation, first-committer-wins" }
  - { id: SSIPostgres, title: "D. Ports and K. Grittner, Serializable Snapshot Isolation in PostgreSQL, VLDB 2012 (arXiv 1208.4179)", url: "https://arxiv.org/abs/1208.4179", used_for: "write skew and batch-processing examples, rw-antidependencies, dangerous structures, SIREAD locks, false positives, workarounds" }
  - { id: PGIsolation, title: "PostgreSQL documentation (version 16), 13.2 Transaction Isolation", url: "https://www.postgresql.org/docs/16/transaction-iso.html", used_for: "the anomaly table, three distinct levels, serialization failure texts, SSI behavior, retry, predicate locks" }
  - { id: PGClientConfig, title: "PostgreSQL documentation (version 16), 20.11 Client Connection Defaults", url: "https://www.postgresql.org/docs/16/runtime-config-client.html", used_for: "default_transaction_isolation" }
  - { id: PGConstraints, title: "PostgreSQL documentation (version 16), 5.4 Constraints", url: "https://www.postgresql.org/docs/16/ddl-constraints.html", used_for: "exclusion constraints and unique constraints as rules the database enforces at any level" }
  - { id: MySQLIsolation, title: "MySQL 8.4 Reference Manual, 17.7.2.1 Transaction Isolation Levels", url: "https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html", used_for: "InnoDB default level, consistent reads, locking reads, SERIALIZABLE" }
  - { id: SQLiteIsolation, title: "SQLite documentation, Isolation In SQLite (page read 25 November 2026)", url: "https://www.sqlite.org/isolation.html", used_for: "serializable by serializing writes" }
checked: 2026-11-25
---
## In brief

Two cashiers share one till drawer and one sheet of paper that says how much cash is in it. A customer pays 10. Cashier A reads the sheet: 100. A second customer pays 20 at the next register. Cashier B reads the sheet: 100. A writes 110. B writes 120. The drawer now holds 130, and the sheet says 120. Neither cashier did anything wrong in isolation. Each followed the same steps, read, add, write, and the steps overlapped. The sheet lost a payment.

That is an **isolation anomaly**: a result that no ordering of the same transactions, one after another, could have produced. A database's **isolation level** is a promise about which anomalies cannot happen. The promise is cheap at the bottom and expensive at the top, so databases let you choose. Reading a value, deciding, then writing is the shape of almost every bug in this area. The anomalies differ in what is read and written: one value, two values that must agree, a set of rows, or a rule that spans rows.

This lecture takes each anomaly in turn and reproduces it on a real PostgreSQL 16.2 with two sessions. It shows which level stops it, and the exact error when the database refuses. It compares what the SQL standard says with what Berenson and his co-authors showed was missing from it. It shows how PostgreSQL's strongest level works, why it can raise an error for a transaction that was in no danger, and what code the application must have to cope.

Where the analogy breaks: the cashiers could simply stand next to each other. A database cannot know what rule you care about, such as "at least one doctor on call", unless you tell it through a constraint, a lock or an isolation level.

## 1. The reference point: one at a time

Every claim about isolation is measured against one idea. If transactions ran strictly one at a time, in some order, no anomaly could occur. So the strongest guarantee, **serializability**, says: the result of running transactions concurrently is the same as the result of running them one at a time in some order. Berenson and co-authors define it exactly: a history is serializable "if it is equivalent to a serial history — that is, if it has the same dependency graph (inter-transaction temporal data flow) as some history that executes transactions one at a time in sequence" [Berenson1995].

Two words from that sentence do the work. A **history** is the interleaved list of reads, writes, commits and aborts of several transactions. A **dependency graph** has a node for each committed transaction and an arrow from T1 to T2 when an action of T1 conflicts with a later action of T2. Two actions **conflict** if they are performed by different transactions on the same data item and at least one of them is a write [Berenson1995].

A history is serializable exactly when this graph has no cycle. An arrow from T1 to T2 says that T1 must come before T2 in any one-at-a-time order that explains the history. A cycle demands that each of two transactions come before the other, which is impossible. Section 7 turns this into code. Every anomaly in this lecture is, underneath, a cycle.

Why not always run at that level? To guarantee it, a database must make transactions wait for each other or abort some of them. The lower levels give up part of the guarantee for fewer waits and aborts. The art is knowing what you gave up.

## 2. What the SQL standard says, and what it leaves out

The SQL standard defines four isolation levels by the anomalies each one must prevent. Berenson and co-authors quote the three phenomena as the standard states them [Berenson1995]:

- **P1, Dirty Read.** T1 modifies a data item. T2 then reads it before T1 commits or rolls back. If T1 rolls back, T2 has read a value that never existed.
- **P2, Non-repeatable (fuzzy) read.** T1 reads a data item. T2 then modifies or deletes it and commits. If T1 rereads it, it gets a different value or finds it deleted.
- **P3, Phantom.** T1 reads the set of rows that satisfy a search condition. T2 then creates a row that satisfies it and commits. If T1 repeats the read, it gets a different set.

The levels are then defined by exclusion. Read Uncommitted allows all three. Read Committed forbids P1. Repeatable Read forbids P1 and P2. Serializable forbids all three [Berenson1995].

Their critique has four points.

First, the English definitions are ambiguous. They can be read strictly, as describing an anomaly that actually happened (their A1 to A3), or broadly, as describing a pattern that might lead to one (P1 to P3). The strict reading is too weak. Their history H1 moves 40 between two accounts while another transaction reads both, and it shows a total of 60 instead of 100. H1 "does not violate any of the anomalies A1, A2, or A3", yet it is "non-serializable, the classical inconsistent analysis problem" [Berenson1995]. They conclude that "the broad interpretation is the correct one."

Second, the standard has no ban on **dirty writes**, "P0: w1[x]...w2[x]...((c1 or a1) and (c2 or a2) in any order)", where T2 overwrites a value T1 has not finished with. They argue that without protection from P0 "the system can't undo updates by restoring before images", so even the weakest locking systems prevent it [Berenson1995].

Third, the three phenomena are not all that can go wrong. They add **P4, lost update**, in which T1 reads, T2 updates and commits, and then T1 writes a value based on its stale read. And they add **read skew** (A5A) and **write skew** (A5B), where a transaction sees or acts on a state that is inconsistent with a rule over two items [Berenson1995].

Fourth, a whole class of implementations sits outside the ladder. **Snapshot isolation (SI)** gives each transaction a snapshot as of its start and lets it commit only if no concurrent transaction wrote the same data. It avoids all three ANSI phenomena, "but is not serializable" [Berenson1995]. PostgreSQL's Repeatable Read is snapshot isolation.

How PostgreSQL maps the standard's names matters here. The manual says: "you can request any of the four standard transaction isolation levels, but internally only three distinct isolation levels are implemented, i.e., PostgreSQL's Read Uncommitted mode behaves like Read Committed." It adds that its Repeatable Read "does not allow phantom reads", which is "acceptable under the SQL standard" because the standard only says what must not happen at each level, not that more cannot be forbidden [PGIsolation]. My runs will confirm both statements.

## 3. Dirty read, non-repeatable read and phantom

The three standard phenomena are easy to reproduce. The script uses two sessions on PostgreSQL 16.2. A writer session `w` and a reader session `r` run at the level under test. It runs three scenarios at each of the four levels. Set `DSN` to any PostgreSQL 16 server; the `pgserver` package gives you one.

1. **Dirty read.** `w` updates a balance to 0 without committing. `r` reads. Then `w` rolls back.
2. **Non-repeatable read.** `r` reads a balance, `w` updates and commits, `r` reads again.
3. **Phantom.** `r` counts the rows with `bal >= 50`, `w` inserts a matching row and commits, `r` counts again.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
psycopg.connect(DSN, autocommit=True).execute("CREATE SCHEMA IF NOT EXISTS an")      # the lecture's schema
def session():
    s = psycopg.connect(DSN, autocommit=True)
    s.execute("SET search_path = an")
    return s

LEVELS = ["READ UNCOMMITTED", "READ COMMITTED", "REPEATABLE READ", "SERIALIZABLE"]
w, r = session(), session()                 # w writes, r reads at the level under test
def reset():
    w.execute("DROP TABLE IF EXISTS acc"); w.execute("CREATE TABLE acc (id int PRIMARY KEY, bal int)")
    w.execute("INSERT INTO acc VALUES (1, 100), (2, 100)")
one = lambda s, q: s.execute(q).fetchone()[0]

print(f"{'level':17}{'dirty read':>12}{'non-repeatable':>16}{'phantom':>10}")
for level in LEVELS:
    out = []
    reset(); r.execute(f"BEGIN ISOLATION LEVEL {level}")
    w.execute("BEGIN"); w.execute("UPDATE acc SET bal = 0 WHERE id = 1")             # uncommitted
    seen = one(r, "SELECT bal FROM acc WHERE id = 1"); w.execute("ROLLBACK"); r.execute("COMMIT")
    out.append(f"saw {seen}")
    reset(); r.execute(f"BEGIN ISOLATION LEVEL {level}")
    first = one(r, "SELECT bal FROM acc WHERE id = 1")
    w.execute("UPDATE acc SET bal = 50 WHERE id = 1")                                # committed in between
    out.append(f"{first} -> {one(r, 'SELECT bal FROM acc WHERE id = 1')}"); r.execute("COMMIT")
    reset(); r.execute(f"BEGIN ISOLATION LEVEL {level}")
    first = one(r, "SELECT count(*) FROM acc WHERE bal >= 50")
    w.execute("INSERT INTO acc VALUES (3, 70)")                                      # a new row that matches
    out.append(f"{first} -> {one(r, 'SELECT count(*) FROM acc WHERE bal >= 50')}"); r.execute("COMMIT")
    print(f"{level:17}{out[0]:>12}{out[1]:>16}{out[2]:>10}")
```

Output:

```text
level              dirty read  non-repeatable   phantom
READ UNCOMMITTED      saw 100       100 -> 50    2 -> 3
READ COMMITTED        saw 100       100 -> 50    2 -> 3
REPEATABLE READ       saw 100      100 -> 100    2 -> 2
SERIALIZABLE          saw 100      100 -> 100    2 -> 2
```

Read the table by column. In the dirty-read column, every level, including Read Uncommitted, saw 100: the uncommitted 0 was never visible. The manual's statement that Read Uncommitted "behaves like Read Committed" is why. PostgreSQL has no way to show uncommitted data, because readers see only committed versions (Lecture 3). In the other two columns, the two lower levels show the change: 100 became 50 and 2 became 3. Repeatable Read and Serializable did not. They keep one snapshot for the whole transaction. In PostgreSQL's Repeatable Read there is no phantom, though the standard would allow one.

![[diagram: 04-level-ladder | What each PostgreSQL level adds. Read Committed takes a snapshot per statement. Repeatable Read keeps one snapshot per transaction and gives the loser of a write conflict an error. Serializable adds tracking of read-write dependencies.]]

Three phenomena, three levels: the rest of the lecture shows why that picture is incomplete.

## 4. Lost update

The cashier story of the In brief section is the lost update. The script runs it with two overlapping transactions: T1 adds 10 to a balance of 100, T2 adds 20, and the correct final balance is 130. It tries three ways of writing the update, each at three levels. In "read, then write", each transaction reads the balance in one statement, adds in application code and writes the result. In "atomic" form, the update is `SET bal = bal + 20`. In the third form, each transaction first reads with `SELECT ... FOR UPDATE`, which locks the row.

The script forces the overlap: T2 runs its work in a thread, and the main thread waits until `pg_stat_activity` shows T2 blocked on a lock before committing T1.

```python
import os, threading, time, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
psycopg.connect(DSN, autocommit=True).execute("CREATE SCHEMA IF NOT EXISTS an")
def session():
    s = psycopg.connect(DSN, autocommit=True)
    s.execute("SET search_path = an")
    return s

t1, t2, admin = session(), session(), session()
READ = "SELECT bal FROM acc WHERE id = 1"
def blocked(s):                              # is session s waiting for a lock?
    return admin.execute("SELECT wait_event_type = 'Lock' FROM pg_stat_activity WHERE pid = %s",
                         (s.info.backend_pid,)).fetchone()[0]

def deposit(level, how):
    """T1 adds 10 and T2 adds 20 to one balance, overlapping in time. Returns (final balance, T2's outcome)."""
    admin.execute("DROP TABLE IF EXISTS acc"); admin.execute("CREATE TABLE acc (id int PRIMARY KEY, bal int)")
    admin.execute("INSERT INTO acc VALUES (1, 100)")
    for s in (t1, t2):
        s.execute(f"BEGIN ISOLATION LEVEL {level}")
    lock = " FOR UPDATE" if how == "SELECT FOR UPDATE" else ""
    b1 = t1.execute(READ + lock).fetchone()[0]
    b2 = t2.execute(READ).fetchone()[0] if how == "read, then write" else None      # T2 reads before T1 writes
    outcome = []
    def t2_work():
        try:
            if how == "atomic bal = bal + 20":
                t2.execute("UPDATE acc SET bal = bal + 20 WHERE id = 1")
            else:
                seen = b2 if b2 is not None else t2.execute(READ + lock).fetchone()[0]   # may wait for T1
                t2.execute("UPDATE acc SET bal = %s WHERE id = 1", (seen + 20,))
            t2.execute("COMMIT"); outcome.append("committed")
        except psycopg.Error as e:
            t2.execute("ROLLBACK"); outcome.append(f"{e.sqlstate} {e.diag.message_primary}")
    if how == "atomic bal = bal + 20":
        t1.execute("UPDATE acc SET bal = bal + 10 WHERE id = 1")
    else:
        t1.execute("UPDATE acc SET bal = %s WHERE id = 1", (b1 + 10,))
    th = threading.Thread(target=t2_work); th.start()
    while th.is_alive() and not blocked(t2):
        time.sleep(0.01)
    t1.execute("COMMIT")                                                         # T2 can go on
    th.join()
    return admin.execute(READ).fetchone()[0], outcome[0]

print("start 100; T1 adds 10, T2 adds 20, overlapping; a correct final balance is 130")
for how in ["read, then write", "atomic bal = bal + 20", "SELECT FOR UPDATE"]:
    for level in ["READ COMMITTED", "REPEATABLE READ", "SERIALIZABLE"]:
        final, result = deposit(level, how)
        print(f"{how:22} {level:16} final {final:3}  T2: {result}")
```

Output:

```text
start 100; T1 adds 10, T2 adds 20, overlapping; a correct final balance is 130
read, then write       READ COMMITTED   final 120  T2: committed
read, then write       REPEATABLE READ  final 110  T2: 40001 could not serialize access due to concurrent update
read, then write       SERIALIZABLE     final 110  T2: 40001 could not serialize access due to concurrent update
atomic bal = bal + 20  READ COMMITTED   final 130  T2: committed
atomic bal = bal + 20  REPEATABLE READ  final 110  T2: 40001 could not serialize access due to concurrent update
atomic bal = bal + 20  SERIALIZABLE     final 110  T2: 40001 could not serialize access due to concurrent update
SELECT FOR UPDATE      READ COMMITTED   final 130  T2: committed
SELECT FOR UPDATE      REPEATABLE READ  final 110  T2: 40001 could not serialize access due to concurrent update
SELECT FOR UPDATE      SERIALIZABLE     final 110  T2: 40001 could not serialize access due to concurrent update
```

Start with the first block of three lines. At Read Committed, the final balance is 120: T1's +10 is gone. Both read 100, T1 wrote 110, T2 waited for T1 to commit and then wrote 120, because its statement was `SET bal = 120`, a constant computed from its stale read. This is P4, the lost update, and no error was raised. At Repeatable Read and Serializable, T2 waited for T1, and when T1 committed, T2's write failed with `40001 could not serialize access due to concurrent update`. The final balance is 110, which is correct for what committed. T2 is told to start over, and on a retry would read 110 and write 130.

The manual describes this rule: "a repeatable read transaction cannot modify or lock rows changed by other transactions after the repeatable read transaction began" [PGIsolation]. The rule is first-updater-wins. The second transaction to update a row that changed after its snapshot is the one that fails.

The second block shows the cheapest fix at Read Committed: make the statement itself do the arithmetic. `SET bal = bal + 20` waits for T1, then applies to T1's committed result, and the final balance is 130, with no error and no retry. The same statement at Repeatable Read still fails, because the row changed after T2's snapshot. The third block shows `SELECT ... FOR UPDATE`: at Read Committed T2's read waits and then returns the updated 110, so the write is 130. At the higher levels it fails with the same 40001.

Three conclusions follow. At Read Committed the safe forms are the atomic update and the locking read. Raising the level also fixes the plain read-then-write form, but turns silent loss into an error the application must retry. And the cheapest fix is to put the arithmetic in the statement, as the first-wave lecture on transaction boundaries recommended.

## 5. Read skew

Lost update is about one item. **Read skew** is about two items that must agree. Berenson and co-authors define it: "Suppose transaction T1 reads x, and then a second transaction T2 updates x and y to new values and commits. If now T1 reads y, it may see an inconsistent state, and therefore produce an inconsistent state as output" [Berenson1995]. It is their anomaly A5A. History H1 above is an example.

The script uses two accounts of 50 each, with a total of 100. T1 reads account 1. T2 moves 40 from account 1 to account 2 and commits. T1 reads account 2.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
psycopg.connect(DSN, autocommit=True).execute("CREATE SCHEMA IF NOT EXISTS an")
def session():
    s = psycopg.connect(DSN, autocommit=True)
    s.execute("SET search_path = an")
    return s

w, r = session(), session()
one = lambda s, q: s.execute(q).fetchone()[0]
print("two accounts of 50 each, total 100. T2 moves 40 from account 1 to 2 while T1 adds them up.")
for level in ["READ COMMITTED", "REPEATABLE READ", "SERIALIZABLE"]:
    w.execute("DROP TABLE IF EXISTS acc"); w.execute("CREATE TABLE acc (id int PRIMARY KEY, bal int)")
    w.execute("INSERT INTO acc VALUES (1, 50), (2, 50)")
    r.execute(f"BEGIN ISOLATION LEVEL {level}")
    x = one(r, "SELECT bal FROM acc WHERE id = 1")                      # T1 reads account 1 ...
    w.execute("BEGIN")                                                   # ... T2 transfers and commits ...
    w.execute("UPDATE acc SET bal = bal - 40 WHERE id = 1")
    w.execute("UPDATE acc SET bal = bal + 40 WHERE id = 2")
    w.execute("COMMIT")
    y = one(r, "SELECT bal FROM acc WHERE id = 2")                      # ... then T1 reads account 2
    r.execute("COMMIT")
    print(f"{level:16} T1 read {x} and {y}: total {x + y}", "(inconsistent)" if x + y != 100 else "(consistent)")
```

Output:

```text
two accounts of 50 each, total 100. T2 moves 40 from account 1 to 2 while T1 adds them up.
READ COMMITTED   T1 read 50 and 90: total 140 (inconsistent)
REPEATABLE READ  T1 read 50 and 50: total 100 (consistent)
SERIALIZABLE     T1 read 50 and 50: total 100 (consistent)
```

At Read Committed, T1 read 50 and then 90. T1 added them up to 140, a total that never existed in the database: before the transfer the sum was 100, and after it, 100. Its two reads came from two different snapshots, one per statement. This is why a report that runs several queries at Read Committed can be inconsistent. At Repeatable Read, T1 read 50 and 50, the values of one snapshot, and the total was 100.

The fix, when a transaction must see a consistent state across several statements, is a single snapshot: Repeatable Read, or a single statement that reads both rows.

## 6. Write skew

All the anomalies so far have a conflict that a lower level can see: two transactions touching the same row. **Write skew** has none. Berenson and co-authors define it: "Suppose T1 reads x and y, which are consistent with C(), and then a T2 reads x and y, writes x, and commits. Then T1 writes y. If there were a constraint between x and y, it might be violated" [Berenson1995]. The Ports and Grittner paper gives the version in which it is usually told: two doctors on call. A hospital rule says at least one must stay on call. Each doctor's transaction checks that two are on call, and if so, takes herself off [SSIPostgres].

Alice's transaction and Bob's each do this. Run alone, in either order, each leaves one doctor on call. Interleaved, each reads a snapshot in which both are on call, and each updates a different row. Row-level write conflicts cannot see the problem, because the two updates touch different rows. The paper says so: "The write locks taken on update don't solve this problem, because the two transactions modify different rows and thus do not conflict" [SSIPostgres].

![[diagram: 04-write-skew | Alice's and Bob's transactions each count two doctors on call, then each updates a different row. At Repeatable Read both commit and nobody is on call. At Serializable Bob's commit fails with error 40001.]]

The script runs it twice. First with plain reads, then with `SELECT ... FOR UPDATE` on the rows read, at three levels.

```python
import os, threading, time, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
psycopg.connect(DSN, autocommit=True).execute("CREATE SCHEMA IF NOT EXISTS an")
def session():
    s = psycopg.connect(DSN, autocommit=True)
    s.execute("SET search_path = an")
    return s

a, b, admin = session(), session(), session()
def reset():
    admin.execute("DROP TABLE IF EXISTS doctors"); admin.execute("CREATE TABLE doctors (name text PRIMARY KEY, on_call boolean)")
    admin.execute("INSERT INTO doctors VALUES ('alice', true), ('bob', true)")
def blocked(s):
    return admin.execute("SELECT wait_event_type = 'Lock' FROM pg_stat_activity WHERE pid = %s",
                         (s.info.backend_pid,)).fetchone()[0]

def shift(level, locking):
    """Alice and Bob each check that two doctors are on call, then take themselves off call."""
    reset(); log = []
    for s in (a, b):
        s.execute(f"BEGIN ISOLATION LEVEL {level}")
    def check_and_leave(s, me):
        try:
            if locking:   # lock the rows we rely on; the other transaction must wait for us
                n = len(s.execute("SELECT name FROM doctors WHERE on_call FOR UPDATE").fetchall())
            else:
                n = s.execute("SELECT count(*) FROM doctors WHERE on_call").fetchone()[0]
            if n >= 2:
                s.execute("UPDATE doctors SET on_call = false WHERE name = %s", (me,))
            s.execute("COMMIT"); log.append(f"{me}: saw {n} on call, {'left' if n >= 2 else 'stayed'}")
        except psycopg.Error as e:
            s.execute("ROLLBACK"); log.append(f"{me}: {e.sqlstate} {e.diag.message_primary}")
    if locking:                                   # Bob's check waits for Alice's locks
        n = len(a.execute("SELECT name FROM doctors WHERE on_call FOR UPDATE").fetchall())
        th = threading.Thread(target=check_and_leave, args=(b, "bob")); th.start()
        while th.is_alive() and not blocked(b): time.sleep(0.01)
        a.execute("UPDATE doctors SET on_call = false WHERE name = 'alice'"); a.execute("COMMIT"); log.append(f"alice: saw {n} on call, left")
        th.join()
    else:                                         # both read before either writes: the dangerous interleaving
        na = a.execute("SELECT count(*) FROM doctors WHERE on_call").fetchone()[0]
        nb = b.execute("SELECT count(*) FROM doctors WHERE on_call").fetchone()[0]
        a.execute("UPDATE doctors SET on_call = false WHERE name = 'alice'")
        b.execute("UPDATE doctors SET on_call = false WHERE name = 'bob'")
        for s, me, n in ((a, "alice", na), (b, "bob", nb)):
            try:
                s.execute("COMMIT"); log.append(f"{me}: saw {n} on call, left")
            except psycopg.Error as e:
                s.execute("ROLLBACK"); log.append(f"{me}: {e.sqlstate} {e.diag.message_primary}")
    left = admin.execute("SELECT count(*) FROM doctors WHERE on_call").fetchone()[0]
    return left, log

for locking in (False, True):
    print("with SELECT ... FOR UPDATE on the rows read" if locking else "plain reads, then writes")
    for level in ["READ COMMITTED", "REPEATABLE READ", "SERIALIZABLE"]:
        left, log = shift(level, locking)
        print(f"  {level:16} doctors still on call: {left}   " + " | ".join(log))
```

Output:

```text
plain reads, then writes
  READ COMMITTED   doctors still on call: 0   alice: saw 2 on call, left | bob: saw 2 on call, left
  REPEATABLE READ  doctors still on call: 0   alice: saw 2 on call, left | bob: saw 2 on call, left
  SERIALIZABLE     doctors still on call: 1   alice: saw 2 on call, left | bob: 40001 could not serialize access due to read/write dependencies among transactions
with SELECT ... FOR UPDATE on the rows read
  READ COMMITTED   doctors still on call: 1   alice: saw 2 on call, left | bob: saw 1 on call, stayed
  REPEATABLE READ  doctors still on call: 1   alice: saw 2 on call, left | bob: 40001 could not serialize access due to concurrent update
  SERIALIZABLE     doctors still on call: 1   alice: saw 2 on call, left | bob: 40001 could not serialize access due to concurrent update
```

With plain reads, Read Committed and Repeatable Read both ended with nobody on call. Both transactions committed without a complaint. This is the case that the standard's three phenomena do not describe, and the PostgreSQL manual warns that at Repeatable Read, "attempts to enforce business rules by transactions running at this isolation level are not likely to work correctly without careful use of explicit locks" [PGIsolation]. At Serializable, Alice committed and Bob's commit failed with `40001 could not serialize access due to read/write dependencies among transactions`. One doctor stayed on call.

With locking reads, each transaction locks the rows its decision depends on, so the second must wait. At Read Committed Bob waited, then re-read the rows after Alice committed, saw one doctor on call and stayed. At Repeatable Read, Bob's locking read failed with `40001 could not serialize access due to concurrent update`, because the row had changed after his snapshot. Locking is a way to make conflicts visible to the lower levels. It works only when you can name the rows the rule depends on, and not at all when the rule depends on rows that do not exist yet, such as "no two bookings overlap".

## 7. The read-only anomaly, and the cycle behind every anomaly

The most surprising anomaly involves a transaction that writes nothing. The Ports and Grittner paper gives a batch-processing example. A `receipts` table holds the day's receipts, each tagged with a batch number. A `control` table holds the current batch number. NEW-RECEIPT reads the current batch and inserts a receipt tagged with it. CLOSE-BATCH increments the batch number. REPORT reads the batch number and then sums the receipts of the previous batch [SSIPostgres]. In a serial execution, once REPORT has shown a total for a batch, no later transaction can change it.

The PostgreSQL manual describes the same hazard: "even a read-only transaction at this level may see a control record updated to show that a batch has been completed but not see one of the detail records which is logically part of the batch because it read an earlier revision of the control record" [PGIsolation]. The script follows the interleaving of the paper: NEW-RECEIPT reads the batch number (1), CLOSE-BATCH increments it and commits, REPORT reads batch 2 and sums batch 1, and then NEW-RECEIPT inserts its receipt into batch 1 and commits.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
psycopg.connect(DSN, autocommit=True).execute("CREATE SCHEMA IF NOT EXISTS an")
def session():
    s = psycopg.connect(DSN, autocommit=True)
    s.execute("SET search_path = an")
    return s

t1, t2, t3, admin = session(), session(), session(), session()     # REPORT, NEW-RECEIPT, CLOSE-BATCH
for level in ["READ COMMITTED", "REPEATABLE READ", "SERIALIZABLE"]:
    admin.execute("DROP TABLE IF EXISTS control, receipts")
    admin.execute("CREATE TABLE control (batch int)"); admin.execute("INSERT INTO control VALUES (1)")
    admin.execute("CREATE TABLE receipts (batch int, amount int)")
    notes = []
    def step(s, what, sql, args=()):
        try:
            return s.execute(sql, args).fetchall() if sql.startswith("SELECT") else s.execute(sql, args)
        except psycopg.Error as e:
            s.execute("ROLLBACK"); notes.append(f"{what} failed: {e.sqlstate}"); return None
    for s in (t1, t2, t3):
        s.execute(f"BEGIN ISOLATION LEVEL {level}")
    x2 = step(t2, "T2", "SELECT batch FROM control")[0][0]                 # NEW-RECEIPT reads the batch number (1)
    step(t3, "T3", "UPDATE control SET batch = batch + 1"); step(t3, "T3", "COMMIT")   # CLOSE-BATCH
    x1 = step(t1, "T1", "SELECT batch FROM control")[0][0]                 # REPORT reads batch 2 ...
    total = step(t1, "T1", "SELECT coalesce(sum(amount), 0) FROM receipts WHERE batch = %s", (x1 - 1,))[0][0]
    step(t1, "T1", "COMMIT")                                               # ... and reports the total for batch 1
    step(t2, "T2", "INSERT INTO receipts VALUES (%s, 100)", (x2,)); step(t2, "T2", "COMMIT")
    final = admin.execute("SELECT coalesce(sum(amount), 0) FROM receipts WHERE batch = 1").fetchone()[0]
    print(f"{level:16} REPORT said batch 1 total = {total}; the table now says {final}  {' '.join(notes)}")
```

Output:

```text
READ COMMITTED   REPORT said batch 1 total = 0; the table now says 100  
REPEATABLE READ  REPORT said batch 1 total = 0; the table now says 100  
SERIALIZABLE     REPORT said batch 1 total = 0; the table now says 0  T2 failed: 40001
```

At Read Committed and Repeatable Read, REPORT said the total for batch 1 was 0, and the table now says 100. The report is wrong in a way that no serial order explains. At Serializable, NEW-RECEIPT failed with 40001 and the report stayed right.

Why is this not serializable? Draw the dependency graph. NEW-RECEIPT read the batch number before CLOSE-BATCH wrote it, so it must come before CLOSE-BATCH. REPORT read the batch number CLOSE-BATCH wrote, so it must come after CLOSE-BATCH. And REPORT read the receipts before NEW-RECEIPT inserted its row, so it must come before NEW-RECEIPT. NEW-RECEIPT, then CLOSE-BATCH, then REPORT, then NEW-RECEIPT again is a cycle.

![[diagram: 04-dependency-cycle | The three transactions of the batch example. Each arrow means the tail must come before the head in any one-at-a-time order. The three arrows form a cycle, so no such order exists.]]

This check can be done by machine. The code below builds the dependency graph of a history written in Berenson's notation, in which `r1[x]` is a read of x by transaction 1, `w2[x]` is a write and `c1` a commit, and looks for a one-at-a-time order. It then runs it on five histories: two sequential transfers, Berenson's H1 (read skew) and H4 (lost update), the doctors, and the batch.

```python
import itertools

def graph(history):
    """Edges of the dependency graph of a history such as 'r1[x] w2[x] c2 c1'.
    Two actions conflict if they are by different transactions on the same item and one is a write;
    the earlier one's transaction must come first in any one-at-a-time order that matches."""
    ops = [(t[0], int(t[1]), t[3:-1]) for t in history.split() if t[0] in "rw"]
    committed = {int(t[1:]) for t in history.split() if t[0] == "c"}
    edges = set()
    for (k1, t1, x1), (k2, t2, x2) in itertools.combinations(ops, 2):
        if t1 != t2 and x1 == x2 and "w" in (k1, k2) and t1 in committed and t2 in committed:
            edges.add((t1, t2))
    return edges, committed

def order(history):
    """A one-at-a-time order that explains the history, or None if the graph has a cycle."""
    edges, left = graph(history)
    result = []
    while left:
        free = sorted(t for t in left if not any(b == t and a in left for a, b in edges))
        if not free:
            return None
        result.append(free[0]); left.remove(free[0])
    return result

histories = {
    "two transfers, no overlap":     "r1[x] w1[x] c1 r2[x] w2[x] c2",
    "read skew (Berenson H1)":       "r1[x] w1[x] r2[x] r2[y] c2 r1[y] w1[y] c1",
    "lost update (Berenson H4)":     "r1[x] r2[x] w2[x] c2 w1[x] c1",
    "write skew, doctors":           "r1[a] r1[b] r2[a] r2[b] w1[a] w2[b] c1 c2",
    "batch: T1 report, T2 receipt, T3 close": "r2[ctl] w3[ctl] c3 r1[ctl] r1[rec] c1 w2[rec] c2",
}
for name, h in histories.items():
    o = order(h)
    print(f"{name:40} edges {sorted(graph(h)[0])}  ->", f"serial order T{', T'.join(map(str, o))}" if o else "CYCLE: no serial order")
```

Output:

```text
two transfers, no overlap                edges [(1, 2)]  -> serial order T1, T2
read skew (Berenson H1)                  edges [(1, 2), (2, 1)]  -> CYCLE: no serial order
lost update (Berenson H4)                edges [(1, 2), (2, 1)]  -> CYCLE: no serial order
write skew, doctors                      edges [(1, 2), (2, 1)]  -> CYCLE: no serial order
batch: T1 report, T2 receipt, T3 close   edges [(1, 2), (2, 3), (3, 1)]  -> CYCLE: no serial order
```

The sequential transfers give one arrow and an order. Every anomaly of this lecture gives a cycle: read skew, lost update, write skew and the batch each has an arrow in both directions or around a triangle. The check treats reads as reads of the latest value, which is Berenson's single-version model. His paper warns that multiversion histories need more care. For the histories here, where each read happens before the conflicting write, the result agrees with what PostgreSQL did: all four cycles actually occurred in my runs at the levels shown in the matrix at the end of this section.

![[diagram: 04-level-matrix | What each isolation level allowed in my runs on PostgreSQL 16.2. Read Committed allows six of seven anomalies, Repeatable Read allows write skew and the read-only anomaly, and Serializable prevents every one or ends in a 40001 error.]]

Notice the pattern in the matrix. Lower levels let the anomaly happen. Repeatable Read prevents it with versions (the snapshot) or by an error at a write conflict. Serializable adds a third mechanism, the error at a dangerous pattern, which no row-level rule can catch.

## 8. How PostgreSQL's Serializable works

Serializable in PostgreSQL is snapshot isolation plus a detector. The method is Serializable Snapshot Isolation (SSI). Ports and Grittner describe PostgreSQL 9.1's implementation as "the first implementation of SSI in a production database release" and the first in a database that had no lock-based serializable level [SSIPostgres]. It runs transactions on snapshots, "but checks at runtime for conflicts between concurrent transactions, and aborts transactions when anomalies are possible."

The detector looks for one pattern. A **read-write antidependency** from T1 to T2 means that T1 read a version of something that T2 then wrote, so T1 must come before T2 in a serial order. SSI looks for a **dangerous structure**: "two adjacent rw-antidependency edges", T1 to T2 to T3, "if any transaction has both an incoming rw-antidependency and an outgoing one, SSI aborts one of the transactions involved" [SSIPostgres]. The batch example in the previous section has exactly this: REPORT reads before NEW-RECEIPT writes, and NEW-RECEIPT reads before CLOSE-BATCH writes. Write skew is the same with T1 and T3 being one transaction.

To find these at run time, PostgreSQL records what each transaction read using "SIREAD" locks. They "do not block conflicting writes (thus, 'lock' is somewhat of a misnomer). Rather, a conflict between a SIREAD lock and a write lock flags an rw-antidependency" [SSIPostgres]. The manual makes the same point: predicate locks "do not cause any blocking and therefore can not play any part in causing a deadlock" [PGIsolation]. They must also persist after the reader commits, "because conflicts can occur even after the reader has committed", and the manual notes they are kept "until overlapping read write transactions complete" [SSIPostgres] [PGIsolation].

The detector is conservative: "not every dangerous structure is part of a cycle", so SSI "may have false positives" [SSIPostgres]. PostgreSQL's implementation includes an optimization from Cahill's work that skips some cases: no abort is needed "if either T1 or T2 commits before T3". It "does not, however, eliminate all false positives" [SSIPostgres].

There is also a second source of false alarms: the granularity of the locks. SIREAD locks are taken on tuples, and the manual says they can be combined into page-level and relation-level locks to save memory. It adds a specific warning: "a sequential scan will always necessitate a relation-level predicate lock. This can result in an increased rate of serialization failures" [PGIsolation]. The next script builds two transactions that touch four different rows. Alice reads one row and changes another. Bob reads a third and changes a fourth. No row is shared, and under any one-at-a-time order both would succeed.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
psycopg.connect(DSN, autocommit=True).execute("CREATE SCHEMA IF NOT EXISTS an")
def session():
    s = psycopg.connect(DSN, autocommit=True)
    s.execute("SET search_path = an")
    return s

a, b, admin = session(), session(), session()
# A reads row ra and changes row wa. B reads row rb and changes row wb. The four rows are all different.
cases = [("no index, rows far apart", False, (1, 5000, 15000, 10000)),
         ("index, rows far apart", True, (1, 5000, 15000, 10000)),
         ("index, rows side by side", True, (1, 3, 2, 4))]
for label, indexed, (ra, wa, rb, wb) in cases:
    admin.execute("DROP TABLE IF EXISTS items")
    admin.execute("CREATE TABLE items (id int, qty int)")
    admin.execute("INSERT INTO items SELECT g, 10 FROM generate_series(1, 20000) g")
    if indexed:
        admin.execute("CREATE INDEX items_id ON items (id)")
    admin.execute("ANALYZE items")
    for s in (a, b):
        s.execute("BEGIN ISOLATION LEVEL SERIALIZABLE")
    plan = a.execute("EXPLAIN SELECT qty FROM items WHERE id = 1").fetchall()[0][0].split(" on ")[0]
    a.execute("SELECT qty FROM items WHERE id = %s", (ra,)); b.execute("SELECT qty FROM items WHERE id = %s", (rb,))
    a.execute("UPDATE items SET qty = qty - 1 WHERE id = %s", (wa,)); b.execute("UPDATE items SET qty = qty - 1 WHERE id = %s", (wb,))
    result = []
    for s, name in ((a, "A"), (b, "B")):
        try:
            s.execute("COMMIT"); result.append(f"{name} committed")
        except psycopg.Error as e:
            s.execute("ROLLBACK"); result.append(f"{name} failed {e.sqlstate}")
    print(f"{label:26} {plan:22} {', '.join(result)}")
```

Output:

```text
no index, rows far apart   Seq Scan               A committed, B failed 40001
index, rows far apart      Index Scan using items_id A committed, B committed
index, rows side by side   Index Scan using items_id A committed, B failed 40001
```

With no index, the read is a sequential scan. It reads, and so locks, the whole table. Alice's write conflicts with Bob's read, Bob's write conflicts with Alice's read, and the pair looks like write skew. Bob failed with 40001 though nothing was wrong. With an index, a read locks the index pages it touches and the rows it returns. With rows far apart, both transactions committed. With the rows side by side, they shared an index page and Bob failed again. The manual's advice follows: "it may be helpful to encourage the use of index scans" [PGIsolation]. The index of Lecture 2 is therefore also a concurrency tool at this level.

One more optimization is worth knowing. Read-only transactions "will often be able to establish that fact at startup and avoid taking any predicate locks", and you can request `SERIALIZABLE READ ONLY DEFERRABLE`, which "will block until it can establish this fact" and then runs with no risk of a serialization failure. The manual calls it "the only case where Serializable transactions block but Repeatable Read transactions don't" [PGIsolation]. It suits long reports.

## 9. The contract: retry the whole transaction

A database that aborts transactions to protect an invariant makes a promise to the application, and the application has a duty in return. The manual states it: "when relying on serializable transactions to prevent anomalies, it is important that any data read from a permanent user table not be considered valid until the transaction which read it has successfully committed. ... In all other cases applications must not depend on results read during a transaction that later aborted; instead, they should retry the transaction until it succeeds" [PGIsolation]. It also states the payoff: "if you can demonstrate that a single transaction, as written, will do the right thing when run by itself, you can have confidence that it will do the right thing in any mix of Serializable transactions", provided the environment "have a generalized way of handling serialization failures" [PGIsolation].

Three details make a correct retry loop. It catches the serialization failure (`40001`) and nothing broader, so that real bugs surface. It rolls back and reruns the entire transaction from the start, including the reads that decided what to write, because the old reads are stale. And it has effects that are safe to repeat: a transaction that sends an email before it commits will send two. Do side effects after the commit, or make them idempotent as in the first-wave lecture on API contracts.

The next script runs the doctors' scenario 200 times at each level. Both threads read before either writes, forced by a barrier. At Serializable, each thread wraps its work in a retry loop.

```python
import os, threading, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
psycopg.connect(DSN, autocommit=True).execute("CREATE SCHEMA IF NOT EXISTS an")
def session():
    s = psycopg.connect(DSN, autocommit=True)
    s.execute("SET search_path = an")
    return s

admin, conns = session(), [session(), session()]
admin.execute("DROP TABLE IF EXISTS doctors"); admin.execute("CREATE TABLE doctors (name text PRIMARY KEY, on_call boolean)")

def leave(s, me, level, barrier, retries):
    """Take me off call if at least two doctors are on call. Retry the whole transaction on a serialization failure."""
    first = True
    while True:
        s.execute(f"BEGIN ISOLATION LEVEL {level}")
        try:
            n = s.execute("SELECT count(*) FROM doctors WHERE on_call").fetchone()[0]
            if first:
                first = False
                barrier.wait()                       # make both transactions read before either one writes
            if n >= 2:
                s.execute("UPDATE doctors SET on_call = false WHERE name = %s", (me,))
            s.execute("COMMIT")
            return
        except psycopg.errors.SerializationFailure:
            s.execute("ROLLBACK")
            retries.append(me)

TRIALS = 200
for level in ["READ COMMITTED", "REPEATABLE READ", "SERIALIZABLE"]:
    broken, retried = 0, 0
    for _ in range(TRIALS):
        admin.execute("DELETE FROM doctors"); admin.execute("INSERT INTO doctors VALUES ('alice', true), ('bob', true)")
        barrier, retries = threading.Barrier(2), []
        threads = [threading.Thread(target=leave, args=(conns[i], name, level, barrier, retries))
                   for i, name in enumerate(["alice", "bob"])]
        for t in threads: t.start()
        for t in threads: t.join()
        broken += admin.execute("SELECT count(*) FROM doctors WHERE on_call").fetchone()[0] == 0
        retried += bool(retries)                          # did this trial need at least one retry?
    print(f"{level:16} {TRIALS} trials: nobody on call in {broken}; trials that needed a retry: {retried}")
```

Output:

```text
READ COMMITTED   200 trials: nobody on call in 200; trials that needed a retry: 0
REPEATABLE READ  200 trials: nobody on call in 200; trials that needed a retry: 0
SERIALIZABLE     200 trials: nobody on call in 0; trials that needed a retry: 200
```

At Read Committed and Repeatable Read the rule broke in all 200 trials and there were no errors. At Serializable the rule held in all 200, and every trial needed at least one retry: the two transactions overlap by construction, so a failure is certain. On retry the failed doctor reads one doctor on call and leaves everything as it is. Some trials needed a second retry, so total retries varied between runs (209 in one run, 200 in another) while the count of trials with a retry did not. Real workloads overlap less, so retries are rarer, but never zero. Bound the attempts, add a short randomized delay, and count retries as a metric.

## 10. Choosing: level, lock or rewrite

There are four tools. Each stops different anomalies, and costs differently.

| Tool | Stops | Cost | Use when |
|---|---|---|---|
| One atomic statement (`SET bal = bal + 10`) | lost update on one row | none | the rule is about one row |
| `SELECT ... FOR UPDATE` on what you rely on | lost update, write skew over rows you can name | waiting, possible deadlock | you can name the rows |
| Repeatable Read | non-repeatable read, phantom, read skew, lost update (as an error) | retries | you need one stable view, as in reports |
| Serializable | all of the above, plus write skew and the read-only anomaly (as errors) | retries, false alarms, tracking memory | the rule spans rows you cannot lock |
| A constraint | the rule it states, at every level | its own cost | the rule can be written down |

Ports and Grittner list the workarounds people use under snapshot isolation: explicit locking; the conflict "can be materialized by creating a dummy row to represent the conflict, and forcing every transaction involved to update that row"; and "if the desired goal is to enforce an integrity constraint, and that constraint can be expressed to the DBMS (e.g. using a foreign key, uniqueness, or exclusion constraint), then the DBMS can enforce it regardless of isolation level" [SSIPostgres]. The last is the strongest. PostgreSQL's manual describes unique constraints and exclusion constraints, the latter ensuring that no two rows conflict on chosen columns [PGConstraints]. A double booking is exactly "two rows with overlapping time ranges" and fits an exclusion constraint better than any isolation level.

Choose per operation, and write the choice next to the code. The default is Read Committed [PGClientConfig]. Keep it where correctness does not depend on a stable view, and raise the level only for the transactions that need it.

## 11. The same names, different guarantees

An isolation level name is not a portable promise. MySQL 8.4's InnoDB "offers all four transaction isolation levels described by the SQL:1992 standard", and its default is Repeatable Read, as in PostgreSQL's Repeatable Read, "consistent reads within the same transaction read the snapshot established by the first read" [MySQLIsolation]. But its locking statements differ: for `UPDATE`, `DELETE` and `SELECT ... FOR UPDATE`, "InnoDB locks the index range scanned, using gap locks or next-key locks to block insertions by other sessions into the gaps covered by the range" [MySQLIsolation]. Its manual warns against mixing plain reads and locking statements in one Repeatable Read transaction: the plain read uses a read view, while "the locking statements use the most recent state of the database" [MySQLIsolation]. Its Serializable is built differently from PostgreSQL's: InnoDB "implicitly converts all plain SELECT statements to SELECT ... FOR SHARE if autocommit is disabled" [MySQLIsolation]. That blocks instead of tracking and aborting.

SQLite takes yet another route. All its transactions show "serializable" isolation, because it "implements serializable transactions by actually serializing the writes": "there can only be a single writer at a time" [SQLiteIsolation].

I ran only PostgreSQL, so none of these are my results. They show that a program tested on one engine can behave differently on another: whether a phantom appears, whether a write waits or fails, whether you get an error at all.

## Worked example

A clinic has three doctors on call: Alice, Bob and Carol. The rule: at least two must stay on call. Predict the outcome before you read it, then check it against the tools above.

Two transactions run at Repeatable Read. T1 (Alice) counts the on-call doctors and sees 3, so she may leave. T2 (Bob) does the same and sees 3. T1 sets Alice off call and commits. T2 sets Bob off call and commits.

1. **Does a row-level conflict stop either one?** T1 wrote Alice's row. T2 wrote Bob's row. They share no row, so there is no first-updater-wins error. Both commit. Both snapshots said 3, so each believed 2 would remain.
2. **What does the database hold?** Carol is on call and the other two are off: one doctor. The rule demanded two. It is broken, and no error was raised. This is the same shape as the doctors of Section 6, with a larger threshold.
3. **Draw the dependency graph.** T1 read the set that T2 then changed (Bob's row), so T1 must come before T2. T2 read the set that T1 changed (Alice's row), so T2 must come before T1. Arrows both ways make a cycle, so no serial order exists.
4. **Which tool stops it?** In the two serial orders, the second transaction would have counted 2 and refused. Serializable would fail one of them with 40001, and the retry would count 2 and refuse. A locking read of the on-call rows would make T2 wait for T1 and recount. An exclusion constraint compares pairs of rows, so it cannot state a rule about how many rows have a value, and the lock or the isolation level has to carry this rule.
5. **What did the runs show for the same shape?** With two doctors and a threshold of 2, all 200 trials of the retry script gave 0 on call at Repeatable Read and 1 at Serializable. The three-doctor case has the same structure, but I did not run it.

The prediction used only the dependency graph, which is what the code of Section 7 automates. The graph is the exact tool for any history you can write down.

## Limits and open questions

**What I measured.** Each cell of the matrix is one deterministic run of a two-session interleaving on PostgreSQL 16.2 (Windows build), with the interleaving forced by the script. It shows that an anomaly can occur at a level, not how often it occurs in production. The retry experiment used a barrier to force overlap, so its retry counts say nothing about real overlap rates.

**What I did not run.** MySQL InnoDB and SQLite behavior comes only from their manuals. I tested only PostgreSQL 16.2. I did not open the SQL standard's own text; I rely on Berenson and co-authors' quotation of its three phenomena, and the manual's table.

**Sources and runs.** The anomaly table in the PostgreSQL manual agrees with my runs for the seven anomalies tested: it lists phantoms as allowed at Repeatable Read by the standard but not in PostgreSQL, and serialization anomalies as possible at Repeatable Read. The dependency check of Section 7 uses a single-version model, and the paper it comes from says multiversion histories need more care. It agreed with my runs on these five histories; I did not test it on random histories as I did with Lecture 3's toy store.

**Contested or open.** How often serialization failures hurt real workloads is workload-dependent, and the sources I opened give no general number. The SSI paper's benchmarks, as stated in its abstract, show performance "only slightly below that of snapshot isolation" and better than two-phase locking on read-intensive workloads; that is one group's claim on its own benchmarks, not my measurement. Whether you should default to Serializable and retry everywhere, or default to Read Committed and add locks and constraints, is argued both ways. The manual makes the case for the first: "consistent use of Serializable transactions can simplify development" [PGIsolation]. 

**Not covered.** Deadlocks (error 40P01), which come from locks rather than snapshots, and isolation across machines, which the distributed systems course takes up.

## In practice

**Write down what each transaction relies on.** For each multi-statement transaction, list the facts it reads and the rule it must preserve. If the rule involves one row, use an atomic statement. If it involves several rows you can name, lock them. If it involves a count, a range or an absence, use Serializable or a constraint. A review comment that works: "What happens if two of these run at once?"

**Always retry on 40001.** If you use Repeatable Read or Serializable, wrap the transaction in a retry loop for `40001` only, with a bounded number of attempts and a short randomized delay. Repeat the reads. Make side effects idempotent or move them after the commit. A minimal loop, in the shape of the retry script above:

```python
import psycopg

def run_serializable(conn, do_work, attempts=5):
    for attempt in range(attempts):
        conn.execute("BEGIN ISOLATION LEVEL SERIALIZABLE")
        try:
            result = do_work(conn)            # all the reads and writes of the transaction
            conn.execute("COMMIT")
            return result
        except psycopg.errors.SerializationFailure:
            conn.execute("ROLLBACK")          # then start again from the first read
    raise RuntimeError("gave up after repeated serialization failures")
```

**Set the level where you mean it.** The default is `read committed` and can be changed with `default_transaction_isolation` [PGClientConfig], but it is clearer to state the level in the transaction that needs it, because the next engineer reading the code sees the requirement.

**Index the columns your Serializable transactions read.** The false-positive experiment shows that a sequential scan turns every read into a relation-level read lock. A Serializable transaction on a table without a suitable index fails more often.

**Make long reports read-only and deferrable.** `SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY DEFERRABLE` waits for a safe snapshot and then cannot fail [PGIsolation].

**Watch the metrics.** Count serialization failures and retries per endpoint. A rising count tells you that contention changed or a scan lost its index. Test the race itself with two connections, as the scripts here do; a single-connection test cannot find it.

**Common mistakes.** Assuming Repeatable Read is serializable. Catching every database error and retrying. Retrying only the failed statement instead of the transaction. Enforcing a cross-row rule with a plain check inside a transaction at the default level. Sending side effects before commit. Believing a level name means the same on every database.

## Explain it back

<details><summary>Explain to a colleague what write skew is and why Repeatable Read does not stop it in PostgreSQL.</summary>A good explanation covers:

- Two transactions read the same facts, each decides it may write, and they write different rows, so no single row conflicts.
- The doctors example: each sees two on call, each takes herself off, and nobody is left.
- Repeatable Read gives each a stable snapshot and stops two writers of the same row, but these write different rows.
- The rule lives across rows, so only a lock on what was read, a constraint, or Serializable can enforce it.
- At Serializable, PostgreSQL failed one transaction with 40001 and the other kept the rule.
</details>

<details><summary>Explain the difference between a lost update and write skew.</summary>A good explanation covers:

- A lost update has both transactions writing the same item based on a stale read; one write overwrites the other.
- Write skew has them writing different items, each based on reading both.
- Repeatable Read stops the first, because the second updater of a row changed since its snapshot gets 40001, but not the second.
- The cheap fix for the first is an atomic update; the fix for the second needs a lock on what was read, a constraint, or Serializable.
- Both are cycles in the dependency graph.
</details>

<details><summary>Explain what the SQL standard's isolation definitions miss, as Berenson and his co-authors argued.</summary>A good explanation covers:

- The English definitions of dirty read, non-repeatable read and phantom are ambiguous; the strict reading is too weak and lets inconsistent analysis through (history H1).
- Dirty writes are not forbidden at lower levels, though every real system prevents them.
- Lost update, read skew and write skew are not in the standard's list.
- Snapshot isolation avoids all three standard phenomena yet is not serializable, so the ladder omits it.
- Hence a level name does not tell you whether your business rule is safe.
</details>

<details><summary>Explain how PostgreSQL's Serializable level detects an anomaly, and why it sometimes aborts a transaction that was fine.</summary>A good explanation covers:

- It runs snapshot isolation and also records which transactions read what, with SIREAD locks that never block.
- A read-write antidependency means one transaction read something another then wrote.
- A dangerous structure is two such arrows in a row; PostgreSQL aborts one transaction when it finds one.
- Not every dangerous structure is part of a cycle, so some aborts are unnecessary.
- Coarse locks, such as the relation-level lock of a sequential scan, add more false alarms; an index helps.
- The application must retry the whole transaction.
</details>

## Interview questions

<details><summary>1. Name the standard isolation levels and what each allows. Which does PostgreSQL implement?</summary>

**Model answer.** Read Uncommitted, Read Committed, Repeatable Read and Serializable, defined by which of dirty read, non-repeatable read and phantom they allow. PostgreSQL implements three distinct levels: Read Uncommitted behaves like Read Committed. Its Repeatable Read is snapshot isolation and also prevents phantoms. Its Serializable adds detection of dangerous patterns.

**Common weak answer.** A memorized table that ignores PostgreSQL's differences, and so gets dirty reads and phantoms at Repeatable Read wrong.

**Follow-up: Can you see an uncommitted row in PostgreSQL?** No. Readers see only committed versions at every level.
</details>

<details><summary>2. Two requests each read a counter, add one, and write it back. What happens at Read Committed and at Repeatable Read?</summary>

**Model answer.** At Read Committed both can read the same value and the second write overwrites the first: a lost update, no error. At Repeatable Read the second writer fails with `40001 could not serialize access due to concurrent update` and must retry. The best fix is one statement, `SET n = n + 1`, which at Read Committed waits for the first writer and applies to its result.

**Common weak answer.** "Use a transaction." At Read Committed, wrapping the read and the write in one transaction does not help: each statement still sees the latest commit.

**Follow-up: Does the atomic update work at Repeatable Read?** It avoids the lost update but can still fail with 40001, which the application retries.
</details>

<details><summary>3. What is write skew? Give an example and a fix.</summary>

**Model answer.** Two concurrent transactions each read an overlapping set, each write a disjoint part of it, and together violate a rule neither violates alone. Example: two doctors on call, each leaves after seeing two present. Fixes: lock the rows read with `SELECT ... FOR UPDATE`, run at Serializable and retry, enforce the rule with a constraint where it can be expressed, or materialize the conflict in a row everyone updates.

**Common weak answer.** "It's a lost update." A lost update is two writes to the same item; write skew writes different items.

**Follow-up: Why does a row lock on the doctors' rows work?** The second transaction's locking read waits for the first, then rereads and sees one doctor on call. At Repeatable Read it gets 40001 instead.
</details>

<details><summary>4. Is a read-only transaction ever involved in an isolation anomaly?</summary>

**Model answer.** Yes, under snapshot isolation. In the batch example, a REPORT that reads a control record and a table can show a total that a later transaction changes, because it saw the new batch number but not a receipt of the previous batch that was still in flight. Without the report the other two transactions are serializable. At Serializable, PostgreSQL fails one of the three transactions. The manual describes the same hazard.

**Common weak answer.** "Read-only transactions can't cause problems." They can observe inconsistent states.

**Follow-up: How can a long read-only report avoid failing?** Use `SERIALIZABLE READ ONLY DEFERRABLE`, which waits for a safe snapshot.
</details>

<details><summary>5. A Serializable transaction fails with 40001 although it seems unrelated to the others. Why?</summary>

**Model answer.** PostgreSQL's SSI aborts when it finds a dangerous structure of two read-write dependencies, and not every such structure is a cycle, so there are false positives. Coarse predicate locks also cause failures: a sequential scan takes a relation-level lock, and index scans take page locks. An index, or reading fewer rows, reduces them.

**Common weak answer.** "It's a bug." It is designed behavior; retry, and examine the scans.

**Follow-up: How should the application respond?** Roll back and rerun the entire transaction, with bounded attempts and idempotent side effects.
</details>

<details><summary>6. How would you enforce "no two bookings overlap for a room" under concurrency?</summary>

**Model answer.** Best: a database constraint, an exclusion constraint on room and time range, which holds at any isolation level. Alternatives: lock a row for the room before checking, or use Serializable with retries. A plain check followed by an insert at Read Committed or Repeatable Read has a race, because two transactions can each see no overlap.

**Common weak answer.** "Check, then insert in a transaction." That is write skew over a set.

**Follow-up: What if the rule can't be a constraint?** Lock a shared row or use Serializable and retry.
</details>

<details><summary>7. (Hard) Using only reads and writes, show that an interleaving is not serializable.</summary>

**Model answer.** Build the dependency graph over committed transactions: add an arrow from T1 to T2 if an action of T1 conflicts with and precedes one of T2, where a conflict is two actions on the same item by different transactions with at least one write. A history is serializable exactly when the graph has no cycle. For write skew: r1[a] r1[b] r2[a] r2[b] w1[a] w2[b] gives r1[b] before w2[b] (T1 to T2) and r2[a] before w1[a] (T2 to T1), a cycle.

**Common weak answer.** "It's not serializable because the results are wrong." That is circular; the graph gives a test.

**Follow-up: What changes for multiversion systems?** Reads see old versions, so the single-version model can mislead; Berenson and co-authors say these histories need additional care, and the SSI paper uses read-write antidependency edges.
</details>

## Check yourself

<details><summary>Why can no session see an uncommitted change in PostgreSQL, even at Read Uncommitted?</summary>Readers see only committed row versions, so there is nothing uncommitted to see. The manual says that Read Uncommitted behaves like Read Committed. In the run, the reader saw 100 at all four levels while an update to 0 was in flight.</details>

<details><summary>At Read Committed two overlapping transactions each add to a balance of 100 using read, add, write in the application. Why is one addition lost?</summary>Both read 100. The second to write waited for the first to commit and then wrote its own sum, computed from the stale 100, over the first's result. In the run, +10 and +20 gave 120, not 130, with no error.</details>

<details><summary>What error does the second writer get at Repeatable Read, and what should the application do?</summary>It gets `40001 could not serialize access due to concurrent update`, because the row changed after its snapshot. The application should roll back and rerun the whole transaction, which on retry reads the new value.</details>

<details><summary>Why did both doctors' transactions commit at Repeatable Read?</summary>They wrote different rows, so first-updater-wins found no conflict. Each read a snapshot in which both doctors were on call, so each believed it was safe to leave. The rule spans rows, and nothing at that level tracks what a transaction read.</details>

<details><summary>Why did a Serializable transaction fail when no row was shared, in the sequential-scan case?</summary>A sequential scan takes a relation-level predicate lock, so each transaction's read conflicted with the other's write. That formed two read-write dependencies in a row, which SSI treats as dangerous. It was a false positive, and an index with rows on different pages avoided it.</details>

## References
