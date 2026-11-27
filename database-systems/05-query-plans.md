---
format: 2
course: database-systems
order: 5
slug: query-plans
title: Query plans
promise: Read an EXPLAIN ANALYZE plan, say why the planner chose each scan, join and sort, find the estimate that misled it, and find the slow query in the first place.
visibility: public
video: false
minutes: 60
objectives:
  - Compute a sequential scan's estimated cost and a filter's estimated row count from the catalog statistics.
  - Choose between a sequential scan, an index scan, and a bitmap scan from the share of rows a query returns, and say what moves the switch point.
  - Say when a nested loop, a hash join, and a merge join each win, and read each one, and each sort, in a plan.
  - Find the node where estimated rows and actual rows diverge, and name three causes and their fixes.
  - Find the slow queries on a server and decide what to measure next.
prerequisites:
  - relational-models-and-sql
  - indexes-and-b-trees
sources:
  - { id: PGExplain, title: "PostgreSQL documentation (version 16), 14.1 Using EXPLAIN", url: "https://www.postgresql.org/docs/16/using-explain.html", used_for: "plan trees, cost units, scan and join nodes, ANALYZE, BUFFERS, loops, the Sort node, caveats" }
  - { id: PGExplainRef, title: "PostgreSQL documentation (version 16), EXPLAIN", url: "https://www.postgresql.org/docs/16/sql-explain.html", used_for: "ANALYZE runs the query; BUFFERS, TIMING and SETTINGS options" }
  - { id: PGStats, title: "PostgreSQL documentation (version 16), 14.2 Statistics Used by the Planner", url: "https://www.postgresql.org/docs/16/planner-stats.html", used_for: "statistics target, independence assumption, extended statistics and their limits" }
  - { id: PGRowEst, title: "PostgreSQL documentation (version 16), 76.1 Row Estimation Examples", url: "https://www.postgresql.org/docs/16/row-estimation-examples.html", used_for: "most-common-value selectivity and the not-in-the-list formula" }
  - { id: PGPlannerCfg, title: "PostgreSQL documentation (version 16), 20.7 Query Planning", url: "https://www.postgresql.org/docs/16/runtime-config-query.html", used_for: "enable_* flags, random_page_cost, effective_cache_size, parallel_setup_cost, min_parallel_table_scan_size, join_collapse_limit, geqo_threshold" }
  - { id: PGPreset, title: "PostgreSQL documentation (version 16), 20.15 Preset Options", url: "https://www.postgresql.org/docs/16/runtime-config-preset.html", used_for: "block_size default 8192 bytes" }
  - { id: PGMemCfg, title: "PostgreSQL documentation (version 16), 20.4 Resource Consumption", url: "https://www.postgresql.org/docs/16/runtime-config-resource.html", used_for: "work_mem, hash_mem_multiplier, max_parallel_workers_per_gather" }
  - { id: PGIndexOnly, title: "PostgreSQL documentation (version 16), 11.9 Index-Only Scans and Covering Indexes", url: "https://www.postgresql.org/docs/16/indexes-index-only-scans.html", used_for: "when an index-only scan avoids the heap" }
  - { id: PGBitmap, title: "PostgreSQL documentation (version 16), 11.5 Combining Multiple Indexes", url: "https://www.postgresql.org/docs/16/indexes-bitmap-scans.html", used_for: "bitmaps visit table rows in physical order" }
  - { id: PGPrepare, title: "PostgreSQL documentation (version 16), PREPARE", url: "https://www.postgresql.org/docs/16/sql-prepare.html", used_for: "generic versus custom plans" }
  - { id: PGAnalyze, title: "PostgreSQL documentation (version 16), ANALYZE", url: "https://www.postgresql.org/docs/16/sql-analyze.html", used_for: "random sampling; statistics change a little at each run" }
  - { id: PGVacuum, title: "PostgreSQL documentation (version 16), 25.1 Routine Vacuuming", url: "https://www.postgresql.org/docs/16/routine-vacuuming.html", used_for: "autovacuum issues ANALYZE by number of changed rows" }
  - { id: PGStatsView, title: "PostgreSQL documentation (version 16), 54.27 pg_stats", url: "https://www.postgresql.org/docs/16/view-pg-stats.html", used_for: "the correlation column" }
  - { id: PGAutovacuumCfg, title: "PostgreSQL documentation (version 16), 20.10 Automatic Vacuuming", url: "https://www.postgresql.org/docs/16/runtime-config-autovacuum.html", used_for: "autovacuum_analyze_threshold 50 and autovacuum_analyze_scale_factor 0.1" }
  - { id: PGCreateStats, title: "PostgreSQL documentation (version 16), CREATE STATISTICS", url: "https://www.postgresql.org/docs/16/sql-createstatistics.html", used_for: "the statistics kinds ndistinct, dependencies and mcv" }
  - { id: PGWith, title: "PostgreSQL documentation (version 16), 7.8 WITH Queries (Common Table Expressions)", url: "https://www.postgresql.org/docs/16/queries-with.html", used_for: "a side-effect-free CTE referenced once is folded into the parent; MATERIALIZED overrides" }
  - { id: PGParallel, title: "PostgreSQL documentation (version 16), 15.1 How Parallel Query Works", url: "https://www.postgresql.org/docs/16/how-parallel-query-works.html", used_for: "Gather and Gather Merge, workers planned and launched" }
  - { id: PGParallelPlans, title: "PostgreSQL documentation (version 16), 15.3 Parallel Plans", url: "https://www.postgresql.org/docs/16/parallel-plans.html", used_for: "parallel scans; reducing parallel_setup_cost; a parallel plan may be slower than the serial one" }
  - { id: PGLogging, title: "PostgreSQL documentation (version 16), 20.8 Error Reporting and Logging", url: "https://www.postgresql.org/docs/16/runtime-config-logging.html", used_for: "log_min_duration_statement" }
  - { id: PGMonitoring, title: "PostgreSQL documentation (version 16), 28.2 The Cumulative Statistics System", url: "https://www.postgresql.org/docs/16/monitoring-stats.html", used_for: "pg_stat_user_tables seq_scan, seq_tup_read, idx_scan" }
  - { id: PGStatStatements, title: "PostgreSQL documentation (version 16), F.32 pg_stat_statements", url: "https://www.postgresql.org/docs/16/pgstatstatements.html", used_for: "per-statement counters; needs shared_preload_libraries (not available in the build I ran)" }
  - { id: PGAutoExplain, title: "PostgreSQL documentation (version 16), F.4 auto_explain", url: "https://www.postgresql.org/docs/16/auto-explain.html", used_for: "logging the plans of slow statements (not available in the build I ran)" }
  - { id: PGLimit, title: "PostgreSQL documentation (version 16), 7.6 LIMIT and OFFSET", url: "https://www.postgresql.org/docs/16/queries-limit.html", used_for: "the planner takes LIMIT into account" }
checked: 2026-11-26
---

## In brief

SQL says what rows you want, never how to find them. For each query the **planner** builds a **plan**, a tree of steps, and runs the one with the lowest estimated **cost**. The cost is a number in the planner's own units, computed from statistics about your tables before the query starts [PGExplain]. The plan is fixed before the query runs. If a guess turns out to be wrong halfway through, the query does not change its route.

Three choices matter most: how to read each table (a **scan**), how to combine two tables (a **join**), and how many rows each step passes up, its **selectivity**. A library is a fair picture of the first choice. To find every book about volcanoes you can walk every shelf, or look in the catalog and fetch each book. If five books match, the catalog wins by a mile. If a third of the library matches, the catalog loses, because you make thousands of separate trips where one walk down the aisles would have touched every book anyway. The planner does not count the matching books first. It reads a summary card ("about 2% of books are about volcanoes") and multiplies. When the card is out of date, or two facts on it are secretly linked, the guess is wrong and the planner commits to the wrong route.

`EXPLAIN ANALYZE` prints the plan with the guesses and the real counts side by side. Reading a plan is finding the first node, from the bottom, where the guess and the truth part ways. This lecture builds that skill on one set of tables: how a cost is computed, where `rows=` comes from, why the choice between scans moves with the share of rows returned, what the three joins and the sort cost, which errors the planner makes and what repairs them, and how to find the slow query on a server in the first place. Every plan printed here is from my own runs on PostgreSQL 16.2.

## 1. The data and the tool

Box Office keeps `orders` (200,000 rows), `events` (1,000), and `payments` (200,000, one per order). A quarter of the orders belong to event 1, the hot event, and the rest spread over the other 999. Status is 90% paid, 8% pending, 2% refunded. The data comes from arithmetic, not random numbers, so you get the same rows I did. All results are mine: PostgreSQL 16.2, a Windows build, one session, everything in memory. `ANALYZE` samples rows at random, so your estimates can differ from mine by a few percent, and your timings and the split between `hit` and `read` pages by more. Run the blocks in one session, in order: each block builds on the tables and settings of the ones before it, and a block that needs a different setting says so.

The first block builds the tables. It also turns off parallel query and JIT compilation for this database, so that every later plan stays serial and short; section 11 turns parallel query back on.

```python
import psycopg

PORT = 5432          # change to your server's port
db = psycopg.connect(host="127.0.0.1", port=PORT, user="postgres", autocommit=True, prepare_threshold=None)

db.execute("""
CREATE TABLE events (
  event_id int PRIMARY KEY,
  city     text NOT NULL,
  capacity int  NOT NULL
);
INSERT INTO events
SELECT g, 'city' || (g % 10), 500 + (g % 7) * 100
FROM generate_series(1, 1000) AS g;

CREATE TABLE orders (
  order_id     int PRIMARY KEY,
  event_id     int  NOT NULL,
  region       text NOT NULL,
  status       text NOT NULL,
  amount_cents int  NOT NULL
);
INSERT INTO orders
SELECT i, ev, 'r' || (ev % 10),
       CASE WHEN i % 50 < 45 THEN 'paid'
            WHEN i % 50 < 49 THEN 'pending' ELSE 'refunded' END,
       1000 + (i * 37) % 9000
FROM generate_series(1, 200000) AS i,
     LATERAL (SELECT CASE WHEN i % 4 = 0 THEN 1
                          ELSE 2 + (i::bigint * 7919) % 999 END AS ev) AS x;
CREATE INDEX orders_event_idx ON orders (event_id);

CREATE TABLE payments (
  payment_id int PRIMARY KEY,
  order_id   int NOT NULL UNIQUE,
  method     text NOT NULL
);
INSERT INTO payments
SELECT i, i, CASE i % 3 WHEN 0 THEN 'card' WHEN 1 THEN 'wallet' ELSE 'bank' END
FROM generate_series(1, 200000) AS i;
""")
for t in ("events", "orders", "payments"):
    db.execute(f"VACUUM ANALYZE {t}")

# Keep plans serial and readable in every later session (section 11 switches parallel query back on).
name = db.execute("SELECT current_database()").fetchone()[0]
db.execute(f"ALTER DATABASE {name} SET max_parallel_workers_per_gather = 0")
db.execute(f"ALTER DATABASE {name} SET jit = off")

print("server", db.execute("SHOW server_version").fetchone()[0])
for r in db.execute("SELECT relname, relpages, reltuples::int FROM pg_class WHERE relname IN ('events', 'orders', 'payments') ORDER BY 1"):
    print(f"{r[0]:9s} {r[1]:5d} pages {r[2]:8d} rows")
```

Output:

```text
server 16.2
events        6 pages     1000 rows
orders     1274 pages   200000 rows
payments   1082 pages   200000 rows
```

`EXPLAIN` shows the plan without running the query. `EXPLAIN ANALYZE` runs it and adds the actual row counts, the time, and `loops`, the number of times a step ran. The `BUFFERS` option adds the pages each step touched [PGExplain]. A hit is a page that "was found already in cache", and a read is a page that had to be fetched [PGExplainRef]. A page is 8 kB by default [PGPreset], about 157 rows of `orders`. Because `ANALYZE` really executes the statement, wrap an `UPDATE` or `DELETE` in `BEGIN` and `ROLLBACK` when you only want the plan [PGExplainRef]. The helper in the blocks prints the plan lines, minus the `Planning:` block that `BUFFERS` adds.

A plan prints as a tree with children indented under their parent. Rows flow up from the leaves, so read from the bottom. Each line has two parentheses. The first is the guess: startup cost, total cost, expected rows, and row width in bytes. The second is the measurement: time to the first and last row, actual rows, and loops. At every step, compare the two `rows=` values.

## 2. Cost is arithmetic, not time

The first number in a plan, `cost=0.00..3774.00`, is startup cost and total cost, in arbitrary units. Traditionally one unit is the cost of fetching one page sequentially [PGExplain]. For a sequential scan the manual gives the formula: pages times `seq_page_cost`, plus rows times `cpu_tuple_cost`, plus a charge per row for each filter. You can compute it from the catalog, and compare it with the plan:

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

rows = db.execute("""
SELECT relpages, reltuples::int,
       relpages * current_setting('seq_page_cost')::float8
     + reltuples * (current_setting('cpu_tuple_cost')::float8
                  + current_setting('cpu_operator_cost')::float8) AS seq_scan_cost
FROM pg_class WHERE relname = 'orders'""").fetchone()
print("pages %d, rows %d, computed cost of a filtered sequential scan: %.2f" % rows)
explain("SELECT * FROM orders WHERE status = 'refunded'", options="")
```

Output:

```text
pages 1274, rows 200000, computed cost of a filtered sequential scan: 3774.00
Seq Scan on orders  (cost=0.00..3774.00 rows=4040 width=20)
  Filter: (status = 'refunded'::text)
```

The table has 1,274 pages and 200,000 rows. The arithmetic gives $1274 \times 1 + 200000 \times (0.01 + 0.0025) = 3774$, and the plan says `cost=0.00..3774.00`. The units are not milliseconds. The cost only has to rank plans against each other. A node's cost includes its children's, so the top number is the whole plan's, and it is the number the planner minimizes. The planner computes it for many candidate plans before the query starts, from statistics, the table's current size in pages, and constants. It never reads the rows themselves, and it does not observe which pages are in memory. It has two settings that stand for that: `random_page_cost`, which section 9 changes, and `effective_cache_size`, the planner's "assumption about the effective size of the disk cache that is available to a single query" [PGPlannerCfg].

## 3. Three ways to read a table

![[diagram: 05-scan-crossover | Time to read a growing share of the orders table with each scan type. The index scan falls behind first, the bitmap scan tracks the sequential scan, and the planner switches to the sequential scan between 30% and 60%.]]

A **sequential scan** reads every page of the table once and tests every row. For `status = 'refunded'` there is no index on `status`, so the plan reads all 1,274 pages (`Buffers: shared hit=1274`), tests 200,000 rows, and shows `Rows Removed by Filter: 196000`. It returns 4,000 rows. That "removed" line is the waste: 98% of the work was rejection.

An **index scan** walks the B-tree to find matching row locations and fetches each row from the table. For `order_id = 12345` it touched 4 pages. When the index holds every column the query needs, an **index-only scan** can skip the table. The second query asks only for `order_id`, for ids under 100. It returned 99 rows with `Heap Fetches: 0`. That works only for pages whose rows are all visible to every transaction, as recorded in the visibility map [PGIndexOnly].

A **bitmap scan** is the middle path. It reads the index first and builds a bitmap of matching row locations. Then it visits the table pages in physical order, once each [PGBitmap]. For `event_id = 500`, which has 150 rows scattered across 150 different pages, the plan shows `Heap Blocks: exact=150`.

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

print("-- a sequential scan: no index on status")
explain("SELECT * FROM orders WHERE status = 'refunded'")
print("-- an index scan")
explain("SELECT * FROM orders WHERE order_id = 12345")
print("-- an index-only scan")
explain("SELECT order_id FROM orders WHERE order_id < 100")
print("-- a bitmap scan")
explain("SELECT * FROM orders WHERE event_id = 500")
```

Output:

```text
-- a sequential scan: no index on status
Seq Scan on orders  (cost=0.00..3774.00 rows=4040 width=20) (actual time=0.018..14.650 rows=4000 loops=1)
  Filter: (status = 'refunded'::text)
  Rows Removed by Filter: 196000
  Buffers: shared hit=1274
Planning Time: 1.904 ms
Execution Time: 14.803 ms
-- an index scan
Index Scan using orders_pkey on orders  (cost=0.42..8.44 rows=1 width=20) (actual time=0.017..0.017 rows=1 loops=1)
  Index Cond: (order_id = 12345)
  Buffers: shared hit=4
Planning Time: 0.101 ms
Execution Time: 0.025 ms
-- an index-only scan
Index Only Scan using orders_pkey on orders  (cost=0.42..6.07 rows=94 width=4) (actual time=0.005..0.010 rows=99 loops=1)
  Index Cond: (order_id < 100)
  Heap Fetches: 0
  Buffers: shared hit=4
Planning Time: 0.224 ms
Execution Time: 0.018 ms
-- a bitmap scan
Bitmap Heap Scan on orders  (cost=5.46..433.11 rows=150 width=20) (actual time=0.083..0.195 rows=150 loops=1)
  Recheck Cond: (event_id = 500)
  Heap Blocks: exact=150
  Buffers: shared hit=150 read=2
  ->  Bitmap Index Scan on orders_event_idx  (cost=0.00..5.42 rows=150 width=0) (actual time=0.071..0.071 rows=150 loops=1)
        Index Cond: (event_id = 500)
        Buffers: shared read=2
Planning Time: 0.031 ms
Execution Time: 0.208 ms
```

The figure shows why the planner has three tools. I made `orders` return a growing share of its rows and timed each scan type, forced one at a time (section 9 prints the numbers). A plain index scan is level with the bitmap scan at first, then falls behind, because each row costs a separate page visit. The sequential scan costs the same whatever the share.

## 4. Selectivity: where rows= comes from

**Selectivity** is the fraction of rows a condition keeps. The planner multiplies it by the table's row count. It gets the fraction from `pg_stats`, a summary that `ANALYZE` builds from a random sample: the most common values with their frequencies, and a histogram of the rest [PGRowEst].

For `status = 'refunded'`, the value is on the common-value list with a frequency near 0.0202. Then $200000 \times 0.0202 = 4040$. The plan in section 3 said `rows=4040`. The truth was 4,000, an error of 1%.

For `event_id = 500`, the value is not on the list, which holds only a handful of values. The manual's rule: take the share not covered by the listed values, and split it evenly over the other distinct values [PGRowEst]. In the notation, $200000 \times (1 - \sum f) / (n_{distinct} - n_{listed})$, with $\sum f$ the total frequency of the listed values. The plan said `rows=150`, and the truth was 150. The block recomputes both from `pg_stats`:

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

def one(sql):
    return db.execute(sql).fetchone()

print("status:", one("SELECT most_common_vals, most_common_freqs FROM pg_stats WHERE tablename = 'orders' AND attname = 'status'"))
print("estimate for refunded:", one("""
    SELECT round((200000 * (most_common_freqs)[array_position(most_common_vals::text::text[], 'refunded')])::numeric, 1)
    FROM pg_stats WHERE tablename = 'orders' AND attname = 'status'""")[0])
print("event_id: n_distinct and common values:", one("SELECT n_distinct, cardinality(most_common_freqs) FROM pg_stats WHERE tablename = 'orders' AND attname = 'event_id'"))
print("estimate for event 500:", one("""
    SELECT round((200000 * (1 - (SELECT sum(f) FROM unnest(most_common_freqs) AS f))
                  / (n_distinct - cardinality(most_common_freqs)))::numeric, 2)
    FROM pg_stats WHERE tablename = 'orders' AND attname = 'event_id'""")[0])
```

Output:

```text
status: ('{paid,pending,refunded}', [0.9004667, 0.079333335, 0.0202])
estimate for refunded: 4040.0
event_id: n_distinct and common values: (1000.0, 7)
estimate for event 500: 149.78
```

The plan rounds the second figure to a whole number. The sample behind these numbers is random, so the list of common values and the frequencies change a little each time `ANALYZE` runs; section 7 measures how much.

## 5. Three ways to join

A join method decides how to find, for each row of one table, its partners in the other. Every join has an **outer** input, which the method reads from the front, and an **inner** input, which it searches for partners.

![[diagram: 05-plan-tree | The plan for refunded orders per city. Each box is a plan step with its estimated and actual row counts. Data flows up the tree. The hash join builds a table from the 1,000 events and probes it with the 4,000 refunded orders.]]

A **nested loop** takes each row of the outer input and probes the inner input for matches. It is cheap when the outer side is tiny and the inner side has an index. `WHERE o.order_id = 12345` gives one outer row and one index probe on `events`: cost 16.75, 7 pages.

A **hash join** builds an in-memory hash table from one input and probes it with the other. It needs no index and no sorted input. The second plan below builds a table of the 1,000 events (51 kB, one batch) and streams the 4,000 refunded orders past it. The cost is the two scans plus a little hashing.

A **merge join** walks two inputs that are already sorted on the join key, in step. With `ORDER BY o.order_id` on an `orders`-to-`payments` join, both primary-key indexes deliver rows in order, so the plan is two index scans and a merge with no sort step. If an input had to be sorted first, the sort would be part of the cost.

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

print("-- one order and its event")
explain("SELECT o.order_id, e.city FROM orders o JOIN events e USING (event_id) WHERE o.order_id = 12345")
print("-- refunded orders per city")
explain("""SELECT e.city, count(*), sum(o.amount_cents)
           FROM orders o JOIN events e USING (event_id)
           WHERE o.status = 'refunded' GROUP BY e.city""")
print("-- every order with its payment, in order")
explain("SELECT o.order_id, p.method FROM orders o JOIN payments p USING (order_id) ORDER BY o.order_id")
```

Output:

```text
-- one order and its event
Nested Loop  (cost=0.70..16.75 rows=1 width=10) (actual time=0.036..0.037 rows=1 loops=1)
  Buffers: shared hit=7
  ->  Index Scan using orders_pkey on orders o  (cost=0.42..8.44 rows=1 width=8) (actual time=0.027..0.028 rows=1 loops=1)
        Index Cond: (order_id = 12345)
        Buffers: shared hit=4
  ->  Index Scan using events_pkey on events e  (cost=0.28..8.29 rows=1 width=10) (actual time=0.006..0.006 rows=1 loops=1)
        Index Cond: (event_id = o.event_id)
        Buffers: shared hit=3
Planning Time: 3.224 ms
Execution Time: 0.062 ms
-- refunded orders per city
HashAggregate  (cost=3843.45..3843.55 rows=10 width=22) (actual time=17.114..17.117 rows=10 loops=1)
  Group Key: e.city
  Batches: 1  Memory Usage: 24kB
  Buffers: shared hit=1280
  ->  Hash Join  (cost=28.50..3813.15 rows=4040 width=10) (actual time=0.226..16.461 rows=4000 loops=1)
        Hash Cond: (o.event_id = e.event_id)
        Buffers: shared hit=1280
        ->  Seq Scan on orders o  (cost=0.00..3774.00 rows=4040 width=8) (actual time=0.015..15.383 rows=4000 loops=1)
              Filter: (status = 'refunded'::text)
              Rows Removed by Filter: 196000
              Buffers: shared hit=1274
        ->  Hash  (cost=16.00..16.00 rows=1000 width=10) (actual time=0.204..0.205 rows=1000 loops=1)
              Buckets: 1024  Batches: 1  Memory Usage: 51kB
              Buffers: shared hit=6
              ->  Seq Scan on events e  (cost=0.00..16.00 rows=1000 width=10) (actual time=0.008..0.103 rows=1000 loops=1)
                    Buffers: shared hit=6
Planning Time: 0.185 ms
Execution Time: 17.147 ms
-- every order with its payment, in order
Merge Join  (cost=1.35..14493.84 rows=200000 width=9) (actual time=0.019..106.237 rows=200000 loops=1)
  Merge Cond: (o.order_id = p.order_id)
  Buffers: shared hit=2181
  ->  Index Only Scan using orders_pkey on orders o  (cost=0.42..5204.42 rows=200000 width=4) (actual time=0.005..39.413 rows=200000 loops=1)
        Heap Fetches: 0
        Buffers: shared hit=550
  ->  Index Scan using payments_order_id_key on payments p  (cost=0.42..6289.42 rows=200000 width=9) (actual time=0.010..27.580 rows=200000 loops=1)
        Buffers: shared hit=1631
Planning Time: 2.016 ms
Execution Time: 137.378 ms
```

What each method needs from its inputs explains when it wins. A nested loop needs an index on the inner side, or it rescans the inner table once per outer row. A hash join needs memory for the smaller input and nothing else. A merge join needs both inputs sorted, which is free when an index delivers the order and costs a sort when not. Work grows differently too. A nested loop costs the outer rows times one probe, so it is superb at 1 row and terrible at 400,200 rows (section 7). A hash join reads each input once, so its cost grows with the sum of the two sizes. That is why large joins usually end up as hash or merge joins, and a lookup of one order as a nested loop.

The planner prints only the winner. To see the runners-up, switch the winner off. The next block turns off hash joins for the refunded-per-city query, then merge joins as well. Two things to read in the output. The merge join has to sort the 4,000 refunded orders first. And the nested loop did not run 4,000 index probes: its `Memoize` node reports hits and misses, and the 4,000 refunded orders refer to only 999 distinct events, so three probes in four were served from a cache.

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

Q = """SELECT e.city, count(*), sum(o.amount_cents)
       FROM orders o JOIN events e USING (event_id) WHERE o.status = 'refunded' GROUP BY e.city"""
db.execute("SET enable_hashjoin = off")
print("-- hash join off: the planner falls back to a merge join")
explain(Q, options="ANALYZE")
db.execute("SET enable_mergejoin = off")
print("-- hash and merge join off: a nested loop")
explain(Q, options="ANALYZE")
```

Output:

```text
-- hash join off: the planner falls back to a merge join
HashAggregate  (cost=4153.67..4153.77 rows=10 width=22) (actual time=17.426..17.428 rows=10 loops=1)
  Group Key: e.city
  Batches: 1  Memory Usage: 24kB
  ->  Merge Join  (cost=4016.27..4123.37 rows=4040 width=10) (actual time=16.138..16.954 rows=4000 loops=1)
        Merge Cond: (e.event_id = o.event_id)
        ->  Index Scan using events_pkey on events e  (cost=0.28..44.27 rows=1000 width=10) (actual time=0.010..0.151 rows=1000 loops=1)
        ->  Sort  (cost=4016.00..4026.10 rows=4040 width=8) (actual time=16.116..16.325 rows=4000 loops=1)
              Sort Key: o.event_id
              Sort Method: quicksort  Memory: 222kB
              ->  Seq Scan on orders o  (cost=0.00..3774.00 rows=4040 width=8) (actual time=0.016..15.284 rows=4000 loops=1)
                    Filter: (status = 'refunded'::text)
                    Rows Removed by Filter: 196000
Planning Time: 2.918 ms
Execution Time: 17.513 ms
-- hash and merge join off: a nested loop
HashAggregate  (cost=4203.67..4203.77 rows=10 width=22) (actual time=17.333..17.335 rows=10 loops=1)
  Group Key: e.city
  Batches: 1  Memory Usage: 24kB
  ->  Nested Loop  (cost=0.29..4173.37 rows=4040 width=10) (actual time=0.023..15.747 rows=4000 loops=1)
        ->  Seq Scan on orders o  (cost=0.00..3774.00 rows=4040 width=8) (actual time=0.013..12.963 rows=4000 loops=1)
              Filter: (status = 'refunded'::text)
              Rows Removed by Filter: 196000
        ->  Memoize  (cost=0.29..0.31 rows=1 width=10) (actual time=0.000..0.000 rows=1 loops=4000)
              Cache Key: o.event_id
              Cache Mode: logical
              Hits: 3001  Misses: 999  Evictions: 0  Overflows: 0  Memory Usage: 110kB
              ->  Index Scan using events_pkey on events e  (cost=0.28..0.30 rows=1 width=10) (actual time=0.001..0.001 rows=1 loops=999)
                    Index Cond: (event_id = o.event_id)
Planning Time: 0.125 ms
Execution Time: 17.419 ms
```

## 6. Sorting, and the top of a sorted list

Sorting is the other big cost in a plan, and it has its own memory limit. `work_mem` is the "base maximum amount of memory to be used by a query operation (such as a sort or hash table) before writing to temporary disk files", 4 MB by default [PGMemCfg]. The `Sort` node says which method it used and whether it was in memory or on disk [PGExplain]. The block runs four queries.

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

print("-- the ten biggest orders: the sort only ever holds ten rows")
explain("SELECT * FROM orders ORDER BY amount_cents DESC LIMIT 10")
print("-- every order by amount, work_mem 4MB (the default)")
explain("SELECT * FROM orders ORDER BY amount_cents")
db.execute("SET work_mem = '64MB'")
print("-- the same with work_mem 64MB")
explain("SELECT * FROM orders ORDER BY amount_cents")
db.execute("RESET work_mem")
print("-- ordered by the primary key: the index delivers the order, so there is no Sort")
explain("SELECT * FROM orders ORDER BY order_id LIMIT 10")
db.execute("CREATE INDEX orders_amount_idx ON orders (amount_cents DESC)")
print("-- the ten biggest orders again, with an index on amount_cents DESC")
explain("SELECT * FROM orders ORDER BY amount_cents DESC LIMIT 10")
db.execute("DROP INDEX orders_amount_idx")
```

Output:

```text
-- the ten biggest orders: the sort only ever holds ten rows
Limit  (cost=7595.93..7595.95 rows=10 width=20) (actual time=30.192..30.194 rows=10 loops=1)
  Buffers: shared hit=1277
  ->  Sort  (cost=7595.93..8095.93 rows=200000 width=20) (actual time=30.191..30.192 rows=10 loops=1)
        Sort Key: amount_cents DESC
        Sort Method: top-N heapsort  Memory: 26kB
        Buffers: shared hit=1277
        ->  Seq Scan on orders  (cost=0.00..3274.00 rows=200000 width=20) (actual time=0.010..13.867 rows=200000 loops=1)
              Buffers: shared hit=1274
Planning Time: 1.891 ms
Execution Time: 30.210 ms
-- every order by amount, work_mem 4MB (the default)
Sort  (cost=24985.64..25485.64 rows=200000 width=20) (actual time=54.869..101.415 rows=200000 loops=1)
  Sort Key: amount_cents
  Sort Method: external merge  Disk: 5952kB
  Buffers: shared hit=1274, temp read=744 written=747
  ->  Seq Scan on orders  (cost=0.00..3274.00 rows=200000 width=20) (actual time=0.006..9.672 rows=200000 loops=1)
        Buffers: shared hit=1274
Planning Time: 0.085 ms
Execution Time: 138.179 ms
-- the same with work_mem 64MB
Sort  (cost=20883.64..21383.64 rows=200000 width=20) (actual time=38.186..131.982 rows=200000 loops=1)
  Sort Key: amount_cents
  Sort Method: quicksort  Memory: 15520kB
  Buffers: shared hit=1274
  ->  Seq Scan on orders  (cost=0.00..3274.00 rows=200000 width=20) (actual time=0.007..9.744 rows=200000 loops=1)
        Buffers: shared hit=1274
Planning Time: 0.053 ms
Execution Time: 138.896 ms
-- ordered by the primary key: the index delivers the order, so there is no Sort
Limit  (cost=0.42..0.74 rows=10 width=20) (actual time=0.032..0.034 rows=10 loops=1)
  Buffers: shared hit=4
  ->  Index Scan using orders_pkey on orders  (cost=0.42..6481.42 rows=200000 width=20) (actual time=0.031..0.032 rows=10 loops=1)
        Buffers: shared hit=4
Planning Time: 0.063 ms
Execution Time: 0.042 ms
-- the ten biggest orders again, with an index on amount_cents DESC
Limit  (cost=0.29..0.74 rows=10 width=20) (actual time=0.027..0.035 rows=10 loops=1)
  Buffers: shared hit=10 read=2
  ->  Index Scan using orders_amount_idx on orders  (cost=0.29..8872.27 rows=200000 width=20) (actual time=0.026..0.034 rows=10 loops=1)
        Buffers: shared hit=10 read=2
Planning Time: 1.250 ms
Execution Time: 0.047 ms
```

![[diagram: 05-sort-memory | The same ORDER BY at three memory settings. A top-10 query keeps ten rows and uses 26 kB. A full sort at the default 4 MB limit spills 5,952 kB to disk. At 64 MB the whole sort fits in 15,520 kB of memory.]]

With `LIMIT 10`, the node says `top-N heapsort` and `Memory: 26kB`: it keeps only the ten best rows seen so far, so the sort needs almost no memory however large the table is. It still read all 1,274 pages, because no index could hand it the biggest values first. A sort of every order does not fit in 4 MB, so it reports `external merge` and `Disk: 5952kB`, and the `Buffers` line shows temporary reads and writes (`temp read`, `written`). At 64 MB it is `quicksort` in `Memory: 15520kB`, and the cost estimate fell from 24,985 to 20,883, so the planner knows about the spill. The two times were close in my runs, probably because the operating system kept the spilled files in memory; I did not test a loaded disk.

The last two plans show the best fix, which is to avoid the sort. `ORDER BY order_id LIMIT 10` on the primary key reads 4 pages, because the B-tree already holds the keys in order and the scan stops after ten rows. The manual says the planner takes the `LIMIT` into account when it plans [PGLimit]; the `Limit` node's cost, 0.74, is a small fraction of the index scan's estimated 6,481, which assumes the scan runs to the end. An index on `amount_cents DESC` does the same for the top-ten query. Lecture 2, section 5, counted what such an index costs on every write.

## 7. When the estimate is wrong

Most plans that are slower than they should be share one cause: an estimated row count far from the actual count at some node low in the tree. Four causes cover most cases.

**Correlated columns.** The planner assumes that conditions on different columns are independent, so it multiplies their selectivities. In `orders`, `region` is derived from `event_id`: event 500 is always region `r0`. The planner does not know that.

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

Q = "SELECT * FROM orders WHERE event_id = 500 AND region = 'r0'"
print("-- independence assumed")
explain(Q, options="ANALYZE")
db.execute("CREATE STATISTICS orders_event_region (dependencies) ON event_id, region FROM orders")
db.execute("ANALYZE orders")
print("-- after CREATE STATISTICS ... (dependencies) and ANALYZE")
explain(Q, options="ANALYZE")
```

Output:

```text
-- independence assumed
Bitmap Heap Scan on orders  (cost=5.42..433.45 rows=12 width=20) (actual time=0.038..0.582 rows=150 loops=1)
  Recheck Cond: (event_id = 500)
  Filter: (region = 'r0'::text)
  Heap Blocks: exact=150
  ->  Bitmap Index Scan on orders_event_idx  (cost=0.00..5.42 rows=150 width=0) (actual time=0.018..0.018 rows=150 loops=1)
        Index Cond: (event_id = 500)
Planning Time: 1.884 ms
Execution Time: 0.615 ms
-- after CREATE STATISTICS ... (dependencies) and ANALYZE
Bitmap Heap Scan on orders  (cost=5.45..430.96 rows=149 width=20) (actual time=0.032..0.148 rows=150 loops=1)
  Recheck Cond: (event_id = 500)
  Filter: (region = 'r0'::text)
  Heap Blocks: exact=150
  ->  Bitmap Index Scan on orders_event_idx  (cost=0.00..5.41 rows=149 width=0) (actual time=0.015..0.015 rows=150 loops=1)
        Index Cond: (event_id = 500)
Planning Time: 0.112 ms
Execution Time: 0.167 ms
```

The first plan says `rows=12` and finds 150. The first condition keeps about 150 rows, the planner multiplies by the share of region `r0`, about 8%, and expects about 12. The manual names this as a common cause of bad plans and describes the cure, extended statistics [PGStats]. After `CREATE STATISTICS` and `ANALYZE` the estimate is 149. The manual lists three statistics kinds, `ndistinct`, `dependencies` and `mcv` [PGCreateStats]. I tested one, `dependencies`, on one pair of columns. The manual also limits it: functional-dependency statistics are applied only to equality conditions against constants and `IN` lists, not to ranges or `LIKE`, and they assume the conditions are compatible. For `event_id = 500 AND region = 'r1'`, which can never match, the statistics "do not provide enough information to conclude that" [PGStats].

![[diagram: 05-estimate-ratio | Actual rows divided by estimated rows, on a log scale, for six estimates from this lecture. Three are close to 1, one of them after the repair. Three are far off: correlated columns, about 12 times too low, a generic plan, 250 times too low, and stale statistics, about 2,000 times too low.]]

**Stale statistics.** Statistics describe the table at the last `ANALYZE`. A table can change faster than that. I built `hold_log`, 200,000 rows with 200 per event, turned off autovacuum for it so that nothing refreshed it, and ran a join for event 7. Then I inserted 400,000 more rows, all for event 7, and ran the join again, and a third time after `ANALYZE`.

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

db.execute("""
CREATE TABLE hold_log AS
SELECT i AS log_id, 1 + i % 1000 AS event_id,
       1 + (i::bigint * 7919) % 200000 AS order_id
FROM generate_series(1, 200000) AS i;
CREATE INDEX ON hold_log (event_id);
ALTER TABLE hold_log SET (autovacuum_enabled = false);
""")
db.execute("ANALYZE hold_log")
Q = """SELECT count(*), sum(o.amount_cents)
       FROM hold_log h JOIN orders o ON o.order_id = h.order_id WHERE h.event_id = 7"""
print("-- before the bulk insert")
explain(Q, options="ANALYZE")
db.execute("INSERT INTO hold_log SELECT 200000 + i, 7, 1 + (i::bigint * 7919) % 200000 FROM generate_series(1, 400000) AS i")
print("-- after inserting 400,000 rows for event 7, statistics not refreshed")
explain(Q, options="ANALYZE")
db.execute("ANALYZE hold_log")
print("-- after ANALYZE")
explain(Q, options="ANALYZE")
```

Output:

```text
-- before the bulk insert
Aggregate  (cost=2019.23..2019.24 rows=1 width=16) (actual time=1.741..1.742 rows=1 loops=1)
  ->  Nested Loop  (cost=6.26..2018.23 rows=199 width=4) (actual time=0.079..1.720 rows=200 loops=1)
        ->  Bitmap Heap Scan on hold_log h  (cost=5.84..515.17 rows=199 width=8) (actual time=0.046..0.214 rows=200 loops=1)
              Recheck Cond: (event_id = 7)
              Heap Blocks: exact=200
              ->  Bitmap Index Scan on hold_log_event_id_idx  (cost=0.00..5.79 rows=199 width=0) (actual time=0.033..0.033 rows=200 loops=1)
                    Index Cond: (event_id = 7)
        ->  Index Scan using orders_pkey on orders o  (cost=0.42..7.55 rows=1 width=8) (actual time=0.007..0.007 rows=1 loops=200)
              Index Cond: (order_id = h.order_id)
Planning Time: 1.954 ms
Execution Time: 1.774 ms
-- after inserting 400,000 rows for event 7, statistics not refreshed
Aggregate  (cost=5259.79..5259.80 rows=1 width=16) (actual time=2333.809..2333.810 rows=1 loops=1)
  ->  Nested Loop  (cost=9.45..5258.79 rows=199 width=4) (actual time=7.885..2282.703 rows=400200 loops=1)
        ->  Bitmap Heap Scan on hold_log h  (cost=9.03..1526.92 rows=594 width=8) (actual time=7.857..70.860 rows=400200 loops=1)
              Recheck Cond: (event_id = 7)
              Heap Blocks: exact=2363
              ->  Bitmap Index Scan on hold_log_event_id_idx  (cost=0.00..8.88 rows=594 width=0) (actual time=7.606..7.606 rows=400200 loops=1)
                    Index Cond: (event_id = 7)
        ->  Index Scan using orders_pkey on orders o  (cost=0.42..6.28 rows=1 width=8) (actual time=0.005..0.005 rows=1 loops=400200)
              Index Cond: (order_id = h.order_id)
Planning Time: 0.185 ms
Execution Time: 2333.906 ms
-- after ANALYZE
Aggregate  (cost=24325.77..24325.78 rows=1 width=16) (actual time=938.443..938.447 rows=1 loops=1)
  ->  Hash Join  (cost=6556.00..22311.89 rows=402776 width=4) (actual time=152.783..894.654 rows=400200 loops=1)
        Hash Cond: (h.order_id = o.order_id)
        ->  Seq Scan on hold_log h  (cost=0.00..10750.00 rows=404520 width=8) (actual time=0.016..188.015 rows=400200 loops=1)
              Filter: (event_id = 7)
              Rows Removed by Filter: 199800
        ->  Hash  (cost=3274.00..3274.00 rows=200000 width=8) (actual time=152.250..152.252 rows=200000 loops=1)
              Buckets: 262144  Batches: 2  Memory Usage: 5966kB
              ->  Seq Scan on orders o  (cost=0.00..3274.00 rows=200000 width=8) (actual time=0.013..32.173 rows=200000 loops=1)
Planning Time: 3.033 ms
Execution Time: 939.167 ms
```

![[diagram: 05-stale-stats | The same join at three moments. Before the bulk insert, a nested loop expects 199 rows and gets 200. After 400,000 new rows for event 7, the old statistics still say 199 and the nested loop runs 400,200 index probes. After ANALYZE, a hash join handles 400,200 rows in far less time.]]

Before the insert: a nested loop, estimate 199, actual 200, under 2 ms. After the insert: the planner knew the table had grown, so it estimated 594 rows for the scan, but not that all the new rows were for event 7, so the join estimate stayed at 199. The actual count was 400,200. It kept the nested loop, which now ran 400,200 index probes and took over two seconds on this run (a faster run of the same plan took 0.9 seconds). After `ANALYZE`: a hash join, an estimate of 402,776 against the actual 400,200, and about 0.9 seconds. The stale statistics cost a factor of 2.5 here, and the difference between the runs is itself a lesson: the same plan took 2.3 seconds in this run and 0.9 seconds in an earlier run of mine, about the size of the effect, so the row counts, not the milliseconds, are the evidence.

Autovacuum would have fixed this on its own. It issues an `ANALYZE` when the rows changed since the last one exceed a threshold: a base amount (50 by default) plus a scale factor (0.1 by default) times the number of rows [PGVacuum] [PGAutovacuumCfg]. For this table that is about 20,000 rows, and I inserted 400,000. The danger window is between the load and the next autovacuum pass. It is open indefinitely on a table that autovacuum never analyzes, such as a partitioned parent table; lecture 7, section 11, shows that case [PGVacuum].

**A sample that missed.** `ANALYZE` reads a random sample, and in the manual's words the statistics "will change slightly each time ANALYZE is run, even if the actual table contents did not change", and "in rare situations, this non-determinism will cause the planner's choices of query plans to change after ANALYZE is run" [PGAnalyze]. The block runs `ANALYZE` eight times in a row on unchanged data and prints the two estimates.

```python
import re, psycopg

PORT = 5432          # change to your server's port
cur = psycopg.connect(host="127.0.0.1", port=PORT, user="postgres", autocommit=True).cursor()

REFUNDED = "SELECT * FROM orders WHERE status = 'refunded'"
EVENT_500 = "SELECT * FROM orders WHERE event_id = 500"

def estimate(sql):
    cur.execute("EXPLAIN " + sql)
    return int(re.search(r"rows=(\d+)", cur.fetchone()[0]).group(1))

print("run  refunded  event 500   (true: 4000 and 150)")
for run in range(1, 9):
    cur.execute("ANALYZE orders")
    print(f"{run:3d}  {estimate(REFUNDED):8d}  {estimate(EVENT_500):9d}")
```

Output:

```text
run  refunded  event 500   (true: 4000 and 150)
  1      4020        150
  2      4187        149
  3      3740        150
  4      3887        149
  5      3967        233
  6      4133        149
  7      4173        150
  8      4013        149
```

The refunded estimate moved by up to about 7% below and 5% above the truth of 4,000. The event 500 estimate was 149 or 150 in seven runs, and 233 in one. In a second batch of eight runs of mine the refunded estimate stayed between 4% below and 5% above, and the event 500 estimate was 149 or 150 every time, so the outlier is rare and your table may not show one. It is still the lesson: a plan that depends on a boundary can flip between `ANALYZE` runs for no reason you can see in the data. The cure for a value the sample missed is a larger sample: the statistics target, 100 entries by default, can be raised per column [PGStats]. I did not run that experiment.

**A plan made without the value.** A prepared statement with parameters can run with a **custom plan**, made for the values of that call, or a **generic plan**, made once for any value. By default the server uses custom plans for the first five executions, then compares a generic plan's cost to the average custom cost and keeps the generic plan unless it looks much worse [PGPrepare]. A generic plan cannot see the value, so it estimates with the average.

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

db.execute("PREPARE by_event(int) AS SELECT sum(amount_cents) FROM orders WHERE event_id = $1")
print("-- custom plan, made for the value 1")
explain("EXECUTE by_event(1)", options="ANALYZE")
db.execute("SET plan_cache_mode = force_generic_plan")
print("-- generic plan, made without knowing the value")
explain("EXECUTE by_event(1)", options="ANALYZE")
```

Output:

```text
-- custom plan, made for the value 1
Aggregate  (cost=2586.53..2586.54 rows=1 width=8) (actual time=12.442..12.443 rows=1 loops=1)
  ->  Bitmap Heap Scan on orders  (cost=560.72..2461.22 rows=50120 width=4) (actual time=2.268..9.730 rows=50000 loops=1)
        Recheck Cond: (event_id = 1)
        Heap Blocks: exact=1274
        ->  Bitmap Index Scan on orders_event_idx  (cost=0.00..548.19 rows=50120 width=0) (actual time=2.160..2.161 rows=50000 loops=1)
              Index Cond: (event_id = 1)
Planning Time: 1.855 ms
Execution Time: 12.568 ms
-- generic plan, made without knowing the value
Aggregate  (cost=539.64..539.65 rows=1 width=8) (actual time=7.619..7.620 rows=1 loops=1)
  ->  Bitmap Heap Scan on orders  (cost=5.84..539.14 rows=200 width=4) (actual time=1.258..5.142 rows=50000 loops=1)
        Recheck Cond: (event_id = $1)
        Heap Blocks: exact=1274
        ->  Bitmap Index Scan on orders_event_idx  (cost=0.00..5.79 rows=200 width=0) (actual time=1.113..1.113 rows=50000 loops=1)
              Index Cond: (event_id = $1)
Planning Time: 0.098 ms
Execution Time: 7.694 ms
```

The custom plan estimated about 50,000 rows for the hot event 1. The generic plan estimated 200 for the same call, 250 times too low, and the actual count was 50,000 both times. Here the two plans had the same shape, a bitmap scan, and similar times. I did not construct a case where the generic plan loses badly. The manual says that forcing a plan type is "primarily useful if the generic plan's cost estimate is badly off", so a generic plan is worth suspecting when a query is fast when you type it in a console and slow through an application that prepares its statements. That is an inference from the manual, not something I measured.

## 8. Pages, not rows

Why does the bitmap scan stop paying? Count rows per page. This table holds about 157 rows per page, so a filter that keeps 1 row in 157 keeps about one row on each page. The next block asks for a range of 11 events, 0.8% of the table, and then compares two forced index scans.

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

print("-- 11 events, 0.8% of the rows")
explain("SELECT * FROM orders WHERE event_id BETWEEN 10 AND 20")
for r in db.execute("SELECT attname, round(correlation::numeric, 3) FROM pg_stats WHERE tablename = 'orders' AND attname IN ('order_id', 'event_id') ORDER BY 1"):
    print("correlation", r[0], r[1])
db.execute("SET enable_seqscan = off")
db.execute("SET enable_bitmapscan = off")
print("-- index scan, ids in physical order")
explain("SELECT sum(amount_cents) FROM orders WHERE order_id BETWEEN 1 AND 20000")
print("-- index scan, events scattered over the table")
explain("SELECT sum(amount_cents) FROM orders WHERE event_id BETWEEN 2 AND 21")
```

Output:

```text
-- 11 events, 0.8% of the rows
Bitmap Heap Scan on orders  (cost=23.60..1383.96 rows=1493 width=20) (actual time=0.306..3.441 rows=1652 loops=1)
  Recheck Cond: ((event_id >= 10) AND (event_id <= 20))
  Heap Blocks: exact=1065
  Buffers: shared hit=1066 read=2
  ->  Bitmap Index Scan on orders_event_idx  (cost=0.00..23.23 rows=1493 width=0) (actual time=0.217..0.217 rows=1652 loops=1)
        Index Cond: ((event_id >= 10) AND (event_id <= 20))
        Buffers: shared hit=1 read=2
Planning Time: 1.973 ms
Execution Time: 3.524 ms
correlation event_id 0.061
correlation order_id 1.000
-- index scan, ids in physical order
Aggregate  (cost=798.01..798.02 rows=1 width=8) (actual time=3.326..3.326 rows=1 loops=1)
  Buffers: shared hit=185
  ->  Index Scan using orders_pkey on orders  (cost=0.42..748.28 rows=19893 width=4) (actual time=0.011..2.197 rows=20000 loops=1)
        Index Cond: ((order_id >= 1) AND (order_id <= 20000))
        Buffers: shared hit=185
Planning Time: 0.091 ms
Execution Time: 3.341 ms
-- index scan, events scattered over the table
Aggregate  (cost=5150.25..5150.26 rows=1 width=8) (actual time=2.940..2.940 rows=1 loops=1)
  Buffers: shared hit=3007
  ->  Index Scan using orders_event_idx on orders  (cost=0.29..5143.52 rows=2692 width=4) (actual time=0.013..2.714 rows=3003 loops=1)
        Index Cond: ((event_id >= 2) AND (event_id <= 21))
        Buffers: shared hit=3007
Planning Time: 0.085 ms
Execution Time: 2.956 ms
```

The range covers 1,652 rows. The planner estimated it from the histogram: `pg_stats` splits the values that are not on the common list into buckets that each hold the same number of rows, and the planner counts the buckets the range covers completely and adds a linear fraction of the buckets it covers partly [PGRowEst]. The printed plan estimated 1,493; a second run of mine estimated 1,765, because the histogram also comes from the random sample. The plan reports `Heap Blocks: exact=1065`. Those 1,652 rows sit on 1,065 of the 1,274 pages, which is 84% of the table. Matching rows are spread through the table, so even a very selective filter can touch most pages. The bitmap scan only saves the pages it skips, and here that is 16%.

Physical order matters as well. The first index scan returns 20,000 rows and touched 185 pages. The second returns 3,003 rows and touched 3,007 pages, about one page per row. The reason is **correlation**, a number from -1 to 1 in `pg_stats` that says how well the order of a column's values matches the physical order of the rows. `order_id` has correlation 1.000, so rows with neighboring ids sit on the same page and one page serves about 157 rows. `event_id` has about 0.06, so index neighbors are scattered across the table and each row costs a page. The manual says the planner estimates an index scan as cheaper when the correlation is near -1 or +1, "due to reduction of random access to the disk" [PGStatsView]. Pages, not rows, are what the cost formula charges for.

## 9. Seeing the alternatives, and the cost constants

The manual calls the `enable_*` settings "a crude method of influencing the query plans", suitable as a temporary measure while you look for the real cause: adjust the cost constants, run `ANALYZE`, or add statistics [PGPlannerCfg]. They do not remove a method. They add a large penalty to it. The sweep below forces each scan type for eight shares of the table and prints the planner's own choice next to them. The same script prints the three join methods for the refunded-per-city query, with estimated cost from `EXPLAIN` and the median of nine runs. `prepare_threshold=None` matters: with its default settings, psycopg 3 (version 3.3.9 in my run) turns a query that you repeat into a server-side prepared statement, and a prepared statement keeps its plan, so the `SET` lines silently stop having an effect. My first sweep timed the same plan for every column.

```python
import re, statistics, time, psycopg

PORT = 5432          # change to your server's port
conn = psycopg.connect(host="127.0.0.1", port=PORT, user="postgres",
                       autocommit=True, prepare_threshold=None)
cur = conn.cursor()
cur.execute("SET max_parallel_workers_per_gather = 0")
cur.execute("SET jit = off")

def median_ms(sql, runs=9):
    """Median wall time of a query run `runs` times (warm cache, client included)."""
    ts = []
    for _ in range(runs):
        t0 = time.perf_counter()
        cur.execute(sql)
        cur.fetchall()
        ts.append((time.perf_counter() - t0) * 1000)
    return statistics.median(ts)

def top_node(sql):
    cur.execute("EXPLAIN " + sql)
    lines = [r[0] for r in cur.fetchall()]
    return next(l for l in lines if "Scan" in l).split("(")[0].replace("->", "").strip()

FORCE = {                                   # settings that discourage the other scan types
    "seq":    "SET enable_indexscan = off; SET enable_bitmapscan = off",
    "index":  "SET enable_seqscan = off; SET enable_bitmapscan = off",
    "bitmap": "SET enable_seqscan = off; SET enable_indexscan = off",
}
RESET = "RESET enable_seqscan; RESET enable_indexscan; RESET enable_bitmapscan"

print("events  rows    share  planner picks            planner  seq   index  bitmap   (ms)")
for hi in (2, 11, 51, 101, 201, 401, 801, 1000):
    q = f"SELECT sum(amount_cents) FROM orders WHERE event_id BETWEEN 2 AND {hi}"
    cur.execute(q.replace("sum(amount_cents)", "count(*)"))
    n = cur.fetchone()[0]
    row = [median_ms(q)]
    for name in ("seq", "index", "bitmap"):
        cur.execute(FORCE[name]); row.append(median_ms(q)); cur.execute(RESET)
    print(f"{hi - 1:6d} {n:7d} {100 * n / 200000:5.1f}%  {top_node(q):22s} "
          + "  ".join(f"{x:6.2f}" for x in row))

JOIN = ("SELECT e.city, count(*), sum(o.amount_cents) FROM orders o "
        "JOIN events e USING (event_id) WHERE o.status = 'refunded' GROUP BY e.city")
SETTINGS = {"hash join (planner's choice)": "",
            "merge join": "SET enable_hashjoin = off",
            "nested loop": "SET enable_hashjoin = off; SET enable_mergejoin = off"}
print()
for name, s in SETTINGS.items():
    if s: cur.execute(s)
    cur.execute("EXPLAIN " + JOIN)
    cost = re.search(r"cost=[\d.]+\.\.([\d.]+)", cur.fetchone()[0]).group(1)
    print(f"{name:30s} estimated cost {cost:>8s}   median {median_ms(JOIN):6.2f} ms")
    cur.execute("RESET enable_hashjoin; RESET enable_mergejoin")
```

Output:

```text
events  rows    share  planner picks            planner  seq   index  bitmap   (ms)
     1     150   0.1%  Bitmap Heap Scan on orders   0.29   10.66    0.18    0.21
    10    1502   0.8%  Bitmap Heap Scan on orders   0.91    9.75    0.71    0.82
    50    7507   3.8%  Bitmap Heap Scan on orders   2.43   10.29    3.34    2.57
   100   15014   7.5%  Bitmap Heap Scan on orders   4.16   10.29    6.34    4.07
   200   30029  15.0%  Bitmap Heap Scan on orders   6.17   11.00   12.92    6.77
   400   60058  30.0%  Bitmap Heap Scan on orders   9.08   13.57   29.05    8.24
   800  120120  60.1%  Seq Scan on orders      14.78   14.71   57.72   13.55
   999  150000  75.0%  Seq Scan on orders      15.06   14.90  124.14   15.67

hash join (planner's choice)   estimated cost  3843.28   median  13.23 ms
merge join                     estimated cost  4151.35   median  15.05 ms
nested loop                    estimated cost  4202.96   median  19.36 ms
```

Three things stand out. The plain index scan is level with the bitmap scan up to about 1% of the table, and at 3.8% it already trails it. The sequential scan is almost flat, about 10 to 15 ms, because it always reads the same 1,274 pages. And from 3.8% upward the planner's pick was within about 10% of the best column in every row (below 1% the times are fractions of a millisecond); at 60% the bitmap scan (13.6 ms) and the sequential scan (14.7 ms) are close, and the noise on my machine is of the same order. The index scan took 58 ms at 60% and 124 ms at 75%. The planner switches from bitmap to sequential between 30% and 60%. The join comparison's cost order is hash, merge, nested loop, which the estimates rank 3,843, 4,151 and 4,203. The time order was not stable: in this run the hash and merge joins were within about 15%. The estimated costs differ by 9% from best to worst, less than the timing noise. The planner ranks plans; it does not predict milliseconds.

The scan switch point depends on a constant. `random_page_cost` defaults to 4.0, although random access to durable storage "is normally much more expensive than four times sequential access", because most random reads are assumed to be cached. If the data is completely cached, "decreasing random_page_cost might be appropriate" [PGPlannerCfg]. My table is the fully cached case. The next block asks the planner for the plan at three result sizes with the default constant and with 1.1. The value 1.1 is my choice, a common setting for fast storage, and not a figure from the manual.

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

Q = "SELECT sum(amount_cents) FROM orders WHERE event_id BETWEEN 2 AND {hi}"
print("events  random_page_cost  top scan node")
for hi in (51, 401, 801):
    for rpc in ("4", "1.1"):
        db.execute(f"SET random_page_cost = {rpc}")
        lines = [l for (l,) in db.execute("EXPLAIN " + Q.format(hi=hi))]
        node = next(l for l in lines if "Scan" in l).split("(")[0].replace("->", "").strip()
        print(f"{hi - 1:6d}  {rpc:>16}  {node}")
```

Output:

```text
events  random_page_cost  top scan node
    50                 4  Bitmap Heap Scan on orders
    50               1.1  Bitmap Heap Scan on orders
   400                 4  Bitmap Heap Scan on orders
   400               1.1  Index Scan using orders_event_idx on orders
   800                 4  Seq Scan on orders
   800               1.1  Index Scan using orders_event_idx on orders
```

At 4.0 the planner moves from a bitmap scan to a sequential scan between 400 and 800 events. At 1.1 it keeps using the index for both of the larger ranges, and it picks a plain index scan, not a bitmap scan, at 400 events. Whether that is right depends on your storage: I did not time the two choices on slow storage, so I cannot say which one is faster there.

To see which settings differ from the defaults in a plan you are about to share, `EXPLAIN (SETTINGS)` prints them [PGExplainRef]. In the block, bitmap scans are off for the session, and the plan names that along with the two per-database settings from section 1:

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

db.execute("SET enable_bitmapscan = off")
for (line,) in db.execute("EXPLAIN (SETTINGS) SELECT * FROM orders WHERE event_id = 500"):
    print(line)
```

Output:

```text
Index Scan using orders_event_idx on orders  (cost=0.29..568.85 rows=149 width=20)
  Index Cond: (event_id = 500)
Settings: max_parallel_workers_per_gather = '0', jit = 'off', enable_bitmapscan = 'off'
```

## 10. A hash join and its memory

A hash join builds its table in memory, up to `work_mem` multiplied by `hash_mem_multiplier`, which defaults to 2.0 [PGMemCfg]. If the table does not fit, the join splits both inputs into **batches** and spills all but one batch to temporary files. The block joins `orders` to `payments` (200,000 rows each) at four settings of `work_mem` and prints the batches, the memory, the estimated cost and the time.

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

import re
Q = "SELECT o.order_id, p.method FROM orders o JOIN payments p USING (order_id)"
print("work_mem  Batches  Memory Usage   estimated cost   execution")
for wm in ("64kB", "1MB", "4MB", "16MB"):
    db.execute(f"SET work_mem = '{wm}'")
    plan = "\n".join(l for (l,) in db.execute("EXPLAIN (ANALYZE) " + Q))
    b = re.search(r"Batches: (\d+)  Memory Usage: (\d+)kB", plan)
    cost = re.search(r"cost=[\d.]+\.\.([\d.]+)", plan).group(1)
    ms = re.search(r"Execution Time: ([\d.]+) ms", plan).group(1)
    print(f"{wm:>8}  {b.group(1):>7}  {b.group(2) + ' kB':>12}   {cost:>14}   {ms:>7} ms")
```

Output:

```text
work_mem  Batches  Memory Usage   estimated cost   execution
    64kB      128         89 kB         12899.01   5345.590 ms
     1MB        8       1393 kB         12899.01   539.516 ms
     4MB        2       5574 kB         12899.01   249.332 ms
    16MB        1      10642 kB          9381.01   171.773 ms
```

![[diagram: 05-hash-batches | The same hash join at four work_mem settings. The execution time falls as the number of spill batches falls, from 128 batches at 64 kB down to one batch at 16 MB.]]

The first row tells the story: 128 batches in 89 kB of memory. The estimated cost was the same, 12,899.01, at the first three settings, although the batch count differed by a factor of 64. The planner knew about the spill at 4 MB: with one batch at 16 MB the estimate dropped to 9,381. My reading is that the estimate charges for spilling but not for how many batches there are; the manual does not say so. The real time grew from 172 ms at 16 MB to 5,346 ms at 64 kB in this run, about 30 times, and the machine's noise was large, so take the direction, not the factor. A `Batches` value above 1 on a join you care about is a reason to look at memory. The manual warns that a complex query may run several such operations at once, and several sessions may run concurrently, so the total memory can be "many times the value of work_mem" [PGMemCfg].

## 11. Parallel plans

Parallel query adds a `Gather` or `Gather Merge` node: everything below it runs in several processes, and the node collects their rows [PGParallel]. I turned it off in section 1 to keep plans readable. The next block turns it back on to the server default of 2 workers per `Gather` and runs a grouped count over the whole table, then runs it with parallel query off.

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

Q = "SELECT status, count(*), sum(amount_cents) FROM orders GROUP BY status"
db.execute("SET max_parallel_workers_per_gather = 2")      # the server default; section 1 set it to 0 for this database
print("-- parallel query allowed")
explain(Q)
db.execute("SET max_parallel_workers_per_gather = 0")
print("-- parallel query off")
explain(Q)
```

Output:

```text
-- parallel query allowed
Finalize GroupAggregate  (cost=4332.89..4333.28 rows=3 width=21) (actual time=52.651..59.479 rows=3 loops=1)
  Group Key: status
  Buffers: shared hit=1282
  ->  Gather Merge  (cost=4332.89..4333.23 rows=3 width=21) (actual time=52.639..59.466 rows=3 loops=1)
        Workers Planned: 1
        Workers Launched: 1
        Buffers: shared hit=1282
        ->  Sort  (cost=3332.88..3332.88 rows=3 width=21) (actual time=19.760..19.761 rows=2 loops=2)
              Sort Key: status
              Sort Method: quicksort  Memory: 25kB
              Buffers: shared hit=1282
              Worker 0:  Sort Method: quicksort  Memory: 25kB
              ->  Partial HashAggregate  (cost=3332.82..3332.85 rows=3 width=21) (actual time=19.718..19.719 rows=2 loops=2)
                    Group Key: status
                    Batches: 1  Memory Usage: 24kB
                    Buffers: shared hit=1274
                    Worker 0:  Batches: 1  Memory Usage: 24kB
                    ->  Parallel Seq Scan on orders  (cost=0.00..2450.47 rows=117647 width=9) (actual time=0.004..5.365 rows=100000 loops=2)
                          Buffers: shared hit=1274
Planning Time: 1.969 ms
Execution Time: 59.620 ms
-- parallel query off
HashAggregate  (cost=4774.00..4774.03 rows=3 width=21) (actual time=48.741..48.742 rows=3 loops=1)
  Group Key: status
  Batches: 1  Memory Usage: 24kB
  Buffers: shared hit=1274
  ->  Seq Scan on orders  (cost=0.00..3274.00 rows=200000 width=9) (actual time=0.009..10.574 rows=200000 loops=1)
        Buffers: shared hit=1274
Planning Time: 0.072 ms
Execution Time: 48.795 ms
```

Read the plan from the bottom. A `Parallel Seq Scan` divides the table's blocks among the processes, and each one aggregates its share (`Partial HashAggregate`). `Gather Merge` combines the partial results, and a `Finalize` node completes the aggregate. Two details matter. First, the plan says `Workers Planned: 1`, not 2. The table is about 10 MB (1,274 pages of 8 kB), just over `min_parallel_table_scan_size`, the "minimum amount of table data that must be scanned in order for a parallel scan to be considered", 8 MB by default [PGPlannerCfg]. I did not look into how the planner turns table size into a number of workers. Second, the parallel plan was not faster in this run, 59.6 ms against 48.8 ms with parallel query off. Starting workers costs time, which the planner charges as `parallel_setup_cost` (1000 by default) and `parallel_tuple_cost` (0.1 per row passed between processes) [PGPlannerCfg]. The manual says to reduce those two settings if a query that you expect to be parallel is not, and that the result "may turn out to be slower than the serial plan" [PGParallelPlans]. In a plan, check `Workers Launched` against `Workers Planned`: the manual warns that "the requested number of workers may not actually be available at run time", and then the plan "will run with fewer workers than expected, which may be inefficient" [PGMemCfg]. Each worker is a separate process, and `work_mem` applies to each one, so a parallel query can use several times the memory of a serial one [PGMemCfg]. I ran one aggregate with one worker; parallel joins are not covered here.

## 12. A CTE is inlined, unless you say otherwise

A `WITH` query is "normally evaluated only once per execution of the parent query", but a side-effect-free, non-recursive one that the parent references once is folded into the parent, "allowing joint optimization of the two query levels"; you override that with `MATERIALIZED` or `NOT MATERIALIZED` [PGWith]. The difference shows in the plan. The block runs the same query twice, once as written and once with `AS MATERIALIZED`.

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

BODY = "AS {} (SELECT * FROM orders WHERE amount_cents > 9500) SELECT count(*) FROM big WHERE event_id = 500"
print("-- WITH, referenced once")
explain("WITH big " + BODY.format(""))
print("-- WITH ... AS MATERIALIZED")
explain("WITH big " + BODY.format("MATERIALIZED"))
```

Output:

```text
-- WITH, referenced once
Aggregate  (cost=430.95..430.96 rows=1 width=8) (actual time=0.538..0.538 rows=1 loops=1)
  Buffers: shared hit=152
  ->  Bitmap Heap Scan on orders  (cost=5.41..430.93 rows=8 width=0) (actual time=0.112..0.534 rows=12 loops=1)
        Recheck Cond: (event_id = 500)
        Filter: (amount_cents > 9500)
        Rows Removed by Filter: 138
        Heap Blocks: exact=150
        Buffers: shared hit=152
        ->  Bitmap Index Scan on orders_event_idx  (cost=0.00..5.41 rows=149 width=0) (actual time=0.021..0.021 rows=150 loops=1)
              Index Cond: (event_id = 500)
              Buffers: shared hit=2
Planning Time: 16.691 ms
Execution Time: 0.624 ms
-- WITH ... AS MATERIALIZED
Aggregate  (cost=4020.65..4020.66 rows=1 width=8) (actual time=32.575..32.577 rows=1 loops=1)
  Buffers: shared hit=1274
  CTE big
    ->  Seq Scan on orders  (cost=0.00..3774.00 rows=10956 width=20) (actual time=0.034..30.631 rows=11086 loops=1)
          Filter: (amount_cents > 9500)
          Rows Removed by Filter: 188914
          Buffers: shared hit=1274
  ->  CTE Scan on big  (cost=0.00..246.51 rows=55 width=0) (actual time=4.732..32.554 rows=12 loops=1)
        Filter: (event_id = 500)
        Rows Removed by Filter: 11074
        Buffers: shared hit=1274
Planning Time: 0.780 ms
Execution Time: 33.221 ms
```

Written plainly, the filter `event_id = 500` is pushed into the scan of `orders` and uses the index: 152 pages. Materialized, the `CTE big` node computes every order above 9,500 with a sequential scan (11,086 rows), and the filter on `event_id` runs afterward in a `CTE Scan` over that temporary copy, which cannot use any index. The pages touched jump to 1,274 and the time with them. The manual's own warning is the same: a materialized `WITH` is "without benefit of any index" [PGWith]. Use `MATERIALIZED` when the query is expensive and referenced several times; otherwise let the default inline it.

## 13. Finding the slow query

Everything above assumes you know which query to explain. On a server, you first have to find it. Four tools, from broadest to narrowest. Only the last ran on my build: the server I used (a Windows build of PostgreSQL 16.2 through the `pgserver` package) has no `pg_stat_statements` and cannot load `auto_explain`, so those two are described from the manual and are not run, and I did not write a log-reading block for the first.

![[diagram: 05-find-slow-query | A workflow with four steps. The server log or a statement-statistics view names the slow or expensive statements. Table counters show which tables are read in full. EXPLAIN ANALYZE on the chosen statement shows the node where estimates and actuals part. The fix is an index, a rewrite, or fresh or richer statistics, followed by a second look at the plan.]]

- **The slow-statement log.** `log_min_duration_statement` logs "the duration of each completed statement" that ran at least that long, "helpful in tracking down unoptimized queries in your applications"; zero logs everything, and -1 (the default) turns it off [PGLogging].
- **Statement statistics.** The `pg_stat_statements` module keeps, per normalized statement, counts and times (`calls`, `total_exec_time`, and more). It "must be loaded by adding pg_stat_statements to shared_preload_libraries", which needs a server restart [PGStatStatements]. It answers a question the log cannot: which statements cost the most in total. My reasoning, which I did not test here, is that a cheap query called a million times can cost more than a slow query called twice, so sort by total time and not by the slowest single call.
- **Plans of slow statements.** `auto_explain` logs the plan of any statement slower than `auto_explain.log_min_duration`; "the default behavior is to do nothing", so you must set that [PGAutoExplain]. With `log_analyze` on, the log holds the actual row counts of the run that was slow, which you cannot always reproduce by hand. The manual notes the price: overhead.
- **Table counters.** The cumulative statistics views count scans per table (`seq_scan`, `seq_tup_read`, `idx_scan` in `pg_stat_user_tables`) [PGMonitoring]. A large `seq_tup_read` on a large table says that something reads it in full, again and again. The block runs 20 queries on the unindexed `status` column and 200 primary-key lookups, and reads the counters back.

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

import time

time.sleep(2)                                    # let earlier sessions flush their pending counters first
db.execute("SELECT pg_stat_reset()")
for _ in range(20):
    db.execute("SELECT count(*) FROM orders WHERE status = 'refunded'").fetchone()      # no index on status: a sequential scan
for i in range(200):
    db.execute("SELECT * FROM orders WHERE order_id = %s", (i * 997 + 1,)).fetchone()   # primary key: an index scan
for _ in range(30):                                                                       # the counters arrive a moment later
    time.sleep(0.5)
    if db.execute("SELECT idx_scan FROM pg_stat_user_tables WHERE relname = 'orders'").fetchone()[0]:
        break
print(f"{'table':9}{'seq_scan':>9}{'rows read by seq scans':>24}{'idx_scan':>10}")
for r in db.execute("SELECT relname, seq_scan, seq_tup_read, coalesce(idx_scan, 0) FROM pg_stat_user_tables WHERE relname = 'orders'"):
    print(f"{r[0]:9}{r[1]:9}{r[2]:24}{r[3]:10}")
```

Output:

```text
table     seq_scan  rows read by seq scans  idx_scan
orders          20                 4000000       200
```

The sequential-scan counter shows 20 scans and 4,000,000 rows read, which is 20 times the table, and the index counter shows 200. Counters from other sessions arrive up to a second late, so a reset is not an instant clean slate (the block waits two seconds first); on a real server read the difference between two snapshots instead. On a real server the counters accumulate until reset, and they have no query text: they tell you which table, and the log or `pg_stat_statements` tells you which statement.

## 14. Reading the plan: a procedure

Five habits make an `EXPLAIN ANALYZE` readable [PGExplain].

- **Row counts are per loop.** `rows=1 loops=200` means 200 rows in total. Multiply time by loops too.
- **Rows Removed by Filter** is wasted work. Large numbers beside a small result point to a missing index.
- **Heap Fetches** on an index-only scan: a large value means many pages are not marked all-visible, so the scan is visiting the table anyway [PGIndexOnly].
- **Buffers** show how much data a node read. A node that is fast because everything was cached will be slow when it is not.
- **Time under a `Limit`**, or inside a merge join that stops early, is smaller than the estimate for the same reason: the node did not run to completion. That is not an estimation error.

When a query is slow, work through the plan in four steps. First, run `EXPLAIN (ANALYZE, BUFFERS)` and find the node where the time goes. A parent's time includes its children's, so subtract them, and multiply a node's time by its `loops`. Second, look at that node's estimated and actual rows. If they agree, the planner chose well with the information it had, and the fix is elsewhere: an index, a smaller result, a better query. If they disagree by a large factor, find the first node, from the bottom, where they diverge. Third, ask why: stale statistics, correlated columns, a value the sample missed, and a plan made without the value are the usual causes. Fourth, fix the cause rather than the symptom. Forcing a plan with `enable_` settings tells you what else was possible. It is not a fix to ship.

What the plan does not show: cost is not time, because the manual says costs are "arbitrary units" and that `EXPLAIN` does not include "the time spent transmitting result rows to the client" [PGExplain]. `ANALYZE` adds overhead, because timing every node reads the clock repeatedly, which "can slow down the query significantly on some systems" [PGExplainRef]; a node that runs 400,200 times pays most, and the manual suggests `TIMING FALSE` when only row counts matter.

## Worked example

Predict, then check. Two queries on `orders`, same table, very different selectivity, and then the same query with the winner switched off. The block prints estimated plans only, so nothing runs.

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

Q = "SELECT * FROM orders WHERE event_id = {}"
for ev in (500, 1):
    print(f"-- event {ev}")
    explain(Q.format(ev), options="")
print("-- event 1 with the bitmap scan off")
db.execute("SET enable_bitmapscan = off")
explain(Q.format(1), options="")
```

Output:

```text
-- event 500
Bitmap Heap Scan on orders  (cost=5.45..430.59 rows=149 width=20)
  Recheck Cond: (event_id = 500)
  ->  Bitmap Index Scan on orders_event_idx  (cost=0.00..5.41 rows=149 width=0)
        Index Cond: (event_id = 500)
-- event 1
Bitmap Heap Scan on orders  (cost=560.72..2461.22 rows=50120 width=20)
  Recheck Cond: (event_id = 1)
  ->  Bitmap Index Scan on orders_event_idx  (cost=0.00..548.19 rows=50120 width=0)
        Index Cond: (event_id = 1)
-- event 1 with the bitmap scan off
Seq Scan on orders  (cost=0.00..3774.00 rows=50120 width=20)
  Filter: (event_id = 1)
```

1. **Event 500: 150 rows.** The planner estimates 150 rows. A sequential scan costs 3,774. The bitmap scan's estimate is `cost=5.45..430.59`, about 9 times cheaper, so the planner takes it.
2. **Event 1: 50,000 rows, a quarter of the table.** The planner estimates about 50,000 rows. The bitmap scan's estimate is `cost=560.72..2461.22`. With the bitmap scan switched off, the sequential scan is `cost=0.00..3774.00`. The bitmap scan still wins. Both read all 1,274 pages here (section 7 shows `Heap Blocks: exact=1274` for event 1), but the sequential scan tests all 200,000 rows and the bitmap scan rechecks only 50,000.
3. **Where it flips.** In section 9's sweep, the planner changes to a sequential scan between 30% and 60% of the table. At 60% the bitmap scan took 13.6 ms and the sequential scan 14.7 ms. The two are close, and the noise on my machine is about 30%.
4. **Misestimates.** Estimated against actual rows: 4,040 against 4,000; 150 against 150; 12 against 150, corrected to 149 by extended statistics; 199 against 400,200 after the bulk insert.

Two numbers predict a plan: the share of rows the filter keeps, and the cost of the access method at that share. Check the first with `pg_stats`, the second with `EXPLAIN`.

## Limits and open questions

**Established.** By the manual for version 16 and my runs on PostgreSQL 16.2: the cost formula for a sequential scan (computed to 3,774 and printed by the planner); the common-value and non-listed-value estimates (computed from `pg_stats` and printed by the plan); the node types and what they mean; the top-N, in-memory and on-disk sort methods and the `work_mem` threshold; the effect of extended statistics on one pair of columns; the stale-statistics slowdown on one table; the hash-join spill; and the effect of `random_page_cost` on three result sizes.

**Machine-specific.** Every time, and where the scan crossover falls. The machine was shared with other work, and timings moved by a factor of two between runs. The table is small and fully cached, which favors the index more than a cold disk would, so the crossover near 60% is a statement about this machine and this data, not a constant.

**Not run.** `pg_stat_statements`, `auto_explain` and the slow-statement log (section 13), because my build lacks the first two and I did not read a server log; statistics targets; the `ndistinct` and `mcv` statistics kinds; any parallel join or a parallel plan with more than one worker; any query near the join-collapse limits; and any version except 16.2. I also did not test what happens on a cold cache.

**Join order is a search with a budget.** Past `join_collapse_limit` items, and past `geqo_threshold` (default 12) FROM items, the planner stops trying every join order; in the manual's words this "may trigger use of the GEQO planner, resulting in non-optimal plans" [PGPlannerCfg]. I ran no query near 12 tables, and how that search works is a topic for its own lecture.

**Open.** How far to trust the planner's constants on your hardware. The manual's own advice is to adjust the constants, run `ANALYZE`, and raise the statistics target before reaching for the `enable_*` flags [PGPlannerCfg]; which of those moves the plan you care about only a test on your data can tell. Other engines plan differently, and I ran none: nothing here is a claim about them.

## In practice

**Decisions it informs.** Whether a slow query needs an index, a rewrite, fresh or richer statistics, or more memory, and which to try first (the plan's first diverging node tells you); which queries deserve attention at all (the log and statement statistics tell you); whether to change a cost constant, which is justified only when your storage and cache behave unlike the defaults, and only with measurements on real queries.

**What to look for in a review.** A new query on a large table with no check of its plan. A `WHERE` on a function of a column (lecture 2, section 7). A `WITH ... AS MATERIALIZED` with a filter applied outside it. An `ORDER BY` with no index and a `LIMIT`, on a table that will grow. A bulk load with no `ANALYZE` afterward.

**A check to put in the build.** For each hot query, run `EXPLAIN (ANALYZE, BUFFERS)` on realistic data volume in a test, and assert on the plan's node types and on the ratio of estimated to actual rows at the top node, not on milliseconds. Run `ANALYZE` after the data loads in the test, as a production load job should.

**A metric to watch.** The largest ratio between estimated and actual rows among your slowest statements; sequential-scan row counts on big tables; the number of sorts and hash joins that spill (`Disk:` in sorts, `Batches` above 1 in hash joins) in the logged plans. A spill that appears on one hot statement is a reason to raise `work_mem` for that role.

**Common mistakes at work.**

> **Common mistake.** Reading the cost as time, or comparing the cost of two different queries. The unit only ranks the plans of one query against each other.

> **Common mistake.** Timing a plan once and believing the difference. My own runs of one plan moved by a factor of two. Compare row counts and page counts, and repeat timings.

> **Common mistake.** Forcing the plan with `enable_` settings and leaving it. That hides the wrong estimate and breaks when the data changes.

A concrete example: in my run, a join for one event took under 2 ms with fresh statistics. After 400,000 new rows for that event, the planner still estimated 199 rows, kept a nested loop, and ran 400,200 index probes in over two seconds. `ANALYZE` changed it to a hash join. The first thing a reader of that plan sees is `rows=199` next to `actual rows=400200`.

## Explain it back

<details><summary>Prompt: Where does the number in `rows=` come from, and what makes it wrong?</summary>

A good explanation covers:
- The planner multiplies selectivity by the table's row count, and takes selectivity from `pg_stats`: the frequency if the value is a common one, otherwise the share left over after the common values divided among the remaining distinct values.
- The statistics come from a random sample taken by `ANALYZE`, so they are a little different each time and out of date as soon as the table changes.
- Conditions on different columns are multiplied as if independent, which fails for correlated columns; the fix is extended statistics.
- A generic plan estimates without seeing the parameter; a stale table keeps the old numbers until the next `ANALYZE`.

</details>

<details><summary>Prompt: Why can a sequential scan beat an index scan, even when the filter keeps a small share of the rows?</summary>

A good explanation covers:
- An index scan fetches table pages row by row; a sequential scan reads each page once, in order.
- Rows per page: at about 157 rows per page, a filter that keeps 1% of the rows can still touch most of the pages, and the bitmap scan only saves the pages it skips.
- Correlation: with order matching the physical order, neighbors share a page; with correlation near zero, each row costs a page.
- The planner switches where the estimated costs cross, which depends on `random_page_cost` and on how much is cached, and in my run was between 30% and 60% of the table.
- The cost numbers rank plans; they are not milliseconds.

</details>

<details><summary>Prompt: A report query that used to take 2 ms now takes 2 seconds. Walk through what you do.</summary>

A good explanation covers:
- Run `EXPLAIN (ANALYZE, BUFFERS)` and find the node where the time goes, remembering that a parent includes its children and that time is per loop.
- Compare estimated and actual rows from the bottom up and find the first node where they differ by a large factor.
- Name the cause: statistics not refreshed after a bulk change, correlated columns, a value the sample missed, a generic plan; or no divergence, in which case the plan is the best the planner could find and the fix is an index or a rewrite.
- Fix the cause (`ANALYZE`, extended statistics, a higher statistics target, a different query) and do not leave `enable_` settings behind.
- Check the plan again after the fix, with row counts and pages, not only milliseconds.

</details>

<details><summary>Prompt: How do you find out which query to look at on a server you have never seen?</summary>

A good explanation covers:
- Statement statistics (`pg_stat_statements`) rank statements by total time, which can differ from the slowest single call; the slow-statement log catches single slow calls; `auto_explain` records the plan of a slow call.
- `pg_stat_user_tables` counters show which tables are read in full.
- Then `EXPLAIN ANALYZE` on the chosen statement, inside a transaction that is rolled back if it writes.

</details>

## Interview questions

<details><summary>Question: How do you read an EXPLAIN ANALYZE plan for a slow query?</summary>

**Model answer.** Read it as a tree from the bottom, where rows come from the tables. At each node compare the estimated rows with the actual rows, remembering that actual rows and time are per loop, so multiply by `loops`. Find the node where the time goes, subtracting the children's time from the parent's. Then find the first node, from the bottom, where estimate and actual differ by a large factor, because everything above it inherits the error. If they agree, the planner chose well with what it knew, and the fix is an index, a smaller result or a different query. `BUFFERS` shows the pages each node touched, and `Rows Removed by Filter` shows wasted work. `ANALYZE` runs the query, so for a statement that writes, wrap it in `BEGIN` and `ROLLBACK`.

**Common weak answer.** "Look for the node with the highest cost and add an index." Weak because the cost is the planner's estimate and not a measurement, a parent's cost includes its children's, and the fault is often a wrong row count, which no index fixes.

**Follow-up: A node says `rows=1 loops=200` and `actual time=0.5`. How long did it take?** About 100 ms: the time is per loop, so 0.5 ms times 200 loops. The row count is also per loop, so 200 rows in all.

</details>

<details><summary>Question: Why would PostgreSQL ignore an index and run a sequential scan?</summary>

**Model answer.** Because it estimates the scan to be cheaper. An index scan visits table pages row by row, and a sequential scan reads each page once, so when the filter keeps a large share of the rows, or rows are scattered over most pages, the sequential scan wins. In my runs the planner switched between 30% and 60% of the table. The estimate can also be what is wrong: stale statistics or a function on the column make the planner expect something else. A tiny table gets a sequential scan, because reading one page is cheaper than walking a tree. The way to check is to turn off the sequential scan for a test and compare estimated cost and actual time, remembering that `random_page_cost` and the cache decide where the lines cross.

**Common weak answer.** "The planner is dumb; force the index with `enable_seqscan = off`." Weak because the planner is usually right at a large share, and forcing the plan hides the real cause and breaks when the data changes.

**Follow-up: How do you test whether the index would actually have been faster?** Switch the other scan types off in a session, run `EXPLAIN (ANALYZE, BUFFERS)` for both plans, and compare pages and times repeated several times, since one timing moved by a factor of two in my runs.

</details>

<details><summary>Question: The plan estimated 12 rows and found 150. What do you do?</summary>

**Model answer.** A wrong estimate on a scan. The usual causes are stale statistics, a sample that missed a value, and correlated columns, which the planner treats as independent and multiplies, so it underestimates. Check `pg_stats` and when the table was last analyzed. If the columns are correlated, create extended statistics of type `dependencies` on them and run `ANALYZE`; in my run the estimate went from 12 to 149. If the table changed in bulk, run `ANALYZE`. If one column is skewed, raise its statistics target. The manual limits the repair: dependencies apply to equality conditions, not ranges.

**Common weak answer.** "Add an index on both columns." Weak because the index changes how rows are fetched, not how many the planner expects, so the join above this node would still be planned from the wrong count.

**Follow-up: Why does a wrong estimate matter more on a join than on a single scan?** The error feeds the join method choice. In my run, an estimate of 199 against 400,200 kept a nested loop that ran 400,200 index probes, and a fresh estimate changed it to a hash join, which was faster in every run (2.5 times in the printed one).

</details>

<details><summary>Question: When does the planner choose a nested loop, a hash join or a merge join?</summary>

**Model answer.** A nested loop when the outer side is small and the inner side has an index: one outer row means one probe. A hash join for large inputs with no useful order: it builds a hash table from the smaller side and reads each input once, and it needs memory. A merge join when both inputs arrive sorted on the join key, for example from index scans, since it then reads each input once with no sort. The planner computes a cost for each from the estimated row counts and takes the cheapest, so a wrong row count can pick the wrong method. In my runs a nested loop did one order's lookup in 7 pages, and the same method over 400,200 rows took between 0.9 and 2.3 seconds.

**Common weak answer.** "Hash join is always fastest." Weak because it needs memory (batches spill when it does not fit) and it loses to a nested loop for one row and to a merge join when sorted input is free.

**Follow-up: A hash join reports `Batches: 128`. What does that mean and what do you check?** The hash table did not fit in `work_mem` times `hash_mem_multiplier`, so the join split the inputs and spilled to temporary files. In my run, 128 batches at 64 kB took far longer than one batch at 16 MB. Check whether more `work_mem` for that role is justified, remembering that it applies per operation, per worker and per session.

</details>

<details><summary>Question: How does a database run ORDER BY ... LIMIT 10 on a large table, and what makes it fast?</summary>

**Model answer.** Without a helpful index it reads the whole table and keeps the ten best rows in a small heap: the node says `top-N heapsort` and uses 26 kB in my run, but it still read every page. A full sort that does not fit in `work_mem` becomes an external merge on disk. The fast version avoids the sort: an index on the sort column delivers rows in order, so the scan stops after ten rows, 4 pages in my run. The index is paid for on every write, so it fits a query that runs often.

**Common weak answer.** "The database sorts all the rows and then takes ten." Weak because it describes the worst case: the top-N method needs only ten rows of memory, and an index can avoid the sort altogether.

**Follow-up: Where do you look in the plan to see that a sort spilled?** At the `Sort` node: `Sort Method: external merge  Disk: 5952kB`, and in the `Buffers` line the temporary reads and writes. `quicksort` with `Memory` means it stayed in memory.

</details>

<details><summary>Question: A query is fast in the console and slow from the application. What do you suspect?</summary>

**Model answer.** A generic plan from a prepared statement. A custom plan is made for the value of one call; a generic plan is made once, without seeing the value, so it estimates with an average. The server uses custom plans for the first five executions and then may keep the generic one if its cost does not look much worse. In my run the generic plan estimated 200 rows where the custom plan estimated about 50,000, and the actual count was 50,000; the two had the same shape, so I did not show a slowdown. The check is to run `EXPLAIN (ANALYZE) EXECUTE` with `plan_cache_mode = force_generic_plan` and compare the estimates. The manual says forcing a plan type is "primarily useful if the generic plan's cost estimate is badly off".

**Common weak answer.** "The application's network is slow." Weak because it skips the cheap test of the plan, and a network problem would not depend on the parameter value.

**Follow-up: What else could make the same text differ between the console and the application?** The settings and the data: a session setting such as `work_mem`, a different role, or statistics that changed between the two runs. Compare `EXPLAIN (SETTINGS)` output from both sessions.

</details>

<details><summary>Question: How would you find the queries to optimize on a production database?</summary>

**Model answer.** Start with statement statistics from `pg_stat_statements`, which ranks normalized statements by calls and total time, so you see the statements that cost the most overall, not only the slowest one. Add the slow-statement log (`log_min_duration_statement`) for single slow calls and `auto_explain` for the plan of a slow call. Look at the table counters for large sequential-scan row counts. Then run `EXPLAIN (ANALYZE, BUFFERS)` on the chosen statement. I described these from the manual and did not run the first three, because my build does not have them; I did run the table counters.

**Common weak answer.** "Turn on logging of every statement and read the log." Weak because it is heavy and gives no totals: a cheap query called a million times looks harmless by eye.

**Follow-up: What does `pg_stat_statements` need before it works?** It "must be loaded by adding pg_stat_statements to shared_preload_libraries" and the server restarted, and then `CREATE EXTENSION` in the database [PGStatStatements].

</details>

## Check yourself

<details><summary>Why does a sequential scan of a 200,000-row table cost exactly 3,774 here?</summary>The table has 1,274 pages and 200,000 rows. The cost is 1,274 page reads at 1.0, plus 200,000 rows at the CPU cost per row (0.01), plus 200,000 filter checks at 0.0025. That sums to 3,774. The unit is the planner's own scale, not milliseconds.</details>

<details><summary>Where does `rows=4040` come from for `status = 'refunded'`?</summary>From `pg_stats`: `refunded` is on the most-common-value list with a frequency near 0.0202, and 200,000 times that is about 4,040. The true count is 4,000. `ANALYZE` samples at random, so a rerun gives a slightly different number.</details>

<details><summary>You need one order and its event. Which join method will the planner use, and why?</summary>A nested loop. The outer side returns one row, so there is one probe of the primary-key index on `events`. A hash join would first scan all 1,000 events to build its table, which costs more than a single probe.</details>

<details><summary>The plan says `rows=12` but `actual rows=150`. What is the likely cause and the fix?</summary>Two correlated columns in the `WHERE` clause. The planner multiplies their selectivities as if they were independent, so it underestimates. Create extended statistics of type `dependencies` on the two columns and run `ANALYZE`; the estimate becomes 149.</details>

<details><summary>A `Sort` node says `external merge  Disk: 5952kB`. What happened, and what are two ways to avoid it?</summary>The rows did not fit in `work_mem` (4 MB by default), so the sort wrote temporary files. Raise `work_mem` for the session or role that needs it (at 64 MB the same sort was an in-memory quicksort), or avoid the sort: an index that delivers the order, or a `LIMIT`, which lets the planner keep only the top rows.</details>

## References
