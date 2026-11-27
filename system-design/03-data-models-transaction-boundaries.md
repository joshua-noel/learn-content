---
format: 2
course: system-design
order: 3
slug: data-models-transaction-boundaries
title: Data models and transaction boundaries
promise: Model Box Office's data from its access patterns, choose a store, decide which service owns each fact and which updates must be atomic, and predict what two overlapping transactions do at each isolation level.
visibility: public
video: false
minutes: 50
objectives:
  - Write a schema with keys and indexes from a list of access patterns, and choose between a relational, key-value, document and search store for each.
  - Rewrite a check-then-act sequence as one conditional statement, and implement a seat hold whose expiry needs no background job for correctness.
  - Predict which anomalies Read Committed, Repeatable Read, and Serializable allow in PostgreSQL, and say how Repeatable Read differs in MySQL.
  - Decide between retrying, locking and a different data model when many transactions hit one row.
  - Draw the transaction boundary around a seat hold, a card charge and a confirmation, and say how a saga recovers when a step fails or the service dies.
prerequisites:
  - requirements-workload-slos
  - api-contracts-safe-change
sources:
  - { id: PGMVCC, title: "PostgreSQL documentation (version 16), Chapter 13 Concurrency Control, 13.1 Introduction (MVCC)", url: "https://www.postgresql.org/docs/16/mvcc-intro.html", used_for: "snapshots; reading never blocks writing" }
  - { id: PGIsolation, title: "PostgreSQL documentation (version 16), 13.2 Transaction Isolation", url: "https://www.postgresql.org/docs/16/transaction-iso.html", used_for: "isolation levels, anomaly table, serialization failures, SSI, predicate locks, the sum-of-class example" }
  - { id: PGLocking, title: "PostgreSQL documentation (version 16), 13.3 Explicit Locking", url: "https://www.postgresql.org/docs/16/explicit-locking.html", used_for: "row-level locks, FOR UPDATE, deadlocks" }
  - { id: PGSelect, title: "PostgreSQL documentation (version 16), SELECT: the locking clause", url: "https://www.postgresql.org/docs/16/sql-select.html", used_for: "NOWAIT and SKIP LOCKED" }
  - { id: PGColumns, title: "PostgreSQL documentation (version 16), 5.6 System Columns", url: "https://www.postgresql.org/docs/16/ddl-system-columns.html", used_for: "xmin, xmax, ctid and row versions" }
  - { id: PGVacuum, title: "PostgreSQL documentation (version 16), 24.1 Routine Vacuuming", url: "https://www.postgresql.org/docs/16/routine-vacuuming.html", used_for: "old row versions stay until vacuum" }
  - { id: PGTutorial, title: "PostgreSQL documentation (version 16), 3.4 Transactions", url: "https://www.postgresql.org/docs/16/tutorial-transactions.html", used_for: "all-or-nothing and invisible intermediate states" }
  - { id: PGStats, title: "PostgreSQL documentation (version 16), 28.2 The Cumulative Statistics System: pg_stat_activity", url: "https://www.postgresql.org/docs/16/monitoring-stats.html", used_for: "the state column, idle in transaction, xact_start" }
  - { id: MySQLIso, title: "MySQL 8.0 Reference Manual, 17.7.2.1 Transaction Isolation Levels, and 17.7.2.3 Consistent Nonlocking Reads", url: "https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html", used_for: "InnoDB REPEATABLE READ: snapshot for plain SELECT, locks and current reads for UPDATE and DELETE" }
  - { id: DynamoCond, title: "Amazon DynamoDB Developer Guide, Condition expressions (opened 25 Nov 2026)", url: "https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html", used_for: "a conditional write succeeds only if its condition is true" }
  - { id: HelloTicketmaster, title: "Hello Interview, Design a Ticket Booking Site Like Ticketmaster (published 26 July 2024, modified 15 February 2026; opened 25 Nov 2026)", url: "https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster", used_for: "three ways to hold a seat: a lock, a status with expiry and a cron job, an implicit status; a Redis lock with TTL" }
  - { id: Sagas, title: "Garcia-Molina and Salem, Sagas, SIGMOD 1987", url: "https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf", used_for: "a saga as a sequence of transactions, with compensating transactions to amend a partial execution" }
  - { id: SagaPattern, title: "microservices.io, Pattern: Saga (opened 25 Nov 2026)", url: "https://microservices.io/patterns/data/saga.html", used_for: "choreography and orchestration; compensating transactions; lack of isolation" }
  - { id: MIT5840, title: "MIT 6.5840 (2026) schedule, with lecture notes: Lecture 11 Distributed Transactions and Lecture 12 Spanner", url: "https://pdos.csail.mit.edu/6.824/schedule.html", used_for: "ACID, two-phase locking, optimistic versus pessimistic, two-phase commit, its blocking problem, Spanner's snapshot reads" }
  - { id: AWSReliability, title: "AWS Well-Architected Reliability Pillar, REL05-BP01 Implement graceful degradation", url: "https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_mitigate_interaction_failure_graceful_degradation.html", used_for: "saga pattern for distributed transactions" }
checked: 2026-11-25
---
## In brief

Picture a restaurant with one reservation book and two hosts at two doors. One table is left.

Host A looks at the page. The table is free. Host B looks at the same page. Still free. A writes "Smith, 8 pm". B writes "Jones, 8 pm". Both promised the table. Neither lied. Each looked, then acted, and the book changed in between.

The fix is not to hire faster hosts. The fix is to change the rule: you may only write a name if the line is still empty, and the check and the writing happen as one motion. Whoever does it second finds the line filled and tells the guest, "Sorry, taken."

A database offers exactly this. It also offers something subtler. While one person is writing, everyone else who wants to look at the book gets a frozen photograph of the page as it was when they asked. Nobody waits, and nobody sees a half-written line. The price is that each photograph can be a little out of date, so you must decide which decisions can safely be made from one.

Designing the data side of a service therefore means answering three questions. What are the things, and how are they laid out so that the questions you ask are cheap? Who is allowed to write each fact? And which changes must happen all together or not at all? A seat hold and its record must. A card charge and a seat hold cannot, because the card company has its own book.

Where the analogy breaks: with a paper book, the two hosts would see each other's pen. A database hides concurrent work on purpose, so the dangerous cases are the ones where two people each act on an old photograph. It also lets you pick how strict the photographs are. Stricter is safer and slower, and sometimes it simply refuses your change and asks you to try again.

## 1. Decide who owns each fact

Before choosing tables or isolation levels, decide which service writes each piece of data. In Box Office, the inventory service owns which seat is free, held, or sold. The payment service owns charges. Orders refer to both by ID but do not copy their state.

One owner per fact buys you something specific: all changes to that fact happen in one database, so a transaction there can make them atomic. The moment one operation must change data in two services' databases, you lose that. The MIT distributed-systems notes call the underlying need "distributed transactions = concurrency control + atomic commit" and point out that atomic commit across servers is "a hard problem" [MIT5840]. Section 11 returns to it. Put a "who owns this fact" line in every design document.

## 2. The Box Office data model

Start from the questions the service must answer, then pick the keys and indexes that make each cheap. The core entities come from the requirements of Lecture 1: events, seats, orders and payments. A **hold** is not a table. It is the set of seat rows that carry one `hold_id` and one expiry, which keeps the hold and the seat's state in the same row and therefore in the same atomic update.

| Access pattern | How often | Query | What makes it cheap |
|---|---|---|---|
| List upcoming events | Every browse | By `starts_at`, paginated by cursor (Lecture 2) | Index on `starts_at` |
| Seat map of one event | Every visit, 2 per buyer in a sale | All seats of one event | Primary key `(event_id, seat_id)` clusters one event's seats |
| Hold a seat | 250 per second averaged over a sale's first minute, 500 per second if they come in the first 30 seconds (Lecture 4) | One seat by key, with a guard | Primary key lookup |
| Confirm or release a hold | Once per hold | Seats by `hold_id` | Row already locked by the hold |
| Expired holds, for tidiness | Background | Held seats past their expiry | Partial index on `hold_expires_at` where `status = 'held'` |
| My orders | Rare | By buyer, newest first | Index `(buyer_id, created_at DESC)` |

The PostgreSQL server these blocks need is the one set up in Lecture 2: PostgreSQL 16 on 127.0.0.1, port 48100, superuser `postgres`, trust authentication on the local machine only. The two `initdb` and `pg_ctl` commands are in its section 4.

The module below creates exactly these tables. Every later block in this lecture imports it, so it is printed once. Foreign keys and `CHECK` constraints carry the rules the database can enforce: a seat is `held` if and only if it has an expiry. Keys, constraints and B-tree indexes are the subject of the Database Systems course; here they are used, not taught.

```python
# boxoffice.py: the Box Office schema and two helpers. Every later block in this lecture imports it.
import threading, psycopg

HOST = "host=127.0.0.1 port=48100 user=postgres"

SCHEMA = """
CREATE TABLE events (
    event_id       bigint      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name           text        NOT NULL,
    venue_id       integer     NOT NULL,
    starts_at      timestamptz NOT NULL,
    sale_opens_at  timestamptz NOT NULL
);
CREATE INDEX events_starts_at ON events (starts_at);

CREATE TABLE seats (
    event_id         bigint      NOT NULL REFERENCES events,
    seat_id          integer     NOT NULL,
    price_cents      integer     NOT NULL,
    status           text        NOT NULL DEFAULT 'free' CHECK (status IN ('free', 'held', 'sold')),
    hold_id          uuid,
    holder_id        bigint,
    hold_expires_at  timestamptz,
    order_id         bigint,
    version          integer     NOT NULL DEFAULT 0,
    PRIMARY KEY (event_id, seat_id),
    CHECK ((status = 'held') = (hold_expires_at IS NOT NULL))
);
CREATE INDEX seats_expiring ON seats (hold_expires_at) WHERE status = 'held';

CREATE TABLE orders (
    order_id     bigint      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    buyer_id     bigint      NOT NULL,
    event_id     bigint      NOT NULL REFERENCES events,
    hold_id      uuid        NOT NULL,
    status       text        NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'paid', 'failed', 'refunded')),
    total_cents  integer     NOT NULL,
    created_at   timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX orders_by_buyer ON orders (buyer_id, created_at DESC);

CREATE TABLE payments (
    payment_id     bigint  GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id       bigint  NOT NULL REFERENCES orders,
    processor_ref  text,
    status         text    NOT NULL DEFAULT 'started' CHECK (status IN ('started', 'succeeded', 'failed')),
    amount_cents   integer NOT NULL
);
CREATE INDEX payments_by_order ON payments (order_id);
"""

def connect(db="boxoffice"):
    return psycopg.connect(f"{HOST} dbname={db}", autocommit=True)

def reset(db="boxoffice", events=1, seats=20):
    """Drop and recreate the database, then load `events` events of `seats` seats each."""
    admin = psycopg.connect(f"{HOST} dbname=postgres", autocommit=True)
    admin.execute(f"DROP DATABASE IF EXISTS {db} WITH (FORCE)"); admin.execute(f"CREATE DATABASE {db}")
    c = connect(db); c.execute(SCHEMA)
    c.execute("""INSERT INTO events (name, venue_id, starts_at, sale_opens_at)
                 SELECT 'Event ' || g, 1, now() + g * interval '1 day', now() FROM generate_series(1, %s) g""", (events,))
    c.execute("""INSERT INTO seats (event_id, seat_id, price_cents)
                 SELECT e, s, 3000 + (s %% 10) * 500 FROM generate_series(1, %s) e, generate_series(1, %s) s""", (events, seats))
    c.execute("VACUUM ANALYZE")
    return c

def in_thread(fn, *args):
    """Run fn(*args) in a thread so that a blocked statement does not block the script. join() returns the result or raises."""
    box = {}
    def run():
        try: box["r"] = fn(*args)
        except Exception as e: box["e"] = e
    t = threading.Thread(target=run); t.start()
    def join(timeout=None):
        t.join(timeout)
        if "e" in box: raise box["e"]
        return box.get("r")
    return type("Job", (), {"join": staticmethod(join), "done": staticmethod(lambda: not t.is_alive())})()
```

How big is it, and do the plans use the indexes? This block loads the 50 events of 20,000 seats from Lecture 1 and asks.

```python
from boxoffice import reset

c = reset("boxoffice_big", events=50, seats=20_000)                 # 1,000,000 seat rows
rows = c.execute("SELECT count(*) FROM seats").fetchone()[0]
print(f"{rows:,} rows, {c.execute('SELECT avg(pg_column_size(s.*)) FROM seats s').fetchone()[0]:.0f} bytes of data per row")
for name, rel in [("table", "seats"), ("primary key index", "seats_pkey"), ("expiring index", "seats_expiring")]:
    print(f"  {name:18s} {c.execute('SELECT pg_relation_size(%s)', (rel,)).fetchone()[0] / 1e6:6.1f} MB")
print(f"  {'total':18s} {c.execute('SELECT pg_total_relation_size(%s)', ('seats',)).fetchone()[0] / 1e6:6.1f} MB")

c.execute("UPDATE seats SET status = 'held', hold_expires_at = now() + interval '10 minutes' WHERE event_id = 1 AND seat_id <= 50")
queries = {
    "hold one seat":       "UPDATE seats SET status = 'held' WHERE event_id = 1 AND seat_id = 7 AND status = 'free'",
    "one event's seat map": "SELECT seat_id, status FROM seats WHERE event_id = 1",
    "expired holds":       "SELECT seat_id FROM seats WHERE status = 'held' AND hold_expires_at <= now()",
}
for name, q in queries.items():
    plan = [row[0].strip() for row in c.execute("EXPLAIN (COSTS OFF) " + q)]
    print(f"{name:22s} -> {next(line for line in plan if 'Scan' in line).removeprefix('->').strip()}")
```

Output:

```text
1,000,000 rows, 60 bytes of data per row
  table                68.3 MB
  primary key index    31.6 MB
  expiring index        0.0 MB
  total                99.9 MB
hold one seat          -> Index Scan using seats_pkey on seats
one event's seat map   -> Bitmap Heap Scan on seats
expired holds          -> Index Scan using seats_expiring on seats
```

A million seat rows are 99.9 MB with their indexes, the figure Lecture 1 used. The partial index is empty at the start because no seat is held yet, and it stays small, since only held seats are in it. The hold goes straight to one row through the primary key. The seat map is one bitmap scan over the 20,000 rows of one event, which is why Lecture 4 puts it in a cache.

![[diagram: 03-box-office-schema | The four Box Office tables, their keys, and the partial index. A hold is the set of seats that share one hold_id.]]

**Which store?** Choose by the access pattern and by which operation needs a transaction, not by fashion.

- **Relational (PostgreSQL).** The default for the seats, orders and payments: one place to enforce "at most one holder" with a conditional update, constraints, and multi-row atomic changes. A popular interview breakdown of this same problem asks for a database that supports transactions, and says "anything from MySQL to DynamoDB would be fine choices (just needs ACID properties)" [HelloTicketmaster].
- **Key-value or document store with conditional writes.** Fits if every operation touches one item by key. A seat hold is exactly that, and DynamoDB's condition expressions give the same "write only if" guard: the operation succeeds only if the condition is true [DynamoCond]. What you give up is multi-item atomicity across a hold of several seats, and ad hoc queries.
- **Search engine.** For keyword search over events. It is a derived copy, never the source of truth, and keeping it in step is Lecture 9, sections 7 and 9.
- **Cache.** For the seat map and the event list (Lecture 4), tolerating a slightly old view.
- **Object storage and a log.** For ticket PDFs, and for the stream of changes other systems consume (Lecture 9, sections 2 to 6).

The result: one relational database owns the seats and orders, with a cache and a search index derived from it. The numbers of Lecture 1 say it fits on one machine.

## 3. Transactions and the ACID promise

A **transaction** groups several steps into one all-or-nothing unit whose in-between states other users cannot see [PGTutorial]. It promises four things, usually remembered as ACID [MIT5840]:

- **Atomic:** all of its writes happen, or none do.
- **Consistent:** it obeys the application's rules, such as "a seat has at most one holder." The database enforces only the rules you give it as constraints.
- **Isolated:** concurrent transactions do not interfere. The strict form, **serializable**, means the result equals some one-at-a-time order.
- **Durable:** once committed, the writes survive a crash.

Most bugs in this area come from the gap between reading a value and acting on it: another transaction changes the value in between. Databases close the gap in three ways: one statement does the check and the write together, a consistent snapshot plus rejection of conflicting writes, or locks on rows. The rest of the lecture is those three, in that order.

## 4. Snapshots and row versions

PostgreSQL uses multiversion concurrency control (MVCC). "Each SQL statement sees a snapshot of data (a database version) as it was some time ago, regardless of the current state of the underlying data," and as a result "reading never blocks writing and writing never blocks reading" [PGMVCC]. A transaction at Repeatable Read keeps one snapshot for its whole life; PostgreSQL's Repeatable Read is what other systems call snapshot isolation, and the documentation notes that "some other systems may even offer Repeatable Read and Snapshot Isolation as distinct isolation levels with different behavior" [PGIsolation].

The harness below runs on PostgreSQL 16.2. A reader opens a transaction and counts the seats. A writer then inserts a seat and commits. The reader counts again, at each of the two levels. Then one seat is updated twice, and the row's physical address `ctid` and its creator `xmin` are printed.

```python
from boxoffice import reset, connect

def count_twice(level):
    reset(seats=2)                                   # one event, two seat rows
    reader, writer = connect(), connect()
    reader.execute(f"BEGIN ISOLATION LEVEL {level}")
    first = reader.execute("SELECT count(*) FROM seats").fetchone()[0]
    writer.execute("INSERT INTO seats (event_id, seat_id, price_cents) VALUES (1, 3, 3000)")   # autocommit: committed at once
    second = reader.execute("SELECT count(*) FROM seats").fetchone()[0]
    reader.execute("COMMIT")
    return first, second

print("READ COMMITTED  : first count, second count =", count_twice("READ COMMITTED"))
print("REPEATABLE READ : first count, second count =", count_twice("REPEATABLE READ"))

c = reset(seats=1)                                   # row versions of one seat
prev = None
for label, sql in [("after insert", None), ("holder = 1", "UPDATE seats SET holder_id = 1"), ("holder = 2", "UPDATE seats SET holder_id = 2")]:
    if sql: c.execute(sql)
    xmin, ctid, holder = c.execute("SELECT xmin::text::bigint, ctid, holder_id FROM seats").fetchone()
    print(f"{label:13s} ctid {ctid}  holder {holder}  xmin is new: {xmin != prev}")
    prev = xmin
```

Output:

```text
READ COMMITTED  : first count, second count = (2, 3)
REPEATABLE READ : first count, second count = (2, 2)
after insert  ctid (0,1)  holder None  xmin is new: True
holder = 1    ctid (0,2)  holder 1  xmin is new: True
holder = 2    ctid (0,3)  holder 2  xmin is new: True
```

![[diagram: 03-snapshots | A reader at Repeatable Read keeps its snapshot after a writer commits. A reader at Read Committed sees the new row on its next statement.]]

At Read Committed (the default) the second count was 3: each statement takes a new snapshot. At Repeatable Read it was 2. Neither reader waited for the writer. A row that appears between two reads of the same query is called a **phantom**; this run shows one at Read Committed.

PostgreSQL does not overwrite a row when you update it. Each update creates a new **row version**, and the old one stays in place for transactions that can still see it [PGColumns] [PGVacuum]. Every version carries `xmin`, the ID of the transaction that created it, and `xmax`, the one that deleted or replaced it. A snapshot is a rule for deciding which transaction IDs count as committed when it was taken, and a version is visible if its `xmin` counts and its `xmax` does not; the real rules also handle in-progress and sub-transactions. The output shows the `ctid` moving from `(0,1)` to `(0,2)` to `(0,3)`: each update wrote a new physical version, and the documentation warns that "a row's ctid will change if it is updated", so it must never serve as an identifier [PGColumns].

![[diagram: 03-row-versions | Each update writes a new row version. A reader sees the newest version whose creating transaction was committed when its snapshot was taken.]]

The cost shows up as storage. "An UPDATE or DELETE of a row does not immediately remove the old version of the row," because another transaction may still need it, and `VACUUM` reclaims it later [PGVacuum]. Hot rows that are updated often therefore leave dead versions to clean up, and a transaction that stays open for hours keeps some of them alive. That follows from the rule that a version must stay while "it is still potentially visible to other transactions."

## 5. Check-then-act and the conditional update

The classic bug: read the seat, see it free, then write your name. Two buyers do it at once. The harness runs three versions of the race on one seat.

```python
import time
from boxoffice import reset, connect, in_thread

HOLD_BLIND = "UPDATE seats SET status='held', holder_id=%s, hold_expires_at=now()+interval '10 minutes' WHERE seat_id=1"
HOLD_IF_FREE = HOLD_BLIND + " AND status='free'"

# 1. Check, then act: both read "free", both write.
reset(seats=1); alice, bob = connect(), connect()
saw = [x.execute("SELECT status FROM seats WHERE seat_id=1").fetchone()[0] for x in (alice, bob)]
alice.execute(HOLD_BLIND, (1,)); bob.execute(HOLD_BLIND, (2,))
print("check-then-act   : both saw", saw, "-> final holder", alice.execute("SELECT holder_id FROM seats").fetchone()[0])

# 2. One conditional statement. Alice's transaction is open when Bob's statement arrives.
reset(seats=1); alice, bob = connect(), connect()
alice.execute("BEGIN"); a_rows = alice.execute(HOLD_IF_FREE, (1,)).rowcount
bob_job = in_thread(lambda: bob.execute(HOLD_IF_FREE, (2,)).rowcount)       # blocks on Alice's row lock
time.sleep(0.5)
print("conditional      : Bob finished while Alice was uncommitted?", bob_job.done())
alice.execute("COMMIT")
print(f"                   Alice updated {a_rows} row, Bob updated {bob_job.join()} rows, holder", alice.execute("SELECT holder_id FROM seats").fetchone()[0])

# 3. The same idea with a version column, checked by the application (optimistic).
reset(seats=1); alice, bob = connect(), connect()
v = [x.execute("SELECT version FROM seats WHERE seat_id=1").fetchone()[0] for x in (alice, bob)]
SQL = "UPDATE seats SET holder_id=%s, version=version+1 WHERE seat_id=1 AND version=%s"
print("version column   : Alice", alice.execute(SQL, (1, v[0])).rowcount, "row, Bob", bob.execute(SQL, (2, v[1])).rowcount, "rows")
```

Output:

```text
check-then-act   : both saw ['free', 'free'] -> final holder 2
conditional      : Bob finished while Alice was uncommitted? False
                   Alice updated 1 row, Bob updated 0 rows, holder 1
version column   : Alice 1 row, Bob 0 rows
```

![[diagram: 03-lost-update | Left, two buyers read the seat and both write, so the last write wins. Right, one conditional update lets exactly one buyer succeed.]]

In the first version both buyers read "free", both write, and Bob's write silently replaces Alice's: both were told they got the seat. In the second, the check and the write are one statement, `UPDATE ... WHERE status = 'free'`. While Alice's transaction is open, Bob's statement waits on her row lock. When she commits, PostgreSQL re-checks the condition on the new version of the row, and Bob's statement matches nothing. Alice's update reported 1 row, Bob's 0, and Bob's code reads the row count and tells him the seat is taken. The invariant lives in the statement, so no retry and no explicit lock is needed.

The third version is the form most application code uses, **optimistic locking** with a version column: read the version, and write only `WHERE version = $read_version`. A stale writer matches zero rows. It works at any isolation level and across systems that offer a conditional write, at the price that the application must check the row count and decide what to do.

> **Common mistake.** Putting the read and the write in the same transaction does not fix this at Read Committed. The transaction groups the steps, but each statement still sees the world as of its own start. Check the row count, not an earlier read.

## 6. Holding a seat with an expiry

A hold must not last forever: a buyer who closes the tab must give the seat back. There are three designs. A long lock held while the buyer decides blocks the row and leaves a lock in an uncertain state if the application crashes. A status with an expiry time plus a cron job that resets expired holds works, but the seat stays unavailable for the lag between the expiry and the job's next run. The third records the status and the expiry on the row and treats an expired hold as free inside the statement itself; that is the one a popular breakdown of this problem calls the "great" solution [HelloTicketmaster]. Box Office uses it.

```python
import time, uuid
from boxoffice import reset, connect, in_thread

HOLD = """UPDATE seats SET status = 'held', holder_id = %(buyer)s, hold_id = %(hold)s,
                 hold_expires_at = now() + make_interval(secs => %(secs)s), version = version + 1
         WHERE event_id = 1 AND seat_id = %(seat)s
           AND (status = 'free' OR (status = 'held' AND hold_expires_at <= now()))"""
CONFIRM = """UPDATE seats SET status = 'sold', order_id = %(order)s, hold_expires_at = NULL, version = version + 1
             WHERE event_id = 1 AND seat_id = %(seat)s AND status = 'held' AND hold_id = %(hold)s"""
SWEEP = """UPDATE seats SET status = 'free', holder_id = NULL, hold_id = NULL, hold_expires_at = NULL
           WHERE status = 'held' AND hold_expires_at <= now()"""

c = reset(seats=4)
def hold(conn, buyer, seat, secs=2):
    h = uuid.uuid4()
    return h, conn.execute(HOLD, {"buyer": buyer, "hold": h, "seat": seat, "secs": secs}).rowcount

a_hold, n = hold(c, buyer=1, seat=1); print("Alice holds seat 1 for 2 s:", n, "row")
_, n = hold(c, buyer=2, seat=1);      print("Bob tries at once         :", n, "rows")
time.sleep(2.2)                                      # no sweeper has run
b_hold, n = hold(c, buyer=2, seat=1); print("Bob after the expiry      :", n, "row   (no sweeper involved)")
print("Alice confirms her old hold:", c.execute(CONFIRM, {"order": 10, "seat": 1, "hold": a_hold}).rowcount, "rows")
print("Bob confirms              :", c.execute(CONFIRM, {"order": 11, "seat": 1, "hold": b_hold}).rowcount, "row")

c_hold, _ = hold(c, buyer=3, seat=2, secs=1); time.sleep(1.2)
print("Carol confirms late, seat untouched:", c.execute(CONFIRM, {"order": 12, "seat": 2, "hold": c_hold}).rowcount, "row (policy: still hers)")

hold(c, buyer=4, seat=3, secs=1); time.sleep(1.2)
print("sweeper frees", c.execute(SWEEP).rowcount, "expired hold; seat 3 is now:", c.execute("SELECT status FROM seats WHERE seat_id = 3").fetchone()[0])

conns = [connect() for _ in range(20)]               # twenty buyers race for seat 4
jobs = [in_thread(lambda k=k: hold(conns[k], buyer=100 + k, seat=4, secs=60)[1]) for k in range(20)]
print("20 buyers race for seat 4: winners =", sum(j.join() for j in jobs))
```

Output:

```text
Alice holds seat 1 for 2 s: 1 row
Bob tries at once         : 0 rows
Bob after the expiry      : 1 row   (no sweeper involved)
Alice confirms her old hold: 0 rows
Bob confirms              : 1 row
Carol confirms late, seat untouched: 1 row (policy: still hers)
sweeper frees 1 expired hold; seat 3 is now: free
20 buyers race for seat 4: winners = 1
```

![[diagram: 03-seat-life | A seat is free, held or sold. The hold statement treats a held seat whose expiry has passed as free, so no background job is needed for correctness.]]

The hold statement's guard is `status = 'free' OR (status = 'held' AND hold_expires_at <= now())`. Read the output. Alice's hold blocks Bob while it lasts. After 2 seconds and with no sweeper running, Bob's identical statement succeeds. Alice's confirm of her old hold matches nothing, because the seat now carries Bob's `hold_id`: her application must tell her the hold is lost. Carol's confirm after an expiry succeeds when nobody has taken the seat; that is a policy, chosen here because refusing a buyer who is still the only claimant helps no one. The sweeper is only tidiness: it keeps the "expired holds" query and the seat counts clean. Twenty buyers racing for one seat produce exactly one winner, with no retry and no lock in the application.

Two limits follow. The expiry compares `hold_expires_at` with the database server's clock, so only one clock matters, but a hold's remaining time shown to the user must come from the server, not from the browser. And the guard needs the seat count query to apply the same condition, or the number of free seats will lag the truth.

## 7. Isolation levels and their anomalies

PostgreSQL implements three distinct levels, and its table of what is allowed is worth memorizing [PGIsolation]:

| Level | Dirty read | Non-repeatable read | Phantom read | Serialization anomaly |
|---|---|---|---|---|
| Read Committed (default) | No | Possible | Possible | Possible |
| Repeatable Read | No | No | No (in PostgreSQL) | Possible |
| Serializable | No | No | No | No |

A **non-repeatable read** is the same row read twice with a different value. This run shows it, then shows Repeatable Read's first-updater-wins rule, then the documentation's example of an inconsistent snapshot at Read Committed.

```python
import time, psycopg
from boxoffice import reset, connect, in_thread

# Non-repeatable read: the same query twice in one transaction, with a commit in between.
c = reset(seats=1); reader, writer = connect(), connect()
for level in ("READ COMMITTED", "REPEATABLE READ"):
    c.execute("UPDATE seats SET price_cents = 3000")
    reader.execute(f"BEGIN ISOLATION LEVEL {level}")
    first = reader.execute("SELECT price_cents FROM seats").fetchone()[0]
    writer.execute("UPDATE seats SET price_cents = 9900")
    second = reader.execute("SELECT price_cents FROM seats").fetchone()[0]
    reader.execute("COMMIT")
    print(f"{level:15s}: price read twice = {first}, {second}")

# Repeatable Read refuses to overwrite a row that changed after its snapshot (first updater wins).
HOLD_IF_FREE = "UPDATE seats SET status='held', holder_id=%s, hold_expires_at=now()+interval '10 minutes' WHERE seat_id=1 AND status='free'"
c = reset(seats=1); alice, bob = connect(), connect()
for who in (alice, bob):
    who.execute("BEGIN ISOLATION LEVEL REPEATABLE READ"); who.execute("SELECT status FROM seats")
alice.execute(HOLD_IF_FREE, (1,)); alice.execute("COMMIT")
try:
    bob.execute(HOLD_IF_FREE, (2,))
except psycopg.errors.SerializationFailure as e:
    print("Bob:", e.sqlstate, e.diag.message_primary); bob.execute("ROLLBACK")
bob.execute("BEGIN ISOLATION LEVEL REPEATABLE READ")
print("Bob retries the whole transaction: rows updated =", bob.execute(HOLD_IF_FREE, (2,)).rowcount); bob.execute("COMMIT")

# Read Committed and an UPDATE that changes what another statement's WHERE clause matches.
c = reset(seats=1); c.execute("CREATE TABLE website (hits int)"); c.execute("INSERT INTO website VALUES (9), (10)")
a, b = connect(), connect()
a.execute("BEGIN"); a.execute("UPDATE website SET hits = hits + 1")             # 9 -> 10, 10 -> 11, uncommitted
job = in_thread(lambda: b.execute("DELETE FROM website WHERE hits = 10").rowcount)   # waits for A
time.sleep(0.5); a.execute("COMMIT")
print("DELETE ... WHERE hits = 10 removed", job.join(), "rows; table now", [r[0] for r in c.execute("SELECT hits FROM website ORDER BY hits")])
```

Output:

```text
READ COMMITTED : price read twice = 3000, 9900
REPEATABLE READ: price read twice = 3000, 3000
Bob: 40001 could not serialize access due to concurrent update
Bob retries the whole transaction: rows updated = 0
DELETE ... WHERE hits = 10 removed 0 rows; table now [10, 11]
```

At Read Committed the price read twice was 3000 then 9900; at Repeatable Read, 3000 twice. At Repeatable Read a transaction that tries to modify a row changed by a concurrent, already committed transaction fails with SQLSTATE 40001, and the documentation says the application "should abort the current transaction and retry the whole transaction from the beginning" [PGIsolation]. Bob's rerun sees Alice's committed hold and updates nothing. The last part is the documentation's `website` example: at Read Committed "it is possible for an updating command to see an inconsistent snapshot" [PGIsolation]. The DELETE waited for the UPDATE, then found that no row had `hits = 10` any more, though a row with 10 existed before and after. The documentation calls Read Committed "unsuitable" for commands with complex search conditions.

**The names do not travel.** Everything above is PostgreSQL. A reader who learns "Repeatable Read raises a serialization error on a concurrent update" and says it in an interview with a MySQL shop is wrong. In MySQL 8's InnoDB, `REPEATABLE READ` is the default and plain `SELECT`s read the snapshot of the first read. But the manual says: "The snapshot of the database state applies to SELECT statements within a transaction, not necessarily to DML statements." An `UPDATE` or `DELETE` in another repeatable-read transaction can affect rows that were just committed, and statements that lock use record, gap and next-key locks [MySQLIso]. So InnoDB's Bob would not get an error; I expect his conditional update to see Alice's committed row and match nothing (my inference from the manual; I did not run MySQL). The same level name gives different behavior. Say the engine in every claim, and reread the documentation when you move between databases.

## 8. Contention: retry, lock, or change the model

What does contention cost? Eight threads each add 1 to the same counter 100 times, 800 increments in all, with six strategies on one hot row or eight rows. The `run_tx` wrapper is the retry loop that Repeatable Read requires: roll back on 40001 and run the whole transaction again.

```python
import random, threading, time, psycopg
from boxoffice import reset, connect

def run_tx(conn, fn, level="REPEATABLE READ", attempts=None):
    """Run fn in a transaction; on a serialization failure roll back and run it again. Returns the retries used."""
    n = 0
    while attempts is None or n < attempts:
        n += 1
        try:
            conn.execute(f"BEGIN ISOLATION LEVEL {level}")
            fn(conn)
            conn.execute("COMMIT")
            return n - 1
        except psycopg.errors.SerializationFailure:      # SQLSTATE 40001
            conn.execute("ROLLBACK")
    raise RuntimeError("gave up after retries")

def read_then_write(conn):
    n = conn.execute("SELECT n FROM counter WHERE id = 0").fetchone()[0]
    conn.execute("UPDATE counter SET n = %s WHERE id = 0", (n + 1,))

def lock_then_write(conn):
    n = conn.execute("SELECT n FROM counter WHERE id = 0 FOR UPDATE").fetchone()[0]
    conn.execute("UPDATE counter SET n = %s WHERE id = 0", (n + 1,))

def worker(kind, stats):
    conn = connect()
    for _ in range(100):
        try:
            if kind == "atomic":      conn.execute("UPDATE counter SET n = n + 1 WHERE id = 0")
            elif kind == "8 rows":    conn.execute("UPDATE counter SET n = n + 1 WHERE id = %s", (random.randrange(8),))
            elif kind == "rc":        run_tx(conn, read_then_write, "READ COMMITTED")
            elif kind == "rr retry":  stats["retries"] += run_tx(conn, read_then_write)
            elif kind == "rr 5 tries": stats["retries"] += run_tx(conn, read_then_write, attempts=5)
            elif kind == "for update": run_tx(conn, lock_then_write, "READ COMMITTED")
        except RuntimeError:
            stats["gave up"] += 1

print("strategy      final count (800 increments)  retries  gave up  seconds")
for kind in ("atomic", "8 rows", "rc", "rr retry", "rr 5 tries", "for update"):
    c = reset(seats=1)
    c.execute("CREATE TABLE counter (id int PRIMARY KEY, n int)"); c.execute("INSERT INTO counter SELECT g, 0 FROM generate_series(0, 7) g")
    stats = {"retries": 0, "gave up": 0}
    threads = [threading.Thread(target=worker, args=(kind, stats)) for _ in range(8)]
    t0 = time.perf_counter(); [t.start() for t in threads]; [t.join() for t in threads]
    final = c.execute("SELECT sum(n) FROM counter").fetchone()[0]
    print(f"{kind:12s} {final:>10}                {stats['retries']:>9,} {stats['gave up']:>8} {time.perf_counter() - t0:8.2f}")

# General admission: a counter guarded in the WHERE clause. 500 tickets, 800 attempts from 8 threads.
c = reset(seats=1)
c.execute("CREATE TABLE ev (id int PRIMARY KEY, available int)"); c.execute("INSERT INTO ev VALUES (1, 500)")
sold = []
def buy_tickets():
    conn = connect()
    for _ in range(100):
        sold.append(conn.execute("UPDATE ev SET available = available - 1 WHERE id = 1 AND available > 0").rowcount)
threads = [threading.Thread(target=buy_tickets) for _ in range(8)]
[t.start() for t in threads]; [t.join() for t in threads]
print(f"general admission: {sum(sold)} sold, {len(sold) - sum(sold)} rejected, available = {c.execute('SELECT available FROM ev').fetchone()[0]}")
```

Output (one run; counts, retries and times vary between runs and machines):

```text
strategy      final count (800 increments)  retries  gave up  seconds
atomic              800                        0        0     0.16
8 rows              800                        0        0     0.10
rc                  136                        0        0     0.23
rr retry            800                      414        0     0.78
rr 5 tries          568                      194      232     0.64
for update          800                        0        0     0.30
general admission: 500 sold, 300 rejected, available = 0
```

![[diagram: 03-counter-strategies | Final count out of 800 increments by strategy on one hot row, from one run; the counts and retries vary between runs. Only the unprotected read-modify-write and the retry loop with a small limit lose increments.]]

The atomic `SET n = n + 1` and `SELECT ... FOR UPDATE` always end at 800. The unprotected read-then-write at Read Committed lost most of the increments and reported no error at all. Repeatable Read with an unlimited retry loop was correct but paid in retries, hundreds in this run, each one a whole transaction run again. With `attempts=5` on this hot row many increments gave up, so a retry limit must be chosen against the conflict rate, and giving up must be a visible result, not a silent one. Spreading the counter over 8 rows was as fast or a little faster than the single atomic update in my runs; at this size the difference is within run-to-run noise, and it grows with the number of writers, because buyers of different rows no longer collide. The MIT notes name the trade: pessimistic control (locks) "is faster if conflicts are frequent", optimistic control (check at commit, retry on conflict) "is faster if conflicts are rare" [MIT5840]. A hot row is the frequent-conflict case.

When you want blocking instead of retry, `SELECT ... FOR UPDATE` locks the rows it returns, preventing other transactions from locking, modifying, or deleting them until yours ends [PGLocking]. A useful variant is `SKIP LOCKED`: for "give me any free seat", a buyer who finds seat 1 locked takes seat 2 instead of waiting. The manual warns that skipping locked rows "provides an inconsistent view of the data, so this is not suitable for general purpose work, but can be used to avoid lock contention with multiple consumers accessing a queue-like table" [PGSelect]. Locks bring deadlocks: two transactions each hold a lock the other wants. PostgreSQL "automatically detects deadlock situations and resolves them by aborting one of the transactions" [PGLocking]. The same run shows both.

```python
import time, psycopg
from boxoffice import reset, connect, in_thread

c = reset(seats=3)
# SKIP LOCKED: a second buyer who wants "any free seat" does not wait behind the first.
a, b = connect(), connect()
FREE = "SELECT seat_id FROM seats WHERE status = 'free' ORDER BY seat_id LIMIT 1 FOR UPDATE SKIP LOCKED"
a.execute("BEGIN"); first = a.execute(FREE).fetchone()[0]
t0 = time.perf_counter(); b.execute("BEGIN"); second = b.execute(FREE).fetchone()[0]
assert time.perf_counter() - t0 < 0.5
print(f"SKIP LOCKED: A locked seat {first}; B got seat {second} straight away")
a.execute("ROLLBACK"); b.execute("ROLLBACK")

# Deadlock: two transactions update seats 1 and 2 in opposite orders. One is aborted.
a.execute("BEGIN"); b.execute("BEGIN")
a.execute("UPDATE seats SET price_cents = 1 WHERE seat_id = 1"); b.execute("UPDATE seats SET price_cents = 1 WHERE seat_id = 2")
job = in_thread(lambda: b.execute("UPDATE seats SET price_cents = 1 WHERE seat_id = 1"))   # B waits for A
time.sleep(0.5)
outcome = {}
try:
    a.execute("UPDATE seats SET price_cents = 1 WHERE seat_id = 2"); a.execute("COMMIT"); outcome["A"] = "committed"   # A waits for B: a cycle
except psycopg.errors.DeadlockDetected as e:
    a.execute("ROLLBACK"); outcome["A"] = e.sqlstate
try:
    job.join(); b.execute("COMMIT"); outcome["B"] = "committed"
except psycopg.errors.DeadlockDetected as e:
    b.execute("ROLLBACK"); outcome["B"] = e.sqlstate
print("deadlock: the two outcomes were", sorted(outcome.values()), "(which one is aborted is not predictable)")

# Sequences are not transactional: a rolled-back insert still uses up its number.
c.execute("CREATE TABLE invoices (invoice_no bigint GENERATED ALWAYS AS IDENTITY, note text)")
a.execute("BEGIN"); a.execute("INSERT INTO invoices (note) VALUES ('rolled back')"); a.execute("ROLLBACK")
print("next invoice number after a rollback:", c.execute("INSERT INTO invoices (note) VALUES ('kept') RETURNING invoice_no").fetchone()[0])

# A forgotten transaction: what to look at.
a.execute("BEGIN"); a.execute("SELECT 1"); time.sleep(0.2)
print(c.execute("SELECT state FROM pg_stat_activity WHERE state = 'idle in transaction' AND datname = 'boxoffice'").fetchall())
a.execute("ROLLBACK")
```

Output:

```text
SKIP LOCKED: A locked seat 1; B got seat 2 straight away
deadlock: the two outcomes were ['40P01', 'committed'] (which one is aborted is not predictable)
next invoice number after a rollback: 2
[('idle in transaction',)]
```

The documentation says which transaction is aborted "is difficult to predict and should not be relied upon", and advises acquiring locks "in a consistent order" and retrying when you cannot guarantee it [PGLocking]. For Box Office, sort the seat IDs before locking a group of seats. Deadlocks can come from the row locks that ordinary updates take, not only from explicit ones, and the same page warns against holding a transaction open "while waiting for user input" [PGLocking], which is why section 6 keeps a hold on the row and not in an open transaction. The data model decides where conflicts happen. If you cannot afford a hot row, change the model before reaching for a stronger isolation level: per-seat rows spread contention, because only buyers of the same seat collide, but they turn "how many are left?" into a count over many rows. For general admission, a counter guarded in the `WHERE` clause (`UPDATE ev SET available = available - 1 WHERE id = 1 AND available > 0`) sells exactly the stock with no retries: in the last line of the output above, 500 tickets and 800 attempts from 8 threads gave 500 sold, 300 rejected and `available` ending at 0. It is a hot row by construction.

## 9. Serializable in practice

A rule that spans rows, such as "a buyer may hold at most 4 seats," is not protected by a row-level conflict check, because two transactions write different rows. Carol holds 3 seats; two transactions each count 3 and each add one.

```python
import psycopg
from boxoffice import reset, connect

HOLD = "UPDATE seats SET status='held', holder_id=7, hold_expires_at=now()+interval '10 minutes' WHERE seat_id = %s"
COUNT = "SELECT count(*) FROM seats WHERE holder_id = 7 AND status = 'held'"

def carol(level):
    """Rule: a buyer may hold at most 4 seats. Carol holds 3; two transactions each add one."""
    c = reset(seats=6)
    c.execute("UPDATE seats SET status='held', holder_id=7, hold_expires_at=now()+interval '10 minutes' WHERE seat_id <= 3")
    t1, t2 = connect(), connect()
    for t in (t1, t2):
        t.execute(f"BEGIN ISOLATION LEVEL {level}")
        assert t.execute(COUNT).fetchone()[0] == 3          # both see 3, so both think one more is allowed
    t1.execute(HOLD, (4,)); t2.execute(HOLD, (5,))
    outcome = []
    for t in (t1, t2):
        try:
            t.execute("COMMIT"); outcome.append("commit")
        except psycopg.errors.SerializationFailure as e:
            t.execute("ROLLBACK"); outcome.append(f"{e.sqlstate} {e.diag.message_primary}")
    return outcome, c.execute(COUNT).fetchone()[0]

for level in ("REPEATABLE READ", "SERIALIZABLE"):
    outcome, held = carol(level)
    print(f"{level:15s}: {outcome}; Carol holds {held}")
```

Output:

```text
REPEATABLE READ: ['commit', 'commit']; Carol holds 5
SERIALIZABLE   : ['commit', '40001 could not serialize access due to read/write dependencies among transactions']; Carol holds 4
```

At Repeatable Read both commit and Carol holds 5. This is **write skew**: each transaction acted on its own snapshot and together they broke a rule neither broke alone. The documentation warns that enforcing business rules at this level "is not likely to work correctly without careful use of explicit locks" [PGIsolation]. At Serializable, PostgreSQL adds monitoring "for conditions which could make execution of a concurrent set of serializable transactions behave in a manner inconsistent with all possible serial (one at a time) executions", using **predicate locks** that "do not cause any blocking and therefore can not play any part in causing a deadlock" [PGIsolation]. The second commit fails with 40001, and Carol holds 4.

What it costs, from the documentation [PGIsolation]:

- **Retry everything.** A serialization failure can occur at commit time, and data read in a transaction should "not be considered valid until the transaction which read it has successfully committed".
- **Expect failures that serial execution would not raise.** The manual says "it is possible to see unique constraint violations caused by conflicts with overlapping Serializable transactions even after explicitly checking that the key isn't present." Tracking can be coarsened under memory pressure, and "a sequential scan will always necessitate a relation-level predicate lock", so queries that scan conflict more often.
- **Declare read-only transactions** `READ ONLY`, which lets the system release tracking early.
- **Budget retries** into your latency numbers from Lecture 1.

The documentation also makes the case for the price: consistent use of Serializable can simplify development. The alternative fix for Carol is to lock the buyer's row first, which serializes that buyer's holds without a global level.

## 10. Choosing a level per operation

Do not pick one isolation level for a whole service. Choose per operation, by what a wrong answer costs, and write the choice next to the operation.

| Operation | Risk | Choice |
|---|---|---|
| Browse seat map | A slightly old view is harmless | Read Committed, or a cache |
| Hold one seat | Two buyers get one seat | One conditional update, so no retry is needed |
| Limit of 4 holds per buyer | Write skew across rows | Serializable with retry, or lock the buyer's row first |
| Nightly sales report | Needs one consistent view | Repeatable Read, `READ ONLY` |
| Invoice numbers without gaps | Sequences leave gaps | A counter row updated in the same transaction |

On the last row: the documentation notes that changes to a sequence "are immediately visible to all other transactions and are not rolled back if the transaction that made the changes aborts" [PGIsolation]. The run in section 8 showed it: an insert that was rolled back still used its number, and the next insert got 2. Gapless numbers need a counter row updated inside the same transaction, which makes that row a serialization point. The cheapest choice that stops the specific bad outcome is usually right. Moving everything to Serializable costs retries everywhere, so reserve it for the operations whose rules span rows.

## 11. Across services: two-phase commit, sagas, and reconciliation

A transaction boundary should enclose what must be atomic and nothing else. For a hold, that is the seat update and the order row. It must not enclose the card charge. A card processor cannot be rolled back with your database, and a charge inside an open transaction holds locks for as long as the processor takes to answer.

![[diagram: 03-transaction-boundary | Two short local transactions surround an external charge. A failed charge triggers an undo step, and an expiry covers a crash.]]

**Two-phase commit** would make all three steps atomic, at a price. A coordinator sends PREPARE, participants write state to disk and vote, then a COMMIT or ABORT follows. A participant that voted YES must "block": wait for the coordinator's decision, holding its locks. It cannot abort alone, since the coordinator may have told others to commit, and it cannot commit alone, since another participant may have voted NO. A coordinator crash "can cause indefinite blocking, WITH LOCKS HELD", so it is "usually used only in a single small domain". The MIT notes stress that "Raft and two-phase commit solve different problems": replication gives availability, while 2PC makes all participants do their part [MIT5840]. Spanner combines them, replicating the coordinator so that its crash no longer blocks, and keeps read-only transactions lock-free with snapshot reads; atomic commit across machines is possible and expensive, and most designs avoid needing it.

A **saga** is the usual alternative. In the original paper, a long transaction is written as a sequence of transactions that can be interleaved with others, and the system guarantees that either all of them complete or **compensating transactions** are run to amend a partial execution [Sagas]. The AWS guidance names the pattern: "to roll back previous operations in case a later operation of the same transaction fails" [AWSReliability]. Two ways to coordinate it: **orchestration**, where one orchestrator tells each participant what to run, and **choreography**, where each local transaction publishes an event that triggers the next [SagaPattern]. The cost, which the same source lists, is lack of isolation: other transactions see the intermediate states [SagaPattern]. For Box Office the intermediate state is "held, unpaid". Design for it: show "held for 10 minutes", and let the hold be the **semantic lock**, meaning a status that marks the seat as in progress, so that no other buyer takes it while the saga runs.

The details decide whether a saga is correct, and they are the ones that fail in production:

- **Compensations are retried, so they must be idempotent.** Releasing a hold by `hold_id` twice is harmless; refunding twice is not unless the refund carries a key (Lecture 2).
- **The crash between steps needs a reconciliation job.** The state "charged, not yet confirmed" is the worst one: the money has moved and the seat is not yet ours. A job reads the orders still pending, asks the processor whether each was charged, and either finishes or undoes it.
- **An expiry covers the paths that forget to undo.** If the service dies, the hold expires by itself (section 6), and the reconciliation job decides what to do with a charge whose hold was lost.

This is a small orchestrated saga for Box Office: hold and order in one local transaction, charge with a key, then confirm. A decline triggers the compensation. Two crashes happen after the charge; in one the hold is still valid, in the other it expired and another buyer took the seat.

```python
import uuid
from boxoffice import reset

class Crash(Exception): pass
class Declined(Exception): pass

class Processor:                                      # not ours: its charges and refunds are keyed, so repeating them is harmless
    def __init__(self): self.charges, self.refunds = {}, set()
    def charge(self, key, amount, decline=False):
        if decline: raise Declined()
        return self.charges.setdefault(key, amount)
    def refund(self, key): self.refunds.add(key)

HOLD = """UPDATE seats SET status='held', holder_id=%s, hold_id=%s, hold_expires_at=now()+make_interval(secs => %s)
          WHERE event_id=1 AND seat_id=%s AND (status='free' OR (status='held' AND hold_expires_at <= now()))"""
CONFIRM = "UPDATE seats SET status='sold', order_id=%s, hold_expires_at=NULL WHERE hold_id=%s AND status='held'"
RELEASE = "UPDATE seats SET status='free', holder_id=NULL, hold_id=NULL, hold_expires_at=NULL WHERE hold_id=%s"

def buy(c, proc, buyer, seat, fail=None, hold_secs=600):
    hold = uuid.uuid4()
    with c.transaction():                              # step 1, local: the hold and the pending order commit together
        assert c.execute(HOLD, (buyer, hold, hold_secs, seat)).rowcount == 1
        order = c.execute("INSERT INTO orders (buyer_id, event_id, hold_id, total_cents) VALUES (%s, 1, %s, 3000) RETURNING order_id", (buyer, hold)).fetchone()[0]
    try:
        proc.charge(f"order-{order}", 3000, decline=(fail == "decline"))     # step 2, foreign: charged with our key
        if fail == "crash": raise Crash()
    except Declined:                                   # compensation for step 1: release the hold
        c.execute(RELEASE, (hold,)); c.execute("UPDATE orders SET status='failed' WHERE order_id=%s", (order,))
        return order
    c.execute(CONFIRM, (order, hold)); c.execute("UPDATE orders SET status='paid' WHERE order_id=%s", (order,))   # step 3, local
    return order

def reconcile(c, proc):                                # finds orders stuck between steps 2 and 3 and finishes or undoes them
    for order, hold in c.execute("SELECT order_id, hold_id FROM orders WHERE status = 'pending'").fetchall():
        if f"order-{order}" in proc.charges:
            if c.execute(CONFIRM, (order, hold)).rowcount > 0:
                c.execute("UPDATE orders SET status='paid' WHERE order_id=%s", (order,))
            else:                                      # the hold was lost to someone else: give the money back
                proc.refund(f"order-{order}"); c.execute("UPDATE orders SET status='refunded' WHERE order_id=%s", (order,))
        else:
            c.execute(RELEASE, (hold,)); c.execute("UPDATE orders SET status='failed' WHERE order_id=%s", (order,))

c, proc = reset(seats=5), Processor()
buy(c, proc, 1, seat=1)                                # success
buy(c, proc, 2, seat=2, fail="decline")                # card declined
try: buy(c, proc, 3, seat=3, fail="crash")             # dies after the charge: hold still valid
except Crash: pass
try: buy(c, proc, 4, seat=4, fail="crash", hold_secs=0)   # dies after the charge, and the hold expires at once
except Crash: pass
c.execute("UPDATE seats SET status='held', holder_id=99, hold_id=gen_random_uuid(), hold_expires_at=now()+interval '10 minutes' WHERE seat_id=4")   # another buyer takes seat 4
for run in (1, 2):
    reconcile(c, proc)
    print(f"after reconcile #{run}:", c.execute("SELECT buyer_id, status FROM orders ORDER BY 1").fetchall(), c.execute("SELECT seat_id, status FROM seats ORDER BY 1").fetchall(),
          "refunds:", sorted(proc.refunds))
```

Output:

```text
after reconcile #1: [(1, 'paid'), (2, 'failed'), (3, 'paid'), (4, 'refunded')] [(1, 'sold'), (2, 'free'), (3, 'sold'), (4, 'held'), (5, 'free')] refunds: ['order-4']
after reconcile #2: [(1, 'paid'), (2, 'failed'), (3, 'paid'), (4, 'refunded')] [(1, 'sold'), (2, 'free'), (3, 'sold'), (4, 'held'), (5, 'free')] refunds: ['order-4']
```

Buyer 1 succeeded. Buyer 2's card was declined, so the compensation released the hold: seat 2 is free and the order failed. Buyer 3 was charged and the service died before the confirm; reconciliation found the order pending and the charge present, the hold was still hers, and it confirmed. Buyer 4 was charged, the hold expired, and another buyer took seat 4, so reconciliation could not confirm and refunded `order-4`. The second reconcile changed nothing: it is idempotent. The processor here is a toy with keyed charges and refunds; a real one needs its own keys and a lookup, as in Lecture 2. Stop the server with `pg_ctl -D pgdata stop`.

## 12. The dual write, and where it is solved

One more boundary hides in plain sight. When the seat is marked sold, other systems must hear about it: the receipt email, the search index, the cache. The naive code commits to the database and then publishes a message. That is a **dual write**, two systems changed with no shared transaction. If the service crashes between the commit and the publish, the event is lost and the email never goes. If it publishes first and the commit then fails, the world hears about a sale that did not happen. Putting the publish inside the open database transaction does not help; the broker cannot be rolled back with it. The remedies, the transactional outbox and change data capture, are the subject of Lecture 9 (sections 5 and 6). Whenever a commit must cause a message, plan for one of them.

## Worked example

Box Office has one seat left and two buyers click at the same moment. Everything below ran on PostgreSQL 16.2.

1. **Check, then write at Read Committed.** Both read "free". Both write. Final holder: Bob. Two confirmations for one seat.
2. **Conditional update.** `UPDATE ... WHERE status = 'free'`. Alice: 1 row. Bob: 0 rows, after waiting for her commit. Final holder: Alice.
3. **Repeatable Read.** Bob's update fails with 40001 and his rerun sees Alice's hold.
4. **A rule across rows.** At Repeatable Read Carol holds 5 seats. At Serializable the second transaction fails and she holds 4.
5. **How often would the race hit?** Suppose 15,000 buyers pick uniformly among 500 seats in one minute, and the gap between reading a seat and writing it is 40 ms. Each seat sees about 0.5 requests per second. The count of requests that reach a seat in a short window follows a Poisson distribution, so the chance that at least one more arrives inside the first buyer's window of $t = 0.04$ s is $1 - e^{-\lambda t}$ with $\lambda = 0.5$ per second. That is 1.98%. Over 500 seats, about 9.9 seats are double-sold. The simulation draws 2,000 sales of 15,000 random buyers.

```python
import math
import numpy as np

seats, buyers, secs, gap = 500, 15_000, 60, 0.040            # 15,000 buyers pick uniformly among 500 seats in one minute
rate = buyers / seats / secs                                  # requests per second per seat
p = 1 - math.exp(-rate * gap)                                 # Poisson: P(at least one more request inside one 40 ms window)
print(f"requests per seat per second {rate:.2f}; window 40 ms; p = 1 - exp(-{rate * gap:.3f}) = {p:.2%}; expected double-sold seats {seats * p:.1f}")

rng = np.random.default_rng(3)
def double_sold():
    seat = rng.integers(0, seats, buyers); t = rng.uniform(0, secs, buyers)
    order = np.lexsort((t, seat)); seat, t = seat[order], t[order]
    first = np.r_[True, seat[1:] != seat[:-1]]                # the first buyer to read each seat
    close_first = first[:-1] & (seat[1:] == seat[:-1]) & ((t[1:] - t[:-1]) < gap)
    return int(close_first.sum())
runs = [double_sold() for _ in range(2_000)]
print(f"simulated sales: mean {np.mean(runs):.1f} double-sold seats, standard deviation {np.std(runs):.1f}, first sale {runs[0]}")
```

Output:

```text
requests per seat per second 0.50; window 40 ms; p = 1 - exp(-0.020) = 1.98%; expected double-sold seats 9.9
simulated sales: mean 10.0 double-sold seats, standard deviation 3.1, first sale 17
```

The simulation agrees with the formula: the mean of 2,000 sales is 10.0 double-sold seats with a standard deviation of 3.1, which is about the square root of 10, as a Poisson count should be. A race that needs a 40 ms coincidence still sells about ten seats twice in one sale. The conditional update removes it. If the same buyers arrive in 30 seconds, as in Lecture 4, the rate per seat doubles to 1 per second and the formula gives 3.92%, about 19.6 seats sold twice.

## Limits and open questions

**Everything here is PostgreSQL's behavior.** The documentation cited is the PostgreSQL 16 manual and the runs used 16.2, an older 16.x minor release; I did not test other versions. The same sections in the PostgreSQL 19 manual, current since November 2026, keep every sentence quoted here. MySQL's behavior comes from its manual and is not tested.

**Machine-specific results.** The counter block's counts, retries and times depend on the machine, the number of threads and the settings; the ratios are suggestive and the absolute values are not. The simulation figures are from my model with the assumptions stated.

**The schema is a teaching schema.** It leaves out venues, price tiers, sections and rows, user accounts, refunds and taxes. The decision to put the hold on the seat row suits a single-database design; with seats in a key-value store the same guard works only per item.

**Serializable is not free and not exact.** The system aborts only when it cannot prove a serial order exists, and that check can fail on transactions that would have been fine. Treat a nonzero failure rate as normal and measure it. Teams disagree on whether to default to Serializable and retry, or to default to Read Committed and add targeted statements and locks. Both are workable; mixing the two styles carelessly is not.

**Long transactions are a system-wide risk.** Old row versions cannot be reclaimed while any transaction may still see them [PGVacuum], and the documentation advises against leaving connections "idle in transaction" longer than necessary, with `idle_in_transaction_session_timeout` as the guard [PGIsolation]. A forgotten transaction in a connection pool can hold locks and delay cleanup. The system effect, table bloat and then slower queries, is my inference from those two documented facts and not a measurement.

**Snapshots across machines are harder.** Spanner applies snapshot reads at scale, and the notes list the difficulty: "data on local replica may not be fresh if not in Paxos majority" [MIT5840]. A snapshot is only as good as the replica that serves it, which is the subject of Lecture 5.

**Open.** How much isolation is enough for a given application. The documentation says Read Committed is "adequate for many applications"; it also says some need more. Which category yours belongs to is a design judgment, and the safest evidence is a test that runs the real race. The choice between an in-database hold and an external lock with a time to live, which one popular breakdown also rates highly [HelloTicketmaster], is a trade between one source of truth and a second system to keep consistent; I did not measure it.

## In practice

**Code-review checks.**

- Any read-then-write in application code on shared state: replace it with one conditional statement and check the row count.
- Any external call inside an open transaction: move it out and design the compensation.
- Any retry loop that retries only the last statement: the whole transaction must rerun.
- Any use of a sequence where numbers must be gapless.
- Any commit that must cause a message, with no outbox or change feed.
- Any batch that locks several rows without sorting the keys.

**Metrics to watch.** The serialization-failure rate (40001) and the deadlock count (40P01), lock wait time, the age of the oldest open transaction, and dead tuples on the hot tables. To find the forgotten transaction, look at `pg_stat_activity`: its `state` column shows `idle in transaction` and `xact_start` says since when [PGStats].

```sql
SELECT pid, now() - xact_start AS open_for, state, left(query, 60) AS last_query
FROM pg_stat_activity
WHERE state = 'idle in transaction' ORDER BY xact_start LIMIT 10;
```

**Debugging "table bloat and slow queries after a release".** Check, in order: whether a new code path opens a transaction and then waits on something slow (the query above); whether `idle_in_transaction_session_timeout` is set; the dead-tuple count and the last vacuum time on the table; whether a long report or export now runs as one transaction. The hot rows (a counter, an inventory row) are the first suspects.

**Design-document line.** For each fact: who owns it, which operations change it, which isolation level each uses, and what happens if the service dies between steps.

**Common mistakes.** Treating the transaction as the fix without checking the row count. Using a cron job as the correctness mechanism for holds. Choosing Serializable for the whole service. Retrying a serialization failure without retrying the whole transaction. Assuming MySQL and PostgreSQL mean the same by Repeatable Read. Drawing the hold as "the sweeper releases it" and believing correctness depends on the sweeper.

## Explain it back

<details><summary>Explain how two buyers can both get the last seat, and how one statement prevents it.</summary>

A good explanation covers:

- Read, then write: each statement sees the world as of its own start, so both see "free".
- The conditional update: the check and the write are one statement; the second one waits for the first's commit, re-checks, and matches zero rows.
- Checking the row count, and telling the buyer the seat is taken.
- Why putting both steps in one transaction at Read Committed does not help.
- The version-column variant.

</details>

<details><summary>Explain how a seat hold expires, and what happens if the cleanup job dies.</summary>

A good explanation covers:

- Status and `hold_expires_at` on the seat row; the hold statement treats an expired hold as free.
- Correctness does not depend on any job: the next buyer's statement takes the seat.
- The sweeper is for tidiness and for counts; alert on its lag, not on its absence.
- What happens to the old holder's confirm: zero rows, because the `hold_id` changed.
- Why the server's clock, not the browser's, decides the expiry.

</details>

<details><summary>Explain snapshots, and what Read Committed, Repeatable Read and Serializable each prevent in PostgreSQL.</summary>

A good explanation covers:

- Readers see a snapshot and never block writers; updates create row versions.
- Read Committed takes a snapshot per statement: non-repeatable reads and phantoms are possible.
- Repeatable Read keeps one snapshot and fails a concurrent update with 40001; retry the whole transaction.
- Write skew and the Carol example; Serializable detects it and aborts one transaction.
- That the names differ in MySQL.

</details>

<details><summary>Explain what to do when many transactions hit one row.</summary>

A good explanation covers:

- The three options measured: atomic update, retry loop, row lock; their costs.
- Why a retry limit must be set against the conflict rate.
- Sharding the counter, and per-seat rows, as a change of model.
- Deadlocks: lock in a consistent order.
- `SKIP LOCKED` for "any free seat".

</details>

<details><summary>Explain what a saga is and how a crash between the charge and the confirmation is repaired.</summary>

A good explanation covers:

- Local transactions with compensations, instead of two-phase commit, and why 2PC blocks.
- The hold as the semantic lock that makes the intermediate state safe.
- Idempotent compensations and keyed charges.
- The reconciliation job: charged and hold valid, confirm; charged and hold lost, refund; not charged, release.
- The expiry as a safety net.

</details>

## Interview questions

<details><summary>What is your data model for Box Office? Show the tables and keys.</summary>

**Model answer.** Start from access patterns. Events by start time, paginated. The seat map of one event. Hold one seat. Confirm or release a hold. My orders. Tables: `events(event_id PK, starts_at, ...)`; `seats(event_id, seat_id)` as the primary key, with `status`, `hold_id`, `holder_id`, `hold_expires_at`, `order_id`, `version`; `orders` and `payments` referencing each other. Indexes: `starts_at`; a partial index on `hold_expires_at` where held; `(buyer_id, created_at)`. A `CHECK` ties `held` to an expiry. A hold is the seats sharing a `hold_id`, so it changes atomically with the seat state. I would say that a million seat rows are about 100 MB, so it is one database, with a cache for the seat map.

**Common weak answer.** A list of table names with no keys, indexes or reasons. It does not connect the model to the queries.

**Follow-up.** *Why a partial index?* Only held seats are in it, so it stays tiny and the sweeper query reads only those.

</details>

<details><summary>SQL or NoSQL for this, and why?</summary>

**Model answer.** Decide by access pattern and by where a transaction is needed. Seats and orders need a guarded write, multi-row atomicity for a hold of several seats, constraints and ad hoc queries, so a relational store. A key-value store with conditional writes, such as DynamoDB's condition expressions, also gives the "write only if" guard per item, so it can work for single-seat holds, but loses multi-item atomicity and ad hoc queries. Search is a derived index; the seat map is a cache; neither is the source of truth.

**Common weak answer.** "NoSQL scales better." Lecture 1's numbers say the data is 100 MB, so scale is not the problem; contention is.

**Follow-up.** *When would you move off a single relational database?* When the measured write rate or size exceeds one primary, and then by partitioning on event, since seats of different events do not interact (Lecture 5).

</details>

<details><summary>Two users click the last seat. How do you prevent a double booking?</summary>

**Model answer.** Put the check in the write: `UPDATE seats SET status = 'held', ... WHERE event_id = $1 AND seat_id = $2 AND (status = 'free' OR expired hold)`, and look at the row count. The second statement waits on the first's row lock, re-checks the condition on the new version, matches nothing, and returns "taken". No read first, no retry, no explicit lock. An alternative is a version column checked by the application. Read-then-write in application code loses an update at Read Committed.

**Common weak answer.** "Wrap it in a transaction." At Read Committed each statement still sees the world as of its own start.

**Follow-up.** *What would Repeatable Read do for the loser?* In PostgreSQL it fails with 40001 and the application must retry the whole transaction. In MySQL InnoDB the manual says DML at Repeatable Read can act on rows committed after the snapshot, so I would expect no error and zero rows updated; I would test it before relying on it.

</details>

<details><summary>How does a hold expire? What if the sweeper job dies?</summary>

**Model answer.** The status and the expiry are on the seat row, and the hold statement treats `held` with `hold_expires_at <= now()` as free, so the next buyer takes it with the same statement. No job is needed for correctness. The sweeper only keeps counts tidy, with a partial index on held seats; if it dies, alert on lag, but nothing is wrong. The old holder's confirm matches zero rows because the `hold_id` changed, and the application must tell the buyer.

**Common weak answer.** "A cron job resets expired holds." Correctness then depends on the job, and the seat is unavailable for the lag between the expiry and its next run.

**Follow-up.** *Why not a Redis lock with a time to live?* It expires by itself, but it is a second system that can disagree with the database; the in-row expiry has one source of truth.

</details>

<details><summary>Optimistic or pessimistic locking? When does each win?</summary>

**Model answer.** Optimistic: do not lock, check at write time (a version column, a conditional update, Repeatable Read's first-updater-wins) and retry on conflict. Pessimistic: lock the row first (`FOR UPDATE`). The MIT notes say pessimistic is faster when conflicts are frequent and optimistic when they are rare. In the measured run on one hot row, retries were correct but expensive, and a retry limit of 5 gave up on many increments, while `FOR UPDATE` and the atomic update never lost one. For hot rows lock or use an atomic update; for rare conflicts use a conditional write; and spread hot rows over several.

**Common weak answer.** "Always use pessimistic locks to be safe." It adds waiting and deadlock risk where conflicts are rare.

**Follow-up.** *How do you avoid deadlocks when locking several seats?* Acquire locks in a consistent order, such as sorted seat IDs, and retry on 40P01 if you cannot.

</details>

<details><summary>What is write skew? Give an example and two fixes.</summary>

**Model answer.** Two transactions read overlapping data, each writes a different row, and together they violate a rule neither violated alone. Carol holds 3 seats under a limit of 4; two concurrent holds both see 3 and both commit, so she holds 5, at Repeatable Read. Fixes: run the transaction at Serializable and retry on 40001, which then fails the second one; or lock a row that both transactions must touch, such as the buyer's row, first.

**Common weak answer.** "Use Repeatable Read." PostgreSQL's Repeatable Read allows it.

**Follow-up.** *What must the application do at Serializable?* Retry the whole transaction on 40001, including at commit time, and keep read-only transactions marked `READ ONLY`.

</details>

<details><summary>The seat is marked sold in your database. How does the receipt email and the search index learn about it reliably?</summary>

**Model answer.** Name the dual-write problem: committing to the database and then publishing to a queue are two systems with no shared transaction. A crash between them loses the event; publishing first and then failing to commit emits an event for a sale that did not happen. The fix is to make the database the one thing you write: a transactional outbox row in the same transaction, relayed to the queue, or change data capture from the database log. Consumers must be idempotent because delivery is at least once. Lecture 9 covers both.

**Common weak answer.** "Publish after the commit and retry if it fails." The process may die before it retries, and nothing remembers that a message is owed.

**Follow-up.** *Why not publish inside the transaction?* The broker cannot be rolled back with the database, and a slow broker holds the transaction's locks open.

</details>

<details><summary>Walk me through a saga for hold, charge, confirm. What if the confirm fails after the charge succeeded?</summary>

**Model answer.** Step 1, a local transaction: hold the seat and write the pending order together, with the hold as the semantic lock. Step 2, charge the card with an idempotency key. Step 3, a local transaction: mark the seat sold and the order paid. A decline runs the compensation: release the hold by `hold_id`. If the service dies after the charge, a reconciliation job reads pending orders, asks the processor which were charged, and confirms those whose hold is still valid, refunds those whose hold was lost, and releases the rest. Compensations are retried, so they are idempotent. The expiry is the safety net.

**Common weak answer.** "Use a distributed transaction." Two-phase commit blocks with locks held when the coordinator crashes, and a card processor does not take part in one anyway.

**Follow-up.** *Orchestration or choreography?* Orchestration, where one coordinator drives the steps, is easier to reason about for three steps; choreography publishes events between services and suits looser coupling, at the price of a flow no single place describes.

</details>

## Check yourself

<details><summary>Why can a reader and a writer work on the same row at the same time in PostgreSQL?</summary>Each reader sees a snapshot of committed data, while the writer creates a new version of the row. The two do not touch the same version, so neither waits. This is what "reading never blocks writing and writing never blocks reading" means.</details>

<details><summary>What does error 40001 at Repeatable Read ask your code to do?</summary>It asks you to roll back the whole transaction and run it again from the start. On the second run the transaction sees the other writer's committed change, so there is no conflict. Code that does not retry will show users errors that disappear on a second click.</details>

<details><summary>Why does Repeatable Read allow Carol's 5 seats?</summary>Each transaction counted holds in its own snapshot, saw 3, and inserted a different row. Neither wrote a row the other had written, so there was no row-level conflict. Only Serializable looks at the pattern of reads and writes and detects that no one-at-a-time order explains the result.</details>

<details><summary>Why does an expired hold need no background job to be released?</summary>The hold statement treats a held seat whose expiry has passed as free, so the next buyer's statement takes it. A sweeper only tidies counts and the expired-holds list.</details>

<details><summary>Why keep the card charge outside the hold transaction?</summary>A charge cannot be rolled back with the database, so a failure after charging leaves state you cannot undo. It also keeps locks open for as long as the processor takes. Keep the transaction short, and use an undo step, a reconciliation job and an expiry for the cases that fail.</details>

## References
