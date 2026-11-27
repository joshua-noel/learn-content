---
format: 2
course: database-systems
order: 1
slug: relational-models-and-sql
title: Relational models and SQL
promise: Describe data as tables linked by keys, write queries that say what you want rather than how to get it, and predict what joins, NULL, grouping and window functions do to the rows you get back.
visibility: public
video: false
minutes: 50
objectives:
  - Design a small schema in which every fact is stored once and linked by keys, and say which normal form a wide table breaks.
  - Predict which statements a database refuses under primary key, foreign key, NOT NULL, CHECK and UNIQUE constraints.
  - Predict the number of rows each join kind returns and where a filter belongs.
  - Explain why a comparison with NULL is neither true nor false, and rewrite a NOT IN query that returns nothing.
  - Say in what order a SELECT is evaluated, and use GROUP BY, HAVING, window functions and an upsert correctly.
prerequisites: []
sources:
  - { id: Codd1970, title: "E. F. Codd, A Relational Model of Data for Large Shared Data Banks, Communications of the ACM 13(6), June 1970", url: "https://www.seas.upenn.edu/~zives/03f/cis550/codd.pdf", used_for: "relations as sets of tuples, row order immaterial, rows distinct, primary and foreign keys, data independence, indexes slow insertions" }
  - { id: Kent1983, title: "W. Kent, A Simple Guide to Five Normal Forms in Relational Database Theory, Communications of the ACM 26(2), February 1983 (author's web copy, read 2026-11-26)", url: "http://www.bkent.net/Doc/simple5.htm", used_for: "first, second and third normal form in plain terms; the whole key and nothing but the key; no obligation to fully normalize" }
  - { id: PGTable, title: "PostgreSQL documentation (version 16), 5.1 Table Basics", url: "https://www.postgresql.org/docs/16/ddl-basics.html", used_for: "row order unspecified; identical rows possible" }
  - { id: PGConstraints, title: "PostgreSQL documentation (version 16), 5.4 Constraints", url: "https://www.postgresql.org/docs/16/ddl-constraints.html", used_for: "check, not-null, unique (NULLS NOT DISTINCT), primary and foreign keys, ON DELETE (RESTRICT versus NO ACTION), exclusion constraints; CHECK sees only one row" }
  - { id: PGNull, title: "PostgreSQL documentation (version 16), 9.2 Comparison Functions and Operators", url: "https://www.postgresql.org/docs/16/functions-comparison.html", used_for: "comparison with null yields null; IS DISTINCT FROM" }
  - { id: PGInNotIn, title: "PostgreSQL documentation (version 16), 9.24 Row and Array Comparisons (IN, NOT IN)", url: "https://www.postgresql.org/docs/16/functions-comparisons.html", used_for: "NOT IN with a null in the list" }
  - { id: PGTableExpr, title: "PostgreSQL documentation (version 16), 7.2 Table Expressions (joins, GROUP BY, window functions after grouping)", url: "https://www.postgresql.org/docs/16/queries-table-expressions.html", used_for: "GROUP BY and functional dependence on a primary key; WHERE, GROUP BY and HAVING as a pipeline; window functions run after grouping" }
  - { id: PGOrder, title: "PostgreSQL documentation (version 16), 7.5 Sorting Rows (ORDER BY)", url: "https://www.postgresql.org/docs/16/queries-order.html", used_for: "without ORDER BY the order is unspecified" }
  - { id: PGSelect, title: "PostgreSQL documentation (version 16), SELECT", url: "https://www.postgresql.org/docs/16/sql-select.html", used_for: "NULLS FIRST and NULLS LAST defaults; HAVING versus WHERE; output column names usable in ORDER BY and GROUP BY but not WHERE or HAVING; DISTINCT ON" }
  - { id: PGAggregate, title: "PostgreSQL documentation (version 16), 9.21 Aggregate Functions", url: "https://www.postgresql.org/docs/16/functions-aggregate.html", used_for: "sum of no rows is null, not zero" }
  - { id: PGUnion, title: "PostgreSQL documentation (version 16), 7.4 Combining Queries (UNION, INTERSECT, EXCEPT)", url: "https://www.postgresql.org/docs/16/queries-union.html", used_for: "set operators remove duplicates unless ALL" }
  - { id: PGWindowTut, title: "PostgreSQL documentation (version 16), 3.5 Window Functions", url: "https://www.postgresql.org/docs/16/tutorial-window.html", used_for: "OVER, PARTITION BY and ORDER BY inside OVER; rows are not collapsed" }
  - { id: PGWindowFn, title: "PostgreSQL documentation (version 16), 9.22 Window Functions", url: "https://www.postgresql.org/docs/16/functions-window.html", used_for: "row_number, rank and dense_rank" }
  - { id: PGWith, title: "PostgreSQL documentation (version 16), 7.8 WITH Queries (Common Table Expressions)", url: "https://www.postgresql.org/docs/16/queries-with.html", used_for: "a WITH query defines a temporary table that exists for one query" }
  - { id: PGInsert, title: "PostgreSQL documentation (version 16), INSERT", url: "https://www.postgresql.org/docs/16/sql-insert.html", used_for: "ON CONFLICT DO UPDATE guarantees an atomic insert-or-update outcome; RETURNING" }
  - { id: PGSequence, title: "PostgreSQL documentation (version 16), 9.17 Sequence Manipulation Functions and CREATE SEQUENCE", url: "https://www.postgresql.org/docs/16/functions-sequence.html", used_for: "sequence values are not reclaimed when a transaction aborts, so gaps appear; identity columns are built on sequences" }
  - { id: PGCreateSeq, title: "PostgreSQL documentation (version 16), CREATE SEQUENCE", url: "https://www.postgresql.org/docs/16/sql-createsequence.html", used_for: "nextval and setval are never rolled back, so sequences cannot give gapless numbers" }
  - { id: PGNumeric, title: "PostgreSQL documentation (version 16), 8.1 Numeric Types", url: "https://www.postgresql.org/docs/16/datatype-numeric.html", used_for: "numeric is exact and recommended for monetary amounts; floating-point types are inexact" }
  - { id: PGDateTime, title: "PostgreSQL documentation (version 16), 8.5 Date/Time Types", url: "https://www.postgresql.org/docs/16/datatype-datetime.html", used_for: "timestamptz is stored as UTC; timestamp silently ignores an offset in the input" }
  - { id: SQLiteTypes, title: "SQLite documentation, Datatypes In SQLite (page read 26 November 2026; SQLite 3.54.1 is the latest release, my runs used 3.49.1)", url: "https://www.sqlite.org/datatype3.html", used_for: "dynamic typing, type affinity, STRICT tables since 3.37.0" }
  - { id: SQLiteFK, title: "SQLite documentation, SQLite Foreign Key Support (page read 26 November 2026)", url: "https://www.sqlite.org/foreignkeys.html", used_for: "foreign key enforcement is off by default and enabled per connection" }
checked: 2026-11-26
---
## In brief

Picture a small library run on index cards. One stack holds books: each card has a book number and a title. Another stack holds members: each card has a member number, a name and an address. When someone borrows a book, the librarian does not copy the member's address onto a new card. She writes a loan slip with two numbers: the member's number and the book's number.

That is the whole idea of a relational database. Keep each fact once, in the one place where it belongs. Connect facts by writing down the number of the thing you mean.

It pays off in two ways. When a member moves, the librarian changes one card, and every loan slip is still right, because slips carry numbers, not addresses. And you can ask questions nobody planned for. "Which members borrowed a book that nobody else has borrowed?" only needs the slips laid next to the cards and the numbers matched up.

A database adds something the cabinet cannot: rules it enforces. Every card needs a number, and no two cards may share one. A loan slip may only carry a member number that has a card. If you try to file a slip for member 99 and there is no member 99, the database refuses the slip and tells you why.

You never say how to find things. You describe the answer, the database chooses the steps, and that description is a query, in a language called SQL.

Where the analogy breaks: in a paper cabinet the cards sit in a physical order you can rely on, and anyone can file a slip for a member who does not exist. A database promises no order unless you ask for one. It checks the rules on every slip, every time, but only the rules you wrote down, and only if the engine in front of you enforces them: the database inside many apps and tests does not enforce foreign keys unless told to. And the cabinet has no missing cards. A database has NULL, "unknown", which makes some questions come back empty.

## 1. A table is a set of facts, loosely

A relational database stores facts as **tables** of rows, gives each row a **key** that names it, and links tables by storing one row's key in another. E. F. Codd proposed this in 1970 so that "future users of large data banks" would be "protected from having to know how the data is organized in the machine" [Codd1970]. He borrowed the word **relation** from mathematics: a set of tuples, where order does not matter and no two are the same. His list of properties says that "the ordering of rows is immaterial" and "all rows are distinct" [Codd1970]. In everyday terms, a relation is a table, a tuple is a row, and an attribute is a column. A row states one fact, such as "customer 1 is named Ada and lives in Oslo".

SQL follows the model loosely, and the departures show up as real behavior. The PostgreSQL manual says that SQL "does not make any guarantees about the order of the rows in a table" and "does not assign unique identifiers to rows, so it is possible to have several completely identical rows in a table. This is a consequence of the mathematical model that underlies SQL but is usually not desirable" [PGTable]. A key is how you make duplicates impossible. All the numbers in this lecture come from runs on PostgreSQL 16.2 (a Windows build, started with the `pgserver` Python package), and they are exact counts, not timings. The first block shows two departures:

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("CREATE SCHEMA IF NOT EXISTS shop")                  # the lecture schema; the next section rebuilds it
db.execute("SET search_path = shop")

# 1. Row order is not part of the data: an UPDATE can change what a bare SELECT returns first.
db.execute("DROP TABLE IF EXISTS pets")
db.execute("CREATE TABLE pets (id int PRIMARY KEY, name text)")
db.execute("INSERT INTO pets VALUES (1, 'ant'), (2, 'bee'), (3, 'cat')")
print("before:", [r[0] for r in db.execute("SELECT name FROM pets")])
db.execute("UPDATE pets SET name = 'ape' WHERE id = 1")
print("after :", [r[0] for r in db.execute("SELECT name FROM pets")])
print("ORDER BY id:", [r[0] for r in db.execute("SELECT name FROM pets ORDER BY id")])

# 2. A bare table can hold identical rows; only a key makes it a set.
db.execute("DROP TABLE IF EXISTS bag")
db.execute("CREATE TABLE bag (x int)")
db.execute("INSERT INTO bag VALUES (1), (1)")
print("rows:", db.execute("SELECT count(*) FROM bag").fetchone()[0],
      "distinct:", db.execute("SELECT count(DISTINCT x) FROM bag").fetchone()[0])
```

Output:

```text
before: ['ant', 'bee', 'cat']
after : ['bee', 'cat', 'ape']
ORDER BY id: ['ape', 'bee', 'cat']
rows: 2 distinct: 1
```

Row order is not part of the data. After the `UPDATE`, the changed row came back last, because PostgreSQL wrote a new row version (lecture 3 shows how). The manual says that without `ORDER BY` the order must not be relied on [PGOrder]. A table with no key is a bag: 2 rows, 1 distinct value. Codd's 1970 paper does not use the word null: I searched the text of the PDF and found no match. How SQL treats unknown values is defined by the SQL language and described in the PostgreSQL manual, not by that paper, which is why rules such as `NOT IN` and `count(city)` feel like exceptions in an otherwise set-based theory (section 6).

## 2. Keys name rows, and foreign keys point at them

A **primary key** is a column, or a group of columns, whose value identifies exactly one row. It is unique and never NULL. A **foreign key** is a column that holds the primary key of a row in another table, so it can point at that row. Codd defined both in the 1970 paper [Codd1970]. PostgreSQL adds a practical rule: a foreign key "must reference columns that either are a primary key or form a unique constraint" [PGConstraints], so the thing pointed at is always one row.

![[diagram: 01-shop-schema | The shop schema. Each arrow is a foreign key: the column at its tail may only hold a value that exists in the table at its head. The dashed box lists statements that the database refuses.]]

The running example is a small bookshop: `customers`, `products`, `orders` and `order_items`. Order items use a two-column primary key, one row per product per order, so an order cannot list the same product twice. Prices are in cents. This block builds the schema and loads the data; every later block of the lecture works in this schema, so run them in order. The comment on each line says what the database will refuse.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")   # any PostgreSQL 16 server; the pgserver package gives you one
db = psycopg.connect(DSN, autocommit=True)
db.execute("DROP SCHEMA IF EXISTS shop CASCADE")
db.execute("CREATE SCHEMA shop")
db.execute("SET search_path = shop")                          # every block of this lecture works in the schema "shop"
print("server", db.execute("SHOW server_version").fetchone()[0])

db.execute("""
CREATE TABLE customers (customer_id int PRIMARY KEY,         -- unique, not null
                        name text NOT NULL, city text);       -- city may be NULL
CREATE TABLE products  (product_id int PRIMARY KEY, title text NOT NULL,
                        price_cents int NOT NULL CHECK (price_cents >= 0));
CREATE TABLE orders    (order_id int PRIMARY KEY,
                        customer_id int NOT NULL REFERENCES customers,   -- must be a real customer
                        placed_on date NOT NULL);
CREATE TABLE order_items (order_id int REFERENCES orders, product_id int REFERENCES products,
                        qty int NOT NULL CHECK (qty > 0), PRIMARY KEY (order_id, product_id));   -- one row per product per order
""")
customers = [(1, "Ada", "Oslo"), (2, "Bo", "Lima"), (3, "Cy", None), (4, "Di", "Oslo")]
products = [(10, "Atlas", 2500), (11, "Bible", 1800), (12, "Cookbook", 3200), (13, "Dictionary", 4100)]
orders = [(100, 1, "2026-01-05"), (101, 1, "2026-02-11"), (102, 2, "2026-02-12"), (103, 3, "2026-03-01")]
items = [(100, 10, 1), (100, 11, 2), (101, 12, 1), (102, 10, 3), (102, 13, 1), (103, 11, 1)]
for table, rows in [("customers", customers), ("products", products), ("orders", orders), ("order_items", items)]:
    for r in rows:
        db.execute(f"INSERT INTO {table} VALUES ({','.join(['%s'] * len(r))})", r)
    print(f"{table:12}", db.execute(f"SELECT count(*) FROM {table}").fetchone()[0], "rows")
```

Output:

```text
server 16.2
customers    4 rows
products     4 rows
orders       4 rows
order_items  6 rows
```

What should a primary key be? One option is a **natural key**, a value that already means something, such as an email address. The other is a **surrogate key**, a meaningless number the database hands out, like `customer_id`. The trade shows up the first time a key value changes. PostgreSQL has an `ON UPDATE` action for foreign keys, analogous to `ON DELETE`, in which "cascade means that the updated values of the referenced column(s) should be copied into the referencing row(s)" [PGConstraints]. The next block uses an email address as the key and changes it.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = shop")

# A natural key (an email address) that people change, referenced by another table.
for action in ["", "ON UPDATE CASCADE"]:
    db.execute("DROP TABLE IF EXISTS tickets, members")
    db.execute("CREATE TABLE members (email text PRIMARY KEY, name text)")
    db.execute(f"CREATE TABLE tickets (id int PRIMARY KEY, email text REFERENCES members {action})")
    db.execute("INSERT INTO members VALUES ('ada@old.example', 'Ada')")
    db.execute("INSERT INTO tickets VALUES (1, 'ada@old.example'), (2, 'ada@old.example')")
    try:
        db.execute("UPDATE members SET email = 'ada@new.example'")
        print(f"{action or 'default':18} ok, tickets now point at:", db.execute("SELECT DISTINCT email FROM tickets").fetchall())
    except psycopg.Error as e:
        print(f"{action or 'default':18}", e.sqlstate, e.diag.message_primary)
db.execute("DROP TABLE tickets, members")
```

Output:

```text
default            23503 update or delete on table "members" violates foreign key constraint "tickets_email_fkey" on table "tickets"
ON UPDATE CASCADE  ok, tickets now point at: [('ada@new.example',)]
```

With the default action, the update is refused because two tickets still point at the old address. With `ON UPDATE CASCADE` it succeeds, and the database rewrites both tickets. That works, but every table that refers to the key must be declared that way, every referring row is rewritten, and every system outside the database that stored the old email now holds a stale reference. A surrogate key never changes, so none of that happens. The cost of a surrogate key is that the meaningful value still needs a `UNIQUE` constraint of its own, or two rows can describe the same person. This is a design trade-off, and the experiment shows only the mechanics.

The usual way to hand out surrogate keys in PostgreSQL is an **identity column**, which is built on a sequence. A sequence is not transactional. The manual says the value obtained by `nextval` "is not reclaimed for re-use if the calling transaction later aborts", so aborts and crashes leave gaps [PGSequence], and that sequences cannot be used if "gapless" numbering is needed [PGCreateSeq]. The block shows a gap from a rolled-back insert, and the `GENERATED ALWAYS` form refusing an id chosen by hand.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = shop")
db.execute("DROP TABLE IF EXISTS ticket")
db.execute("CREATE TABLE ticket (id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY, note text)")
db.execute("INSERT INTO ticket (note) VALUES ('a')")
db.execute("BEGIN"); db.execute("INSERT INTO ticket (note) VALUES ('rolled back')"); db.execute("ROLLBACK")
db.execute("INSERT INTO ticket (note) VALUES ('b')")
print("ids after a rollback:", [r[0] for r in db.execute("SELECT id FROM ticket ORDER BY id")], "(2 was used up and not given back)")
try:
    db.execute("INSERT INTO ticket (id, note) VALUES (99, 'chosen')")
except psycopg.Error as e:
    print("GENERATED ALWAYS refuses a chosen id:", e.sqlstate)
```

Output:

```text
ids after a rollback: [1, 3] (2 was used up and not given back)
GENERATED ALWAYS refuses a chosen id: 428C9
```

An id is a name for a row, not a count of rows. Do not use it as an invoice number that auditors expect to be gapless.

## 3. Constraints: the database says no

A **constraint** is a rule the database checks on every change. Four kinds cover most needs: `NOT NULL` (a value must exist), `UNIQUE` and `PRIMARY KEY` (no two rows agree), `CHECK` (a condition on the row, such as `qty > 0`) and `REFERENCES` (the foreign key above) [PGConstraints]. A violating statement fails with an error and changes nothing.

The benefit is where the rule lives. If "an order must belong to a real customer" sits in application code, every program that touches the table must repeat it: the web app, the nightly import, an engineer's repair script. If it sits in the table, it holds for all of them. A foreign key also decides what happens when you delete a parent. The default, `NO ACTION`, raises an error while child rows still exist. `RESTRICT` refuses at once; the manual's "essential difference" is that `NO ACTION` allows the check to be deferred until later in the transaction and `RESTRICT` does not. `CASCADE` deletes the children too, and the manual calls restricting and cascading "the two most common options" [PGConstraints]. This block runs four refused statements and counts the rows afterwards:

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = shop")

bad = [
    "INSERT INTO orders VALUES (104, 99, '2026-03-02')",             # no customer 99
    "INSERT INTO customers VALUES (1, 'Eve', 'Rome')",               # key 1 is taken
    "INSERT INTO order_items VALUES (100, 12, 0)",                   # quantity must be > 0
    "DELETE FROM customers WHERE customer_id = 1",                   # orders still point at Ada
]
for stmt in bad:
    try:
        db.execute(stmt)
    except psycopg.Error as e:
        print(e.sqlstate, e.diag.message_primary)
print("rows after four refusals:", db.execute("SELECT (SELECT count(*) FROM customers), (SELECT count(*) FROM orders), (SELECT count(*) FROM order_items)").fetchone())
```

Output:

```text
23503 insert or update on table "orders" violates foreign key constraint "orders_customer_id_fkey"
23505 duplicate key value violates unique constraint "customers_pkey"
23514 new row for relation "order_items" violates check constraint "order_items_qty_check"
23503 update or delete on table "customers" violates foreign key constraint "orders_customer_id_fkey" on table "orders"
rows after four refusals: (4, 4, 6)
```

The four refusals are a missing parent (23503), a duplicate key (23505), a failed `CHECK` (23514) and a delete that would orphan Ada's orders (23503 again). None of them changed any data: 4, 4 and 6 rows are still there.

The built-in constraints check one row, or compare a row to a key in one other table. A `CHECK` may not look at other rows: "PostgreSQL does not support check constraints that reference table data other than the new or updated row being checked", because the condition could become false later when the other rows change [PGConstraints]. So "a customer may have at most 3 open orders" or "an employee may be on call for only one shift at a time" cannot be a `CHECK`. PostgreSQL offers exclusion constraints, which say that no two rows may conflict on chosen columns using chosen operators [PGConstraints]. A rule that spans rows also depends on what two concurrent sessions can see, which lectures 3 and 4 cover. The design-level view of the same material, from the side of a web service, is in System Design lecture 3.

## 4. One fact in one place: dependencies and normal forms

Why four tables and not one wide sheet with a row per order line? Because a wide sheet repeats each customer's city on every line they appear on. When Ada moves, you must change every one of those rows. Miss one and the data says two things about Ada at once. Codd's paper treats this as the problem of redundancy and consistency in the user's model [Codd1970]. We can state it precisely. A **functional dependency** $X \to Y$ holds when any two rows that agree on the columns $X$ also agree on $Y$. `customer_id` determines `name` and `city`, and `product_id` determines `title` and `price_cents`.

**Normalization** is the practice of splitting a table so that each dependency has its own table with $X$ as its key. Codd's 1970 "normal form" was narrower: it removed columns that themselves hold relations, which he called nonsimple domains [Codd1970]. The three forms people mean today are described plainly by William Kent. First normal form is about the shape of a record: every occurrence has the same number of fields, with no repeating groups [Kent1983]. Second and third normal form say that "a non-key field must provide a fact about the key", and Kent's slogan for both is "the whole key, and nothing but the key" [Kent1983]. Second normal form is violated when a non-key field is a fact about a subset of a composite key. Third is violated when a non-key field is a fact about another non-key field [Kent1983]. Kent also says the rules are biased toward frequent updates, that they penalize retrieval because data once in one record must be fetched from several, and that there is "no obligation to fully normalize all records when actual performance requirements are taken into account" [Kent1983]. I opened Kent's guide but not the primary papers that defined the forms, and I use only the informal statements.

The block builds the wide sheet by joining all four tables, tests candidate dependencies against the data, and then makes the mistake that the split prevents.

```python
import os, itertools, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = shop")

# One wide "spreadsheet": every order line with everything we know about it.
db.execute("DROP TABLE IF EXISTS sheet")
db.execute("""CREATE TABLE sheet AS
  SELECT o.order_id, c.customer_id, c.name, c.city, p.product_id, p.title, p.price_cents, i.qty
  FROM order_items i JOIN orders o USING (order_id) JOIN customers c USING (customer_id)
  JOIN products p USING (product_id)""")
cur = db.execute("SELECT * FROM sheet")
cols = [d.name for d in cur.description]
rows = cur.fetchall()
print(len(rows), "rows,", len(cols), "columns")

def holds(lhs, rhs):               # does lhs -> rhs hold in THIS data? (data can refute, never prove)
    seen = {}
    for r in rows:
        key = tuple(r[cols.index(c)] for c in lhs)
        val = tuple(r[cols.index(c)] for c in rhs)
        if seen.setdefault(key, val) != val:
            return False
    return True

for lhs, rhs in [(["customer_id"], ["name", "city"]), (["product_id"], ["title", "price_cents"]),
                 (["order_id"], ["customer_id"]), (["city"], ["customer_id"]), (["order_id", "product_id"], ["qty"])]:
    print(f"{','.join(lhs):20} -> {','.join(rhs):18} {holds(lhs, rhs)}")

# The update anomaly: Ada moves, and we change one row of the sheet only.
n = db.execute("SELECT count(*) FROM sheet WHERE name = 'Ada'").fetchone()[0]
db.execute("UPDATE sheet SET city = 'Rome' WHERE order_id = 100 AND name = 'Ada'")
print("Ada appears in", n, "rows; cities now:",
      sorted(r[0] for r in db.execute("SELECT DISTINCT city FROM sheet WHERE name = 'Ada'")))
```

Output:

```text
6 rows, 8 columns
customer_id          -> name,city          True
product_id           -> title,price_cents  True
order_id             -> customer_id        True
city                 -> customer_id        True
order_id,product_id  -> qty                True
Ada appears in 3 rows; cities now: ['Oslo', 'Rome']
```

Read it against Kent's definitions. The sheet's key is the pair (order, product). `product_id -> title, price_cents` and `order_id -> customer_id` each depend on only part of that key: second normal form is broken. `customer_id -> name, city` hangs off `customer_id`, which is itself a fact about the order: a chain of non-key facts, which is what third normal form forbids. The fourth line, `city -> customer_id`, also reports True, and it is not a rule. Ada and Di both live in Oslo, but Di has no orders, so the sheet has no Di row. **Data can refute a dependency but never prove one**: the rule comes from what the business means, not from a sample. In the last step Ada's city is changed in one of her 3 rows, and the sheet now says she lives in Oslo and in Rome. Nothing is wrong with the database. The schema allowed the disagreement.

SQL itself uses dependencies. The manual says that if `product_id` is the primary key, "it would be enough to group by product_id", since the name and price "would be functionally dependent on the product id" [PGTableExpr]. A query may name a column that is not grouped if a grouped primary key determines it:

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = shop")

FROM = "FROM customers c JOIN orders o ON o.customer_id = c.customer_id"
for group_by in ["c.customer_id", "c.city"]:
    sql = f"SELECT c.name, count(*) {FROM} GROUP BY {group_by}"
    try:
        print(f"GROUP BY {group_by:14}", sorted(db.execute(sql).fetchall()))
    except psycopg.Error as e:
        print(f"GROUP BY {group_by:14}", e.sqlstate, e.diag.message_primary)
```

Output:

```text
GROUP BY c.customer_id  [('Ada', 2), ('Bo', 1), ('Cy', 1)]
GROUP BY c.city         42803 column "c.name" must appear in the GROUP BY clause or be used in an aggregate function
```

Grouped by the key, `c.name` is accepted. Grouped by `city`, it is refused with error 42803, because two customers can share a city and the name would be ambiguous.

## 5. Joins put the facts back together

A **join** pairs rows from two tables whenever a condition is true, usually "the foreign key equals the primary key". An **inner join** keeps only the pairs. A **left join** also keeps every row of the left table that found no partner and fills the right-hand columns with NULL. A **right join** is the mirror image, a **full join** keeps unmatched rows from both sides, and a **cross join** pairs every row with every row. A **semi-join**, written with `EXISTS`, keeps a left row if a partner exists, without multiplying it by the number of partners.

![[diagram: 01-left-join | A left join of four customers with four orders returns five rows, because Ada has two orders. Di has none, so Di's row survives with a NULL order. An inner join would return four rows and no Di.]]

Row counts follow from the keys. Each order has exactly one customer, so each order row appears once. A customer with two orders appears twice. A customer with none appears zero times in an inner join and once in a left join. The block counts all five kinds on the same two tables, then shows the most common counting bug.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = shop")
for kind in ("JOIN", "LEFT JOIN", "RIGHT JOIN", "FULL JOIN", "CROSS JOIN"):
    on = "" if kind == "CROSS JOIN" else "ON o.customer_id = c.customer_id"
    n = db.execute(f"SELECT count(*) FROM customers c {kind} orders o {on}").fetchone()[0]
    print(f"{kind:11} {n:2} rows")
print("customers with an order (EXISTS):", [r[0] for r in db.execute(
      "SELECT name FROM customers c WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id) ORDER BY 1")])

# Joining one-to-many multiplies rows: count what you mean to count.
print("orders; orders joined to their lines; distinct orders in that join:", db.execute("""
      SELECT (SELECT count(*) FROM orders), count(*), count(DISTINCT o.order_id)
      FROM orders o JOIN order_items i USING (order_id)""").fetchone())
```

Output:

```text
JOIN         4 rows
LEFT JOIN    5 rows
RIGHT JOIN   4 rows
FULL JOIN    5 rows
CROSS JOIN  16 rows
customers with an order (EXISTS): ['Ada', 'Bo', 'Cy']
orders; orders joined to their lines; distinct orders in that join: (4, 6, 4)
```

The inner join gives 4 rows and the left join 5, because Di has no order. The right join gives 4: every order has a customer (the foreign key guarantees it), so a right join loses nothing. The full join gives 5, and the cross join $4 \times 4 = 16$. The last line is the counting bug. `orders` has 4 rows. Joined to `order_items` it has 6, one per order line, and only `count(DISTINCT order_id)` returns 4 again. Every join on a one-to-many key multiplies the "one" side. When a total looks too high, count rows before and after each join.

![[diagram: 01-join-counts | Rows returned by five join kinds on customers and orders, from the lecture's own block. Left and full joins return one more row than inner, because Di has no orders. The cross join pairs every customer with every order. Bars count rows.]]

A left join keeps unmatched left rows only until something filters them away. Put a condition on the right-hand table in `WHERE` and the NULLs that the join produced fail it, which turns the left join back into an inner join. Put the same condition in `ON` and the join applies it while matching, so Di survives.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = shop")

KEY = "o.customer_id = c.customer_id"
LATE = "o.placed_on >= '2026-02-01'"
queries = {
    "no filter":              f"LEFT JOIN orders o ON {KEY}",
    "filter in WHERE":        f"LEFT JOIN orders o ON {KEY} WHERE {LATE}",
    "filter in ON":           f"LEFT JOIN orders o ON {KEY} AND {LATE}",
    "WHERE ... OR no order":  f"LEFT JOIN orders o ON {KEY} WHERE {LATE} OR o.order_id IS NULL",
}
for label, tail in queries.items():
    names = sorted(r[0] for r in db.execute(f"SELECT c.name FROM customers c {tail}"))
    print(f"{label:22}", names)
```

Output:

```text
no filter              ['Ada', 'Ada', 'Bo', 'Cy', 'Di']
filter in WHERE        ['Ada', 'Bo', 'Cy']
filter in ON           ['Ada', 'Bo', 'Cy', 'Di']
WHERE ... OR no order  ['Ada', 'Bo', 'Cy', 'Di']
```

Four formulations give three different answers. `WHERE` gives Ada, Bo and Cy, without Di. `ON` keeps Di, and gives Ada once instead of twice, because her January order failed the condition inside the join, leaving her February order as the only match. The fourth query restores Di by also accepting rows with no order. The lesson is to say, for each condition, whether it restricts which pairs match or which result rows are shown.

"Which customers have no complaint on file?" can be written three ways. When the column on the other side is declared `NOT NULL`, all three agree. Real data is not always that tidy. The block adds a complaint whose customer is unknown (NULL) and asks all three.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = shop")

# "Customers with no complaint on file." One complaint row has an unknown customer.
db.execute("DROP TABLE IF EXISTS complaints")
db.execute("CREATE TABLE complaints (customer_id int)")
db.execute("INSERT INTO complaints VALUES (1), (NULL)")

forms = {
    "NOT IN":      "customer_id NOT IN (SELECT customer_id FROM complaints)",
    "NOT EXISTS":  "NOT EXISTS (SELECT 1 FROM complaints k WHERE k.customer_id = c.customer_id)",
}
for label, cond in forms.items():
    print(f"{label:18}", sorted(r[0] for r in db.execute(f"SELECT name FROM customers c WHERE {cond}")))
print(f"{'LEFT JOIN IS NULL':16}", sorted(r[0] for r in db.execute("""
    SELECT c.name FROM customers c LEFT JOIN complaints k ON k.customer_id = c.customer_id
    WHERE k.customer_id IS NULL""")))
```

Output:

```text
NOT IN             []
NOT EXISTS         ['Bo', 'Cy', 'Di']
LEFT JOIN IS NULL ['Bo', 'Cy', 'Di']
```

`NOT IN` returns nobody. For Bo, `2 <> 1` is true but `2 <> NULL` is unknown, so the whole list comparison is unknown, as the manual warns [PGInNotIn]. `NOT EXISTS` and the left join with `IS NULL` both test for the absence of a matching row, and a NULL row never matches anything, so it cannot cancel their answer. Prefer `NOT EXISTS`, or declare the compared column `NOT NULL`. That second choice is a constraint doing a query's work.

## 6. NULL means unknown, not empty

`NULL` marks a value that is missing or unknown. It is not zero and not an empty string. Comparing anything with NULL gives neither true nor false but **unknown**: "Ordinary comparison operators yield null (signifying 'unknown'), not true or false, when either input is null" [PGNull]. A `WHERE` clause keeps a row only when its condition is true, so unknown behaves like false in a filter. Customer Cy has no city. Neither `city = 'Oslo'` nor `city <> 'Oslo'` keeps Cy.

![[diagram: 01-null-grid | Four customers against four conditions on city. A row is kept only when the condition is true. Cy, whose city is NULL, is kept only by IS DISTINCT FROM, which treats NULL as an ordinary value.]]

`NOT IN` is the classic trap. If the list contains a NULL and no value equals the left side, the result is unknown, not true: "the result of the NOT IN construct will be null, not true as one might naively expect" [PGInNotIn]. When you want "different from, counting NULL as different", write `IS DISTINCT FROM`, or `NOT EXISTS`.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = shop")

# NULL means "unknown", so comparisons with it are neither true nor false.
q = "SELECT name FROM customers WHERE city {} ORDER BY customer_id"
for cond in ["= 'Oslo'", "<> 'Oslo'", "NOT IN ('Lima')", "NOT IN ('Lima', NULL)", "IS DISTINCT FROM 'Oslo'"]:
    print(f"city {cond:24}", [r[0] for r in db.execute(q.format(cond))])
```

Output:

```text
city = 'Oslo'                 ['Ada', 'Di']
city <> 'Oslo'                ['Bo']
city NOT IN ('Lima')          ['Ada', 'Di']
city NOT IN ('Lima', NULL)    []
city IS DISTINCT FROM 'Oslo'  ['Bo', 'Cy']
```

`= 'Oslo'` keeps Ada and Di, and `<> 'Oslo'` keeps only Bo, because Cy's NULL city makes both comparisons unknown. `NOT IN ('Lima')` keeps Ada and Di but not Cy. Add a NULL to the list and nobody is kept. `IS DISTINCT FROM` keeps Bo and Cy.

`AND` and `OR` follow a short rule: `false AND` anything is false, `true OR` anything is true, and otherwise an unknown input makes the result unknown. The next block prints the full table from PostgreSQL 16.2, then three more NULL behaviors that surprise people: the sum of no rows, the position of NULL in a sort, and what `UNIQUE` does with NULLs.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = shop")

vals = {"true": True, "false": False, "NULL": None}
def show(v): return "NULL" if v is None else str(v).lower()
print("a      b      a AND b   a OR b")
for a in vals:
    for b in vals:
        r = db.execute(f"SELECT {a} AND {b}, {a} OR {b}").fetchone()
        print(f"{a:6} {b:6} {show(r[0]):9} {show(r[1])}")
print("NOT NULL ->", show(db.execute("SELECT NOT NULL::boolean").fetchone()[0]))

# Aggregates over zero rows, and over a column that contains NULL.
print("Di's orders: count =", db.execute("SELECT count(*) FROM orders WHERE customer_id = 4").fetchone()[0],
      "| sum =", db.execute("SELECT sum(order_id) FROM orders WHERE customer_id = 4").fetchone()[0])
print("cities, ORDER BY city:", [r[0] for r in db.execute("SELECT city FROM customers ORDER BY city")])

# UNIQUE treats NULLs as different people unless you say otherwise.
db.execute("DROP TABLE IF EXISTS u")
db.execute("CREATE TABLE u (a int UNIQUE, b int UNIQUE NULLS NOT DISTINCT)")
db.execute("INSERT INTO u VALUES (NULL, NULL)")
for stmt in ["INSERT INTO u VALUES (NULL, 1)", "INSERT INTO u VALUES (2, NULL)"]:
    try:
        db.execute(stmt); print("accepted:", stmt)
    except psycopg.Error as e:
        print("refused :", stmt, "->", e.diag.message_primary)
```

Output:

```text
a      b      a AND b   a OR b
true   true   true      true
true   false  false     true
true   NULL   NULL      true
false  true   false     true
false  false  false     false
false  NULL   false     NULL
NULL   true   NULL      true
NULL   false  false     NULL
NULL   NULL   NULL      NULL
NOT NULL -> NULL
Di's orders: count = 0 | sum = None
cities, ORDER BY city: ['Lima', 'Oslo', 'Oslo', None]
accepted: INSERT INTO u VALUES (NULL, 1)
refused : INSERT INTO u VALUES (2, NULL) -> duplicate key value violates unique constraint "u_b_key"
```

Read the `AND` column. `NULL AND false` is false, not NULL, because no value for the unknown could make the conjunction true. That is why a `WHERE` clause with `x > 5 AND y = 1` can drop a row even when `x` is NULL: if `y = 1` is false, the row is out either way. Di has no orders, so `count(*)` over her orders is 0 but `sum` is NULL. The manual states it: "sum of no rows returns null, not zero as one might expect" [PGAggregate]. That is why the revenue query below wraps the sum in `coalesce(..., 0)`. `ORDER BY city` puts the NULL last, the manual's default "nulls last when asc is specified or implied" [PGSelect]. And `UNIQUE` treats NULLs as different from one another by default, so a column can hold many NULLs and still be "unique". PostgreSQL 16 accepts `NULLS NOT DISTINCT` to change that [PGConstraints]: the second extra row repeats a NULL in column `b`, which is declared that way, and is refused. I tested these on PostgreSQL only.

## 7. How a SELECT is evaluated

You write `SELECT` first, but the database does not evaluate it first. The manual describes the clauses of a table expression as "a pipeline of successive transformations" applied to the table that the `FROM` clause derives: `WHERE` keeps rows, `GROUP BY` forms groups, `HAVING` keeps groups [PGTableExpr]. The `SELECT` list is computed afterwards, then `ORDER BY` and `LIMIT`. Most of the errors people meet in their first month follow from that order. `HAVING` is different from `WHERE`: `WHERE` filters individual rows before the application of `GROUP BY`, while `HAVING` filters group rows created by `GROUP BY` [PGSelect]. An output column's name can be used in `ORDER BY` and `GROUP BY`, but "not in the WHERE or HAVING clauses; there you must write out the expression instead" [PGSelect]. The block tries each rule.

![[diagram: 01-eval-order | The order in which a SELECT is evaluated. WHERE and HAVING are guards: they decide which rows or groups pass. An output alias and an aggregate are not available to WHERE because they come later.]]

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = shop")

# A SELECT is evaluated in this order: FROM, WHERE, GROUP BY, HAVING, the SELECT list, ORDER BY, LIMIT.
tries = {
    "alias in WHERE":      "SELECT title, round(price_cents / 100.0, 2) AS price FROM products WHERE price > 20",
    "alias in ORDER BY":   "SELECT title, round(price_cents / 100.0, 2) AS price FROM products ORDER BY price DESC LIMIT 2",
    "alias in GROUP BY":   "SELECT city AS town, count(*) FROM customers GROUP BY town ORDER BY town",
    "aggregate in WHERE":  "SELECT customer_id FROM orders WHERE count(*) > 1 GROUP BY customer_id",
    "same, with HAVING":   "SELECT customer_id FROM orders GROUP BY customer_id HAVING count(*) > 1",
    "WHERE, then HAVING":  "SELECT customer_id, count(*) FROM orders WHERE placed_on >= '2026-02-01' GROUP BY customer_id HAVING count(*) >= 1 ORDER BY 1",
}
for label, sql in tries.items():
    try:
        print(f"{label:20}", db.execute(sql).fetchall())
    except psycopg.Error as e:
        print(f"{label:20}", e.sqlstate, e.diag.message_primary)
```

Output:

```text
alias in WHERE       42703 column "price" does not exist
alias in ORDER BY    [('Dictionary', Decimal('41.00')), ('Cookbook', Decimal('32.00'))]
alias in GROUP BY    [('Lima', 1), ('Oslo', 2), (None, 1)]
aggregate in WHERE   42803 aggregate functions are not allowed in WHERE
same, with HAVING    [(1,)]
WHERE, then HAVING   [(1, 1), (2, 1), (3, 1)]
```

The alias `price` does not exist yet when `WHERE` runs (42703), and an aggregate such as `count(*)` cannot be used in `WHERE`, because the groups have not been formed (42803). The same condition in `HAVING` works. The last line uses both: the `WHERE` drops January's order before grouping, and the `HAVING` then keeps groups of at least one row.

**Window functions** break the pipeline's one-row-per-group rule. A window function call "always contains an OVER clause"; `PARTITION BY` divides the rows into partitions, `ORDER BY` inside `OVER` orders them, and unlike a `GROUP BY` the function does not collapse the rows [PGWindowTut]. They run late: "after any grouping, aggregation, and HAVING filtering is performed" [PGTableExpr]. They are the standard tool for running totals, rankings and "the biggest order per customer". The block names the per-order totals with a **common table expression**, a `WITH` clause that the manual says "can be thought of as defining temporary tables that exist just for one query" [PGWith]. It then contrasts `GROUP BY` with windows, shows the three ranking functions on ties, and finds the top order per customer two ways.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = shop")

# A common table expression (WITH) names a subquery: one row per order, with its total.
TOTALS = """WITH order_totals AS (
   SELECT o.order_id, o.customer_id, o.placed_on, sum(i.qty * p.price_cents) AS cents
   FROM orders o JOIN order_items i USING (order_id) JOIN products p USING (product_id)
   GROUP BY o.order_id)"""
print("GROUP BY collapses:", db.execute(TOTALS + " SELECT customer_id, sum(cents) FROM order_totals GROUP BY customer_id ORDER BY 1").fetchall())
print("a window keeps rows:")
for row in db.execute(TOTALS + """ SELECT customer_id, order_id, cents,
                                sum(cents) OVER (PARTITION BY customer_id ORDER BY placed_on) AS running,
                                row_number() OVER (PARTITION BY customer_id ORDER BY cents DESC) AS biggest
                         FROM order_totals ORDER BY customer_id, placed_on"""):
    print("  ", row)

# Ties: three ranking functions disagree exactly when values tie.
print("ties:", db.execute("""SELECT s, row_number() OVER w, rank() OVER w, dense_rank() OVER w
                             FROM (VALUES (50), (50), (40)) AS t(s) WINDOW w AS (ORDER BY s DESC)""").fetchall())

# The biggest order of each customer, two ways. DISTINCT ON is PostgreSQL-specific.
a = db.execute(TOTALS + """ SELECT customer_id, order_id FROM (
                    SELECT customer_id, order_id, row_number() OVER (PARTITION BY customer_id ORDER BY cents DESC) AS rn
                    FROM order_totals) x WHERE rn = 1 ORDER BY 1""").fetchall()
b = db.execute(TOTALS + """ SELECT DISTINCT ON (customer_id) customer_id, order_id FROM order_totals
                  ORDER BY customer_id, cents DESC""").fetchall()
print("top order per customer:", a, "| same with DISTINCT ON:", a == b)
```

Output:

```text
GROUP BY collapses: [(1, Decimal('9300')), (2, Decimal('11600')), (3, Decimal('1800'))]
a window keeps rows:
   (1, 100, 6100, Decimal('6100'), 1)
   (1, 101, 3200, Decimal('9300'), 2)
   (2, 102, 11600, Decimal('11600'), 1)
   (3, 103, 1800, Decimal('1800'), 1)
ties: [(50, 1, 1, 1), (50, 2, 1, 1), (40, 3, 3, 2)]
top order per customer: [(1, 100), (2, 102), (3, 103)] | same with DISTINCT ON: True
```

`GROUP BY` returns one row per customer. The window query returns every order, with a running total (Ada's second order shows 9,300, the sum so far) and a rank within the customer. On ties, the manual defines `rank` as "the row_number of the first row in its peer group", with gaps [PGWindowFn]: two rows score 50, so `row_number` gives 1 and 2, `rank` gives 1 and 1, and `dense_rank` gives 1 and 1; the next score gets 3, 3 and 2. `row_number` picks an arbitrary winner among ties unless the `ORDER BY` is made unique. The last line gets the same answer from `DISTINCT ON`, a PostgreSQL extension that keeps the first row of each group, where "first" is unpredictable unless `ORDER BY` fixes it [PGSelect].

## 8. You say what, not how

None of these queries says which table to read first, how to find Ada's rows, or in what order to loop. They describe a result, and the database picks a plan (lecture 5). This is Codd's data independence: programs "should remain unaffected when the internal representation of data is changed" [Codd1970]. His own paper already names a limit. He wrote that an index is usually thought of as "a purely performance-oriented component of the data representation" that "tends to improve response to queries and updates and, at the same time, slow down response to insertions and deletions". He lists three dependencies that systems of his day built into programs: "ordering dependence, indexing dependence, and access path dependence" [Codd1970]. SQL removed the third, since a query never follows a path you named. Indexes do not change what a query returns, but they change what it costs, and the cost moves to writes; lecture 2 measures that.

Codd's operations return relations: restriction (keep rows that satisfy a condition), projection (keep some columns) and joins [Codd1970]. Today these are written selection ($\sigma$), projection ($\pi$) and join ($\bowtie$), with union and difference, and every `SELECT` can be read as a pipeline of them. The block states a question in that algebra, on Python sets, and in SQL: which customers bought the Atlas (product 10) but never the Bible (product 11)?

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = shop")

def rel(sql):                      # a relation: a SET of tuples, so order and duplicates vanish
    return frozenset(db.execute(sql).fetchall())

customers = rel("SELECT customer_id, name, city FROM customers")
orders = rel("SELECT order_id, customer_id FROM orders")
items = rel("SELECT order_id, product_id FROM order_items")

def select(r, pred): return frozenset(t for t in r if pred(t))                  # sigma
def project(r, *idx): return frozenset(tuple(t[i] for i in idx) for t in r)     # pi
def join(r, s, i, j): return frozenset(a + b for a in r for b in s if a[i] == b[j])

# "Customers who bought product 10 but never product 11", as algebra:
bought = lambda pid: project(join(orders, select(items, lambda t: t[1] == pid), 0, 0), 1)
ids = bought(10) - bought(11)
print("algebra:", sorted(project(join(customers, ids, 0, 0), 1)))

print("SQL    :", sorted(db.execute("""
    SELECT c.name FROM customers c WHERE c.customer_id IN (
      SELECT o.customer_id FROM orders o JOIN order_items i USING (order_id) WHERE i.product_id = 10)
    AND c.customer_id NOT IN (
      SELECT o.customer_id FROM orders o JOIN order_items i USING (order_id) WHERE i.product_id = 11)""").fetchall()))

# SQL tables are bags: the same city can appear twice unless you ask for DISTINCT.
print(db.execute("SELECT count(*), count(city), count(DISTINCT city) FROM customers").fetchone())
print(sorted(project(customers, 2), key=str))   # as a set, Oslo appears once
```

Output:

```text
algebra: [('Bo',)]
SQL    : [('Bo',)]
(4, 3, 2)
[('Lima',), ('Oslo',), (None,)]
```

Both give Bo. The algebra works on sets, so duplicates vanish by construction. SQL works on bags. The table has 4 customers, but `count(city)` is 3 because the NULL is skipped, and `count(DISTINCT city)` is 2. A set of the same column has 3 members, Lima, Oslo and NULL, because Python treats `None` as a value, whereas `count(city)` skips NULLs. The set operators `UNION`, `INTERSECT` and `EXCEPT` drop duplicates unless you add `ALL` [PGUnion].

## 9. Writing data: insert-or-update

Reading is half of SQL. The usual write that is not a plain `INSERT` is "insert it, or update it if it is already there". Done as a `SELECT` followed by an `INSERT` or `UPDATE`, it has a race: two sessions can both see "not there". PostgreSQL's answer is `INSERT ... ON CONFLICT`. The manual says `ON CONFLICT DO UPDATE` "guarantees an atomic INSERT or UPDATE outcome; provided there is no independent error, one of those two outcomes is guaranteed, even under high concurrency" [PGInsert]. `RETURNING` gives back the rows the statement wrote, so the application needs no second query. The block keeps a stock table.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = shop")
db.execute("DROP TABLE IF EXISTS stock")
db.execute("CREATE TABLE stock (product_id int PRIMARY KEY REFERENCES products, qty int NOT NULL CHECK (qty >= 0))")

up = """INSERT INTO stock VALUES (%s, %s) ON CONFLICT (product_id) DO UPDATE SET qty = stock.qty + EXCLUDED.qty
        RETURNING product_id, qty"""
print("first delivery of product 10 :", db.execute(up, (10, 5)).fetchall())
print("second delivery of product 10:", db.execute(up, (10, 3)).fetchall())
skip = "INSERT INTO stock VALUES (10, 99) ON CONFLICT DO NOTHING RETURNING product_id"
print("DO NOTHING on a conflict     :", db.execute(skip).fetchall(), "(no row comes back)")
try:
    db.execute("INSERT INTO stock VALUES (10, -50) ON CONFLICT (product_id) DO UPDATE SET qty = stock.qty + EXCLUDED.qty")
except psycopg.Error as e:
    print("update branch still obeys CHECK:", e.sqlstate)
print("stock:", db.execute("SELECT * FROM stock").fetchall())
```

Output:

```text
first delivery of product 10 : [(10, 5)]
second delivery of product 10: [(10, 8)]
DO NOTHING on a conflict     : [] (no row comes back)
update branch still obeys CHECK: 23514
stock: [(10, 8)]
```

The first delivery inserts the row (5), and the second finds it and adds (8). `DO NOTHING` skips the row and, because nothing was written, `RETURNING` returns nothing: the application must handle "no row came back". The update branch still obeys the `CHECK` constraint. This is one statement and one atomic step. What it does under concurrent transactions at each isolation level is the subject of lectures 3 and 4.

## 10. Types that cost money

Two type choices cause more production bugs than most SQL errors. The first is money. The manual says `numeric` "is especially recommended for storing monetary amounts and other quantities where exactness is required", and that the floating-point types are inexact [PGNumeric]. The lecture stores prices as integer cents, which is exact and fast; `numeric` is the choice when fractions of a unit matter. The second is time. A `timestamptz` input with an offset "will be converted to UTC", and "the originally stated or assumed time zone is not retained"; a `timestamp` (without zone) "will silently ignore any time zone indication" [PGDateTime]. The block shows both. The build I used has no time zone database, so a region name such as `America/New_York` fails here; it shows the instant at fixed offsets instead, and a real server will accept region names.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
one = lambda sql: db.execute(sql).fetchone()[0]
print("float8  0.1 + 0.2 = 0.3 ?", one("SELECT 0.1::float8 + 0.2::float8 = 0.3::float8"), "| 0.1 + 0.2 =", one("SELECT 0.1::float8 + 0.2::float8"))
print("numeric 0.1 + 0.2 = 0.3 ?", one("SELECT 0.1::numeric + 0.2::numeric = 0.3::numeric"))
print("sum of 1,000,000 x 0.1   : float8", one("SELECT sum(0.1::float8) FROM generate_series(1, 1000000)"),
      "| numeric", one("SELECT sum(0.1::numeric) FROM generate_series(1, 1000000)"))
print("integer cents, 1999 x 3  :", one("SELECT 1999 * 3"), "cents")

# One instant, shown at three offsets. (The Windows build used here has no time zone database, so region names
# such as 'America/New_York' fail; fixed offsets and GMT work everywhere.)
db.execute("SET TimeZone = 'GMT'")
instant = "'2026-03-01 12:00:00+00'::timestamptz"
for off in ("-05:00", "+00:00", "+09:00"):
    print(f"the instant at UTC{off}:", one(f"SELECT {instant} AT TIME ZONE INTERVAL '{off}'"))
print("timestamptz stores UTC:", one("SELECT '2026-03-01 12:00:00+05'::timestamptz"), "| timestamp drops the offset:", one("SELECT '2026-03-01 12:00:00+05'::timestamp"))
```

Output:

```text
float8  0.1 + 0.2 = 0.3 ? False | 0.1 + 0.2 = 0.30000000000000004
numeric 0.1 + 0.2 = 0.3 ? True
sum of 1,000,000 x 0.1   : float8 100000.00000133288 | numeric 100000.0
integer cents, 1999 x 3  : 5997 cents
the instant at UTC-05:00: 2026-03-01 07:00:00
the instant at UTC+00:00: 2026-03-01 12:00:00
the instant at UTC+09:00: 2026-03-01 21:00:00
timestamptz stores UTC: 2026-03-01 07:00:00+00:00 | timestamp drops the offset: 2026-03-01 12:00:00
```

`0.1 + 0.2 = 0.3` is false in `float8` (the sum is 0.30000000000000004) and true in `numeric`. Adding 0.1 a million times in `float8` gives 100000.00000133288, not 100000, while `numeric` gives exactly 100000.0. The same instant, 12:00 UTC, reads 07:00, 12:00 and 21:00 at three offsets, and the input `12:00:00+05` is stored as 07:00 UTC as a `timestamptz` but as 12:00, with the offset thrown away, as a `timestamp`. Store instants as `timestamptz` and convert at the edges.

## 11. The same SQL on two engines

Everything so far ran on PostgreSQL 16.2. SQLite is the database inside many apps and tests, and it differs in ways its manual states. It uses "a more general dynamic type system": the datatype of a value "is associated with the value itself, not with its container" [SQLiteTypes]. A column declared `integer` has an *affinity* for integers, but text that is not a well-formed number "is stored as text". Foreign key constraints are "disabled by default" and must be enabled by the application on each connection [SQLiteFK]. Since 3.37.0, a table declared `STRICT` enforces column types [SQLiteTypes]. The block runs the same statements on both engines. SQLite here is the 3.49.1 build in Python's standard library; the documentation I read describes the latest release, 3.54.1.

```python
import os, sqlite3, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
pg = psycopg.connect(DSN, autocommit=True)
lite = sqlite3.connect(":memory:", isolation_level=None)
print("SQLite", sqlite3.sqlite_version, "| PostgreSQL", pg.execute("SHOW server_version").fetchone()[0])

setup = "CREATE TABLE parent (id integer PRIMARY KEY); CREATE TABLE child (n integer, p integer REFERENCES parent)"
pg.execute("DROP SCHEMA IF EXISTS dia CASCADE"); pg.execute("CREATE SCHEMA dia"); pg.execute("SET search_path = dia")
pg.execute(setup)
lite.executescript(setup)

def attempt(name, db, sql):
    try:
        db.execute(sql)
        print(f"{name:11} accepted: {sql}")
    except (psycopg.Error, sqlite3.Error) as e:
        print(f"{name:11} refused : {sql}  ->  {str(e).splitlines()[0][:100]}")

for stmt in ["INSERT INTO child VALUES (7, 99)", "INSERT INTO child VALUES ('abc', NULL)"]:
    attempt("PostgreSQL", pg, stmt)
    attempt("SQLite", lite, stmt)
print("SQLite stored:", lite.execute("SELECT n, typeof(n) FROM child").fetchall())

lite.execute("PRAGMA foreign_keys = ON")           # off by default, per connection
lite.execute("DELETE FROM child")
attempt("SQLite+FK", lite, "INSERT INTO child VALUES (7, 99)")
lite.execute("CREATE TABLE strict_t (n integer) STRICT")
attempt("SQLite STRICT", lite, "INSERT INTO strict_t VALUES ('abc')")
```

Output:

```text
SQLite 3.49.1 | PostgreSQL 16.2
PostgreSQL  refused : INSERT INTO child VALUES (7, 99)  ->  insert or update on table "child" violates foreign key constraint "child_p_fkey"
SQLite      accepted: INSERT INTO child VALUES (7, 99)
PostgreSQL  refused : INSERT INTO child VALUES ('abc', NULL)  ->  invalid input syntax for type integer: "abc"
SQLite      accepted: INSERT INTO child VALUES ('abc', NULL)
SQLite stored: [(7, 'integer'), ('abc', 'text')]
SQLite+FK   refused : INSERT INTO child VALUES (7, 99)  ->  FOREIGN KEY constraint failed
SQLite STRICT refused : INSERT INTO strict_t VALUES ('abc')  ->  cannot store TEXT value in INTEGER column strict_t.n
```

PostgreSQL refuses both statements. SQLite accepts both: the orphan row, and the text `'abc'` in an integer column, where `typeof` shows it stored as text. After `PRAGMA foreign_keys = ON` it refuses the orphan, and a `STRICT` table refuses the text. So whether a constraint exists is a property of the engine, its settings and your connection, and not of the schema text alone. A test suite that opens SQLite connections without the pragma will happily create orphan rows, and the same code against PostgreSQL will refuse them. That consequence is my inference from the two runs and the SQLite manual, not a measured failure of any real project. The practical rule is to test against the engine you deploy, with the settings you deploy. I did not open the MySQL manual for this lecture's constraint behavior, so I make no claim about it.

## Worked example

The bookshop has 4 customers, 4 products and 4 orders with 6 order lines. The question: how many orders and how much revenue does each customer have, including customers with none? The block asks it in SQL and recomputes the answer in plain Python from the same rows.

```python
import os, psycopg

DSN = os.environ.get("DSN", "postgresql://postgres@127.0.0.1:5432/postgres")
db = psycopg.connect(DSN, autocommit=True)
db.execute("SET search_path = shop")

# Revenue per customer, keeping customers with no orders (LEFT JOIN).
sql = """
SELECT c.name, count(DISTINCT o.order_id) AS orders,
       coalesce(sum(i.qty * p.price_cents), 0) AS cents
FROM customers c
LEFT JOIN orders o      ON o.customer_id = c.customer_id
LEFT JOIN order_items i ON i.order_id = o.order_id
LEFT JOIN products p    ON p.product_id = i.product_id
GROUP BY c.customer_id, c.name ORDER BY c.customer_id"""
got = db.execute(sql).fetchall()
for row in got:
    print(row)

# The same answer, computed in plain Python from the same lists.
customers = db.execute("SELECT customer_id, name FROM customers ORDER BY 1").fetchall()
orders = db.execute("SELECT order_id, customer_id FROM orders").fetchall()
items = db.execute("SELECT order_id, product_id, qty FROM order_items").fetchall()
price = dict(db.execute("SELECT product_id, price_cents FROM products").fetchall())
want = []
for cid, name in customers:
    mine = [oid for oid, c in orders if c == cid]
    want.append((name, len(mine), sum(q * price[pid] for oid, pid, q in items if oid in mine)))
print("matches plain Python:", got == want)

# How many rows does each join kind produce for customers and orders?
for kind in ["JOIN", "LEFT JOIN"]:
    n = db.execute(f"SELECT count(*) FROM customers c {kind} orders o ON o.customer_id = c.customer_id").fetchone()[0]
    print(f"{kind:9}", n, "rows")
```

Output:

```text
('Ada', 2, 9300)
('Bo', 1, 11600)
('Cy', 1, 1800)
('Di', 0, 0)
matches plain Python: True
JOIN      4 rows
LEFT JOIN 5 rows
```

Check Ada by hand. Order 100 is 1 Atlas at 2,500 plus 2 Bibles at 1,800, which is 6,100. Order 101 is 1 Cookbook at 3,200. Together they make 9,300 over 2 orders. Bo ordered 3 Atlases (7,500) and 1 Dictionary (4,100): 11,600. Cy has one Bible, 1,800. Di has no orders, and appears with 0 only because the query uses `LEFT JOIN`, and shows 0 and not NULL only because of `coalesce`. The query counts `DISTINCT order_id` because the join to order lines repeats each order once per line. Drop that `DISTINCT` and Ada would show 3 orders, Bo 2: the join fan-out of section 5.

## Limits and open questions

**What is established.** Established by the sources I opened and by runs on PostgreSQL 16.2 and SQLite 3.49.1: Codd's definition of relations, keys and data independence; Kent's informal normal forms; PostgreSQL's constraint errors and their codes; the NULL rules, `NOT IN` and `IS DISTINCT FROM`; the join row counts and where a filter belongs; the evaluation order errors; window and `ON CONFLICT` behavior on these inputs; SQLite's affinity, its foreign key default, and STRICT tables.

**Claimed or inferred, not tested.** That most real schemas should be normalized as far as the dependencies allow. It is common advice, and Kent himself says there is no obligation to fully normalize when performance requires otherwise [Kent1983]. Teams often denormalize on purpose to speed reads, and the cost is exactly the update anomaly of section 4. The decision is a trade-off, and the lecture gives no rule for it.

**Not covered.** Recursive queries, `MERGE`, views and triggers, JSON columns, and full-text search (System Design lecture 9). I did not open the MySQL manual for this lecture, so differences from InnoDB are left out. I did not compare these results with other versions of PostgreSQL, and every PostgreSQL manual page I cite is the version 16 page. All numbers here come from my own small runs on tiny tables, one connection at a time, on the Windows build of PostgreSQL 16.2 (a MinGW build) that the `pgserver` package ships. They show behavior, not performance.

**Not measured.** I did not measure how often application code, rather than the schema, is where a missing constraint shows up in real projects. That a schema that enforces a rule beats application code that enforces it is an argument from the single point of enforcement, not a measurement.

## In practice

**Decisions it informs.** Which facts live in which table, and what the key of each is. Which rules go in the schema (`NOT NULL`, `UNIQUE`, `CHECK`, foreign keys) rather than in application code. Whether to denormalize a column, and who owns keeping the copies equal. Which type holds money and which holds an instant.

**What to look for in a review.** Every foreign key column has a declared `REFERENCES`. Nullable columns that a `NOT IN` or a `<>` filter touches. `LEFT JOIN` followed by a `WHERE` on the right-hand table. A total taken after a join to a many-side table without `DISTINCT` or a pre-aggregation. A query that reads rows in "the order they come back" with no `ORDER BY`. `float` for money. `timestamp` for an instant. `SELECT *` in application code, which breaks when a column is added. A read-then-write that should be an `ON CONFLICT` statement. Values interpolated into SQL text; use bound parameters, as every block in this lecture does (the Security Foundations lecture on injection explains the threat).

**A check to put in the build.** A schema test that lists every `*_id` column without a foreign key, and a query test with a deliberate NULL in each nullable column the query touches. Run the tests on the engine you deploy, with the same settings.

**A metric to watch.** Constraint violations per day by error code (23503, 23505, 23514). A steady trickle is the database doing its job. A sudden rise means a new code path is writing data that the old one did not.

**Common mistakes at work.**

> **Common mistake.** Treating `id` as a business number. An identity value has gaps after every rollback and crash. Use a separate column, with its own generator, for numbers that must be gapless.

> **Common mistake.** Putting a filter on the right table of a `LEFT JOIN` in `WHERE`. The join becomes an inner join and the unmatched rows disappear without an error.

> **Common mistake.** Reading "no rows" as "no". With NULLs involved, a query can return nothing because the answer was unknown, as `NOT IN` did in section 5.

A concrete example: a nightly report of "customers with no orders this month" is written with `NOT IN (SELECT customer_id FROM orders ...)`. The day an import creates an order with a NULL `customer_id` (a missing `NOT NULL`), the report returns nobody, and no error is raised. The fix is two changes: `NOT NULL` on the column, and `NOT EXISTS` in the query.

## Explain it back

<details><summary>Prompt: Explain to a colleague why a database stores customers and orders in separate tables, and what a foreign key does.</summary>

A good explanation covers:

- Each fact stored once, linked by keys, so a change is one update and the data cannot disagree with itself.
- The wide-sheet failure: Ada in three rows, one updated, two cities for her.
- Primary key (unique, never NULL), foreign key (must point at an existing row), and what the database does on a violation (refuses, changes nothing).
- Where rules should live (in the table, for every program) and what a delete of a parent does by default.
- The price: most questions need a join.

</details>

<details><summary>Prompt: Explain NULL to someone who thinks it means zero or empty. Use NOT IN to show why it matters.</summary>

A good explanation covers:

- NULL means unknown, and a comparison with it is unknown, not true or false.
- A WHERE clause keeps only rows whose condition is true, so unknown acts like false in a filter.
- `NOT IN` with a NULL in the list returns nothing: `2 <> NULL` is unknown, and true AND unknown is unknown.
- The fixes: `NOT EXISTS`, `IS DISTINCT FROM`, or a `NOT NULL` constraint on the column.
- Other NULL behaviors: `sum` of no rows is NULL, `count(col)` skips NULL, `UNIQUE` allows many NULLs.

</details>

<details><summary>Prompt: Walk through how many rows each join kind returns for customers and orders, and where a filter on the right-hand table belongs.</summary>

A good explanation covers:

- Inner 4, left 5, right 4, full 5, cross 16, and why each number follows from the keys.
- Fan-out: joining to a many-side table multiplies the one side, so count `DISTINCT` or aggregate first.
- A condition in `WHERE` on the right table removes the NULL rows the join produced; the same condition in `ON` does not.
- The semi-join (`EXISTS`) and anti-join (`NOT EXISTS`) as ways to say "has a partner" and "has no partner" without multiplying rows.

</details>

<details><summary>Prompt: Explain the order in which a SELECT is evaluated, and use it to explain three errors a beginner meets.</summary>

A good explanation covers:

- FROM, then WHERE, GROUP BY, HAVING, the SELECT list, ORDER BY, LIMIT, with window functions after grouping and HAVING.
- Why an alias cannot be used in WHERE (the list is computed later) but can in ORDER BY.
- Why an aggregate cannot be used in WHERE and belongs in HAVING.
- Why a column that is not grouped must be inside an aggregate, unless the primary key determines it.
- What a window function does that GROUP BY does not: it keeps the rows.

</details>

## Interview questions

<details><summary>Question: What is the difference between an inner join and a left join, and what do right, full and cross joins do?</summary>

**Model answer.** An inner join keeps only pairs of rows where the condition is true. A left join also keeps every left row with no partner and fills the right columns with NULL. A right join is the mirror image, a full join keeps unmatched rows from both sides, and a cross join pairs every row with every row. In the bookshop, customers and orders give 4 rows inner (Di has no order), 5 left, 4 right (every order has a customer by the foreign key), 5 full and 16 cross. Row counts follow from the keys, and a one-to-many join repeats the one side, so a total taken after the join needs `DISTINCT` or a pre-aggregation.

**Common weak answer.** "A left join returns everything from the left table." Weak because it forgets that a left row with several partners appears several times, and that a `WHERE` on the right table silently turns the join back into an inner join.

**Follow-up: Why did my left join lose the customers with no orders?** A condition on the right-hand table sat in `WHERE`. The NULLs the join produced fail it. Move it into `ON`, or accept `OR o.order_id IS NULL`.

</details>

<details><summary>Question: Why does `NOT IN` sometimes return no rows at all?</summary>

**Model answer.** If the list contains a NULL and no value equals the left side, `x NOT IN (...)` is unknown, not true, because comparing with NULL is unknown and true AND unknown is unknown. A WHERE clause keeps only true. In the run, `city NOT IN ('Lima', NULL)` kept nobody and the complaints query returned an empty list. Use `NOT EXISTS`, which tests for the absence of a matching row, or `IS DISTINCT FROM`, or declare the column `NOT NULL` so the problem cannot arise.

**Common weak answer.** "NULL is just empty, so it should be ignored." Weak because NULL is unknown, and unknown propagates through comparisons and logic; it is not skipped.

**Follow-up: What does `NULL AND false` give?** False. No value for the unknown could make the conjunction true, so the result is certain.

</details>

<details><summary>Question: What are the normal forms, and when would you denormalize?</summary>

**Model answer.** In Kent's plain terms: first normal form is the shape of a record (the same fields, no repeating groups). Second and third say a non-key field must be a fact about "the whole key, and nothing but the key": second is violated when a field depends on part of a composite key, third when it depends on another non-key field. The wide sheet of the lecture breaks both: `product_id` determines the title (part of the key) and `customer_id` determines the city (a non-key fact), and the update anomaly follows. I would denormalize for read speed when the copy has an owner and a way to be corrected, and I would say that I accept the anomaly in exchange. Kent himself says there is no obligation to fully normalize when performance requires otherwise.

**Common weak answer.** "Always normalize to third normal form." Weak because it ignores the cost to retrieval, which the author of the plain-language guide states, and it gives no way to decide.

**Follow-up: Can I prove a functional dependency from the data?** No. Data can refute one, never prove it: `city -> customer_id` held in the sample only because Di has no orders. The rule comes from what the business means.

</details>

<details><summary>Question: Why can't I use a column alias in `WHERE`, and what is the difference between `WHERE` and `HAVING`?</summary>

**Model answer.** A SELECT is evaluated as FROM, WHERE, GROUP BY, HAVING, the SELECT list, ORDER BY, LIMIT. The alias is defined by the SELECT list, which runs after WHERE, so WHERE cannot see it (error 42703); the manual says output names work in ORDER BY and GROUP BY but not in WHERE or HAVING. WHERE filters rows before grouping, HAVING filters the groups that GROUP BY produced, so an aggregate can appear in HAVING and not in WHERE (42803). Window functions run after grouping and HAVING.

**Common weak answer.** "HAVING is WHERE for aggregates." Weak because it hides the order: a filter that could go in WHERE should, because it removes rows before grouping.

**Follow-up: Why must a non-aggregated column appear in GROUP BY?** Otherwise the value is ambiguous inside a group. If the primary key is grouped, the other columns of that table are determined by it, and PostgreSQL accepts them.

</details>

<details><summary>Question: Write a query for the biggest order of each customer. What is the difference between `row_number`, `rank` and `dense_rank`?</summary>

**Model answer.** A window function: `row_number() OVER (PARTITION BY customer_id ORDER BY cents DESC)` in a subquery, filtered to 1; or, in PostgreSQL, `DISTINCT ON (customer_id) ... ORDER BY customer_id, cents DESC`. Both gave the same orders in the run. A window function keeps every row, unlike `GROUP BY`. On ties, `row_number` numbers the rows arbitrarily (1, 2, 3), `rank` gives equal rows the same number and leaves a gap (1, 1, 3), and `dense_rank` leaves no gap (1, 1, 2). If ties matter, make the `ORDER BY` unique.

**Common weak answer.** "Use `GROUP BY customer_id` and `max(cents)`." Weak because that returns the amount but not the order that has it; getting the row needs a join back or a window function.

**Follow-up: Is `DISTINCT ON` standard SQL?** No, it is a PostgreSQL extension. Its first row per group is unpredictable unless `ORDER BY` fixes it.

</details>

<details><summary>Question: How do you choose a primary key, and what surprises people about auto-generated ids and `UNIQUE`?</summary>

**Model answer.** A surrogate key (an identity column) never changes, so foreign keys never need rewriting; the meaningful value (an email) still gets its own `UNIQUE` constraint. A natural key that changes forces `ON UPDATE CASCADE` on every referring table, as the tickets example shows. Identity values come from a sequence, which is not transactional: a rolled-back insert burns an id (1, 3 in the run), so ids have gaps and must not be used as gapless numbers. `UNIQUE` allows many NULLs by default; PostgreSQL 16 has `NULLS NOT DISTINCT` to forbid that.

**Common weak answer.** "Use a UUID, or use email because it is unique." Weak because a natural key changes and a UUID alone does not enforce the real-world uniqueness of the person or email.

**Follow-up: How would you insert a row only if it does not exist, without a race?** `INSERT ... ON CONFLICT DO NOTHING`, or `DO UPDATE` when the row should be changed, which the manual says is an atomic insert-or-update outcome even under high concurrency.

</details>

<details><summary>Question: How should an application store money and timestamps?</summary>

**Model answer.** Money as integer minor units (cents) or `numeric`, never a float: in the run, `0.1 + 0.2 = 0.3` was false in `float8` and a million additions of 0.1 gave 100000.00000133288, while `numeric` was exact. Instants as `timestamptz`, which stores UTC and displays in the session's zone; `timestamp` without a zone silently drops an offset (`12:00:00+05` stayed 12:00), so two clients can store different instants as the same value.

**Common weak answer.** "Use a double, it is faster." Weak because the saving is not worth values that cannot be compared for equality, and the manual says `numeric` is recommended for money.

**Follow-up: What would you check in a review?** Every column that holds money or time has the right type, and application code never builds SQL text with values in it.

</details>

## Check yourself

<details><summary>Why does Di appear in a left join of customers and orders, but not in an inner join?</summary>An inner join keeps only pairs of rows where the condition is true, and Di has no order to pair with. A left join also keeps every left-hand row that found no partner and fills the right-hand columns with NULL. That is why the left join gave 5 rows and the inner join 4.</details>

<details><summary>Customer Ada lives in Oslo, yet `city NOT IN ('Lima', NULL)` returns no rows at all. Why?</summary>For Ada, `'Oslo' <> 'Lima'` is true but `'Oslo' <> NULL` is unknown, and true AND unknown is unknown. A WHERE clause keeps only rows whose condition is true, so Ada is dropped, and so is every other row. Use `IS DISTINCT FROM`, or `NOT EXISTS`, or remove NULLs from the list.</details>

<details><summary>You delete customer 1, but orders still refer to her. What does PostgreSQL do by default, and what could you declare instead?</summary>The default, NO ACTION, raises error 23503 and the delete changes nothing. Declaring `ON DELETE CASCADE` on the foreign key would delete her orders along with her. `ON DELETE RESTRICT` also refuses, and unlike NO ACTION it cannot be deferred to later in the transaction.</details>

<details><summary>Why does `orders` store `customer_id` and not the customer's name and city?</summary>A fact stored once cannot disagree with itself. If every order repeated Ada's city, a move would need many updates, and one missed row would leave two cities for her. With the key, her city lives in one row and a join finds it when needed.</details>

<details><summary>A query says `WHERE price > 20` where `price` is an alias defined in the SELECT list. What happens, and why does `HAVING count(*) > 1` work when `WHERE count(*) > 1` does not?</summary>The alias is refused (42703), because the SELECT list is evaluated after WHERE. An aggregate is refused in WHERE (42803) because the groups do not exist yet, while HAVING filters the groups that GROUP BY formed.</details>

## References
