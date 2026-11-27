---
format: 2
course: system-design
order: 1
slug: requirements-workload-slos
title: Requirements, workload, and SLOs
promise: Turn a user need into a request rate, storage and bandwidth estimates, a latency and availability target, and a cost envelope, and say which designs those numbers rule out.
visibility: public
video: false
minutes: 40
objectives:
  - Compute average, peak-hour, and burst request rates from users, sessions, and requests per session, and estimate storage, bandwidth, and memory from them.
  - Write an SLO as a measurable sentence and convert it into an error budget in minutes and in requests.
  - Apply Little's law, and explain why latency has a cliff and why a shared pool tolerates more load than separate queues.
  - Explain why a mean hides the tail and why fan-out turns a rare slow call into a common slow page.
  - Compute availability from failure and recovery times, and say why an autoscaler does not save a sale.
prerequisites: []
sources:
  - { id: SRESLO, title: "Google SRE book, Chapter 4: Service Level Objectives", url: "https://sre.google/sre-book/service-level-objectives/", used_for: "SLI, SLO, SLA definitions; percentiles; choosing targets; the average-versus-burst example" }
  - { id: SREMonitor, title: "Google SRE book, Chapter 6: Monitoring Distributed Systems", url: "https://sre.google/sre-book/monitoring-distributed-systems/", used_for: "four golden signals and the definition of saturation; the tail of a mean; latency histograms with roughly 3x buckets" }
  - { id: SRERisk, title: "Google SRE book, Chapter 3: Embracing Risk", url: "https://sre.google/sre-book/embracing-risk/", used_for: "error budget as a control on release speed" }
  - { id: SREAvailTable, title: "Google SRE book, Appendix A: Availability Table", url: "https://sre.google/sre-book/availability-table/", used_for: "downtime allowed per availability level; aggregate availability for services whose load varies" }
  - { id: SREBurn, title: "Google SRE Workbook, Alerting on SLOs", url: "https://sre.google/workbook/alerting-on-slos/", used_for: "burn rate, and the 14.4 / 6 / 1 multi-window alert table" }
  - { id: SRECascade, title: "Google SRE book, Chapter 22: Addressing Cascading Failures", url: "https://sre.google/sre-book/addressing-cascading-failures/", used_for: "threads = rate x latency example; N+2 capacity example" }
  - { id: NALSD, title: "Google SRE Workbook, Chapter 12: Introducing Non-Abstract Large System Design (copyright 2018, opened 25 Nov 2026)", url: "https://sre.google/workbook/non-abstract-design/", used_for: "the four design questions; the storage, IOPS, RAM and bandwidth calculations (86.4 TB/day, 2,500 disks, 1,563 machines, 64 GB machine)" }
  - { id: HelloDelivery, title: "Hello Interview, System Design Delivery Framework (opened 25 Nov 2026)", url: "https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery", used_for: "functional and non-functional requirements, prioritizing, when capacity estimation is worth doing" }
  - { id: LittleNotes, title: "Karl Sigman, Notes on Little's Law (Columbia University, 2009)", url: "http://www.columbia.edu/~ks20/stochastic-I/stochastic-I-LL.pdf", used_for: "statement of L = lambda W under no distributional assumptions; the M/M/1 derivation" }
  - { id: MMc, title: "Wikipedia, M/M/c queue (opened 25 Nov 2026)", url: "https://en.wikipedia.org/wiki/M/M/c_queue", used_for: "the multi-server model and Erlang's C formula (probability that an arrival must wait)" }
  - { id: TailScale, title: "Dean and Barroso, The Tail at Scale, Communications of the ACM 56(2), February 2013", url: "https://www.barroso.org/publications/TheTailAtScale.pdf", used_for: "hedged and tied requests, micro-partitions, the Bigtable hedging result (1,800 ms to 74 ms)" }
  - { id: DeanNumbers, title: "Jeff Dean, Designs, Lessons and Advice from Building Large Distributed Systems (LADIS 2009 keynote), slide Numbers Everyone Should Know", url: "https://www.cs.cornell.edu/projects/ladis2009/talks/dean-keynote-ladis2009.pdf", used_for: "reference latencies (2009 figures)" }
  - { id: AWSAvail, title: "AWS whitepaper, Availability and Beyond (12 November 2021): Understanding availability", url: "https://docs.aws.amazon.com/whitepapers/latest/availability-and-beyond-improving-resilience/understanding-availability.html", used_for: "A = MTBF / (MTBF + MTTR); MTTD; the three levers; limits of MTBF and MTTR for software" }
  - { id: AWSStatic, title: "Mike Furr, Static stability using Availability Zones, AWS Builders' Library (5 December 2019)", url: "https://aws.amazon.com/builders-library/static-stability-using-availability-zones", used_for: "definition of static stability; overprovisioning by 50 percent across three zones" }
  - { id: AWSTarget, title: "Amazon EC2 Auto Scaling User Guide, Target tracking scaling policies (opened 25 Nov 2026)", url: "https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html", used_for: "metric intervals (five minutes by default, one minute with detailed monitoring) and instance warmup" }
  - { id: AWSReliability, title: "AWS Well-Architected Framework, Reliability Pillar", url: "https://docs.aws.amazon.com/wellarchitected/latest/framework/reliability.html", used_for: "reliability trade-offs against cost, static stability versus automatic scaling" }
checked: 2026-11-25
---
## In brief

Think about a bridge. A bridge is not built for the average day. It is built for the worst morning rush. If you count only the average, you build a bridge that works at three in the afternoon and jams at eight.

Now add a promise. The city says: "On 99 days out of 100, your trip over the bridge takes under 20 minutes." That promise has a number in it, and the number lets you decide things. How many lanes? Can you close a lane for repairs on a weekday? How many bad days can the city afford this year before it must stop other work and fix the bridge?

A web service works the same way. Before anyone draws boxes and arrows, you write down four things:

1. **What it must do.** The few things a user must be able to do, and what you will not build.
2. **How much work arrives.** Not on average. At the busiest moment you must handle, and how many bytes that work stores and moves.
3. **What you promise.** How fast, and how often it works, as plain numbers.
4. **What you will spend.** Machines, money, and people's time.

Then the numbers do something useful: they say no. A promise of "always up" on a small budget cannot be met, so one of them gives way. A promise that allows 43 minutes of trouble a month cannot rely on a repair that takes an hour of a person typing commands, so you automate the repair.

Many designs fail because nobody wrote the numbers first, and each person pictured a different service.

Where the bridge breaks as an analogy: cars on a jammed bridge do not turn around and try again. Software clients do. A struggling service receives more requests exactly when it can least afford them. That is why this course spends so much time on what a system does when it is overloaded.

## 1. Requirements: what the user does, and what is out of scope

Our running example is Box Office, a service that sells tickets for events. Every later lecture adds to it.

A requirement is either functional or non-functional. **Functional requirements** are the "users should be able to..." statements: the core features. **Non-functional requirements** are statements about qualities: how fast, how reliable, how big, how correct. A common interview guide puts it this way: functional requirements are what the system does, and non-functional ones should be quantified where possible, because "low latency" is true of nearly every system while "search results in under 500 ms" names the part that matters [HelloDelivery]. The same guide says to prioritize hard: name the top three features, and the three to five qualities that matter most for this system, because a long list "will hurt you more than it will help you" [HelloDelivery].

For Box Office the functional list is short:

- Browse events.
- Look at the seat map of one event.
- Hold seats for a few minutes.
- Pay for the held seats.
- See my tickets.

Say out loud what is **below the line**, meaning out of scope, because an unstated scope is where two people picture two services: refunds, resale between users, seat recommendations, and organizer tools. Keyword search over events is also below the line here; Lecture 9 takes it up (sections 8 to 10).

The Google SRE book gives the order of work for the non-functional side: "Start by thinking about (or finding out!) what your users care about, not what you can measure" [SRESLO]. It also notes that user-facing serving systems usually care about availability, latency, and throughput. Write each need as a sentence a user would agree with:

- Browsing: "The event list appears quickly, even when I am on my phone."
- Holding: "When I tap a seat, I learn within a second whether it is mine."
- Paying: "I am never charged for a seat that someone else holds."

The three sentences need different targets. Browsing can be a little wrong or slow. Paying must be correct. One target for the whole system would be too strict for browsing or too loose for paying. The non-functional requirements of Box Office, ranked, are: no seat is sold twice (correctness), a confirmed order is never lost (durability), a sale of 15,000 buyers in one minute does not break it (burst), holds answer within a second, and browsing is fast and mostly available.

## 2. Turn users into a workload: three rates and a ratio

A workload is a rate, and a rate comes from three numbers: how many users, how many requests each makes, and in what window.

Averages mislead. The SRE book gives a clean case: a system that serves 200 requests per second in every even second and none in the odd seconds has the same average as one that serves a steady 100, yet its instantaneous load is twice the average [SRESLO]. A one-minute average would hide this completely.

So ask for three rates, not one:

- the **average** over a day,
- the **peak hour**, usually a fixed share of the day,
- the **worst burst** you must survive, such as a launch or a sale.

Add one ratio, reads to writes. Reads can be cached and copied. Writes must reach the one place that owns the fact, so the write rate, not the total, often sets the hard part of the design.

![[diagram: 01-workload-spike | Three request rates for Box Office on one log scale. The sale burst is 45 times the peak hour.]]

The numbers on the diagram come from the worked example below. Two of the inputs are assumptions, not facts: the 12% share of the day in the busiest hour, and the six requests per buyer in the first minute. For a service that already runs, replace them with measurements, for example the busiest hour of last year's logs and the sale before this one. For a new service, write the assumption down and mark it as one, so that a reviewer can attack it.

## 3. Beyond requests: storage, bandwidth, memory

A request rate says how busy the service is. It does not say how much it stores, how many bytes cross the network, or whether the hot data fits in memory. Interviews ask for these early, and so does the Google SRE Workbook's design chapter, which turns a requirement into machines in a few lines of arithmetic [NALSD].

Its method is worth copying. Write each estimate in scientific notation, so that unit errors show. Round up aggressively, so that a limit is not hit by accident. The chapter's example logs 500,000 queries per second at 2 KB each: $5 \times 10^5 \times 8.64 \times 10^4 \times 2 \times 10^3$ bytes is 86.4 TB per day. A common 4 TB disk sustains perhaps 200 input/output operations per second, so one write per entry needs 2,500 disks. Holding 100 TB in RAM on machines of 64 GB needs 1,563 machines [NALSD]. Those are Google-scale numbers by design: "they're supposed to be." The point is the chain: size, then IOPS, then RAM, then network, and a verdict at each link. The chapter also asks four questions of every design: is it possible, can we do better, is it feasible, is it resilient [NALSD].

One caution from interview practice: do the arithmetic that changes a decision, and skip the rest. A candidate who computes storage only to conclude "it is a lot" has shown arithmetic and nothing else [HelloDelivery]. For Box Office each estimate below changes something.

```python
import gzip, json, random
random.seed(7)
events, seats_per_event, bytes_per_seat = 50, 20_000, 100          # 100 B/row incl. indexes: measured 99.9 in Lecture 3
inventory = events * seats_per_event * bytes_per_seat
print(f"seat inventory: {events*seats_per_event:,} rows x {bytes_per_seat} B = {inventory/1e6:.0f} MB")

orders_per_day = int(40_000 * 0.05)                                 # ASSUMPTION: 5% of sessions buy
order_bytes = 300                                                   # ASSUMPTION: order + payment rows with indexes
print(f"orders: {orders_per_day:,}/day x {order_bytes} B = {orders_per_day*order_bytes/1e6:.2f} MB/day, "
      f"{orders_per_day*order_bytes*365/1e6:.0f} MB/year; x3 replicas = {orders_per_day*order_bytes*365*3/1e6:.0f} MB")

req_per_day, log_bytes, retention, replicas = 1_000_000, 1_000, 30, 3   # ASSUMPTION: 1 KB per request log line
logs = req_per_day * log_bytes * retention * replicas
print(f"request logs: {req_per_day*log_bytes/1e9:.1f} GB/day x {retention} days x {replicas} copies = {logs/1e9:.0f} GB")

# Seat-map payload, built from the 20,000 seats of one event
statuses = ["free"] * 12_000 + ["held"] * 3_000 + ["sold"] * 5_000
random.shuffle(statuses)                                            # scattered, as a real map is
verbose = json.dumps([{"seat_id": i, "status": s, "price_cents": 3000 + (i % 10) * 500} for i, s in enumerate(statuses)]).encode()
code = {"free": "f", "held": "h", "sold": "s"}
compact = "".join(code[s] for s in statuses).encode()               # one byte per seat; prices come from a price table
for name, body in [("one JSON object per seat", verbose), ("one byte per seat", compact)]:
    print(f"seat map, {name:24s}: {len(body)/1e3:7.1f} KB raw, {len(gzip.compress(body))/1e3:6.1f} KB gzip")

buyers, maps_per_buyer = 15_000, 2                                  # ASSUMPTION: 2 seat-map fetches in the first minute
for name, body in [("one JSON object per seat", verbose), ("one byte per seat", compact)]:
    for how, size in [("raw", len(body)), ("gzip", len(gzip.compress(body)))]:
        print(f"first-minute bandwidth, {name:24s}, {how:4s}: {buyers*maps_per_buyer*size*8/60/1e6:7.0f} Mbit/s")
```

Output:

```text
seat inventory: 1,000,000 rows x 100 B = 100 MB
orders: 2,000/day x 300 B = 0.60 MB/day, 219 MB/year; x3 replicas = 657 MB
request logs: 1.0 GB/day x 30 days x 3 copies = 90 GB
seat map, one JSON object per seat:  1168.9 KB raw,   56.9 KB gzip
seat map, one byte per seat       :    20.0 KB raw,    4.5 KB gzip
first-minute bandwidth, one JSON object per seat, raw :    4676 Mbit/s
first-minute bandwidth, one JSON object per seat, gzip:     227 Mbit/s
first-minute bandwidth, one byte per seat       , raw :      80 Mbit/s
first-minute bandwidth, one byte per seat       , gzip:      18 Mbit/s
```

Four conclusions follow, and each one changes the design.

**Memory.** The whole seat inventory, 50 events of 20,000 seats, is 100 MB. Lecture 3 measures it: 1,000,000 seat rows take 99.9 MB in PostgreSQL, with their indexes. That fits in the memory of one small machine many times over. So the hard problem of Box Office is not size. It is contention: thousands of buyers writing to the same few rows. This is the single most useful result of the section, and a design that starts by sharding the seat table has not done the arithmetic.

**Writes.** The first minute of a sale makes 500 writes per second (the worked example shows how). Divide by the NALSD disk figure of 200 operations per second and you get 2.5 disks, even if every write costs one disk operation [NALSD]. A modern drive does far more. Write volume is not the problem either.

**Bandwidth.** This one is large. A seat map written as one JSON object per seat is 1.17 MB. Two fetches per buyer in the first minute is 4.7 gigabits per second, uncompressed. Compression brings it to 227 Mbit/s. Sending one byte per seat and looking up prices elsewhere brings it to 18 Mbit/s. A payload design, not a bigger server, removes the problem. The seat map is also the same bytes for every buyer of the event, which points to a cache or a CDN (Lecture 4). Gzip works unusually well on my compact string because the three letters are few; the ratio on real data will differ.

**Storage that grows.** The orders are tiny, 219 MB a year before replication. The request logs are the largest item, 90 GB for 30 days at three copies, and they are the item that scales with traffic and retention.

![[diagram: 01-box-office-sizes | Box Office data sizes on a log scale. Everything except the request logs, 90 GB, fits well inside the 64 GB memory of the machine used in the Google SRE Workbook example.]]

Keep a short table of latencies in your head, with its date. Jeff Dean's 2009 slide lists: main memory reference 100 ns; a round trip within the same datacenter 500,000 ns (0.5 ms); reading 1 MB sequentially from memory 250,000 ns; a disk seek 10,000,000 ns (10 ms); a packet from California to the Netherlands and back 150,000,000 ns (150 ms) [DeanNumbers]. These are 2009 figures. SSDs and faster networks have moved the middle of the table a long way, and the ratios between memory, the network and a continent are what has lasted. Re-measure on your own hardware before you rely on an absolute number.

## 4. Indicators: percentiles, histograms, and where you measure

An **SLI** (service level indicator) is a measured quantity that says how well the service is doing, such as the fraction of requests that succeed. An **SLO** (service level objective) is a target for it. An SLI should measure what the user feels. For a request-serving system the usual choices are the fraction of requests that succeed and the time they take [SRESLO]. The SRE monitoring chapter adds four signals to watch for any user-facing system: latency, traffic, errors, and saturation [SREMonitor]. **Saturation** is how "full" the service is, "emphasizing the resources that are most constrained": memory in a memory-bound system, I/O in an I/O-bound one [SREMonitor].

Latency needs a percentile, not a mean. The monitoring chapter's example: a service with a 100 ms average at 1,000 requests per second may still have 1% of requests taking 5 seconds [SREMonitor]. With 99% of requests at 50 ms and 1% at 5,000 ms, the mean is $0.99 \times 50 + 0.01 \times 5000 = 99.5$ ms. The mean looks healthy while one user in a hundred waits five seconds.

A fleet has many servers, and you cannot average their percentiles. If server A has a p99 of 113 ms and server B a p99 of 498 ms, their average, 305 ms, is not the p99 of the combined traffic. The standard fix is to export counts per latency bucket and add the counts across servers. The SRE monitoring chapter suggests boundaries spaced roughly exponentially, "by factors of roughly 3" [SREMonitor]. This code simulates two servers, merges their counts, and estimates the percentile from the buckets. The latencies are lognormal draws of my own, not measurements.

```python
import bisect
import numpy as np

def hist_percentile(counts, bounds, p):
    """counts[i] = requests with latency in (bounds[i-1], bounds[i]]; the last bucket is open."""
    target, cum, lo = p * sum(counts), 0, 0
    for c, hi in zip(counts, bounds + [float("inf")]):
        if cum + c >= target:
            return lo + (hi - lo) * (target - cum) / c   # linear inside the bucket
        cum, lo = cum + c, hi

def bucket_counts(latencies, bounds):
    counts = [0] * (len(bounds) + 1)
    for x in latencies:
        counts[bisect.bisect_left(bounds, x)] += 1
    return counts

rng = np.random.default_rng(11)                         # two servers; lognormal latencies in ms (my own model)
a = rng.lognormal(np.log(40), 0.45, 90_000)             # server A: 90,000 requests
b = rng.lognormal(np.log(120), 0.60, 10_000)            # server B: 10,000 requests, slower
both = np.concatenate([a, b])
pa, pb, true = (np.percentile(x, 99) for x in (a, b, both))
print(f"p99 A {pa:.0f} ms, p99 B {pb:.0f} ms, average of the two {np.mean([pa, pb]):.0f} ms, true combined p99 {true:.0f} ms")

for name, bounds in [("3x buckets", [10, 30, 100, 300, 1000, 3000, 10000]),
                     ("finer buckets", [10, 20, 30, 40, 60, 80, 100, 150, 200, 250, 300, 400, 600, 1000, 3000, 10000])]:
    counts = [x + y for x, y in zip(bucket_counts(a, bounds), bucket_counts(b, bounds))]   # add counts across servers
    print(f"{name:13s}: p99 from merged counts = {hist_percentile(counts, bounds, 0.99):.0f} ms  (counts {counts})")
```

Output:

```text
p99 A 113 ms, p99 B 498 ms, average of the two 305 ms, true combined p99 263 ms
3x buckets   : p99 from merged counts = 291 ms  (counts [93, 23552, 68233, 7466, 653, 3, 0, 0])
finer buckets: p99 from merged counts = 265 ms  (counts [93, 5642, 17910, 21776, 29083, 12419, 4955, 4452, 1655, 862, 497, 415, 199, 39, 3, 0, 0])
```

The average of the two p99s is 305 ms and the true combined p99 is 263 ms, because most requests went to the faster server. With 3x buckets the estimate is 291 ms; with sixteen finer buckets it is 265 ms. Coarse buckets are cheap to store and biased near the percentile you care about. Estimate the error before you set a tight SLO on a histogram: an SLO of "p99 under 280 ms" cannot be judged with a bucket edge at 300.

Where you measure also changes what you measure. The SRE book says client-side latency "is often the more user-relevant metric, but it might only be possible to measure latency at the server" [SRESLO]. A load balancer sees nothing of requests that never arrive. Say which proxy your SLI is, and what it cannot see. Lecture 7 covers client-side measurement and black-box probes.

Last, the window and the resolution are part of the SLI. The SRE book's burst example shows it for rates: a one-minute average cannot reveal an instantaneous load twice the mean [SRESLO]. Probing a service that targets 99.9% more than once or twice a minute is probably unnecessarily frequent, the monitoring chapter says, and it suggests sampling on the server into buckets and aggregating each minute [SREMonitor]. There is no correct resolution, only one that matches the speed of the failure you care about to the money you will spend watching for it.

## 5. SLOs and error budgets

A complete SLO says what is measured, where, and over what time:

> 99% of `GET /events` requests complete in under 300 ms, and 99.9% of well-formed requests succeed, measured at the load balancer over 30 days.

The **error budget** is one minus the SLO: the share of requests you may fail. A 99.9% target allows 0.1% failures, which the SRE availability table lists as 43.2 minutes per 30 days [SREAvailTable].

The budget is a control, not a punishment. As long as the uptime measured is above the SLO, "as long as there is error budget remaining", the book says "new releases can be pushed" [SRERisk]. When the budget runs out, release speed drops and the team spends effort on reliability. Perfect reliability is the wrong goal: insisting on 100% "can reduce the rate of innovation and deployment, require expensive, overly conservative solutions, or both" [SRESLO]. The budget also "removes the politics from negotiations" between a team that wants to ship and a team that wants stability, but only if both sides agreed to the policy in advance [SRERisk]. A policy imposed after the budget is spent is another argument.

**Count good events, not minutes.** A time-based number divides up-minutes by total minutes. A request-based number divides good requests by valid requests. The SRE book defines availability as often "the fraction of well-formed requests that succeed", and its appendix says that an aggregate measure is more useful for services whose load varies over a day or week [SRESLO] [SREAvailTable]. The difference is large. Take the three outages from the worked example. By time, the first two are 10 minutes each, 23% of a 43.2-minute budget, while the sale outage is one minute, 2.3%. By requests they are 4%, 66%, and 298%. Time-based accounting ranks the sale outage as the smallest, the opposite of what users experienced.

![[diagram: 01-budget-burn | The same 10-minute outage spends 4 percent of the monthly request budget at 3 a.m., 66 percent at the peak hour, and three budgets during a sale.]]

Define "valid" carefully. A request the client got wrong (a 400) should not count against you; a request your own bug rejected should. Write this down before an incident, not during one.

Not everything is a ratio. The SRE chapter sorts services by what they should measure: serving systems care about availability, latency, and throughput; storage systems about latency, availability, and durability; every system should track correctness, "was the right answer returned" [SRESLO]. Box Office has both kinds, plus a correctness duty. A starter set, deliberately small:

| Service part | SLI | Starting objective |
|---|---|---|
| Browse | Fraction of well-formed requests that succeed | 99.9% over 30 days |
| Browse | Latency of successful requests | 99% under 300 ms |
| Hold | Latency of successful holds | 99% under 1 second |
| Payment records | Durability: no confirmed payment lost | No losses, checked by reconciliation |
| Inventory | Correctness: seats confirmed to two buyers | Zero, checked by a daily job |

The last two are audits, not ratios of requests, and one failure is an incident. They do not fit the budget idea, which is why the SRE book separates durability and correctness from availability and latency.

Choosing the numbers has traps. Do not pick a target from current performance, which may lock you into "heroic efforts". Avoid absolutes. Start loose and tighten, because "it's better to start with a loose target that you tighten than to choose an overly strict target that has to be relaxed" [SRESLO]. An SLA is an SLO with consequences; the book's test is to ask "what happens if the SLOs aren't met?", and if there is no explicit consequence, "you are almost certainly looking at an SLO" [SRESLO]. The reverse of the heroic-effort trap exists too: if a service runs far better than its SLO, users build on the better behavior, and Google's Chubby team introduced planned outages "in response to being overly available" [SRESLO]. The SLO is what you will support, not just a floor. Keep few of them. The book's test is blunt: "if you can't ever win a conversation about priorities by quoting a particular SLO, it's probably not worth having that SLO" [SRESLO].

## 6. Burn rate

**Burn rate** is how fast the budget is being spent compared with the pace that would use exactly 100% by the end of the window. For a 99.9% SLO over 30 days, a steady 0.1% error rate is burn rate 1; a 1% error rate is burn rate 10 and empties the budget in 3 days; a total outage is burn rate 1,000 and takes 43 minutes [SREBurn].

The budget spent when an alert fires is

$$\text{budget spent} = \frac{\text{burn rate} \times \text{window}}{\text{period}}.$$

Here "window" is how long the error rate must be sustained and "period" is the SLO window (720 hours). The SRE Workbook recommends these starting points, and the arithmetic checks out: $14.4 \times 1 / 720 = 2\%$, $6 \times 6 / 720 = 5\%$, $1 \times 72 / 720 = 10\%$.

| Budget spent | Window | Burn rate | Action |
|---|---|---|---|
| 2% | 1 hour | 14.4 | Page |
| 5% | 6 hours | 6 | Page |
| 10% | 3 days | 1 | Ticket |

The workbook adds a short window, one twelfth of the long one, so that the alert stops soon after the errors stop [SREBurn]. This lecture keeps the definition and the table. How fast an alert detects, and how to design one, is Lecture 7.

## 7. Concurrency, Little's law, and the latency cliff

**Little's law** says that the average number of items in a system equals their arrival rate times the average time each spends in it: $L = \lambda W$. It needs no assumption about the arrival pattern or the service times. Karl Sigman's notes state the theorem for any sample path: if the arrival rate and the average time in the system both exist and are finite, then the time-average number in the system exists and equals their product [LittleNotes]. What counts as "the system" is your choice: the whole service, the queue only, or one server.

The SRE cascading-failure chapter applies it to a frontend at 1,000 requests per second with 100 ms latency: $1000 \times 0.1 = 100$ threads busy [SRECascade]. The same arithmetic sizes a connection pool: 10,000 requests per second at 200 ms keeps 2,000 requests in flight. If latency doubles, so does the number in flight, 4,000. That is the first link in many outages: slow calls hold resources, and the resources run out.

Utilization $\rho$ is busy time divided by total time. Little's law applied to the server alone says $\rho = \lambda S$, with $S$ the service time. For one server with random arrivals and random service times (an M/M/1 queue), the mean time in the system works out to

$$W = \frac{S}{1 - \rho}.$$

Sigman derives it from the same law [LittleNotes]. With $S = 40$ ms the formula gives 80 ms at 50% load, 200 ms at 80%, 400 ms at 90%, 800 ms at 95%. This simulation checks it. Each server is first-come first-served; the arrival and service times are random draws of my own with a fixed seed.

```python
import heapq, math
import numpy as np

def simulate(rate, service_ms, servers, n, seed, lognormal=False):
    """FCFS queue, Poisson arrivals at `rate` per ms, `servers` identical servers. Returns arrival and departure times (ms)."""
    rng = np.random.default_rng(seed)
    arrive = np.cumsum(rng.exponential(1 / rate, n))
    if lognormal:                                    # same mean, heavier tail: sigma = 1
        work = rng.lognormal(math.log(service_ms) - 0.5, 1.0, n)
    else:
        work = rng.exponential(service_ms, n)
    free = [0.0] * servers                           # heap of times at which each server is next free
    depart = np.empty(n)
    for i in range(n):
        start = max(arrive[i], heapq.heappop(free))
        depart[i] = start + work[i]
        heapq.heappush(free, depart[i])
    return arrive, depart

S = 40.0
print("M/M/1, S = 40 ms: mean time in system")
for rho in (0.5, 0.8, 0.9, 0.95):
    a, d = simulate(rho / S, S, 1, 400_000, seed=1)
    print(f"  rho {rho:.2f}: formula {S/(1-rho):4.0f} ms, simulated {np.mean(d - a):5.0f} ms")
runs = [np.mean(np.subtract(*simulate(0.95 / S, S, 1, 400_000, seed=s)[::-1])) for s in range(10)]
print(f"  rho 0.95, ten seeds: {min(runs):.0f} to {max(runs):.0f} ms")

def erlang_c(c, offered):                            # probability that an arrival must wait; offered = lambda * S
    top = offered**c / math.factorial(c) * c / (c - offered)
    return top / (sum(offered**k / math.factorial(k) for k in range(c)) + top)

print("Eight workers at the same total load: eight separate queues, or one shared queue (M/M/8)")
for rho in (0.6, 0.8, 0.9):
    split = S / (1 - rho)
    pooled = S + erlang_c(8, 8 * rho) * S / (8 * (1 - rho))
    a, d = simulate(8 * rho / S, S, 8, 400_000, seed=1)
    print(f"  rho {rho:.1f}: eight queues {split:4.0f} ms; one pool {pooled:5.1f} ms by formula, {np.mean(d - a):5.1f} ms simulated")

print("Little's law with lognormal service times, 8 servers, rho 0.8")
a, d = simulate(8 * 0.8 / S, S, 8, 400_000, seed=2, lognormal=True)
t = np.concatenate([a, d]); step = np.concatenate([np.ones_like(a), -np.ones_like(d)])
order = np.argsort(t); t, step = t[order], step[order]
inside = np.cumsum(step)
L = np.sum(inside[:-1] * np.diff(t)) / (t[-1] - t[0])          # time-average number in the system
lam = len(a) / (a[-1] - a[0]); W = np.mean(d - a)
print(f"  L = {L:.2f}   lambda x W = {lam:.4f}/ms x {W:.1f} ms = {lam*W:.2f}")

print("99th percentile of time in the system, rho 0.9, 8 servers")
a, d = simulate(8 * 0.9 / S, S, 8, 400_000, seed=3)
print(f"  one pool, simulated: {np.percentile(d - a, 99):.0f} ms")
a, d = simulate(0.9 / S, S, 1, 400_000, seed=3)
print(f"  one queue of the eight: simulated {np.percentile(d - a, 99):.0f} ms, formula {-math.log(0.01) * S / 0.1:.0f} ms")
```

Output:

```text
M/M/1, S = 40 ms: mean time in system
  rho 0.50: formula   80 ms, simulated    80 ms
  rho 0.80: formula  200 ms, simulated   203 ms
  rho 0.90: formula  400 ms, simulated   426 ms
  rho 0.95: formula  800 ms, simulated   878 ms
  rho 0.95, ten seeds: 698 to 906 ms
Eight workers at the same total load: eight separate queues, or one shared queue (M/M/8)
  rho 0.6: eight queues  100 ms; one pool  41.7 ms by formula,  41.7 ms simulated
  rho 0.8: eight queues  200 ms; one pool  51.4 ms by formula,  51.8 ms simulated
  rho 0.9: eight queues  400 ms; one pool  75.1 ms by formula,  78.3 ms simulated
Little's law with lognormal service times, 8 servers, rho 0.8
  L = 8.65   lambda x W = 0.1600/ms x 54.1 ms = 8.65
99th percentile of time in the system, rho 0.9, 8 servers
  one pool, simulated: 284 ms
  one queue of the eight: simulated 1857 ms, formula 1842 ms
```

The formula holds, and it bends: 80 ms at half load, 400 ms at 90%. Near the cliff even a 400,000-request run converges slowly. At 95%, ten seeds gave means from 698 to 906 ms, so measurements are noisiest exactly where you need them. The Little's law lines show it holding for lognormal service times with eight servers: the time-average count, 8.65, equals the rate, 0.16 per ms, times the mean time, 54.1 ms.

![[diagram: 01-latency-cliff | Mean time in the system for a 40 ms request as utilization rises. The curve bends sharply after 80 percent. The dashed marker is the 60 percent target used in the worked example.]]

The second block explains why the "60% utilization" rule is not universal. A worker here is one CPU core serving one request at a time, so it is a CPU-bound model: the 8-worker server of the worked example is 8 cores. Eight such workers can be run as eight separate queues, each at 90%, or as one shared queue in front of all eight. The separate queues behave like eight M/M/1 queues, 400 ms. The shared pool follows Erlang's C formula for the M/M/c queue, the probability that an arriving request finds all $c$ servers busy [MMc]. It gives 75 ms at 90% load, and its 99th percentile is 284 ms against 1,857 ms. A pool tolerates a higher utilization because a free worker is almost always available to take the next request. This is also why one big pool beats several small ones.

![[diagram: 01-pooled-queues | Mean time in the system for a 40 ms request. Eight separate queues reach 400 ms at 90 percent load. One shared pool of eight servers stays near 75 ms.]]

Do not treat this as permission to run at 90%. The model assumes independent random arrivals, exponential work and perfectly shared workers. Real servers pause for garbage collection, share caches, and see bursts that are correlated. The SRE monitoring chapter recommends a utilization target because many systems "degrade in performance before they achieve 100% utilization" [SREMonitor], and a target is what you write into the SLO. Choose it from a load test of your own service, and say which kind of pool it is. If the work waits on I/O, concurrency is limited by connections and memory, not cores, and Little's law is how you size them.

## 8. Fan-out and per-call budgets

A page rarely makes one call. If each of $n$ parallel backend calls is slow 1% of the time, the page is slow with probability $1 - 0.99^n$. For 5 calls that is 4.9%. For 20 calls it is 18.2%. For 100 calls it is 63.4%. The SRE monitoring chapter states the effect directly: "the 99th percentile of one backend can easily become the median response of your frontend" [SREMonitor]. This assumes independent calls. A shared cause, such as one slow database, makes it worse.

![[diagram: 01-fanout-tail | The chance that a page is slow grows quickly with the number of calls it makes, even if each call is slow only 1 percent of the time.]]

Turn the formula around to set a target for each call. Suppose the page SLO is "99% of pages in under 300 ms" and each page makes $n$ independent calls in parallel. The page is fast only if every call is fast. If each call must be fast with probability $q$, the page is fast with probability $q^n$, so $q = 0.99^{1/n}$. For 1 call that is p99. For 5 calls, $q = 0.99799$: each call needs a p99.8 under the budget. For 20 calls, p99.95. For 100 calls, p99.99. The tail you must control gets deeper as the fan-out grows, and tails are much harder to control than medians.

Calls in sequence add their times instead. A 300 ms page with three sequential calls and 60 ms of rendering leaves about 80 ms per call. To keep the page at p99, each call needs that 80 ms at about p99.67, because three calls that each miss 0.33% of the time miss together at most 1% of the time. That is before the network. Write these per-call budgets into the design. They are the first thing a design review should check.

What do you do if the tail is still too heavy? "The Tail at Scale" lists techniques that attack variability rather than the mean: hedged and tied requests, which send a second copy to another replica, and micro-partitions, which spread a slow machine's work across many others [TailScale]. In the paper's Bigtable example, hedging cut the 99.9th percentile of a 1,000-key read from 1,800 ms to 74 ms for 2% more requests (the authors' 2013 measurement). Hedging only works for requests that are safe to repeat (Lecture 2), and it adds load; Lecture 6 teaches how and when to use it.

## 9. Dependencies, redundancy, and recovery time

Required dependencies in series multiply: $0.9995 \times 0.9995 \times 0.999 = 0.9980$. Redundant copies in parallel look better: two independent replicas at 99.9% each fail together with probability $0.001^2$, giving 99.9999%.

That figure is a model, not a promise. It assumes failures are independent. Suppose half of each replica's failures come from something both share, such as a bad deploy or a common configuration. Then the shared part, 0.05%, stays, and the pair reaches only about 99.95%. Redundancy buys protection from independent faults only. Lecture 5 returns to this.

There is a second lever. AWS defines availability as uptime over uptime plus downtime, and writes it with two averages: **MTBF**, mean time between failures, and **MTTR**, mean time to repair or recover, which includes **MTTD**, the mean time to detect the failure [AWSAvail]:

$$A = \frac{\text{MTBF}}{\text{MTBF} + \text{MTTR}}.$$

Less frequent failure, faster detection and faster repair are the three factors that improve availability [AWSAvail]. The table below applies the formula to one 30-day month, 43,200 minutes. The budget at 99.9% is 43.2 minutes.

```python
# Availability from failure and recovery times, over one 30-day month (43,200 minutes). Budget at 99.9%: 43.2 minutes.
MONTH = 30 * 24 * 60
print("failures/month  minutes to recover   downtime   availability   meets 99.9%?")
for failures, mttr in [(1, 60), (1, 30), (2, 25), (2, 10), (4, 10), (4, 2), (4, 0.5)]:
    down = failures * mttr
    mtbf = (MONTH - down) / failures                      # mean time up between failures
    a = mtbf / (mtbf + mttr)                              # A = MTBF / (MTBF + MTTR)
    print(f"{failures:>8}  {mttr:>16}  {down:>9.1f} min  {a:>12.4%}   {'yes' if a >= 0.999 else 'no'}")
```

Output:

```text
failures/month  minutes to recover   downtime   availability   meets 99.9%?
       1                60       60.0 min      99.8611%   no
       1                30       30.0 min      99.9306%   yes
       2                25       50.0 min      99.8843%   no
       2                10       20.0 min      99.9537%   yes
       4                10       40.0 min      99.9074%   yes
       4                 2        8.0 min      99.9815%   yes
       4               0.5        2.0 min      99.9954%   yes
```

Read down the table. A service that fails twice a month and takes a person 25 minutes, including noticing, waking up, and fixing, misses 99.9%. The same two failures with a 10-minute recovery meet it. A service that fails four times a month but recovers in 30 seconds by itself is at 99.995%, better than a service that fails once and needs 30 minutes. For small $\text{MTTR}/\text{MTBF}$, $A \approx 1 - \text{MTTR}/\text{MTBF}$, so halving the recovery time buys the same availability as doubling the time between failures. Recovery is often cheaper to improve than failure is to prevent. This is the argument for automatic failover over a runbook. It is also why detection time sits inside MTTR: a failure you notice after 15 minutes has spent a third of the budget before anyone starts.

Use the formula as a way to reason, not to predict. The same AWS paper warns that MTBF and MTTR are averages; that software does not wear out the way hardware does, since each release adds new defects; and that "reasons it fails in the future are likely to be different and possibly unknowable" [AWSAvail]. A forward-looking MTBF for a distributed service is a forecast.

## 10. Capacity, headroom, cost, and the burst

Capacity planning turns the workload into machines. The SRE cascading-failure chapter gives a worked case: if every cluster's breaking point is 5,000 requests per second and peak load is 19,000, you need $\lceil 19000 / 5000 \rceil = 4$ clusters to carry the load, and about 6 to run at "N + 2", surviving one planned and one unplanned loss [SRECascade].

Apply the same arithmetic to a burst. Holding 13 servers all month for a one-minute sale costs 6.5 times the server-hours of the normal fleet. There are three answers, each with a cost: hold the capacity, absorb the burst in a queue, or admit buyers gradually through a waiting room. Lecture 4 and Lecture 8 compare them. The SLO tells you which cost is acceptable: a waiting room adds latency for buyers, which may be fine for a sale and wrong for browsing.

"Let the autoscaler handle it" is a fourth answer, and the arithmetic of time rules it out for a burst this short. An autoscaler reacts to a metric after the metric has moved. By default, Amazon EC2 publishes metrics at five-minute intervals, and at one minute with detailed monitoring; a scaling policy does not count a new instance toward the group's metrics until its configured warmup time has passed [AWSTarget]. Then new servers must launch, start the application and pass health checks. This model is my own, with assumed delays: the base fleet is 2 servers of 200 requests per second each at full load, and the burst is 1,500 requests per second for 60 seconds. It counts the share of burst requests that arrive while enough capacity exists.

```python
# Capacity added by an autoscaler against a 60-second sale burst (my model; the delays are assumptions)
base_rps, burst_rps, burst_s = 2 * 200, 1_500, 60         # 2 servers x 200 requests/s at full load; 15,000 buyers x 6 requests
for delay in (0, 30, 60, 180, 420):                       # metric interval + alarm + launch + warmup, in seconds
    capacity = [base_rps if t < delay else 8 * 200 for t in range(burst_s)]   # 8 servers once the new ones are ready
    served = sum(min(burst_rps, c) for c in capacity) / (burst_rps * burst_s)
    print(f"scale-out ready {delay:>3} s after the burst starts: {served:5.1%} of burst requests had capacity")
```

Output:

```text
scale-out ready   0 s after the burst starts: 100.0% of burst requests had capacity
scale-out ready  30 s after the burst starts: 63.3% of burst requests had capacity
scale-out ready  60 s after the burst starts: 26.7% of burst requests had capacity
scale-out ready 180 s after the burst starts: 26.7% of burst requests had capacity
scale-out ready 420 s after the burst starts: 26.7% of burst requests had capacity
```

With scale-out ready 60 seconds or later, the burst is over before the new capacity exists, and only the 26.7% that the base fleet could serve got through. Even 30 seconds is too slow. This is the gap between the one-minute metric and the one-minute sale. Autoscaling is right for a slow rise, such as a morning ramp. It is wrong for a spike that peaks in seconds.

![[diagram: 01-autoscale-lag | Share of a 60-second sale burst that met enough capacity, by when scale-out was ready. My model, with assumed delays: after 30 seconds 63.3 percent, after 60 seconds or later only the 26.7 percent the base fleet could serve.]]

The AWS name for the alternative is **static stability**: a statically stable system keeps working when a dependency is impaired, because it does not need to launch or change anything in response. AWS's example is overprovisioning across three Availability Zones by 50 percent, so that each zone runs at only 66 percent of the load it was tested at and two zones can carry the load without launching an instance [AWSStatic]. This is headroom chosen on purpose, and it is the same trade the AWS Reliability Pillar frames: spend more on capacity for static stability, or rely on automatic scaling when more capacity is needed [AWSReliability]. Neither answer is free. The SLO decides which is acceptable.

Now put every number to work. Use a table like this one in your design notes.

| Number | What it rules out | What it pushes toward |
|---|---|---|
| Sale burst is 45 times the peak hour | Sizing for the average; autoscaling alone | A waiting room or queue (Lecture 4), or capacity held ready |
| Whole seat inventory is 100 MB | Sharding the seat table for size | Attention on contention (Lecture 3) |
| Seat map of 1.17 MB per fetch | Sending one JSON object per seat | A compact payload and a cache or CDN |
| 99.9% leaves 43.2 minutes | Failover that needs a person for 30 minutes | Automatic failover |
| Three hard dependencies at 99.95%, 99.95%, 99.9% | Promising 99.9% overall | Soft dependencies (Lecture 6) |
| p99 of 300 ms with 5 calls per page | Calls that each take 300 ms at p99 | A tighter per-call target |
| 13 servers for a 1-minute burst | Holding that capacity all month if cost matters | Burst handling that does not need full capacity |

## Worked example

Box Office has 40,000 sessions on a normal day, with 25 requests per session. This script computes every number below. The 12% peak-hour share, the 40 ms of work per request, the 8 CPU-bound workers per server and the 60% utilization target are assumptions.

```python
# Box Office workload, budget, capacity and dependencies. All inputs are assumptions stated in the lecture.
sessions, req_per_session = 40_000, 25
daily = sessions * req_per_session                       # requests per normal day
avg = daily / 86_400
peak_hour = daily * 0.12 / 3600                          # ASSUMPTION: 12% of the day falls in the busiest hour
burst = 15_000 * 6 / 60                                  # 15,000 buyers x 6 requests in the first minute
print(f"daily {daily:,}  avg {avg:.1f}/s  peak hour {peak_hour:.1f}/s  burst {burst:,.0f}/s")
print(f"burst / peak hour = {burst/peak_hour:.0f}x   burst / average = {burst/avg:.0f}x")

sale_requests = 15_000 * 6 + 15_000 * 10                  # first minute, then 10 more per buyer
month = 30 * daily + sale_requests
budget = month * 0.001
print(f"month {month:,}  budget at 99.9% = {budget:,.0f} failed requests")
for label, rate, minutes in [("3 a.m.", 2, 10), ("peak hour", peak_hour, 10), ("sale", burst, 1)]:
    failed = rate * 60 * minutes
    print(f"  outage {minutes:>2} min at {label:9s}: {failed:>7,.0f} failed = {100*failed/budget:5.1f}% of budget")

busy = burst * 0.040                                      # 40 ms of CPU work per request
workers = busy / 0.6                                      # 60% utilization target (an illustration)
servers = -(-workers // 8)                                # 8 workers per server (CPU-bound: 1 worker = 1 core)
print(f"busy workers {busy:.0f}, workers at 60% {workers:.0f}, servers {servers:.0f}; "
      f"server-hours {servers*720:,.0f} vs {2*720:,} = {servers*720/(2*720):.1f}x")

a = 0.9995 * 0.9995 * 0.999
print(f"three required dependencies: {a:.4%}  = {(1-a)*43200:.0f} min/month of failure")

reads_per_buyer, writes_per_buyer = 4, 2                  # first minute: event page, 2 seat maps, status poll; hold, pay
print(f"sale: {15_000*reads_per_buyer/60:,.0f} reads/s and {15_000*writes_per_buyer/60:,.0f} writes/s; "
      f"holds {15_000/60:,.0f}/s over the minute, {15_000/30:,.0f}/s if all come in the first 30 s; a 200-IOPS disk handles one write each, so {15_000*writes_per_buyer/60/200:.1f} disks")
```

Output:

```text
daily 1,000,000  avg 11.6/s  peak hour 33.3/s  burst 1,500/s
burst / peak hour = 45x   burst / average = 130x
month 30,240,000  budget at 99.9% = 30,240 failed requests
  outage 10 min at 3 a.m.   :   1,200 failed =   4.0% of budget
  outage 10 min at peak hour:  20,000 failed =  66.1% of budget
  outage  1 min at sale     :  90,000 failed = 297.6% of budget
busy workers 60, workers at 60% 100, servers 13; server-hours 9,360 vs 1,440 = 6.5x
three required dependencies: 99.8001%  = 86 min/month of failure
sale: 1,000 reads/s and 500 writes/s; holds 250/s over the minute, 500/s if all come in the first 30 s; a 200-IOPS disk handles one write each, so 2.5 disks
```

1. **Workload.** One million requests a day is 11.6 per second on average. If 12% of the day falls in one hour, the peak is 33.3 per second. The sale is 15,000 buyers making 6 requests in the first minute: 1,500 per second, 45 times the peak hour and 130 times the average.
2. **Read and write split.** Of each buyer's six requests, four read (event page, two seat maps, a status check) and two write (hold, pay): 1,000 reads and 500 writes per second. The holds are 250 per second averaged over the minute, but buyers press "hold" in the first seconds: if all 15,000 holds come in the first 30 seconds, that is 500 per second, the figure Lectures 4, 6 and 8 use.
3. **Month and budget.** 30 normal days plus one sale (90,000 requests in the first minute and 150,000 after) is 30,240,000 requests. At 99.9% the budget is 30,240 failed requests, or 43.2 minutes if the load were flat.
4. **What an outage costs.** Ten minutes of total outage at 3 a.m. (2 requests per second) fails 1,200 requests, 4.0% of the budget. At the peak hour it fails 20,000, 66.1%. One minute at sale rate fails 90,000, which is 298% of the month's budget.
5. **Capacity.** At 40 ms of work per request the sale needs 60 busy workers. At 60% utilization that is 100 workers, or 13 servers of 8. For the average rate, 0.46 busy workers, so 2 servers suffice. Holding 13 servers all month costs 9,360 server-hours against 1,440: 6.5 times more.
6. **Dependencies.** The payment provider at 99.95%, the database at 99.95% and the identity service at 99.9%, all required: 99.80%. That is about 86 minutes of failure per month, double the 43.2-minute budget, before any bug of our own.
7. **Size.** Seat inventory 100 MB; orders 657 MB a year with three copies; logs 90 GB for 30 days; seat map 1.17 MB or 20 KB depending on the payload design. Memory is not the constraint.
Result: the design must handle a burst 45 times above peak without paying for it all month. It must not let any single dependency fail a browse request. It must treat contention on seat rows, and the seat-map payload, as the hard problems, not storage. Those sentences are the start of the architecture.

## Limits and open questions

**Every estimate here is an assumption chain.** The 12% peak-hour share, the 6 requests per buyer, the 5% purchase rate, 1 KB per log line, 40 ms per request, and the 60% target are illustrations I chose, not measurements. The NALSD chapter says the same of its own numbers: "examples of sound reasoning and assumption making are more important than any final values" [NALSD]. The skill is showing the chain so a reviewer can change a link.

**The queueing results are a teaching model.** M/M/1 and M/M/c assume random independent arrivals and exponential service. Real workloads have correlated arrivals and different service-time distributions, so the cliff can be steeper or later. Little's law does not share this weakness, since it assumes neither. The figures in this lecture's simulations are my own runs with fixed seeds.

**The independence assumption.** The fan-out formula, the per-call quantiles, the dependency product and the parallel-replica figure all assume independent failures or slowness. A shared database or a shared deploy makes reality worse. Say so next to every use.

**MTBF and MTTR are averages.** AWS's own paper says they are hard to predict for software and that actual values vary around the average [AWSAvail]. A mean of 10 minutes to recover hides the one failure that took two hours.

**Low-traffic services.** A ratio SLO assumes enough traffic for the ratio to be stable. A back-office tool with 1,000 requests a month and a 99.9% SLO has a budget of one request. One failure uses all of it and two break the SLO, though the tool may be healthy. The SRE Workbook flags that alerting "can become particularly sensitive to nonsignificant events during low-traffic periods" [SREBurn]. There is no single established answer. Options include a looser target, a longer window, synthetic traffic that makes the ratio meaningful, or no SLO and a simple ticket queue.

**What is established and what is claimed.** Established in the sources used: the definitions of SLI, SLO, and SLA; percentiles over means; error budgets as a release control; the arithmetic of availability tables; Little's law as a theorem. Claimed or judgment: the paging thresholds (burn rates 14.4 and 6) are "reasonable starting numbers" in the workbook, and the ticket threshold (burn rate 1) is "a good baseline"; its authors say the right values depend on the service. The hedging result is the authors' own measurement on one benchmark. Dean's latency table is from 2009.

**Open.** How to set targets for services with highly heterogeneous users (the SRE book suggests separate objectives per workload class, which multiplies the number of SLOs) and how to measure user-perceived quality when no metric captures it. The SRE book says "it's hard to specify 'user delight' with an SLO".

## In practice

**Fill in a numbers sheet before you draw anything.** One page, with every input marked as measured or assumed: users, sessions per user, requests per session, read-to-write ratio, payload bytes, retention, replication factor, peak share of the day, burst size. Below it, the derived values: average, peak and burst rates; storage per day and in total; bandwidth at the burst; the hot working set against the memory of one machine. Put the sheet in the design document. When a number changes, the design reviewer sees which decision it moves.

**Write each SLO as a measurable sentence.** Name the measurement point, the window, and what counts as valid. Count requests, not minutes. Export latency histograms with a bucket edge near the SLO threshold. Set the target from what the user needs, not from last quarter's graph, and start loose.

**Review each SLO once a quarter with one question:** what did we last decide differently because of this number? If the answer is nothing, delete it or call it a dashboard graph.

**In code review, check each new synchronous call on a user path.** It must state its timeout and its share of the latency budget. A call with no timeout takes whatever time the dependency takes, and by Little's law it holds a thread for that long.

**In a design review, ask whether an SLO covers the moment that makes the money.** For Box Office that is the sale. A monthly 99.9% that a one-minute sale outage can spend three times over is not a promise about the thing that matters. Lecture 8 returns to this.

**Before anyone says "we will autoscale", ask for the numbers.** How long from the metric moving to a server taking traffic, and how long does the burst last? If the first is longer than the second, the answer is held capacity, a queue, or a waiting room.

**Check the headroom claim with a load test.** Find the utilization at which p99 crosses the SLO for your own service, then set the target below it. Watch saturation of the scarce resource, and the p99 over a one-minute window as an early signal [SREMonitor].

**Carry reference latencies, dated.** Memory, the same-zone round trip, a disk, a continent. Use them to reject a design before measuring it.

**Common mistakes.** Sizing for the average. Setting a target equal to the current performance and then living in heroic effort. Multiplying availabilities of redundant components as if they could not fail together. Quoting 60% utilization with no reason. Counting minutes of downtime when load varies. Computing storage "to be thorough" and changing nothing because of it.

## Explain it back

<details><summary>Explain to a colleague how you go from "we sell tickets" to a request rate you can size for.</summary>

A good explanation covers:

- Functional requirements first, with the three or four things the user does, and what is out of scope.
- Three rates, not one: average, peak hour, and the worst burst you promise to survive. Which inputs are assumptions and how you would measure them.
- Users times sessions times requests per session, divided by the window; the read-to-write split.
- Why the sale, not the average, sets the design: 45 times the peak hour.
- Which numbers rule out which designs.

</details>

<details><summary>Explain why the mean latency hides problems, and what you would measure instead.</summary>

A good explanation covers:

- The 99% at 50 ms and 1% at 5,000 ms example: mean 99.5 ms, one user in a hundred waits five seconds.
- Percentiles over a histogram of bucket counts, because percentiles cannot be averaged across servers.
- The bucket-edge error near the SLO threshold.
- Where you measure: a load balancer misses requests that never arrive.
- Fan-out: 1 - 0.99^n, so a page of 100 calls is slow 63.4% of the time.

</details>

<details><summary>Explain Little's law and use it to size a connection pool and to say what happens when latency doubles.</summary>

A good explanation covers:

- L = lambda W for any stable system, with no assumption about the distribution.
- The system is whatever you choose to count: the service, the queue, or the servers.
- 10,000 requests per second at 200 ms is 2,000 in flight; double the latency and it is 4,000.
- Slow calls hold resources, so the resources run out first.
- The link to the latency cliff: W = S / (1 - rho).

</details>

<details><summary>Explain the error budget and burn rate to a product manager.</summary>

A good explanation covers:

- The budget is one minus the SLO; 99.9% is 43.2 minutes, or 30,240 requests, for the month in the example.
- Counting requests, so the same 10-minute outage costs 4%, 66% or 298% depending on when it happens.
- The budget as a release control agreed in advance, not a punishment.
- Burn rate as speed of spending; 14.4 over one hour is 2% of the budget.
- Why 100% is the wrong target.

</details>

<details><summary>Explain why recovery time can buy as many nines as redundancy.</summary>

A good explanation covers:

- A = MTBF / (MTBF + MTTR), and that MTTR includes the time to detect.
- Two failures a month at 25 minutes each miss 99.9%; at 10 minutes each they meet it.
- Redundancy only protects against independent faults.
- MTBF and MTTR are averages and forecasts, not guarantees.
- The argument for automatic recovery over a runbook.

</details>

## Interview questions

<details><summary>You are designing a ticketing service with 40,000 sessions a day and 25 requests per session. Estimate average and peak request rates, and say what else you would estimate.</summary>

**Model answer.** One million requests a day is 11.6 per second on average. For the peak, state the assumption: if 12% of the day lands in the busiest hour, 33 per second. Then ask whether there are bursts, since a sale of 15,000 buyers making 6 requests in a minute is 1,500 per second, 45 times the peak hour; that figure, not the average, sizes the system. Then estimate the read-to-write ratio, because writes reach the owner of the data. Then storage, bandwidth and memory, but only the ones that change a decision.

**Common weak answer.** "About 12 requests per second, so one server is enough." It sizes for the average and ignores the burst the business cares about.

**Follow-up.** *How would you replace the 12% assumption?* Take the busiest hour of last year's logs, or the previous sale, and use its measured share.

</details>

<details><summary>Estimate the storage, bandwidth and memory for the seat inventory and seat map of 50 events with 20,000 seats each. Does the hot data fit in RAM on one machine?</summary>

**Model answer.** 1,000,000 seat rows at about 100 bytes with indexes is 100 MB, which fits in RAM many times over (Lecture 3 measures 99.9 MB). Orders are small: 219 MB a year at 2,000 orders a day and 300 bytes each. The logs are the big item: 1 KB a request, 30 days, three copies, 90 GB. Bandwidth is the surprise. A seat map as JSON objects is 1.17 MB, and 15,000 buyers fetching it twice in a minute is 4.7 Gbit/s raw, 227 Mbit/s gzipped. A one-byte-per-seat payload is 18 Mbit/s gzipped. So size is not the problem. Contention on the seat rows and the payload are.

**Common weak answer.** "It is a lot of data, so we need to shard." It states a conclusion without the arithmetic and shards a table that fits in memory.

**Follow-up.** *What is the first change you would make?* Change the payload and put the seat map in a cache or CDN, since every buyer of an event gets the same bytes.

</details>

<details><summary>What is the difference between functional and non-functional requirements, and what do you do about scope in the first five minutes?</summary>

**Model answer.** Functional requirements are the "users should be able to" statements; non-functional ones are qualities of the system: latency, availability, scale, durability, correctness, and they should be quantified. In a short interview or a short design meeting you ask targeted questions, keep the top three features and the three to five qualities that matter most, and state what is below the line, out of scope. For Box Office the qualities in order are: no double sales, no lost orders, surviving a burst, fast holds, fast browsing.

**Common weak answer.** "Functional is what it does and non-functional is performance," followed by a long list of every feature. It skips prioritization and never says what is out of scope.

**Follow-up.** *Why is "the system should be low latency" a weak requirement?* It is true of every system and names no part and no number. "Holds answer in under one second at p99" can be checked.

</details>

<details><summary>Your service handles 10,000 requests per second with a mean latency of 200 ms. How many requests are in flight? What happens if latency doubles?</summary>

**Model answer.** Little's law: in flight = rate times time = 10,000 × 0.2 = 2,000. Latency doubling doubles it to 4,000 at the same arrival rate, so thread pools, connections and memory must have room for that, or the extra requests queue and latency rises further. The law holds for any stable system whatever the distributions. Say what you count as the system.

**Common weak answer.** "200 ms is fast, so it is fine." It does not compute the concurrency or notice the feedback loop in which slow calls hold resources.

**Follow-up.** *Why does latency rise sharply as utilization approaches 100%?* In a single-server queue the mean time in the system is S / (1 - rho): 80 ms at 50% load for a 40 ms request, 400 ms at 90%, 800 ms at 95%.

</details>

<details><summary>Why can a pool of eight workers safely run hotter than a single worker, and does that mean you can run at 90% utilization?</summary>

**Model answer.** With one shared queue an arriving request waits only if all eight workers are busy, which Erlang's C formula gives. At 90% load, eight separate queues give a mean of 400 ms for a 40 ms request, and one shared pool gives about 75 ms, with a 99th percentile of 284 ms against 1,857. So a pool tolerates more load, and one big pool beats several small ones. But the model assumes random independent arrivals and perfectly shared workers; real servers have pauses and correlated bursts, so you pick the target by load-testing your own service until p99 crosses the SLO.

**Common weak answer.** "Never go above 60%." It repeats a number without the reason, and it is wrong for a shared pool.

**Follow-up.** *What if the work waits on I/O instead of using a CPU?* Then concurrency is limited by connections and memory, not cores, and you size them by Little's law.

</details>

<details><summary>A page fans out to 100 backends in parallel, each with a p99 of 10 ms. What is the page's chance of being slow, and how do you fix it?</summary>

**Model answer.** If each call is slow 1% of the time and calls are independent, the page is slow with probability $1 - 0.99^{100} = 63.4\%$: the backend's p99 becomes the page's median. To get a page p99 you need each call at p99.99. Fixes attack the tail: fewer calls on the critical path, tighter per-call timeouts, hedged or tied requests for calls that are safe to repeat, and micro-partitions so work moves off a slow machine. In the paper's Bigtable example, hedging after 10 ms cut the 99.9th percentile from 1,800 ms to 74 ms for 2% more requests. Independence is optimistic: a shared slow database makes it worse.

**Common weak answer.** "Add more servers." More servers do not shorten the tail of each call, and fan-out makes the tail the common case.

**Follow-up.** *What must be true of a request to hedge it?* It must be safe to repeat, which means idempotent, and you must budget for the added load.

</details>

<details><summary>Three required dependencies promise 99.95%, 99.95% and 99.9%. What can you promise, and how would you reach 99.99%?</summary>

**Model answer.** At most their product, 99.80%, which is about 86 minutes of failure a month before your own bugs. To go higher: make dependencies optional so the page still works without them; add independent redundancy, remembering that shared causes cap it; and reduce recovery time, since A = MTBF / (MTBF + MTTR). Four failures a month at 30 seconds each is 99.995%, while one failure of 30 minutes is 99.93%. Automatic failover and fast detection buy nines that redundancy alone does not.

**Common weak answer.** "Add a second copy of everything, so 99.9999%." It assumes independent failures and ignores deploys, configuration and recovery time.

**Follow-up.** *Why is MTTR a forecast and not a promise?* It is an average over past failures; future failures differ and some take far longer than the mean.

</details>

<details><summary>You must survive a burst 45 times the peak hour that lasts one minute. Do you pre-provision or autoscale?</summary>

**Model answer.** Compute the cost and the time. Holding 13 servers for the month costs 6.5 times the server-hours of 2. An autoscaler reacts after the metric moves; with metrics at one to five minutes plus launch and warmup, capacity arrives after the burst. In my model, even scale-out ready 30 seconds in leaves 37% of burst requests without capacity. So hold capacity (static stability), absorb the burst in a queue, or admit buyers through a waiting room, and decide by which cost the SLO allows. Autoscaling suits slow rises.

**Common weak answer.** "Autoscale, because it is cheaper." It never compares the reaction time with the length of the burst.

**Follow-up.** *What does static stability mean?* The system keeps working when a dependency is impaired because the capacity is already there, for example overprovisioning three zones by 50% so two can carry the load.

</details>

## Check yourself

<details><summary>Box Office averages 11.6 requests per second. Why is that number nearly useless for sizing?</summary>The average hides bursts. The same service sees 33 per second at the peak hour and 1,500 per second when a sale opens. You size for the worst burst you promised to survive, then decide whether to pay for that capacity or absorb the burst another way.</details>

<details><summary>Your service has a 99.9% monthly SLO. A bad release fails every request for 10 minutes. How much budget is gone?</summary>In time terms, 10 of 43.2 minutes, about 23%. In request terms it depends on traffic at that moment: at 3 a.m. it is a few percent, at the peak hour it is about two thirds. Request-based counting is the fairer measure when load varies.</details>

<details><summary>A page calls 20 backends. Each is slow 1% of the time. How often is the page slow?</summary>The page is slow when at least one call is slow: $1 - 0.99^{20} = 18.2\%$. A rare tail on each call becomes a common event for the page. Either tighten each call's tail or reduce the number of calls on the critical path.</details>

<details><summary>The whole seat inventory is 1,000,000 rows at 100 bytes each. What does that tell you about the design?</summary>It is 100 MB, which fits in the memory of one machine many times over. The hard problem is contention on a few rows, not size, so sharding for size is the wrong first move.</details>

<details><summary>Failures come twice a month. Recovery takes 25 minutes each time. Does the service meet 99.9%?</summary>No. Downtime is 50 minutes against a budget of 43.2, so availability is 99.88%. At 10 minutes per recovery it is 20 minutes of downtime and 99.95%. Recovery time buys availability as much as fewer failures do.</details>

## References
