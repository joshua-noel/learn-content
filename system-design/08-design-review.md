---
format: 2
course: system-design
order: 8
slug: design-review
title: Design review
promise: Compare design alternatives against the same workload, failure, and cost numbers, write a decision that names what you gave up and what would change your mind, and defend it when someone asks "why not X?".
visibility: public
video: false
minutes: 48
objectives:
  - "Run a design review as a calculation: workload, objective, alternatives, failures, cost."
  - Compute how three alternatives for a ticket sale differ in rejected requests, waiting time, and server-hours, and find the one measured number that flips the choice.
  - Walk each dependency through slow, dead, and wrong, and say what the service does.
  - Write a decision record with a status, a trade-off, a revisit trigger, and the checks you did not make.
  - Answer "why not a Redis lock, a queue, or another store?" with numbers and a named trade-off.
prerequisites:
  - requirements-workload-slos
  - api-contracts-safe-change
  - data-models-transaction-boundaries
  - caches-queues-backpressure
  - partitioning-replication-consistency
  - reliability-controls
  - observability-incident-clues
sources:
  - { id: AWSReliability, title: "AWS Well-Architected Framework, Reliability Pillar (overview)", url: "https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html", used_for: "the four areas of reliability practice; testing and recovery as part of design" }
  - { id: AWSRecovery, title: "AWS Well-Architected, Reliability Pillar: REL13-BP01 Define recovery objectives for downtime and data loss, and REL09-BP04 Perform periodic recovery of the data (both pages marked for historical reference; opened 25 November 2026)", url: "https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_objective_defined_recovery.html", used_for: "RTO and RPO; restore tests" }
  - { id: MIT5840, title: "MIT 6.5840 (2026) schedule", url: "https://pdos.csail.mit.edu/6.824/schedule.html", used_for: "the topics a distributed-systems course covers; lecture 11 notes on the cost of atomic commit" }
  - { id: DDIAHome, title: "Martin Kleppmann, Designing Data-Intensive Applications (book site)", url: "https://dataintensive.net/", used_for: "the book's stated aim: compare designs, trade-offs and limitations" }
  - { id: SRESLO, title: "Google SRE book, Chapter 4: Service Level Objectives", url: "https://sre.google/sre-book/service-level-objectives/", used_for: "choosing targets: avoid absolutes, do not pick from current performance, have few SLOs" }
  - { id: SRECascade, title: "Google SRE book, Chapter 22: Addressing Cascading Failures", url: "https://sre.google/sre-book/addressing-cascading-failures/", used_for: "load testing, graceful degradation that stays simple" }
  - { id: SREConsensus, title: "Google SRE book, Chapter 23: Managing Critical State: Distributed Consensus for Reliability", url: "https://sre.google/sre-book/managing-critical-state/", used_for: "minimum of three replicas; majority quorums" }
  - { id: AWSBacklogs, title: "Amazon Builders' Library: Avoiding insurmountable queue backlogs", url: "https://builder.aws.com/content/3EuRcgkTP1MI0c7zM8W6HL3WIqA/avoiding-insurmountable-queue-backlogs", used_for: "backpressure is a business decision; accepting orders despite a backlog" }
  - { id: Nygard, title: "Michael Nygard, Documenting Architecture Decisions (blog post, 15 November 2011; opened 25 November 2026)", url: "https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions", used_for: "the architecture decision record format and its status values" }
  - { id: WorkbookCanary, title: "Google SRE Workbook, Chapter 16: Canarying Releases (opened 25 November 2026)", url: "https://sre.google/workbook/canarying-releases/", used_for: "deploy safety as a review area; canary against control; rollback" }
  - { id: HelloTicket, title: "Hello Interview, Design Ticketmaster (public problem breakdown; opened 25 November 2026)", url: "https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster", used_for: "the usual interview alternatives for seat holds, and which items interviewers treat as out of scope" }
  - { id: KleppmannLock, title: "Martin Kleppmann, How to do distributed locking (blog post, 8 February 2016; opened 25 November 2026)", url: "https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html", used_for: "locks for efficiency against locks for correctness; leases, process pauses and fencing tokens" }
checked: 2026-11-25
---
## In brief

Picture three friends planning a trip. One wants a plane, one a train, one a car.

If they argue by feeling, the loudest friend wins. If they argue by numbers, the talk changes. How long does each take? What does each cost? What if the car breaks down halfway? What if the train is canceled? The answers go into a small table, the same questions for every option, and the table decides most of it. What is left is a real choice: a faster trip that costs more, or a slower one that costs less.

A design review is that table for a software system. You do not ask "is this a good design?" You ask the same questions of every option. How much work arrives, and how bursty is it? What did we promise, and does each option keep the promise? What happens when each part is slow, dead, or wrong? What does each option cost to build and to run? Then you write down the choice, what you gave up, and what new fact would make you choose again. That last part matters. A decision with no note about its limits looks like a law, and people follow it long after the facts changed.

A good review is short, specific, and a little uncomfortable. It finds the one number that nobody had checked. And when someone asks "why not just use X?", the answer is a number and a trade-off, not a preference.

Where the analogy breaks: a trip is taken once, and you will know soon whether you chose well. A service runs for years, under loads and failures that nobody has seen yet. You will never fully know whether the choice was right, so the review must also decide what to measure afterward, to find out early that it was wrong. This lecture reviews a design that already exists. Running a design from a blank page, in interview order, is Lecture 10.

## 1. A review is a calculation

Most arguments about design are arguments about unstated numbers. One person pictures 30 requests per second and another pictures 1,500. A review starts by writing the numbers down: average, peak hour, and the worst burst (Lecture 1). It writes the objectives as measurable sentences with budgets. Then each alternative is run against them.

The Google SRE book gives rules for objectives that apply in a review too. Do not choose a target from current performance. Avoid absolutes. Have as few objectives as possible [SRESLO]. A target such as "always available" cannot be checked, so it cannot discriminate between alternatives.

Every number in a review comes from one of three places, and you should mark which. It may come from a **source** (the 14.4 burn rate). It may be a **computation** from definitions (the availability arithmetic). Or it may be a **simulation** under stated assumptions (a retry storm, a sale). The simulations include independent failures, even arrivals, a rejection costing a tenth of the work of service. A review that treats a model result as a measurement is the common error. The SRE book's advice not to choose a target "based on current performance" [SRESLO] has a twin for reviews: do not choose a design based on the performance of a model.

![[diagram: 08-review-loop | A review loop: write the workload and objectives, list alternatives, walk the failures, compute cost, decide, then test the decision.]]

## 2. The questions every design must answer

Use the same questions on every design. The first eight point back to a lecture. The last group names areas this course has not taught, and a design is not complete until it has answers to those too.

| # | Question | Lecture |
|---|---|---|
| 1 | What is the average, peak, and burst rate? What are the SLOs and budgets? | 1 |
| 2 | What does each API promise? Which calls are idempotent? Which changes would break callers? | 2 |
| 3 | Who owns each fact? What must be atomic, and at what isolation level? | 3 |
| 4 | Where do caches and queues sit, with what bounds? What is rejected, and when? | 4 |
| 5 | How is data partitioned and replicated? What happens in a partition? | 5 |
| 6 | What are the deadlines, retry budgets, breakers, bulkheads, and degraded modes? | 6 |
| 7 | What pages a person? How would we find the cause of a slow request? | 7 |
| 8 | What does it cost, what is the simplest alternative, and what did we not check? | 8 |

The missing areas, each as a question the review must ask:

| Area | Question | Where to look |
|---|---|---|
| Security and access | Who may call each endpoint and change each record? What does a stolen credential reach? | The security foundations course, lectures on least privilege and secure operations |
| Data retention and privacy | What personal data is stored, for how long, and who can delete it? | Your legal and privacy owners; not covered in this course |
| Deploy and rollback | How does a change reach production, on how much traffic first, and how is it undone? | SRE Workbook chapter 16 on canarying [WorkbookCanary] |
| Backup and restore | What is the recovery time objective (RTO) and recovery point objective (RPO), and has a restore been tried? | Lecture 6; the AWS reliability pillar [AWSRecovery] |
| Cost beyond servers | What do building, running and being on call for each alternative cost in people? | Your own planning numbers |

Lecture 6 defines the **RTO** and **RPO** and the recovery strategies that meet them; AWS words them the same way, as the maximum acceptable delay before service is restored and the maximum acceptable time since the last data recovery point [AWSRecovery]. The same AWS guidance says to restore from a backup periodically, because a backup that has never been restored is a hope. Those pages carry a notice that they are for historical reference and will be deprecated, so re-read the current whitepaper before you cite a recommendation.

A design that cannot answer a question has found its next task. It has not failed. The eight lecture questions map one to one onto the lectures, which tempts you to think a design that answers them is complete. It is not: the second table is the list of what would otherwise be missed. Public interview material treats several of these areas, for example privacy, backups and deployment, as "below the line" for a time-limited session [HelloTicket]. That is a fair choice for 45 minutes. It is not a fair choice for a review of a system you will operate.

## 3. Alternatives on the same numbers

Box Office plans its next big sale: 15,000 buyers arrive within 30 seconds, each making one hold attempt. That is 500 holds per second. The holds are 250 per second averaged over the minute, but buyers press "hold" in the first seconds: if all 15,000 holds come in the first 30 seconds, that is 500 per second, the figure Lectures 4, 6 and 8 use. One database primary can complete 400 holds per second. Three alternatives:

- **A. Direct.** All buyers hit the service. A bounded queue of 1,600 rejects when full (Lecture 4).
- **B. Waiting room.** A cheap front page admits buyers at 400 per second and shows a queue position. The hold step sees only admitted buyers.
- **C. Partitioned.** Inventory is split into 4 sections on 4 primaries, each with capacity 400. No waiting room.

The comparison is small enough to run. This script is the model: arrivals even over 30 seconds, deterministic service, no retries, and no abandonment unless a line says so. These are my assumptions, and the output is a model result, not a measurement. The cost lines use Lecture 1's assumptions: 40 ms of work per request, 60% utilization, 8 workers per server, and a 720-hour month.

```python
import math, statistics

# The sale: 15,000 buyers arrive evenly over 30 seconds. One database primary completes 400 holds per second.
# These are my model's assumptions: even arrivals, deterministic service, no retries, no abandonment unless stated.
BUYERS, WINDOW, CAP, QUEUE = 15_000, 30, 400, 1_600
SHARES = (0.4, 0.3, 0.2, 0.1)                       # demand split over 4 sections for option C

def option_a(buyers=BUYERS, window=WINDOW, cap=CAP, limit=QUEUE):
    """A: all buyers hit one primary through a bounded queue. Returns (rejected, waits of accepted buyers)."""
    free, rejected, waits = 0.0, 0, []
    for i in range(buyers):
        t = i * window / buyers
        if (free - t) * cap >= limit:                # the queue is full: reject at once
            rejected += 1
            continue
        waits.append(max(0.0, free - t))
        free = max(free, t) + 1 / cap
    return rejected, waits

def option_b(buyers=BUYERS, window=WINDOW, cap=CAP):
    """B: a waiting room admits at the primary's rate. Buyer i arrives at i*window/buyers and is admitted at i/cap."""
    waits = [i / cap - i * window / buyers for i in range(buyers)]
    return [max(0.0, w) for w in waits]

def option_c(buyers=BUYERS, window=WINDOW, cap=CAP, shares=SHARES):
    """C: 4 sections on 4 primaries, each with the same capacity. Rejected = demand above capacity, per section."""
    demand = buyers / window
    return sum(max(0.0, demand * s - cap) * window for s in shares)

rej, wa = option_a()
wb = option_b()
print(f"demand {BUYERS / WINDOW:.0f}/s against {CAP}/s; the queue of {QUEUE} fills in {QUEUE / (BUYERS / WINDOW - CAP):.0f} s")
print(f"A: rejected {rej} ({rej / BUYERS:.1%}), accepted {len(wa)}, longest wait {max(wa):.2f} s, median wait {statistics.median(wa):.2f} s")
print(f"B: admits everyone in {BUYERS / CAP:.1f} s, rejected 0, longest wait {max(wb):.2f} s, median wait {statistics.median(wb):.2f} s")
print(f"C: rejected {option_c():.0f} with shares {SHARES}; with 85% on one section {option_c(shares=(0.85, 0.05, 0.05, 0.05)):.0f}; "
      f"break-even share {CAP / (BUYERS / WINDOW):.0%}")

print("\nsensitivity")
r3, w3 = option_a(buyers=45_000)
b3 = option_b(buyers=45_000)
print(f"3x buyers: A rejects {r3} ({r3 / 45_000:.1%}); B admits all in {45_000 / CAP:.1f} s, "
      f"last wait {max(b3):.1f} s, median {statistics.median(b3):.1f} s; C rejects {option_c(buyers=45_000):.0f} ({option_c(buyers=45_000) / 45_000:.1%})")
print(f"capacity 800: A rejects {option_a(cap=800)[0]}")
patience = 5                                         # buyers leave the room after 5 s of waiting
queue_at_limit = patience * CAP                      # 2,000 waiting is a 5 s wait
t_full = queue_at_limit / (BUYERS / WINDOW - CAP)
left = (WINDOW - t_full) * (BUYERS / WINDOW - CAP)
print(f"patience {patience} s: the room holds {queue_at_limit} at second {t_full:.0f}; "
      f"{left:.0f} buyers ({left / BUYERS:.1%}) leave with no error")

print("\nmonthly objectives (30,000,000 requests a month)")
month = 30_000_000
print(f"failure budget at 99.9%: {month * 0.001:.0f}; A's {rej} rejects use {rej / (month * 0.001):.1%}")
print(f"latency budget at 1% over 300 ms: {month * 0.01:.0f}; A's {len(wa)} accepted holds use {len(wa) / (month * 0.01):.1%}")

print("\ncost in server-hours per month (720 h); 40 ms per request, 60% utilization, 8 workers per server")
def web(rps): return math.ceil(rps * 0.04 / 0.6 / 8)
HOURS = 720
cost_a = (web(1500) + 3) * HOURS
cost_b = (web(400) + 1 + 3) * HOURS                  # 400 admitted/s, 1 room server, 3 database nodes
cost_c = (web(1500) + 12) * HOURS                    # 4 sections x 3 nodes
print(f"A {web(1500)} web + 3 db = {cost_a};  B {web(400)} web + 1 room + 3 db = {cost_b};  C {web(1500)} web + 12 db = {cost_c}")
print(f"B / A = {cost_b / cost_a:.2f}; C / B = {cost_c / cost_b:.1f}; with a primary doing 800: B = {(web(500) + 1 + 3) * HOURS}")
print(f"the room at 1,500 page requests/s of 2 ms each: {1500 * 0.002:.0f} busy workers; outstanding tokens: {400 * 120:,}")
print(f"a majority of 3 nodes that are each up 99%: {3 * 0.99**2 * 0.01 + 0.99**3:.4%}")
```

Output:

```text
demand 500/s against 400/s; the queue of 1600 fills in 16 s
A: rejected 1400 (9.3%), accepted 13600, longest wait 4.00 s, median wait 3.40 s
B: admits everyone in 37.5 s, rejected 0, longest wait 7.50 s, median wait 3.75 s
C: rejected 0 with shares (0.4, 0.3, 0.2, 0.1); with 85% on one section 750; break-even share 80%

sensitivity
3x buyers: A rejects 31400 (69.8%); B admits all in 112.5 s, last wait 82.5 s, median 41.2 s; C rejects 7500 (16.7%)
capacity 800: A rejects 0
patience 5 s: the room holds 2000 at second 20; 1000 buyers (6.7%) leave with no error

monthly objectives (30,000,000 requests a month)
failure budget at 99.9%: 30000; A's 1400 rejects use 4.7%
latency budget at 1% over 300 ms: 300000; A's 13600 accepted holds use 4.5%

cost in server-hours per month (720 h); 40 ms per request, 60% utilization, 8 workers per server
A 13 web + 3 db = 11520;  B 4 web + 1 room + 3 db = 5760;  C 13 web + 12 db = 18000
B / A = 0.50; C / B = 3.1; with a primary doing 800: B = 6480
the room at 1,500 page requests/s of 2 ms each: 3 busy workers; outstanding tokens: 48,000
a majority of 3 nodes that are each up 99%: 99.9702%
```

Read the first block. A refuses 9.3% of buyers at the most valuable moment, and makes the rest wait up to 4 seconds. B refuses none, and makes every buyer wait, up to 7.5 seconds. C rejects none if demand is spread across the sections, and costs 3.1 times as much as B.

![[diagram: 08-tradeoffs | The three alternatives compared on rejected holds, buyer wait, and cost in server-hours.]]

The longest wait in B is the backlog at second 30 divided by the admission rate: $100 \times 30 / 400 = 7.5$ seconds. Do not confuse it with the 37.5 seconds the room takes to admit everyone. Buyers arrive over 30 seconds and each is admitted as the room gets to them, so the last buyer waits 7.5 seconds. Option A's numbers are Lecture 4's bounded queue, and the result is the same (1,400 rejected, 13,600 served); this lecture uses it and does not derive it again.

## 4. Objectives for the moment that matters

The monthly SLO misses the sale. With 30,000,000 requests a month (Lecture 1's 1,000,000 a day; adding the sale's own 240,000 changes the shares below by about a tenth of a point), the failure budget at 99.9% is 30,000 requests. A's 1,400 rejects use 4.7% of it. The latency budget, 1% over 300 ms, allows 300,000 slow requests, and counting all 13,600 accepted holds as slow, an upper bound, uses 4.5%. Both are within budget. A monthly objective says A is fine while 9.3% of the buyers in the sale were refused.

The fix is an objective for the event itself, such as "99% of sale holds succeed". That has a cost, which is more objectives, and the SRE book says to have as few as possible, because each one needs defending [SRESLO]. The tension is real. An objective that you cannot win a conversation with should go, and an objective for the moment that makes your revenue should stay. How to decide is a judgment, and the sources do not settle it.

A review also sets objectives, so it can get them wrong. The SRE book says a good SLO "is a helpful, legitimate forcing function for a development team", while a poorly thought-out one "can result in wasted work if a team uses heroic efforts to meet an overly aggressive SLO, or a bad product if the SLO is too lax" [SRESLO]. The waiting room shows the problem. How long may a buyer wait before the experience is bad? 7.5 seconds is the model's answer for this sale, and 82.5 seconds at triple demand. Whether either is acceptable is a product decision, and no review can compute it. If the objective is "under 20 seconds", B passes this sale, fails at triple demand, and C looks better there. The review should push the number to the person who owns the product, and write it into the decision.

## 5. Which assumption flips the decision

A good review searches for the input that changes the answer, then checks that input first. The script's second block computes the cases:

| If this changes... | ...then | Effect on the choice |
|---|---|---|
| Buyers triple to 45,000 in the same 30 seconds (1,500 holds per second) | A rejects 31,400 (69.8%). B admits everyone in 112.5 s. C rejects 7,500 (16.7%) at the same 40, 30, 20, 10% split | B's wait grows to 82.5 s for the last buyer and 41 s at the median; only more partitions, or a faster primary, remove the wait |
| Hot-section share above 80% | C rejects the excess | C needs a finer partition key |
| A single primary does 800 holds per second, not 400 | A has no excess at 500 per second and rejects 0 | A becomes correct and needs no waiting room. B still uses fewer server-hours in this model (6,480 against 11,520), so the choice turns on the cost of building the room |
| Buyers leave after 5 seconds in the room | B loses 1,000 buyers (6.7%) without any error, once the room holds 2,000 | B's "0 rejected" understates the loss |

![[diagram: 08-hot-share | Holds rejected by the partitioned design as the hottest section draws a larger share of demand. Rejections begin above 80 percent.]]

The third row is the lesson. The whole choice depended on one measured number, the 400 holds per second that one primary can do. If a load test shows 800, the waiting room is no longer the answer for this sale. So the decision must carry that number inside it: "B, given 400 holds per second per primary." A reader who remembers only "a waiting room is the answer for ticket sales" has learned the wrong lesson. Measure that number before anything else.

## 6. Walking the failures: slow, dead, wrong

For each dependency ask three questions: what if it is **slow**, **dead**, or **wrong**? Fill in a table with the service's behavior. These are the controls from Lecture 6, applied one dependency at a time.

| Dependency | Slow | Dead | Wrong |
|---|---|---|---|
| Payment provider | Deadline, then "payment unavailable"; bulkhead so browsing continues | Breaker open; hold stays until expiry | Idempotency key stops double charge; reconcile later |
| Database primary | Bounded queue, reject early | Majority of 3 replicas elects a new primary; hold requests fail until it serves (measure how long in a drill) | Serializable or conditional update stops a double hold |
| Seat-map cache | Serve slightly stale map | Backend sees full read load; test this case | A seat shown free that is held; the hold decision stays in the database |

![[diagram: 08-architecture | Box Office as reviewed: the waiting room admits buyers to the hold service, which writes to one primary with two replicas and calls a payment provider that someone else runs.]]

The AWS reliability guidance covers this ground in four areas: foundations, workload architecture, change management, and failure management. The last includes backups, fault isolation, withstanding component failures, testing reliability, and disaster recovery planning [AWSReliability]. A review that covers only the happy path has skipped the largest area.

Take B and kill the database primary at second 10 of the sale. Use the controls in order.

1. **Detection.** The availability SLO burns at up to 1,000 times for a total outage ($1/0.001$). The burn-rate alert fires within minutes. The trace of a failed hold shows the database span erroring (Lecture 7).
2. **Election.** With a majority of three replicas, the minimum the SRE book names for a quorum system [SREConsensus], the two survivors can elect a new leader. Hold requests fail until that finishes. How long it takes depends on your database's failover steps, so measure it in the drill and do not guess.
3. **In-flight holds.** Holds sent to the dead primary time out. The client retries within its budget with the same idempotency key (Lecture 2). Holds that did commit before the crash are visible after election, because they reached a majority (Lecture 5).
4. **Waiting room.** It keeps admitting at 400 per second, or pauses admission while the breaker is open, so the queue behind the room grows instead of the error rate.

Step 4 is a design decision worth recording. Pausing admission converts errors into waiting, and the Builders' Library notes that backpressure "is not suitable for all systems at Amazon": for order processing Amazon says "we tend to prefer to accept orders even if a backlog builds up" [AWSBacklogs]. Which is right for Box Office depends on whether a buyer prefers an apology now or a wait.

## 7. Atomicity across partitions

In design C, a buyer who wants seats in two sections needs a transaction across two primaries. Lecture 3 explained the price. The MIT notes list it: two-phase commit is slow with multiple message rounds, it writes to disk, it holds locks across the exchange, and a coordinator crash "can cause indefinite blocking, WITH LOCKS HELD". It is "usually used only in a single small domain" [MIT5840]. The options are to forbid multi-section orders, to make each section's hold a separate saga with an undo, or to partition so that seats a buyer wants together share a partition. Each option is a product decision as well as a technical one, and the review should force that conversation early. Forbidding multi-section orders costs the least and loses some sales.

## 8. What the chosen design adds: the waiting room as a dependency

Choosing B moves risk instead of removing it, and the review should say where. The room is now a component that every buyer passes through, so it needs its own failure table. Three failure modes follow from how it works. They are my design reasoning, not findings from the sources.

- **Lost place.** If the room keeps queue positions in memory and restarts, 15,000 buyers lose their place. Keep positions in a store that survives a restart, and decide whether a restart re-admits in the old order.
- **Stale admission.** Admission should hand out a token with an expiry, and the hold step should require it. If tokens last 2 minutes and the room admits 400 per second, up to $400 \times 120 = 48{,}000$ tokens can be outstanding, far more than the hold step can serve in that time. Short lifetimes bound this, at the cost of buyers who dawdle and lose their turn.
- **Cheating.** A buyer who opens ten tabs holds ten places. The room needs one place per buyer, keyed by the authenticated identity of Lecture 2, not by the browser tab; stopping one person with many accounts or bots is a security question this course does not cover.

Each failure mode is also a line in the test plan (Section 11). A design that moves risk into a new component has only improved if that component is simpler and cheaper to run than the thing it protects. Here it is: about 3 busy workers at 1,500 requests per second, against a database tier that saturates at 400 holds per second. The cost line counts servers. It does not count the engineering time to build and operate the room, and a candidate who defends B on cost alone has left that out.

## 9. Simplicity as a standing question

Reviews tend to add: another cache, another breaker, another fallback. The SRE book warns that "complex load shedding and graceful degradation can cause problems themselves" and says to keep the system simple and understandable, particularly the parts that are rarely used [SRECascade]. Add a standing question to every review: what is the simplest alternative that meets the objective? In the sale example the simplest is a single primary with a waiting room. The partitioned design is justified only when the numbers say a single primary cannot carry the load. The DDIA author's site describes the stance that underlies this: compare several designs and understand "the trade-offs and fundamental limitations that systems face", and care about ideas "proven under intensive workloads" and not what "looks good on a whiteboard" [DDIAHome].

## 10. Recording the decision

A decision record keeps the reasoning so the next person can tell when it has expired. Michael Nygard's original format, the architecture decision record (ADR), has five parts [Nygard]. The **title** is a short noun phrase. The **context** describes the forces in tension, in neutral language. The **decision** is stated in full sentences: "We will...". The **status** is proposed until the stakeholders agree and accepted after; a later record can mark it deprecated or superseded with a reference to its replacement. The **consequences** list everything that follows, "not just the positive ones". Records are numbered sequentially, numbers are never reused, and a reversed decision is kept and marked superseded, because it is still relevant to know that it was the decision. Each record should be one or two pages.

Add one line to Nygard's format that makes the record checkable: **revisit if**. For the sale:

> **ADR 7: Admit sale buyers through a waiting room.** **Status:** accepted. **Context:** 15,000 buyers arrive in 30 seconds; one primary does 400 holds per second, measured in a load test. **Decision:** We will admit buyers at 400 per second through a waiting room (option B). **Consequences:** No rejected holds, at half the server-hours of A and under a third of C. Buyers wait up to 7.5 seconds, and we must build and operate the room, including its three failure modes. **Revisit if:** the primary does more than 400 holds per second sustained (the room may be unneeded), sale demand exceeds 800 holds per second (the last buyer would wait 30 seconds), or a load test shows fewer than 400.

The revisit line is the useful part. It turns a conclusion into a prediction that can be checked, and it carries the one number the decision depends on.

## 11. What was not checked: the launch test plan

End every review with the checks you have not made. The SRE book says that load testing the capacity limits and the failure mode for overload is "the most important exercise you should conduct" to prevent overload [SRECascade]. A paper review gives the numbers to test. It does not replace the test. Each test needs an owner and a pass criterion written before the test runs.

| Test | How | Pass if |
|---|---|---|
| Sale load | 1,500 requests per second for 60 seconds through the waiting room | At most 400 holds per second reach the primary; 99% of holds succeed; hold p99 under 300 ms (Lecture 1) |
| Payment outage | The provider hangs for 1 second per call | Browse success stays 99.9% or better; payment fails fast once the breaker opens (Lecture 6) |
| Cold cache | Restart the cache fleet during load | The backend sheds instead of falling over, since an empty cache sends 1,200 reads per second against a limit of 300 (Lecture 4) |
| Primary kill | Stop the primary at second 10 of the sale | A new primary serves within the target you chose; no seat is held twice (Lectures 3 and 5) |
| Retry storm | Slow the backend to 500 per second for 30 seconds | Offered load stays near 1.1 times the base load, not 3 times (Lecture 6) |
| Waiting room restart | Restart the room during the sale | Buyers keep their places; expired tokens are refused by the hold step |
| Restore | Restore the database from backup into a clean environment | Restore time is within the RTO and data loss within the RPO [AWSRecovery] |
| Bad deploy | Roll out a build that fails 20% of requests to a 5% canary | The canary is compared with the control and rolled back; overall errors stay near 1% [WorkbookCanary] |
| Trace check | Pick one slow hold during the test | You reach the slow span and its log line in under five minutes (Lecture 7) |

The canary row follows the Workbook's own arithmetic: a canary on 5% of traffic with a 20% error rate gives 1% errors overall, and the damage is proportional to the share of traffic exposed [WorkbookCanary]. The last row tests the review process itself: if the team cannot find the cause during a planned fault, it will not find it in a real one. Keep the results with the decision record, so the next reviewer can see what was measured and what was only calculated.

## 12. "Why not X?": defending the choice

A review ends with questions from people who prefer another design. Strong answers use the numbers and name what the other option would cost. These are the usual challenges for a ticket sale, with the course's answers. Several draw on the public interview breakdown of this same problem [HelloTicket]; the framing of the answers is mine.

**"Why not a Redis lock with a time limit for the hold?"** The honest answer is that it can work, with a condition. Kleppmann separates locks used for efficiency from locks used for correctness. If a lock only avoids duplicated work, a single Redis instance is fine. If correctness depends on it, a lease can expire while its holder is paused, and then two clients both believe they hold it; the fix is a fencing token checked by the storage [KleppmannLock]. Distributed Systems Lecture 1 shows this with code. For Box Office, the database already holds the seat and the conditional update is the authority (Lecture 3). A Redis hold in front of it gives a faster expiry, and the public breakdown rates it a great solution while noting that the database still prevents double booking if the lock fails; the cost is a lock that can lapse during payment and a second system to run [HelloTicket]. So: use it as a convenience, never as the thing that prevents a double hold.

**"Why not a queue, or a log, for every hold request?"** A queue helps when work can wait. A buyer cannot: the answer to a hold is wanted now. A queue in front of the hold step turns rejection into waiting, and the waiting is unbounded unless you bound it, which brings back option A. Lecture 4 showed that a bounded queue answered more requests in time than an unbounded one. Amazon's own guidance is that backpressure is a business decision, and that for some work it accepts a backlog [AWSBacklogs]. A queue is right for what follows the hold: the confirmation email, the ticket PDF, the analytics event.

**"Why not a NoSQL store?"** The requirement is an atomic conditional write on one seat, a hold only if the seat is free or its hold has expired. Any store that offers a conditional write or a transaction on one item can meet it; the public breakdown says anything from MySQL to DynamoDB would do if it has ACID properties [HelloTicket]. The decision then rests on the other needs: queries by event and section, the seat map, reporting, and what the team can run at 3 a.m. This is my judgment; Lecture 3 compares the stores by access pattern.

**"Why not a service per entity, each with its own database?"** The breakdown argues that a shared database is right when the data is tightly coupled and needs ACID transactions: bookings need tickets, and tickets need events. It says to weigh the trade-offs and decide, "instead of parroting architectural dogma" [HelloTicket]. Splitting the databases would put the hold and the booking on different primaries and bring back Section 7's atomicity problem for no gain.

**"Why not just autoscale?"** Capacity must exist before the burst, and an autoscaler reacts after the metric moves. Lecture 1 computed this with its own model. And scaling web servers does not raise the 400 holds per second that one primary can do, which is the number this decision depends on.

**"Your waiting room makes buyers wait 7.5 seconds. Product says that is too long."** Agree that it is a product number, and show the trade. Wait is the backlog divided by 400, so a wait target sets how many buyers the room can hold: a 5-second tolerance is $5 \times 400 = 2{,}000$ waiting buyers. Beyond that, buyers leave with no error (Section 5). The levers are a faster primary, more partitions (C, at 3.1 times the cost), or a smaller sale. Then write the agreed number into the ADR.

## 13. Running the review as a meeting

A review is a meeting that produces artifacts, so run it as one. This agenda is a practice I suggest, not something from the cited sources. It fits 60 minutes.

| Time | Item | Who must be there |
|---|---|---|
| 5 min | The numbers sheet: average, peak, burst, SLOs, budgets; the one number the decision depends on | The author; the product owner for the objectives |
| 10 min | Alternatives and the comparison table | The author |
| 15 min | The failure table: each dependency slow, dead, wrong | The owner of each dependency in the table |
| 10 min | The missing areas: security, retention, deploy, restore, people cost | Security, operations and on-call |
| 10 min | Decision, trade-off and revisit line, written live | Everyone who can veto |
| 10 min | Test list with owners and pass criteria | The people who will run the tests |

Some failures of review have no technical content. A review can become a performance: confident claims with no numbers, accepted because of who made them. It can become a checklist: every box ticked, nobody asking what the boxes missed. It can become late: held after the build, so every finding costs a rewrite. None of these are in the cited sources, and I list them as practical observations. The defenses are the ones this lecture used: put numbers in the room, write the revisit trigger, and hold the review while the cheapest alternative is still cheap.

## Worked example

Check the model's figures by hand, so that you trust the script. Demand: $15{,}000 / 30 = 500$ holds per second. Capacity per primary: 400.

1. **A, direct.** The excess is 100 per second. A queue of 1,600 fills in $1600 / 100 = 16$ seconds. For the remaining 14 seconds the excess is rejected: $14 \times 100 = 1{,}400$ buyers, which is 9.3%. Accepted buyers wait up to $1600 / 400 = 4$ seconds. The median accepted buyer is the 6,800th, who arrives at second $6800 / 500 = 13.6$ and waits $100 \times 13.6 / 400 = 3.4$ seconds.
2. **B, waiting room.** Admission at 400 per second takes $15{,}000 / 400 = 37.5$ seconds to clear the room. The room grows by 100 per second to 3,000 at second 30, so the last buyer waits $3000 / 400 = 7.5$ seconds. The median buyer arrives at second 15, behind 1,500 others, and waits $1500 / 400 = 3.75$ seconds. The room serves 1,500 cheap requests per second at 2 ms each: $1500 \times 0.002 = 3$ busy workers.
3. **C, partitioned.** Demand split 40, 30, 20, and 10% gives 200, 150, 100, and 50 holds per second, all under 400. If one section drew 85% of demand, that is 425 per second and $25 \times 30 = 750$ rejected (5%). The break-even share is $400 / 500 = 80\%$.
4. **Cost.** At 40 ms of work per request and 60% utilization, a request rate $r$ needs $r \times 0.04 / 0.6$ workers, and a server has 8. A: 1,500 requests per second need 100 workers, 13 servers, plus 3 database nodes (the SRE book's minimum for a majority [SREConsensus]): $16 \times 720 = 11{,}520$ server-hours. B: 400 admitted holds per second need 27 workers, 4 servers, plus 1 for the room and 3 database nodes: $8 \times 720 = 5{,}760$. C: 13 web servers and 4 sections of 3 nodes: $25 \times 720 = 18{,}000$. B is half of A; C is 3.1 times B.
5. **Availability of the database tier.** Assume each node is unavailable 1% of the time, independently. One node is up 99%. A majority of three is up $3 \times 0.99^2 \times 0.01 + 0.99^3 = 99.9702\%$.

Choose B, and write the revisit trigger: the primary doing more than 400 holds per second, demand above 800, or a load test below 400.

## Limits and open questions

**Frameworks come from somewhere.** The AWS reliability pillar is written for AWS workloads: it says that on AWS "most of these requirements are already available or can be provisioned as needed", and that AWS is responsible for sufficient network and compute capacity [AWSReliability]. A team running its own machines owns exactly the parts the document sets aside. Take the questions from any framework and check which assumptions it makes about who owns what. The framework documents also move: the pillar's best-practices pages I opened on 25 November 2026 carry a notice that they are for historical reference and will be deprecated, with updated guidance in the main whitepaper. Re-read the current text before relying on a specific recommendation.

**Practice, not law.** The MIT schedule shows how wide the field is, and its notes on two-phase commit end on a candid line: "Faster distributed transactions are an active research area" [MIT5840]. Claims in this course about what is expensive or hard are claims about the techniques in the cited sources at the dates shown. A reviewer should know which of their rules are physics, such as a quorum needing a majority, and which are the current state of practice. The interview-prep material I cited is also one view of what interviewers expect, not a standard [HelloTicket].

**Established, modeled, open.** Established by the sources: the structure of the practice areas in the AWS pillar, the SRE advice on objectives and load testing, the minimum of three replicas for a majority quorum, the cost description of two-phase commit, the ADR format. Modeled by me: the sale, the server-hour counts, and the shares of demand. The shape of the result is robust. The particular numbers are inputs that you would replace with your own. Open: how to weigh dimensions that cannot be put in one unit. A waiting room trades money for buyer patience, and partitioning trades money for engineering complexity. There is no formula that converts buyer patience into server-hours, or engineering time into either. The review can make the trade explicit and compute each side; the choice stays a human decision, which is the reason the decision record names who made it and what would reopen it.

**What this review did not cover.** It looked at one burst on one region. Multi-region failover, data retention rules, and the people cost of the room were named, not worked. The same goes for search and keeping a search index in step with the database, which Lecture 9 covers (sections 7 to 10).

## In practice

**The artifacts that outlive the meeting.**
- The numbers sheet: average, peak, and burst; SLOs with budgets in requests and minutes; the one number the choice depends on.
- The comparison table: each alternative with computed results, as in Section 3, with the model's assumptions listed beside it.
- The failure table: each dependency, slow, dead, wrong.
- The decision record: status, choice, gave up, because, revisit if.
- The test list: what must be measured or drilled before launch, with an owner and a pass criterion.

**Questions to ask in any design review.** Which number would flip this decision, and who measured it? What is the simplest alternative? What happens when each dependency is slow, dead, or wrong? What new component does the chosen design add, and what is its failure table? What did we not check? Who owns each answer? If the answer to "why not X?" is a preference, send it back for a number.

**An ADR template to copy.**

```
ADR <number>: <short noun phrase>
Status: proposed | accepted | superseded by ADR <number>
Context: the forces in tension, in neutral language; the numbers and where each came from
Decision: We will ...
Consequences: good, bad and neutral; what we gave up
Revisit if: a measurable fact that would make this wrong
```

**Common mistakes.** Treating a model result as a measurement. Choosing a design on server-hours and leaving out the people who must build and run it. Writing a decision without its revisit line. Holding the review after the build. Ending the review without an owner on each test.

## Explain it back

<details><summary>Prompt: Explain to a new teammate why a design review is a calculation and not a debate.</summary>

A good explanation covers:
- The numbers come first: average, peak, burst and the objectives with budgets.
- Each alternative runs against the same numbers, so the argument is about results.
- The source, computation and simulation labels, and why a model is not a measurement.
- The sensitivity search for the number that flips the answer, here the 400 holds per second of one primary.
- The record: choice, what was given up, revisit trigger.
</details>

<details><summary>Prompt: Walk through slow, dead, and wrong for the payment provider and the database primary.</summary>

A good explanation covers:
- Slow: deadline then a clear error, bulkhead for the payment path; bounded queue and early rejection for the primary.
- Dead: breaker open and holds expiring; majority election and the unmeasured failover time that a drill must measure.
- Wrong: idempotency keys and reconciliation; a conditional update that stops a double hold.
- That slow and wrong are the neglected columns.
- The decision to pause admission or keep admitting while the primary is down.
</details>

<details><summary>Prompt: Explain what an architecture decision record is, and what the "revisit if" line adds.</summary>

A good explanation covers:
- Nygard's parts: title, context, decision, status, consequences; numbered, and old records kept as superseded.
- That the record is a conversation with a future developer, so reasons matter more than the verdict.
- The revisit line as a checkable prediction that carries the number the decision depends on.
- The sale example: 400 holds per second measured, 800 demand, and what each would mean.
- Why a decision without limits starts to look like a law.
</details>

<details><summary>Prompt: A reviewer asks "why not a Redis lock for the seat hold?" Answer in under two minutes.</summary>

A good explanation covers:
- The efficiency against correctness distinction.
- How a lease can expire during a pause and give two holders, and what a fencing token fixes.
- That the database's conditional update stays the authority, so a lapsed lock costs an error and not a double sale.
- What the lock does buy: a faster expiry, at the cost of a second system and a lock that can lapse during payment.
- The conclusion: a convenience, never the guard.
</details>

## Interview questions

<details><summary>How do you review a design? What do you do first?</summary>

**Model answer.** Write the numbers down first: average, peak and burst, and the objectives with their budgets, so everyone argues about the same workload. List alternatives, including the simplest, and run each against those numbers with a small model, marking which numbers come from sources, computation or simulation. Walk each dependency through slow, dead and wrong. Find the input that would flip the decision and check it first. Then decide, write the trade-off and the revisit trigger, and list what was not checked as tests with owners. For Box Office the three alternatives were a bounded queue, a waiting room and four partitions, and the flipping number was 400 holds per second per primary.

**Common weak answer.** "I check scalability, reliability and security against best practices." It names categories and has no numbers, no alternatives and no decision.

**Follow-up.** *What do you do about areas your team did not teach, such as backups or deploys?* Add them as questions: recovery time and recovery point objectives and a restore test, how a change is canaried and rolled back, who can access what, how long data is kept, and what the design costs in people. A design is not complete because it answers the first eight questions.
</details>

<details><summary>The sale sends 15,000 buyers in 30 seconds to a primary that does 400 holds per second. Compare a bounded queue, a waiting room and partitioning.</summary>

**Model answer.** Demand is 500 per second, so the excess is 100. A bounded queue of 1,600 fills in 16 seconds and then rejects: 1,400 buyers, 9.3%, and accepted buyers wait up to 4 seconds. A waiting room admits at 400 per second: nothing is rejected, the last buyer waits 7.5 seconds, the median 3.75, and the room is cheap (about 3 busy workers). Four partitions of 400 each reject nothing if demand is spread, but if one section draws more than 80% of demand, it rejects the excess, and it costs 3.1 times the waiting room in server-hours. A monthly SLO would call the bounded queue fine, so I would add an objective for the sale.

**Common weak answer.** "Use a waiting room, it's the standard for ticket sales." It skips the numbers, and the answer changes if one primary can do 800 per second.

**Follow-up.** *What would change your choice?* A primary that does 800 holds per second makes the bounded queue enough and the room unnecessary, though the room still saves server-hours in the model. Triple the buyers and the room's last buyer waits 82.5 seconds, so you need more partitions or a faster primary. And if buyers leave after 5 seconds, the room loses 1,000 of them silently.
</details>

<details><summary>Why not use a Redis lock with a TTL to hold the seat?</summary>

**Model answer.** First ask what the lock is for. If it only avoids wasted work, a lapsed lock is harmless. If correctness depends on it, a lease can expire while its holder is paused or delayed, and two clients then both believe they hold it. The standard fix is a fencing token that the storage checks, so a stale holder is refused. In Box Office the database already guards the seat with a conditional update, so the lock is a convenience: it gives a fast expiry and a better user experience, and if it fails the database still prevents a double booking, at the cost of a buyer who sees an error after entering payment details. I would use it as an optimization, not as the guard, and note the second system and the TTL-during-payment case in the record.

**Common weak answer.** "Redis is fast and atomic, so a lock with SET NX and a TTL is enough." The command is atomic, but the lease is not safe against pauses, and the answer never says what happens when the lock lapses.

**Follow-up.** *What is a fencing token?* A number that increases each time the lock is granted, sent with every write, so that storage can refuse a write carrying an older token than one it has already seen. The paused client wakes up late and its write is rejected.
</details>

<details><summary>Product says a 7.5-second wait in the waiting room is too long. What do you say?</summary>

**Model answer.** It is a product number, so I would not defend 7.5 seconds, I would price the alternatives. The wait is the backlog divided by the admission rate, so a wait target sets how many buyers the room can hold: a 5-second tolerance means 2,000 waiting. Past that, buyers leave without an error, and the model loses 1,000 of 15,000. The levers are a faster primary, more partitions (3.1 times the cost in my model), or a smaller sale. I would ask the product owner for the tolerance, put it in the decision record, and add it to the revisit line.

**Common weak answer.** "It's only 7.5 seconds, users can wait." It takes a side in a product question and ignores that triple demand gives 82.5 seconds.

**Follow-up.** *Does a monthly SLO catch this?* No. The sale is 15,000 requests in a month of 30 million, so even refusing 9.3% of them uses 4.7% of the failure budget. Add an objective for the sale event.
</details>

<details><summary>The database primary dies at second 10 of the sale. What happens, and how do you know?</summary>

**Model answer.** The availability SLO burns at up to 1,000 times and the burn-rate alert fires within minutes; a trace of a failed hold shows the database span erroring. The two surviving replicas of three elect a new primary, and hold requests fail until it serves. How long that takes depends on the database's failover, so I would not guess: the primary-kill drill measures it. Holds that timed out are retried within the retry budget with the same idempotency key. Holds that committed before the crash reached a majority and are visible after election. The waiting room either keeps admitting, so the queue grows, or pauses, so errors become waiting. That is a product decision, and Amazon's guidance shows both choices exist for different systems.

**Common weak answer.** "Failover is automatic, so we're fine." It gives no time, no statement of what fails during it, and nothing about in-flight holds.

**Follow-up.** *Why three replicas?* A majority quorum needs a majority alive: three tolerate one failure. If each node is up 99%, a majority of three is up 99.9702% against 99% for one node.
</details>

<details><summary>What would you not have checked in a paper review, and how would you test it?</summary>

**Model answer.** The numbers are a model, so they need a load test at the burst rate with the real retry and breaker settings, and the failure paths need drills. The list: sale load at 1,500 requests per second, payment provider hanging, cold cache, primary kill, retry storm, waiting room restart, restoring from backup within the recovery objectives, and a bad deploy on a 5% canary. Each has an owner and a pass criterion written first, for example that at most 400 holds per second reach the primary and that a trace to the slow span takes under five minutes. The last test checks the team's ability to diagnose, not the system. The SRE book calls load testing the most important exercise for preventing overload.

**Common weak answer.** "We would run QA before launch." It names no test, no pass condition and no owner.

**Follow-up.** *Why test a restore?* A backup you have never restored is a hope. The test shows whether recovery time and data loss fit the objectives you set.
</details>

<details><summary>How do you record a decision so it does not become dogma?</summary>

**Model answer.** Use a short decision record: title, context with the numbers and where each came from, the decision in full sentences, a status (proposed, accepted, or superseded with a link), and all consequences, including the negative ones. Add a revisit line with measurable triggers. Number the records and never reuse a number; keep a reversed decision and mark it superseded, because it is still relevant to know it was once the decision. For the waiting room I would write "given 400 holds per second per primary", so nobody remembers it as "waiting rooms are the answer".

**Common weak answer.** "We write it in the design doc." A design doc grows too large to read or update, and carries no status or trigger.

**Follow-up.** *What goes in "revisit if" for the sale?* A primary that does more than 400 holds per second sustained, demand above 800 per second, or a load test below 400.
</details>

## Check yourself

<details><summary>Why can a monthly SLO say a design is fine while the design fails the sale?</summary>A monthly budget averages over 30 million ordinary requests. The sale is 15,000 requests in 30 seconds, so refusing 9.3% of them uses only 4.7% of the monthly failure budget. Add an objective for the event itself, such as "99% of sale holds succeed".</details>

<details><summary>What three questions do you ask of every dependency?</summary>What happens when it is slow, when it is dead, and when it is wrong, meaning it returns an incorrect answer. Each gets a stated behavior from the controls of Lecture 6. Slow and wrong are usually the neglected ones.</details>

<details><summary>Why does option C stop working when one section draws 85% of demand?</summary>Partitioning balances only if load spreads. At 85% of 500 per second, one partition gets 425 holds per second against a capacity of 400. It rejects 25 per second, or 750 over 30 seconds.</details>

<details><summary>What belongs in the "revisit if" line of a decision record?</summary>A measurable fact that would make the choice wrong: a rate, a share, a cost, or a failure seen in production. For the waiting room it is a primary doing more than 400 holds per second, sustained demand above 800, or a load test below 400. It turns the decision into a checkable prediction.</details>

<details><summary>A paper review passes. What should still be tested?</summary>The numbers need a load test at the burst rate, with the real retry and breaker settings, and the failure paths need drills: a dead payment provider, an empty cache, a primary kill, a restore and a bad deploy. The SRE book calls load testing the most important exercise for preventing overload. A review tells you what to test.</details>

## References
