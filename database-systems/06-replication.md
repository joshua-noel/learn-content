---
format: 2
course: database-systems
order: 6
slug: replication
title: Replication
promise: Explain how a PostgreSQL standby stays current, say exactly what each commit level waits for and what a failover can lose, and design reads and monitoring around lag.
visibility: public
video: false
minutes: 32
objectives:
  - Explain why the write-ahead log is the unit of physical replication, and read one insert's log records.
  - Say what each synchronous_commit level waits for, and predict which one a given outage or delay will slow down.
  - Measure replication lag and implement a read-your-writes check with log positions.
  - Predict what a cut-off standby and a primary crash do to acknowledged commits under asynchronous and synchronous replication.
  - Choose between FIRST and ANY synchronous standbys, and explain how a slot, a hot-standby conflict and a promotion each change what the primary must keep or what can be lost.
prerequisites:
  - transactions-and-mvcc
  - partitioning-replication-consistency
sources:
  - { id: PGHA, title: "PostgreSQL documentation (version 16), Chapter 27 High Availability, Load Balancing, and Replication", url: "https://www.postgresql.org/docs/16/high-availability.html", used_for: "why replicate; read/write servers are hard to combine" }
  - { id: PGCompare, title: "PostgreSQL documentation (version 16), 27.1 Comparison of Different Solutions", url: "https://www.postgresql.org/docs/16/different-replication-solutions.html", used_for: "the families of replication: shared disk, block device, WAL shipping, logical, trigger-based, middleware, multimaster" }
  - { id: PGLogShip, title: "PostgreSQL documentation (version 16), 27.2 Log-Shipping Standby Servers", url: "https://www.postgresql.org/docs/16/warm-standby.html", used_for: "standby.signal, primary_conninfo, streaming, slots, cascading, synchronous replication, FIRST and ANY" }
  - { id: PGFailover, title: "PostgreSQL documentation (version 16), 27.3 Failover", url: "https://www.postgresql.org/docs/16/warm-standby-failover.html", used_for: "promotion, STONITH, no failure detector, pg_rewind" }
  - { id: PGHotStandby, title: "PostgreSQL documentation (version 16), 27.4 Hot Standby", url: "https://www.postgresql.org/docs/16/hot-standby.html", used_for: "read-only queries on a standby, query conflicts, max_standby_streaming_delay, hot_standby_feedback" }
  - { id: PGWal, title: "PostgreSQL documentation (version 16), 30.3 Write-Ahead Logging (WAL)", url: "https://www.postgresql.org/docs/16/wal-intro.html", used_for: "log before data, redo, sequential log writes" }
  - { id: PGAsyncCommit, title: "PostgreSQL documentation (version 16), 30.4 Asynchronous Commit", url: "https://www.postgresql.org/docs/16/wal-async-commit.html", used_for: "risk window, loss without corruption" }
  - { id: PGWalCfg, title: "PostgreSQL documentation (version 16), 20.5 Write Ahead Log: synchronous_commit", url: "https://www.postgresql.org/docs/16/runtime-config-wal.html", used_for: "the five synchronous_commit levels" }
  - { id: PGReplCfg, title: "PostgreSQL documentation (version 16), 20.6 Replication", url: "https://www.postgresql.org/docs/16/runtime-config-replication.html", used_for: "wal_keep_size, max_slot_wal_keep_size" }
  - { id: PGStatRepl, title: "PostgreSQL documentation (version 16), 28.2 The Cumulative Statistics System: pg_stat_replication", url: "https://www.postgresql.org/docs/16/monitoring-stats.html", used_for: "sent, write, flush and replay positions; write, flush and replay lag" }
  - { id: PGSlots, title: "PostgreSQL documentation (version 16), 53.19 pg_replication_slots", url: "https://www.postgresql.org/docs/16/view-pg-replication-slots.html", used_for: "wal_status values" }
  - { id: PGTimelines, title: "PostgreSQL documentation (version 16), 26.3.5 Timelines", url: "https://www.postgresql.org/docs/16/continuous-archiving.html", used_for: "what a timeline is and why a recovery creates one" }
  - { id: PGLogicalRestrict, title: "PostgreSQL documentation (version 16), 31.6 Restrictions (logical replication)", url: "https://www.postgresql.org/docs/16/logical-replication-restrictions.html", used_for: "schema and DDL, sequence data, large objects and non-table relations are not replicated" }
  - { id: PGLogicalConflicts, title: "PostgreSQL documentation (version 16), 31.5 Conflicts (logical replication)", url: "https://www.postgresql.org/docs/16/logical-replication-conflicts.html", used_for: "incoming data overwrites local changes; a constraint violation stops replication" }
checked: 2026-11-25
---
## In brief

Think of a restaurant with one master reservation book at the host stand. A runner photocopies each new line, in order, into a second book in the back office. If the host stand burns down, the back office has the book, and you carry on from there. The back office can also answer questions like "is table 4 free at eight?" so the host stand is not the only place people ask.

Everything useful and everything hard about **replication** comes from one fact: the copy is made after the line is written, and copying takes time. While the runner is on the way, the two books disagree. You have to decide three things. How long does the host wait before telling the guest "you are booked": until the line is written in the master book, until the runner confirms the back office has it, or until the back office has also read it? What should the back office do when someone asks a question it cannot yet answer correctly? And what happens to lines that were confirmed to a guest, if the master book is destroyed before the runner arrives?

A database answers those questions with settings, and you must know what each setting means, because the defaults favor speed over safety. This lecture follows one database, PostgreSQL 16, and one design, where the thing that travels from primary to copy is the **write-ahead log**, the record of every change. You will run a real primary and a real standby on one machine, measure how long a commit waits at each setting, make the standby fall behind on purpose, cut it off and crash the primary, and count what was lost.

Where the analogy breaks: a runner copies lines on paper, and a person can see that a line is missing. A database copy never knows what it has not yet been sent. It sees only a stream that stops, and a stopped stream looks the same whether the primary is dead, the network is slow, or nothing was written.

## 1. Why copy a database, and what copying costs

There are three reasons to keep more than one copy of your data, and they pull in different directions.

**Availability.** If the server dies, a second server can take over. The PostgreSQL manual puts the goal in one sentence: database servers can work together "to allow a second server to take over quickly if the primary server fails (high availability), or to allow several computers to serve the same data (load balancing)" [PGHA].

**Read capacity.** A copy that can answer queries takes read load off the primary. This is the second half of that sentence, and it comes with a catch. The manual says read-only servers "can be combined relatively easily", and most database servers have a read/write mix, and "read/write servers are much harder to combine" [PGHA]. A copy that is behind is a copy whose answers are old.

Copying a live database can be done in at least six ways, and the manual lists them [PGCompare]: sharing one disk array between servers; mirroring the whole file system block by block; shipping the write-ahead log; sending logical changes per table; replaying changes through triggers; or putting a program in front that sends every SQL statement to every server. Each has a different answer to the same three questions. This lecture teaches the third, which the manual says can be "synchronous or asynchronous" and "can only be done for the entire database server", and then compares it with the logical one at the end [PGCompare].

One boundary. System Design, lecture 5 teaches quorums, consistent hashing and linearizability at the design level. This lecture stays inside one database: what a commit waits for, what the log looks like, what PostgreSQL's settings do. Consensus and distributed transactions belong to the `distributed-systems` course, and PostgreSQL itself does not elect leaders, as section 11 shows.

## 2. The write-ahead log is the unit of replication

A database cannot afford to write every changed page to disk at every commit. A single insert touches a table page and several index pages, scattered across the disk. So PostgreSQL does something cheaper. Its **write-ahead log** (WAL) is a single file stream, written only at the end. The manual states the rule: "changes to data files (where tables and indexes reside) must be written only after those changes have been logged, that is, after WAL records describing the changes have been flushed to permanent storage" [PGWal].

Two consequences follow. A commit needs only one thing on disk, the log record that says the transaction committed. The manual points out the saving: "only the WAL file needs to be flushed to disk to guarantee that a transaction is committed, rather than every data file changed by the transaction", and the log is written sequentially, so syncing it is cheaper than flushing data pages [PGWal]. And after a crash, the server can rebuild its data files by replaying the log from the last checkpoint. The manual calls this "roll-forward recovery, also known as REDO" [PGWal].

Replication uses the same fact: a second server that receives the same log and replays it ends up with the same data files. A standby is a server in a crash recovery that never ends, fed by a stream instead of a file. The manual notes that archiving the log also supports "reverting to any time instant covered by the available WAL data" [PGWal], which is lecture 8.

Every position in the log has an address called a **log sequence number** (LSN), a byte offset into the stream, written like `0/3026060`. LSNs only grow. Almost every number you will read in this lecture is an LSN or a difference between two.

![[diagram: 06-wal-flow | A commit on the primary writes a record to the write-ahead log first and the data pages later. A sender streams the log to the standby, which stores it and replays it into its own data pages. Four positions in this pipeline are tracked: sent, written, flushed and replayed.]]

This is **physical** replication: the unit is a record that says "change these bytes on this page". It copies the whole server, every database and every table, and it needs the same major version and the same on-disk layout on both sides. Section 12 contrasts it with logical replication, which sends row changes instead.

## 3. A standby is a server in endless recovery

To make a standby you take a copy of the primary's data files, called a **base backup**, tell the copy to start in standby mode, and tell it where the primary is. The manual's recipe is short: restore the base backup, create a file `standby.signal` in the data directory, and, for streaming, "fill in `primary_conninfo` with a libpq connection string" that points at the primary [PGLogShip]. "A server enters standby mode if a standby.signal file exists in the data directory when the server is started" [PGLogShip]. Once connected, a **walreceiver** process on the standby talks to a **walsender** process on the primary, which streams WAL records as they are produced [PGLogShip].

You can do all of this with the command-line tools in a few lines. The code below is the harness the rest of the lecture reuses. It starts a primary and a standby on one machine, on ports you choose, with `initdb`, `pg_basebackup` and `pg_ctl`. Run all code blocks in this lecture in order, in one Python session, against PostgreSQL 16 binaries. The harness needs `psycopg` (version 3); I ran it with 3.3.9. Set `BIN` to the folder that holds the PostgreSQL programs (leave it empty if they are on your `PATH`), and `ROOT` to an empty folder.

```python
import pathlib, shutil, statistics, subprocess, threading, time
import psycopg

BIN = ""                          # folder with initdb, pg_ctl, pg_basebackup, pg_waldump; "" if on PATH
ROOT = pathlib.Path("repl-demo")  # an empty working folder
PRIMARY, STANDBY, STANDBY2 = 5433, 5434, 5435
DEVNULL = subprocess.DEVNULL

def tool(name, *args):
    """Run a PostgreSQL command-line tool and return its output."""
    cmd = [str(pathlib.Path(BIN) / name), *map(str, args)]
    return subprocess.run(cmd, capture_output=True, text=True, stdin=DEVNULL, check=True).stdout

def ctl(name, *args, check=True):
    cmd = [str(pathlib.Path(BIN) / "pg_ctl"), "-D", str(ROOT / name), "-w", *args]
    subprocess.run(cmd, stdin=DEVNULL, stdout=DEVNULL, stderr=DEVNULL, check=check)

def start(name):
    ctl(name, "-l", str(ROOT / (name + ".log")), "start")

def stop(name, mode="fast"):
    if (ROOT / name / "postmaster.pid").exists():
        ctl(name, "-m", mode, "stop", check=False)

def conn(port):
    return psycopg.connect(host="127.0.0.1", port=port, user="postgres", autocommit=True)

def q(port, sql, *args):
    with conn(port) as c:
        cur = c.execute(sql, args or None)
        return cur.fetchall() if cur.description else None

def new_primary(name="primary", port=PRIMARY):
    stop(name); shutil.rmtree(ROOT / name, ignore_errors=True)
    tool("initdb", "-D", ROOT / name, "-U", "postgres", "-A", "trust", "-E", "UTF8")  # trust: local demo only
    with open(ROOT / name / "postgresql.conf", "a") as f:
        f.write(f"port = {port}\nlisten_addresses = '127.0.0.1'\n")
    start(name)

def new_standby(name, port, app, source=PRIMARY, extra=""):
    stop(name); shutil.rmtree(ROOT / name, ignore_errors=True)
    tool("pg_basebackup", "-D", ROOT / name, "-R", "-X", "stream", "-c", "fast",
         "-d", f"host=127.0.0.1 port={source} user=postgres application_name={app}")
    with open(ROOT / name / "postgresql.conf", "a") as f:
        f.write(f"port = {port}\n{extra}\n")
    start(name)

def config(port, **settings):
    """Change settings on a running server and reload it."""
    for key, value in settings.items():
        q(port, f"ALTER SYSTEM SET {key} = '{value}'")
    q(port, "SELECT pg_reload_conf()")
    time.sleep(1)
```

Now start a pair and ask the primary what it sees:

```python
new_primary()
new_standby("standby", STANDBY, "s1")
time.sleep(1)
for row in q(PRIMARY, "SELECT application_name, state, sync_state, write_lag, flush_lag, replay_lag FROM pg_stat_replication"):
    print(row)
print("standby is in recovery:", q(STANDBY, "SELECT pg_is_in_recovery()")[0][0])
```

```text
('s1', 'streaming', 'async', datetime.timedelta(microseconds=50), datetime.timedelta(microseconds=50), datetime.timedelta(microseconds=50))
standby is in recovery: True
```

The primary's view `pg_stat_replication` has one row per connected standby. The standby is `streaming`, and `async` says it is not one the primary waits for. The view tracks four log positions for each standby, defined in the manual as the last location "sent on this connection", "written to disk by this standby server", "flushed to disk by this standby server", and "replayed into the database on this standby server" [PGStatRepl]. Three lag columns turn those positions into time: `write_lag`, `flush_lag` and `replay_lag`. Each is the time between flushing recent WAL locally and receiving notice that the standby has done the matching step [PGStatRepl]. The manual adds that they "represent the commit delay that was (or would have been) introduced by each synchronous commit level, if the remote server was configured as a synchronous standby" [PGStatRepl]. That sentence is the bridge to section 5.

The standby accepts connections too. This is **hot standby**: "all such connections are strictly read-only; not even temporary tables may be written" [PGHotStandby]. A session can check where it is with `SHOW in_hot_standby`, and `pg_is_in_recovery()` returns true, as above.

## 4. The log you can read

`pg_waldump` prints the records in a range of the log. Insert one row and look at what was written:

```python
q(PRIMARY, "CREATE TABLE seats (id int PRIMARY KEY, holder text)")
q(PRIMARY, "INSERT INTO seats VALUES (0, 'warm-up')")   # the first insert also builds the index root
a = q(PRIMARY, "SELECT pg_current_wal_lsn()")[0][0]
q(PRIMARY, "INSERT INTO seats VALUES (1, 'alice')")
b = q(PRIMARY, "SELECT pg_current_wal_lsn()")[0][0]
print("one insert wrote", q(PRIMARY, "SELECT pg_wal_lsn_diff(%s, %s)", b, a)[0][0], "bytes of WAL")
print(tool("pg_waldump", "-p", ROOT / "primary" / "pg_wal", "-s", a, "-e", b))

a = b
for i in range(2, 1002):
    q(PRIMARY, "INSERT INTO seats VALUES (%s, 'x')", i)
b = q(PRIMARY, "SELECT pg_current_wal_lsn()")[0][0]
print("1,000 one-row transactions:", q(PRIMARY, "SELECT pg_wal_lsn_diff(%s, %s) / 1000", b, a)[0][0], "bytes each")
```

```text
one insert wrote 176 bytes of WAL
rmgr: Heap        len (rec/tot):     65/    65, tx:        732, lsn: 0/030260B8, prev 0/03026090, desc: INSERT off: 2, flags: 0x00, blkref #0: rel 1663/5/16384 blk 0
rmgr: Btree       len (rec/tot):     64/    64, tx:        732, lsn: 0/03026100, prev 0/030260B8, desc: INSERT_LEAF off: 2, blkref #0: rel 1663/5/16389 blk 1
rmgr: Transaction len (rec/tot):     34/    34, tx:        732, lsn: 0/03026140, prev 0/03026100, desc: COMMIT 2026-11-25 00:15:20.912247 SA Western Standard Time

1,000 one-row transactions: 170.1680000000000000 bytes each
```

Read it left to right. Three records, all in transaction 732. A **heap** record inserts the row into table page 0. A **btree** record inserts the key into the primary-key index. A **transaction** record is the commit. Each record carries the address of the page it changes (`rel 1663/5/16384 blk 0`: tablespace, database and relation numbers, and block). The first insert into a fresh table also builds the index root, which is why the first insert in my earlier trial cost 288 bytes.

The LSN difference was 176 bytes. Each record starts on an eight-byte boundary, so the 65, 64 and 34 byte records take 72, 64 and 40 bytes (my reading of the arithmetic, not the manual's). In steady state, 1,000 one-row transactions wrote 170.2 bytes each.

This is the number that sizes replication. A standby needs bandwidth for the rate at which WAL is generated, and the manual says so plainly: "the network bandwidth must be higher than the rate of generation of WAL data" [PGLogShip]. For a small row at 1,500 commits per second, that is about 255 KB per second. Bulk loads and wide rows write far more, and a page's first change after a checkpoint can log the whole page, which I did not measure here.

## 5. What a commit waits for

When a client sends `COMMIT`, the server must decide when to say "done". `synchronous_commit` controls that, and it takes five values. The manual's description is exact [PGWalCfg]:

- `off`: do not wait for the log to be flushed to local disk at all. Success is reported at once, and a crash can lose the last transactions. The maximum delay is three times `wal_writer_delay`.
- `local`: wait for the local flush, and do not wait for any standby.
- `on` (the default): wait for the local flush; and if synchronous standbys are configured, wait until they have "received the commit record of the transaction and flushed it to durable storage".
- `remote_write`: wait until the standby has received the commit record and written it to its operating system, but not flushed it. This survives a crash of the standby's PostgreSQL, but not of its operating system.
- `remote_apply`: wait until the standby has also replayed the record, "so that it has become visible to queries on the standby". The manual warns that this "will cause much larger commit delays".

Two facts keep the picture honest. First, with no synchronous standby configured, `remote_write` and `remote_apply` behave exactly like `on` [PGWalCfg]. Second, `off` is about the local disk, and it is not an unsafe corruption mode. The manual stresses the difference from turning off `fsync`: "the database state will be just the same as if those transactions had been aborted cleanly", and transactions are lost in order, so a later transaction never survives while an earlier one it depends on is lost [PGWalCfg] [PGAsyncCommit].

![[diagram: 06-commit-levels | The five synchronous_commit levels with the median commit time I measured on loopback: off 0.09 ms, local 0.20, on 0.35, remote write 0.35, remote apply 0.40. With a 200 ms apply delay on the standby, only remote apply changes, to 203 ms.]]

The setting is per transaction. "It is therefore possible, and useful, to have some transactions commit synchronously and others asynchronously", for example with `SET LOCAL synchronous_commit TO OFF` inside one transaction [PGWalCfg]. The manual gives the planning case: 10% of changes are important customer details and 90% are chat messages, so use synchronous replication for the first and not for the second [PGLogShip].

Here is the measurement. The code makes the standby from section 3 a synchronous one by naming it in `synchronous_standby_names`, then times 300 single-row inserts at each level. It does it twice: once with the standby replaying immediately, once with `recovery_min_apply_delay = '200ms'`, a documented standby setting that holds each replay back by that long.

```python
def commit_ms(level, first_id, n=300):
    with conn(PRIMARY) as c:
        c.execute(f"SET synchronous_commit = {level}")
        times = []
        for i in range(first_id, first_id + n):
            t0 = time.perf_counter()
            c.execute("INSERT INTO seats VALUES (%s, 'm')", (i,))
            times.append((time.perf_counter() - t0) * 1000)
    times.sort()
    return statistics.median(times), times[int(0.95 * n)]

config(PRIMARY, synchronous_standby_names="s1")              # from now on, the standby is a synchronous one
next_id = 10000
print("apply delay on the standby | level | median ms | 95th percentile ms")
for delay in ("0", "200ms"):
    config(STANDBY, recovery_min_apply_delay=delay)
    for level in ("off", "local", "on", "remote_write", "remote_apply"):
        median, p95 = commit_ms(level, next_id)
        next_id += 1000
        print(f"{delay:>5} | {level:<12} | {median:7.2f} | {p95:7.2f}")

config(PRIMARY, synchronous_standby_names="")        # back to asynchronous
config(STANDBY, recovery_min_apply_delay="0")
```

```text
apply delay on the standby | level | median ms | 95th percentile ms
    0 | off          |    0.09 |    0.13
    0 | local        |    0.20 |    0.25
    0 | on           |    0.35 |    0.44
    0 | remote_write |    0.35 |    0.44
    0 | remote_apply |    0.40 |    0.46
200ms | off          |    0.09 |    0.14
200ms | local        |    0.19 |    0.26
200ms | on           |    0.37 |    0.51
200ms | remote_write |    0.35 |    0.46
200ms | remote_apply |  203.05 |  206.92
```

These are my results on one machine (PostgreSQL 16.2, Windows, same host, loopback, 300 inserts per row, one run). The ordering follows the manual: each level waits for more than the one before. The gaps between `on`, `remote_write` and `remote_apply` are small because a round trip on one machine is a fraction of a millisecond. On a real network each standby-waiting level adds at least one: "the minimum wait time is the round-trip time between primary and standby" [PGLogShip]. The second block is the instructive one: a standby slow to replay costs `remote_apply` the full delay, 203 ms, and the other levels nothing, because they never waited for replay.

## 6. Lag, and reads that go backward in time

**Replication lag** is how far the standby is behind the primary, either as bytes of log (the difference between two LSNs) or as time. Time is what users feel. Measure it directly: write a row on the primary, then ask the standby for it until it appears. The first part of the next block does this 200 times on loopback.

The second part of the block creates the problem on purpose. It slows the standby's replay by 300 ms, writes Bob's seat on the primary, and reads from the standby at once. Then it applies the fix: note the log position of the commit, and wait until the standby's replay position has reached it.

```python
with conn(PRIMARY) as p, conn(STANDBY) as s:
    delays = []
    for i in range(20000, 20200):
        p.execute("INSERT INTO seats VALUES (%s, 'y')", (i,))
        t0 = time.perf_counter()
        while not s.execute("SELECT 1 FROM seats WHERE id = %s", (i,)).fetchone():
            pass
        delays.append((time.perf_counter() - t0) * 1000)
    delays.sort()
    print(f"write to visible on the standby, 200 inserts: median {statistics.median(delays):.2f} ms, "
          f"95th percentile {delays[189]:.2f} ms, max {delays[-1]:.2f} ms")

config(STANDBY, recovery_min_apply_delay="300ms")           # make the standby 300 ms slower, on purpose
q(PRIMARY, "INSERT INTO seats VALUES (30000, 'bob')")
lsn = q(PRIMARY, "SELECT pg_current_wal_lsn()")[0][0]        # at or after Bob's commit
t0 = time.perf_counter()
print("read at once      :", q(STANDBY, "SELECT holder FROM seats WHERE id = 30000"))
polls = 0
while not q(STANDBY, "SELECT pg_last_wal_replay_lsn() >= %s::pg_lsn", lsn)[0][0]:
    polls += 1
    time.sleep(0.01)
print("read after the LSN:", q(STANDBY, "SELECT holder FROM seats WHERE id = 30000"),
      f"{(time.perf_counter() - t0) * 1000:.0f} ms, {polls} polls")
config(STANDBY, recovery_min_apply_delay="0")
```

```text
write to visible on the standby, 200 inserts: median 0.23 ms, 95th percentile 0.54 ms, max 3.79 ms
read at once      : []
read after the LSN: [('bob',)] 355 ms, 6 polls
```

![[diagram: 06-lag-read | A commit on the primary at time zero. The standby has a 300 ms apply delay. A read at once finds no row. A read that first polls until the standby's replay position passes the commit's log position finds the row after 355 ms.]]

Two conclusions, both limited to my setup. With no delay, a write was visible on the standby after a median of 0.23 ms, and the slowest of 200 took 3.79 ms. That is a measurement of a quiet loopback link, and it says nothing about a busy production system or a wide-area link. The manual's own figure for streaming replication is that the delay is "typically under one second assuming the standby is powerful enough to keep up with the load" [PGLogShip]. Second, with a standby that is behind, a read right after a write returned nothing. A user who saves a change and reloads a page served by the standby sees the change vanish.

The fix is a **read-your-writes** guarantee built from log positions. `pg_current_wal_lsn()` on the primary right after the commit returns a position at or after the commit record. `pg_last_wal_replay_lsn()` on the standby says how far replay has reached. When the second is at or past the first, the standby can see the write. The loop above polled six times and took 355 ms, which is the 300 ms delay plus polling and the standby's own apply cycle. In an application you would carry the LSN with the user's session and, for that user's reads, either wait briefly as the code does, or send the read to the primary if the standby is not there yet.

There is a built-in alternative that moves the wait into the commit. With `synchronous_commit = remote_apply`, a commit returns only when the synchronous standby has replayed it, so a read from that standby afterward sees the write. The manual says that "in simple cases, this allows for load balancing with causal consistency" [PGLogShip]. The cost is the commit delay you measured, and it covers only the standbys named as synchronous. A read from a different standby is not protected.

## 7. When the standby is gone: what asynchronous and synchronous replication do

The most important experiment in this lecture asks what happens to a commit that the primary acknowledged when the standby cannot be reached, and then the primary dies. It is built from four steps, run once with the default asynchronous replication and once with a synchronous standby:

1. Write 200 rows, so both servers have them.
2. Cut the standby off: point its `primary_conninfo` at a port where nothing listens. This is a disconnect, which is simpler than a real network partition.
3. Keep writing on the primary and count what it acknowledges.
4. Crash the primary (`pg_ctl stop -m immediate`, the same as a power failure for these purposes), promote the standby, and count its rows.

```python
def cut_off(standby_port):
    """Point the standby at a port where nothing listens, so it stops receiving WAL."""
    config(standby_port, primary_conninfo="host=127.0.0.1 port=1 user=postgres")
    while q(PRIMARY, "SELECT count(*) FROM pg_stat_replication")[0][0]:
        time.sleep(0.2)

def crash_and_promote():
    stop("primary", "immediate")                              # the same as a crash
    ctl("standby", "promote")
    time.sleep(1)
    rows, top = q(STANDBY, "SELECT count(*), max(id) FROM log")[0]
    timeline = q(STANDBY, "SELECT timeline_id FROM pg_control_checkpoint()")[0][0]
    return rows, top, timeline

print("--- asynchronous replication")
new_primary(); q(PRIMARY, "CREATE TABLE log (id int PRIMARY KEY)")
new_standby("standby", STANDBY, "s1"); time.sleep(1)
for i in range(1, 201):
    q(PRIMARY, "INSERT INTO log VALUES (%s)", i)
cut_off(STANDBY)
for i in range(201, 301):
    q(PRIMARY, "INSERT INTO log VALUES (%s)", i)              # every one of these is acknowledged
print("primary holds", q(PRIMARY, "SELECT count(*) FROM log")[0][0], "rows")
print("after crash and promotion (rows, highest id, timeline):", crash_and_promote())

print("--- synchronous replication")
new_primary(); q(PRIMARY, "CREATE TABLE log (id int PRIMARY KEY)")
config(PRIMARY, synchronous_standby_names="s1")
new_standby("standby", STANDBY, "s1"); time.sleep(1)
for i in range(1, 201):
    q(PRIMARY, "INSERT INTO log VALUES (%s)", i)
cut_off(STANDBY)
outcome = {}
def blocked_insert():
    with conn(PRIMARY) as c:
        c.add_notice_handler(lambda d: outcome.setdefault("notice", d.message_primary))
        t0 = time.perf_counter()
        c.execute("INSERT INTO log VALUES (201)")
        outcome["seconds"] = round(time.perf_counter() - t0, 1)
worker = threading.Thread(target=blocked_insert)
worker.start()
time.sleep(5)
print("after 5 s the insert is still waiting:", worker.is_alive())
print(q(PRIMARY, "SELECT wait_event_type, wait_event FROM pg_stat_activity WHERE query LIKE 'INSERT INTO log%'"))
q(PRIMARY, "SELECT pg_cancel_backend(pid) FROM pg_stat_activity WHERE query LIKE 'INSERT INTO log%'")
worker.join()
print(outcome)
print("primary now shows", q(PRIMARY, "SELECT count(*), max(id) FROM log")[0])
print("after crash and promotion (rows, highest id, timeline):", crash_and_promote())
```

```text
--- asynchronous replication
primary holds 300 rows
after crash and promotion (rows, highest id, timeline): (200, 200, 2)
--- synchronous replication
after 5 s the insert is still waiting: True
[('IPC', 'SyncRep')]
{'notice': 'canceling wait for synchronous replication due to user request', 'seconds': 5.0}
primary now shows (201, 201)
after crash and promotion (rows, highest id, timeline): (200, 200, 2)
```

![[diagram: 06-loss | Rows after a cut-off standby and a primary crash. Asynchronous: the primary acknowledged 300 rows, the promoted standby has 200, so 100 acknowledged commits are gone. Synchronous: the insert of row 201 waited for the standby, was canceled after five seconds, showed on the primary, and was also lost; no acknowledged commit was lost.]]

Read the asynchronous case first. The primary acknowledged 100 inserts while the standby could not receive them. Then it crashed, and the promoted standby had 200 rows, not 300. All 100 acknowledged commits are gone, and nothing in the standby's data says that they ever existed. Two more things happened. The standby became a new **timeline**, number 2 (section 11). And the loss is not corruption: the standby is a consistent database as of row 200. This matches the manual's statement about asynchronous commit in general: the risk is "of data loss, not data corruption" [PGAsyncCommit].

Now the synchronous case. After the cut-off, the 201st insert did not return. It was waiting for a standby that would not answer. The primary's own `pg_stat_activity` showed the wait: `IPC` and `SyncRep`. The manual predicts this: commits "may never be completed if any one of the synchronous standbys should crash" [PGLogShip]. I let it wait five seconds and canceled the statement. The server answered with a notice, `canceling wait for synchronous replication due to user request`, and the insert returned. The row is now visible on the primary: 201 rows. It was committed locally. But the standby never had it, and after the crash and promotion the promoted server had 200 rows. The canceled commit had been shown to the primary's other sessions but never acknowledged as replicated, and it vanished at failover.

The two halves show the trade. Asynchronous replication keeps the primary available and can lose acknowledged commits. Synchronous replication lost nothing it had acknowledged as replicated, and paid by making writes wait while the standby was gone. The manual states the guarantee: "the only possibility that data can be lost is if both the primary and the standby suffer crashes at the same time" [PGLogShip].

> **Common mistake.** Canceling a hung commit and assuming the transaction did not happen. After the cancel, the row was committed on the primary. A client that sees a canceled or timed-out commit must treat the outcome as unknown and check, in the same way it treats a timeout to any other service (System Design, lecture 2).

## 8. More than one standby: FIRST and ANY

One synchronous standby makes the standby a single point of failure for writes. The manual's own advice is to "keep as many synchronous standbys as requested", by naming more potential ones [PGLogShip]. `synchronous_standby_names` has two forms [PGLogShip]:

- `FIRST 2 (s1, s2, s3)`: priority-based. The two earliest names in the list that are connected are the synchronous standbys. The rest are "potential" and take over when a synchronous standby disconnects.
- `ANY 2 (s1, s2, s3)`: quorum-based. A commit waits for any two of the listed standbys.

The code starts two standbys and tries both forms. It uses `ANY 1 (s1, s2)` first, stops standbys one at a time, and then switches to `FIRST 1 (s1, s2)`.

```python
def states():
    return q(PRIMARY, "SELECT application_name, sync_state FROM pg_stat_replication ORDER BY 1")

def insert_with_timeout(i, seconds=4):
    done = {}
    def run():
        t0 = time.perf_counter()
        q(PRIMARY, "INSERT INTO log VALUES (%s)", i)
        done["seconds"] = round(time.perf_counter() - t0, 2)
    worker = threading.Thread(target=run); worker.start(); worker.join(seconds)
    return worker, done

stop("standby")                                    # left over from the last block
new_primary(); q(PRIMARY, "CREATE TABLE log (id int PRIMARY KEY)")
new_standby("s1", STANDBY, "s1"); new_standby("s2", STANDBY2, "s2"); time.sleep(1)

config(PRIMARY, synchronous_standby_names="ANY 1 (s1, s2)")
print("ANY 1 (s1, s2):", states())
stop("s2"); time.sleep(1)
print("s2 stopped    :", states(), "- insert took", insert_with_timeout(1)[1])
stop("s1"); time.sleep(1)
worker, done = insert_with_timeout(2)
print("s1 stopped too: still waiting after 4 s:", worker.is_alive())
start("s1"); worker.join(20)
print("s1 restarted  : released,", done)

start("s2"); time.sleep(2)
config(PRIMARY, synchronous_standby_names="FIRST 1 (s1, s2)")
print("FIRST 1 (s1, s2):", states())
stop("s1"); time.sleep(1.5)
print("s1 stopped      :", states(), "- insert took", insert_with_timeout(3)[1])
```

```text
ANY 1 (s1, s2): [('s1', 'quorum'), ('s2', 'quorum')]
s2 stopped    : [('s1', 'quorum')] - insert took {'seconds': 0.09}
s1 stopped too: still waiting after 4 s: True
s1 restarted  : released, {'seconds': 4.32}
FIRST 1 (s1, s2): [('s1', 'sync'), ('s2', 'potential')]
s1 stopped      : [('s2', 'sync')] - insert took {'seconds': 0.03}
```

The `sync_state` column shows the roles: `quorum` for both standbys under `ANY`, `sync` and `potential` under `FIRST`. With `ANY 1`, losing one of two standbys cost nothing: the commit needed one answer and had one. Losing both blocked the commit, and it was released as soon as one came back (4.32 s after it started). With `FIRST 1`, when the first standby stopped, the second was promoted at once from `potential` to `sync`, and the next insert took 0.03 s.

To tolerate $f$ failed standbys and still commit, name at least $f + 1$ synchronous candidates, as in the design lecture's quorums. With too few standbys alive, writes block: they do not fail. Which copy becomes the leader after a failure is a different problem, which section 11 shows PostgreSQL leaves to other software.

## 9. Reading from a standby: query conflicts

A standby that answers queries is not a passive file. It is replaying the primary's changes while queries run, and some changes cannot be replayed under a running query. The manual's clearest example: an administrator runs `DROP TABLE` on the primary while a query reads that table on the standby. On the primary, the `DROP` would wait. But "the primary doesn't have information about what queries are running on the standby, so it will not wait for any such standby queries", and the standby must apply the record [PGHotStandby].

The common case is quieter. `VACUUM` on the primary removes dead row versions (Lecture 3). That removal is logged, and replayed on the standby. A query on the standby with an old snapshot may still need those row versions. This is a **recovery conflict**. The standby has to choose between delaying replay, which makes it fall behind, and canceling the query. The setting `max_standby_streaming_delay` bounds the delay: queries that conflict "will be canceled once it has taken longer than the relevant delay setting to apply any newly-received WAL data" [PGHotStandby]. The manual compares a finite value to `statement_timeout` for queries on busy tables.

The code sets the delay to one second on the standby and runs a four-second query there at the Repeatable Read level, so it keeps one snapshot. While it runs, the primary deletes 1,000 rows and vacuums. Then it repeats with the standby setting `hot_standby_feedback = on`.

```python
new_primary()
q(PRIMARY, "CREATE TABLE big AS SELECT g AS id, repeat('x', 50) AS v FROM generate_series(1, 20000) g")
new_standby("standby", STANDBY, "s1", extra="max_standby_streaming_delay = '1s'"); time.sleep(1)

def long_report_during_vacuum(feedback):
    config(STANDBY, hot_standby_feedback=feedback)
    q(PRIMARY, "INSERT INTO big SELECT g + 100000, 'y' FROM generate_series(1, 1000) g")
    result = {}
    def report():
        with conn(STANDBY) as s:
            s.execute("BEGIN ISOLATION LEVEL REPEATABLE READ")
            t0 = time.perf_counter()
            try:
                result["rows"] = s.execute("SELECT count(*) FROM big, (SELECT pg_sleep(4)) AS wait").fetchone()[0]
            except psycopg.Error as e:
                result["error"] = f"{e.sqlstate} {str(e).splitlines()[0]}"
            result["seconds"] = round(time.perf_counter() - t0, 1)
    worker = threading.Thread(target=report); worker.start(); time.sleep(1)
    q(PRIMARY, "DELETE FROM big WHERE id > 100000")
    q(PRIMARY, "VACUUM big")                                  # removes the 1,000 dead rows, if allowed to
    worker.join()
    return result

print("feedback off:", long_report_during_vacuum("off"))
print("feedback on :", long_report_during_vacuum("on"))
print("conflicts counted on the standby:", q(STANDBY, "SELECT confl_snapshot FROM pg_stat_database_conflicts WHERE datname = 'postgres'")[0][0])
```

```text
feedback off: {'error': '40001 canceling statement due to conflict with recovery', 'seconds': 2.1}
feedback on : {'rows': 21000, 'seconds': 4.0}
conflicts counted on the standby: 1
```

![[diagram: 06-conflict | A four-second query on the standby while the primary deletes and vacuums. With feedback off, the standby cancels it after its one-second limit, at 2.1 s, with error 40001. With feedback on, the primary keeps the dead rows and the query finishes at 4.0 s.]]

With feedback off, the query was canceled at 2.1 seconds, with SQLSTATE `40001`, the code PostgreSQL also uses for serialization failures (System Design, lecture 3), and the standby's `pg_stat_database_conflicts` counted one snapshot conflict. The manual says such a canceled query "may well succeed if it is executed again", because whether it conflicts depends on which records happen to be replayed [PGHotStandby]. With feedback on, the standby tells the primary the oldest snapshot it needs, the primary's `VACUUM` leaves those row versions in place, and the query finished with the right answer. The price is documented: the setting "will delay cleanup of dead rows on the primary, which may result in undesirable table bloat" [PGHotStandby]. The cleanup situation, the manual adds, "will be no worse than if the standby queries were running directly on the primary server". You have not removed the cost of the long query. You have moved it to the primary's storage.

Long reports on a standby therefore pay somewhere: in lag (a large delay), in cancellations (the default, paid in retries), or in primary bloat (feedback). A dedicated reporting standby with a large delay accepts staleness.

## 10. Replication slots and the log the primary must keep

If a standby is away for a while, where does it resume? The primary must still have the log it missed. By default it does not promise to. `wal_keep_size` keeps a minimum amount of old log "in case a standby server needs to fetch them", and if the standby falls further behind than that, "the sending server might remove a WAL segment still needed by the standby, in which case the replication connection will be terminated" [PGReplCfg].

A **replication slot** is the stronger tool. "Replication slots provide an automated way to ensure that the primary does not remove WAL segments until they have been received by all standbys", and that it does not remove rows that "could cause a recovery conflict even when the standby is disconnected" [PGLogShip]. The manual states the cost in the next sentence: "replication slots can retain so many WAL segments that they fill up the space allocated for pg_wal; `max_slot_wal_keep_size` limits the size of WAL files retained by replication slots" [PGLogShip].

The code creates a slot, names it in the standby's configuration, stops the standby and keeps writing. After each round it reports the slot's `wal_status` and how much log the slot is holding. Then it sets `max_slot_wal_keep_size` to 64 MB and writes again.

```python
def wal_mb():
    return round(sum(f.stat().st_size for f in (ROOT / "primary" / "pg_wal").rglob("*") if f.is_file()) / 1e6)

new_primary(); q(PRIMARY, "CREATE TABLE big (id int, v text)")
q(PRIMARY, "SELECT pg_create_physical_replication_slot('s1_slot', true)")
new_standby("standby", STANDBY, "s1", extra="primary_slot_name = 's1_slot'"); time.sleep(1)
stop("standby")                                               # the standby goes away for a while

def write_and_report(label):
    q(PRIMARY, "INSERT INTO big SELECT g, repeat('z', 200) FROM generate_series(1, 100000) g")
    q(PRIMARY, "CHECKPOINT")
    row = q(PRIMARY, "SELECT wal_status, round(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) / 1e6) "
                     "FROM pg_replication_slots WHERE slot_name = 's1_slot'")[0]
    print(f"{label:<28} slot status {row[0]:<9} WAL kept for the slot: {row[1]} MB, pg_wal folder: {wal_mb()} MB")

for round_no in range(1, 4):
    write_and_report(f"standby down, round {round_no}")
config(PRIMARY, max_slot_wal_keep_size="64MB")
write_and_report("after max_slot_wal_keep_size")

for name in ("primary", "s1", "s2", "standby"):
    stop(name)                                                # nothing is left running
```

```text
standby down, round 1        slot status reserved  WAL kept for the slot: 26 MB, pg_wal folder: 67 MB
standby down, round 2        slot status reserved  WAL kept for the slot: 53 MB, pg_wal folder: 67 MB
standby down, round 3        slot status reserved  WAL kept for the slot: 79 MB, pg_wal folder: 84 MB
after max_slot_wal_keep_size slot status lost      WAL kept for the slot: None MB, pg_wal folder: 117 MB
```

![[diagram: 06-slot-wal | Log kept for a slot while its standby is away: 26, 53 and 79 MB over three rounds, status reserved. After the limit is set to 64 MB and more log is written, the slot is lost and the standby can no longer catch up from the primary.]]

The slot held 26, 53 and 79 MB: the log the standby had not yet received. `wal_status` has four values: `reserved` (the claimed files "are within max_wal_size"), `extended` (`max_wal_size` is exceeded but the files are still retained), `unreserved` (the slot "no longer retains the required WAL files and some of them are to be removed at the next checkpoint"), and `lost` [PGSlots]. After the 64 MB limit and more writing, the status became `lost`: that standby cannot resume from the stream and must be rebuilt from a new base backup. The size of the `pg_wal` folder (67, 67, 84 and 117 MB) was a poor gauge in my run, since cleanup waits for checkpoints.

The lesson is operational. An unused slot is a time bomb: the primary's disk fills while the slot waits for a standby that is never coming back. Monitor the retained bytes per slot (the code's `pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)`), alert well before the disk limit, and drop slots whose standbys are decommissioned.

## 11. Failover, timelines and the old primary

When the primary fails, someone has to turn the standby into the new primary. The manual's instruction: "run `pg_ctl promote` or call `pg_promote()`" [PGFailover]. The code in section 7 did this with `pg_ctl promote`. After it, the standby accepted writes and reported timeline 2.

A **timeline** is PostgreSQL's way of keeping histories apart. "Whenever an archive recovery completes, a new timeline is created to identify the series of WAL records generated after that recovery", and the timeline number is part of the log file names, "so a new timeline does not overwrite the WAL data generated by previous timelines" [PGTimelines]. A promotion starts a new timeline in the same way. After it, the old primary's history and the new primary's history can differ: in section 7, the 100 acknowledged commits exist only in timeline 1's log on the dead machine. Timelines do not bring them back. They make the divergence explicit, so that a server with the old history cannot be mistaken for one with the new.

What PostgreSQL does not do is decide when to fail over. The manual is direct: "PostgreSQL does not provide the system software required to identify a failure on the primary and notify the standby database server. Many such tools exist" [PGFailover]. The reason is the one in the design lecture. A primary that stops answering may be dead, or only slow, or unreachable from the monitoring server. Promote the standby while the old primary is still running, and you have two primaries accepting writes. The manual names the safeguard, **STONITH** ("Shoot The Other Node In The Head"), "necessary to avoid situations where both systems think they are the primary, which will lead to confusion and ultimately data loss", and it mentions heartbeats between two servers and an optional third witness server [PGFailover]. Choosing and testing that software is part of operating replication.

After a failover only one server is left, "a degenerate state". A standby must be created again, and "the pg_rewind utility can be used to speed up this process on large clusters" [PGFailover]. I did not run `pg_rewind`.

## 12. Logical replication: a different thing to ship

Physical replication copies the log of file changes. **Logical replication** sends row changes. The manual says it "constructs a stream of logical data modifications from the WAL" and "allows replication of data changes on a per-table basis", and that a server publishing its own changes can also subscribe to another's [PGCompare]. That makes it the tool for sending some tables to another server, or for data to flow in more than one direction.

What you give up is documented in the restrictions list [PGLogicalRestrict]. The database schema and DDL commands are not replicated: "subsequent schema changes would need to be kept in sync manually". Sequence data is not replicated: the sequence on the subscriber "would still show the start value", which matters for a failover to the subscriber. Large objects are not replicated, and only tables, including partitioned tables, can be replicated, not views or foreign tables [PGLogicalRestrict]. And conflicts behave differently from physical replication, where the standby simply replays. On a logical subscriber, the data is updated "even if it was changed locally", and "if incoming data violates any constraints the replication will stop", at which point a person has to resolve it or skip the transaction [PGLogicalConflicts].

I did not run logical replication, so this section is the manual's statement. Physical replication is simple, copies everything, and keeps the standby identical to the primary. Logical replication is selective and flexible, and leaves schemas, sequences and conflicts to you.

## Worked example

Box Office expects a sale burst of 1,500 holds per second (the peak used in System Design, lecture 1). Each hold is a one-row transaction. The question: what does each replication choice cost, and what does it risk? The code below uses my measured numbers from this lecture as inputs and does arithmetic. It is a model with stated assumptions: network round trips are assumed, not measured, and the commit time for a synchronous commit is modeled as the 0.35 ms I measured plus the round trip.

```python
rate = 1500                      # commits per second at the peak
wal_bytes = 170.2                # bytes of WAL per one-row transaction, measured in section 4
on_ms = 0.35                     # median commit with a synchronous standby on loopback (section 5)

print(f"WAL to ship: {rate * wal_bytes / 1000:.0f} KB per second")
print("round trip | commit time | connections busy committing (rate x commit time)")
for rtt in (0.0, 1.0, 5.0, 30.0):
    commit_ms = on_ms + rtt
    busy = rate * commit_ms / 1000          # Little's law: concurrency = rate x time
    print(f"{rtt:7.1f} ms | {commit_ms:8.2f} ms | {busy:6.1f}")

print("acknowledged commits at risk if the standby is cut off for a while, then the primary dies")
for seconds in (1, 4, 30):
    print(f"  asynchronous, {seconds:>2} s: {rate * seconds:>6,} lost;   synchronous: 0 lost, but 0 commits for {seconds} s")
```

```text
WAL to ship: 255 KB per second
round trip | commit time | connections busy committing (rate x commit time)
    0.0 ms |     0.35 ms |    0.5
    1.0 ms |     1.35 ms |    2.0
    5.0 ms |     5.35 ms |    8.0
   30.0 ms |    30.35 ms |   45.5
acknowledged commits at risk if the standby is cut off for a while, then the primary dies
  asynchronous,  1 s:  1,500 lost;   synchronous: 0 lost, but 0 commits for 1 s
  asynchronous,  4 s:  6,000 lost;   synchronous: 0 lost, but 0 commits for 4 s
  asynchronous, 30 s: 45,000 lost;   synchronous: 0 lost, but 0 commits for 30 s
```

Step by step. The log is 255 KB per second, a trivial link load: bandwidth is not the constraint. The commit time with a synchronous standby is the local work plus one round trip. Concurrency is rate times time, so at a 30 ms round trip the application needs about 46 connections that are always in the middle of committing, against under one on loopback. That is a sizing number for the connection pool, and for a cross-region standby it is the real cost of safety. Last, the exposure. Under asynchronous replication, the number of acknowledged commits at risk is the rate times the length of time the standby has been unreachable before the primary is lost, which in my experiment was 100 rows for the 100 inserts in that window. Under synchronous replication, no acknowledged-as-replicated commit is lost, and the price is that writes stop for as long as the standby is gone, unless there is a second standby (section 8).

## Limits and open questions

**What is established.** The behavior of each `synchronous_commit` level, the meaning of the four log positions, the effect of slots on retained log, the existence of timelines and the absence of a built-in failure detector are the manual's statements for PostgreSQL 16. My experiments reproduce them on one machine: a synchronous commit waits when no standby answers, `remote_apply` pays the apply delay and the other levels do not, asynchronous commits are lost after a cut-off and a crash, and a slot becomes `lost` when its limit is exceeded.

**What is only my experiment.** Every millisecond is from PostgreSQL 16.2 on Windows, primary and standbys on one host, loopback network, one run: good for isolating the logic of the levels, poor for absolute latency (no real round trip; an fsync of about 0.1 ms). My "cut off" is a standby pointed at a closed port, not a real partition with delayed or dropped packets. The 0.23 ms visibility median is not a production lag figure.

**What I did not test.** Cascading replication, `pg_rewind`, failover tools, logical replication, `wal_keep_size`, archive catch-up, and full-page writes in the log volume; what I say about them is the manual's. I ran 16.2, an older minor release than the 16.16 of the manual pages, and did not compare the PostgreSQL 19 manual.

**What is contested.** How much loss is acceptable is a business decision, not a technical fact: some systems run asynchronous replication knowingly, others pay for a synchronous nearby standby and an asynchronous far one. Reading from standbys, and automatic failover, trade complexity for capacity and availability. The `distributed-systems` course teaches the protocols that failover tools rely on.

## In practice

**Decide the durability level per kind of write.** Keep the cluster default conservative and lower it for the writes that can bear it. In code, say it where the write is made: `SET LOCAL synchronous_commit TO OFF` for an audit-log row that can be rebuilt, the default `on` for payments. The manual's example of 10% important and 90% chat messages is the pattern to copy [PGLogShip].

**Never read your own write from a standby without a check.** The bug is a user who saves and sees the old value. In review, look for a write followed by a read that may go to a replica, and ask what protects it: the same connection to the primary, an LSN check as in section 6, a short-lived "recently wrote" flag, or `remote_apply` for that transaction.

**Watch these three numbers.** Replay lag per standby, retained log per slot, and the number of synchronous standbys connected. A query for each:

```sql
-- lag per standby, in time and in bytes
SELECT application_name, state, sync_state, replay_lag,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS bytes_behind
FROM pg_stat_replication;

-- log held back by each slot (alert long before the disk limit)
SELECT slot_name, active, wal_status,
       pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) AS bytes_retained
FROM pg_replication_slots;
```

Alert when `bytes_retained` for an inactive slot grows, when the count of `sync` or `quorum` standbys drops below what the commit rule needs, and on the number of query cancellations on the standby (`pg_stat_database_conflicts`).

**Common mistakes.** Forgetting a replication slot. Naming a single synchronous standby, which turns its outage into a write outage. Running a long report on a standby with default settings. Retrying a canceled commit as if it had not happened. Treating `remote_write` as a flush.

## Explain it back

<details><summary>Explain to a colleague why the write-ahead log is what gets replicated, and what a standby actually does all day.</summary>A good explanation covers:

- The log is written before data pages, and a commit only needs the log flushed, so the log is the complete, ordered record of every change.
- Crash recovery replays the log to rebuild the data files, and a standby does the same, continuously, fed by a stream.
- The base backup gives the starting point, `standby.signal` and `primary_conninfo` say to follow a primary, and a walsender and walreceiver move the records.
- Log positions (LSNs) are byte offsets, and the four positions sent, written, flushed and replayed describe where a standby is.
- Physical records name pages, so the standby must be the same major version and copies the whole server.</details>

<details><summary>Explain what each synchronous_commit level waits for, and which one you would choose for a payment and for a page-view counter.</summary>A good explanation covers:

- `off` waits for nothing, `local` for the local flush, `on` also for the standby's flush, `remote_write` for the standby's write, `remote_apply` for the standby's replay.
- Each adds waiting, and the standby levels add at least a network round trip.
- `off` can lose the last transactions but cannot corrupt the database; transactions are lost in order.
- With no synchronous standby named, the remote levels act like `on`.
- Payments: `on` or `remote_apply` with a synchronous standby, so a confirmed payment survives a primary loss. Counters: `off` or `local`, because a lost increment is cheap.</details>

<details><summary>Explain what happens to acknowledged commits when the standby is cut off and the primary then crashes, under asynchronous and synchronous replication.</summary>A good explanation covers:

- Asynchronous: the primary keeps acknowledging commits, the standby has none of them, the promoted standby is consistent but missing them. The number lost is the commit rate times the length of the cut-off.
- Synchronous: the commit waits on the standby, so the primary stops acknowledging, and no acknowledged-as-replicated commit is lost.
- A canceled wait leaves the row committed on the primary and lost at failover; the client must treat it as unknown.
- The price of synchronous replication is availability of writes unless more standbys are named.
- It is data loss, not corruption.</details>

## Interview questions

<details><summary>What is replication lag, and how would you measure it?</summary>**Model answer.** Lag is how far a standby is behind the primary, in bytes of log or in time. In PostgreSQL, `pg_stat_replication` on the primary shows the four positions (sent, write, flush, replay) and three lag times; the difference between `pg_current_wal_lsn()` and `replay_lsn` is the byte lag. For time, `replay_lag`, or a canary row written on the primary and polled on the standby. **Weak answer.** "It is the network delay." That ignores that the standby may have the log but not yet have replayed it, and that a busy or deliberately delayed standby is behind even on a fast network. **Follow-up.** Why can the lag columns show nothing on an idle system? Because they measure recent WAL traffic; once the standby has caught up and nothing is written, the last measured value is shown for a short time and then it is empty [PGStatRepl].</details>

<details><summary>What is the difference between synchronous and asynchronous replication in PostgreSQL?</summary>**Model answer.** In asynchronous replication the primary returns from `COMMIT` after its own log flush and sends the log to standbys afterward, so a primary loss can lose commits the client was told succeeded. In synchronous replication, with `synchronous_standby_names` set and `synchronous_commit` at `on` or above, the commit also waits for the standby's confirmation, so it is not lost unless both machines fail. The price is a round trip per commit and blocked writes if the standby is gone. **Weak answer.** "Synchronous is slower but safer", with no account of what it waits for or what blocks. **Follow-up.** What does `remote_write` guarantee? That the standby's operating system has the record, so it survives a crash of the standby's PostgreSQL but not of its operating system.</details>

<details><summary>A user saves a profile change, reloads the page, and sees the old value. Your reads come from a replica. What is going on and how do you fix it?</summary>**Model answer.** The reload was served by a standby that had not yet replayed the write. Fixes, in order of cost: route a user's reads to the primary for a short time after their write; carry the commit's LSN with the session and read from a standby only when its replay position has passed it; or commit with `remote_apply` to the standby the reads go to. Each trades latency, load or complexity. **Weak answer.** "Add a cache" or "make replication faster". Neither gives a guarantee. **Follow-up.** Why is `remote_apply` not a complete fix? It only covers the standbys named as synchronous; a read from any other standby is still unprotected, and each commit pays the apply delay.</details>

<details><summary>The primary's disk is filling with files in pg_wal, and a standby was decommissioned last month. What is the likely cause?</summary>**Model answer.** A replication slot for that standby is still registered, and a slot keeps the log until its standby has received it. Find it in `pg_replication_slots` (inactive, large retained size), drop it with `pg_drop_replication_slot`, and set `max_slot_wal_keep_size` so that a forgotten slot becomes `lost` instead of filling the disk. **Weak answer.** "Increase the disk": it hides the cause. **Follow-up.** What does a `lost` slot mean for its standby? It cannot resume from the stream and must be rebuilt from a new base backup.</details>

<details><summary>Your primary dies. What does a failover have to do, and what does PostgreSQL do for you?</summary>**Model answer.** Detect the failure, which is hard because a slow primary and a dead one look alike; make certain the old primary cannot write (STONITH, fencing); promote the standby with `pg_ctl promote` or `pg_promote()`, which starts a new timeline; move clients; rebuild a standby, perhaps with `pg_rewind`. PostgreSQL provides the promotion and the timeline, not the detection, fencing or client routing. With asynchronous replication, expect to lose what the standby had not received. **Weak answer.** "Promote the standby": one step of five, and it ignores the risk of two primaries. **Follow-up.** Why are two primaries dangerous? Both accept writes and the histories diverge, which leads to "confusion and ultimately data loss" [PGFailover].</details>


## Check yourself

<details><summary>Why is the write-ahead log what a physical standby receives?</summary>The log is the ordered record of every change, written before the data pages. Replaying it produces the same data files, as in crash recovery, so a standby is a server that keeps recovering from a stream. The records name file blocks, so the standby must be the same major version.</details>

<details><summary>Which synchronous_commit level paid the full 200 ms apply delay in my run, and why not the others?</summary>`remote_apply` (203 ms), because it waits for the standby to replay the commit. `remote_write` and `on` wait only for the standby to write or flush the record, which does not depend on replay, so they stayed near 0.35 ms.</details>

<details><summary>The primary acknowledged 100 commits while the standby was cut off, then crashed. How many rows did the promoted standby have under each mode?</summary>Asynchronous: 200, so all 100 acknowledged commits were gone. Synchronous: the 201st insert waited instead of returning, and when canceled it showed on the primary but was lost at promotion; no commit acknowledged as replicated was lost.</details>

<details><summary>With ANY 1 (s1, s2), what happened when one standby stopped, and when both did?</summary>With one down, commits continued, because a commit needs one answer. With both down, the commit blocked until one came back. Under FIRST 1, when the first stopped, the second moved from potential to sync at once.</details>

<details><summary>Why can a replication slot fill the primary's disk, and what limits it?</summary>A slot makes the primary keep every log segment the standby has not yet received, so an absent standby makes the retained log grow. `max_slot_wal_keep_size` caps it; past the cap the slot's `wal_status` becomes `lost` and that standby must be rebuilt.</details>

## References
