---
slug: distributed-systems
title: "Distributed Systems: Coordination Under Failure"
shelf: systems
promise: Explain what changes when independent machines talk over an unreliable network, and predict what a replicated, transacting system does when a machine, a message or a clock goes wrong.
visibility: public
order: 2
cover: { color: "#c9a0b5", accent: "#6b2a7a", motif: "nodes-and-links" }
alert: c5
---
**Diagram colors in this course.** One meaning per color, in every lecture and every video script. In diagrams use the variable. In video scripts use the name in the last column (never a hue such as "blue").

| Variable | Meaning | Examples | Name in video scripts |
|---|---|---|---|
| `var(--c1)` | A client or a caller | the program that sends a request, a user's session | client color |
| `var(--c2)` | A node: a server, a replica, a process | the leader, a follower, a participant, a worker | node color |
| `var(--c3)` | Stored state | a log entry, a disk record, a value that is durable | state color |
| `var(--c4)` | A message in flight, or time | an arrow carrying a request or a vote, a clock, a timeout bar | message color |
| `var(--c5)` | Failure | a crash, a lost message, a stale or conflicting value, a blocked participant | alert color |
| `var(--c6)` | Agreement | a vote granted, a quorum, a committed entry, a decision everyone shares | agreement color |
| `var(--accent)` | The one thing to look at first | the pair of events, the window, the number the lecture is about | highlight color |
| `var(--muted)` / `var(--border)` | Neutral structure | lifelines, outlines, axes, secondary labels | neutral color |
| `currentColor` / `var(--fg)` | Text | all labels | text color |

Lifelines and axes are drawn in the neutral color. A dashed outline means a boundary or a thing that is not there (a lost message, a late reply). A box with a colored outline and a light tint of that color is the default node; text inside it is always the text color. Bars that stand for an amount of a thing are filled with that thing's color. This course declares `alert: c5`, so on its pages the failure color is a rose instead of the amber that other courses show.

Distributed systems are programs that run on several machines which can fail separately and talk only by messages that can be late, lost or repeated. Most of the subject is one question asked eight ways: how do the parts keep one story straight when any of them, or any of the messages, can go wrong without anyone noticing? The course starts with the facts that make this hard (partial failure and bad clocks), builds the safe retry, then the replicated log and the consensus protocol that orders it, names what a reader may see from such a system, and closes with transactions across machines, data processing at scale and recovery.

Every lecture has numbers you can reproduce, from small simulations whose code is printed in the lecture and whose assumptions are stated. Those results are mine, not claims about your system. The first-wave lectures on system design (idempotency, quorums, retries) are the prerequisites; this course goes deeper rather than repeating them.
