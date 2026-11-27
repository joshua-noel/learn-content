---
slug: security-foundations
title: "Security Foundations: Boundaries, Identity, and Threats"
shelf: systems
promise: Find the trust boundaries in a system and reduce what a compromised component can do.
visibility: public
order: 3
cover: { color: "#2f6b57", accent: "#f0a35e", motif: "lock" }
alert: c6
---
**Diagram colors in this course.** One meaning per color, in every lecture and every video script. In diagrams use the variable. In video scripts use the name in the last column (never a hue such as "red").

| Variable | Meaning | Examples | Name in video scripts |
|---|---|---|---|
| `var(--c2)` | Our own code: a process or service we run | the API, a worker, a login handler, a filter we wrote | our-code color |
| `var(--c3)` | An asset: stored data, a secret or a record worth protecting | a database, a file store, a key, a password hash, a log | asset color |
| `var(--c4)` | A party outside our code: a user, a client, a third-party service | a visitor, a browser, an email provider | outside-party color |
| `var(--c5)` | A control: a check, filter, policy or limit that decides | a permission check, a parameterized query, a sandbox limit | control color |
| `var(--c6)` | Hostile or failing: an attacker, hostile input, a blocked or failed step | attacker-chosen bytes, a rejected request, a breach path | alert color |
| `var(--accent)` | A trust boundary: the line where the level of trust changes (dashed outline) | the edge of the internet zone, a process boundary, a sandbox wall | boundary color |
| `var(--muted)` / `var(--border)` | Neutral structure | arrows, outlines, labels | neutral color |
| `currentColor` / `var(--fg)` | Text | all labels | text color |

`--c1` is not used in this course. Arrows are `var(--muted)` unless they carry attacker-chosen data, which takes the alert color. A dashed accent outline always means a boundary. Bars that stand for amounts are filled with the color of the thing they count.

This course follows one small service, called Parcel, from first sketch to design review. Parcel lets people upload files and share them by link. It is small on purpose: a browser, an API, a database, a file store, a worker that makes thumbnails and an email provider. Every lecture asks one question of it. What is worth protecting, and from whom? Who is acting, and what may they do? How little power can each part have? What can cryptography promise, and what can it not? How does data turn into instructions? What contains a part that is already compromised? What do the logs say when something goes wrong? Does the design survive a review against its own threat model? And how does what runs in production trace back to who wrote it and who built it?

The aim is defensive. Each attack in the lectures is shown at the level needed to design the defense, run against throwaway in-memory data, and followed by the fix. The agent-specific side of the same ideas, prompt injection, sandboxing an agent's code and brokering its credentials, is in the Agent Systems course; here the ideas are general, and those lectures are linked where they extend them.

The nine lectures, in order:

1. Assets and threat models.
2. Authentication and authorization.
3. Least privilege.
4. Cryptography in software.
5. Input handling and injection.
6. Isolation and sandboxing.
7. Secure operations.
8. Security review.
9. The software supply chain and the build pipeline.
