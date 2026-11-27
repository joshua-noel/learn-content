---
format: 2
course: database-systems
order: 7
slug: partitioning
title: Partitioning
promise: Split one large table into partitions on one server, read the plan to see which partitions a query touches, and know what partitioning costs, what it cannot do, and how to remove old data from it safely.
visibility: public
video: false
minutes: 55
objectives:
  - Create range, hash and list partitions, and say where a given row is stored and what happens to a row that fits no partition.
  - Read a plan to see which partitions were pruned, at planning time or at run time.
  - Explain why a primary key must include the partition key, and what a partitioned table cannot enforce.
  - Predict when partitioning makes a query slower, and measure the planning cost of many partitions.
  - Remove or add a month of data with DETACH, DROP and ATTACH, and say which lock each one takes.
prerequisites:
  - indexes-and-b-trees
  - query-plans
sources:
  - { id: PGPartitioning, title: "PostgreSQL documentation (version 16), 5.11 Table Partitioning", url: "https://www.postgresql.org/docs/16/ddl-partitioning.html", used_for: "what partitioning is, bounds, limitations, pruning, maintenance, best practices, foreign tables" }
  - { id: PGCreateTable, title: "PostgreSQL documentation (version 16), CREATE TABLE", url: "https://www.postgresql.org/docs/16/sql-createtable.html", used_for: "PARTITION BY, partition bounds, the DEFAULT partition, hash modulus and remainder" }
  - { id: PGAlterTable, title: "PostgreSQL documentation (version 16), ALTER TABLE", url: "https://www.postgresql.org/docs/16/sql-altertable.html", used_for: "ATTACH and DETACH PARTITION, CONCURRENTLY, the locks each one takes" }
  - { id: PGPlannerCfg, title: "PostgreSQL documentation (version 16), 20.7 Query Planning", url: "https://www.postgresql.org/docs/16/runtime-config-query.html", used_for: "enable_partition_pruning, enable_partitionwise_join and _aggregate (both off by default), plan_cache_mode" }
  - { id: PGExplain, title: "PostgreSQL documentation (version 16), 14.1 Using EXPLAIN", url: "https://www.postgresql.org/docs/16/using-explain.html", used_for: "the Subplans Removed annotation" }
  - { id: PGVacuum, title: "PostgreSQL documentation (version 16), 25.1 Routine Vacuuming", url: "https://www.postgresql.org/docs/16/routine-vacuuming.html", used_for: "autovacuum does not analyze partitioned tables" }
  - { id: PGAnalyze, title: "PostgreSQL documentation (version 16), ANALYZE", url: "https://www.postgresql.org/docs/16/sql-analyze.html", used_for: "ANALYZE on a partitioned table samples all partitions and updates each one; no parent-only statistics" }
  - { id: PGLocking, title: "PostgreSQL documentation (version 16), 13.3 Explicit Locking", url: "https://www.postgresql.org/docs/16/explicit-locking.html", used_for: "which lock modes conflict with ACCESS EXCLUSIVE and with each other" }
  - { id: PGFdw, title: "PostgreSQL documentation (version 16), F.38 postgres_fdw", url: "https://www.postgresql.org/docs/16/postgres-fdw.html", used_for: "foreign tables as partitions (read from the manual only; the module is not in the build I ran)" }
  - { id: PGFuncInfo, title: "PostgreSQL documentation (version 16), 9.26 System Information Functions", url: "https://www.postgresql.org/docs/16/functions-info.html", used_for: "pg_blocking_pids: hard and soft blocks in the lock wait queue" }
checked: 2026-11-26
---

## In brief

**Partitioning** splits what is logically one large table into smaller physical tables, called partitions, on one server. You declare a **partition key** (here a timestamp) and a rule for each partition, and PostgreSQL routes every inserted row to the right partition and, when a query names the key, reads only the partitions that can hold matching rows. The manual's rule of thumb is that it pays when the table is larger than the server's memory [PGPartitioning].

Three effects carry the lecture, all measured on a 1,200,000-row table of sales in twelve monthly partitions. First, **pruning**: a query for one month read 752 pages from one partition, against 8,830 pages from all twelve when pruning was switched off. Second, **cheap removal**: dropping a month took 5 ms for the detach and 6 ms for the drop and wrote almost no log, where deleting the same 102,000 rows took 100 ms, wrote 5.7 MB of log and left the table the same size. Third, **a price**: a query that does not name the key must visit every partition, and planning one such query took 754 ms with 1,000 partitions against 0.034 ms when the key was named.

The rules that surprise people follow from the same idea. A primary key must include the partition key, because each partition's index can only enforce uniqueness inside that partition. The partitioned table itself holds no rows and no statistics, so autovacuum never analyzes it. And partitioning is not sharding: every partition lives on the same machine, so it does not add write capacity or survive that machine's failure. Sharding across machines is in System Design lecture 5 and in Distributed Systems lecture 7, which call it partitioning too: in those lectures, and in much writing on distributed systems, the word means splitting data across machines, while in PostgreSQL it means splitting a table on one server. All numbers are from my runs on PostgreSQL 16.2 (a Windows build) and timings vary from run to run.

## 1. What partitioning is, and is not

The manual's definition is "splitting what is logically one large table into smaller physical pieces" [PGPartitioning]. The partitioned table is, in the manual's word, "virtual": it has no storage of its own, and the rows live in the partitions, which are otherwise ordinary tables. You cannot convert an ordinary table into a partitioned one or the reverse, but you can attach an existing table as a partition or detach one into a standalone table [PGPartitioning]. Three methods are built in. **Range** partitioning gives each partition a range of a key, with no overlap, and "each range's bounds are understood as being inclusive at the lower end and exclusive at the upper end". **List** partitioning names the key values that belong to each partition. **Hash** partitioning gives each partition a modulus and a remainder, and a row goes to the partition where the hash of its key, divided by the modulus, leaves that remainder [PGPartitioning].

The manual lists the benefits. Query performance "can be improved dramatically in certain situations, particularly when most of the heavily accessed rows of the table are in a single partition or a small number of partitions", because, in the manual's sentence, "Partitioning effectively substitutes for the upper tree levels of indexes, making it more likely that the heavily-used parts of the indexes fit in memory". A query that reads much of one partition can use a sequential scan of that partition instead of an index with random reads across the whole table. Bulk loads and deletes become attaching and dropping partitions. And seldom-used data can move to cheaper storage [PGPartitioning]. The costs come later in the lecture.

What it is not: it is not a second server. All partitions share one machine's memory, CPU, disk and failure. Splitting data across machines, choosing a shard key, rebalancing, and a request that fans out to many shards are System Design lecture 5 and Distributed Systems lecture 7 (sharding and data processing). This lecture stays inside one PostgreSQL server, and it reuses the plan-reading skills of lecture 5 and the index arithmetic of lecture 2.

## 2. Building range partitions

The first block builds the running example for the whole lecture: `sales`, partitioned by month on `sold_at`, with twelve partitions for 2026 and 1,200,000 rows made by arithmetic, so you get the same rows I did. It also copies every row into `sales_plain`, one ordinary table with the same indexes, for comparison. Run all the blocks in one session against one fresh database, in order: each block builds on the tables and settings of the earlier ones. The setup also turns off parallel query and JIT for this database, as lecture 5 did, so plans stay short.

Two details in the code matter. The partition bounds carry an explicit `+00` offset, so they do not depend on the session's time zone. And queries later write dates like `'2026-03-01'` with no offset, which a `timestamptz` column reads in the session's zone; the blocks set the zone to GMT (the Windows build I used has no time zone database, so a region name fails; `'UTC'` works on most servers). The block analyzes the twelve partitions one by one and not the parent; section 11 shows why that choice matters.

```python
import psycopg

PORT = 5432          # change to your server's port
db = psycopg.connect(host="127.0.0.1", port=PORT, user="postgres", autocommit=True, prepare_threshold=None)

def explain(sql, options="ANALYZE, BUFFERS"):
    """Print a plan, without the Planning: block that BUFFERS adds."""
    skip = False
    for (line,) in db.execute("EXPLAIN " + (f"({options}) " if options else "") + sql):
        if line.startswith("Planning:"):
            skip = True
            continue
        if skip and line.startswith("  "):
            continue
        skip = False
        print(line)
db.execute("SET TIME ZONE 'GMT'")             # literals without an offset use the session time zone (this build has no zone database; 'UTC' works on most)

db.execute("""
CREATE TABLE sales (
  sale_id      bigint      NOT NULL,
  event_id     int         NOT NULL,
  sold_at      timestamptz NOT NULL,
  amount_cents int         NOT NULL,
  PRIMARY KEY (sale_id, sold_at)             -- must include the partition key (section 4)
) PARTITION BY RANGE (sold_at)
""")
for m in range(1, 13):                         # twelve monthly partitions for 2026
    db.execute(f"""CREATE TABLE sales_2026_{m:02d} PARTITION OF sales
                   FOR VALUES FROM ('2026-{m:02d}-01 00:00:00+00') TO ('{2026 + m // 12}-{m % 12 + 1:02d}-01 00:00:00+00')""")
db.execute("CREATE INDEX ON sales (event_id)")

db.execute("""
INSERT INTO sales
SELECT i, 1 + (i::bigint * 104729) % 1000,
       timestamptz '2026-01-01 00:00:00+00' + ((i::bigint * 7919) % 31536000) * interval '1 second',
       1000 + i % 9000
FROM generate_series(1, 1200000) AS i
""")
db.execute("CREATE TABLE sales_plain (LIKE sales INCLUDING DEFAULTS)")      # the same rows in one ordinary table
db.execute("INSERT INTO sales_plain SELECT * FROM sales")
db.execute("ALTER TABLE sales_plain ADD PRIMARY KEY (sale_id, sold_at)")
db.execute("CREATE INDEX ON sales_plain (event_id)")
db.execute("CREATE INDEX ON sales_plain (sold_at)")

for (name,) in db.execute("SELECT inhrelid::regclass::text FROM pg_inherits WHERE inhparent = 'sales'::regclass").fetchall():
    db.execute(f"VACUUM ANALYZE {name}")        # the twelve partitions; the parent is a different story (section 11)
db.execute("VACUUM ANALYZE sales_plain")
name = db.execute("SELECT current_database()").fetchone()[0]
db.execute(f"ALTER DATABASE {name} SET max_parallel_workers_per_gather = 0")
db.execute(f"ALTER DATABASE {name} SET jit = off")

print("server", db.execute("SHOW server_version").fetchone()[0])
print("partition        rows   pages")
for r in db.execute("""SELECT c.oid::regclass::text, c.reltuples::int, c.relpages
                       FROM pg_inherits i JOIN pg_class c ON c.oid = i.inhrelid WHERE i.inhparent = 'sales'::regclass ORDER BY 1"""):
    print(f"{r[0]:<16}{r[1]:>7}{r[2]:>8}")
r = db.execute("SELECT reltuples::int, relpages FROM pg_class WHERE relname = 'sales_plain'").fetchone()
print(f"{'sales_plain':<16}{r[0]:>7}{r[1]:>8}")
```

Output:

```text
server 16.2
partition        rows   pages
sales_2026_01    102143     752
sales_2026_02     92260     679
sales_2026_03    102142     752
sales_2026_04     98848     727
sales_2026_05    101820     749
sales_2026_06     98521     725
sales_2026_07    101805     749
sales_2026_08    101805     749
sales_2026_09     98523     725
sales_2026_10    101805     749
sales_2026_11     98522     725
sales_2026_12    101806     749
sales_plain     1200000    8824
```

The twelve partitions hold between 92,260 and 102,143 rows, in proportion to the days in each month, and a 31-day month takes 752 pages. The one-table copy takes 8,824 pages: the same data, 12 times the pages in a single piece. The partitioned table has a matching index on `event_id` in every partition: an index declared on the partitioned table is also "virtual", and the real indexes are in the partitions [PGPartitioning].

![[diagram: 07-routing | One partitioned table with twelve monthly partitions. A row stamped 1 April 2026 00:00:00 goes to the April partition, because the lower bound of a range is inclusive. A row from 2027 has no partition and is rejected. The counts are this lecture's 1,200,000 rows.]]

## 3. Bounds, routing, the default partition and moving rows

A row goes to the partition whose bounds contain its key. The next block shows the rules on a tiny table, `r`, with two range partitions, so each rule is one line of output. The block also prints the bounds PostgreSQL stored for one of the lecture's own partitions.

```python
import psycopg

PORT = 5432          # change to your server's port
db = psycopg.connect(host="127.0.0.1", port=PORT, user="postgres", autocommit=True, prepare_threshold=None)
db.execute("SET TIME ZONE 'GMT'")
db.execute("CREATE TABLE r (id int NOT NULL, note text) PARTITION BY RANGE (id)")
db.execute("CREATE TABLE r_1 PARTITION OF r FOR VALUES FROM (1) TO (10)")
db.execute("CREATE TABLE r_2 PARTITION OF r FOR VALUES FROM (10) TO (20)")

def where_is(i):
    return db.execute("SELECT tableoid::regclass::text FROM r WHERE id = %s", (i,)).fetchone()[0]

db.execute("INSERT INTO r VALUES (1, 'lower bound of r_1'), (9, 'last value of r_1'), (10, 'lower bound of r_2')")
print("id 10 is in", where_is(10), "- the lower bound is inclusive, the upper bound exclusive")
try:
    db.execute("INSERT INTO r VALUES (25, 'no partition for this')")
except psycopg.Error as e:
    print("insert of 25:", str(e).splitlines()[0])
db.execute("CREATE TABLE r_default PARTITION OF r DEFAULT")
db.execute("INSERT INTO r VALUES (25, 'now it goes to the default partition')")
print("id 25 is in", where_is(25))
db.execute("UPDATE r SET id = 15 WHERE id = 9")
print("after UPDATE id = 15 on the row with id 9: id 15 is in", where_is(15), "(the row moved)")
print("sold_at bounds on sales_2026_03:", db.execute("SELECT pg_get_expr(relpartbound, oid) FROM pg_class WHERE relname = 'sales_2026_03'").fetchone()[0])
```

Output:

```text
id 10 is in r_2 - the lower bound is inclusive, the upper bound exclusive
insert of 25: no partition of relation "r" found for row
id 25 is in r_default
after UPDATE id = 15 on the row with id 9: id 15 is in r_2 (the row moved)
sold_at bounds on sales_2026_03: FOR VALUES FROM ('2026-03-01 00:00:00+00') TO ('2026-04-01 00:00:00+00')
```

Four rules are visible. The lower bound is inclusive and the upper bound exclusive, so `id` 10 is in the second partition, not the first. A row that fits no partition is an error: "Inserting data into the parent table that does not map to one of the existing partitions will cause an error" [PGPartitioning]. A **default partition** catches such rows instead [PGCreateTable]. And "Updating the partition key of a row will cause it to be moved into a different partition if it no longer satisfies the partition bounds of its original partition" [PGPartitioning]: the `UPDATE` of `id` 9 to 15 deleted the row from one partition and inserted it into the other.

The default partition has a cost that matters in sections 8 and 9. When a table has one, adding a new partition makes PostgreSQL scan the default partition to check that no row belongs in the new one, while holding a lock on it, unless a suitable `CHECK` constraint rules it out [PGAlterTable]. And `DETACH PARTITION ... CONCURRENTLY` "is not allowed if the partitioned table contains a default partition" [PGAlterTable]. A default partition also tends to collect rows that nobody planned for, such as a timestamp in the wrong year. Use one when losing an insert is worse than a partition that fills up; otherwise let the error surface. A related limit: a `BEFORE ROW` trigger on insert cannot change which partition a row goes to [PGPartitioning].

## 4. Constraints and indexes

The next block tries to create a table with `id` as its primary key and `sold_at` as its partition key, and then shows what the working design allows.

```python
import psycopg

PORT = 5432          # change to your server's port
db = psycopg.connect(host="127.0.0.1", port=PORT, user="postgres", autocommit=True, prepare_threshold=None)
try:
    db.execute("CREATE TABLE bad (id bigint PRIMARY KEY, sold_at timestamptz NOT NULL) PARTITION BY RANGE (sold_at)")
except psycopg.Error as e:
    print(str(e).splitlines()[0]); print("  ", " ".join(str(e).splitlines()[1:]))
# the same sale_id may appear again with another sold_at, in another partition: only (sale_id, sold_at) is unique
db.execute("INSERT INTO sales VALUES (5, 7, '2026-06-15 12:00:00+00', 1234)")
print("rows with sale_id = 5:", db.execute("SELECT count(*) FROM sales WHERE sale_id = 5").fetchone()[0],
      "in", [r[0] for r in db.execute("SELECT tableoid::regclass::text FROM sales WHERE sale_id = 5 ORDER BY 1")])
print("indexes on sales_2026_03:")
for (n,) in db.execute("SELECT indexname FROM pg_indexes WHERE tablename = 'sales_2026_03' ORDER BY 1"):
    print("  ", n)
db.execute("DELETE FROM sales WHERE sale_id = 5 AND sold_at = '2026-06-15 12:00:00+00'")
```

Output:

```text
unique constraint on partitioned table must include all partitioning columns
   DETAIL:  PRIMARY KEY constraint on table "bad" lacks column "sold_at" which is part of the partition key.
rows with sale_id = 5: 2 in ['sales_2026_01', 'sales_2026_06']
indexes on sales_2026_03:
   sales_2026_03_event_id_idx
   sales_2026_03_pkey
```

The rule, from the manual: to create a unique or primary key constraint on a partitioned table, "the constraint's columns must include all of the partition key columns". The reason is structural: "the individual indexes making up the constraint can only directly enforce uniqueness within their own partitions; therefore, the partition structure itself must guarantee that there are not duplicates in different partitions" [PGPartitioning]. The consequence is in the second line of output. The table's key is `(sale_id, sold_at)`, so the same `sale_id` can appear again with a different `sold_at` in another partition, and PostgreSQL accepts it. There is no global unique index on `sale_id`. If the application needs `sale_id` to be unique, the database cannot enforce it on a partitioned table; the application must generate ids that cannot collide, for example from one sequence. The manual also says that no exclusion constraint can span a partitioned table, only individual partitions [PGPartitioning].

Each partition has its own indexes, created automatically from the parent's definition, and they are ordinary indexes that behave as in lecture 2. One limit shows up in a live system. You cannot build a partitioned index with `CREATE INDEX CONCURRENTLY`; the manual's workaround is `CREATE INDEX ... ON ONLY` the parent, which creates an invalid index, then building each partition's index concurrently and attaching it with `ALTER INDEX ... ATTACH PARTITION` [PGPartitioning]. I did not run that sequence; lecture 8 covers building indexes without blocking writes.

## 5. Plan-time pruning

When the `WHERE` clause compares the partition key to constants, the planner can prove that most partitions cannot hold a matching row and leave them out of the plan. The manual calls this **partition pruning**, and it is controlled by `enable_partition_pruning`, on by default [PGPlannerCfg]. The next block runs one month of the sales table and prints the plan. It then counts, for three variants, the tables a plan reads and the buffers it touches: pruning on, pruning switched off, and the one-table copy.

```python
import psycopg

PORT = 5432          # change to your server's port
db = psycopg.connect(host="127.0.0.1", port=PORT, user="postgres", autocommit=True, prepare_threshold=None)
db.execute("SET TIME ZONE 'GMT'")
MONTH = "SELECT count(*), sum(amount_cents) FROM {t} WHERE sold_at >= '2026-03-01' AND sold_at < '2026-04-01'"

def plan_of(sql):
    return db.execute("EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) " + sql).fetchone()[0][0]     # psycopg parses the JSON column

def tables_read(node):
    """Names of the tables a plan scans (the leaves of the plan tree)."""
    here = [node["Relation Name"]] if "Relation Name" in node else []
    return here + [t for child in node.get("Plans", []) for t in tables_read(child)]

print("-- the plan for one month of the partitioned table")
for (line,) in db.execute("EXPLAIN " + MONTH.format(t="sales")):
    print(line)

print()
print(f"{'query':<28}{'tables read':>12}{'pages':>8}{'time':>10}")
for label, setting, table in (("partitioned, pruning on", "on", "sales"), ("partitioned, pruning off", "off", "sales"), ("one ordinary table", "on", "sales_plain")):
    db.execute(f"SET enable_partition_pruning = {setting}")
    p = plan_of(MONTH.format(t=table))
    node = p["Plan"]
    print(f"{label:<28}{len(tables_read(node)):>12}{node['Shared Hit Blocks'] + node['Shared Read Blocks']:>8}{p['Execution Time']:>7.1f} ms")
```

Output:

```text
-- the plan for one month of the partitioned table
Aggregate  (cost=2794.74..2794.75 rows=1 width=16)
  ->  Seq Scan on sales_2026_03 sales  (cost=0.00..2284.13 rows=102122 width=4)
        Filter: ((sold_at >= '2026-03-01 00:00:00+00'::timestamp with time zone) AND (sold_at < '2026-04-01 00:00:00+00'::timestamp with time zone))

query                        tables read   pages      time
partitioned, pruning on                1     752   18.1 ms
partitioned, pruning off              12    8830  194.6 ms
one ordinary table                     1  102424   42.0 ms
```

![[diagram: 07-pruning-pages | Pages touched by one month of sales: 752 with pruning, 8,830 for twelve partitions without pruning, and 102,424 page visits for one ordinary table that used an index scan. The axis is logarithmic.]]

The plan has no `Append` node and one scan, of `sales_2026_03`: the other eleven partitions are not in the plan at all. With pruning off, the same query read all twelve and touched about twelve times the pages, in about eleven times the time. Two things in the numbers need care. The one ordinary table used an index scan on `sold_at`; its 102,424 buffers are page visits, one per row, and not distinct pages, which is the effect of lecture 5, section 8. It was still slower than the pruned partition, 42 ms against 18 ms in this run. The reason is the manual's second benefit: a query that reads much of one partition can scan it sequentially, in order, instead of fetching scattered pages through an index [PGPartitioning]. Here the pruned plan is a sequential scan of 752 pages. Timings are from one run, and the page counts are the stable evidence.

Pruning uses the partition bounds and nothing else: "partition pruning is driven only by the constraints defined implicitly by the partition keys, not by the presence of indexes" [PGPartitioning]. So pruning works without an index on the key. It also needs a `WHERE` clause that is, in the manual's words, "compatible with the partition bound constraints" [PGPartitioning]. A function wrapped around the key, like the one that hid an indexed column in lecture 2, is the case to test before you rely on pruning; I did not run it.

## 6. Run-time pruning

Sometimes the value is not known when the plan is made: a parameter of a prepared statement, a value from a subquery, or a value on the inner side of a nested loop. The manual says that pruning can then happen during execution, in two phases: during initialization of the plan, for parameters known then, and during actual execution, for values that change as the query runs [PGPartitioning]. The block prepares a statement with a timestamp parameter, forces a generic plan (the plan made without the value, from lecture 5, section 7), and runs it.

```python
import psycopg

PORT = 5432          # change to your server's port
db = psycopg.connect(host="127.0.0.1", port=PORT, user="postgres", autocommit=True, prepare_threshold=None)

def explain(sql, options="ANALYZE, BUFFERS"):
    """Print a plan, without the Planning: block that BUFFERS adds."""
    skip = False
    for (line,) in db.execute("EXPLAIN " + (f"({options}) " if options else "") + sql):
        if line.startswith("Planning:"):
            skip = True
            continue
        if skip and line.startswith("  "):
            continue
        skip = False
        print(line)
db.execute("PREPARE in_month(timestamptz) AS SELECT count(*) FROM sales WHERE sold_at >= $1 AND sold_at < $1 + interval '1 month'")
db.execute("SET plan_cache_mode = force_generic_plan")     # plan once, without knowing the parameter
explain("EXECUTE in_month('2026-03-01 00:00:00+00')", options="ANALYZE")
```

Output:

```text
Aggregate  (cost=29875.01..29875.02 rows=1 width=8) (actual time=26.722..26.725 rows=1 loops=1)
  ->  Append  (cost=0.00..29860.01 rows=6001 width=0) (actual time=0.025..23.443 rows=102142 loops=1)
        Subplans Removed: 11
        ->  Seq Scan on sales_2026_03 sales_1  (cost=0.00..2539.49 rows=511 width=0) (actual time=0.024..19.015 rows=102142 loops=1)
              Filter: ((sold_at >= $1) AND (sold_at < ($1 + '1 mon'::interval)))
Planning Time: 18.709 ms
Execution Time: 26.781 ms
```

The plan still has an `Append`, but with `Subplans Removed: 11`: the executor removed eleven of the twelve children once it knew the parameter. The manual describes the annotation: such nodes "are omitted from the EXPLAIN output and a Subplans Removed: N annotation appears instead" [PGExplain]. Two cautions. Partitions removed at this stage "are still locked at the beginning of execution" [PGPartitioning], so a prepared statement against a table with many partitions still takes a lock on each. The planning time here, 18.7 ms in this run and 43.5 ms in another run of the same block, is long for so small a plan; my reading is that a generic plan covers all twelve partitions, but I did not measure that. And pruning that happens later, from execution-time values, shows up only as differing `loops` counts on the child nodes [PGPartitioning].

## 7. When partitioning hurts

The pruned month was the good case. The next block runs three queries against both versions of the table, and prints the buffers touched and the median time of 15 runs: one month; one event over the whole year (the partition key is not in the `WHERE` clause); and one event within one month.

```python
import psycopg

PORT = 5432          # change to your server's port
db = psycopg.connect(host="127.0.0.1", port=PORT, user="postgres", autocommit=True, prepare_threshold=None)
import statistics, time
db.execute("SET TIME ZONE 'GMT'")

def pages(sql):
    plan = db.execute("EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) " + sql).fetchone()[0][0]["Plan"]
    return plan["Shared Hit Blocks"] + plan["Shared Read Blocks"]

def median_ms(sql, runs=15):
    ts = []
    for _ in range(runs):
        t0 = time.perf_counter(); db.execute(sql).fetchall(); ts.append((time.perf_counter() - t0) * 1000)
    return statistics.median(ts)

QUERIES = {
    "one month":                  "SELECT count(*), sum(amount_cents) FROM {t} WHERE sold_at >= '2026-03-01' AND sold_at < '2026-04-01'",
    "one event, every month":     "SELECT count(*), sum(amount_cents) FROM {t} WHERE event_id = 500",
    "one event in one month":     "SELECT count(*) FROM {t} WHERE event_id = 500 AND sold_at >= '2026-03-01' AND sold_at < '2026-04-01'",
}
print(f"{'query':<26}{'partitioned: pages, ms':>26}{'one table: pages, ms':>26}")
for name, sql in QUERIES.items():
    a, b = sql.format(t="sales"), sql.format(t="sales_plain")
    print(f"{name:<26}{pages(a):>14}{median_ms(a):>12.2f}{pages(b):>14}{median_ms(b):>12.2f}")
```

Output:

```text
query                         partitioned: pages, ms      one table: pages, ms
one month                            752        9.85        102424       32.23
one event, every month              1224        2.12          1204        0.77
one event in one month                97        0.18           287        4.28
```

For the query that names the month, partitioning wins: 752 pages and 9.9 ms against 102,424 page visits and 32 ms. For one event within one month, it wins by more: 97 page visits against 287 and 0.18 ms against 4.3 ms, because the partition is small and its index is shallow. But for one event over the whole year, the key is not in the `WHERE` clause, so every partition has to be searched. The page count is the same, 1,224 against 1,204, and the time is worse, 2.1 ms against 0.8 ms in this run. My reading is that twelve separate searches through twelve small indexes, and the plan nodes that run them, cost more than one search through one larger index. That is an inference from the numbers, not something I measured.

The worse cost is in planning. The block below builds three partitioned tables of 10, 100 and 1,000 partitions, and prints the median planning time of 30 runs for a query that names the key, and for one that does not.

```python
import psycopg

PORT = 5432          # change to your server's port
db = psycopg.connect(host="127.0.0.1", port=PORT, user="postgres", autocommit=True, prepare_threshold=None)
import re, statistics

def planning_ms(sql, runs=30):
    times = []
    for _ in range(runs):
        text = "\n".join(r[0] for r in db.execute("EXPLAIN (SUMMARY ON) " + sql))
        times.append(float(re.search(r"Planning Time: ([\d.]+) ms", text).group(1)))
    return statistics.median(times)

print("partitions | planning ms, one partition left | planning ms, all partitions")
for n in (10, 100, 1000):
    db.execute(f"CREATE TABLE ev_{n} (id int NOT NULL, v int) PARTITION BY RANGE (id)")
    for k in range(n):
        db.execute(f"CREATE TABLE ev_{n}_{k} PARTITION OF ev_{n} FOR VALUES FROM ({k * 100}) TO ({k * 100 + 100})")
    db.execute(f"CREATE INDEX ON ev_{n} (id)")
    one = planning_ms(f"SELECT * FROM ev_{n} WHERE id = 5")        # the key is in the WHERE clause
    every = planning_ms(f"SELECT * FROM ev_{n} WHERE v = 5")        # the key is not: every partition is planned
    print(f"{n:>10} | {one:>31.3f} | {every:>27.3f}")
for n in (10, 100, 1000):
    db.execute(f"DROP TABLE ev_{n}")
```

Output:

```text
partitions | planning ms, one partition left | planning ms, all partitions
        10 |                           0.031 |                       0.111
       100 |                           0.035 |                       1.291
      1000 |                           0.034 |                     754.306
```

![[diagram: 07-planning-time | Planning time against the number of partitions, on a logarithmic axis. With the key in the WHERE clause it stays near 0.03 ms. Without it, planning takes 0.11 ms at 10 partitions, 1.3 ms at 100 and 754 ms at 1,000.]]

With the key named, the planner prunes to one partition and planning time is flat, about 0.03 ms at every size. Without it, every partition is planned, and the time grows faster than the count: 0.11 ms, 1.3 ms and 754 ms. The manual says the same in prose: "Too many partitions can mean longer query planning times and higher memory consumption", and the planner "is generally able to handle partition hierarchies with up to a few thousand partitions fairly well, provided that typical queries allow the query planner to prune all but a small number of partitions" [PGPartitioning]. The condition in that sentence is the whole story: the partition count is safe only if the queries name the key. The manual adds a cost that I did not measure: each partition's metadata is loaded into every session's memory that touches it [PGPartitioning]. Its summary is the rule to keep: "Never just assume that more partitions are better than fewer partitions, nor vice-versa".

## 8. Removing old data: DELETE against DETACH and DROP

Most partitioned tables are time series with a retention rule, and the largest benefit is removal. The manual: "Dropping an individual partition using DROP TABLE, or doing ALTER TABLE DETACH PARTITION, is far faster than a bulk operation. These commands also entirely avoid the VACUUM overhead caused by a bulk DELETE" [PGPartitioning]. The block removes January, about 102,000 rows, from each copy of the data: with `DELETE` from the one table, and with `DETACH PARTITION` then `DROP TABLE` on the partitioned one. It prints the time, the log written, and the sizes before and after.

```python
import psycopg

PORT = 5432          # change to your server's port
db = psycopg.connect(host="127.0.0.1", port=PORT, user="postgres", autocommit=True, prepare_threshold=None)
import time
db.execute("SET TIME ZONE 'GMT'")

def wal_bytes():
    return float(db.execute("SELECT pg_current_wal_insert_lsn() - '0/0'::pg_lsn").fetchone()[0])     # the insert position, as in lecture 2

def timed(sql):
    w0, t0 = wal_bytes(), time.perf_counter()
    db.execute(sql)
    return (time.perf_counter() - t0) * 1000, (wal_bytes() - w0) / 1e6

def size(sql):
    return db.execute(f"SELECT pg_size_pretty(({sql})::bigint)").fetchone()[0]

PARTS = "SELECT sum(pg_total_relation_size(inhrelid)) FROM pg_inherits WHERE inhparent = 'sales'::regclass"
print("size before: one table", size("SELECT pg_total_relation_size('sales_plain')"), "| partitions", size(PARTS))
print("remove January (about 102,000 rows)      ms   WAL MB")
ms, mb = timed("DELETE FROM sales_plain WHERE sold_at >= '2026-01-01' AND sold_at < '2026-02-01'")
print(f"  DELETE from the one table          {ms:7.0f}  {mb:7.1f}")
d = db.execute("SELECT n_dead_tup FROM pg_stat_user_tables WHERE relname = 'sales_plain'").fetchone()[0]
ms, mb = timed("ALTER TABLE sales DETACH PARTITION sales_2026_01")
print(f"  DETACH PARTITION                   {ms:7.0f}  {mb:7.1f}")
ms2, mb2 = timed("DROP TABLE sales_2026_01")
print(f"  DROP TABLE of the detached table   {ms2:7.0f}  {mb2:7.1f}")
print("size after:  one table", size("SELECT pg_total_relation_size('sales_plain')"), "| partitions", size(PARTS))
print("rows left:", db.execute("SELECT (SELECT count(*) FROM sales), (SELECT count(*) FROM sales_plain)").fetchone())
```

Output:

```text
size before: one table 139 MB | partitions 118 MB
remove January (about 102,000 rows)      ms   WAL MB
  DELETE from the one table              100      5.7
  DETACH PARTITION                         5      0.0
  DROP TABLE of the detached table         6      0.0
size after:  one table 139 MB | partitions 108 MB
rows left: (1097857, 1097857)
```

![[diagram: 07-delete-detach | Removing about 102,000 rows. DELETE took 100 ms and wrote 5.7 MB of log. DETACH took 5 ms and DROP 6 ms, each writing under 0.05 MB. The one table stayed 139 MB; the partitions went from 118 MB to 108 MB.]]

The `DELETE` read and marked 102,000 rows dead, wrote a log record for each (5.7 MB, about 56 bytes per row), and left the table exactly as large as before, 139 MB, because the dead versions stay until vacuum makes the space reusable, as lecture 3 showed. The detach and drop changed the catalog and removed a file. They took a few milliseconds and the log held almost nothing, and the partitions' total size fell by one month's share. Nothing is left to vacuum. The time of the `DELETE` here is small because the table is small: it grows with the rows removed, and the detach does not. The worked example extrapolates that to a real size.

`DETACH` is "often preferable" to `DROP` because it keeps the data as a standalone table: you can back it up with `COPY` or `pg_dump`, aggregate it into a summary, or run reports before dropping it [PGPartitioning]. A common monthly job is therefore: create next month's partition, detach the oldest, archive it, drop it. The statements need locks, which is the next section.

## 9. Locks: DETACH, CONCURRENTLY and ATTACH

A plain `DETACH PARTITION` and a `DROP TABLE` of a partition need an `ACCESS EXCLUSIVE` lock on the parent [PGPartitioning]. That lock conflicts with every other lock mode, including the `ACCESS SHARE` that a plain `SELECT` takes, which conflicts with `ACCESS EXCLUSIVE` only [PGLocking]. So the command waits for every transaction that has touched the table. That alone is tolerable. The damage is that, in the run below, new queries queue behind the waiting command.

The block opens a transaction A that has read the table and stays open. Then session B starts the `DETACH`, and after a second session C, an ordinary new reader, tries the same query with a 500 ms `lock_timeout`. Then A ends. The block does the round twice: with plain `DETACH PARTITION`, and with `DETACH PARTITION ... CONCURRENTLY`, which, in the manual's words, "allows the detach operation to require only SHARE UPDATE EXCLUSIVE lock on the parent table" [PGPartitioning].

```python
import threading, time, psycopg

PORT = 5432          # change to your server's port
def connect():
    return psycopg.connect(host="127.0.0.1", port=PORT, user="postgres", autocommit=True, prepare_threshold=None)

def one_round(label, detach_sql):
    a = connect()                                   # session A: a transaction that has read the table and stays open
    a.execute("BEGIN")
    a.execute("SELECT count(*) FROM sales WHERE sold_at >= '2026-03-01' AND sold_at < '2026-04-01'").fetchone()
    done = {}
    def run_detach():
        b = connect()
        t0 = time.perf_counter()
        b.execute(detach_sql)
        done["seconds"] = time.perf_counter() - t0
        b.close()
    t = threading.Thread(target=run_detach); t.start()   # session B: the DDL; it has to wait for A
    time.sleep(1)
    c = connect()                                   # session C: an ordinary new reader
    c.execute("SET lock_timeout = '500ms'")
    try:
        n = c.execute("SELECT count(*) FROM sales WHERE sold_at >= '2026-03-01' AND sold_at < '2026-04-01'").fetchone()[0]
        outcome = f"answered at once ({n} rows)"
    except psycopg.errors.LockNotAvailable:
        outcome = "waited, then gave up after 500 ms (lock timeout)"
    waiting = c.execute("SELECT count(*) FROM pg_stat_activity WHERE wait_event_type = 'Lock' OR (wait_event = 'virtualxid')").fetchone()[0]
    a.execute("ROLLBACK")                           # A finishes; B can go on
    t.join()
    print(f"{label:<34} new reader: {outcome}; DDL finished {done['seconds']:.1f} s after it started")
    c.close(); a.close()

one_round("DETACH PARTITION", "ALTER TABLE sales DETACH PARTITION sales_2026_12")
db = connect()
db.execute("ALTER TABLE sales ATTACH PARTITION sales_2026_12 FOR VALUES FROM ('2026-12-01 00:00:00+00') TO ('2027-01-01 00:00:00+00')")
one_round("DETACH PARTITION CONCURRENTLY", "ALTER TABLE sales DETACH PARTITION sales_2026_12 CONCURRENTLY")
db.execute("ALTER TABLE sales ATTACH PARTITION sales_2026_12 FOR VALUES FROM ('2026-12-01 00:00:00+00') TO ('2027-01-01 00:00:00+00')")
```

Output:

```text
DETACH PARTITION                   new reader: waited, then gave up after 500 ms (lock timeout); DDL finished 1.5 s after it started
DETACH PARTITION CONCURRENTLY      new reader: answered at once (102142 rows); DDL finished 1.0 s after it started
```

![[diagram: 07-lock-queue | A DDL command waiting on an open transaction. With plain DETACH the new reader queues behind the waiting DDL and times out after 500 ms. With DETACH CONCURRENTLY the new reader is answered at once. In both cases the DDL finishes when the open transaction ends. A schematic of one run.]]

With the plain command, the new reader waited and gave up, although the reader's own lock (`ACCESS SHARE`) does not conflict with A's. It was blocked only because B, which needs `ACCESS EXCLUSIVE`, was already waiting ahead of it. The manual describes this in its account of `pg_blocking_pids`: a process is also blocked by one that "is waiting for a lock that would conflict with the blocked process's lock request and is ahead of it in the wait queue" [PGFuncInfo]. So one waiting `ALTER` can stall a whole busy table, and `SELECT pg_blocking_pids(pid)` shows who is first in line. Lecture 8 returns to this queue. With `CONCURRENTLY`, the new reader answered at once. Both versions had to wait for A, and in both the DDL finished only when A ended, about a second after it started. The difference is that the concurrent form waits without blocking anyone. The manual describes how: it uses two transactions, takes `SHARE UPDATE EXCLUSIVE` on the parent and the partition in the first and marks the partition as being detached, then waits for all transactions using the table to finish, and only then takes `ACCESS EXCLUSIVE` on the partition alone [PGAlterTable]. It "cannot be run in a transaction block and is not allowed if the partitioned table contains a default partition" [PGAlterTable]. If it is canceled halfway, `DETACH ... FINALIZE` completes it, and only one partition can be pending detach at a time [PGAlterTable].

**Adding** a partition has its own cost. `CREATE TABLE ... PARTITION OF` takes `ACCESS EXCLUSIVE` on the parent, while attaching an existing table takes only `SHARE UPDATE EXCLUSIVE` on the parent, plus `ACCESS EXCLUSIVE` on the table being attached [PGPartitioning] [PGAlterTable]. The attach has to prove that every row in the new table fits the bounds. Unless the table already carries a `CHECK` constraint that matches, the "table will be scanned to validate the partition constraint while holding an ACCESS EXCLUSIVE lock on that partition" [PGPartitioning]. The block loads a January 2027 table of 100,000 rows outside the partition tree, with the same primary key and index so that none has to be built, and attaches it twice, without and with a matching `CHECK` constraint. It sets the server's message level so that the server says what it did.

```python
import time, psycopg

PORT = 5432          # change to your server's port
db = psycopg.connect(host="127.0.0.1", port=PORT, user="postgres", autocommit=True, prepare_threshold=None)
db.execute("SET TIME ZONE 'GMT'")

db.execute("CREATE TABLE sales_2027_01 (LIKE sales INCLUDING DEFAULTS)")     # built outside the partition tree
db.execute("""INSERT INTO sales_2027_01
              SELECT 2000000 + i, 1 + i % 1000, timestamptz '2027-01-01 00:00:00+00' + (i % 2678400) * interval '1 second', 1000 + i % 9000
              FROM generate_series(1, 100000) AS i""")
db.execute("ALTER TABLE sales_2027_01 ADD PRIMARY KEY (sale_id, sold_at)")   # matching indexes, so ATTACH does not build any
db.execute("CREATE INDEX ON sales_2027_01 (event_id)")
db.execute("ANALYZE sales_2027_01")
BOUNDS = "FOR VALUES FROM ('2027-01-01 00:00:00+00') TO ('2027-02-01 00:00:00+00')"

notes = []                                           # the server says what it did, at debug level
db.add_notice_handler(lambda d: notes.append(d.message_primary))
db.execute("SET client_min_messages = debug1")

def attach(label):
    notes.clear()
    t0 = time.perf_counter()
    db.execute(f"ALTER TABLE sales ATTACH PARTITION sales_2027_01 {BOUNDS}")
    ms = (time.perf_counter() - t0) * 1000
    said = [n for n in notes if "partition constraint" in n or "verifying table" in n]
    print(f"{label:<28}{ms:7.1f} ms   {said[0]}")

attach("ATTACH, no CHECK constraint")
db.execute("ALTER TABLE sales DETACH PARTITION sales_2027_01")
db.execute("""ALTER TABLE sales_2027_01 ADD CONSTRAINT jan_2027
              CHECK (sold_at >= '2027-01-01 00:00:00+00' AND sold_at < '2027-02-01 00:00:00+00')""")
attach("ATTACH, matching CHECK")
db.execute("ALTER TABLE sales_2027_01 DROP CONSTRAINT jan_2027")             # the manual recommends dropping it afterwards
```

Output:

```text
ATTACH, no CHECK constraint     9.0 ms   verifying table "sales_2027_01"
ATTACH, matching CHECK          0.9 ms   partition constraint for table "sales_2027_01" is implied by existing constraints
```

Without the constraint, the server printed `verifying table`, a scan of the new table, and the attach took 9 ms. With the constraint it said that the partition constraint "is implied by existing constraints" and took 0.9 ms. At 100,000 rows the difference is milliseconds; at 484 million rows (the worked example) the scan runs under an `ACCESS EXCLUSIVE` lock on the new table, which no reader of the parent can be using yet, so I expect it to hurt the loading job and not the readers; I did not test that. The manual's advice is to add the `CHECK` first and drop it afterwards, which the block does [PGPartitioning]. The messages are server debug output at `DEBUG1` that I observed on 16.2, and the manual does not list them; the behavior they report is documented: the scan "can be avoided if an appropriate CHECK constraint is present" [PGAlterTable]. The counter `seq_scan` in `pg_stat_user_tables` is not a reliable test, because it went up by one in both cases.

## 10. Hash and list partitioning

Range partitioning fits a key that grows, like time. A key that is a name or an identifier with no order suits **hash** partitioning, which spreads rows by a hash so that no partition grows without bound. The next block builds `tickets`, partitioned into eight pieces by `event_id` with a modulus of 8 and a remainder 0 to 7, loads 400,000 rows over 1,000 events, and prints the rows per partition and the plan for an equality and for a range.

```python
import psycopg

PORT = 5432          # change to your server's port
db = psycopg.connect(host="127.0.0.1", port=PORT, user="postgres", autocommit=True, prepare_threshold=None)
db.execute("""
CREATE TABLE tickets (
  ticket_id bigint NOT NULL,
  event_id  int    NOT NULL,
  seat      int    NOT NULL,
  PRIMARY KEY (ticket_id, event_id)
) PARTITION BY HASH (event_id)
""")
for r in range(8):
    db.execute(f"CREATE TABLE tickets_p{r} PARTITION OF tickets FOR VALUES WITH (MODULUS 8, REMAINDER {r})")
db.execute("INSERT INTO tickets SELECT i, 1 + i % 1000, i % 500 FROM generate_series(1, 400000) AS i")
db.execute("ANALYZE tickets")

print("partition    rows  events")
for r in db.execute("SELECT tableoid::regclass::text, count(*), count(DISTINCT event_id) FROM tickets GROUP BY 1 ORDER BY 1"):
    print(f"{r[0]:<11}{r[1]:>7}{r[2]:>8}")
for label, sql in (("event_id = 500", "SELECT * FROM tickets WHERE event_id = 500"),
                   ("event_id BETWEEN 500 AND 510", "SELECT * FROM tickets WHERE event_id BETWEEN 500 AND 510")):
    plan = [l for (l,) in db.execute("EXPLAIN " + sql)]
    print(f"{label:<30} scans {sum('Scan on tickets_p' in l for l in plan)} of 8 partitions")
```

Output:

```text
partition    rows  events
tickets_p0   49600     124
tickets_p1   49600     124
tickets_p2   56000     140
tickets_p3   43200     108
tickets_p4   54000     135
tickets_p5   44000     110
tickets_p6   54400     136
tickets_p7   49200     123
event_id = 500                 scans 1 of 8 partitions
event_id BETWEEN 500 AND 510   scans 8 of 8 partitions
```

![[diagram: 07-hash-balance | Rows in each of eight hash partitions of tickets, between 43,200 and 56,000, with a dashed line at an even share of 50,000. Close to even, not equal.]]

Two lessons. The spread is close to even but not equal, from 43,200 to 56,000 rows, because only 1,000 distinct keys are hashed into eight buckets, and whole events go together: an event's rows are never split across partitions. With only a few keys, or one very hot key, hash partitioning can balance poorly, and nothing moves a hot key. And the pruning follows the operator: an equality (`event_id = 500`) names one remainder, so one partition was scanned; a range (`BETWEEN 500 AND 510`) says nothing a hash can use, so all eight were scanned. Hash partitioning gives spread and not locality. A range scan across the key, or the removal of everything before a date, gets no help from it.

**List** partitioning names the values that go in each partition, for example one partition per region or per tenant class [PGCreateTable]. I did not run a list-partitioned table here. The manual's caution applies to every method: choosing a partition per customer, with a few large customers today, has to survive the day there are many small ones [PGPartitioning].

## 11. The parent has no statistics

Section 2 analyzed the twelve partitions but not `sales`. The partitioned table holds no rows, and the manual is plain about the consequence: "autovacuum does not run ANALYZE on partitioned tables, and this can cause suboptimal plans for queries that reference partitioned table statistics". Its advice is to run `ANALYZE` manually "when they are first populated, and again whenever the distribution of data in their partitions changes significantly" [PGVacuum]. This is the home of the warning in lecture 5, section 7, about a table that autovacuum never analyzes. `ANALYZE` on a partitioned table samples all the partitions together and also updates each one; no statistics are collected for the parent alone, "because with partitioning it's guaranteed to be empty" [PGAnalyze]. The block counts the parent's statistics rows, plans a `GROUP BY` over the whole table, runs `ANALYZE sales`, and plans it again.

```python
import psycopg

PORT = 5432          # change to your server's port
db = psycopg.connect(host="127.0.0.1", port=PORT, user="postgres", autocommit=True, prepare_threshold=None)

def top_of_plan(sql, lines=2):
    for (line,) in list(db.execute("EXPLAIN " + sql))[:lines]:
        print(line)

Q = "SELECT event_id, count(*) FROM sales GROUP BY event_id"
print("rows in pg_stats for the parent:", db.execute("SELECT count(*) FROM pg_stats WHERE tablename = 'sales'").fetchone()[0],
      "- for one partition:", db.execute("SELECT count(*) FROM pg_stats WHERE tablename = 'sales_2026_03'").fetchone()[0])
print("-- GROUP BY event_id (the table has 1,000 events), before ANALYZE of the parent")
top_of_plan(Q)
db.execute("ANALYZE sales")
print("rows in pg_stats for the parent after ANALYZE sales:", db.execute("SELECT count(*) FROM pg_stats WHERE tablename = 'sales'").fetchone()[0])
print("-- after ANALYZE sales")
top_of_plan(Q)
```

Output:

```text
rows in pg_stats for the parent: 0 - for one partition: 4
-- GROUP BY event_id (the table has 1,000 events), before ANALYZE of the parent
HashAggregate  (cost=32771.14..32773.14 rows=200 width=12)
  Group Key: sales.event_id
rows in pg_stats for the parent after ANALYZE sales: 4
-- after ANALYZE sales
HashAggregate  (cost=32771.14..32781.14 rows=1000 width=12)
  Group Key: sales.event_id
```

The parent had no `pg_stats` rows and the partitions did. The planner, with nothing to go on for the parent, guessed 200 groups for a column that has 1,000 distinct values. After `ANALYZE sales` it estimated 1,000. The error is harmless for this one aggregate, but the same kind of error feeds the join choices of lecture 5. A bulk load into a partitioned table is a case for `ANALYZE` in the load job, as for any table. Two related planner settings are off by default and are not covered here: partitionwise join and partitionwise aggregate, which work partition by partition and "can result in a large increase in overall memory consumption" [PGPlannerCfg].

## 12. Choosing the key and the count, and where partitioning stops

The manual's first design rule: often the best key is "the column or set of columns which most commonly appear in WHERE clauses of queries being executed on the partitioned table", but the primary key rule and the way you remove data weigh in as well [PGPartitioning]. For a time series, the timestamp serves all three: queries ask for a range of time, the primary key can carry it, and old data goes in whole partitions. The count is a trade. Too few partitions leave indexes large and locality poor; too many cost planning time and memory (section 7). A rule I use is to choose partitions of a size that a monthly or weekly job can create, detach and drop without thought, keep the count in the dozens or low hundreds, and test with a copy of the real workload. The manual agrees that "Simulations of the intended workload are often beneficial for optimizing the partitioning strategy" and that "re-partitioning large quantities of data can be painfully slow", so the choice is hard to undo [PGPartitioning].

A hot partition is still one machine. If this month's partition takes all the writes, it takes them on the same CPU, disk and log as every other partition, and the log of lecture 6 ships the same bytes to the standby. Partitioning does not raise write throughput or make the server survive its own failure. That is the line to the next level. **Sharding** puts data on different machines. One way to place a partition on another server is to make it a foreign table, read through a foreign data wrapper such as `postgres_fdw`. The manual says that "considerable care is needed because it is then the user's responsibility that the contents of the foreign table satisfy the partitioning rule" [PGPartitioning] [PGFdw]. I did not run it: the build I used has no `postgres_fdw`. Everything that makes sharding hard, such as choosing a shard key, rebalancing, and transactions across shards, is in System Design lecture 5 and Distributed Systems lecture 7.

## Worked example

A table of events grows 50 GB a month, and the retention rule keeps 13 months. The question: what does partitioning change in the monthly job? The block measures this lecture's table for the two numbers it needs: the bytes of one row with its indexes, and the log written per deleted row, measured on the one-table copy inside a transaction that is rolled back. It then does the arithmetic.

```python
import psycopg

PORT = 5432          # change to your server's port
db = psycopg.connect(host="127.0.0.1", port=PORT, user="postgres", autocommit=True, prepare_threshold=None)
db.execute("SET TIME ZONE 'GMT'")

# What one row costs, from the March partition of this lecture's table (heap and indexes together)
size, rows = db.execute("SELECT pg_total_relation_size('sales_2026_03'), count(*) FROM sales_2026_03").fetchone()
bytes_per_row = size / rows

# What deleting one row costs in log, measured on the one-table copy and rolled back
w0 = float(db.execute("SELECT pg_current_wal_insert_lsn() - '0/0'::pg_lsn").fetchone()[0])
db.execute("BEGIN")
n = db.execute("DELETE FROM sales_plain WHERE sold_at >= '2026-03-01' AND sold_at < '2026-04-01'").rowcount
db.execute("ROLLBACK")
wal_per_deleted_row = (float(db.execute("SELECT pg_current_wal_insert_lsn() - '0/0'::pg_lsn").fetchone()[0]) - w0) / n

monthly_gb, months = 50, 13
rows_month = monthly_gb * 1e9 / bytes_per_row
print(f"measured: {bytes_per_row:.0f} bytes per row with its indexes; {wal_per_deleted_row:.0f} bytes of log per deleted row")
print(f"{monthly_gb} GB a month is about {rows_month / 1e6:,.0f} million rows a month")
print(f"retention of {months} months keeps {months * monthly_gb} GB, in {months + 1} partitions (one more for the month being filled)")
print(f"deleting one month row by row: about {rows_month * wal_per_deleted_row / 1e9:,.0f} GB of log, then vacuum, and the file stays {monthly_gb} GB")
print("detaching and dropping one month: a catalog change (section 8), whatever the size")
```

Output:

```text
measured: 103 bytes per row with its indexes; 117 bytes of log per deleted row
50 GB a month is about 484 million rows a month
retention of 13 months keeps 650 GB, in 14 partitions (one more for the month being filled)
deleting one month row by row: about 56 GB of log, then vacuum, and the file stays 50 GB
detaching and dropping one month: a catalog change (section 8), whatever the size
```

At 103 bytes a row, 50 GB a month is about 484 million rows, and 13 months is 650 GB in 14 partitions (one more for the month being filled). Deleting the oldest month row by row would write tens of gigabytes of log: between about 27 GB at 56 bytes a row (what the `DELETE` of section 8 wrote per row) and 56 GB at 117 bytes a row (the figure printed above, from a rolled-back delete of March), and the table would still be 650 GB, because the space is reusable only after vacuum, which has its own long run. The bytes per row depend on the state of the pages (full-page images after a checkpoint, hint bits), so measure on your own data. Both numbers extrapolate a small measurement to a size I did not test. The partitioned job is four steps: create next month's partition, `DETACH ... CONCURRENTLY` the oldest, archive it if the business needs it, and `DROP` it. The costs are a catalog change and the wait for open transactions of section 9, whatever the size, and the storage comes back at once. The queries that name the time range read one or a few partitions of 50 GB, and the ones that do not read all 650 GB, as in section 7, which is why the key must be in the queries as well as in the table.

## Limits and open questions

**Established.** By the manual for version 16 and my runs on PostgreSQL 16.2: the routing rules and the error text; the primary key rule and its consequence for uniqueness; pruning at plan time and at run time, with page counts that were stable; the per-partition cost for a query without the key; the planning time at 10, 100 and 1,000 partitions; the `DELETE` against `DETACH` and `DROP` figures; the lock behavior of plain and concurrent detach; the attach with and without a `CHECK`; the balance of eight hash partitions; the missing parent statistics.

**Machine-specific.** Every time, and every planning time. The machine was shared with other work, so one run can differ by more than a factor of two on a loaded machine. The planning time at 1,000 partitions, 754 ms here, was 915 ms in an earlier run of the same block and 1,925 ms in another, and the `DELETE` of section 8 took 209 ms in one run and 100 ms in another. The WAL bytes per deleted row ranged from 56 to 117 across my measurements.

**Not run.** List partitioning; sub-partitioning; `DETACH ... FINALIZE`; creating a partitioned index with `ON ONLY` and attaching it; partitionwise join and aggregate; `postgres_fdw` and foreign partitions; run-time pruning from a nested loop or a subquery; a function wrapped around the key; the memory cost of many partitions in many sessions; and any version except 16.2. I also did not test a workload with concurrent writers while the DDL waits, and the lock queue is what I saw in a three-session run.

**Open.** Where partitioning starts to pay for your table. The manual's rule is a table larger than memory, and the numbers here are for a 139 MB table in a fully cached server, where the pruned query's advantage was a factor of two to three in time against one table, and a factor of 12 in pages against an unpruned scan. On a table that does not fit in memory, the advantage in pages is a different advantage, and I could not measure it on this machine. The honest answer is to test with your queries and data.

## In practice

**Decisions it informs.** Whether to partition at all (is the table larger than memory, and does a retention rule or a dominant key exist?); which key (the one in most `WHERE` clauses, usually time); how big a partition (so that creating, detaching and dropping is routine); range, hash or list (range for time, hash for spread, list for known categories); and whether the primary key still gives you the uniqueness you need.

**What to look for in a review.** A query on a partitioned table with no key in the `WHERE` clause. A primary key or unique constraint that quietly became `(id, key)`, with the application assuming `id` alone is unique. A default partition on a table that gets partitions added. A `DROP` or plain `DETACH` of a partition in a job with no `lock_timeout`. A new partition created for next month by hand. A bulk load with no `ANALYZE` of the parent.

**A check to put in the build.** Run `EXPLAIN` on each hot query against data with all partitions present, and assert that the number of partitions scanned is small. Test the monthly job: create the next partition ahead of time, and check that inserts for tomorrow do not fail with "no partition found". Run `ANALYZE` on the parent after a load.

**A metric to watch.** The number of partitions a hot query scans; planning time for the statements that touch the most partitions; the size of the largest partition; and an alert when no partition exists for the next period. A late partition makes inserts fail, and an early one is free.

**Common mistakes at work.**

> **Common mistake.** Partitioning a table that is small or mostly read through another key. The queries pay for twelve searches and the table gains nothing.

> **Common mistake.** Expecting a partitioned table to enforce a unique id. The primary key now includes the partition key, and `sale_id` alone can repeat.

> **Common mistake.** Running a plain `DETACH` or `DROP` on a busy table with no `lock_timeout`. A waiting command stalls every later query behind it.

A concrete example: in my run, a query for one event over the whole year touched about the same pages in the partitioned table as in one table, 1,224 against 1,204, and took 2.1 ms against 0.8 ms. The partitioning had helped the month queries and cost the event query, and the fix was in the application: pass the time range, or keep a second path for event queries.

## Explain it back

<details><summary>Prompt: What does partitioning give you, and what does it not?</summary>

A good explanation covers:
- Pruning: a query that names the key reads one or a few partitions, in my run 752 pages against 8,830 for all twelve.
- Cheap removal: detach and drop change the catalog, with no per-row log and nothing to vacuum.
- Smaller indexes per partition, and sequential scans of one partition instead of scattered index reads.
- It is one server: no extra write capacity and no protection from that machine's failure; sharding across machines is a different topic.
- It costs: queries without the key visit every partition, and planning time grows with the count.

</details>

<details><summary>Prompt: Why must a primary key on a partitioned table include the partition key, and what follows from it?</summary>

A good explanation covers:
- Each partition has its own index, and an index can enforce uniqueness only inside its own table.
- The partition structure has to guarantee that duplicates cannot land in two partitions, which holds only if the key is part of the unique columns.
- So the key is `(sale_id, sold_at)` and `sale_id` alone can repeat in another partition.
- If the application needs a globally unique id, it must generate collision-free ids; the database cannot enforce it.

</details>

<details><summary>Prompt: Explain what pruning is, and how plan-time and run-time pruning differ.</summary>

A good explanation covers:
- The planner compares the `WHERE` clause with each partition's bounds and leaves out those that cannot match.
- Plan-time pruning needs constants; the pruned partitions are not in the plan at all.
- Run-time pruning handles values unknown at plan time, such as a prepared statement's parameter, and shows as `Subplans Removed`.
- Pruning does not depend on indexes, only on the bounds and the key in the `WHERE` clause.

</details>

<details><summary>Prompt: How do you remove a month of data from a big partitioned table without hurting the live system?</summary>

A good explanation covers:
- `DETACH PARTITION ... CONCURRENTLY`, so that the command waits for open transactions without blocking new queries; plain `DETACH` and `DROP` need `ACCESS EXCLUSIVE` and queue everyone behind them.
- A `lock_timeout` and a retry, and no default partition, which the concurrent form does not allow.
- Archive the detached table if needed, then drop it; there is no bulk delete, no dead rows and no vacuum.
- New partitions: create the table outside, add a matching `CHECK`, attach, and drop the `CHECK`, so that the attach does not scan.

</details>

## Interview questions

<details><summary>Question: Why must the primary key of a partitioned table include the partition key?</summary>

**Model answer.** Because each partition has its own index, and an index can enforce uniqueness only within its own table. PostgreSQL has no global index across partitions. For uniqueness to hold across the whole table, the partition structure has to make duplicates impossible in different partitions, and it does that only if the partition key is among the unique columns: two rows with the same unique columns have the same key, so they go to the same partition, where the index catches them. The manual states the rule and the reason. The consequence is that a column like `sale_id` alone can repeat in two partitions, which I showed by inserting it twice. If the application needs a unique id, it has to generate ids that cannot collide.

**Common weak answer.** "It is a PostgreSQL limitation that will be fixed." Weak because it gives no reason. The limit follows from per-partition indexes, and any global uniqueness check would have to look in every partition for each insert.

**Follow-up: Can you add a unique constraint on just `sale_id` to a partitioned table?** No. The manual says the constraint's columns must include all of the partition key columns; the attempt in the block failed with that error. The workaround is in the application, for example one sequence for all ids.

</details>

<details><summary>Question: You partitioned a big table and one query got slower. Why?</summary>

**Model answer.** The query probably does not name the partition key, so the planner cannot prune and every partition is searched. In my run, a query for one event over the whole year read about the same pages as on one table, 1,224 against 1,204, and was slower, 2.1 ms against 0.8 ms, because twelve small searches and twelve plan nodes cost more than one. Planning is the other cost: with 1,000 partitions and no key in the `WHERE` clause, planning alone took 754 ms against 0.03 ms when the key was named. The fix is to put the key in the query, reduce the partition count, or keep the table whole if no key dominates. Check with `EXPLAIN` how many partitions the plan scans.

**Common weak answer.** "Partitions are always faster; the query must have been badly written before." Weak because partitioning speeds only queries that prune, and it adds cost to the others.

**Follow-up: How would you tell that run-time pruning is working for a prepared statement?** The plan has an `Append` with `Subplans Removed: N`, as in the generic plan of section 6, where 11 of 12 children were removed. Other pruning during execution shows only in differing `loops` counts.

</details>

<details><summary>Question: How do you delete last year's data from a large table without bloating it?</summary>

**Model answer.** Partition by the time key, one partition per month or so, and remove old data by dropping partitions. `DETACH PARTITION` then `DROP TABLE` changes the catalog and removes a file, so it takes milliseconds and writes almost no log, while a `DELETE` writes a log record per row and leaves dead rows that need vacuum and a table that does not shrink: in my run, 100 ms and 5.7 MB of log for 102,000 rows and the table stayed 139 MB, against 5 ms and 6 ms for detach and drop. The manual says dropping or detaching is "far faster than a bulk operation" and avoids the vacuum overhead of a bulk delete. Use `DETACH ... CONCURRENTLY` on a live table, so it does not block queries, and archive the detached table first if needed.

**Common weak answer.** "Delete in small batches and run vacuum." Weak because it is slower, writes log for every row, and leaves the file sizes and index bloat to a later `VACUUM FULL` or reindex.

**Follow-up: What does the plain DETACH do to the traffic on the table?** It waits for an `ACCESS EXCLUSIVE` lock on the parent. While it waits for an open transaction to finish, new queries queue behind it; in my run a new reader timed out at 500 ms.

</details>

<details><summary>Question: How do you add and remove partitions on a live table?</summary>

**Model answer.** To remove: `DETACH PARTITION ... CONCURRENTLY`, which takes `SHARE UPDATE EXCLUSIVE` on the parent and waits for the transactions using the table without blocking new ones, then `DROP`. It cannot run in a transaction block, and it is not allowed if the table has a default partition. To add: create the new table outside the tree with the same columns and indexes, load it, add a `CHECK` constraint that matches the bounds, and attach it. The attach takes `SHARE UPDATE EXCLUSIVE` on the parent, and the matching `CHECK` lets it skip the validation scan: 0.9 ms against 9 ms in my run, and at real size the difference is a scan under a lock. Then drop the redundant `CHECK`. Create next period's partition ahead of time, with an alert if it is missing.

**Common weak answer.** "`CREATE TABLE ... PARTITION OF` whenever a new month starts." Weak because it takes an `ACCESS EXCLUSIVE` lock on the parent, and an insert for the new month fails if the job is late.

**Follow-up: Why does a default partition complicate this?** Adding a partition makes the server scan the default partition to check that no row belongs in the new one, under a lock, unless a `CHECK` rules it out, and the concurrent detach is not allowed with one.

</details>

<details><summary>Question: Range, list or hash partitioning: how do you choose?</summary>

**Model answer.** By how the key is queried and how the data leaves. Range for a key with order, above all time: queries ask for ranges, and old data goes in whole partitions. List for known categories, such as a region, when queries name one. Hash for spread when no order or retention applies, so that no partition grows without bound. In my hash run, eight partitions held 43,200 to 56,000 rows, an equality on the key scanned one partition, and a range scanned all eight. So hash buys balance and not locality, and a hot key stays hot. Whichever the method, the key has to appear in the queries, or nothing is pruned.

**Common weak answer.** "Hash, because it balances the load." Weak because the balance is only approximate, a range query gets no pruning, and retention by dropping partitions is lost.

**Follow-up: Is partitioning the same as sharding?** No. Partitions are on one server and share its memory, disk and failure; sharding puts parts on different machines, which adds write capacity and new problems of rebalancing and cross-shard transactions (System Design lecture 5 and Distributed Systems lecture 7).

</details>

<details><summary>Question: After loading a partitioned table, the plans for a GROUP BY look wrong. What do you check?</summary>

**Model answer.** The parent's statistics. The partitioned table holds no rows, and autovacuum does not run `ANALYZE` on partitioned tables, so after a load the parent has none, even though the partitions were analyzed. In my run the parent had no `pg_stats` rows and the planner guessed 200 groups for a column with 1,000 values; after `ANALYZE` on the parent, it estimated 1,000. Run `ANALYZE` on the parent after the load and again when the distribution changes much. This is the case of a table that autovacuum never analyzes.

**Common weak answer.** "Autovacuum will fix it." Weak because the manual says autovacuum does not analyze partitioned tables, so the statistics stay missing until someone runs `ANALYZE`.

**Follow-up: Does `ANALYZE` on the parent also analyze the partitions?** Yes: it samples rows from all the partitions for the parent's statistics and updates each partition's own, and each leaf is analyzed once.

</details>

## Check yourself

<details><summary>A row has `sold_at = '2026-04-01 00:00:00+00'` and the partitions are monthly. Which one does it go to, and why?</summary>April. A range partition's lower bound is inclusive and its upper bound exclusive, so the March partition ends just before that instant and the April partition starts at it.</details>

<details><summary>Why can `sale_id` repeat in a table partitioned by `sold_at` whose primary key is `(sale_id, sold_at)`?</summary>Each partition's index enforces uniqueness only inside its own table, and the key is the pair. Two rows with the same `sale_id` and different `sold_at` can go to different partitions, and no index sees both.</details>

<details><summary>What does `Subplans Removed: 11` in a plan mean, and when does it appear?</summary>The executor removed eleven partitions from the plan once it knew a value that was unknown at planning time, such as the parameter of a prepared statement. It appears on the `Append` node of a generic plan.</details>

<details><summary>Why is a month removed with `DETACH` and `DROP` cheaper than with `DELETE`?</summary>The `DELETE` marks every row dead and writes a log record per row, and the space comes back only after vacuum. The detach and drop change the catalog and remove a file, with no per-row work and nothing to vacuum.</details>

<details><summary>Why does `autovacuum` not fix the missing statistics of a partitioned table?</summary>It does not process partitioned tables, because they hold no rows, so it never runs `ANALYZE` on the parent. Run `ANALYZE` on the parent after loading and when the distribution changes.</details>

## References
