---
format: 2
course: database-systems
order: 8
slug: schema-evolution-and-recovery
title: Schema evolution and recovery
promise: Change a table's schema on a live PostgreSQL server without stopping the traffic, and take, verify and restore backups to a chosen point in time, knowing what each step locks, rewrites, records and can lose.
visibility: public
video: false
minutes: 70
objectives:
  - Say which ALTER TABLE forms rewrite the table and which lock level each takes, and choose a form that does neither for a long time.
  - Explain how one waiting DDL command stalls a busy table, and use lock_timeout with a retry to prevent it.
  - Add a constraint, an index or a column to a large live table in steps (NOT VALID then VALIDATE, CREATE INDEX CONCURRENTLY, expand and contract with a batched backfill), and say what a migration tool must record.
  - Explain what a base backup contains, how a manifest and the archived log make it restorable, and choose between a logical and a physical backup.
  - Recover to a named point in time, say what a timeline is, and say what a restore drill must measure.
prerequisites:
  - transactions-and-mvcc
  - replication
  - partitioning
sources:
  - { id: PGAlterTable, title: "PostgreSQL documentation (version 16), ALTER TABLE", url: "https://www.postgresql.org/docs/16/sql-altertable.html", used_for: "lock levels by subform; which forms rewrite; NOT VALID and VALIDATE CONSTRAINT; SET NOT NULL with a CHECK; DROP COLUMN" }
  - { id: PGLocking, title: "PostgreSQL documentation (version 16), 13.3 Explicit Locking", url: "https://www.postgresql.org/docs/16/explicit-locking.html", used_for: "what each lock mode conflicts with; which commands take which mode" }
  - { id: PGFuncInfo, title: "PostgreSQL documentation (version 16), 9.26 System Information Functions", url: "https://www.postgresql.org/docs/16/functions-info.html", used_for: "pg_blocking_pids and the wait queue" }
  - { id: PGClientCfg, title: "PostgreSQL documentation (version 16), 20.11 Client Connection Defaults", url: "https://www.postgresql.org/docs/16/runtime-config-client.html", used_for: "lock_timeout" }
  - { id: PGCreateIndex, title: "PostgreSQL documentation (version 16), CREATE INDEX", url: "https://www.postgresql.org/docs/16/sql-createindex.html", used_for: "building indexes concurrently; invalid indexes; the transaction-block limit" }
  - { id: PGDumpApp, title: "PostgreSQL documentation (version 16), pg_dump", url: "https://www.postgresql.org/docs/16/app-pgdump.html", used_for: "consistent dumps without blocking; script and archive formats; parallel dump and restore" }
  - { id: PGBackupDump, title: "PostgreSQL documentation (version 16), 26.1 SQL Dump", url: "https://www.postgresql.org/docs/16/backup-dump.html", used_for: "a dump is a snapshot at the time pg_dump began; roles and tablespaces need pg_dumpall" }
  - { id: PGArchive, title: "PostgreSQL documentation (version 16), 26.3 Continuous Archiving and Point-in-Time Recovery", url: "https://www.postgresql.org/docs/16/continuous-archiving.html", used_for: "base backups, archive_command, the backup history file, backup_label, restore_command, timelines" }
  - { id: PGBaseBackup, title: "PostgreSQL documentation (version 16), pg_basebackup", url: "https://www.postgresql.org/docs/16/app-pgbasebackup.html", used_for: "WAL methods, checkpoint mode, manifest checksums" }
  - { id: PGManifest, title: "PostgreSQL documentation (version 16), Chapter 77 Backup Manifest Format", url: "https://www.postgresql.org/docs/16/backup-manifest-format.html", used_for: "the keys of a manifest: Files, WAL-Ranges, Manifest-Checksum" }
  - { id: PGVerify, title: "PostgreSQL documentation (version 16), pg_verifybackup", url: "https://www.postgresql.org/docs/16/app-pgverifybackup.html", used_for: "the four stages of backup verification and its stated limit" }
  - { id: PGWalConfig, title: "PostgreSQL documentation (version 16), 20.5 Write Ahead Log (archive recovery and recovery targets)", url: "https://www.postgresql.org/docs/16/runtime-config-wal.html", used_for: "restore_command; recovery_target_name, _time, _xid, _lsn, _inclusive, _timeline, _action" }
  - { id: PGAdminFunc, title: "PostgreSQL documentation (version 16), 9.27 System Administration Functions", url: "https://www.postgresql.org/docs/16/functions-admin.html", used_for: "pg_create_restore_point, pg_switch_wal, pg_backup_start and pg_backup_stop" }
checked: 2026-11-26
---

## In brief

A schema change on a live database fails in two ways. It can **hold a strong lock for a long time**, because it rewrites or scans a large table. Or it can **wait for a lock and make everyone else wait behind it**, even though the command itself would take milliseconds. Most of the craft is knowing which commands do which, and choosing the form that does neither. On a 1,000,000-row table in my runs, adding a column with a constant default took under a millisecond, because the value goes into the catalog, while adding one with a volatile default rewrote the table in 2.7 seconds under a lock that stops all reads and writes. A new index built the plain way stopped a writer for 566 ms; built with `CONCURRENTLY` the slowest insert took 63 ms. A new constraint added `NOT VALID` took 0.4 ms and the check of the old rows ran later while writes continued.

Backups have the same shape: two questions, both about time. A **logical** backup (`pg_dump`) is a snapshot of one database at the moment it started; it restores to that moment only, and rebuilds every index. A **physical** backup is a copy of the data files (a **base backup**) plus the write-ahead log archived since, and it can be replayed to any point you choose: a time, a transaction, an LSN or a restore point you named before a risky step. A gap in the archived log ends recovery early, and a backup counts only once it has been restored, so the lecture ends with a drill.

The runs are mine, on PostgreSQL 16.2 (a Windows build), and timings vary from run to run. The point-in-time recovery to a chosen clock time, rewinding a failed primary and the integrity checks of a replicated system are in Distributed Systems lecture 8; this lecture goes into what is in the backup, what the recovery targets are and what a migration tool must record.

## 1. Why a schema change hurts: lock modes and the queue

Every table has a lock mode for each kind of access. A plain `SELECT` takes `ACCESS SHARE`, an `INSERT`, `UPDATE` or `DELETE` takes `ROW EXCLUSIVE`, and the DDL commands take stronger modes. What matters is which modes **conflict**: "the only real difference between one lock mode and another is the set of lock modes with which each conflicts", and "two transactions cannot hold locks of conflicting modes on the same table at the same time" [PGLocking]. For `ALTER TABLE` the manual's default is the strongest mode: "an ACCESS EXCLUSIVE lock is acquired unless explicitly noted" [PGAlterTable]. `ACCESS EXCLUSIVE` conflicts with every other mode, including the `ACCESS SHARE` of a `SELECT`, so while it is held nothing can read or write the table.

The first block sets up the table used through the migration part of the lecture: `orders`, with 1,000,000 rows, a primary key, an index on `customer_id`, and a small `customers` table. Run all the blocks in one Python session against one PostgreSQL 16 server on which you may create tables and databases, in order: each block builds on the tables, functions and variables of the earlier ones, and the later backup blocks also use the `BIN` folder to call the command-line tools.

```python
import pathlib, shutil, subprocess, threading, time
import psycopg

PORT = 5432                       # a PostgreSQL 16 server on which you may create tables and databases
BIN = ""                          # folder with pg_dump, pg_restore, pg_basebackup, initdb, pg_ctl; "" if on PATH

def connect(dbname="postgres"):
    return psycopg.connect(host="127.0.0.1", port=PORT, user="postgres", dbname=dbname, autocommit=True, prepare_threshold=None)

db = connect()
db.execute("""
CREATE TABLE customers (customer_id int PRIMARY KEY, name text NOT NULL);
INSERT INTO customers SELECT g, 'customer ' || g FROM generate_series(1, 10000) AS g;

CREATE TABLE orders (
  order_id     bigint      PRIMARY KEY,
  customer_id  int         NOT NULL,
  status       varchar(20) NOT NULL,
  amount_cents int         NOT NULL,
  created_at   timestamptz NOT NULL,
  note         text,                   -- nullable, but every row has a value
  tag          text
);
INSERT INTO orders
SELECT i, 1 + (i::bigint * 7919) % 10000,
       CASE WHEN i % 50 < 45 THEN 'paid' WHEN i % 50 < 49 THEN 'pending' ELSE 'refunded' END,
       1000 + (i * 37) % 9000,
       timestamptz '2026-01-01 00:00:00+00' + (i % 31536000) * interval '1 second',
       'n', 't'
FROM generate_series(1, 1000000) AS i;
CREATE INDEX orders_customer_idx ON orders (customer_id);
""")
db.execute("VACUUM ANALYZE customers")
db.execute("VACUUM ANALYZE orders")

def size(table):
    return db.execute("SELECT pg_size_pretty(pg_total_relation_size(%s))", (table,)).fetchone()[0]

print("server", db.execute("SHOW server_version").fetchone()[0])
print("orders:", db.execute("SELECT count(*) FROM orders").fetchone()[0], "rows,", size("orders"), "with its indexes")
```

Output:

```text
server 16.2
orders: 1000000 rows, 94 MB with its indexes
```

The next block measures the lock mode of fifteen statements. It runs each statement inside a transaction, reads `pg_locks` for the table locks that the session holds, and rolls back. Locks are held to the end of the transaction, so the list is what the statement would hold until it committed.

```python
db.execute("ALTER TABLE orders ADD CONSTRAINT amount_positive CHECK (amount_cents > 0) NOT VALID")   # for the VALIDATE test below

STATEMENTS = [
    ("ADD COLUMN, no default",                 "ALTER TABLE orders ADD COLUMN memo text"),
    ("ADD COLUMN, constant default",           "ALTER TABLE orders ADD COLUMN flag boolean DEFAULT false"),
    ("ADD COLUMN, volatile default",           "ALTER TABLE orders ADD COLUMN stamp timestamptz DEFAULT clock_timestamp()"),
    ("ALTER COLUMN TYPE int to bigint",        "ALTER TABLE orders ALTER COLUMN amount_cents TYPE bigint"),
    ("ALTER COLUMN TYPE varchar(20) to (40)",  "ALTER TABLE orders ALTER COLUMN status TYPE varchar(40)"),
    ("SET NOT NULL",                           "ALTER TABLE orders ALTER COLUMN tag SET NOT NULL"),
    ("ADD CHECK",                              "ALTER TABLE orders ADD CONSTRAINT status_known CHECK (status <> '') "),
    ("ADD CHECK ... NOT VALID",                "ALTER TABLE orders ADD CONSTRAINT status_known CHECK (status <> '') NOT VALID"),
    ("VALIDATE CONSTRAINT",                    "ALTER TABLE orders VALIDATE CONSTRAINT amount_positive"),
    ("ADD FOREIGN KEY",                        "ALTER TABLE orders ADD CONSTRAINT orders_customer_fk FOREIGN KEY (customer_id) REFERENCES customers"),
    ("ADD FOREIGN KEY ... NOT VALID",          "ALTER TABLE orders ADD CONSTRAINT orders_customer_fk FOREIGN KEY (customer_id) REFERENCES customers NOT VALID"),
    ("CREATE INDEX",                           "CREATE INDEX orders_created_idx ON orders (created_at)"),
    ("DROP COLUMN",                            "ALTER TABLE orders DROP COLUMN status"),
    ("RENAME COLUMN",                          "ALTER TABLE orders RENAME COLUMN status TO state"),
    ("SET DEFAULT",                            "ALTER TABLE orders ALTER COLUMN status SET DEFAULT 'new'"),
]

def locks_taken(sql):
    """Run one statement inside a transaction, read the table locks this session holds, and roll back."""
    db.execute("BEGIN")
    try:
        db.execute(sql)
        rows = db.execute("""SELECT c.relname, l.mode FROM pg_locks l JOIN pg_class c ON c.oid = l.relation
                             WHERE l.pid = pg_backend_pid() AND c.relname IN ('orders', 'customers') ORDER BY 1, 2""").fetchall()
    finally:
        db.execute("ROLLBACK")
    return "; ".join(f"{t}: {m}" for t, m in rows)

print(f"{'statement':<40}table locks held until commit")
for label, sql in STATEMENTS:
    print(f"{label:<40}{locks_taken(sql)}")

db.execute("ALTER TABLE orders DROP CONSTRAINT amount_positive")          # clean up the helper constraint
```

Output:

```text
statement                               table locks held until commit
ADD COLUMN, no default                  orders: AccessExclusiveLock
ADD COLUMN, constant default            orders: AccessExclusiveLock
ADD COLUMN, volatile default            orders: AccessExclusiveLock; orders: ShareLock
ALTER COLUMN TYPE int to bigint         orders: AccessExclusiveLock; orders: ShareLock
ALTER COLUMN TYPE varchar(20) to (40)   orders: AccessExclusiveLock
SET NOT NULL                            orders: AccessExclusiveLock
ADD CHECK                               orders: AccessExclusiveLock
ADD CHECK ... NOT VALID                 orders: AccessExclusiveLock
VALIDATE CONSTRAINT                     orders: ShareUpdateExclusiveLock
ADD FOREIGN KEY                         customers: AccessShareLock; customers: RowShareLock; customers: ShareRowExclusiveLock; orders: AccessShareLock; orders: ShareRowExclusiveLock
ADD FOREIGN KEY ... NOT VALID           customers: AccessShareLock; customers: ShareRowExclusiveLock; orders: AccessShareLock; orders: ShareRowExclusiveLock
CREATE INDEX                            orders: ShareLock
DROP COLUMN                             orders: AccessExclusiveLock
RENAME COLUMN                           orders: AccessExclusiveLock
SET DEFAULT                             orders: AccessExclusiveLock
```

![[diagram: 08-lock-ladder | Table locks taken by schema changes, from the strongest to the weakest. ACCESS EXCLUSIVE stops reads and writes: adding, dropping or renaming a column, setting a default, SET NOT NULL, a type change and ADD CHECK, even with NOT VALID. SHARE stops writes: a plain CREATE INDEX. SHARE ROW EXCLUSIVE stops writes and other schema changes: adding a foreign key to both tables. SHARE UPDATE EXCLUSIVE stops only other schema changes and vacuum: VALIDATE CONSTRAINT.]]

Read the output in four groups. Most column changes take `ACCESS EXCLUSIVE`, even the ones that finish in a millisecond, such as `ADD COLUMN` with no default, `DROP COLUMN` and `RENAME`. `CREATE INDEX` takes `SHARE`, which "locks out writes (but not reads)" [PGCreateIndex]. Adding a foreign key takes `SHARE ROW EXCLUSIVE` on both tables: "although most forms of ADD table_constraint require an ACCESS EXCLUSIVE lock, ADD FOREIGN KEY requires only a SHARE ROW EXCLUSIVE lock", and it takes the same lock on the referenced table too [PGAlterTable]. And `VALIDATE CONSTRAINT` takes only `SHARE UPDATE EXCLUSIVE`, which does not conflict with reads or writes [PGAlterTable] [PGLocking]; that is the reason the steps of section 4 exist. The two statements that rewrite the table also show a `ShareLock`: the rewrite rebuilds the indexes, and the server's index rebuild (`reindex_relation` in `src/backend/catalog/index.c`) opens the table with that mode, on top of the `ACCESS EXCLUSIVE` it already holds.

The lock level and the duration are two separate questions. A statement can hold `ACCESS EXCLUSIVE` for a millisecond and be harmless, or for an hour and be an outage. But a harmless one can still cause an outage, because of the **queue**. In lecture 7, section 9, a new reader waited behind a `DETACH` that was itself waiting for an old transaction. The manual explains it in its account of `pg_blocking_pids`: a process is blocked by one that "is waiting for a lock that would conflict with the blocked process's lock request and is ahead of it in the wait queue" [PGFuncInfo]. So a one-millisecond `ALTER TABLE` can stall every reader and writer of a busy table for as long as the oldest open transaction on that table lasts. The rest of the migration section is about making that wait short, and the lock short.

## 2. Rewrite or not

The second question is whether the command touches every row. A **rewrite** writes the whole table, and its indexes, to new files, under the lock. The manual's rule: "when a column is added with ADD COLUMN and a non-volatile DEFAULT is specified, the default is evaluated at the time of the statement and the result stored in the table's metadata", and "in neither case is a rewrite of the table required"; but "adding a column with a volatile DEFAULT or changing the type of an existing column will require the entire table and its indexes to be rewritten" [PGAlterTable]. There is an exception for type changes whose old type is binary coercible to the new one. The next block detects a rewrite directly: a table's file is named by its **filenode**, a rewrite gives the table a new one, and `pg_relation_filenode` shows it. The block runs seven forms, each committed, and prints whether the filenode changed and how long the statement took.

```python
def filenode():
    return db.execute("SELECT pg_relation_filenode('orders')").fetchone()[0]

FORMS = [
    ("ADD COLUMN, no default",                 "ALTER TABLE orders ADD COLUMN memo text"),
    ("ADD COLUMN, constant default",           "ALTER TABLE orders ADD COLUMN flag boolean DEFAULT false"),
    ("ADD COLUMN, volatile default",           "ALTER TABLE orders ADD COLUMN stamp timestamptz DEFAULT clock_timestamp()"),
    ("ALTER COLUMN TYPE varchar(20) to (40)",  "ALTER TABLE orders ALTER COLUMN status TYPE varchar(40)"),
    ("ALTER COLUMN TYPE int to bigint",        "ALTER TABLE orders ALTER COLUMN amount_cents TYPE bigint"),
    ("SET NOT NULL on a column",               "ALTER TABLE orders ALTER COLUMN tag SET NOT NULL"),
    ("DROP COLUMN",                            "ALTER TABLE orders DROP COLUMN stamp"),
]
rewrite_stats = {}                                                   # kept for the worked example
print(f"{'form':<40}{'table rewritten?':>18}{'ms':>9}")
for label, sql in FORMS:
    before, t0 = filenode(), time.perf_counter()
    db.execute(sql)
    ms = (time.perf_counter() - t0) * 1000
    print(f"{label:<40}{'yes' if filenode() != before else 'no':>18}{ms:>9.0f}")
    rewrite_stats[label] = (ms, float(db.execute("SELECT pg_total_relation_size('orders') / 1e6").fetchone()[0]))
print("orders now:", size("orders"))
```

Output:

```text
form                                      table rewritten?       ms
ADD COLUMN, no default                                  no        0
ADD COLUMN, constant default                            no        0
ADD COLUMN, volatile default                           yes     2722
ALTER COLUMN TYPE varchar(20) to (40)                   no        0
ALTER COLUMN TYPE int to bigint                        yes     3167
SET NOT NULL on a column                                no      166
DROP COLUMN                                             no        0
orders now: 117 MB
```

![[diagram: 08-rewrite-cost | Time taken by seven ALTER TABLE forms on a 1,000,000-row table. A volatile default and an int to bigint type change rewrote the table and took about 2.7 and 3.2 seconds. SET NOT NULL scanned the table without rewriting it. The other four forms took a millisecond or less.]]

Two forms rewrote the table: the volatile default (`clock_timestamp()`, which is different for every row, so it cannot be stored once) and the `int` to `bigint` change. Each took more than two and a half seconds on a table of 117 MB and held `ACCESS EXCLUSIVE` the whole time; the cost grows with the table. The constant default, the missing default and `DROP COLUMN` changed only the catalog. Widening `varchar(20)` to `varchar(40)` did not rewrite. `SET NOT NULL` did not rewrite either, but it scanned every row to prove there were no nulls (166 ms here), and held `ACCESS EXCLUSIVE` while it did: "adding a CHECK or NOT NULL constraint requires scanning the table to verify that existing rows meet the constraint, but does not require a table rewrite" [PGAlterTable]. Section 4 shows how to avoid even that scan.

Three consequences that the manual states. `DROP COLUMN` "does not physically remove the column"; it makes it invisible, so "dropping a column is quick but it will not immediately reduce the on-disk size of your table". The table-rewriting forms "are not MVCC-safe": after one, a transaction with an older snapshot may see the table as empty [PGAlterTable]. And a type change is not for a busy day: add a new column, backfill it and swap, as in section 6.

## 3. lock_timeout and the retry

A schema change should never wait long for a lock. The setting is `lock_timeout`: the statement fails if it must wait for a lock longer than that, and "unlike statement_timeout, this timeout can only occur while waiting for locks" [PGClientCfg]. The manual advises against setting it in `postgresql.conf`, "because it would affect all sessions", so a migration sets it for its own session or transaction [PGClientCfg].

The block shows the difference. An old transaction stays open for two seconds; a DDL command arrives and waits for it; and 0.2 seconds later a new reader arrives. It runs once with no timeout and once with `lock_timeout = 500ms`. Then it shows the retry pattern: a `migrate()` function with a short timeout and a pause that tries again.

```python
def reader_wait(seconds_open, lock_timeout_ms):
    """Session A holds a transaction open; session B wants ACCESS EXCLUSIVE; session C is an ordinary reader.
    Returns how long C waited, and what happened to B."""
    a = connect(); a.execute("BEGIN"); a.execute("SELECT count(*) FROM customers").fetchone()
    outcome = {}
    def ddl():
        b = connect()
        b.execute(f"SET lock_timeout = {lock_timeout_ms}")
        t0 = time.perf_counter()
        try:
            b.execute(f"ALTER TABLE customers ADD COLUMN scratch_{lock_timeout_ms} int")
            outcome["B"] = "finished"
        except psycopg.errors.LockNotAvailable:
            outcome["B"] = "gave up"
        outcome["B_seconds"] = time.perf_counter() - t0
        b.close()
    t = threading.Thread(target=ddl); t.start()
    threading.Timer(seconds_open, lambda: a.execute("ROLLBACK")).start()      # A ends on its own clock, whatever the others do
    time.sleep(0.2)                                  # B is now waiting for its lock
    c = connect(); t0 = time.perf_counter()
    c.execute("SELECT count(*) FROM customers").fetchone()
    waited = time.perf_counter() - t0
    t.join(); time.sleep(0.2); c.close()
    return waited, outcome

print("an old transaction stays open for 2 s; a DDL command waits for it; a new reader arrives 0.2 s later")
waited, o = reader_wait(2.0, 0)
print(f"no lock_timeout:     the reader waited {waited:4.1f} s; the DDL {o['B']} after {o['B_seconds']:.1f} s")
waited, o = reader_wait(2.0, 500)
print(f"lock_timeout = 500ms: the reader waited {waited:4.1f} s; the DDL {o['B']} after {o['B_seconds']:.1f} s")

def migrate(sql, tries=5, lock_timeout_ms=100, pause=0.5):
    """The pattern: a short lock_timeout, and a retry after a pause, so that the DDL never queues for long."""
    conn = connect(); conn.execute(f"SET lock_timeout = {lock_timeout_ms}")
    for attempt in range(1, tries + 1):
        try:
            conn.execute(sql); conn.close(); return attempt
        except psycopg.errors.LockNotAvailable:
            time.sleep(pause)
    conn.close(); return None

holder = connect(); holder.execute("BEGIN"); holder.execute("SELECT count(*) FROM customers").fetchone()
threading.Timer(1.2, lambda: holder.execute("ROLLBACK")).start()          # the old transaction ends 1.2 s from now
print("migrate() with lock_timeout 100 ms and a 0.5 s pause succeeded on attempt", migrate("ALTER TABLE customers ADD COLUMN migrated int"))
```

Output:

```text
an old transaction stays open for 2 s; a DDL command waits for it; a new reader arrives 0.2 s later
no lock_timeout:     the reader waited  1.8 s; the DDL finished after 2.0 s
lock_timeout = 500ms: the reader waited  0.3 s; the DDL gave up after 0.5 s
migrate() with lock_timeout 100 ms and a 0.5 s pause succeeded on attempt 3
```

With no timeout, the reader waited 1.8 seconds, nearly all of the old transaction's life, although a plain read conflicts with nothing the old transaction holds. With `lock_timeout = 500ms` the DDL gave up after 0.5 seconds and the reader waited 0.3 seconds. The `migrate()` function tried every 0.6 seconds or so, each time waiting at most 100 ms, and succeeded on the third attempt, when the old transaction had ended. The pattern: a timeout of a fraction of a second, a retry with a pause, and an alert if it still fails after some attempts. If a migration keeps failing, look for the old transaction with `pg_stat_activity` (sessions that are `idle in transaction`) and `pg_blocking_pids`, and do not raise the timeout.

## 4. Constraints without a long lock: NOT VALID, then VALIDATE

Adding a `CHECK` or a foreign key normally "will cause a scan of the table to verify that all existing rows in the table satisfy the new constraint", and "other updates to the table are locked out until the ALTER TABLE ADD CONSTRAINT command is committed" [PGAlterTable]. The `NOT VALID` option, allowed for foreign keys and `CHECK` constraints, splits it in two. `ADD CONSTRAINT ... NOT VALID` skips the scan and commits at once; from then on the constraint is enforced for new and changed rows. `VALIDATE CONSTRAINT` then checks the old rows. "The validation step does not need to lock out concurrent updates, since it knows that other transactions will be enforcing the constraint for rows that they insert or update; only pre-existing rows need to be checked" [PGAlterTable], and section 1's output showed its lock: `SHARE UPDATE EXCLUSIVE`.

The block puts one bad row in the table (an order of amount 0) and adds the rule that amounts are positive in the two steps. It also prints the server's own explanation of the `SET NOT NULL` shortcut, by asking for debug messages.

```python
db.execute("INSERT INTO orders VALUES (2000000, 1, 'paid', 0, now(), 'n', 't')")        # an old row that breaks the rule we want: amount 0
db.execute("SET client_min_messages = debug1")                                         # let the server say how it checked
messages = []
db.add_notice_handler(lambda d: messages.append(d.message_primary))

def timed(sql):
    messages.clear()
    t0 = time.perf_counter()
    try:
        db.execute(sql); result = "ok"
    except psycopg.Error as e:
        result = "error: " + str(e).splitlines()[0]
    return (time.perf_counter() - t0) * 1000, result

for label, sql in (
    ("1 ADD CHECK ... NOT VALID",   "ALTER TABLE orders ADD CONSTRAINT amount_ok CHECK (amount_cents > 0) NOT VALID"),
    ("2 insert a bad row",          "INSERT INTO orders VALUES (2000001, 1, 'paid', 0, now(), 'n', 't')"),
    ("3 VALIDATE CONSTRAINT",       "ALTER TABLE orders VALIDATE CONSTRAINT amount_ok")):
    ms, result = timed(sql)
    print(f"{label:<28}{ms:8.1f} ms   {result}")
db.execute("UPDATE orders SET amount_cents = 1 WHERE amount_cents = 0")                # repair the old row, then try again
ms, result = timed("ALTER TABLE orders VALIDATE CONSTRAINT amount_ok")
validate_ms = ms                                                       # kept for the worked example
print(f"{'4 VALIDATE after the repair':<28}{ms:8.1f} ms   {result}")

print()
ms, result = timed("ALTER TABLE orders ALTER COLUMN note SET NOT NULL")
print(f"SET NOT NULL, no constraint      {ms:8.1f} ms   {result}")
db.execute("ALTER TABLE orders ALTER COLUMN note DROP NOT NULL")
db.execute("ALTER TABLE orders ADD CONSTRAINT note_present CHECK (note IS NOT NULL) NOT VALID")
db.execute("ALTER TABLE orders VALIDATE CONSTRAINT note_present")
ms, result = timed("ALTER TABLE orders ALTER COLUMN note SET NOT NULL")
said = [m for m in messages if "sufficient to prove" in m]
print(f"SET NOT NULL, valid CHECK first  {ms:8.1f} ms   {result}; server said: {said[0] if said else '(nothing)'}")
db.execute("SET client_min_messages = notice")
```

Output:

```text
1 ADD CHECK ... NOT VALID        0.4 ms   ok
2 insert a bad row               0.3 ms   error: new row for relation "orders" violates check constraint "amount_ok"
3 VALIDATE CONSTRAINT           80.6 ms   error: check constraint "amount_ok" of relation "orders" is violated by some row
4 VALIDATE after the repair     86.0 ms   ok

SET NOT NULL, no constraint         126.7 ms   ok
SET NOT NULL, valid CHECK first       0.4 ms   ok; server said: existing constraints on column "orders.note" are sufficient to prove that it does not contain nulls
```

Reading the output in order. Step 1 took 0.4 ms: it needs `ACCESS EXCLUSIVE` for that instant and scans nothing. Step 2 shows the constraint already working: a new bad row is refused, although the table still contains the old bad row. Step 3, `VALIDATE`, found the old row and failed, after scanning the table for 81 ms, so the rule was not marked valid. After the repair of the data, step 4 succeeded in 86 ms, with writes allowed during the scan. The order of the steps is the point: the cost of finding the bad rows is paid under a weak lock, and a failure leaves the table as it was.

The same trick removes the scan from `SET NOT NULL`. Directly, it took 127 ms (a scan under `ACCESS EXCLUSIVE`). After a valid `CHECK (note IS NOT NULL)` it took 0.4 ms, and the server said that "existing constraints on column "orders.note" are sufficient to prove that it does not contain nulls". The manual documents the behavior: "if a valid CHECK constraint exists (and is not dropped in the same command) which proves no NULL can exist, then the table scan is skipped" [PGAlterTable]. The message itself is debug output that the manual does not list. So the three steps for a new `NOT NULL` on a large table are: add the `CHECK` as `NOT VALID`; validate it; set `NOT NULL`, then drop the `CHECK`. A foreign key takes the same two steps. The manual notes that foreign keys on partitioned tables cannot be `NOT VALID` at present [PGAlterTable]. I measured the `CHECK` case and showed the locks of the foreign-key case in section 1; I did not run a `NOT VALID` foreign key through `VALIDATE`.

## 5. Indexes without blocking writes

A plain `CREATE INDEX` "locks out writes (but not reads) on the table until it's done", while `CONCURRENTLY` builds "without taking any locks that prevent concurrent inserts, updates, or deletes" [PGCreateIndex]. It pays for that: "PostgreSQL must perform two scans of the table, and in addition it must wait for all existing transactions that could potentially modify or use the index to terminate. Thus this method requires more total work than a standard index build and takes significantly longer to complete" [PGCreateIndex]. The block runs a writer that inserts one row every 20 ms and builds the same index twice, the plain way and concurrently, recording the slowest insert.

```python
def insert_latencies(stop, out):
    """A writer that inserts one row every 20 ms and records how long each insert took."""
    c = connect(); i = time.time_ns()                  # ids that cannot collide between runs
    while not stop.is_set():
        t0 = time.perf_counter()
        c.execute("INSERT INTO orders VALUES (%s, 1, 'paid', 1000, now(), 'n', 't')", (i,))
        out.append((time.perf_counter() - t0) * 1000); i += 1
        time.sleep(0.02)
    c.close()

def build(sql):
    stop, lat = threading.Event(), []
    w = threading.Thread(target=insert_latencies, args=(stop, lat)); w.start(); time.sleep(0.3)
    t0 = time.perf_counter()
    db.execute(sql)
    seconds = time.perf_counter() - t0
    time.sleep(0.3); stop.set(); w.join()
    return seconds, max(lat), len(lat)

print("a writer inserts a row every 20 ms while the index is built")
for label, sql, drop in (("CREATE INDEX", "CREATE INDEX orders_created_idx ON orders (created_at)", "orders_created_idx"),
                         ("CREATE INDEX CONCURRENTLY", "CREATE INDEX CONCURRENTLY orders_created_idx ON orders (created_at)", "orders_created_idx")):
    seconds, worst, n = build(sql)
    print(f"{label:<28}build {seconds:5.2f} s   slowest insert {worst:8.1f} ms   ({n} inserts)")
    db.execute(f"DROP INDEX {drop}")

db.execute("BEGIN")
try:
    db.execute("CREATE INDEX CONCURRENTLY orders_created_idx ON orders (created_at)")
except psycopg.Error as e:
    print("inside a transaction:", str(e).splitlines()[0])
db.execute("ROLLBACK")

# a unique index on a column with duplicates fails halfway and leaves an invalid index behind
try:
    db.execute("CREATE UNIQUE INDEX CONCURRENTLY orders_customer_uniq ON orders (customer_id)")
except psycopg.Error as e:
    print("unique build:", str(e).splitlines()[0])
for name, valid in db.execute("SELECT indexrelid::regclass::text, indisvalid FROM pg_index WHERE indrelid = 'orders'::regclass ORDER BY 1"):
    print(f"  index {name:<24} valid: {valid}")
db.execute("DROP INDEX orders_customer_uniq")                                  # the recommended repair: drop it and try again
print("after DROP INDEX, invalid indexes left:", db.execute("SELECT count(*) FROM pg_index WHERE NOT indisvalid").fetchone()[0])
```

Output:

```text
a writer inserts a row every 20 ms while the index is built
CREATE INDEX                build  0.56 s   slowest insert    565.5 ms   (27 inserts)
CREATE INDEX CONCURRENTLY   build  0.55 s   slowest insert     63.1 ms   (49 inserts)
inside a transaction: CREATE INDEX CONCURRENTLY cannot run inside a transaction block
unique build: could not create unique index "orders_customer_uniq"
  index orders_customer_idx      valid: True
  index orders_customer_uniq     valid: False
  index orders_pkey              valid: True
after DROP INDEX, invalid indexes left: 0
```

![[diagram: 08-index-writer | The slowest insert of a writer that inserts one row every 20 ms while an index is built on a 1,000,000-row table. With a plain CREATE INDEX it was 566 ms, as long as the build. With CREATE INDEX CONCURRENTLY it was 63 ms. The build times were 0.56 and 0.55 seconds.]]

The plain build stopped the writer for 566 ms, as long as the build; only 27 inserts went through, against 49 for the concurrent build, whose slowest insert took 63 ms. The two builds took about the same time here, 0.56 and 0.55 seconds, which does not match the manual's "significantly longer": the table is small, there were few concurrent changes, and there was no old transaction to wait for. On a busy table the concurrent build will wait for transactions, and I did not measure that.

Three other lines of output are the rules to remember. `CREATE INDEX CONCURRENTLY` cannot run inside a transaction block, which matters for a migration tool that wraps each migration in a transaction (section 7). It can fail halfway: the unique index on `customer_id` failed because of duplicates, and left an index that the catalog marks `indisvalid = false`. The manual: the command "will fail but leave behind an 'invalid' index. This index will be ignored for querying purposes because it might be incomplete; however it will still consume update overhead". The recovery is to drop it and try again, or to use `REINDEX INDEX CONCURRENTLY` [PGCreateIndex]; the block dropped it and the count of invalid indexes returned to 0. And an invalid unique index "continues to enforce its uniqueness constraint" after a failure in the second scan, so writes can start failing before the index is usable [PGCreateIndex]. A health check for any database: a query over `pg_index` for rows where `indisvalid` is false. For partitioned tables, see lecture 7, section 4.

## 6. Expand and contract, with a backfill in batches

Some changes cannot be made in place at all: renaming a column that a deployed application still reads, widening a type with a rewrite, splitting one column into two. The pattern for these is **expand and contract**. Every step is compatible with both the old and the new version of the application, so each one can be deployed and undone on its own:

1. **Expand.** Add the new column, nullable, with no default or a constant one. This changes only the catalog.
2. **Dual write.** Deploy the application so that it writes both the old and the new column (or add a trigger that copies one into the other).
3. **Backfill.** Fill the new column for the rows that existed before step 2, in batches.
4. **Switch reads.** Deploy the application so that it reads the new column. Add the `NOT NULL` or the foreign key now, with the steps of section 4.
5. **Contract.** Stop writing the old column, then drop it.

The backfill is where the cost is. One `UPDATE` of every row holds its row locks for the whole run, writes a new version of every row, and leaves the dead ones behind. The block compares three ways to fill a new column on a 1,000,000-row copy of the table: one `UPDATE`; batches of 50,000 rows, each its own transaction; and the same batches with a `VACUUM` after each. It reports the longest transaction (how long any row stayed locked), the total time, the log written, and the table size before and after. Autovacuum is switched off for the copy so that only the block's own vacuums run.

```python
def wal_bytes():
    return float(db.execute("SELECT pg_current_wal_insert_lsn() - '0/0'::pg_lsn").fetchone()[0])     # the insert position, as in lectures 2 and 7

def fresh_copy(name):
    db.execute(f"DROP TABLE IF EXISTS {name}")
    db.execute(f"CREATE TABLE {name} AS SELECT order_id, customer_id FROM orders WHERE order_id <= 1000000")
    db.execute(f"ALTER TABLE {name} ADD PRIMARY KEY (order_id)")
    db.execute(f"ALTER TABLE {name} SET (autovacuum_enabled = false)")      # so that only our own vacuums run
    db.execute(f"ALTER TABLE {name} ADD COLUMN customer_band int")           # the expand step: a nullable column, no rewrite
    db.execute(f"VACUUM ANALYZE {name}")

def backfill(name, batch_rows, vacuum_between):
    """Fill customer_band from customer_id, batch_rows rows per transaction; batch_rows=None means one UPDATE."""
    before, w0, t0, longest, step = size(name), wal_bytes(), time.perf_counter(), 0.0, batch_rows or 10**9
    for low in range(1, 1000001, step):
        t1 = time.perf_counter()
        db.execute(f"UPDATE {name} SET customer_band = customer_id / 1000 WHERE order_id >= %s AND order_id < %s", (low, low + step))
        longest = max(longest, time.perf_counter() - t1)                    # how long one transaction held its row locks
        if vacuum_between:
            db.execute(f"VACUUM {name}")
    return before, size(name), time.perf_counter() - t0, longest, (wal_bytes() - w0) / 1e6

backfill_stats = {}                                                  # kept for the worked example
print(f"{'backfill of 1,000,000 rows':<34}{'longest txn':>12}{'total':>9}{'WAL MB':>9}   size before -> after")
for label, batch, vac in (("one UPDATE", None, False), ("batches of 50,000", 50000, False), ("batches of 50,000 + VACUUM", 50000, True)):
    fresh_copy("backfill_demo")
    before, after, total, longest, wal = backfill("backfill_demo", batch, vac)
    print(f"{label:<34}{longest:>10.1f} s{total:>7.1f} s{wal:>9.0f}   {before} -> {after}")
    backfill_stats[label] = (total, longest, wal)
db.execute("DROP TABLE backfill_demo")
```

Output:

```text
backfill of 1,000,000 rows         longest txn    total   WAL MB   size before -> after
one UPDATE                               6.1 s    6.1 s      229   64 MB -> 127 MB
batches of 50,000                        0.3 s    4.4 s      234   64 MB -> 127 MB
batches of 50,000 + VACUUM               0.3 s    5.8 s      267   64 MB -> 87 MB
```

![[diagram: 08-backfill | Three ways to fill a new column on 1,000,000 rows. One UPDATE held its locks for 6.1 seconds and doubled the table from 64 MB to 127 MB. Batches of 50,000 held locks for 0.3 seconds but the table still reached 127 MB. Batches with a VACUUM after each held locks for 0.3 seconds and the table reached 87 MB.]]

The single `UPDATE` ran one transaction of 6.1 seconds, wrote 229 MB of log and doubled the table, from 64 to 127 MB: every row has a second version, as lecture 3 explained. The batches cut the longest transaction to 0.3 seconds, so no row stayed locked long and no transaction held back vacuum for long, but without vacuum the table still reached 127 MB, because the old versions were not reclaimed. With a `VACUUM` between batches, the space of the old versions was reused by the next batch and the table ended at 87 MB; the price was more time, 5.8 seconds against 4.4, and more log, 267 MB, because the vacuums are logged too. The comparison flatters the first two: their dead versions still need a vacuum that is not in their totals. Batching trades some speed for short locks and bounded bloat (in another run the three totals were 6.7, 5.7 and 6.8 seconds, and in a third 7.2, 5.9 and 8.1). A real backfill also needs a pause between batches when the server is busy, and a way to resume after a failure, such as the last key done.

## 7. What a migration tool must record

A migration tool applies an ordered list of schema changes and remembers which have been applied. The block builds a small one, to show what it must do rather than to replace a real tool. It keeps a table, `schema_migrations`, with a version, a name, a checksum of the migration's text, the time it was applied, how long it took and who applied it. It takes an advisory lock so that only one runner works at a time, applies each migration in its own transaction with a `lock_timeout`, and records the migration in the same transaction as the change.

```python
import hashlib

db.execute("""CREATE TABLE schema_migrations (
                version     int         PRIMARY KEY,
                name        text        NOT NULL,
                checksum    text        NOT NULL,        -- of the migration text, to notice later edits
                applied_at  timestamptz NOT NULL DEFAULT now(),
                duration_ms int         NOT NULL,
                applied_by  text        NOT NULL DEFAULT current_user)""")

def run_pending(conn, migrations):
    if not conn.execute("SELECT pg_try_advisory_lock(7777)").fetchone()[0]:        # one runner at a time
        return "another runner holds the lock"
    try:
        applied = dict(conn.execute("SELECT version, checksum FROM schema_migrations").fetchall())
        for version, name, sql in migrations:
            checksum = hashlib.sha256(sql.encode()).hexdigest()[:12]
            if version in applied:
                if applied[version] != checksum:
                    return f"migration {version} ({name}) was edited after it was applied"
                continue
            t0 = time.perf_counter()
            conn.execute("BEGIN")                                                  # DDL in PostgreSQL is transactional
            try:
                conn.execute("SET LOCAL lock_timeout = '200ms'")      # a short timeout; a real runner retries as in section 3
                conn.execute(sql)
                conn.execute("INSERT INTO schema_migrations (version, name, checksum, duration_ms) VALUES (%s, %s, %s, %s)",
                             (version, name, checksum, int((time.perf_counter() - t0) * 1000)))
                conn.execute("COMMIT")
            except psycopg.Error as e:
                conn.execute("ROLLBACK")
                return f"migration {version} ({name}) failed and was rolled back: {str(e).splitlines()[0]}"
        return "up to date"
    finally:
        conn.execute("SELECT pg_advisory_unlock(7777)")

MIGRATIONS = [
    (1, "create_shipments", "CREATE TABLE shipments (shipment_id int PRIMARY KEY, order_id bigint NOT NULL)"),
    (2, "add_carrier",      "ALTER TABLE shipments ADD COLUMN carrier text"),
    (3, "add_eta_twice",    "ALTER TABLE shipments ADD COLUMN eta timestamptz; ALTER TABLE shipments ADD COLUMN eta timestamptz"),
]
runner = connect()
print("run 1:", run_pending(runner, MIGRATIONS))
print("recorded:", [r[:2] for r in db.execute("SELECT version, name FROM schema_migrations ORDER BY 1")])
print("columns of shipments:", [r[0] for r in db.execute("SELECT column_name FROM information_schema.columns WHERE table_name = 'shipments' ORDER BY ordinal_position")])

MIGRATIONS[2] = (3, "add_eta", "ALTER TABLE shipments ADD COLUMN eta timestamptz")           # the fix: a new text for a version never applied
holder = connect(); holder.execute("SELECT pg_advisory_lock(7777)")
print("run 2, while another runner is active:", run_pending(runner, MIGRATIONS))
holder.execute("SELECT pg_advisory_unlock(7777)")
print("run 3:", run_pending(runner, MIGRATIONS))
MIGRATIONS[1] = (2, "add_carrier", "ALTER TABLE shipments ADD COLUMN carrier varchar(10)")  # someone edits an applied migration
print("run 4, after editing migration 2:", run_pending(runner, MIGRATIONS))
print("recorded:", [(v, n, c) for v, n, c in db.execute("SELECT version, name, checksum FROM schema_migrations ORDER BY 1")])
```

Output:

```text
run 1: migration 3 (add_eta_twice) failed and was rolled back: column "eta" of relation "shipments" already exists
recorded: [(1, 'create_shipments'), (2, 'add_carrier')]
columns of shipments: ['shipment_id', 'order_id', 'carrier']
run 2, while another runner is active: another runner holds the lock
run 3: up to date
run 4, after editing migration 2: migration 2 (add_carrier) was edited after it was applied
recorded: [(1, 'create_shipments', '1603dd0e90a2'), (2, 'add_carrier', 'e1280de7d6ba'), (3, 'add_eta', '2ecadbd376c0')]
```

The output shows five properties. **A failed migration changes nothing.** Migration 3 holds two statements, the second of which fails; because PostgreSQL's DDL is transactional, the first was rolled back too: the table has no `eta` column, and `schema_migrations` lists only versions 1 and 2. **The record and the change commit together,** so for a migration that runs in a transaction, the table can never say it ran when it did not, or the reverse: a runner that dies before `COMMIT` leaves neither. **One runner at a time:** a second runner, while the first held the advisory lock, did nothing and said so. **The checksum catches edited history:** when migration 2's text was changed after it had been applied, the runner refused to go on, because the database has the old text and the files now say something else. **Ordering is explicit:** versions are applied in order, and a fix for a failed one is a new text for a version that was never recorded.

What the sketch leaves out is as important: a migration that uses `CREATE INDEX CONCURRENTLY` cannot run in a transaction (section 5), so a real tool must mark it non-transactional, and a half-done invalid index is then its failure mode instead of a clean rollback. The restore is the subject of the rest of the lecture.

## 8. Two kinds of backup

A **logical** backup writes the contents of one database as SQL commands or an archive that reconstructs it. `pg_dump` "makes consistent backups even if the database is being used concurrently" and "does not block other users accessing the database (readers or writers)" [PGDumpApp]. The manual's definition of consistent: "the dump represents a snapshot of the database at the time pg_dump began running" [PGBackupDump]. It offers script formats, which are plain SQL fed to `psql`, and archive formats read by `pg_restore`: the custom format (`-Fc`) and the directory format (`-Fd`) "allow for selection and reordering of all archived items, support parallel restoration, and are compressed by default", and the directory format is the only one that supports parallel dumps [PGDumpApp]. A dump holds one database only, and "does not dump information about roles or tablespaces"; for those, `pg_dumpall --globals-only` is the manual's answer [PGBackupDump].

The block dumps the migration database three ways, lists the archive, restores the custom archive into a new database with two parallel jobs, and checks the result.

```python
ROOT = pathlib.Path("bk-demo")                                   # an empty working folder for everything below
shutil.rmtree(ROOT, ignore_errors=True); ROOT.mkdir()

def tool(name, *args, check=True):
    """Run a PostgreSQL command-line tool against the server of the migration blocks."""
    cmd = [str(pathlib.Path(BIN) / name), *map(str, args)]
    return subprocess.run(cmd, capture_output=True, text=True, stdin=subprocess.DEVNULL, check=check)

def seconds(fn):
    t0 = time.perf_counter(); out = fn(); return time.perf_counter() - t0, out

def tree_size(path):
    path = pathlib.Path(path)
    files = [path] if path.is_file() else [f for f in path.rglob("*") if f.is_file()]
    return sum(f.stat().st_size for f in files) / 1e6

conn_args = ["-h", "127.0.0.1", "-p", PORT, "-U", "postgres"]
print(f"{'dump of the orders database':<34}{'dump s':>8}{'MB':>8}")
for label, fmt, path, extra in (("plain SQL (-Fp)", "p", ROOT / "dump.sql", []), ("custom (-Fc)", "c", ROOT / "dump.custom", []),
                                ("directory, 2 jobs (-Fd -j 2)", "d", ROOT / "dump.dir", ["-j", "2"])):
    s, _ = seconds(lambda: tool("pg_dump", *conn_args, "-F", fmt, "-f", path, *extra, "postgres"))
    print(f"{label:<34}{s:>8.1f}{tree_size(path):>8.0f}")

print()
listing = tool("pg_restore", "--list", ROOT / "dump.custom").stdout.splitlines()
print("pg_restore --list shows the table of contents; the first entries after the header:")
for line in [l for l in listing if not l.startswith(";")][:8]:
    print("  ", line)

db.execute("DROP DATABASE IF EXISTS restored")
db.execute("CREATE DATABASE restored")
s, _ = seconds(lambda: tool("pg_restore", *conn_args, "-d", "restored", "-j", 2, ROOT / "dump.custom"))
check = connect("restored")
rows = check.execute("SELECT count(*) FROM orders").fetchone()[0]
indexes = [r[0] for r in check.execute("SELECT indexname FROM pg_indexes WHERE tablename = 'orders' ORDER BY 1")]
print(f"\nrestored into a new database in {s:.1f} s: {rows} orders, indexes {indexes}")
check.close()
db.execute("DROP DATABASE restored")
```

Output:

```text
dump of the orders database         dump s      MB
plain SQL (-Fp)                        0.8      54
custom (-Fc)                           1.7      12
directory, 2 jobs (-Fd -j 2)           1.6      12

pg_restore --list shows the table of contents; the first entries after the header:
   5; 2615 24576 SCHEMA - public postgres
   2591; 0 0 COMMENT - SCHEMA public postgres
   2592; 0 0 ACL - SCHEMA public postgres
   215; 1259 24577 TABLE public customers postgres
   216; 1259 24584 TABLE public orders postgres
   217; 1259 24660 TABLE public schema_migrations postgres
   218; 1259 24669 TABLE public shipments postgres
   2580; 0 24577 TABLE DATA public customers postgres

restored into a new database in 11.0 s: 1000077 orders, indexes ['orders_customer_idx', 'orders_pkey']
```

The plain script took 54 MB and the custom archive 12 MB, compressed. `pg_restore --list` prints the archive's table of contents, entry by entry: each table, then each table's data (plus entries for the `public` schema when, as on my server, its comment or privileges differ from a fresh database's). The restore took 11.0 seconds in this run (3.5 seconds in another, on a quieter machine) and recreated both indexes: a logical restore **rebuilds** every index, which is the main reason a logical restore of a large database is slow. The row count is a few above 1,000,000 because the earlier blocks inserted rows. What a dump cannot do: it is a snapshot at the moment `pg_dump` began, so it can restore to that moment and no other, and it does not carry the log, so there is no recovery to "10:42". What it can do that the physical copy cannot: restore one table or one database, and move data to another machine or architecture; the manual says archive formats "are designed to be portable across architectures" [PGDumpApp].

A **physical** backup copies the files. It captures the whole cluster, so it restores everything at once, and quickly because no index is rebuilt; the manual's portability statement is about the `pg_dump` archive formats. By itself, a copy of files taken while the server runs is inconsistent; with the log that covers the copy's duration, and the log since, it can be replayed to any point. That pair is the next three sections.

## 9. Inside a base backup

A **base backup** is a copy of the data directory made while the server is running, with the write-ahead log needed to make the copy consistent. The manual's low-level procedure is two calls: `pg_backup_start`, which starts at a checkpoint, then copying the files by any means, then `pg_backup_stop`; the connection "must be maintained until the end of the backup, or the backup will be automatically aborted" [PGArchive]. `pg_basebackup` does all of it, over a replication connection. The next blocks create a server with archiving switched on and data checksums, load 200,000 rows into a `ledger` table, and take a base backup with a fast checkpoint, the log streamed into the backup, and SHA-256 checksums in the manifest. The first of the two blocks starts the server; the archive command is the manual's Windows form, and on Unix it is a `cp`.

```python
DEVNULL = subprocess.DEVNULL
PRIMARY = 48610                                                  # the server used for the physical backups (ports 48610 to 48613)
ARCHIVE = (ROOT / "archive").resolve(); ARCHIVE.mkdir()
esc = lambda p: str(p).replace("\\", "\\\\")                     # backslashes are escapes inside postgresql.conf strings

def ctl(name, *args, check=True):
    cmd = [str(pathlib.Path(BIN) / "pg_ctl"), "-D", str(ROOT / name), "-w", *args]
    return subprocess.run(cmd, stdin=DEVNULL, stdout=DEVNULL, stderr=DEVNULL, check=check)     # not a pipe: the server keeps it open

def stop(name):
    if (ROOT / name / "postmaster.pid").exists():
        ctl(name, "-m", "fast", "stop", check=False)

def conf(name, text):
    with open(ROOT / name / "postgresql.auto.conf", "a") as f:
        f.write(text + "\n")

def server_conn(port):
    return psycopg.connect(host="127.0.0.1", port=port, user="postgres", autocommit=True)

tool("initdb", "-D", ROOT / "main", "-U", "postgres", "--auth=trust", "--locale=C", "-E", "UTF8", "--data-checksums")
conf("main", f"port = {PRIMARY}\nlisten_addresses = '127.0.0.1'\narchive_mode = on\n"
             f"archive_command = 'copy \"%p\" \"{esc(ARCHIVE)}\\\\%f\"'")           # the manual's form for Windows; use cp on Unix
ctl("main", "-l", str(ROOT / "main.log"), "start")
main = server_conn(PRIMARY)
main.execute("""CREATE TABLE ledger (id int PRIMARY KEY, account int NOT NULL, amount_cents int NOT NULL, created_at timestamptz NOT NULL DEFAULT clock_timestamp());
                INSERT INTO ledger (id, account, amount_cents) SELECT g, 1 + g % 500, 100 + g % 900 FROM generate_series(1, 200000) AS g""")
main.execute("CHECKPOINT")
print("primary running on port", PRIMARY, "- ledger:", main.execute("SELECT count(*) FROM ledger").fetchone()[0], "rows,",
      main.execute("SELECT pg_size_pretty(pg_database_size('postgres'))").fetchone()[0], "in the database")
print("archive_mode:", main.execute("SHOW archive_mode").fetchone()[0], "| wal_level:", main.execute("SHOW wal_level").fetchone()[0],
      "| data checksums:", main.execute("SHOW data_checksums").fetchone()[0])
```

Output:

```text
primary running on port 48610 - ledger: 200000 rows, 21 MB in the database
archive_mode: on | wal_level: replica | data checksums: on
```

```python
import json

s, _ = seconds(lambda: tool("pg_basebackup", "-h", "127.0.0.1", "-p", PRIMARY, "-U", "postgres", "-D", ROOT / "base", "-c", "fast",
                            "-X", "stream", "--manifest-checksums=SHA256", "-l", "nightly"))
backup_seconds, backup_mb = s, tree_size(ROOT / "base")
print(f"pg_basebackup finished in {s:.1f} s; {backup_mb:.0f} MB in the backup")
print("top level of the backup:", sorted(p.name for p in (ROOT / "base").iterdir() if p.is_file()))
print("directories:", sorted(p.name for p in (ROOT / "base").iterdir() if p.is_dir()))
print("WAL segments inside the backup (pg_wal):", sorted(p.name for p in (ROOT / "base" / "pg_wal").glob("0*")))

print("\nbackup_label, byte for byte:")
print((ROOT / "base" / "backup_label").read_text())

manifest = json.loads((ROOT / "base" / "backup_manifest").read_text())
files = manifest["Files"]
print("backup_manifest: version", manifest["PostgreSQL-Backup-Manifest-Version"], "|", len(files), "files |",
      "checksum algorithm", files[0]["Checksum-Algorithm"], "| WAL-Ranges", manifest["WAL-Ranges"])
print("one entry:", {k: v if k != "Checksum" else v[:16] + "..." for k, v in files[5].items()})
print("the largest files:", [(f["Path"], f["Size"]) for f in sorted(files, key=lambda f: -f["Size"])[:3]])

r = tool("pg_verifybackup", ROOT / "base", check=False)
print("\npg_verifybackup:", (r.stdout + r.stderr).strip())

# The manifest also says which log the backup needs: remove it from a copy and verify again.
shutil.copytree(ROOT / "base", ROOT / "base_nowal")
for f in (ROOT / "base_nowal" / "pg_wal").glob("0*"):
    f.unlink()
r = tool("pg_verifybackup", ROOT / "base_nowal", check=False)
print("the same backup with its WAL segment removed:", (r.stdout + r.stderr).strip().splitlines()[-1][:150])
shutil.rmtree(ROOT / "base_nowal")
```

Output:

```text
pg_basebackup finished in 11.9 s; 54 MB in the backup
top level of the backup: ['PG_VERSION', 'backup_label', 'backup_manifest', 'pg_hba.conf', 'pg_ident.conf', 'postgresql.auto.conf', 'postgresql.conf']
directories: ['base', 'global', 'pg_commit_ts', 'pg_dynshmem', 'pg_logical', 'pg_multixact', 'pg_notify', 'pg_replslot', 'pg_serial', 'pg_snapshots', 'pg_stat', 'pg_stat_tmp', 'pg_subtrans', 'pg_tblspc', 'pg_twophase', 'pg_wal', 'pg_xact']
WAL segments inside the backup (pg_wal): ['000000010000000000000004']

backup_label, byte for byte:
START WAL LOCATION: 0/4000028 (file 000000010000000000000004)
CHECKPOINT LOCATION: 0/4000060
BACKUP METHOD: streamed
BACKUP FROM: primary
START TIME: 2026-11-26 20:03:55 GMT
LABEL: nightly
START TIMELINE: 1

backup_manifest: version 1 | 970 files | checksum algorithm SHA256 | WAL-Ranges [{'Timeline': 1, 'Start-LSN': '0/4000028', 'End-LSN': '0/4000100'}]
one entry: {'Path': 'base/1/1247_vm', 'Size': 8192, 'Last-Modified': '2026-11-26 20:03:46 GMT', 'Checksum-Algorithm': 'SHA256', 'Checksum': '653af22eed828efd...'}
the largest files: [('base/5/16384', 10436608), ('base/5/16388', 4513792), ('base/1/1255', 802816)]

pg_verifybackup: backup successfully verified
the same backup with its WAL segment removed: pg_verifybackup: error: WAL parsing failed for timeline 1
```

![[diagram: 08-base-backup | What a base backup contains. The data directory files (970 of them, 54 MB). The WAL segment from the backup's start, streamed into pg_wal. A backup_label file naming the start log position and the checkpoint. A backup_manifest listing each file with its size and SHA-256 checksum and the WAL range the backup needs. The archive holds the log written after the backup.]]

Four things are in the backup beyond the data files. **The log segment where the backup started.** `-X stream` made `pg_basebackup` stream the log written during the backup into `pg_wal`; the one segment, `...04`, is the log that makes the files consistent. **`backup_label`.** It says where recovery must start: the log position at which the backup began (`0/4000028`, in file `...04`), the checkpoint it began at, the method, the label and the start time. The manual says these files "are vital to the backup working and must be written byte for byte without modification" [PGArchive]. **`backup_manifest`.** A JSON file with the format version, a list of every file with its size, modification time and checksum (970 files, SHA-256), the `WAL-Ranges` the backup needs (`0/4000028` to `0/4000100` on timeline 1), and, on its last line, a SHA-256 of the manifest itself [PGManifest]. The manifest lists neither the log files nor itself. **The `.backup` history file** that the server put into the archive when the backup ended: a small text file named after the first segment needed, `000000010000000000000004.00000028.backup`, with the label and the start and end log positions [PGArchive].

`pg_verifybackup` uses the manifest, in four stages: read the manifest and check its own checksum; check that the files on disk are the files the server sent, with no extra or missing ones; checksum every file; and use the manifest's WAL ranges to run `pg_waldump` over "the write-ahead log records which will be needed to recover the backup" to check that they are present and readable [PGVerify]. The block ran it twice. The real backup passed. The copy with its log segment removed failed at the fourth stage, `WAL parsing failed for timeline 1`: every data file was intact, and the backup still could not be used. The manual states the limit plainly: the validation "does not and cannot include every check which will be performed by a running server when attempting to make use of the backup", so test restores are still needed [PGVerify]. Distributed Systems lecture 8 ran the stage-two failure, a zeroed file.

## 10. The archive, and the gap that stops recovery

The backup covers one moment. Everything after it comes from the **archive**: each finished log segment, copied by `archive_command` as soon as it is complete [PGArchive]. To restore, you copy the base backup to a new directory, remove the log copied with it (the log comes from the archive), set `restore_command`, which "tells PostgreSQL how to retrieve archived WAL file segments", and create an empty `recovery.signal` file; the server then replays the archive up to the target [PGArchive] [PGWalConfig]. The next block defines `restore()`, which does that, writes more rows to the primary with a log switch after each batch so that whole segments reach the archive, records a restore point and a checksum of the table, and restores to the restore point. Then it removes one archived segment from the middle and tries again. **A warning before you copy this function:** it leaves the primary's archive settings switched on in the restored copy, because the base backup carries them. Every test restore in this lecture therefore archives into the primary's own archive. Section 12 runs what that does and how to stop it.

```python
def restore(name, port, targets=None):
    """Copy the base backup to a new folder and recover it from the archive. Returns (seconds, started)."""
    dest = ROOT / name
    shutil.rmtree(dest, ignore_errors=True)
    shutil.copytree(ROOT / "base", dest)
    for f in (dest / "pg_wal").glob("0*"):
        f.unlink()                                               # the log comes from the archive, not from the copy
    conf(name, f"port = {port}\nrestore_command = 'copy \"{esc(ARCHIVE)}\\\\%f\" \"%p\"'")
    for key, value in (targets or {}).items():
        conf(name, f"{key} = '{value}'")
    (dest / "recovery.signal").touch()                           # this empty file asks for archive recovery
    t0 = time.perf_counter()
    r = ctl(name, "-l", str(ROOT / f"{name}.log"), "start", check=False)
    started = r.returncode == 0
    if started:                                                  # wait until replay has stopped: paused at a target, or finished
        try:
            c = server_conn(port)
            for _ in range(600):
                if not c.execute("SELECT pg_is_in_recovery()").fetchone()[0]:
                    break
                if c.execute("SELECT pg_get_wal_replay_pause_state()").fetchone()[0] == "paused":
                    break
                time.sleep(0.1)
            c.close()
        except psycopg.OperationalError:
            started = False                                     # the server came up and then stopped itself during replay
    return time.perf_counter() - t0, started

def wait_archived(count, timeout=60):
    """Wait until the archiver has copied `count` files in all."""
    for _ in range(timeout * 10):
        if main.execute("SELECT archived_count FROM pg_stat_archiver").fetchone()[0] >= count:
            return
        time.sleep(0.1)

# After the base backup: more writes, with a WAL switch after each batch so that whole segments reach the archive.
before = main.execute("SELECT archived_count FROM pg_stat_archiver").fetchone()[0]
for low in (200001, 220001, 240001):
    main.execute(f"INSERT INTO ledger (id, account, amount_cents) SELECT g, 1 + g % 500, 100 + g % 900 FROM generate_series({low}, {low + 19999}) AS g")
    main.execute("SELECT pg_switch_wal()")
main.execute("SELECT pg_create_restore_point('end_of_load')")
main.execute("SELECT pg_switch_wal()")
wait_archived(before + 4)
expected = main.execute("SELECT count(*), md5(string_agg(id::text || ':' || amount_cents, ',' ORDER BY id)) FROM ledger").fetchone()
archived = sorted(p.name for p in ARCHIVE.iterdir())
print(len(archived), "files in the archive:")
for a in archived:
    print("  ", a)

s, ok = restore("rest_ok", PRIMARY + 1, {"recovery_target_name": "end_of_load"})
got = server_conn(PRIMARY + 1).execute("SELECT count(*), md5(string_agg(id::text || ':' || amount_cents, ',' ORDER BY id)) FROM ledger").fetchone()
print(f"restore to the restore point end_of_load: started={ok} in {s:.1f} s, rows {got[0]}, same checksum as the primary: {got == expected}")
stop("rest_ok")

# Now lose one segment from the middle of the archive, and try again.
segments = [p for p in sorted(ARCHIVE.iterdir()) if len(p.name) == 24]
victim = [p for p in segments if p.name > "000000010000000000000004"][1]       # a segment after the one the backup starts in
backup_copy = victim.read_bytes(); victim.unlink()
s, ok = restore("rest_gap", PRIMARY + 1, {"recovery_target_name": "end_of_load"})
log = (ROOT / "rest_gap.log").read_text(errors="replace").splitlines()
print(f"\nwith segment ...{victim.name[-10:]} missing from the archive: started={ok}")
for line in [l for l in log if "FATAL" in l or "could not" in l or "not found" in l or "did not find" in l][:3]:
    print("  ", line.split("] ", 1)[-1][:150])
stop("rest_gap")
victim.write_bytes(backup_copy)                                   # put the segment back
```

Output:

```text
9 files in the archive:
   000000010000000000000001
   000000010000000000000002
   000000010000000000000003
   000000010000000000000004
   000000010000000000000004.00000028.backup
   000000010000000000000005
   000000010000000000000006
   000000010000000000000007
   000000010000000000000008
restore to the restore point end_of_load: started=True in 5.7 s, rows 260000, same checksum as the primary: True

with segment ...0000000006 missing from the archive: started=False
   FATAL:  recovery ended before configured recovery target was reached
```

The archive holds the first four segments (from before the backup), the `.backup` history file, and segments 5 to 8, written after it. The first restore found everything, replayed the segments up to the restore point `end_of_load`, and the table matched the primary's: 260,000 rows, with the same checksum. In the second, segment 6 was missing. The server started, replayed the segments it had, could not find 6, and stopped with `FATAL: recovery ended before configured recovery target was reached`.

That failure is the good case, because the restore asked for a target and the server noticed it could not reach it. Without a target, recovery "will proceed through all available WAL segments", and the manual says that a normal recovery "will end with a 'file not found' message" [PGArchive]. A missing segment in the middle looks exactly like the normal end of the archive: the server would come up, quietly, at the end of segment 5, with the data of that moment. I did not run that case. The lesson is the check that the manifest cannot do: `pg_verifybackup` examines the log the backup needs, not the log after it, so the continuity of the archive must be monitored separately. List the segment numbers and look for gaps, read `pg_stat_archiver` for failures, and treat a failing `archive_command` as an incident, because the log then piles up in `pg_wal` until the disk fills [PGArchive].

## 11. Recovery targets and timelines

By default, recovery goes to the end of the archive. A target stops it earlier: "at most one of recovery_target, recovery_target_lsn, recovery_target_name, recovery_target_time, or recovery_target_xid can be used", otherwise "an error will be raised" [PGWalConfig]. The time target is the one people expect, and Distributed Systems lecture 8 used it. A **named restore point**, made with `pg_create_restore_point()`, is exact: you create it just before the risky step, so you never guess a clock time [PGAdminFunc]. A transaction id target stops at a given transaction, but "transactions can complete in a different numeric order" [PGWalConfig]; an LSN names a log position. `recovery_target_inclusive` (on by default) says whether to stop just after the target or just before it, and `recovery_target_action` says what happens there: the default, `pause`, "is to allow queries to be executed against the database to check if this recovery target is the most desirable point for recovery" [PGWalConfig].

The block makes an accident and recovers from it three ways. It creates a table `payments`, records the restore point `before_cleanup`, drops the table, and adds 10,000 more rows to `ledger`. Then: (1) recover to the end of the archive; (2) recover to the restore point with the action `pause`, look at the data, then promote; (3) recover from the same backup to the older restore point `end_of_load`, with `promote`.

```python
main.execute("CREATE TABLE payments AS SELECT id, id * 2 AS ref FROM ledger WHERE id <= 1000")
main.execute("SELECT pg_create_restore_point('before_cleanup')")  # a named marker in the log, written just before the risky step
main.execute("DROP TABLE payments")                               # the accident
main.execute("INSERT INTO ledger (id, account, amount_cents) SELECT g, 1 + g % 500, 100 + g % 900 FROM generate_series(260001, 270000) AS g")
before = main.execute("SELECT archived_count FROM pg_stat_archiver").fetchone()[0]
main.execute("SELECT pg_switch_wal()"); wait_archived(before + 1)

def state(port, sql):
    c = server_conn(port); row = c.execute(sql).fetchone(); c.close(); return row

# 1. Recover to the end of the archive: this replays the accident too.
s, ok = restore("rest_end", PRIMARY + 1)
print("recover to the end of the archive: payments table exists:",
      state(PRIMARY + 1, "SELECT to_regclass('payments') IS NOT NULL")[0], "| ledger rows:", state(PRIMARY + 1, "SELECT count(*) FROM ledger")[0])
stop("rest_end")

# 2. Recover to the restore point, and pause there so that a person can look before anything is promoted.
s, ok = restore("rest_point", PRIMARY + 2, {"recovery_target_name": "before_cleanup", "recovery_target_action": "pause"})
print("\nrecover to before_cleanup, action pause:", f"{s:.1f} s",
      "| in recovery:", state(PRIMARY + 2, "SELECT pg_is_in_recovery()")[0],
      "| replay state:", state(PRIMARY + 2, "SELECT pg_get_wal_replay_pause_state()")[0],
      "| payments rows:", state(PRIMARY + 2, "SELECT count(*) FROM payments")[0],
      "| ledger rows:", state(PRIMARY + 2, "SELECT count(*) FROM ledger")[0])
c = server_conn(PRIMARY + 2)
print("timeline before promotion:", c.execute("SELECT timeline_id FROM pg_control_checkpoint()").fetchone()[0])
c.execute("SELECT pg_promote(wait => true)")
c.execute("CHECKPOINT")
print("timeline after promotion: ", c.execute("SELECT timeline_id FROM pg_control_checkpoint()").fetchone()[0])
c.execute("INSERT INTO ledger (id, account, amount_cents) VALUES (999999, 1, 1)")      # new history on the new timeline
c.execute("SELECT pg_switch_wal()")
c.close(); time.sleep(3)

print("\nin the archive now:", [p.name if p.name.endswith(".history") else p.name[:8] + "..." + p.name[-2:] for p in sorted(ARCHIVE.iterdir())
                                 if p.name.endswith(".history") or p.name.startswith("00000002")])
print("00000002.history:", (ARCHIVE / "00000002.history").read_text().strip().replace("\t", "  ").replace("\n", " / "))
stop("rest_point")

# 3. A second recovery from the same backup, to an earlier restore point: the archive now holds two timelines.
s, ok = restore("rest_early", PRIMARY + 3, {"recovery_target_name": "end_of_load", "recovery_target_action": "promote"})
c = server_conn(PRIMARY + 3)
print("\nrecover to end_of_load again: ledger rows", c.execute("SELECT count(*) FROM ledger").fetchone()[0],
      "| timeline", c.execute("SELECT timeline_id FROM pg_control_checkpoint()").fetchone()[0] if c.execute("SELECT pg_is_in_recovery()").fetchone()[0] is False else "(still in recovery)")
c.close()
time.sleep(2)
print("history files:", sorted(p.name for p in ARCHIVE.iterdir() if p.name.endswith(".history")))
for h in sorted(ARCHIVE.glob("*.history")):
    print(f"  {h.name}:", h.read_text().strip().replace("\t", "  ").replace("\n", " / "))
stop("rest_early")
```

Output:

```text
recover to the end of the archive: payments table exists: False | ledger rows: 270000

recover to before_cleanup, action pause: 7.3 s | in recovery: True | replay state: paused | payments rows: 1000 | ledger rows: 260000
timeline before promotion: 1
timeline after promotion:  3

in the archive now: ['00000002.history', '00000002...0A', '00000003.history']
00000002.history: 1  0/A000000  no recovery target specified

recover to end_of_load again: ledger rows 260000 | timeline 4
history files: ['00000002.history', '00000003.history', '00000004.history']
  00000002.history: 1  0/A000000  no recovery target specified
  00000003.history: 1  0/A000000  no recovery target specified /  / 2  0/902A748  at restore point "before_cleanup"
  00000004.history: 1  0/A000000  no recovery target specified /  / 2  0/902A748  at restore point "before_cleanup" /  / 3  0/8000090  at restore point "end_of_load"
```

![[diagram: 08-timelines | Timelines in one archive. Timeline 1 is the primary's own. The first recovery, to the end of the archive, branched timeline 2 at 0/A000000. The second, to before_cleanup, branched timeline 3 from timeline 2 at 0/902A748. The third, to end_of_load, branched timeline 4 from timeline 3 at 0/8000090. Each branch has its own history file.]]

The results, in order. (1) Recovering to the end replayed the `DROP TABLE` as well: the table was gone, and the 10,000 later rows were there, 270,000. Replication and archive replay both reproduce the accident faithfully. (2) Recovering to `before_cleanup` stopped before the `DROP`: the table existed, with its 1,000 rows, and the ledger had 260,000 rows, without the 10,000 honest writes that came after. The server was in recovery, paused, so a person could look before promoting. `pg_promote()` ended recovery and moved the server from timeline 1 to timeline 3. (3) Recovering again to the older point `end_of_load` ended on timeline 4.

The numbering is the lesson. "Whenever an archive recovery completes, a new timeline is created to identify the series of WAL records generated after that recovery", and the timeline number is the first eight digits of the log file names, so a new timeline "does not overwrite the WAL data generated by previous timelines" [PGArchive]. Each recovery here added one. The `.history` files show the parentage: timeline 3 begins at `0/902A748` on timeline 2, "at restore point before_cleanup", and timeline 4 at `0/8000090` on timeline 3. Timeline 2 shares timeline 1's history up to `0/A000000`, so both points lie on the primary's own history; the recoveries named 2 and then 3 as parent because each followed the latest timeline in the archive, and each earlier test restore had archived its timeline there (section 12). History files "are necessary to allow the system to pick the right WAL segment files when recovering from an archive that contains multiple timelines" [PGArchive]. The default `recovery_target_timeline` is `latest`, "the latest timeline found in the archive"; a number or `current` is for "complex re-recovery situations" [PGWalConfig]. You cannot recover into a timeline that branched off before the base backup [PGArchive]. After a point-in-time recovery, note the new timeline number and keep the history files with the archive.

## 12. A restore that writes into the archive

The base backup is a copy of the data directory, and the data directory holds the primary's settings, including `archive_mode = on` and its `archive_command` (in `postgresql.auto.conf`). `restore()` appended only a port and a `restore_command`, so every restored copy in sections 10 and 11 archived its own log into the primary's archive; that is where `00000002.history` and the other history files of section 11 came from. Once, it is harmless. It turns dangerous because of the default from section 11: recovery follows the latest timeline in the archive.

The block restores the same base backup three times, after the primary has moved on to 270,000 rows. First with no target and the defaults. Then with the timeline stated as 1. Then with the timeline stated and archiving switched off in the copy. For each it prints the timeline the restored server ended on, its rows, and the history files it added to the primary's archive.

```python
def archive_files():
    return sorted(p.name for p in ARCHIVE.iterdir())

def restore_and_report(label, name, port, targets):
    """Restore, and report the timeline the copy ended on, its rows, and the history files it added to the primary's archive."""
    before = set(archive_files())
    restore(name, port, targets)
    c = server_conn(port)
    timeline = c.execute("SELECT timeline_id FROM pg_control_checkpoint()").fetchone()[0]
    rows = c.execute("SELECT count(*) FROM ledger").fetchone()[0]
    c.execute("CHECKPOINT"); c.close(); time.sleep(3)             # give the archiver a moment
    stop(name)
    added = sorted(f for f in set(archive_files()) - before if f.endswith(".history"))
    print(f"{label:<36} ended on timeline {timeline}, {rows} rows, history files added: {added}")

print("the primary holds", main.execute("SELECT count(*) FROM ledger").fetchone()[0], "rows; the archive holds", len(archive_files()), "files")
restore_and_report("no target, defaults", "leak_default", PRIMARY + 1, {})
restore_and_report("timeline 1 stated", "leak_timeline", PRIMARY + 1, {"recovery_target_timeline": "1"})
restore_and_report("timeline 1 stated, archiving off", "leak_safe", PRIMARY + 1, {"recovery_target_timeline": "1", "archive_mode": "off"})
```

Output:

```text
the primary holds 270000 rows; the archive holds 17 files
no target, defaults                  ended on timeline 5, 260000 rows, history files added: ['00000005.history']
timeline 1 stated                    ended on timeline 6, 270000 rows, history files added: ['00000006.history']
timeline 1 stated, archiving off     ended on timeline 7, 270000 rows, history files added: []
```

The first restore asked for no target, so it replayed to the end of the archive, and the end of the archive was the drill's: it followed the latest timeline, the branch that the test restores of section 11 had made at `end_of_load`. It ended on a new timeline with 260,000 rows, while the primary holds 270,000. It lost 10,000 committed rows, and said nothing. Restoring the primary after a real failure would have done the same. The second restore states `recovery_target_timeline = '1'`, the primary's own timeline, and has all 270,000 rows. It still archived a new timeline, so the pollution continues. The third, with archiving off in the copy, added nothing to the archive.

The two cures protect against different things. **Archiving off in a restored copy** (`archive_mode = off`, as Distributed Systems lecture 8 does) stops the pollution at its source: a copy made for a test or a drill should never write into the archive of the system it was copied from. **An explicit timeline** protects a restore against an archive that has already been polluted. Use both. I left `restore()` as printed in section 10 on purpose: with archiving off, no history files would have reached the archive, each recovery of section 11 would have made timeline 2 again, and the lesson about timelines would not reproduce.

## 13. The restore drill

A backup is a claim that a restore will work. The drill checks the claim and measures it. The block below is one drill: verify the backup, time the copy, restore to the restore point, and compare the restored table with the primary by row count and checksum, then stop every server the lecture started.

```python
drill_seconds = {}                                               # kept for the worked example

def drill(name, port, targets):
    """One restore drill: verify the backup, restore it, replay, check the data, and say how long each step took."""
    t0 = time.perf_counter()
    v = tool("pg_verifybackup", ROOT / "base", check=False)
    verify_s = time.perf_counter() - t0
    copy_t0 = time.perf_counter(); shutil.rmtree(ROOT / name, ignore_errors=True); shutil.copytree(ROOT / "base", ROOT / name)
    copy_s = time.perf_counter() - copy_t0
    shutil.rmtree(ROOT / name)                                   # restore() makes its own copy; the copy above only times it
    replay_s, ok = restore(name, port, targets)
    c = server_conn(port)
    rows, checksum = c.execute("SELECT count(*), md5(string_agg(id::text || ':' || amount_cents, ',' ORDER BY id)) FROM ledger WHERE id <= 260000").fetchone()
    last = c.execute("SELECT max(created_at) FROM ledger WHERE id <= 260000").fetchone()[0]
    c.close(); stop(name)
    drill_seconds[name] = (verify_s, replay_s)
    print(f"verify {verify_s:.1f} s | copy {copy_s:.1f} s | start and replay {replay_s:.1f} s | verified: {v.returncode == 0} | "
          f"rows {rows} | data identical to the primary: {(rows, checksum) == expected} | newest row {last:%H:%M:%S}")

drill("drill1", PRIMARY + 1, {"recovery_target_name": "end_of_load", "recovery_target_timeline": "1", "archive_mode": "off"})     # the lessons of section 12
print("the primary's own clock now:", f"{main.execute('SELECT now()').fetchone()[0]:%H:%M:%S}")
main.close()
for name in ("main", "rest_ok", "rest_gap", "rest_end", "rest_point", "rest_early", "drill1"):
    stop(name)                                                   # nothing is left running
print("servers still running:", [p.parent.name for p in ROOT.glob("*/postmaster.pid")])
```

Output:

```text
verify 0.5 s | copy 0.4 s | start and replay 6.4 s | verified: True | rows 260000 | data identical to the primary: True | newest row 20:04:12
the primary's own clock now: 20:05:49
servers still running: []
```

The drill passed: the backup verified, the restored table had 260,000 rows with the primary's checksum, and nothing was left running. It also produced the two numbers a drill exists for. The **recovery time**: 0.5 seconds of verification, 0.4 of copying and 6.4 of starting and replaying (between 3.3 and 8.0 across my runs). And the **recovery point**: the newest row restored was written 97 seconds before the primary's clock at the end of the drill, because the restore point was where I told it to stop; a restore loses everything after the point you choose (section 11, case 2).

What a drill should record, each time: when it ran, which backup, the target, the verification result, the time of each step, and what was compared. Run it on a schedule, in a place that does not depend on the system being restored, and keep the numbers next to the objective you promised. Switch archiving off in the restored copy and state the timeline, as the drill above does (section 12). Distributed Systems lecture 8 has the incident checklist for the moment you need it for real; this lecture's contribution is the content of the backup and the habit of the drill.

## Worked example

Add a non-null `region` column to a 200 GB `orders` table on a live system, with a plan for the day the backfill corrupts data. The block below scales this lecture's measurements to that size. Every input is a number printed above, and every output is an extrapolation of a small measurement to a size I did not test.

```python
# Scale this lecture's measurements up to the 200 GB orders table of the worked example. Every input is a number printed above.
orders_mb = 94                                                   # orders with its indexes, from the setup block
gb = 200
scale = gb * 1000 / orders_mb                                    # the worked example's table is this many times the lecture's
rewrite_ms, rewrite_mb = rewrite_stats["ALTER COLUMN TYPE int to bigint"]
backfill_s = backfill_stats["batches of 50,000 + VACUUM"][0]
restore_s = sum(drill_seconds["drill1"])
print(f"the worked example's table is about {scale:,.0f} times the {orders_mb} MB table of this lecture")
print(f"ADD COLUMN with a constant default: a catalog change, {rewrite_stats['ADD COLUMN, constant default'][0]:.0f} ms here, the same at any size")
print(f"a type change that rewrites the table: {rewrite_ms / 1000:.1f} s for {rewrite_mb:.0f} MB here, so about {rewrite_ms / 1000 * gb * 1000 / rewrite_mb / 3600:.1f} hours at {gb} GB,")
print("   all of it under an ACCESS EXCLUSIVE lock")
print(f"backfill in batches of 50,000 with a vacuum after each: {backfill_s:.1f} s per million rows here,"
      f" about {backfill_s * scale / 3600:.1f} hours at {gb} GB, in {int(scale * 1e6 / 50000):,} short transactions")
print(f"VALIDATE CONSTRAINT on a million rows: {validate_ms:.0f} ms here, so about {validate_ms / 1000 * scale / 60:.0f} minutes at {gb} GB, with writes still allowed")
print(f"log written by the backfill: {backfill_stats['batches of 50,000 + VACUUM'][2]:.0f} MB per million rows here, so about {backfill_stats['batches of 50,000 + VACUUM'][2] * scale / 1e6:.2f} TB at {gb} GB")
print(f"copying the base backup: {backup_mb / backup_seconds:.0f} MB/s here, so about {gb * 1000 / (backup_mb / backup_seconds) / 3600:.1f} hours for {gb} GB,"
      " before any log is replayed")
print(f"the drill's verify, start and replay took {restore_s:.1f} s for 4 WAL segments; replay time grows with the log since the backup")
```

Output:

```text
the worked example's table is about 2,128 times the 94 MB table of this lecture
ADD COLUMN with a constant default: a catalog change, 0 ms here, the same at any size
a type change that rewrites the table: 3.2 s for 123 MB here, so about 1.4 hours at 200 GB,
   all of it under an ACCESS EXCLUSIVE lock
backfill in batches of 50,000 with a vacuum after each: 5.8 s per million rows here, about 3.4 hours at 200 GB, in 42,553 short transactions
VALIDATE CONSTRAINT on a million rows: 86 ms here, so about 3 minutes at 200 GB, with writes still allowed
log written by the backfill: 267 MB per million rows here, so about 0.57 TB at 200 GB
copying the base backup: 5 MB/s here, so about 12.2 hours for 200 GB, before any log is replayed
the drill's verify, start and replay took 7.0 s for 4 WAL segments; replay time grows with the log since the backup
```

The plan, step by step. **Expand:** `ADD COLUMN region int` with no default, a catalog change, under a short `lock_timeout` with a retry (sections 1 to 3). **Restore point:** `pg_create_restore_point('before_backfill')` (section 11). **Dual write:** deploy the application writing both. **Backfill:** batches of 50,000 with a vacuum after each, about 43,000 short transactions and about three and a half hours at the measured rate, pausing when the server is busy and recording the last key. Its log is the surprise: about 0.57 TB, which the archive and every standby must carry. **Constraint:** `CHECK (region IS NOT NULL) NOT VALID`, `VALIDATE CONSTRAINT` (about three minutes, writes allowed), `SET NOT NULL` (no scan), then drop the `CHECK` (section 4). A plain `SET NOT NULL` would have scanned 200 GB under `ACCESS EXCLUSIVE`, and a plain type change would have held that lock for about an hour and a half (that line divides by the table's size when it ran, 123 MB; the others scale by 94 MB).

If the backfill corrupts data, the restore is the base backup plus the log up to `before_backfill`. Copying the base backup takes about 12 hours at the 5 MB/s of this run (2.3 hours at the 25 MB/s of an earlier run on a quieter machine); the rate includes a checkpoint and start-up, so it understates a large copy's throughput and varies a lot, which is why the drill should measure it. The replay covers only the log of ordinary work: a target before the backfill stops the replay before the backfill's 0.57 TB. With the target action `pause`, the restored copy can be compared with the damaged data before anything is promoted (section 11).

## Limits and open questions

**Established.** By the manual for version 16 and my runs on PostgreSQL 16.2: everything the blocks print, from the lock modes and the rewrites to the failure of recovery at a gap in the archive and the timeline history files.

**Machine-specific.** Every time. The machine was shared with other work, so a run can differ by a factor of two or more: the replay in the drill took between 3.3 and 8.0 seconds across runs, the volatile-default rewrite between 2.7 and 3.9 seconds, the logical restore between 3.5 and 11.0 seconds, and the base backup copy ran at between 5 and 25 MB/s. The sizes (94 MB, 54 MB, 12 MB, the log per backfill row) are stable enough to compare, and the page and byte counts matter more than the milliseconds. The worked example scales numbers by 2,128; the scaling assumes that time and log grow with size, which I did not test.

**Not run.** `CREATE INDEX CONCURRENTLY` on a table with long-running writers, where the build waits; a `NOT VALID` foreign key taken through `VALIDATE`; dual writing with a trigger; `REINDEX CONCURRENTLY`; recovery to the end of an archive with a gap; `pg_backup_start` and `pg_backup_stop` driven by hand; `-X none` backups; recovery by transaction id or LSN; backups of a standby; and any version except 16.2.

**Open.** How long a restore takes at your size, which only a drill at your size can say; how much log your busiest migration writes; and whether your tool's rollback story is a reverse migration or a restore. The manual has no opinion on that last one, and nor do I beyond section 7.

## In practice

**Decisions it informs.** Which form of a schema change to use; how short to set `lock_timeout`; whether a change is one migration or an expand and contract sequence; whether the backups are logical, physical or both; how long to keep the archive; and the recovery time and recovery point you promise.

**What to look for in a review.** An `ALTER TABLE` with no `lock_timeout`. A type change, a volatile default or a `SET NOT NULL` on a large table. A constraint added without `NOT VALID`. A `CREATE INDEX` without `CONCURRENTLY`, or a `CONCURRENTLY` inside a transaction. A single `UPDATE` that touches every row. A migration that was edited after it was applied. A backup job with no restore step.

**A check to put in the build.** Run every migration against a copy of production-sized data and record its lock modes (the technique of section 1) and its time. Fail the build on a statement that takes `ACCESS EXCLUSIVE` and runs longer than a threshold. After each migration, query `pg_index` for invalid indexes and `pg_constraint` for constraints that are not validated.

**A metric to watch.** The age of the oldest open transaction, because it decides how long a DDL command waits. Archive lag and failures (`pg_stat_archiver`), and the number of log segments waiting in `pg_wal`. The age of the newest base backup and of the last successful drill, and the drill's recovery time against the promise.

**Four more checks.** Set `statement_timeout` as well as `lock_timeout` for migration sessions. Before a large backfill, check replication lag and free disk: its log must reach every standby and the archive. In a drill, switch archiving off in the restored copy and set `recovery_target_timeline` explicitly (section 12). Keep the archive back to the oldest base backup you still keep, and alert on gaps.

**Common mistakes at work.**

> **Common mistake.** Trusting a backup that has never been restored, or a verification tool as a substitute for a restore. `pg_verifybackup` says the files match the manifest, not that the server can use them.

A concrete example: in my run, a plain `CREATE INDEX` on a table of one million rows stopped a writer for 566 ms, and the same index built with `CONCURRENTLY` cost the writer at most 63 ms (19 ms in another run). On a table of a billion rows the plain build would be an outage, and the concurrent one would be a long job with an old-transaction wait at each end.

## Explain it back

<details><summary>Prompt: Why can a one-millisecond ALTER TABLE take a busy site down, and how do you prevent it?</summary>

A good explanation covers:
- `ALTER TABLE` takes `ACCESS EXCLUSIVE` by default, which conflicts with every other lock mode.
- If an old transaction holds a lock on the table, the command waits, and every new query, even a plain read, queues behind it; in my run the reader waited 1.8 seconds with no timeout.
- A `lock_timeout` of a fraction of a second makes the command fail fast, and a retry with a pause tries again; the reader's wait was 0.3 seconds with a 500 ms timeout.

</details>

<details><summary>Prompt: How do you add a NOT NULL column with a backfill to a huge table without an outage?</summary>

A good explanation covers:
- Expand: add the column nullable with no default (catalog change, short lock with `lock_timeout`).
- Write both columns, then backfill in batches, each its own transaction, with a vacuum between batches so the old row versions are reused; one `UPDATE` holds locks for the whole run and doubles the table.
- Add `CHECK ... NOT VALID`, then `VALIDATE CONSTRAINT` under a weak lock, then `SET NOT NULL`, which skips its scan; drop the `CHECK`.

</details>

<details><summary>Prompt: What is in a base backup, and why is it not enough by itself?</summary>

A good explanation covers:
- The data files, the log from the backup's start (so the copy is consistent), `backup_label` (where recovery starts) and `backup_manifest` (every file's size and checksum, the WAL range needed).
- The files were copied while the server ran, so they are inconsistent until the log covering the copy is replayed.
- Anything after the backup comes from the archive, and a gap in the archive ends recovery early; `pg_verifybackup` checks the files and the log the backup needs, not the archive after it.

</details>

<details><summary>Prompt: Restore the database to just before a mistake. Say what you need, what you do, and what a timeline is.</summary>

A good explanation covers:
- A base backup older than the mistake, and every archived log segment from the backup to past the target, with no gaps.
- Copy the backup, set `restore_command` and one target (a named restore point made before the risky step is the most exact), create `recovery.signal`, start, and look before promoting (`pause`).
- The restore loses everything after the target, and a recovery to the end of the archive replays the mistake.
- Each completed recovery creates a new timeline whose history file says where it branched; the number is in the log file names; the default follows the latest.

</details>

## Interview questions

<details><summary>Question: How do you add a column with a default to a huge table?</summary>

**Model answer.** It depends on the default. A constant default is stored in the catalog and needs no rewrite, so it takes a very short lock: in my run, under a millisecond on a million rows. A volatile default, such as a function that differs per row, rewrites the whole table and its indexes under `ACCESS EXCLUSIVE`: 2.7 seconds for 117 MB here, hours at hundreds of gigabytes. For the volatile case, add the column nullable with no default, backfill in batches, and set the default for new rows afterwards. In all cases run the `ALTER` with a short `lock_timeout` and a retry, because even a fast command can queue behind an old transaction and block everyone.

**Common weak answer.** "Just run `ALTER TABLE ... ADD COLUMN ... DEFAULT ...`, it's fast in modern PostgreSQL." Weak because that is true only for a non-volatile default, and it ignores the lock queue.

**Follow-up: How do you check whether a statement rewrote the table?** Compare `pg_relation_filenode` before and after: a rewrite gives the table a new file.

</details>

<details><summary>Question: How do you add a NOT NULL or a foreign key to a big live table?</summary>

**Model answer.** In two steps that move the scan out of the strong lock. For a check or foreign key, add it `NOT VALID`: no scan, a brief lock, and new rows are checked from then on. Then `VALIDATE CONSTRAINT`, which scans the old rows under `SHARE UPDATE EXCLUSIVE`, so reads and writes continue; if it finds a bad row it fails and the table is unchanged (in my run, the old row with amount 0). For `NOT NULL`, add a `CHECK (col IS NOT NULL) NOT VALID`, validate it, then `SET NOT NULL`: with a valid check the scan is skipped, 0.4 ms against 127 ms in my run. Then drop the check.

**Common weak answer.** "Add the constraint at a quiet time." Weak because the scan holds `ACCESS EXCLUSIVE` (or `SHARE ROW EXCLUSIVE` for a foreign key) for as long as the table is large, however quiet it is, and quiet is not guaranteed.

**Follow-up: Does `NOT VALID` mean the constraint is not enforced?** No: it is enforced for new and changed rows; only the old rows are unchecked until `VALIDATE`.

</details>

<details><summary>Question: A migration hung, and the site stopped answering reads. What happened and how do you prevent it?</summary>

**Model answer.** The migration's `ALTER TABLE` needed `ACCESS EXCLUSIVE`, an old transaction held a conflicting lock, so the command waited, and every later query on the table, including plain reads, queued behind the waiting command. The manual describes the mechanism in `pg_blocking_pids`: a process is blocked by one ahead of it in the wait queue. The fix in the moment is to end or cancel the old transaction or the migration. The prevention is `lock_timeout` for the migration's session, with retries, so that it gives up in a fraction of a second; in my run the reader waited 0.3 seconds with a 500 ms timeout against 1.8 seconds without one. Find long transactions before migrating.

**Common weak answer.** "The migration was too slow; make it faster." Weak because the command itself takes a millisecond: the time was spent waiting, not working.

**Follow-up: How do you find who is blocking?** `pg_blocking_pids(pid)` for the waiting backend, and `pg_stat_activity` for sessions that are idle in transaction.

</details>

<details><summary>Question: How do you build an index on a live table, and what if the build fails?</summary>

**Model answer.** `CREATE INDEX CONCURRENTLY`. A plain build takes `SHARE` and stops writes for the whole build: in my run a writer's slowest insert was 566 ms against 63 ms with the concurrent build. The concurrent build scans the table twice and waits for existing transactions, so it takes more total work and cannot run inside a transaction block. If it fails, for example on duplicates in a unique index, it leaves an invalid index (`indisvalid` false) that is ignored by queries but still costs on every write; a unique one that failed in its second scan also goes on enforcing uniqueness. Drop it and run again, or use `REINDEX INDEX CONCURRENTLY`. Check `pg_index` for invalid indexes after every migration.

**Common weak answer.** "Run `CREATE INDEX` at night." Weak because the plain build blocks writes for as long as it runs, and a failed concurrent build needs cleanup.

**Follow-up: Why can a migration tool not wrap this in its usual transaction?** Because the statement cannot run inside a transaction block; the tool must mark it non-transactional and handle a half-done index itself.

</details>

<details><summary>Question: Restore the database to 10:42 yesterday. What do you need and what do you do?</summary>

**Model answer.** I need a physical base backup from before 10:42, and every archived log segment from the backup to past that time, without a gap. I copy the base backup to a new directory, remove the log it carried, switch archiving off in the copy, set `restore_command` to fetch from the archive, set `recovery_target_time` (or, better, a named restore point if one exists) and, if the archive holds other recoveries' timelines, `recovery_target_timeline`, create `recovery.signal` and start the server. I use the action `pause` so I can check the data before I promote. The restore returns to that moment and loses everything after it, so the missing writes are copied back from the damaged server if needed. Afterwards the server is on a new timeline, and I keep its history file. Before relying on any of this, I have done it in a drill.

**Common weak answer.** "Restore last night's `pg_dump`." Weak because a dump restores to the moment it started, and cannot reach 10:42; and its restore rebuilds every index.

**Follow-up: What ends the restore early without an error?** A gap in the archive when no target is set: the server treats the missing file as the end of the log. With a target it stops with "recovery ended before configured recovery target was reached".

</details>

<details><summary>Question: What is a timeline, and why does PostgreSQL have them?</summary>

**Model answer.** A timeline is a numbered branch of WAL history. Whenever a recovery completes, a new timeline starts, so the log written after it cannot overwrite the log of the earlier history; the number is the first part of each log file name. Each new timeline has a history file, which says which timeline it branched from and where, and the reason. In my run, three recoveries from one backup made timelines 2, 3 and 4, each recorded in its history file. They exist so you can try several recovery points by trial and error, and so that a server promoted after a failover is distinguishable from the old primary. By default recovery follows the latest timeline; to return to an earlier one you set `recovery_target_timeline`.

**Common weak answer.** "It is the time up to which you restored." Weak because a timeline is a numbered branch of history and not a timestamp.

**Follow-up: Can you recover into a timeline that branched before your base backup?** No; the manual says you cannot.

</details>

<details><summary>Question: Logical or physical backup, and how do you know it works?</summary>

**Model answer.** Both do different jobs. `pg_dump` is a consistent snapshot of one database at the moment it started, without blocking writers, portable and selective (one table), but it restores only to that moment and rebuilds every index: in my run, a 1,000,000-row database restored from a 12 MB archive in 11.0 seconds (3.5 seconds on a quieter machine). A physical base backup plus the archived log is the whole cluster, restorable to any point, and fast to restore because no index is rebuilt. For production I want the physical backup with an archive, and a periodic logical dump for portability. It works only if a restore has worked: `pg_verifybackup` checks the files against the manifest and the needed log, not everything a server will do, so I run drills that restore, compare the data, and time the steps.

**Common weak answer.** "We have backups, the job reports success." Weak because a job's success says the copy was made, not that it can be restored, and a gap in the archive is invisible until you need it.

**Follow-up: What does `pg_dump` not include?** Roles and tablespaces, which are cluster-wide; `pg_dumpall --globals-only` dumps them.

</details>

## Check yourself

<details><summary>Which `ALTER TABLE` forms did not rewrite the table in the run, though they took `ACCESS EXCLUSIVE`?</summary>Adding a column with no default or a constant default, `DROP COLUMN`, widening `varchar(20)` to `varchar(40)`, and `SET NOT NULL` (which scanned but did not rewrite). The lock level and the rewrite are separate questions.</details>

<details><summary>Why does a `VALIDATE CONSTRAINT` not block writes, when adding the constraint without `NOT VALID` does?</summary>It takes only `SHARE UPDATE EXCLUSIVE`, which does not conflict with reads or writes, and it can do so because new and changed rows are already being checked by the constraint that was added `NOT VALID`; only the old rows need scanning.</details>

<details><summary>What does an invalid index in `pg_index` tell you, and what do you do about it?</summary>A `CREATE INDEX CONCURRENTLY` failed partway, for example on a duplicate in a unique index. The index is ignored by queries but still costs on writes, so drop it and build it again, or use `REINDEX INDEX CONCURRENTLY`.</details>

<details><summary>What are `backup_label` and `backup_manifest` for?</summary>`backup_label` tells recovery where to start: the log position and checkpoint at the backup's start; it must be kept unmodified. `backup_manifest` lists every file with its size and checksum, and the log range the backup needs, so that `pg_verifybackup` can check the files and that the log is present and readable.</details>

<details><summary>Why do three recoveries from one backup produce timelines 2, 3 and 4?</summary>Each completed recovery starts a new timeline, so the log it writes does not overwrite earlier history. Each timeline's history file records which timeline it branched from and at what position.</details>

## References
