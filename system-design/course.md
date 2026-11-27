---
slug: system-design
title: System Design for Working Engineers
shelf: systems
promise: Turn a user need into a service design with explicit numbers, trade-offs, and failure behavior.
visibility: public
order: 1
cover: { color: "#2a6fb5", accent: "#ffd447", motif: "boxes-and-arrows" }
alert: c5
---
System design is the work of deciding what a service must do, how fast and how reliably, and what it may cost, then choosing parts that meet those numbers. This course runs one small example, a ticket-sales service called Box Office, from first requirement to design review. Every lecture ends in numbers you can reproduce and a decision you can defend.

## How the diagrams use color

One color means one thing in every diagram of this course.

| Color | Meaning |
|---|---|
| `--c1` | A client, a user, or a request on its way in |
| `--c2` | Our own service code |
| `--c3` | Stored state: a database, a replica, a log |
| `--c4` | Buffered work: a queue, a cache, a waiting room |
| `--c5` | Failure, rejection, or an error |
| `--c6` | A control: a budget, limit, deadline, breaker, or quorum |
| `--accent` | The one thing to look at first |
| `--muted` | Labels and context that matter less |

Dashed outlines mean "not ours": a dependency run by someone else.
