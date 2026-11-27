---
format: 2
course: database-systems
order: 3
slug: transactions-and-mvcc
title: Transactions and MVCC
promise: Explain how PostgreSQL keeps old row versions so that readers see a consistent snapshot while writers continue, read xmin and xmax to predict what any session sees, and say what that design costs in cleanup.
visibility: public
video: false
minutes: 40
objectives:
  - Explain what a transaction guarantees, and what happens to a transaction after one statement in it fails.
  - Read xmin, xmax and ctid from a real table and say which version of a row each session sees.
  - Apply the snapshot rule (xmin, xmax and the in-progress list) to decide whether a transaction's work is visible.
  - Explain why rollback needs no undo work in PostgreSQL, and why an aborted transaction leaves a stale xmax.
  - Explain why an old open transaction makes tables grow, find it, and compare how InnoDB and SQLite keep old versions.
prerequisites:
  - data-models-transaction-boundaries
  - relational-models-and-sql
sources:
  - { id: PGTutorial, title: "PostgreSQL documentation (version 16), 3.4 Transactions", url: "https://www.postgresql.org/docs/16/tutorial-transactions.html", used_for: "all-or-nothing, intermediate states invisible" }
  - { id: PGMvccIntro, title: "PostgreSQL documentation (version 16), 13.1 Concurrency Control: Introduction", url: "https://www.postgresql.org/docs/16/mvcc-intro.html", used_for: "each statement sees a snapshot; reading never blocks writing" }
  - { id: PGIsolation, title: "PostgreSQL documentation (version 16), 13.2 Transaction Isolation", url: "https://www.postgresql.org/docs/16/transaction-iso.html", used_for: "when each level takes its snapshot; the concurrent-update error" }
  - { id: PGSetTransaction, title: "PostgreSQL documentation (version 16), SET TRANSACTION", url: "https://www.postgresql.org/docs/16/sql-set-transaction.html", used_for: "snapshot is taken by the first query or data-modification statement" }
  - { id: PGSysCols, title: "PostgreSQL documentation (version 16), 5.6 System Columns", url: "https://www.postgresql.org/docs/16/ddl-system-columns.html", used_for: "xmin, xmax, ctid; xmax may be nonzero in a visible row; 32-bit transaction ids" }
  - { id: PGFuncInfo, title: "PostgreSQL documentation (version 16), 9.27 System Information Functions (snapshot functions)", url: "https://www.postgresql.org/docs/16/functions-info.html", used_for: "pg_current_snapshot, snapshot components, pg_visible_in_snapshot, pg_xact_status" }
  - { id: PGLocking, title: "PostgreSQL documentation (version 16), 13.3 Explicit Locking", url: "https://www.postgresql.org/docs/16/explicit-locking.html", used_for: "row-level locks block only writers and lockers" }
  - { id: PGVacuum, title: "PostgreSQL documentation (version 16), 25.1 Routine Vacuuming", url: "https://www.postgresql.org/docs/16/routine-vacuuming.html", used_for: "dead row versions, space reuse, wraparound, freezing" }
  - { id: PGHot, title: "PostgreSQL documentation (version 16), 73.7 Heap-Only Tuples (HOT)", url: "https://www.postgresql.org/docs/16/storage-hot.html", used_for: "old versions removed during normal operation" }
  - { id: PGWalIntro, title: "PostgreSQL documentation (version 16), 30.3 Write-Ahead Logging (WAL)", url: "https://www.postgresql.org/docs/16/wal-intro.html", used_for: "log before data files; no data flush at commit" }
  - { id: PGWalConfig, title: "PostgreSQL documentation (version 16), 20.5 Write Ahead Log (settings)", url: "https://www.postgresql.org/docs/16/runtime-config-wal.html", used_for: "synchronous_commit" }
  - { id: PGStorageLayout, title: "PostgreSQL documentation (version 16), 73.1 Database File Layout", url: "https://www.postgresql.org/docs/16/storage-file-layout.html", used_for: "pg_xact holds commit status" }
  - { id: PGMonitoring, title: "PostgreSQL documentation (version 16), 28.2 The Cumulative Statistics System", url: "https://www.postgresql.org/docs/16/monitoring-stats.html", used_for: "pg_stat_activity xact_start and backend_xmin; n_dead_tup" }
  - { id: PGClientConfig, title: "PostgreSQL documentation (version 16), 20.11 Client Connection Defaults", url: "https://www.postgresql.org/docs/16/runtime-config-client.html", used_for: "idle_in_transaction_session_timeout" }
  - { id: Berenson1995, title: "H. Berenson, P. Bernstein, J. Gray, J. Melton, E. O'Neil, P. O'Neil, A Critique of ANSI SQL Isolation Levels, SIGMOD 1995 (arXiv cs/0701157)", url: "https://arxiv.org/abs/cs/0701157", used_for: "definition of Snapshot Isolation, first-committer-wins" }
  - { id: MySQLMvcc, title: "MySQL 8.4 Reference Manual, 17.3 InnoDB Multi-Versioning", url: "https://dev.mysql.com/doc/refman/8.4/en/innodb-multi-versioning.html", used_for: "undo logs, rollback segment, purge" }
  - { id: SQLiteIsolation, title: "SQLite documentation, Isolation In SQLite (page read 25 November 2026)", url: "https://www.sqlite.org/isolation.html", used_for: "snapshot isolation in WAL mode, one writer at a time" }
  - { id: SQLiteWal, title: "SQLite documentation, Write-Ahead Logging (page read 25 November 2026)", url: "https://www.sqlite.org/wal.html", used_for: "readers do not block writers in WAL mode" }
checked: 2026-11-25
---
## In brief

Picture a shared recipe binder in a restaurant kitchen. Nobody ever erases a card. To change a recipe, a cook writes a new card and stamps the old one "replaced at 10:42". When another cook sits down to work, she notes the time and uses, for each recipe, the newest card that was already finished at that moment. A cook who is still writing a new card at 10:42 is invisible to her: she never sees a half-written card.

A database that uses **multiversion concurrency control (MVCC)** works the same way. An update does not overwrite a row. It writes a new version of the row and marks the old one as replaced. Every transaction reads from a **snapshot**, a fixed view of which other transactions had finished at some moment. Because readers and writers touch different versions, a reader never waits for a writer, and a writer never waits for a reader. Two writers of the same row still have to take turns.

Three things follow, and this lecture teaches each of them. A rolled-back transaction needs no undo work, because its new versions are simply never visible. A long-open transaction is expensive, because the cook who sat down at 10:42 forces the kitchen to keep every card that was current at 10:42. And somebody must throw away the old cards, which in PostgreSQL is the job of `VACUUM`.

Where the analogy breaks: the binder uses wall-clock time, but the database uses transaction numbers and a list of who was still working, because "at 10:42" is ambiguous when many transactions overlap. And the cleanup is not free: the old cards occupy real pages until something removes them.

## 1. What a transaction promises

A **transaction** groups statements into one unit. The PostgreSQL tutorial puts it in one sentence: a transaction "bundles multiple steps into a single, all-or-nothing operation. The intermediate states between the steps are not visible to other concurrent transactions, and if some failure occurs that prevents the transaction from completing, then none of the steps affect the database at all" [PGTutorial]. The first-wave lecture on transaction boundaries used this property. Here we ask how it is built.

The script below moves 80 from account 1, which holds 50, to account 2. It credits account 2 first and debits account 1 second. The debit breaks a `CHECK (balance >= 0)` rule. All numbers in this lecture come from real runs on PostgreSQL 16.2 (a Windows build). Set `DSN` to any PostgreSQL 16 server; the `pgserver` Python package gives you one.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
psycopg.connect(DSN, autocommit=True).execute("CREATE SCHEMA IF NOT EXISTS mv")   # the course schema
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = mv")
db.execute("DROP TABLE IF EXISTS acct")
db.execute("CREATE TABLE acct (id int PRIMARY KEY, balance int CHECK (balance >= 0))")
db.execute("INSERT INTO acct VALUES (1, 50), (2, 0)")
balances = lambda: db.execute("SELECT id, balance FROM acct ORDER BY id").fetchall()
xid = lambda: db.execute("SELECT pg_current_xact_id_if_assigned()").fetchone()[0]

# Move 80 from account 1 (which has 50): credit first, then debit. The debit breaks the CHECK rule.
db.execute("BEGIN")
print("xid after BEGIN, before any write:", xid())
db.execute("SELECT * FROM acct")
print("xid after a plain SELECT:        ", xid())
db.execute("UPDATE acct SET balance = balance + 80 WHERE id = 2")
print("xid after the first UPDATE:       assigned" if xid() is not None else "no xid")
print("inside the transaction:", balances())
try:
    db.execute("UPDATE acct SET balance = balance - 80 WHERE id = 1")
except psycopg.Error as e:
    print("second UPDATE failed:", e.sqlstate, e.diag.message_primary)
    print("transaction state:", db.info.transaction_status.name)
    try:
        db.execute("SELECT 1")
    except psycopg.Error as e2:
        print("next statement:", e2.sqlstate, e2.diag.message_primary)
db.execute("ROLLBACK")
print("after ROLLBACK:", balances())
```

Output:

```text
xid after BEGIN, before any write: None
xid after a plain SELECT:         None
xid after the first UPDATE:       assigned
inside the transaction: [(1, 50), (2, 80)]
second UPDATE failed: 23514 new row for relation "acct" violates check constraint "acct_balance_check"
transaction state: INERROR
next statement: 25P02 current transaction is aborted, commands ignored until end of transaction block
after ROLLBACK: [(1, 50), (2, 0)]
```

Four things are worth reading in that output.

First, no transaction id exists until the transaction writes. A plain `SELECT` does not consume one (`pg_current_xact_id_if_assigned()` returned `None`), and the first `UPDATE` assigned one. Read-only transactions are cheap for this reason.

Second, inside the transaction the credit is visible: account 2 shows 80. A transaction always sees its own writes.

Third, when the debit fails, the transaction is not merely "one statement failed". It is dead. The state is `INERROR`, and the next statement fails with `25P02` and the message that commands are ignored until the end of the transaction block. The only way out is `ROLLBACK`. Application code that catches an error from one statement and carries on with the next will see this error, not the data it wanted.

Fourth, after the rollback the credit has vanished: balances are back to 50 and 0. The credit had really been written. Section 5 shows what "vanished" means in the table.

A transaction is usually described with four letters, ACID: atomic (all or nothing), consistent (the rules you declared hold at commit), isolated (concurrent transactions do not see each other's intermediate states) and durable (a committed transaction survives a crash). Atomicity is this section. Isolation is the rest of the lecture and the next one. Durability is Section 3.

## 2. An update writes a new version

PostgreSQL stores each row version with a small header. Two fields of the header are exposed as columns you can select. `xmin` is "the identity (transaction ID) of the inserting transaction for this row version", and `xmax` is "the identity (transaction ID) of the deleting transaction, or zero for an undeleted row version" [PGSysCols]. A third, `ctid`, is "the physical location of the row version within its table", which changes when the row is updated [PGSysCols]. A **row version** is "an individual state of a row; each update of a row creates a new row version for the same logical row" [PGSysCols].

So an `UPDATE` does two things to the table. It writes a new version with `xmin` set to the updater's transaction id. And it sets `xmax` on the old version to the same id. Nothing is overwritten. The next script shows it with three sessions. Session A opens a transaction at Repeatable Read and reads. Session B updates the row and commits. Then A reads again, and a new session C reads.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
def session():
    s = psycopg.connect(DSN, autocommit=True)       # autocommit: we send BEGIN and COMMIT ourselves
    s.execute("SET search_path = mv")
    return s

boot = psycopg.connect(DSN, autocommit=True)
boot.execute("DROP SCHEMA IF EXISTS mv CASCADE")
boot.execute("CREATE SCHEMA mv")
boot.execute("CREATE TABLE mv.accounts (id int PRIMARY KEY, balance int)")
boot.execute("INSERT INTO mv.accounts VALUES (1, 100)")
print(boot.execute("SHOW server_version").fetchone()[0])
a, b, c = session(), session(), session()

base = int(boot.execute("SELECT xmin::text FROM mv.accounts").fetchone()[0])   # the INSERT's transaction id
def rel(x):                                         # show transaction ids relative to the INSERT, so runs compare
    x = int(x)
    return "0" if x == 0 else "X" if x == base else f"X+{x - base}"

def look(s, who, note):
    xmin, xmax, ctid, bal = s.execute("SELECT xmin, xmax, ctid, balance FROM accounts WHERE id = 1").fetchone()
    snap = ":".join(",".join(rel(v) for v in part.split(",") if v)
                    for part in s.execute("SELECT pg_current_snapshot()::text").fetchone()[0].split(":"))
    print(f"{who} {note:24} balance={bal:3} xmin={rel(xmin):4} xmax={rel(xmax):4} ctid={ctid}  snapshot={snap}")

a.execute("BEGIN ISOLATION LEVEL REPEATABLE READ")
look(a, "A", "first read")
b.execute("UPDATE accounts SET balance = 70 WHERE id = 1")                # B: its own transaction, commits at once
print("B updated the row and committed")
look(a, "A", "second read, same txn")
look(c, "C", "a new session")
a.execute("COMMIT")
look(a, "A", "after COMMIT, new txn")
```

Output:

```text
16.2
A first read               balance=100 xmin=X    xmax=0    ctid=(0,1)  snapshot=X+1:X+1:
B updated the row and committed
A second read, same txn    balance=100 xmin=X    xmax=X+1  ctid=(0,1)  snapshot=X+1:X+1:
C a new session            balance= 70 xmin=X+1  xmax=0    ctid=(0,2)  snapshot=X+2:X+2:
A after COMMIT, new txn    balance= 70 xmin=X+1  xmax=0    ctid=(0,2)  snapshot=X+2:X+2:
```

Transaction ids are printed relative to `X`, the id of the transaction that inserted the row, because the absolute numbers differ from run to run. B's update was transaction `X+1`.

Look at the second line. Session A reads the same row twice in one transaction and gets balance 100 both times. But the second time the row it sees has `xmax = X+1`. A is reading the old version, the one B replaced, and B's stamp is already on it. A still sees it because, as far as A's snapshot is concerned, `X+1` has not committed. Session C's snapshot was taken later. It sees `X+1` as committed, so it skips the old version and reads the new one at `ctid (0,2)`.

![[diagram: 03-row-versions | The two physical versions of one account row. Session A, whose snapshot predates the update, reads the old version. Session C reads the new one. Neither waited for session B.]]

The manual notes the consequence: `xmax` "is possible ... to be nonzero in a visible row version. That usually indicates that the deleting transaction hasn't committed yet, or that an attempted deletion was rolled back" [PGSysCols]. This is the first surprise to expect when you read system columns. A nonzero `xmax` does not mean the row is deleted. It means some transaction has claimed to delete it, and whether that claim counts depends on who is looking.

> **Common mistake.** Using `ctid` as a row identifier. It is a position, and an update gives the row a new one, as the output shows: (0,1) became (0,2). Use the primary key.

## 3. Commit, the log, and what durable costs

A **commit** is a record. When a transaction commits, PostgreSQL writes a commit record to the write-ahead log (WAL) and marks the transaction as committed in a commit-status store. The data directory has a subdirectory called `pg_xact`, which holds "transaction commit status data" [PGStorageLayout]. That is where a visibility check ends up looking when it needs to know whether transaction `X+1` committed. The function `pg_xact_status` reports it from SQL: "in progress, committed, or aborted" [PGFuncInfo].

The log comes first. The manual states the central rule of write-ahead logging: "changes to data files (where tables and indexes reside) must be written only after those changes have been logged, that is, after WAL records describing the changes have been flushed to permanent storage" [PGWalIntro]. Because of this rule, a commit does not need to write the table pages. It needs the log records flushed. By default `synchronous_commit` is `on`, and "the local behavior of all non-off modes is to wait for local flush of WAL to disk". With `off`, "there is no waiting, so there can be a delay between when success is reported to the client and when the transaction is later guaranteed to be safe against a server crash" [PGWalConfig]. The manual also says that turning it off "does not create any risk of database inconsistency": a crash may lose recent transactions, but the database is as if they had been aborted cleanly [PGWalConfig].

The block measures what that wait costs. It commits 300 one-row transactions with each setting, then inserts 300 rows in a single transaction.

```python
import os, time, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
psycopg.connect(DSN, autocommit=True).execute("CREATE SCHEMA IF NOT EXISTS mv")   # the course schema
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = mv")
db.execute("DROP TABLE IF EXISTS c"); db.execute("CREATE TABLE c (n int)")
print("wal_sync_method =", db.execute("SHOW wal_sync_method").fetchone()[0], "| fsync =", db.execute("SHOW fsync").fetchone()[0])
for setting in ["on", "off"]:
    db.execute(f"SET synchronous_commit = {setting}")
    t = time.perf_counter()
    for i in range(300):
        db.execute("INSERT INTO c VALUES (%s)", (i,))          # autocommit: 300 transactions of one row
    per = 1000 * (time.perf_counter() - t) / 300
    print(f"synchronous_commit = {setting:3}: {per:.2f} ms per committed transaction")
t = time.perf_counter()
db.execute("BEGIN")
for i in range(300):
    db.execute("INSERT INTO c VALUES (%s)", (i,))
db.execute("COMMIT")
print(f"300 rows in one transaction:  {1000 * (time.perf_counter() - t):.2f} ms in total")
```

Output:

```text
wal_sync_method = open_datasync | fsync = on
synchronous_commit = on : 0.15 ms per committed transaction
synchronous_commit = off: 0.05 ms per committed transaction
300 rows in one transaction:  11.11 ms in total
```

On this machine, with the default `fsync` on and the Windows default flush method shown, a committed one-row transaction took about 0.15 ms with `synchronous_commit = on` and about 0.05 ms with `off`: roughly three times as long, for the flush. The 300 rows in one transaction took about 11 to 15 ms in total, a few hundredths of a millisecond per row, because the flush happens once. These timings are machine-specific, and this machine has a fast disk. The shape is what matters: the cost of durability is per commit, so batching rows into fewer transactions amortizes it. The price of batching is a bigger unit of failure and longer-held locks, which is why Section 6 and the first-wave lecture draw boundaries around what must be atomic.

## 4. A snapshot is a rule about transaction ids

A **snapshot** is how a transaction decides whose work it may see. PostgreSQL's manual states the idea for the whole system: "each SQL statement sees a snapshot of data (a database version) as it was some time ago, regardless of the current state of the underlying data" [PGMvccIntro]. What decides "some time ago" is the isolation level. At Read Committed (the default), "a SELECT query ... sees only data committed before the query began" [PGIsolation]. At Repeatable Read and Serializable, "all statements of the current transaction can only see rows committed before the first query or data-modification statement was executed in this transaction" [PGSetTransaction].

Note the wording "first query", not "BEGIN". The snapshot is taken lazily. This block shows it, with a reader that issues `BEGIN` and then waits while a writer commits.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
psycopg.connect(DSN, autocommit=True).execute("CREATE SCHEMA IF NOT EXISTS mv")   # the course schema
def session():
    s = psycopg.connect(DSN, autocommit=True)
    s.execute("SET search_path = mv")
    return s
r, w = session(), session()
w.execute("DROP TABLE IF EXISTS ev"); w.execute("CREATE TABLE ev (id int)"); w.execute("INSERT INTO ev VALUES (1)")
count = lambda s: s.execute("SELECT count(*) FROM ev").fetchone()[0]

r.execute("BEGIN ISOLATION LEVEL REPEATABLE READ")      # BEGIN alone takes no snapshot
w.execute("INSERT INTO ev VALUES (2)")                   # committed after BEGIN, before the first statement
print("first read after BEGIN sees", count(r), "rows")   # the snapshot is taken now
w.execute("INSERT INTO ev VALUES (3)")
print("second read, same transaction sees", count(r), "rows")
r.execute("COMMIT")
```

Output:

```text
first read after BEGIN sees 2 rows
second read, same transaction sees 2 rows
```

The reader's `BEGIN` came before the writer's insert of row 2, yet the reader's first read sees 2 rows. Row 3, inserted after that first read, stays invisible. The database took the snapshot at the first statement. This matches Berenson and his co-authors' original definition of snapshot isolation, in which the start time "may be any time before the transaction's first Read" [Berenson1995]. In practice it means that a connection pool that issues `BEGIN` early and runs its first query late does not get a snapshot as old as you might think.

The snapshot is a small data structure. `pg_current_snapshot()` returns text of the form `xmin:xmax:xip_list`, and the manual defines the parts [PGFuncInfo]:

- **xmin**: the lowest transaction id that was still active. "All transaction IDs less than xmin are either committed and visible, or rolled back and dead."
- **xmax**: one past the highest completed transaction id. "All transaction IDs greater than or equal to xmax had not yet completed as of the time of the snapshot, and thus are invisible."
- **xip_list**: the transactions in progress at that moment. A transaction id with `xmin <= X < xmax` that is not in the list "was already completed at the time of the snapshot, and thus is either visible or dead according to its commit status."

The last clause is important. The snapshot says only whether a transaction had *finished*. Whether its work counts still depends on the commit status: committed work is visible, aborted work is dead. The next block makes three transactions with the three different fates and asks PostgreSQL, through `pg_visible_in_snapshot`, what the snapshot says about each. It also applies the documented rule in Python and checks that the two agree.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
def session():
    return psycopg.connect(DSN, autocommit=True)

t1, t2, reader, t3 = session(), session(), session(), session()
xid = lambda s: int(s.execute("SELECT pg_current_xact_id()::text::bigint").fetchone()[0])
for s in (t1, t2, t3):
    s.execute("BEGIN")
x1, x2 = xid(t1), xid(t2)                    # T1 and T2 get transaction ids
t2.execute("COMMIT")                         # T2 finishes before the reader looks
reader.execute("BEGIN ISOLATION LEVEL REPEATABLE READ")
reader.execute("SELECT 1")                   # the snapshot is taken by the first statement, not by BEGIN
snap = reader.execute("SELECT pg_current_snapshot()::text").fetchone()[0]
x3 = xid(t3)                                 # T3 gets its id after the snapshot
t3.execute("COMMIT"); t1.execute("COMMIT")   # both commit later; the reader's snapshot does not change
show = lambda x: f"T1+{x - x1}" if x != x1 else "T1"      # print ids relative to T1, so runs compare
print("snapshot xmin:xmax:xip =", ":".join(",".join(show(int(v)) for v in p.split(",") if v) for p in snap.split(":")))
lo, hi, xip = snap.split(":")
xip = {int(v) for v in xip.split(",") if v}

def rule(x):                                 # the documented rule for "completed before the snapshot"
    if x < int(lo): return "older than xmin"
    if x >= int(hi): return "at or above xmax: not yet started"
    return "in the xip list: in progress" if x in xip else "between xmin and xmax, not in the list: completed"

for name, x in [("T2 (committed before)", x2), ("T1 (open at snapshot)", x1), ("T3 (began after)", x3)]:
    vis = reader.execute("SELECT pg_visible_in_snapshot(%s::text::xid8, %s::pg_snapshot)", (x, snap)).fetchone()[0]
    print(f"{name:22} xid {show(x):4}: pg_visible_in_snapshot = {vis!s:5}  rule: {rule(x)}")
    assert vis == (rule(x) in ("older than xmin", "between xmin and xmax, not in the list: completed"))
```

Output:

```text
snapshot xmin:xmax:xip = T1:T1+2:T1
T2 (committed before)  xid T1+1: pg_visible_in_snapshot = True   rule: between xmin and xmax, not in the list: completed
T1 (open at snapshot)  xid T1  : pg_visible_in_snapshot = False  rule: in the xip list: in progress
T3 (began after)       xid T1+2: pg_visible_in_snapshot = False  rule: at or above xmax: not yet started
```

T1 and T2 got ids first. T2 committed, then the reader took its snapshot while T1 was still open, then T3 got an id. The snapshot is `T1:T1+2:T1`: the lowest active id is T1, the next id to be assigned is `T1+2`, and the in-progress list is just T1. T2 lies between xmin and xmax and is not in the list, so it is finished. T1 is in the list, so it is in progress. T3 is at or above xmax, so it had not started. T1 and T3 then committed, and nothing about the snapshot changed.

![[diagram: 03-snapshot-line | A snapshot as a line of transaction ids. Finished work between xmin and xmax is visible, work in the in-progress list is not, and anything at or above xmax had not started.]]

An important fact hides in this design. The snapshot never needs to list the finished transactions. It lists only the small set of transactions that were active, plus two bounds. That keeps a snapshot small however many transactions have run.

## 5. The visibility rule, and why rollback is cheap

Now the rule that every read applies to every row version it meets. A version is visible to a snapshot when two things hold. Its creator, `xmin`, is visible: either it is the reader's own transaction, or it finished and committed before the snapshot. And it has not been deleted for this reader: either `xmax` is unset, or the transaction in `xmax` aborted, or it is not visible to the snapshot (still running, or committed after the snapshot). This is the whole of the logic, simplified. Real PostgreSQL also handles subtransactions, command ids within a transaction and several kinds of locks stored in `xmax`.

![[diagram: 03-visibility-rule | The decision for one row version. If the snapshot does not see the creating transaction, the version is invisible. If the snapshot sees a committed deleting transaction, it is invisible. Otherwise it is visible.]]

An aborted transaction needs no special cleanup for this rule to work. Its versions have an `xmin` that never counts as committed, so nobody sees them. The old version it tried to replace has an `xmax` that never counts as committed, so that stamp is ignored. The next block shows this with a transaction that updates a row and rolls back.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
psycopg.connect(DSN, autocommit=True).execute("CREATE SCHEMA IF NOT EXISTS mv")   # the course schema
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = mv")
db.execute("DROP TABLE IF EXISTS t")
db.execute("CREATE TABLE t (id int PRIMARY KEY, v int)")
db.execute("INSERT INTO t VALUES (1, 0)")
base = int(db.execute("SELECT xmin::text FROM t").fetchone()[0])
def show(note):
    xmin, xmax, ctid, v = db.execute("SELECT xmin, xmax, ctid, v FROM t").fetchone()
    print(f"{note:34} v={v} xmin=X+{int(xmin) - base} xmax={'0' if int(xmax) == 0 else 'X+' + str(int(xmax) - base)} ctid={ctid}")

show("after the INSERT")
db.execute("BEGIN"); db.execute("UPDATE t SET v = 1")
xid = int(db.execute("SELECT pg_current_xact_id()::text").fetchone()[0])
print(f"inside the transaction, X+{xid - base} wrote a new version; it now rolls back")
db.execute("ROLLBACK")
show("after ROLLBACK")
print("status of X+%d:" % (xid - base), db.execute("SELECT pg_xact_status(%s::text::xid8)", (xid,)).fetchone()[0])
db.execute("UPDATE t SET v = 2")
show("after a committed UPDATE")
```

Output:

```text
after the INSERT                   v=0 xmin=X+0 xmax=0 ctid=(0,1)
inside the transaction, X+1 wrote a new version; it now rolls back
after ROLLBACK                     v=0 xmin=X+0 xmax=X+1 ctid=(0,1)
status of X+1: aborted
after a committed UPDATE           v=2 xmin=X+2 xmax=0 ctid=(0,3)
```

After the `ROLLBACK`, the row is visible again at its original position, `ctid (0,1)`, and the value is back to 0. But its `xmax` still reads `X+1`. The rolled-back transaction's stamp is still on the old version. The status of `X+1` is `aborted`, so the stamp is ignored. The aborted transaction's new version still sits at `(0,2)`, invisible and waiting to be cleaned up, and the next committed update had to go to `(0,3)`. This explains the manual's phrase "an attempted deletion was rolled back" [PGSysCols].

The design choice is stark. A system with an undo log must, on rollback, walk back through the log and restore old values. PostgreSQL does nothing at rollback except mark the transaction aborted. The cost moves to later: the dead version occupies space until `VACUUM` removes it. Section 8 and Section 9 return to this trade.

## 6. Readers do not wait; writers wait for writers

The next block puts the claim "reading never blocks writing and writing never blocks reading" [PGMvccIntro] under a clock. Session A updates a row and holds its transaction open. Session B reads the row. Session C tries to update the same row. The script lets C wait half a second, asks `pg_locks` what C is waiting on, then lets A commit.

```python
import os, threading, time, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
def session():
    s = psycopg.connect(DSN, autocommit=True)
    s.execute("SET search_path = mv")
    return s

a, b, c = session(), session(), session()
a.execute("UPDATE accounts SET balance = 100 WHERE id = 1")          # start from a known balance
a.execute("BEGIN")
a.execute("UPDATE accounts SET balance = balance - 30 WHERE id = 1")   # A holds an uncommitted change

t = time.perf_counter()
seen = b.execute("SELECT balance FROM accounts WHERE id = 1").fetchone()[0]
print(f"reader B saw balance {seen} after {1000 * (time.perf_counter() - t):.1f} ms, while A's change is uncommitted")

waited = {}
def writer():
    t0 = time.perf_counter()
    c.execute("UPDATE accounts SET balance = balance - 10 WHERE id = 1")   # same row as A: must wait for A
    waited["s"] = time.perf_counter() - t0
th = threading.Thread(target=writer); th.start()
time.sleep(0.5)
print("writer C is waiting on:", a.execute(
    "SELECT locktype, mode, granted FROM pg_locks WHERE pid = %s AND NOT granted", (c.info.backend_pid,)).fetchall())
a.execute("COMMIT")                                                   # A finishes; C may go on
th.join()
print(f"writer C waited {waited['s']:.2f} s; final balance =",
      b.execute("SELECT balance FROM accounts WHERE id = 1").fetchone()[0], "(100 - 30 - 10)")
```

Output:

```text
reader B saw balance 100 after 1.4 ms, while A's change is uncommitted
writer C is waiting on: [('transactionid', 'ShareLock', False)]
writer C waited 0.50 s; final balance = 60 (100 - 30 - 10)
```

The reader got the old balance in about a millisecond, with A's change uncommitted. The second writer, C, waited the full half second and was blocked on a lock of type `transactionid`: it was waiting for transaction A to finish. When A committed, C's update ran against A's new version. The final balance was 60: 100, minus A's 30, minus C's 10. Nothing was lost, because the second writer's `UPDATE` re-read the row after the first committed. The manual's term is that row-level locks "do not affect data querying; they block only writers and lockers to the same row" [PGLocking].

How does C know A holds the row? Through the same `xmax` field. C finds the current version, sees an `xmax` belonging to a transaction that is still running, and waits for that transaction. The stamp lives in the row itself. The manual says why that matters: "PostgreSQL doesn't remember any information about modified rows in memory, so there is no limit on the number of rows locked at one time. However, locking a row might cause a disk write" [PGLocking]. The next block shows the stamp.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
psycopg.connect(DSN, autocommit=True).execute("CREATE SCHEMA IF NOT EXISTS mv")   # the course schema
def session():
    s = psycopg.connect(DSN, autocommit=True)
    s.execute("SET search_path = mv")
    return s
a, b, reader = session(), session(), session()
a.execute("DROP TABLE IF EXISTS lk"); a.execute("CREATE TABLE lk (id int PRIMARY KEY, v int)"); a.execute("INSERT INTO lk VALUES (1, 0)")
base = int(a.execute("SELECT xmin::text FROM lk").fetchone()[0])
rel = lambda x: "0" if int(x) == 0 else f"X+{int(x) - base}"
def peek(note):
    xmin, xmax, ctid, v = reader.execute("SELECT xmin, xmax, ctid, v FROM lk").fetchone()
    print(f"{note:40} v={v} xmin={rel(xmin)} xmax={rel(xmax)} ctid={ctid}")

peek("fresh row")
a.execute("BEGIN"); a.execute("SELECT * FROM lk WHERE id = 1 FOR UPDATE")
print("A locked the row, then A is transaction X+%d" % (int(a.execute("SELECT pg_current_xact_id()::text").fetchone()[0]) - base))
peek("another session reads while A holds it")
a.execute("ROLLBACK")
peek("after A rolls back")

a.execute("BEGIN"); b.execute("BEGIN")
a.execute("SELECT * FROM lk FOR SHARE"); b.execute("SELECT * FROM lk FOR SHARE")
mx = reader.execute("SELECT xmax FROM lk").fetchone()[0]
members = reader.execute("SELECT xid::text::bigint, mode FROM pg_get_multixact_members(%s::text::xid)", (mx,)).fetchall()
print("two sessions share-locked the row; xmax now names a group of", len(members), "transactions:",
      sorted((rel(x), m) for x, m in members))
a.execute("COMMIT"); b.execute("COMMIT")
```

Output:

```text
fresh row                                v=0 xmin=X+0 xmax=0 ctid=(0,1)
A locked the row, then A is transaction X+1
another session reads while A holds it   v=0 xmin=X+0 xmax=X+1 ctid=(0,1)
after A rolls back                       v=0 xmin=X+0 xmax=X+1 ctid=(0,1)
two sessions share-locked the row; xmax now names a group of 2 transactions: [('X+2', 'sh'), ('X+3', 'sh')]
```

A `SELECT ... FOR UPDATE` changes no data, yet another session sees `xmax = X+1` on an unchanged row, `ctid` and value as before. After A rolled back, the stamp stayed and the row was still visible, as in Section 5. When two sessions share-locked the row (`FOR SHARE`), `xmax` could no longer hold one transaction id. It held the id of a **multixact**, a group, and `pg_get_multixact_members` listed the two member transactions with their `sh` (share) mode. So `xmax` names the transaction that deleted this version, or a transaction or group that has locked it. The visibility rule of Section 5 has to tell these cases apart, which is why the real rule is longer than the toy version.

## 7. What the isolation level changes

Everything so far has one moving part: when the snapshot is taken. That is the main difference between the two snapshot-based levels.

| Level | Snapshot | What a second read can show |
|---|---|---|
| Read Committed | one per statement | other transactions' commits that arrived in between |
| Repeatable Read | one per transaction, at its first statement | nothing new from others |

This is why session A's second read in Section 2 returned the old balance. Had A been at Read Committed, its second statement would have taken a new snapshot, in which `X+1` is finished, and returned 70. Lecture 4 reproduces each anomaly this allows, and the first-wave lecture ran the simplest case.

What the snapshot cannot do is arbitrate two writers. If A and B both read balance 100 under Repeatable Read and both write, the snapshot gives both the old value and neither notices. PostgreSQL's rule is that "a repeatable read transaction cannot modify or lock rows changed by other transactions after the repeatable read transaction began", and the transaction that tries gets `could not serialize access due to concurrent update`, which the application must handle by "retry[ing] the whole transaction from the beginning" [PGIsolation]. Berenson and his co-authors describe a different rule for the same isolation idea: *first-committer-wins*, where a transaction aborts at commit time if a concurrent committed transaction wrote data it also wrote [Berenson1995]. PostgreSQL detects the conflict at the first write, not at commit. The outcome (one winner) is the same, but the loser finds out earlier.

## 8. Cleaning up: VACUUM and the horizon

An update leaves a dead version behind. The manual: "an UPDATE or DELETE of a row does not immediately remove the old version of the row. This approach is necessary to gain the benefits of multiversion concurrency control: the row version must not be deleted while it is still potentially visible to other transactions" [PGVacuum]. `VACUUM` removes dead versions in tables and indexes "and marks the space available for future reuse". It "will not return the space to the operating system" except in a special case at the end of a table [PGVacuum]. Some cleanup also happens without `VACUUM`: heap-only tuples allow old versions to "be completely removed during normal operation, including SELECTs" [PGHot]. Lecture 2 explained when an update qualifies.

When is a version no longer needed? A version is removable only if no open snapshot could still need it. The oldest open snapshot sets the **horizon**. Any version that was current at the horizon must stay. This block measures that. A table of 20,000 rows is updated three times per row, vacuumed, and updated three more times, once with no old reader around and once with an old reader that opened a Repeatable Read transaction before the updates and never closed it. Autovacuum is off for the table so that the run is repeatable.

```python
import os, re, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
psycopg.connect(DSN, autocommit=True).execute("CREATE SCHEMA IF NOT EXISTS mv")   # the course schema
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = mv")
N = 20_000
pages = lambda: db.execute("SELECT pg_relation_size('churn') / 8192").fetchone()[0]

def vacuum():
    notes = []
    keep = lambda d: notes.append(d.message_primary)
    db.add_notice_handler(keep)
    db.execute("VACUUM (VERBOSE) churn")
    db.remove_notice_handler(keep)
    line = next(n for n in notes if "tuples:" in n)
    m = re.search(r"tuples: (\d+) removed, (\d+) remain, (\d+) are dead but not yet removable", line)
    return f"VACUUM removed {int(m[1]):6,}, kept {int(m[2]):6,} ({int(m[3]):6,} dead but not removable), {pages()} pages"

def update_all(times):
    for _ in range(times):
        db.execute("UPDATE churn SET n = n + 1")                # one new version of every row, each time

for case in ["no old reader", "old reader open"]:
    db.execute("DROP TABLE IF EXISTS churn")
    db.execute("CREATE TABLE churn (id int PRIMARY KEY, n int) WITH (autovacuum_enabled = false)")
    db.execute(f"INSERT INTO churn SELECT g, 0 FROM generate_series(1, {N}) g")
    print(f"{case:16} {N:,} rows in {pages()} pages")
    old = None
    if case == "old reader open":
        old = psycopg.connect(DSN, autocommit=True)            # started before the updates, still open
        old.execute("BEGIN ISOLATION LEVEL REPEATABLE READ")
        old.execute("SELECT count(*) FROM mv.churn")
    update_all(3)
    print(f"{'':16} 3 updates of every row: {pages()} pages; {vacuum()}")
    update_all(3)
    print(f"{'':16} 3 more updates:         {pages()} pages")
    if old:
        old.execute("COMMIT")
        print(f"{'':16} the reader commits;      {vacuum()}")
```

Output:

```text
no old reader    20,000 rows in 89 pages
                 3 updates of every row: 354 pages; VACUUM removed 20,000, kept 20,000 (     0 dead but not removable), 354 pages
                 3 more updates:         354 pages
old reader open  20,000 rows in 89 pages
                 3 updates of every row: 354 pages; VACUUM removed      0, kept 80,000 (60,000 dead but not removable), 354 pages
                 3 more updates:         620 pages
                 the reader commits;      VACUUM removed 120,000, kept 20,000 (     0 dead but not removable), 620 pages
```

Start with the left half. Each full-table update writes 20,000 new versions, so after three updates there are four versions of every row, and the table has grown from 89 pages to 354, about four times. With no old reader, `VACUUM` removed 20,000 versions and found nothing it had to keep; the other dead versions had been cleaned during the updates themselves (my reading of the numbers, in line with the manual's account of in-normal-operation removal [PGHot]). After that, three more updates reused the freed space and the table stayed at 354 pages.

With the old reader open, `VACUUM` removed nothing: it kept 80,000 versions, of which 60,000 were "dead but not yet removable". The old reader's snapshot might still need them. Three more updates found no reusable space, and the table grew to 620 pages, about seven times its original size. When the reader committed, the next `VACUUM` removed 120,000 versions at once. But the table stayed at 620 pages: the space is reusable, not returned. So one forgotten open transaction costs real, lasting disk space and slower scans.

![[diagram: 03-vacuum-horizon | After six updates of every row, the table has 354 pages when no old reader is open and 620 when an old reader has held its snapshot since before the updates.]]

The manual says the same thing about idle sessions: "an open transaction prevents vacuuming away recently-dead tuples that may be visible only to this transaction; so remaining idle for a long time can contribute to table bloat" [PGClientConfig]. Section 10 shows how to find such a transaction.

There is a second reason for periodic vacuuming. Transaction ids are 32-bit numbers, and "in a long-lived database it is possible for transaction IDs to wrap around" [PGSysCols]. The manual explains that ids are compared with modulo-2^32 arithmetic, so that for every id there are two billion older and two billion newer ones. To keep old rows from appearing to be in the future, "it is necessary to vacuum every table in every database at least once every two billion transactions", because `VACUUM` marks rows as **frozen**: inserted so long ago that every present and future transaction sees them [PGVacuum]. Autovacuum normally does this. A table that never gets vacuumed has the cleanup problem of this section and, eventually, a worse one.

## 9. Three ways to keep old versions

PostgreSQL's answer, keeping old versions in the table, is one design. The other two common designs in the manuals I opened are different.

![[diagram: 03-version-homes | Where old row versions live. PostgreSQL keeps them in the table next to the new one and uses VACUUM. InnoDB keeps the newest version in the row and earlier versions in an undo log. SQLite in WAL mode keeps changes in a log that readers see up to their start point.]]

**MySQL 8.4 InnoDB.** "InnoDB is a multi-version storage engine. It keeps information about old versions of changed rows to support transactional features such as concurrency and rollback. This information is stored in undo tablespaces in a data structure called a rollback segment" [MySQLMvcc]. Each row carries a transaction id (`DB_TRX_ID`) and a roll pointer (`DB_ROLL_PTR`) to an undo record, "[i]f the row was updated, the undo log record contains the information necessary to rebuild the content of the row before it was updated" [MySQLMvcc]. So the clustered-index row is the newest version, updated in place, and an older reader rebuilds its version from the undo log. Rollback uses the same log: InnoDB "uses the information in the rollback segment to perform the undo operations needed in a transaction rollback" [MySQLMvcc], which is real work, unlike in PostgreSQL. Update undo logs "can be discarded only after there is no transaction present for which InnoDB has assigned a snapshot that in a consistent read could require" them [MySQLMvcc]. This is the same horizon rule with a different victim: the manual says to "commit transactions regularly, including transactions that issue only consistent reads", otherwise "the rollback segment may grow too big". The removal of deleted rows is called a purge.

**SQLite.** SQLite allows one writer at a time: "There can only be a single writer at a time to an SQLite database" and "all transactions in SQLite show 'serializable' isolation" (with a shared-cache exception) [SQLiteIsolation]. In WAL mode, "readers do not block writers and a writer does not block readers" [SQLiteWal]. A reader "continues to see an unchanging 'snapshot' of the database file as it existed at the moment in time when the read transaction started" [SQLiteIsolation]. So SQLite also reads from a snapshot, but its concurrency is one writer, not many.

I ran PostgreSQL only. The InnoDB and SQLite descriptions are what their manuals say. For a decision between them, the trade is: PostgreSQL makes rollback free and pays in vacuum; InnoDB makes rollback cost work and pays in undo space and purge; each has a long-transaction problem with its own symptom.

## 10. A toy MVCC, checked against PostgreSQL

The rules above are small enough to write down. The script below implements a toy store with the structure of Sections 2 to 7: a list of row versions with `xmin` and `xmax`, a record of which transaction committed in which order, a `visible` rule, and the first-writer-wins check of Section 7. It has no disk, no locks and no vacuum. Then it runs 300 random schedules of three interleaved transactions against both the toy and PostgreSQL, at each of Read Committed and Repeatable Read, and compares every read, every row count and every error. Statements that would block in PostgreSQL (a second writer on a row an open transaction has changed) are skipped in both, since the harness is single-threaded.

```python
import os, random, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")

class Toy:
    """A toy MVCC store: row versions (key, value, xmin, xmax) plus a record of who committed when."""
    def __init__(self, rows):
        self.versions = [dict(k=k, val=v, xmin=0, xmax=None) for k, v in rows]
        self.commit_no = {0: 0}                 # transaction -> its commit number; absent while running or aborted
        self.running, self.clock, self.next_xid = set(), 0, 1
    def begin(self):
        x = self.next_xid; self.next_xid += 1; self.running.add(x); return x
    def end(self, x, commit):
        self.running.discard(x)
        if commit: self.clock += 1; self.commit_no[x] = self.clock
    def sees(self, x, me, snap):                # was x's work finished before my snapshot, or is it my own?
        return x == me or self.commit_no.get(x, snap + 1) <= snap
    def visible(self, v, me, snap):
        return self.sees(v["xmin"], me, snap) and not (v["xmax"] is not None and self.sees(v["xmax"], me, snap))
    def read(self, me, snap):
        return sorted((v["k"], v["val"]) for v in self.versions if self.visible(v, me, snap))
    def write(self, me, snap, k, val, delete):  # returns (rows changed, outcome)
        row = next((v for v in self.versions if v["k"] == k and self.visible(v, me, snap)), None)
        if row is None:
            return 0, "ok"
        if row["xmax"] is not None and row["xmax"] != me:
            if row["xmax"] in self.running: return 0, "block"            # someone else holds the row
            if row["xmax"] in self.commit_no: return 0, "serialize"      # changed since my snapshot
        row["xmax"] = me
        if not delete: self.versions.append(dict(k=k, val=val, xmin=me, xmax=None))
        return 1, "ok"
    def insert(self, me, k, val): self.versions.append(dict(k=k, val=val, xmin=me, xmax=None))

def run(level, seed, pg):
    rnd = random.Random(seed)
    pg.execute("DROP TABLE IF EXISTS kv"); pg.execute("CREATE TABLE kv (k int PRIMARY KEY, val int)")
    pg.execute("INSERT INTO kv VALUES (1,0),(2,0),(3,0),(4,0)")
    toy = Toy([(1, 0), (2, 0), (3, 0), (4, 0)])
    conns = [psycopg.connect(DSN, autocommit=True) for _ in range(3)]
    for c in conns: c.execute("SET search_path = mv")
    ops = [[("r",), ("w",), ("w",), ("r",), ("end",)] for _ in range(3)]
    state = [dict(xid=None, snap=None, done=False) for _ in range(3)]
    stats = dict(steps=0, reads=0, blocked=0, errors=0, bad=0)
    for c in conns: c.execute(f"BEGIN ISOLATION LEVEL {level}")
    for t in range(3): state[t]["xid"] = toy.begin()
    while any(not s["done"] for s in state):
        t = rnd.choice([i for i in range(3) if not state[i]["done"]])
        s, c, op = state[t], conns[t], ops[t].pop(0)
        if op[0] == "end":                                              # commit or roll back
            commit = rnd.random() < 0.8
            c.execute("COMMIT" if commit else "ROLLBACK"); toy.end(s["xid"], commit); s["done"] = True
            continue
        if s["snap"] is None or level == "READ COMMITTED":              # the first statement takes the snapshot
            s["snap"] = toy.clock
        stats["steps"] += 1
        if op[0] == "r":
            got = c.execute("SELECT k, val FROM kv ORDER BY k").fetchall()
            stats["reads"] += 1; stats["bad"] += got != toy.read(s["xid"], s["snap"])
            continue
        k, val, kind = rnd.choice([1, 2, 3, 4]), rnd.randint(1, 99), rnd.choice(["update", "update", "delete", "insert"])
        if kind == "insert":
            k = 100 * (t + 1) + len(toy.versions)                       # a key nobody else uses
            c.execute("INSERT INTO kv VALUES (%s, %s)", (k, val)); toy.insert(s["xid"], k, val)
            continue
        n, outcome = toy.write(s["xid"], s["snap"], k, val, kind == "delete")
        if outcome == "block":
            stats["blocked"] += 1; continue                             # the real database would wait: skip in both
        try:
            cur = c.execute("DELETE FROM kv WHERE k = %s" if kind == "delete" else "UPDATE kv SET val = %s WHERE k = %s",
                            (k,) if kind == "delete" else (val, k))
            stats["bad"] += cur.rowcount != n or outcome == "serialize"
        except psycopg.errors.SerializationFailure:
            stats["errors"] += 1; stats["bad"] += outcome != "serialize"
            c.execute("ROLLBACK"); toy.end(s["xid"], False); s["done"] = True
    final = psycopg.connect(DSN, autocommit=True).execute("SELECT k, val FROM mv.kv ORDER BY k").fetchall()
    stats["bad"] += final != toy.read(-1, toy.clock)
    return stats

pg = psycopg.connect(DSN, autocommit=True)
pg.execute("CREATE SCHEMA IF NOT EXISTS mv"); pg.execute("SET search_path = mv")
for level in ["READ COMMITTED", "REPEATABLE READ"]:
    total = dict(steps=0, reads=0, blocked=0, errors=0, bad=0)
    for seed in range(300):
        for key, val in run(level, seed, pg).items(): total[key] += val
    print(f"{level:15}: 300 random schedules, {total['steps']:,} statements, {total['reads']:,} reads compared, "
          f"{total['blocked']} would-block skipped, {total['errors']} serialization failures, {total['bad']} mismatches")
```

Output:

```text
READ COMMITTED : 300 random schedules, 3,600 statements, 1,800 reads compared, 275 would-block skipped, 0 serialization failures, 0 mismatches
REPEATABLE READ: 300 random schedules, 3,516 statements, 1,734 reads compared, 269 would-block skipped, 66 serialization failures, 0 mismatches
```

In 300 schedules at each level, the toy and PostgreSQL agreed on every one of the 1,800 reads at Read Committed and the 1,734 at Repeatable Read, on every row count, and on the final table. At Repeatable Read the toy predicted all 66 serialization failures that PostgreSQL raised, and no others. This does not prove the toy is PostgreSQL. It shows that the rule of Sections 4 to 7, a snapshot per statement or per transaction and the `xmin`/`xmax` test, is enough to predict what a reader sees in this class of schedules: inserts, updates and deletes of single rows by key, reads of the whole table, and commit or rollback. The seeds are `0` to `299` and the run is deterministic; another set of seeds is another set of tests.

## Worked example

Take the three-session run of Section 2 and predict each read using only the rule.

The table has one row. Transaction `X` inserted it, so version V1 is `(balance 100, xmin X, xmax 0)`. Session A starts a Repeatable Read transaction and reads first. Its snapshot is `X+1:X+1:`, from the output: xmin is `X+1`, xmax is `X+1`, and the in-progress list is empty. A transaction id below xmin is finished. `X` is below `X+1`, and it committed, so A sees `X`.

1. **A, first read.** V1: `xmin = X` is below the snapshot's xmin, committed, so it is seen. `xmax = 0` means unset. V1 is visible. A reads 100. The output agrees.
2. **B updates and commits.** B is `X+1`. It writes V2 `(balance 70, xmin X+1, xmax 0)` at `ctid (0,2)` and stamps V1 with `xmax = X+1`.
3. **A, second read.** V1: xmin `X` is seen. `xmax = X+1` is not below A's xmin, and it is at or above A's xmax (`X+1`), so it "had not yet started" as far as A is concerned: A does not see that deletion. V1 is visible. V2: `xmin = X+1` is at or above A's xmax, so V2's creator is not seen, and V2 is invisible. A reads 100 again, from V1 with `xmax = X+1`. The output shows exactly that.
4. **C, new session.** Its snapshot is `X+2:X+2:`. V1: xmin `X` seen; `xmax = X+1` is below C's xmin and committed, so C does see the deletion, and V1 is invisible. V2: `xmin = X+1` is seen, and `xmax = 0`, so V2 is visible. C reads 70.
5. **What the cleanup needs.** V1 becomes removable once no open snapshot lacks `X+1`. A's snapshot does, so V1 stays until A ends. That is the horizon rule of Section 8, and it is why the 20,000-row table grew to 620 pages while a reader stayed open.

Each prediction took one comparison of an id with xmin and xmax. The toy of Section 10 mechanizes these four steps and found no disagreement with PostgreSQL in 600 random schedules.

## Limits and open questions

**What the toy leaves out.** It ignores subtransactions, savepoints, command ids inside one transaction, row-lock modes, multixacts, unique-key conflicts, deferred constraints, hint bits and the commit-status lookup, and it never blocks. A schedule that includes any of these is outside the evidence of Section 10. It also checks only what a reader sees and which errors appear, not performance.

**Where the numbers stop.** Page counts and version counts are deterministic and came from one run each of the scripts on a Windows build of PostgreSQL 16.2 with default settings, autovacuum disabled on the churn table, and a single client machine. The commit timings of Section 3 are machine-specific: a different disk, `fsync` setting or sync method changes them by a large factor. I did not test crash recovery, so the durability claim rests on the manual, not on my runs.

**An inference I did not confirm.** In Section 8, `VACUUM` removed 20,000 versions with no old reader, though 60,000 had been created. That the remaining 40,000 were removed during the updates by page pruning fits the manual's description of in-normal-operation removal, but I did not isolate it. Treat it as a reading of the numbers.

**Contested or open.** Which design is better, in-table versions with vacuum or undo logs with purge, depends on the workload. Systems built on either keep running at scale, and the manuals I opened state the trade-offs without a ranking. I measured only PostgreSQL. Also open to me: how the cost of checking `xmax` against the commit-status store behaves under very high transaction rates. I did not measure it.

**Established.** The visibility rule, the snapshot format, the `xmax` behavior after rollback and locking, the lazy snapshot, the dependence of cleanup on the oldest snapshot, and the two-sided agreement between toy and database on the schedules tested.

## In practice

**Find the old transaction.** The view `pg_stat_activity` has `xact_start`, "time when this process' current transaction was started", and `backend_xmin`, "the current backend's xmin horizon" [PGMonitoring]. This query lists the transactions that hold back cleanup the longest:

```sql
SELECT pid, state, now() - xact_start AS open_for, backend_xmin
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY xact_start
LIMIT 5;
```

A session in state `idle in transaction` with an old `xact_start` is the usual cause of table bloat. The setting `idle_in_transaction_session_timeout` terminates such sessions after a limit. The default of zero disables it [PGClientConfig]. Choosing a limit is a decision about your application: a limit shorter than a legitimate pause kills real work.

**Watch dead rows and transaction age.** `n_dead_tup` in `pg_stat_all_tables` is an "estimated number of dead rows" [PGMonitoring]. A table whose dead-row count climbs between vacuums is telling you that something holds the horizon back or that vacuum cannot keep up. Alert on the age of the oldest transaction, and on the age of the oldest unfrozen transaction id against the two-billion limit [PGVacuum].

**Keep transactions short, and do no waiting inside them.** An open transaction holds row locks until it ends and holds back vacuum for as long as it lives. Do not call an external service, wait for a user, or sleep inside a transaction. In a code review, look for `BEGIN` followed by network calls, and for ORMs that open a transaction on the first query of a request and close it only when the response is sent.

**Expect to retry.** At Repeatable Read, the error `could not serialize access due to concurrent update` is the database working as designed. Code that does not retry the whole transaction will show users errors that disappear on a second try.

**Common mistakes.** Using `ctid` or `xmin` as an identifier. Reading system columns to infer "this row is deleted" from a nonzero `xmax`. Running a long report in a transaction on the primary and wondering why a hot table doubles in size. Assuming rollback is expensive: in PostgreSQL it is nearly free, and the cost is paid later by vacuum.

## Explain it back

<details><summary>Explain to a colleague why a PostgreSQL reader never waits for a writer.</summary>A good explanation covers:

- An update does not overwrite the row. It writes a new version and stamps the old one with the updater's transaction id in `xmax`.
- A reader works from a snapshot, a fixed rule about which transaction ids count as finished, so it reads the version that was current for that snapshot.
- The reader and the writer touch different versions, so neither needs a lock the other holds.
- Writers of the same row still wait for each other, because the second writer sees the first one's `xmax` and waits for that transaction to finish.
</details>

<details><summary>Explain what a snapshot is and how it is represented.</summary>A good explanation covers:

- A snapshot answers one question: had transaction X finished when the snapshot was taken?
- It is stored as `xmin:xmax:xip_list`: ids below xmin are finished, ids at or above xmax have not started, and the list names those in progress between them.
- It does not list all finished transactions, so it stays small.
- It is taken at the first statement of a Repeatable Read transaction, and per statement at Read Committed.
- Finished is not the same as committed: the commit status decides whether finished work is visible or dead.
</details>

<details><summary>Explain why rolling back a transaction in PostgreSQL costs almost nothing, and where the cost goes.</summary>A good explanation covers:

- The transaction's new versions have an `xmin` that is never marked committed, so no snapshot sees them.
- The stamps it left in `xmax` on old versions are ignored because the transaction is marked aborted.
- Nothing needs to be restored; the transaction is only marked aborted.
- The dead versions occupy space until `VACUUM` or page pruning removes them, which is the deferred cost.
- Contrast with an undo-log system, where rollback replays the undo records.
</details>

<details><summary>Explain why one forgotten open transaction can double the size of a table.</summary>A good explanation covers:

- A dead version can be removed only if no open snapshot could still need it.
- The oldest open snapshot sets the horizon, and everything current at the horizon must stay.
- While it is open, updates keep creating versions that `VACUUM` cannot remove, so new versions need new pages.
- When the transaction ends, the versions are removed, but the pages stay allocated, though they can be reused.
- Evidence: 354 pages against 620 in the run, and the VACUUM line "60,000 dead but not removable".
</details>

## Interview questions

<details><summary>1. What does MVCC mean, and what does it buy you?</summary>

**Model answer.** Multiversion concurrency control keeps several versions of a row so that each transaction reads from a consistent snapshot. Updates write new versions instead of overwriting. Readers do not block writers and writers do not block readers, and a reader sees a stable view. The cost is that old versions must be cleaned up, and writers of the same row still conflict.

**Common weak answer.** "It means there are no locks." That is wrong: row locks and table locks exist, and two writers of a row wait. MVCC removes read-write blocking, not all locking.

**Follow-up: What blocks what in PostgreSQL?** Reads never block and are never blocked by row writes. A writer waits for another writer or a locker on the same row. Row-level locks "block only writers and lockers to the same row".
</details>

<details><summary>2. A row's xmax is nonzero but the row is visible and not deleted. How can that be?</summary>

**Model answer.** `xmax` records the transaction that deleted, updated or locked this version. It can be nonzero in a visible version if that transaction has not committed yet, if it aborted, or if it only locked the row (`SELECT FOR UPDATE`). It also can be nonzero for a reader whose snapshot predates the deleter's commit. The visibility rule asks whether the snapshot sees that transaction as committed.

**Common weak answer.** "The row is deleted but not vacuumed yet." That is true only if the deleter committed and the reader's snapshot is after it. It ignores snapshots, aborts and locks.

**Follow-up: Which of those did you see in this lecture?** An old Repeatable Read reader seeing `xmax = X+1` on the version B replaced; a rolled-back update leaving the stamp; and `FOR UPDATE` setting `xmax` on an unchanged row.
</details>

<details><summary>3. Under Repeatable Read, when is the snapshot taken?</summary>

**Model answer.** At the first query or data-modification statement of the transaction, not at `BEGIN`. At Read Committed it is taken per statement. In my run, a reader that sent `BEGIN`, waited while a row was inserted and committed, then read, saw that row.

**Common weak answer.** "At BEGIN." That is the common assumption and it is false in PostgreSQL.

**Follow-up: Why does it matter?** A pool or framework that opens a transaction early gets a snapshot as late as the first statement, and the length of time a snapshot is held, from first statement to end, is what affects vacuum.
</details>

<details><summary>4. Describe the snapshot format and how it decides visibility of a transaction's work.</summary>

**Model answer.** `xmin:xmax:xip_list`. Ids below xmin are finished. Ids at or above xmax had not completed and are invisible. Ids between them are in progress if listed, finished if not. Finished transactions are visible if committed and dead if aborted.

**Common weak answer.** "It's a timestamp." PostgreSQL uses transaction ids and the in-progress list, not clock time.

**Follow-up: Why a list of in-progress transactions and not of committed ones?** The in-progress set is small, and every id below xmin is finished by construction, so the snapshot's size does not grow with history.
</details>

<details><summary>5. Why does a table keep growing even though you delete or update rows?</summary>

**Model answer.** Updates and deletes leave dead versions. `VACUUM` marks their space reusable but normally does not shrink the file. If an old transaction holds the horizon, dead versions cannot be removed at all, so new versions use new pages. Check `pg_stat_activity` for old `xact_start` and `n_dead_tup`.

**Common weak answer.** "Run VACUUM FULL." It compacts the table but needs extra space and an exclusive lock, and does nothing about the old transaction that caused the growth.

**Follow-up: What setting limits the damage from idle sessions?** `idle_in_transaction_session_timeout`, off by default.
</details>

<details><summary>6. Compare how PostgreSQL and InnoDB roll back a transaction.</summary>

**Model answer.** PostgreSQL marks the transaction aborted; its new versions stay in the table and are ignored, then removed by vacuum. InnoDB updates rows in place and writes undo records to the rollback segment, so rollback uses them to restore the rows. In both, old snapshots require old versions to be kept, which in InnoDB means undo records kept until no snapshot needs them.

**Common weak answer.** "Both just discard the changes." That hides the difference in where the cost lands.

**Follow-up: What is the long-transaction symptom in each?** PostgreSQL: table and index bloat. InnoDB: the undo space may grow too big, per its manual.
</details>

<details><summary>7. (Hard) Two sessions at Repeatable Read both read a balance of 100 and both write. What happens, and why is that different from Read Committed?</summary>

**Model answer.** The first to update takes the row. The second blocks until the first commits, then fails with `could not serialize access due to concurrent update`, because it cannot modify a row changed after its snapshot. It must roll back and retry, and on retry it sees the new value. At Read Committed the second update would instead run against the new committed version and succeed, so each update applies to the latest value.

**Common weak answer.** "The second one overwrites the first." That is the lost update, which Repeatable Read prevents here.

**Follow-up: How does this differ from first-committer-wins?** The conflict is detected at the first write, not at commit.
</details>

## Check yourself

<details><summary>Why does a transaction in PostgreSQL consume no transaction id until it writes?</summary>The id is needed only to stamp row versions it creates or deletes. A read-only transaction stamps nothing, so no id is assigned. In the run, `pg_current_xact_id_if_assigned()` returned `None` after BEGIN and after a plain SELECT, and an id appeared after the first UPDATE.</details>

<details><summary>A session reads a row twice in a Repeatable Read transaction while another session updates and commits. What does the second read show, and what is odd about the row's xmax?</summary>It shows the old value, because the snapshot predates the update. The version it reads has a nonzero xmax naming the updater, because the updater stamped the old version, but the snapshot does not see that transaction as committed, so the stamp does not hide the version.</details>

<details><summary>What does a snapshot of `10:20:10,14,15` mean?</summary>Its xmin is 10, its xmax is 20, and transactions 10, 14 and 15 were in progress. Ids below 10 are finished. Ids 10, 14 and 15 are in progress and invisible. Ids 11 to 19 other than 14 and 15 are finished. Ids 20 and above had not started.</details>

<details><summary>After `ROLLBACK`, a row's xmax still shows the rolled-back transaction's id. Why is the row still visible?</summary>The rolled-back transaction is marked aborted, so a snapshot never sees it as a committed deleter. The stamp is ignored, and the old version is visible as if no one had touched it.</details>

<details><summary>Why did the table with an old reader open grow to 620 pages while the other stayed at 354?</summary>`VACUUM` can remove a dead version only if no open snapshot may still need it. The old reader's snapshot might need versions that were current when it started, so nothing was removable. New versions needed new pages, and the space was not returned to the system even after the reader ended.</details>

## References
