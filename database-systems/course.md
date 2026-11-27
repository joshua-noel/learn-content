---
slug: database-systems
title: "Database Systems: State, Queries, and Transactions"
shelf: foundations
promise: Explain how a relational database stores, finds, updates, copies and recovers application state, and predict what two concurrent sessions will see.
visibility: public
order: 4
cover: { color: "#ece9e1", accent: "#c8372d", motif: "grid" }
alert: c5
---
**Diagram colors in this course.** One meaning per color, in every lecture and every video script. In diagrams use the variable. In video scripts use the name in the last column (never a hue such as "blue").

| Variable | Meaning | Examples | Name in video scripts |
|---|---|---|---|
| `var(--c1)` | A client: a session, a transaction or a query on its way in | session A, session B, a `SELECT` | client color |
| `var(--c2)` | A path to data: an index or a plan step | a B-tree node, an index scan, a join operator | path color |
| `var(--c3)` | Stored rows: a table, a page, a row version | the heap, a tuple with its `xmin` and `xmax`, a partition | row color |
| `var(--c4)` | A log, a cache or a copy | the write-ahead log, the buffer cache, a replica, a backup | copy color |
| `var(--c5)` | Conflict, failure or waste | an anomaly, a serialization failure, a dead row version, a lag that hurts | alert color |
| `var(--c6)` | A guard: a rule that decides what may happen | a lock, a snapshot, a constraint, an isolation level, a commit | guard color |
| `var(--accent)` | The one thing to look at first | the row, the page or the number the lecture is about | highlight color |
| `var(--muted)` / `var(--border)` | Neutral structure | axes, outlines, arrows, secondary labels | neutral color |
| `currentColor` / `var(--fg)` | Text | all labels | text color |

Two sessions that run side by side are both the client color; they are told apart by their labels and their lanes, never by a second hue. A box with a colored outline and a light tint of that color is the default element; text inside it is always the text color. Bars that stand for an amount are filled with the color of the thing they count. A dashed outline means a thing that is not there yet or is not visible to the reader (a row version the snapshot cannot see). This course declares `alert: c5`, so on its pages the alert color is a rose instead of the amber that other courses show.

A database is a program that keeps your state safe while many things try to change and read it at once. This course opens the box. It starts with the relational model and SQL, then goes under the table to the B-tree that finds a row, the row versions that let readers and writers work without waiting, and the anomalies that appear when two transactions interleave. It then follows a query through the planner, copies changes to other machines, divides data across them, and changes a schema without losing anything.

The examples run on real databases: PostgreSQL 16 for most of the course, with SQLite and MySQL/InnoDB named only where their manuals say something different. Every lecture prints the numbers it quotes. Numbers from my own runs are labeled as mine, with the software version and the settings, because they describe one machine and one run, not your system. The first-wave lecture on data models and transaction boundaries (System Design, lecture 3) is the design-level view of the same material; this course goes one level down and does not repeat it.

The eight lectures, in order:

1. Relational models and SQL.
2. Indexes and B-trees.
3. Transactions and MVCC.
4. Isolation anomalies.
5. Query plans.
6. Replication.
7. Partitioning.
8. Schema evolution and recovery.
