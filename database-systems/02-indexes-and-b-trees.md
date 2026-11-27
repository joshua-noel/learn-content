---
format: 2
course: database-systems
order: 2
slug: indexes-and-b-trees
title: Indexes and B-trees
promise: Explain how a B-tree finds a row in a handful of page reads, how a full page splits, what every extra index costs on every write, and why the planner sometimes ignores an index you built.
visibility: public
video: false
minutes: 55
objectives:
  - Compute how many pages a B-tree lookup reads and estimate the size of an index from its key width.
  - Explain what happens when an insert reaches a full page, and when a split makes the tree taller.
  - Predict how the cost of an insert grows with the number of indexes, and say what changes for a random key and for an ascending key.
  - Choose the column order of a composite index, and say when an index is not used because of how the query is written.
  - Choose between a B-tree, a partial index, a BRIN, a GIN and a hash index for a given column, and page through a large table without OFFSET.
prerequisites:
  - relational-models-and-sql
sources:
  - { id: Bayer1972, title: "R. Bayer and E. McCreight, Organization and Maintenance of Large Ordered Indexes, Acta Informatica 1(3), 1972; the earlier Boeing report No. 20 (July 1970) has the same text for the sentences used here (I read the report at tamnd.github.io and the journal paper at rtheunissen.github.io, 26 November 2026)", url: "https://link.springer.com/article/10.1007/BF00288683", used_for: "the B-tree, page splits, height grows only by a root split, storage utilization claims, the 1970 timing on an IBM 360/44" }
  - { id: Codd1970, title: "E. F. Codd, A Relational Model of Data for Large Shared Data Banks, Communications of the ACM 13(6), June 1970", url: "https://www.seas.upenn.edu/~zives/03f/cis550/codd.pdf", used_for: "indexes speed queries and slow insertions" }
  - { id: PGBtree, title: "PostgreSQL documentation (version 16), 67.4 B-Tree Implementation", url: "https://www.postgresql.org/docs/16/btree-implementation.html", used_for: "tree structure, leaf and internal pages, splits cascade upward, one new index tuple per index on a non-HOT update, deduplication and bottom-up deletion" }
  - { id: PGIndexTypes, title: "PostgreSQL documentation (version 16), 11.2 Index Types", url: "https://www.postgresql.org/docs/16/indexes-types.html", used_for: "B-trees handle equality and range queries; hash indexes handle only equality" }
  - { id: PGMulticolumn, title: "PostgreSQL documentation (version 16), 11.3 Multicolumn Indexes", url: "https://www.postgresql.org/docs/16/indexes-multicolumn.html", used_for: "leading columns" }
  - { id: PGIndexOnly, title: "PostgreSQL documentation (version 16), 11.9 Index-Only Scans and Covering Indexes", url: "https://www.postgresql.org/docs/16/indexes-index-only-scans.html", used_for: "visibility map, INCLUDE" }
  - { id: PGExpressional, title: "PostgreSQL documentation (version 16), 11.7 Indexes on Expressions", url: "https://www.postgresql.org/docs/16/indexes-expressional.html", used_for: "an expression index; its maintenance cost; the expression is not recomputed during a search" }
  - { id: PGPartial, title: "PostgreSQL documentation (version 16), 11.8 Partial Indexes", url: "https://www.postgresql.org/docs/16/indexes-partial.html", used_for: "a partial index is usable only if the query's WHERE implies the predicate; partial unique indexes" }
  - { id: PGOpclass, title: "PostgreSQL documentation (version 16), 11.10 Operator Classes and Operator Families", url: "https://www.postgresql.org/docs/16/indexes-opclass.html", used_for: "pattern operator classes for LIKE when the database does not use the C locale" }
  - { id: PGBrin, title: "PostgreSQL documentation (version 16), 71.1 BRIN Indexes: Introduction", url: "https://www.postgresql.org/docs/16/brin-intro.html", used_for: "BRIN is for very large tables whose columns correlate with physical location" }
  - { id: PGGin, title: "PostgreSQL documentation (version 16), 70.1 GIN Indexes: Introduction", url: "https://www.postgresql.org/docs/16/gin-intro.html", used_for: "GIN as an inverted index for values with several components, such as arrays" }
  - { id: PGTextSearchIdx, title: "PostgreSQL documentation (version 16), 12.9 Preferred Index Types for Text Search", url: "https://www.postgresql.org/docs/16/textsearch-indexes.html", used_for: "GIN and GiST are the two index kinds that speed up full-text search" }
  - { id: PGLimit, title: "PostgreSQL documentation (version 16), 7.6 LIMIT and OFFSET", url: "https://www.postgresql.org/docs/16/queries-limit.html", used_for: "rows skipped by OFFSET are still computed" }
  - { id: PGCreateIndex, title: "PostgreSQL documentation (version 16), CREATE INDEX", url: "https://www.postgresql.org/docs/16/sql-createindex.html", used_for: "fillfactor for B-trees" }
  - { id: PGMonitoring, title: "PostgreSQL documentation (version 16), 28.2 The Cumulative Statistics System (pg_stat_all_indexes)", url: "https://www.postgresql.org/docs/16/monitoring-stats.html", used_for: "idx_scan counts the index scans initiated on an index" }
  - { id: PGPage, title: "PostgreSQL documentation (version 16), 73.6 Database Page Layout", url: "https://www.postgresql.org/docs/16/storage-page-layout.html", used_for: "8 kB pages, 24-byte header, 4 bytes per item identifier" }
  - { id: PGHot, title: "PostgreSQL documentation (version 16), 73.7 Heap-Only Tuples (HOT)", url: "https://www.postgresql.org/docs/16/storage-hot.html", used_for: "when an update needs no new index entries" }
  - { id: PGVm, title: "PostgreSQL documentation (version 16), 73.4 Visibility Map", url: "https://www.postgresql.org/docs/16/storage-vm.html", used_for: "bits are set only by vacuum and cleared by data-modifying operations" }
  - { id: PGReindex, title: "PostgreSQL documentation (version 16), 25.2 Routine Reindexing", url: "https://www.postgresql.org/docs/16/routine-reindex.html", used_for: "emptied pages are reused; sparse pages stay allocated" }
  - { id: PGWalDump, title: "PostgreSQL documentation (version 16), pg_waldump", url: "https://www.postgresql.org/docs/16/pgwaldump.html", used_for: "counting log records by type" }
  - { id: PGNbtreeReadme, title: "PostgreSQL source, src/backend/access/nbtree/README (REL_16_STABLE)", url: "https://github.com/postgres/postgres/blob/REL_16_STABLE/src/backend/access/nbtree/README", used_for: "Lehman and Yao right-links and high keys; split points; the rightmost page of a level is never deleted" }
  - { id: PGNbtinsert, title: "PostgreSQL source, src/backend/access/nbtree/nbtinsert.c (REL_16_STABLE)", url: "https://github.com/postgres/postgres/blob/REL_16_STABLE/src/backend/access/nbtree/nbtinsert.c", used_for: "the fastpath optimization for successive inserts on the rightmost leaf page" }
  - { id: PGNbtreeH, title: "PostgreSQL source, src/include/access/nbtree.h (REL_16_STABLE)", url: "https://github.com/postgres/postgres/blob/REL_16_STABLE/src/include/access/nbtree.h", used_for: "16-byte special area on a page; fill factors 90 for leaves and 70 for internal pages" }
  - { id: PGItupH, title: "PostgreSQL source, src/include/access/itup.h (REL_16_STABLE)", url: "https://github.com/postgres/postgres/blob/REL_16_STABLE/src/include/access/itup.h", used_for: "8-byte index tuple header" }
  - { id: MySQLClustered, title: "MySQL 8.4 Reference Manual, 17.6.2.1 Clustered and Secondary Indexes (read 2026-11-26)", url: "https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html", used_for: "InnoDB clustered index holds the rows; secondary entries hold the primary key" }
  - { id: MySQLPhysical, title: "MySQL 8.4 Reference Manual, 17.6.2.2 The Physical Structure of an InnoDB Index", url: "https://dev.mysql.com/doc/refman/8.4/en/innodb-physical-structure.html", used_for: "16 KB pages; sequential inserts leave pages about 15/16 full, random inserts leave 1/2 to 15/16 (not re-read in this revision)" }
  - { id: SQLiteFormat, title: "SQLite documentation, Database File Format (page read 26 November 2026)", url: "https://www.sqlite.org/fileformat2.html", used_for: "table b-trees keyed by rowid, index b-trees whose keys end with the row key" }
checked: 2026-11-26
---
## In brief

Picture a phone book of a million names. If it had no order, finding one person would mean reading every page. A phone book in alphabetical order is better, but you can still do something smarter. Imagine thumb tabs on the edge: A to F, G to M, and so on. Flip to the right tab. Inside it, the top of the page lists guide words that narrow the range again. After three or four flips you are on the page that holds the name. You never read the other 99.9% of the book.

A database index is that structure. It keeps the values of one column in sorted order, broken into pages, with a small page on top that says which page to open next. A lookup costs a few page reads, however large the table grows.

The price shows when you add a name. The new entry must go on the right page, in order. If the page is full, the database splits it into two half-empty pages and adds a line to the page above, saying where the new boundary is. Rarely, that page above is full too, and the split climbs one level. Now suppose you keep three phone books: one sorted by name, one by street, one by number. Adding a person means writing them into all three. Every index you add makes finding faster and adding slower.

Where the analogy breaks: a person reads a phone book by glancing at words, but a database reads whole fixed-size blocks from storage, and what it counts is blocks. The index usually does not contain the row, only the value and the address of the row. And the phone book is useless if you look up a name in a form that is not in it. Ask for "everyone whose name, lowercased, is smith" and the thumb tabs do not help, because the book was sorted by the name as written. An index serves the question it was built for, not every question about the same column.

## 1. The cost of looking is the cost of reading pages

A database reads and writes **pages**: fixed-size blocks, 8 kB by default in PostgreSQL [PGPage]. A query is as slow as the number of pages it touches. Without an index, finding one row among a million means reading every page of the table. The block below builds a table `t` of 1,000,000 rows, occupying 10,310 pages: an `id` that counts up, a `customer` number and 40 bytes of padding. It asks for one row with `EXPLAIN (ANALYZE, BUFFERS)`, which runs the query and reports how many pages each step touched, builds a B-tree on `id`, and asks again. The page counts do not change from run to run; the times do, and these are from my machine, a Windows build of PostgreSQL 16.2 with one worker process. Every later block of the lecture works in the same schema, `ix`, so run them in order.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")   # any PostgreSQL 16 server; the pgserver package gives you one
db = psycopg.connect(DSN, autocommit=True)
db.execute("DROP SCHEMA IF EXISTS ix CASCADE")
db.execute("CREATE SCHEMA ix")
db.execute("SET search_path = ix")                              # every block of this lecture works in the schema "ix"
db.execute("SET max_parallel_workers_per_gather = 0")          # one process, so the numbers are easy to read
print(db.execute("SHOW server_version").fetchone()[0])

db.execute("CREATE TABLE t (id int, customer int, pad text)")
db.execute("""INSERT INTO t SELECT g, (g::bigint * 7919 % 100000)::int, repeat('x', 40)
              FROM generate_series(1, 1000000) g""")
pages = lambda rel: db.execute(f"SELECT pg_relation_size('{rel}') / 8192").fetchone()[0]
print("table t: 1,000,000 rows,", pages("t"), "pages of 8 KB")

def explain(sql):
    return "\n".join(r[0] for r in db.execute("EXPLAIN (ANALYZE, BUFFERS) " + sql))

print(explain("SELECT * FROM t WHERE id = 777777"))
db.execute("CREATE UNIQUE INDEX t_id ON t (id)")
db.execute("VACUUM ANALYZE t")                                  # sets the visibility map, used below
print("index t_id:", pages("t_id"), "pages")
print(explain("SELECT * FROM t WHERE id = 777777"))

def plan(label, sql):
    best = None
    for _ in range(5):                                          # best of 5 runs; time is machine-specific
        j = db.execute("EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) " + sql).fetchone()[0][0]
        p = j["Plan"]
        buffers = p.get("Shared Hit Blocks", 0) + p.get("Shared Read Blocks", 0)
        best = min(best or (1e9,), (j["Execution Time"], p["Node Type"], buffers))
    print(f"{label:34} {best[1]:16} {best[2]:6} pages {best[0]:9.3f} ms")

plan("one row, index", "SELECT * FROM t WHERE id = 777777")
plan("one row, index only", "SELECT id FROM t WHERE id = 777777")
plan("100 rows in a range", "SELECT * FROM t WHERE id BETWEEN 500000 AND 500099")
plan("first 10 rows in id order", "SELECT * FROM t ORDER BY id LIMIT 10")
```

Output:

```text
16.2
table t: 1,000,000 rows, 10310 pages of 8 KB
Seq Scan on t  (cost=0.00..25775.00 rows=6186 width=40) (actual time=50.709..66.597 rows=1 loops=1)
  Filter: (id = 777777)
  Rows Removed by Filter: 999999
  Buffers: shared hit=10310
Planning:
  Buffers: shared hit=17
Planning Time: 0.113 ms
Execution Time: 66.618 ms
index t_id: 2745 pages
Index Scan using t_id on t  (cost=0.42..8.44 rows=1 width=49) (actual time=0.041..0.042 rows=1 loops=1)
  Index Cond: (id = 777777)
  Buffers: shared hit=1 read=3
Planning:
  Buffers: shared hit=12
Planning Time: 0.086 ms
Execution Time: 0.051 ms
one row, index                     Index Scan            4 pages     0.007 ms
one row, index only                Index Only Scan       4 pages     0.007 ms
100 rows in a range                Index Scan            5 pages     0.021 ms
first 10 rows in id order          Limit                 4 pages     0.011 ms
```

Read the first plan from the bottom up. `Seq Scan` read all 10,310 pages (`shared hit=10310`), tested 1,000,000 rows and threw away 999,999 (`Rows Removed by Filter`). Its row estimate, 6,186, is a default guess: the table had not been analyzed yet, which lecture 5 explains. With the index the plan is an `Index Scan` that touched 4 pages (`hit=1 read=3`): 10,310 / 4, about 2,600 times fewer. The index itself has 2,745 pages, which is 26.6% of the table's size. The 4 pages are the root, one internal page, one leaf and one table page, an inference that agrees with the index-only query, which also touched 4 pages: three index pages plus the table's visibility map page. The range of 100 ids read 5: the same three index pages plus two table pages, because 100 rows of this table fit on about two pages.

Not every query benefits. The planner may still prefer a scan when a query needs a large share of the table, and lecture 5 covers that choice. Here the question is how an index makes the good case so cheap.

## 2. A B-tree is a tree of wide pages

A page can hold hundreds of entries. In a **leaf page**, each entry is a key value plus the address of its row. In an **internal page**, each entry is a key plus a pointer to a page one level down. PostgreSQL's manual calls the structure "multi-level tree structures, where each level of the tree can be used as a doubly-linked list of pages" and notes that "typically, over 99% of all pages are leaf pages" [PGBtree].

![[diagram: 02-lookup-walk | A lookup for one id reads the root, one internal page, one leaf page and then the table page that holds the row. Four pages, out of 2,745 index pages and 10,310 table pages.]]

The width is the point. An 8 kB page holds about 366 entries of a 4-byte key at the default fill. So one level multiplies the pages you can reach by a few hundred. Two levels of internal pages above the leaves can address a million entries, and the height barely grows after that: a billion rows need only one more level (the worked example computes it). A binary tree over a million keys would be about 20 levels deep, and every level would be a separate page read from storage.

Because entries are sorted, a B-tree answers more than equality. The manual says that "B-trees can handle equality and range queries on data that can be sorted into some ordering" [PGIndexTypes]. In the first block, a range of 100 consecutive ids read 5 pages, and `ORDER BY id LIMIT 10` read 4: the leaves are already in order, so the database starts at the left end and stops after ten.

## 3. Inserting, and what a split is

To insert a key, the database walks down to the leaf where the key belongs and writes the entry there, in order. If the leaf has room, that is the whole job. If it is full, the leaf **splits**: a new page is added, about half the entries move to it, and the parent page gets a new entry pointing to the new page. If the parent is full, it splits too (the manual says splits "cascade upwards"), and if the root splits, a new root is created one level above it [PGBtree].

![[diagram: 02-page-split | A full leaf holding 10, 20, 30 and 40 cannot take 25. It splits into 10, 20, 25 and a new page with 30 and 40, and the parent gains the key 30.]]

Bayer and McCreight, who described the structure in 1970, made the point that matters for performance: splitting starts at a leaf and moves toward the root, and a new root "is the only way in which the height of the tree can increase" [Bayer1972]. A tree grows from the top, so every leaf stays at the same depth and every lookup costs the same number of pages. They stated what the structure guarantees: retrieval, insertion and deletion in time proportional to the logarithm of the index size, with storage utilization "at least 50% but generally much higher" [Bayer1972]. Their experiments ran on an IBM 360/44 with a 2311 disc, where an index of 15,000 keys could be maintained at an average of 9 transactions per second [Bayer1972]. The hardware is gone; the reasoning in pages is what stayed.

PostgreSQL's B-tree is not exactly the paper's. Its README says it implements Lehman and Yao's variant, which "adds a right-link pointer to each page" and a "high key" giving an upper bound on the keys allowed on that page. Together these let a reader notice that a page split while it was descending and follow the link, so the tree can be searched "without holding any read locks" other than keeping one page from changing while it is read [PGNbtreeReadme]. Whether PostgreSQL does any of the paper's overflow into a neighbor to improve utilization, I did not check.

## 4. What a split does to fullness

A page that splits leaves two half-full pages. How full the leaves end up depends on the order in which keys arrive. The manual says that for B-trees, "leaf pages are filled to this percentage during initial index builds, and also when extending the index at the right (adding new largest key values)", and that when "pages subsequently become completely full, they will be split, leading to fragmentation of the on-disk index structure" [PGCreateIndex]. MySQL's InnoDB manual gives a similar account for its own pages: sequential inserts leave pages "about 15/16 full", random inserts leave them "from 1/2 to 15/16 full" [MySQLPhysical].

A 20-line simulation shows why. It models the leaf level only. A full page splits in half, except the rightmost page, which keeps 366 entries on the left, as the fill factor suggests. This is my model, not PostgreSQL's code.

```python
import bisect, random

CAP, RIGHT_FILL = 406, 366      # entries per full leaf; entries kept on the left half of a rightmost split

def leaf_pages(keys):
    leaves, bounds = [[]], []   # leaf i holds keys from bounds[i-1] up to (not including) bounds[i]
    for k in keys:
        i = bisect.bisect_right(bounds, k)
        bisect.insort(leaves[i], k)
        if len(leaves[i]) > CAP:                                  # the page is full: split it
            cut = RIGHT_FILL if i == len(leaves) - 1 else len(leaves[i]) // 2
            leaves.insert(i + 1, leaves[i][cut:])
            leaves[i] = leaves[i][:cut]
            bounds.insert(i, leaves[i + 1][0])                    # new downlink for the parent
    return len(leaves)

N = 200_000
n = leaf_pages(range(N))
print(f"sequential, N={N:,}: {n} leaf pages, {N / n / CAP:.0%} full")
print("random order: leaf pages, % full (seeds 1, 2, 3)")
for N in (100_000, 150_000, 200_000, 300_000):
    cells = []
    for seed in (1, 2, 3):
        random.seed(seed)
        n = leaf_pages(random.sample(range(N), N))
        cells.append(f"{n:4} {N / n / CAP:4.0%}")
    print(f"  N={N:7,}:", "   ".join(cells))
```

Output:

```text
sequential, N=200,000: 547 leaf pages, 90% full
random order: leaf pages, % full (seeds 1, 2, 3)
  N=100,000:  308  80%    331  74%    311  79%
  N=150,000:  549  67%    569  65%    548  67%
  N=200,000:  629  78%    674  73%    622  79%
  N=300,000: 1099  67%   1130  65%   1102  67%
```

Ascending keys give 90% full leaves because every split happens at the right edge. Random keys give fuller or emptier pages depending on how many keys have arrived: between 65% and 80% in this table. A plausible reading, which I did not prove, is that pages split in waves: just after a wave most leaves are half full, and as inserts continue they fill up together until the next wave. Is the model right about PostgreSQL? The next block inserts the same numbers of keys into a real index, with the index in place from the start, and then counts the log records the ascending run produced with `pg_waldump` (set `PG_BIN` to your PostgreSQL `bin` folder).

```python
import os, subprocess, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = ix")

def new_table():
    db.execute("DROP TABLE IF EXISTS f")
    db.execute("CREATE TABLE f (k int)")
    db.execute("CREATE INDEX f_k ON f (k)")                       # the index exists before the rows arrive

def index_pages(rows_sql, n):
    new_table()
    db.execute(f"INSERT INTO f SELECT {rows_sql} FROM generate_series(1, {n}) g")
    return db.execute("SELECT pg_relation_size('f_k') / 8192").fetchone()[0]

print("ascending keys, 200,000 rows:", index_pages("g", 200_000), "index pages")
print("random keys, index pages for seeds 0.1, 0.2, 0.3:")
for n in (100_000, 150_000, 200_000, 300_000):
    pages = []
    for seed in (0.1, 0.2, 0.3):
        db.execute("SELECT setseed(%s)", (seed,))
        pages.append(index_pages("(random() * 1e9)::int", n))
    print(f"  {n:7,} rows:", "   ".join(f"{p:5}" for p in pages))

# Count the page splits in the write-ahead log for the ascending run (needs pg_waldump from the same install).
new_table()
db.execute("CHECKPOINT")
start = db.execute("SELECT pg_current_wal_insert_lsn()").fetchone()[0]
db.execute("INSERT INTO f SELECT g FROM generate_series(1, 200000) g")
end = db.execute("SELECT pg_current_wal_insert_lsn()").fetchone()[0]
waldir = os.path.join(db.execute("SHOW data_directory").fetchone()[0], "pg_wal")
exe = os.path.join(os.environ.get("PG_BIN", ""), "pg_waldump")
out = subprocess.run([exe, "-p", waldir, "-s", start, "-e", end, "--stats=record"],
                     capture_output=True, text=True).stdout
for line in out.splitlines():
    if line.startswith("Btree/"):
        print(f"{line.split()[0]:20}{line.split()[1]:>8}")
print("index pages:", db.execute("SELECT pg_relation_size('f_k') / 8192").fetchone()[0])
```

Output:

```text
ascending keys, 200,000 rows: 551 index pages
random keys, index pages for seeds 0.1, 0.2, 0.3:
  100,000 rows:   324     304     333
  150,000 rows:   568     572     565
  200,000 rows:   651     636     664
  300,000 rows:  1127    1128    1126
Btree/INSERT_LEAF     199454
Btree/INSERT_UPPER       544
Btree/SPLIT_R            547
Btree/NEWROOT              3
index pages: 551
```

The real index shows the same wave: about 3.8 pages per thousand keys at 150,000 and 300,000 rows, about 3.3 at 200,000 and about 3.2 at 100,000, so the index for 150,000 keys is nearly as large as one for 200,000. For the ascending run, the log has one `INSERT_LEAF` record per row, a few hundred `SPLIT_R` records for the splits and 3 `NEWROOT` records. Pages follow as the metapage, one new page per split, and the roots (the first is the very first leaf). I read these record names from the `pg_waldump` output [PGWalDump]; that `NEWROOT` includes the first root is my inference, and the equation fits.

A consequence for key choice: random keys, such as random UUIDs, spread inserts over every leaf, so any leaf may be written, and the index is larger than for ascending keys of the same width. Ascending keys keep writing to the rightmost page, which PostgreSQL optimizes: the source says "the fastpath optimization avoids most of the work of searching the tree repeatedly when a single backend inserts successive new tuples on the rightmost leaf page of an index" [PGNbtinsert]. The fill is also not a constant. Textbooks often give one figure for the fullness of random-insert B-trees; I did not open a source for such a figure, and in my simulation fullness ranged from 65% to 80% depending on the number of rows. If you plan capacity, plan with a range, or measure your own. The simulation splits at the midpoint, which PostgreSQL does not always do: its README says split points are chosen with suffix truncation in mind and "even small adjustments in the precise split point" matter, and it handles duplicate keys specially [PGNbtreeReadme]. And it tracks leaf pages only.

## 5. Every index is paid for on every write

An index is a second copy of some of your data, kept in order, and the database must keep it in step with the table. When a row is inserted, an entry goes into every index on the table. Each of those entries is a descent through a tree, a write into a leaf, and now and then a split. The write-ahead log records each one, so the cost shows up as log volume as well as time. The next block inserts 200,000 rows into a table of five integer columns, with zero to four indexes built before the rows arrive. It reports the log bytes per row, which are almost the same on every run, and the time, which is not. It takes a minute or two.

```python
import os, statistics, time, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = ix")
N = 200_000
configs = [("no index", []), ("id (sequential)", ["id"]), ("a (random)", ["a"]),
           ("a, b", ["a", "b"]), ("a, b, c", ["a", "b", "c"]), ("a, b, c, d", ["a", "b", "c", "d"])]
print("200,000 rows of 5 int columns; id counts up, a-d are random. Median of 3 runs.")
print(f"{'indexes on':17}{'seconds':>8}{'WAL B/row':>10}{'index pages':>12}")
for label, cols in configs:
    runs = []
    for _ in range(3):
        db.execute("DROP TABLE IF EXISTS w")
        db.execute("CREATE TABLE w (id int, a int, b int, c int, d int)")
        for c in cols:
            db.execute(f"CREATE INDEX w_{c} ON w ({c})")        # indexes exist BEFORE the rows arrive
        db.execute("CHECKPOINT")                                  # so every run starts from the same WAL state
        db.execute("SELECT setseed(0.5)")
        start = db.execute("SELECT pg_current_wal_insert_lsn()").fetchone()[0]
        t = time.time()
        db.execute(f"""INSERT INTO w SELECT g, (random()*1e9)::int, (random()*1e9)::int,
                       (random()*1e9)::int, (random()*1e9)::int FROM generate_series(1, {N}) g""")
        secs = time.time() - t
        wal = db.execute("SELECT pg_wal_lsn_diff(pg_current_wal_insert_lsn(), %s)", (start,)).fetchone()[0]
        pages = db.execute("""SELECT coalesce(sum(pg_relation_size(indexrelid)), 0) / 8192
                              FROM pg_index WHERE indrelid = 'w'::regclass""").fetchone()[0]
        runs.append((secs, int(wal), int(pages)))
    secs, wal, pages = (statistics.median(r[i] for r in runs) for i in range(3))
    print(f"{label:17}{secs:8.2f}{wal / N:10.0f}{pages:12.0f}")
print("the table itself:", db.execute("SELECT pg_relation_size('w') / 8192").fetchone()[0], "pages")
```

Output:

```text
200,000 rows of 5 int columns; id counts up, a-d are random. Median of 3 runs.
indexes on        seconds WAL B/row index pages
no index             0.47        80           0
id (sequential)      1.29       147         551
a (random)           1.49       156         665
a, b                 2.91       231        1324
a, b, c              4.00       306        1959
a, b, c, d           4.17       381        2606
the table itself: 1274 pages
```

![[diagram: 02-index-cost | Log bytes per inserted row for 200,000 rows: with no index, with one index on an ascending column, and with one to four indexes on random columns. Each random index adds about the same number of bytes.]]

With no index each row cost about 80 bytes of log, and each random-key index added about 75 bytes more. The ascending `id` index cost a little less, and its pages are fuller. The time rose several times between the first and last line. Other runs of the same script gave different times, and busier machine moments gave much longer ones, so treat the time column as a rough guide and the log bytes as the measurement. The four indexes together were twice the size of the table: in this experiment the indexes were the bigger part of the data. Codd noted the same trade in 1970: an index "tends to improve response to queries and updates and, at the same time, slow down response to insertions and deletions" [Codd1970].

Updates pay too. An `UPDATE` writes a new row version (lecture 3), and the PostgreSQL manual puts the consequence sharply: changing one column covered by one index "always necessitates a new set of index tuples", one in every index on the table [PGBtree]. The exception is a **heap-only tuple (HOT)** update, which is possible when "the update does not modify any columns referenced by the table's indexes" and "there is sufficient free space on the page containing the old row" [PGHot]. The manual adds that you can raise the odds "by decreasing a table's fillfactor". The next block updates 10,000 of 100,000 rows in a table with three indexes, with and without free space in the pages.

```python
import os, time, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = ix")
N = 100_000

def run(fillfactor, column):
    db.execute("DROP TABLE IF EXISTS u")
    db.execute(f"CREATE TABLE u (id int PRIMARY KEY, a int, b int, note int) WITH (fillfactor = {fillfactor})")
    db.execute("CREATE INDEX u_a ON u (a)")
    db.execute("CREATE INDEX u_b ON u (b)")
    db.execute(f"INSERT INTO u SELECT g, g, g, 0 FROM generate_series(1, {N}) g")
    db.execute("VACUUM ANALYZE u")
    index_pages = lambda: int(db.execute("""SELECT sum(pg_relation_size(indexrelid)) / 8192
                                            FROM pg_index WHERE indrelid = 'u'::regclass""").fetchone()[0])
    before = index_pages()
    start = db.execute("SELECT pg_current_wal_insert_lsn()").fetchone()[0]
    db.execute(f"UPDATE u SET {column} = {column} + 1000000 WHERE id % 10 = 0")       # 10,000 rows
    wal = db.execute("SELECT pg_wal_lsn_diff(pg_current_wal_insert_lsn(), %s)", (start,)).fetchone()[0]
    for _ in range(20):                                                                # statistics arrive a moment later
        time.sleep(0.5)
        upd, hot = db.execute("""SELECT n_tup_upd, n_tup_hot_upd FROM pg_stat_user_tables
                                 WHERE relid = 'u'::regclass""").fetchone()
        if upd:
            break
    print(f"fillfactor {fillfactor:3}, update {column:4}: {hot:6,} of {upd:,} HOT, "
          f"WAL {wal / upd:4.0f} B/update, index pages {before} -> {index_pages()}")

for fillfactor in (100, 80):
    for column in ("note", "a"):
        run(fillfactor, column)
```

Output:

```text
fillfactor 100, update note:      0 of 10,000 HOT, WAL  345 B/update, index pages 828 -> 828
fillfactor 100, update a   :      0 of 10,000 HOT, WAL  347 B/update, index pages 828 -> 855
fillfactor  80, update note: 10,000 of 10,000 HOT, WAL   72 B/update, index pages 828 -> 828
fillfactor  80, update a   :      0 of 10,000 HOT, WAL  275 B/update, index pages 828 -> 855
```

Updating `note`, which no index covers, was HOT for all 10,000 rows with `fillfactor = 80`, at a fraction of the log cost. With the default fillfactor of 100 the pages had no room, so none were HOT and each update cost several times more in the log, with a new entry in each of three indexes. Updating `a`, which is indexed, is never HOT. For the `note` update at fillfactor 100 the index page count did not change, so the extra index entries fit in the free space the leaves keep (my reading); the cost showed up in log bytes, not pages. Space for HOT is bought by leaving free space in the table.

## 6. Composite and covering indexes, and what vacuum has to do with them

A composite index on `(a, b)` is sorted by `a` first and by `b` within each `a`. The manual's rule is that the index "is most efficient when there are constraints on the leading (leftmost) columns" [PGMulticolumn]. The next block builds a table of 300,000 rows with an index on `(a, b)` and asks questions of it. `a` takes 100 values in runs of 3,000 rows, and `b` is nearly unique.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = ix")
db.execute("SET max_parallel_workers_per_gather = 0")

db.execute("DROP TABLE IF EXISTS c")
db.execute("CREATE TABLE c (a int, b int, pad text)")           # a: 100 values in runs of 3,000; b: nearly unique
db.execute("""INSERT INTO c SELECT g / 3000, (g::bigint * 7919 % 300007)::int, repeat('x', 40)
              FROM generate_series(1, 300000) g""")
db.execute("CREATE INDEX c_ab ON c (a, b)")
db.execute("VACUUM ANALYZE c")
print("table:", db.execute("SELECT pg_relation_size('c') / 8192").fetchone()[0], "pages;",
      "index (a, b):", db.execute("SELECT pg_relation_size('c_ab') / 8192").fetchone()[0], "pages")

def plan(label, sql):
    j = db.execute("EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) " + sql).fetchone()[0][0]["Plan"]
    node = j["Node Type"] + (" using " + j["Index Name"] if "Index Name" in j else "")
    pages = j.get("Shared Hit Blocks", 0) + j.get("Shared Read Blocks", 0)
    print(f"{label:30} {node:36} {pages:6} pages, {j['Actual Rows']} rows")

b = db.execute("SELECT min(b) FROM c WHERE a = 7").fetchone()[0]
plan(f"a = 7 AND b = {b}", f"SELECT * FROM c WHERE a = 7 AND b = {b}")
plan("a = 7 (leading column)", "SELECT * FROM c WHERE a = 7")
plan(f"b = {b} (second column)", f"SELECT * FROM c WHERE b = {b}")
db.execute("CREATE INDEX c_ba ON c (b, a)")
plan(f"b = {b}, with index (b, a)", f"SELECT * FROM c WHERE b = {b}")
db.execute("CREATE INDEX c_cover ON c (a, b) INCLUDE (pad)")
db.execute("VACUUM c")
plan("a = 7 AND b < 3000, covering", "SELECT a, b, pad FROM c WHERE a = 7 AND b < 3000")
db.execute("DROP INDEX c_cover")
plan("same query, no covering index", "SELECT a, b, pad FROM c WHERE a = 7 AND b < 3000")
```

Output:

```text
table: 3093 pages; index (a, b): 825 pages
a = 7 AND b = 127              Index Scan using c_ab                     4 pages, 1 rows
a = 7 (leading column)         Bitmap Heap Scan                         43 pages, 3000 rows
b = 127 (second column)        Index Scan using c_ab                   823 pages, 1 rows
b = 127, with index (b, a)     Index Scan using c_ba                     4 pages, 1 rows
a = 7 AND b < 3000, covering   Index Only Scan using c_cover             4 pages, 31 rows
same query, no covering index  Index Scan using c_ab                    34 pages, 31 rows
```

With both columns, the index finds one row in 4 pages. With only `a`, it returns 3,000 rows from 43 pages: contiguous rows, so few table pages. With only `b`, the planner still chose the index, but a condition on a later column does "not reduce the portion of the index that has to be scanned" [PGMulticolumn], so it read 823 of the index's 825 pages. An index on `(b, a)` finds the row in 4 pages. The rule from the manual that equality on leading columns limits the scan applies to the order of the columns you declare, not to the order in your `WHERE`.

The last two lines show a **covering index**. `INCLUDE (pad)` stores the extra column in the leaf entries, so the query can be answered from the index alone, an "index-only scan". The manual explains the catch: the scan "checks the visibility map bit for the corresponding heap page" and only skips the table when it is set [PGIndexOnly]. The bit is set only by `VACUUM` and cleared by any data-modifying operation on the page [PGVm]. The query read 4 pages instead of 34 after a `VACUUM`. The next block repeats the covering-index query on a fresh table and updates some of the rows it reads.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = ix")
db.execute("SET max_parallel_workers_per_gather = 0")
db.execute("DROP TABLE IF EXISTS v")
db.execute("CREATE TABLE v (a int, b int, pad text)")
db.execute("INSERT INTO v SELECT g / 3000, g % 3000, repeat('x', 40) FROM generate_series(1, 300000) g")
db.execute("CREATE INDEX v_cover ON v (a, b) INCLUDE (pad)")

def index_only(label):
    j = db.execute("""EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)
                      SELECT a, b, pad FROM v WHERE a = 7 AND b < 3000""").fetchone()[0][0]["Plan"]
    pages = j["Shared Hit Blocks"] + j["Shared Read Blocks"]
    print(f"{label:34} {j['Node Type']:16} heap fetches {j.get('Heap Fetches', '-'):>5}, {pages:3} pages")

index_only("after loading, before VACUUM")
db.execute("VACUUM v")
index_only("after VACUUM")
db.execute("UPDATE v SET pad = 'y' WHERE a = 7 AND b < 1000")      # a third of the rows the query reads
index_only("after updating 1,000 of those rows")
```

Output:

```text
after loading, before VACUUM       Bitmap Heap Scan heap fetches     -,  63 pages
after VACUUM                       Index Only Scan  heap fetches     0,  32 pages
after updating 1,000 of those rows Index Only Scan  heap fetches  2020, 2043 pages
```

Before the first `VACUUM`, the planner chose a bitmap heap scan. After it, the index-only scan made no heap fetches. After updating 1,000 of the 3,000 rows the query reads, the same plan needed 2,020 heap fetches and 2,043 pages, about 64 times as many as before the update. The fetches are more than the 1,000 updated rows. My reading is that the index holds an entry for each old and each new version, and the query must check both. So a covering index is a bet that the table is vacuumed more often than the covered rows change. A table with constant updates may get little from it, and the covering index is bigger and slower to maintain, so it pays only for hot queries.

## 7. When the planner ignores your index

"The index is not used" is the most common index question in an interview, and it almost always has one of five causes. The index is on a different expression than the query uses. The query constrains a later column of a composite index (section 6). The query returns so large a share of the table that a scan is cheaper (lecture 5). The statistics are stale (lecture 5). Or the column's collation or operator class does not match the operator, as with `LIKE`.

The first is the one you can fix by writing the query differently. An index on `email` stores the email as written. A query on `lower(email)` asks a different question, and the sorted order of `email` says nothing about the order of its lowercased form. Likewise `created::date = '2026-01-10'` applies a cast to every row's `created`. The manual's fix for the first is an index on the expression, with a cost: "index expressions are relatively expensive to maintain, because the derived expression(s) must be computed for each row insertion and non-HOT update", though they are "not recomputed during an indexed search" [PGExpressional]. The fix for the second is to ask the question in a form the index can answer, a range on the bare column. The block uses a 500,000-row table of accounts with an index on `email` and one on `created`.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = ix")
db.execute("SET max_parallel_workers_per_gather = 0")
db.execute("DROP TABLE IF EXISTS acct")
db.execute("""CREATE TABLE acct AS
   SELECT g AS id, 'User' || g || '@Example.COM' AS email,
          timestamptz '2026-01-01 00:00:00+00' + g * interval '10 seconds' AS created
   FROM generate_series(1, 500000) g""")
db.execute("CREATE INDEX acct_email ON acct (email)")
db.execute("CREATE INDEX acct_created ON acct (created)")
db.execute("VACUUM ANALYZE acct")
size = lambda n: db.execute(f"SELECT pg_relation_size('{n}') / 8192").fetchone()[0]
print("acct: 500,000 rows,", size("acct"), "pages; index on email", size("acct_email"), "pages; index on created", size("acct_created"), "pages")

def explain(sql):
    out, skip = [], False
    for (line,) in db.execute("EXPLAIN (ANALYZE, BUFFERS) " + sql):          # drop the planning section, keep the plan
        skip = line == "Planning:" or (skip and line.startswith("  ") and not line.startswith("Planning Time"))
        if not skip and not line.startswith("Planning Time"):
            out.append(line)
    return "\n".join(out)

E = "'User250000@Example.COM'"
print(explain(f"SELECT * FROM acct WHERE email = {E}"))
print(explain(f"SELECT * FROM acct WHERE lower(email) = lower({E})"))
db.execute("CREATE INDEX acct_lower_email ON acct (lower(email))")
db.execute("ANALYZE acct")
print("-- after CREATE INDEX acct_lower_email ON acct (lower(email))")
print(explain(f"SELECT * FROM acct WHERE lower(email) = lower({E})"))

def plan(label, sql):
    j = db.execute("EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) " + sql).fetchone()[0][0]["Plan"]
    node = j["Node Type"] + (" using " + j["Index Name"] if "Index Name" in j else "")
    pages = j.get("Shared Hit Blocks", 0) + j.get("Shared Read Blocks", 0)
    print(f"{label:46} {node:32} {pages:6} pages, {j['Actual Rows']} rows")
plan("created::date = '2026-01-10'", "SELECT * FROM acct WHERE created::date = '2026-01-10'")
plan("created >= day start AND created < next day", "SELECT * FROM acct WHERE created >= '2026-01-10 00:00:00+00' AND created < '2026-01-11 00:00:00+00'")
```

Output:

```text
acct: 500,000 rows, 4224 pages; index on email 2482 pages; index on created 1374 pages
Index Scan using acct_email on acct  (cost=0.42..8.44 rows=1 width=34) (actual time=0.035..0.036 rows=1 loops=1)
  Index Cond: (email = 'User250000@Example.COM'::text)
  Buffers: shared hit=1 read=3
Execution Time: 0.044 ms
Seq Scan on acct  (cost=0.00..11724.00 rows=2500 width=34) (actual time=39.702..74.775 rows=1 loops=1)
  Filter: (lower(email) = 'user250000@example.com'::text)
  Rows Removed by Filter: 499999
  Buffers: shared hit=2144 read=2080
Execution Time: 74.787 ms
-- after CREATE INDEX acct_lower_email ON acct (lower(email))
Index Scan using acct_lower_email on acct  (cost=0.42..8.44 rows=1 width=34) (actual time=0.033..0.034 rows=1 loops=1)
  Index Cond: (lower(email) = 'user250000@example.com'::text)
  Buffers: shared hit=1 read=3
Execution Time: 0.041 ms
created::date = '2026-01-10'                   Seq Scan                           4224 pages, 8640 rows
created >= day start AND created < next day    Index Scan using acct_created       100 pages, 8640 rows
```

The first query uses `acct_email`: 4 pages and a fraction of a millisecond. The second differs only by a function call, and the plan becomes a `Seq Scan` that reads all 4,224 pages and discards 499,999 rows, tens of milliseconds. After `CREATE INDEX ... ON acct (lower(email))` the same query is an `Index Scan` again. On the date question, the cast version scans the whole table, and the range on the bare column reads 100 pages for the same 8,640 rows. A condition that an index can use is sometimes called **sargable**; the habit is to keep the indexed column bare on one side of the comparison.

`LIKE` has one more catch that I could not demonstrate. A prefix search such as `LIKE 'abc%'` can use a B-tree, but only if the index compares strings in the way `LIKE` needs. The manual says the pattern operator classes such as `text_pattern_ops` exist for queries that use `LIKE` "when the database does not use the standard 'C' locale" [PGOpclass]. My cluster was initialized with the C locale, so the plain index would work there and the experiment would show nothing; on a database with another collation, check the plan, and use the pattern operator class if the plan scans the table. Full-text search is a different tool, in System Design lecture 9.

## 8. Partial indexes: index only the rows you ask about

A **partial index** has a `WHERE` clause and contains only the rows that satisfy it. If a table of a million jobs has a thousand pending ones, and the queue asks for pending jobs, an index on all rows spends nearly all of its size on rows nobody asks for. The manual's rule for use is exact: a partial index can be used "only if the system can recognize that the WHERE condition of the query mathematically implies the predicate of the index", and PostgreSQL "does not have a sophisticated theorem prover", so the predicate must essentially match the query's condition [PGPartial]. The same page describes the other use, a partial unique index: uniqueness only among the rows that satisfy the predicate. The block compares a full index on `(status, id)` with a partial index on `id`, then uses a partial unique index as a rule.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = ix")
db.execute("SET max_parallel_workers_per_gather = 0")
db.execute("DROP TABLE IF EXISTS jobs")
db.execute("""CREATE TABLE jobs AS
   SELECT g AS id, CASE WHEN g % 1000 = 0 THEN 'pending' ELSE 'done' END AS status, repeat('x', 40) AS pad
   FROM generate_series(1, 1000000) g""")
size = lambda n: db.execute(f"SELECT pg_relation_size('{n}') / 8192").fetchone()[0]

def plan(label, sql):
    j = db.execute("EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) " + sql).fetchone()[0][0]["Plan"]
    nodes = [j]
    while nodes[-1].get("Plans"): nodes.append(nodes[-1]["Plans"][0])
    leaf = nodes[-1]
    node = leaf["Node Type"] + (" using " + leaf["Index Name"] if "Index Name" in leaf else "")
    print(f"{label:40} {node:36} {j.get('Shared Hit Blocks', 0) + j.get('Shared Read Blocks', 0):6} pages")

NEWEST = "SELECT * FROM jobs WHERE status = 'pending' ORDER BY id DESC LIMIT 5"
print("1,000,000 jobs, 1,000 of them pending")
db.execute("CREATE INDEX jobs_status ON jobs (status, id)")
db.execute("VACUUM ANALYZE jobs")
print("full index on (status, id):", size("jobs_status"), "pages")
plan("pending, newest 5, full index", NEWEST)
db.execute("CREATE INDEX jobs_pending ON jobs (id) WHERE status = 'pending'")
db.execute("DROP INDEX jobs_status")
db.execute("ANALYZE jobs")
print("partial index on id WHERE status = 'pending':", size("jobs_pending"), "pages")
plan("pending, newest 5, partial index", NEWEST)
plan("done, newest 5, partial index only", NEWEST.replace("'pending'", "'done'"))

# A partial UNIQUE index states a rule: at most one active subscription per user.
db.execute("DROP TABLE IF EXISTS subs")
db.execute("CREATE TABLE subs (user_id int, active boolean)")
db.execute("CREATE UNIQUE INDEX one_active ON subs (user_id) WHERE active")
db.execute("INSERT INTO subs VALUES (1, true), (1, false), (1, false)")
try:
    db.execute("INSERT INTO subs VALUES (1, true)")
except psycopg.Error as e:
    print("a second active row for user 1:", e.sqlstate, e.diag.message_primary)
```

Output:

```text
1,000,000 jobs, 1,000 of them pending
full index on (status, id): 3853 pages
pending, newest 5, full index            Index Scan using jobs_status              8 pages
partial index on id WHERE status = 'pending': 5 pages
pending, newest 5, partial index         Index Scan using jobs_pending             7 pages
done, newest 5, partial index only       Seq Scan                              10368 pages
a second active row for user 1: 23505 duplicate key value violates unique constraint "one_active"
```

The full index takes 3,853 pages, the partial one 5. Both answer "the newest five pending jobs" in 7 to 8 pages. The partial index cannot answer the `done` query, and the plan falls back to a sequential scan: a partial index serves exactly the question it was built for. The last lines show the second use: `one_active` allows any number of inactive rows per user and refuses a second active row (23505). That is a rule the schema enforces, "at most one active subscription per user", which no plain `UNIQUE` can state.

## 9. Other kinds of index: hash, GIN and BRIN

The default index is a B-tree, but PostgreSQL has others, and the choice follows the question. A **hash** index stores "a 32-bit hash code derived from the value of the indexed column", so it "can only handle simple equality comparisons" [PGIndexTypes]. A **GIN** index is an "inverted index" for values that contain several components, such as arrays: it holds a separate entry for each component and can answer "which rows contain these elements" [PGGin]. A **BRIN** (block range) index is "designed for handling very large tables in which certain columns have some natural correlation with their physical location within the table" [PGBrin]. It stores a summary, such as the minimum and maximum, for each range of table pages, and so is tiny, and it can only say which ranges may contain a value. The block builds a million-row table of events, once in the order the timestamps were generated and once in an unrelated physical order, and compares the index kinds.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = ix")
db.execute("SET max_parallel_workers_per_gather = 0")
N = 1_000_000
db.execute("DROP TABLE IF EXISTS ev")
db.execute(f"""CREATE TABLE ev AS
   SELECT g AS id, timestamptz '2026-01-01 00:00:00+00' + g * interval '1 second' AS ts,
          md5(g::text) AS token, ARRAY[g % 100, g % 997, g % 10007] AS tags
   FROM generate_series(1, {N}) g""")
db.execute("DROP TABLE IF EXISTS ev_shuffled")
db.execute("CREATE TABLE ev_shuffled AS SELECT * FROM ev ORDER BY token")      # same rows, physical order unrelated to ts
size = lambda n: db.execute(f"SELECT pg_relation_size('{n}') / 8192").fetchone()[0]
print("table ev:", size("ev"), "pages for", N, "rows")

def explain(sql):
    out, skip = [], False
    for (line,) in db.execute("EXPLAIN (ANALYZE, BUFFERS) " + sql):          # drop the planning section, keep the plan
        skip = line == "Planning:" or (skip and line.startswith("  ") and not line.startswith("Planning Time"))
        if not skip and not line.startswith("Planning Time"):
            out.append(line)
    return "\n".join(out)

def pages(sql):
    j = db.execute("EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) " + sql).fetchone()[0][0]["Plan"]
    return j.get("Shared Hit Blocks", 0) + j.get("Shared Read Blocks", 0), j["Actual Rows"]

RANGE = "WHERE ts >= '2026-01-05 00:00:00+00' AND ts < '2026-01-05 01:00:00+00'"
for tbl in ("ev", "ev_shuffled"):
    db.execute(f"CREATE INDEX {tbl}_btree ON {tbl} (ts)")
    db.execute(f"CREATE INDEX {tbl}_brin ON {tbl} USING brin (ts)")
    db.execute(f"VACUUM ANALYZE {tbl}")
    corr = db.execute("SELECT correlation FROM pg_stats WHERE tablename = %s AND attname = 'ts'", (tbl,)).fetchone()[0]
    print(f"{tbl:12} correlation of ts {corr:6.3f} | btree on ts {size(tbl + '_btree'):5} pages | BRIN on ts {size(tbl + '_brin'):3} pages")
    db.execute(f"DROP INDEX {tbl}_btree")                                      # leave only BRIN, to see what it can do alone
    if tbl == "ev":
        print(explain(f"SELECT count(*) FROM {tbl} {RANGE}"))
    else:
        print(f"one hour of ts through BRIN on {tbl}: {pages(f'SELECT count(*) FROM {tbl} {RANGE}')[0]} pages (the whole table is {size(tbl)})")

db.execute("CREATE INDEX ev_hash ON ev USING hash (token)")
db.execute("CREATE INDEX ev_token_btree ON ev (token)")
print("token (32 characters): hash index", size("ev_hash"), "pages, btree index", size("ev_token_btree"), "pages")
print("token = one value, with the hash index available:", pages("SELECT * FROM ev WHERE token = md5('777777')"), "(pages, rows)")
db.execute("CREATE INDEX ev_tags ON ev USING gin (tags)")
print("GIN index on tags (an int[]):", size("ev_tags"), "pages")
Q = "SELECT count(*) FROM ev WHERE tags @> ARRAY[7, 31, 5001]"
print("tags @> ARRAY[7, 31, 5001] with GIN   :", pages(Q), "(pages, rows)")
db.execute("DROP INDEX ev_tags")
print("same query without the GIN index      :", pages(Q), "(pages, rows)")
```

Output:

```text
table ev: 14336 pages for 1000000 rows
ev           correlation of ts  1.000 | btree on ts  2745 pages | BRIN on ts   3 pages
Aggregate  (cost=13313.85..13313.86 rows=1 width=8) (actual time=1.756..1.757 rows=1 loops=1)
  Buffers: shared hit=5 read=128
  ->  Bitmap Heap Scan on ev  (cost=12.90..13305.12 rows=3490 width=0) (actual time=0.875..1.613 rows=3600 loops=1)
        Recheck Cond: ((ts >= '2026-01-05 00:00:00+00'::timestamp with time zone) AND (ts < '2026-01-05 01:00:00+00'::timestamp with time zone))
        Rows Removed by Index Recheck: 5360
        Heap Blocks: lossy=128
        Buffers: shared hit=5 read=128
        ->  Bitmap Index Scan on ev_brin  (cost=0.00..12.03 rows=8929 width=0) (actual time=0.035..0.036 rows=1280 loops=1)
              Index Cond: ((ts >= '2026-01-05 00:00:00+00'::timestamp with time zone) AND (ts < '2026-01-05 01:00:00+00'::timestamp with time zone))
              Buffers: shared hit=5
Execution Time: 1.788 ms
ev_shuffled  correlation of ts -0.006 | btree on ts  2745 pages | BRIN on ts   3 pages
one hour of ts through BRIN on ev_shuffled: 14336 pages (the whole table is 14336)
token (32 characters): hash index 4098 pages, btree index 7210 pages
token = one value, with the hash index available: (4, 1) (pages, rows)
GIN index on tags (an int[]): 1996 pages
tags @> ARRAY[7, 31, 5001] with GIN   : (22, 1) (pages, rows)
same query without the GIN index      : (14336, 1) (pages, rows)
```

BRIN is the surprise. For a million rows whose timestamp rises with the physical position (correlation 1.000), the BRIN index on `ts` takes 3 pages against 2,745 for the B-tree, and a one-hour range query read 133 pages: the plan is a `Bitmap Heap Scan` with `Heap Blocks: lossy=128`, and `Rows Removed by Index Recheck: 5360` says the index was coarse, so the rows had to be rechecked in 128 pages. On the shuffled copy the same index is just as small, but its summaries all overlap (correlation about zero, -0.006 in this run), so the query read the whole table, 14,336 pages: BRIN is a bet on physical order, and the correlation in `pg_stats` is the check. The hash index on the 32-character token took 4,098 pages against 7,210 for the B-tree, and the equality lookup read 4 pages. The GIN index on an integer array took 1,996 pages and turned a containment search (`tags @> ARRAY[7, 31, 5001]`) from a full scan of 14,336 pages into 22. Each extra index costs on writes as in section 5; I did not measure the write cost of these three kinds. GIN is also one of the two index kinds PostgreSQL offers for full-text search [PGTextSearchIdx]; that use, and search systems generally, are in System Design lecture 9.

## 10. Paging through a table: OFFSET against keyset

Interviewers like the "page 9,000 is slow" question, and an index is the answer. `OFFSET n` asks the database to produce the first `n` rows and throw them away; the manual says plainly that "the rows skipped by an OFFSET clause still have to be computed inside the server; therefore a large OFFSET might be inefficient" [PGLimit]. **Keyset pagination** remembers the last key seen and asks for the next page with a range condition, `WHERE id > last_seen ORDER BY id LIMIT 10`, which the index answers in a few pages whatever the page number. The block uses the million-row `t` of section 1 and prints the page counts and the plan's own timing.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = ix")
db.execute("SET max_parallel_workers_per_gather = 0")      # t has 1,000,000 rows and a unique index t_id on id (the worked example)

def show(label, sql):
    lines = [r[0] for r in db.execute("EXPLAIN (ANALYZE, BUFFERS) " + sql)]
    top = lines[0].split("  (")[0].strip()
    buf = next(l for l in lines if "Buffers:" in l).strip()
    exe = next(l for l in lines if "Execution Time" in l).strip()
    print(f"{label:34} {top:14} {buf:34} {exe}")

for offset in (0, 1000, 100000, 900000):
    show(f"OFFSET {offset:>7} LIMIT 10", f"SELECT * FROM t ORDER BY id OFFSET {offset} LIMIT 10")
show("keyset: id > 900000 LIMIT 10", "SELECT * FROM t WHERE id > 900000 ORDER BY id LIMIT 10")
last_seen = db.execute("SELECT id FROM t ORDER BY id OFFSET 899999 LIMIT 1").fetchone()[0]
same = db.execute("SELECT id FROM t ORDER BY id OFFSET 900000 LIMIT 10").fetchall() == \
       db.execute("SELECT id FROM t WHERE id > %s ORDER BY id LIMIT 10", (last_seen,)).fetchall()
print("keyset page equals the OFFSET page:", same)
```

Output:

```text
OFFSET       0 LIMIT 10            Limit          Buffers: shared read=4             Execution Time: 0.926 ms
OFFSET    1000 LIMIT 10            Limit          Buffers: shared hit=4 read=12      Execution Time: 0.559 ms
OFFSET  100000 LIMIT 10            Limit          Buffers: shared hit=16 read=1292   Execution Time: 43.990 ms
OFFSET  900000 LIMIT 10            Limit          Buffers: shared hit=1308 read=10433 written=8 Execution Time: 516.545 ms
keyset: id > 900000 LIMIT 10       Limit          Buffers: shared hit=3 read=1       Execution Time: 0.036 ms
keyset page equals the OFFSET page: True
```

At `OFFSET 0` the query touches 4 pages. At `OFFSET 100000` it touches about 1,300, and at `OFFSET 900000` about 11,700 pages and, in this run, half a second (1.4 seconds in an earlier run of the same query). The keyset query for the same page touched 4 pages and took a fraction of a millisecond, and returned the same rows. The price of keyset pagination is that it cannot jump to "page 37" and needs a unique, ordered key: for a column with ties, order by the column and the primary key together.

## 11. Deleting keys, and indexes nobody uses

Splits make an index bigger, but deletes do not make it smaller. The manual says: "B-tree index pages that have become completely empty are reclaimed for re-use. However, there is still a possibility of inefficient use of space: if all but a few index keys on a page have been deleted, the page remains allocated" [PGReindex]. The block shows it on 200,000 random keys.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = ix")
N = 200_000

db.execute("DROP TABLE IF EXISTS d")
db.execute("CREATE TABLE d (id int, k int)")
db.execute("CREATE INDEX d_k ON d (k)")
db.execute("SELECT setseed(0.5)")
db.execute(f"INSERT INTO d SELECT g, (random() * 1e9)::int FROM generate_series(1, {N}) g")
size = lambda: db.execute("SELECT pg_relation_size('d_k') / 8192").fetchone()[0]
print("after inserting 200,000 keys:", size(), "index pages")
db.execute("DELETE FROM d WHERE id % 10 <> 0")                   # remove 90% of the rows, scattered everywhere
db.execute("VACUUM d")
print("after deleting 90% and VACUUM:", size(), "index pages,", db.execute("SELECT count(*) FROM d").fetchone()[0], "keys left")
db.execute("REINDEX INDEX d_k")
print("after REINDEX:", size(), "index pages")
```

Output:

```text
after inserting 200,000 keys: 654 index pages
after deleting 90% and VACUUM: 654 index pages, 20000 keys left
after REINDEX: 57 index pages
```

![[diagram: 02-fill-levels | Index pages for the same 200,000 keys. Ascending inserts give the fewest pages, random inserts about a fifth more, and deleting 90% of the keys frees no pages until the index is rebuilt.]]

Deleting 90% of the rows and running `VACUUM` left the index at the size it had, and `REINDEX` shrank it to a tenth. The remaining 20,000 keys fit in 55 leaf pages at 366 entries each, plus a few more. The README adds that the rightmost page of a level is never deleted [PGNbtreeReadme]. A table that churns, with most but not all keys in each range eventually deleted, needs periodic rebuilds, which the manual says in its own words [PGReindex]. Lecture 8 covers rebuilding without blocking writes.

Every index you keep costs space and a share of every write, and an index nobody reads is all cost. PostgreSQL counts how often each one is used: the statistics view has the "number of index scans initiated on this index" [PGMonitoring]. The block builds a table with three indexes, one of which makes another redundant and one that nothing ever asks for, runs a workload, and lists the counters. The counters reach the view a few seconds later, so the block waits for them.

```python
import os, time, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = ix")
db.execute("SET max_parallel_workers_per_gather = 0")
db.execute("DROP TABLE IF EXISTS shop_orders")
db.execute("CREATE TABLE shop_orders (id int PRIMARY KEY, customer int, status text, note text)")
db.execute("""INSERT INTO shop_orders SELECT g, g % 5000, (ARRAY['new','paid','shipped'])[1 + g % 3], 'n' || g
              FROM generate_series(1, 200000) g""")
for stmt in ("CREATE INDEX so_customer ON shop_orders (customer)",
             "CREATE INDEX so_customer_status ON shop_orders (customer, status)",     # makes so_customer redundant
             "CREATE INDEX so_note ON shop_orders (note)"):                           # nothing ever asks for it
    db.execute(stmt)
db.execute("ANALYZE shop_orders")
db.execute("SELECT pg_stat_reset()")                                                  # count from now on
for c in range(0, 5000, 50):
    db.execute("SELECT * FROM shop_orders WHERE customer = %s AND status = 'paid'", (c,)).fetchall()
db.execute("SELECT * FROM shop_orders WHERE id = 7").fetchall()
for _ in range(30):                                                                   # statistics reach the views a few seconds later
    time.sleep(0.5)
    if db.execute("SELECT sum(idx_scan) FROM pg_stat_user_indexes WHERE relname = 'shop_orders'").fetchone()[0]: break
print(f"{'index':20}{'scans':>7}{'pages':>7}")
for name, scans, pages in db.execute("""SELECT indexrelname, idx_scan, pg_relation_size(indexrelid) / 8192
                                         FROM pg_stat_user_indexes WHERE relname = 'shop_orders' ORDER BY indexrelname"""):
    print(f"{name:20}{scans:7}{pages:7}")
```

Output:

```text
index                 scans  pages
shop_orders_pkey          1    551
so_customer               0    175
so_customer_status      100    223
so_note                   0    551
```

`so_customer_status` served all 100 queries on `(customer, status)`; `so_customer`, its prefix, was never needed, because the composite index can answer a condition on its leading column; and `so_note` was never used. The primary key was used once, by the `id = 7` query. Before dropping an index on this evidence, remember what it cannot see: counts since the last statistics reset, so a monthly report may not have run; an index that enforces a unique constraint or backs a foreign key does a job even at zero scans; and replicas keep their own counters. The rule I use is to read the counts over a full business cycle on every server that serves reads before acting on them; that is my practice, not a claim from the manual.

## 12. Where the row lives

Everything above assumed a PostgreSQL-style heap: the index points at a row stored elsewhere. Other engines differ, and their manuals say how.

![[diagram: 02-three-layouts | PostgreSQL's index entry holds the row address. InnoDB's secondary index entry holds the primary key, which is searched in the clustered index that holds the rows. SQLite's index entry holds the rowid, which is searched in the table b-tree.]]

In MySQL 8.4's InnoDB, "each InnoDB table has a special index called the clustered index that stores row data", and "each record in a secondary index contains the primary key columns for the row", which InnoDB "uses ... to search for the row in the clustered index" [MySQLClustered]. A secondary lookup is therefore two tree walks, and the manual draws the consequence itself: "if the primary key is long, the secondary indexes use more space". In SQLite, "table b-trees" use a 64-bit integer key and "store all data in the leaves", while "index b-trees" use arbitrary keys and "store no data at all"; an index entry is the indexed columns followed by the row key [SQLiteFormat]. In PostgreSQL, leaf pages hold "tuples that point to table rows" [PGBtree] directly, so a lookup is one index walk and one table page. A heap is fast for a secondary lookup and means a new row version needs index work (section 5). A clustered design saves the extra page for primary-key lookups. I measured only PostgreSQL; the other two rows of the figure are what their manuals state.

## Worked example

How many pages will an index take, and how many levels will it have, before you build it? The block computes both from the page, header and fill numbers in PostgreSQL's documentation and source [PGPage] [PGNbtreeH] [PGItupH]: an 8,192-byte page, a 24-byte header, 16 bytes of special space, leaves filled to 90% and internal pages to 70%. An entry is an 8-byte tuple header plus the key, rounded up to a multiple of 8, plus a 4-byte item pointer. It then checks the prediction against indexes it was not fitted to: a `uuid` key and a 32-character text key, each on 1,000,000 rows.

```python
import math, os, psycopg

PAGE, PAGE_HEADER, SPECIAL, ITEM_ID, INDEX_TUPLE_HEADER = 8192, 24, 16, 4, 8   # bytes
LEAF_FILL, INTERNAL_FILL = 0.90, 0.70          # PostgreSQL's default B-tree leaf and non-leaf fill factors

def entry_bytes(key_bytes):                    # tuple header + key, rounded up to 8, plus its line pointer
    return math.ceil((INDEX_TUPLE_HEADER + key_bytes) / 8) * 8 + ITEM_ID

def levels(n_rows, key_bytes):
    usable = PAGE - PAGE_HEADER - SPECIAL
    per_leaf = int(usable * LEAF_FILL) // entry_bytes(key_bytes)
    per_inner = int(usable * INTERNAL_FILL) // entry_bytes(key_bytes)
    pages, level = math.ceil(n_rows / per_leaf), 1
    total = pages
    while pages > 1:
        pages, level = math.ceil(pages / per_inner), level + 1
        total += pages
    return per_leaf, level, total + 1          # +1 for the metapage

print("key         entries/leaf   levels for 1e6 rows (pages)   levels for 1e9 rows")
for name, size in [("int (4 B)", 4), ("bigint (8 B)", 8), ("uuid (16 B)", 16), ("text (33 B)", 33)]:
    per_leaf, lv6, pg6 = levels(10**6, size)
    lv9 = levels(10**9, size)[1]
    print(f"{name:12}{per_leaf:8}{lv6:12} ({pg6:,} pages){lv9:16}")

db = psycopg.connect(os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres"), autocommit=True)
db.execute("SET search_path = ix")
print("measured, int key, 1e6 rows:", db.execute("SELECT pg_relation_size('t_id') / 8192").fetchone()[0], "pages")

# Check the model on keys it was not fitted to: a uuid and a 32-character text key.
db.execute("DROP TABLE IF EXISTS keys")
db.execute("CREATE TABLE keys AS SELECT gen_random_uuid() AS u, md5(g::text) AS m FROM generate_series(1, 1000000) g")
for col, label in [("u", "uuid"), ("m", "text (32 chars)")]:
    db.execute(f"CREATE INDEX keys_{col} ON keys ({col})")
    print(f"measured, {label}, 1e6 rows:", db.execute(f"SELECT pg_relation_size('keys_{col}') / 8192").fetchone()[0], "pages")
```

Output:

```text
key         entries/leaf   levels for 1e6 rows (pages)   levels for 1e9 rows
int (4 B)        366           3 (2,745 pages)               4
bigint (8 B)     366           3 (2,745 pages)               4
uuid (16 B)      262           3 (3,838 pages)               4
text (33 B)      141           3 (7,161 pages)               5
measured, int key, 1e6 rows: 2745 pages
measured, uuid, 1e6 rows: 3853 pages
measured, text (32 chars), 1e6 rows: 7210 pages
```

By hand for the integer key: a page has 8,152 usable bytes; a leaf holds 90% of that, 7,336 bytes; an entry is 8 + 4 = 12, rounded up to 16, plus 4 = 20 bytes; so a leaf holds 366 entries and a million keys need 2,733 leaves. About 10 internal pages above them, a root and a metapage make 2,745: the number the first block measured. A billion keys need one more level. Predictions and measurements agree within 1%, 3,838 against 3,853 pages for the `uuid` and 7,161 against 7,210 for the text key; the model ignores details such as suffix truncation and the high key on each page. The table also says what a wider key costs. A `uuid` fits 262 entries per leaf where an `int` fits 366, and a 32-character text key only 141. A shorter key makes a smaller index, and a smaller index is more likely to stay in memory, though I did not measure how many of a lookup's pages come from memory.

## Limits and open questions

**What is established.** By the sources I opened and my runs on PostgreSQL 16.2: the page-read counts, the size model (checked on three key types to within 1%), the log-byte cost per index, the split counts, the dependence of index size on insert order, the composite-index and covering-index behavior, the HOT results, the effect of expression, partial, hash, GIN and BRIN indexes on these tables, the OFFSET and keyset costs, and the size after bulk deletes. Established by the manuals only: how InnoDB and SQLite lay out rows and secondary indexes.

**Machine-specific.** Every time. The runs shared the machine with other work, and the same script gave different times on different passes. They used a Windows MinGW build of PostgreSQL 16.2 with default settings, one session, a mostly warm cache and 8 kB pages. Cold-cache reads, concurrent writers and tables larger than memory are not measured, and "hit" in a `Buffers` line means a page found in PostgreSQL's own buffer cache, not necessarily in the processor's.

**Not measured.** Three newer mechanisms change the picture for some workloads. **Deduplication** merges duplicate keys into one posting-list tuple. **Bottom-up index deletion** removes version churn from a leaf page when it expects a split, so that on some workloads "it's quite possible that the on-disk size of certain indexes will never increase by even one single page/block despite constant version churn from UPDATEs" [PGBtree]. My random-key inserts do not create duplicate keys or version churn, so none of this appears in my numbers, which are a lower bound on the complications of a real workload. I also did not measure the write cost of GIN, BRIN or hash indexes, a non-C collation, or `CREATE INDEX CONCURRENTLY`. And of the 75 bytes of log per index per row, how much is the entry and how much the page images that follow a checkpoint is open: I ran a `CHECKPOINT` before each run, which keeps full-page writes in the totals.

## In practice

**Decisions it informs.** Which columns get an index: those that frequent queries filter, join or order on, and no others. The column order of a composite index: equality columns first, then the range or sort column. Whether a hot query deserves a covering index, a partial index or an expression index. Whether to page with keyset. Which key type to use: a narrow ascending key gives a smaller, denser index than a random wide one.

**What to look for in a review.** A function or cast applied to an indexed column in `WHERE` or `JOIN`. A new index with the same leading columns as an existing one. `OFFSET` with a large or user-supplied number. A foreign key column without an index on the referencing side (deletes of the parent scan the child table; I did not measure it here). A `LIKE '%text'` that no B-tree can serve. An index added "just in case" on a table with heavy writes.

**A check to put in the build.** For each hot query, a test that runs `EXPLAIN` on realistic data volume and asserts the plan's node type, and a query over `pg_stat_user_indexes` in staging that lists indexes with no scans over a full cycle, so they can be reviewed.

**A metric to watch.** Index size against table size, and the per-index scan count. A rising ratio of index bytes to table bytes with flat read traffic is write cost with no reader.

**Common mistakes at work.**

> **Common mistake.** Testing an index on a table of a few thousand rows. On a toy table the planner picks a sequential scan, because reading one page is cheaper than walking a tree, and the test proves nothing about production.

> **Common mistake.** Wrapping the indexed column in a function (`lower`, `date`, a cast, `+ 0`) and then wondering why the index is ignored. Index the expression, or rewrite the condition.

> **Common mistake.** Adding an index per slow query without checking the ones you already have. Each costs space and a share of every write.

A concrete example: a login lookup `WHERE lower(email) = $1` on a 500,000-row table took tens of milliseconds, a full scan, until the index on `lower(email)` was added; then it took a fraction of a millisecond. The alternative fix, storing emails lowercased and comparing without the function, avoids the second index.

## Explain it back

<details><summary>Prompt: Explain to a colleague why a lookup in a million-row indexed table reads about four pages, and what the index is made of.</summary>

A good explanation covers:

- Pages, not rows, are the unit of cost; the unindexed scan reads all 10,310 pages.
- Leaf pages hold key plus row address; internal pages hold key plus pointer; about 366 four-byte entries per leaf.
- Root, one internal page, one leaf, one table page: a few hundred times more reach per level.
- Height grows only when the root splits, so every lookup costs the same.
- The index took 2,745 pages, a quarter of the table, and is itself something the database must keep in step.

</details>

<details><summary>Prompt: Explain what happens when an insert reaches a full leaf, and what each extra index adds to the cost of a write.</summary>

A good explanation covers:

- The leaf splits, about half the entries move to a new page, the parent gains a pointer, and splits can cascade to a new root.
- Ascending keys fill leaves to about 90%; random keys leave them fuller or emptier in waves.
- Each index adds a descent, a leaf write and log bytes: about 75 bytes per row per random-key index in the run.
- On update, a new index entry in every index unless the update is HOT, which needs no indexed column changed and free space on the page.

</details>

<details><summary>Prompt: Explain why the planner might ignore an index you built, and what you would change.</summary>

A good explanation covers:

- The query wraps the column in a function or a cast (`lower(email)`, `created::date`): index the expression or write a range on the bare column.
- The query constrains a later column of a composite index, not the leading one.
- The query returns a large share of the table, or the statistics are stale (lecture 5).
- A partial index applies only when the query's condition implies its predicate; `LIKE` depends on collation and operator class.
- How to check: `EXPLAIN (ANALYZE, BUFFERS)` on realistic data, and compare the pages.

</details>

<details><summary>Prompt: Choose indexes for a table of events with an ascending timestamp, an array of tags and a status that is almost always "done". Say what each costs.</summary>

A good explanation covers:

- BRIN on the timestamp if the data arrives in time order (3 pages in the run, against 2,745 for a B-tree), and the correlation check that tells you whether the bet holds.
- GIN on the tags for containment queries (22 pages against 14,336), with its write cost unmeasured here.
- A partial index on the rare status that the queue asks for (5 pages against 3,853).
- Keyset pagination on the ordered key rather than OFFSET.
- That every index costs space and write work, so check usage counters before keeping them.

</details>

## Interview questions

<details><summary>Question: How does a B-tree index find a row, and why is it fast on a table of a million rows?</summary>

**Model answer.** The table and the index are stored in 8 kB pages, and cost is the number of pages touched. A B-tree is a few levels of wide pages: internal pages hold keys and pointers to the next level, leaves hold keys and row addresses, and an 8 kB page holds a few hundred entries (366 for a 4-byte key). So three levels reach a million rows, and a lookup reads the root, one internal page, one leaf and the table page: 4 pages in my run, against 10,310 for a sequential scan. The tree grows only when the root splits, so every lookup costs the same. Sorted leaves also give range queries and `ORDER BY ... LIMIT` for free.

**Common weak answer.** "It is a binary search tree, so it takes log base 2 of n steps." Weak because a binary tree over a million keys would be about 20 levels of separate page reads; a B-tree's width is the point.

**Follow-up: What is a page split?** A full leaf gets a new page, about half its entries move, and the parent gains a pointer; the split can cascade upward, and a root split is the only way the height grows.

</details>

<details><summary>Question: A query has an index on the filtered column but runs a sequential scan. Why might that be?</summary>

**Model answer.** First check how the condition is written. A function or cast on the column (`lower(email)`, `created::date`) stops a plain index: in my run the `lower(email)` query read all 4,224 pages and the same query after an index on `lower(email)` read 4. Then the column order of a composite index, since a condition on a later column cannot narrow the scan: 823 pages instead of 4. Then selectivity: if the query keeps a big share of the table, a scan is cheaper (lecture 5). Then stale statistics, and a partial index whose predicate the query does not imply. I would confirm with `EXPLAIN (ANALYZE, BUFFERS)` on realistic data and compare the pages.

**Common weak answer.** "The planner is wrong, force the index." Weak because the planner is usually right about the query as written; the fix is to change the query or the index.

**Follow-up: Why not test it on a small table?** On a toy table reading one page is cheaper than walking a tree, so the planner picks a scan whatever indexes exist.

</details>

<details><summary>Question: How do you order the columns of a composite index, and when does a covering index help?</summary>

**Model answer.** The index is sorted by the first column, then the second within it. It helps when the query constrains the leading columns with equality, then ranges or sorts on the next: `(a, b)` served `a = 7 AND b = 127` in 4 pages and `a = 7` in 43, but `b = 127` alone read 823 of the 825 index pages, and an index on `(b, a)` fixed it. A covering index with `INCLUDE` lets an index-only scan skip the table (4 pages against 34), but only for pages marked all-visible, which `VACUUM` sets and any update clears: after updating a third of the rows the query read, the same plan needed about two thousand heap fetches. So it pays for hot queries on tables that are vacuumed more often than they change.

**Common weak answer.** "Put the most selective column first." Weak because the right order depends on which columns the queries constrain with equality and which they range or sort on, not on selectivity alone.

**Follow-up: Does the order of the conditions in WHERE matter?** No. The planner matches conditions to the index's column order, not to their written order.

</details>

<details><summary>Question: What does an index cost, and how would you find indexes you can drop?</summary>

**Model answer.** Space and write work. Each insert descends and writes into every index: in my run, 80 bytes of log per row with none and about 75 more for each random-key index, and the four indexes were twice the size of the table. Each update needs a new entry in every index unless it is HOT, which needs no indexed column changed and free space on the page: with `fillfactor = 80`, all 10,000 updates were HOT and cost a fraction of the log. Deleting rows does not shrink the index, so churned tables need a rebuild. To find waste I read the usage counters in `pg_stat_user_indexes` over a full business cycle, on every server that reads, and look for zero scans and for indexes whose leading columns duplicate another. Unique and foreign-key indexes do work at zero scans.

**Common weak answer.** "Indexes make everything faster, so add more." Weak because every index slows each write, and an unused one is all cost.

**Follow-up: Which key is cheaper to insert, ascending or random?** Ascending: every split is at the right edge, leaves end about 90% full, and the rightmost page is cached. Random keys touch any leaf and leave the index larger.

</details>

<details><summary>Question: When would you use a partial index, a BRIN, a GIN or a hash index rather than a B-tree?</summary>

**Model answer.** A partial index when queries ask for a small, fixed subset (pending jobs): 5 pages against 3,853 for a full index on a million rows, and the planner uses it only when the query's condition implies the predicate. A partial unique index can also state a rule, such as one active subscription per user. BRIN for a very large table whose column correlates with physical order, such as an ascending timestamp: 3 pages against 2,745, a one-hour range in 133 pages, but on shuffled data the same index reads the whole table, so check the correlation in `pg_stats`. GIN for values with components, such as arrays or documents: a containment search went from 14,336 pages to 22. Hash for equality only: 4,098 pages against 7,210 for a long text key, with no range or ordering support.

**Common weak answer.** "Always B-tree; the others are exotic." Weak because the other kinds win on size or on questions a B-tree cannot answer, and the choice is cheap to test.

**Follow-up: What would you check before relying on BRIN?** The correlation of the column with physical position, and the plan's `Rows Removed by Index Recheck` and `Heap Blocks`, which show how coarse it is.

</details>

<details><summary>Question: Why does paging with OFFSET get slower on later pages, and what is the alternative?</summary>

**Model answer.** The database must produce and discard every skipped row, so the work grows with the offset: the manual says the skipped rows "still have to be computed inside the server". In my run, `OFFSET 0` touched 4 pages, `OFFSET 100000` about 1,300 and `OFFSET 900000` about 11,700 pages and half a second or more. The alternative is keyset pagination: remember the last key and ask `WHERE id > last ORDER BY id LIMIT 10`, which an index answers in 4 pages whatever the page, and returned the same rows. The cost is that you cannot jump to an arbitrary page and need a unique ordered key; for ties, order by the column plus the primary key.

**Common weak answer.** "Add an index on the sort column." Weak because the index lets the scan start in order, but the database still walks past all the skipped entries.

**Follow-up: What if users need page numbers?** Keep OFFSET for small page ranges, or give up exact page numbers; keyset cannot jump.

</details>

<details><summary>Question: Should a primary key be a random UUID or an ascending integer, and how do InnoDB and PostgreSQL differ here?</summary>

**Model answer.** A UUID is 16 bytes and an int 4: 262 entries per leaf against 366, and my measured UUID index was 3,853 pages against 2,745 for the same rows. Random keys also spread inserts over every leaf, so any leaf may be written and splits happen anywhere; ascending keys write the rightmost leaf, which PostgreSQL caches, leaving leaves about 90% full. In PostgreSQL the index points at a heap row, so a lookup is one index walk and one table page. In InnoDB the table is the clustered index and secondary indexes store the primary key, so a long key is copied into every secondary index and a secondary lookup is two tree walks. A UUID's advantage is generation without a coordinator and no guessable order; the cost is index size and write spread.

**Common weak answer.** "UUIDs are slow." Weak because it states no mechanism and no number, and ignores that the cost differs between engines.

**Follow-up: Does PostgreSQL 16 have a time-ordered UUID function?** I did not check for this lecture, so I make no claim.

</details>

## Check yourself

<details><summary>A table has 1,000,000 rows and an index on `id`. Why does a lookup by `id` read about 4 pages and not 10,310?</summary>The B-tree is a few levels of wide pages. The lookup reads one page per level, which is the root, one internal page and one leaf, and then one table page for the row. Each page holds a few hundred entries, so three levels reach a million rows.</details>

<details><summary>What happens when an insert lands on a full leaf page, and why does the root split matter for lookup cost?</summary>The page splits. A new page is added and about half the entries move to it. The parent page gets a new entry that points to the new page, and if the parent is full it splits too. A split of the root is the only way the height grows, so every leaf stays at the same depth and a lookup reads the same number of pages whichever key it asks for.</details>

<details><summary>You add three indexes to a table with heavy inserts. What changes?</summary>Every insert must now add an entry to four B-trees instead of one. In the measurement, each random-key index added about 75 bytes of log per row, and the time per insert rose several times. Reads that use the new indexes get faster, so the choice depends on the mix of reads and writes.</details>

<details><summary>You have an index on `(a, b)`. Which of `WHERE a = 7`, `WHERE b = 127` and `WHERE a = 7 AND b = 127` is it good for?</summary>It is good for the first and the third, because both constrain the leading column `a`. It is poor for the second: the entries are sorted by `a` first, so entries with `b = 127` are spread across the whole index. In the run, the second query read 823 pages while the other two read 4 and about 43.</details>

<details><summary>There is an index on `email`, and the query says `WHERE lower(email) = 'ada@example.com'`. Is the index used? What are two fixes?</summary>No. The index is sorted by the email as written, so it cannot answer a question about the lowercased value, and the plan is a sequential scan. Fix it by creating an index on the expression `lower(email)`, or by storing emails lowercased and comparing the bare column.</details>

## References
