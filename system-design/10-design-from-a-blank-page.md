---
format: 2
course: system-design
order: 10
slug: design-from-a-blank-page
title: A design from a blank page
promise: Run a 45-minute system design from an empty whiteboard, in interview order, on two different prompts, with a number, a drawing and a stated trade-off at every step.
visibility: public
video: false
minutes: 60
objectives:
  - Run the first 40 minutes of a 45-minute design session in order, with a time budget for each phase and one thing to say and draw at each.
  - Choose deep dives from a numbers sheet, and state each decision with what it gives up and the number that would reverse it.
  - Derive request rate, open streams, tokens per minute and cost per day for an LLM gateway from stated assumptions and dated list prices.
  - Design a token limiter that holds an estimate and settles it at the end, and explain what changes for retries, failover, caching and logs when a workload is streamed, priced by the token and not repeatable.
  - Tell a mid-level, a senior and a staff answer apart on one prompt, and say which parts of that rubric are published guidance and which are synthesis.
prerequisites:
  - requirements-workload-slos
  - api-contracts-safe-change
  - data-models-transaction-boundaries
  - caches-queues-backpressure
  - partitioning-replication-consistency
  - reliability-controls
  - observability-incident-clues
  - design-review
sources:
  - { id: HelloDelivery, title: "Hello Interview, System Design Delivery Framework (opened 25 Nov 2026)", url: "https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery", used_for: "phases and time boxes (requirements about 5 minutes, entities 2, API 5, optional data flow 5, high-level design 10 to 15, deep dives about 10); failing to deliver a working system as the common mid-level failure; estimate only what changes the design; deep dives led by seniority" }
  - { id: HelloTicket, title: "Hello Interview, Design Ticketmaster (opened 25 Nov 2026)", url: "https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster", used_for: "the prompt's requirements, entities, API and deep dives; what it puts below the line; its stated bar for mid-level, senior and staff candidates on this prompt" }
  - { id: HelloLevels, title: "Evan King, The System Design Interview: What is Expected at Each Level (Hello Interview blog; opened 25 Nov 2026)", url: "https://www.hellointerview.com/blog/the-system-design-interview-what-is-expected-at-each-level", used_for: "breadth, depth and proactiveness by level, from an author who says he conducted well over a hundred interviews at a large company" }
  - { id: MetaPrep, title: "Meta Careers, Preparing for your software engineering interview at Meta (6 October 2022; opened 25 Nov 2026)", url: "https://www.metacareers.com/blog/preparing-for-your-software-engineering-interview-at-meta/", used_for: "the 45-minute design round with the last five minutes for the candidate's questions; advice to identify a focus, explore trade-offs and drive the discussion" }
  - { id: NALSD, title: "Google SRE Workbook, Chapter 12: Introducing Non-Abstract Large System Design (opened 25 Nov 2026)", url: "https://sre.google/workbook/non-abstract-design/", used_for: "the loop of possible, better, feasible, resilient; iterating a design; assumptions matter more than final values" }
  - { id: AnthropicLimits, title: "Anthropic, Rate limits (Claude API documentation; opened 25 Nov 2026)", url: "https://platform.claude.com/docs/en/api/rate-limits", used_for: "requests, input tokens and output tokens per minute by model and tier; the token bucket; cache-aware input limits; output counted as produced; ramp limits; spend-cap 429 without Retry-After; the limit headers" }
  - { id: AnthropicPricing, title: "Anthropic, Pricing (Claude API documentation; opened 25 Nov 2026)", url: "https://platform.claude.com/docs/en/about-claude/pricing", used_for: "list prices per million tokens for input, output, cache writes and cache hits; the model lineup used in the numbers sheet" }
  - { id: AnthropicErrors, title: "Anthropic, Claude API errors (opened 25 Nov 2026)", url: "https://platform.claude.com/docs/en/api/errors", used_for: "429 and 529 meanings; errors that arrive after a 200 in a stream; the SDK's default retries; x-should-retry and retry-after" }
  - { id: AnthropicStreaming, title: "Anthropic, Streaming messages (opened 25 Nov 2026)", url: "https://platform.claude.com/docs/en/build-with-claude/streaming", used_for: "the event flow; cumulative usage in the final message delta; in-stream error events; recovering from an interrupted stream with a continuation request" }
  - { id: AnthropicCaching, title: "Anthropic, Prompt caching (opened 25 Nov 2026)", url: "https://platform.claude.com/docs/en/build-with-claude/prompt-caching", used_for: "exact-prefix matching; five-minute lifetime refreshed on use; write and read prices; isolation between organizations and workspaces; an entry exists only after the first response starts; minimum cacheable length" }
  - { id: OpenAILimits, title: "OpenAI, Rate limits (API documentation; opened 25 Nov 2026)", url: "https://developers.openai.com/api/docs/guides/rate-limits", used_for: "requests and tokens per minute by tier and model; the limit counted as the larger of max_tokens and an estimate; Retry-After on 429 and 503; slow_down and server_is_overloaded; do not replay a request after output was consumed; retry layers must not multiply" }
  - { id: OpenAIPricing, title: "OpenAI, Pricing (API documentation; opened 25 Nov 2026)", url: "https://developers.openai.com/api/docs/pricing", used_for: "list prices per million tokens for the same tiers, to compare with the Anthropic list" }
  - { id: OpenAIStreaming, title: "OpenAI, Streaming API responses (opened 25 Nov 2026)", url: "https://developers.openai.com/api/docs/guides/streaming-responses", used_for: "server-sent events; the error event in a stream; the moderation difficulty of partial output" }
  - { id: LiteLLMBudgets, title: "LiteLLM documentation, Budgets, Rate Limits (last updated 25 Nov 2026; opened that day)", url: "https://docs.litellm.ai/docs/proxy/users", used_for: "one open-source gateway's per-team, per-key and per-member budgets and limits; budgets enforced against a database and failing open without one" }
  - { id: LiteLLMFallbacks, title: "LiteLLM documentation, Fallbacks (Provider Failover) (last updated 25 Nov 2026; opened that day)", url: "https://docs.litellm.ai/docs/proxy/reliability", used_for: "fallback between model groups called failover; cooldown after repeated failures; mid-stream fallback; reasoning state a fallback target cannot read" }
  - { id: CFCaching, title: "Cloudflare, AI Gateway: Caching (opened 25 Nov 2026)", url: "https://developers.cloudflare.com/ai-gateway/features/caching/", used_for: "exact-match response cache, off by default; the cache key built from provider, endpoint, model, credential and body; custom keys" }
  - { id: InfroCancel, title: "INFRO, Do providers bill cancelled or failed streams? What to forecast (5 November 2026; a gateway vendor's analysis; opened 25 Nov 2026)", url: "https://infro.io/blog/do-providers-bill-cancelled-or-failed-streams-what-to-forecast", used_for: "its finding that the OpenAI and Anthropic pages it read do not state a billing rule for cancelled or errored streams" }
checked: 2026-11-25
---
## In brief

Imagine an architect with a client and one hour. She does not start with the plumbing. She asks what the house is for and what it may cost. She sketches rooms, then a floor plan. She finds the two or three places where this house is hard, the stairs or the roof span, and spends her time there. Last, she asks what happens in a storm. At every step the client can see what she is deciding and why.

A design interview is that hour. Eight lectures gave you the parts: numbers, contracts, transactions, caches and queues, partitions, reliability controls, observability, review. None of them said in what order to use the parts when the whiteboard is empty and a clock is running. This lecture does that twice. First it designs Box Office, the course's running example, in the order a strong candidate works: scope, numbers, API, data and its invariant, one picture, the deep dives where the numbers hurt, failure, and what was left out. Then it takes a prompt that is not ticket sales, an API gateway in front of several language-model providers, through the same procedure, to show what transfers and what an LLM workload breaks. The end is a one-page procedure, a checklist, a rubric for mid-level, senior and staff answers, and practice prompts.

Where the analogy breaks: the architect keeps her plan. In an interview the plan is thrown away and the performance is what is scored. The client may also change the brief on purpose, to see how you react.

## 1. The shape of a session

A design interview has a fixed length, so the first decision is the clock. Meta's candidate page says its design round is 45 minutes and the interviewer usually keeps the last five for your questions [MetaPrep]. That leaves 40. Hello Interview, a preparation site whose authors say they were managers and staff engineers at large companies, suggests about 5 minutes of requirements, 2 of entities, 5 of API, an optional 5 of data flow, 10 to 15 of high-level design and about 10 of deep dives [HelloDelivery]: 32 to 37 minutes without the data flow, 37 to 42 with it. This lecture's budget gives the spare minutes to the deep dives and to a closing pass on failure, where the numbers of Lectures 1 to 8 pay off. It is my adaptation, not a standard, and it has no slack: if introductions run long, cut the failure pass to a sentence per dependency and take two deep dives.

Order matters more than minute marks. Each phase makes the input of the next: scope says which numbers to compute, the numbers say which operations are hard, the API and data model name those operations, the diagram holds them, and the deep dives go where the numbers say the diagram is weak. Google's SRE Workbook describes the same loop for large systems: a design that is possible, then better, then feasible at real scale, then resilient, iterated [NALSD]. Minutes 0 to 25 answer "possible", the deep dives "feasible" and "better", the last pass "resilient".

What is scored? No source gives a full answer. Two published statements agree on the core. Hello Interview says the easiest way to fail is to not deliver a working system, the most common reason mid-level candidates fail, often recorded as "time management" [HelloDelivery]. Meta's page tells candidates to find the focus, because "there's not enough time to discuss every detail", to explore trade-offs, and to drive the discussion [MetaPrep]. Neither counts boxes.

| Minutes | You say | You draw | The interviewer listens for |
|---|---|---|---|
| 0 to 5 | Scope, ranked qualities, assumptions | A list: above the line, below it, five qualities | Priorities; numbers on qualities; questions before assumptions |
| 5 to 8 | The few numbers that change a decision, and the one to measure | A sheet of rates and sizes | Arithmetic tied to decisions; assumed against measured |
| 8 to 10 | The nouns | An entity list | Names; who owns each fact |
| 10 to 15 | Operations, identity, retry safety, errors | Six API lines | Contracts; idempotency; status codes |
| 15 to 25 | The invariant; the store; one request, box by box | Key columns; the first diagram | A correctness rule, and where it is enforced |
| 25 to 37 | "The numbers hurt in three places; I take them in this order" | Cache, waiting room, outbox added to the diagram | Depth, trade-offs, leading |
| 37 to 40 | Slow, dead, wrong; ten times; what I left out | A failure table; a corner list | Resilience; judgment; honest scope |
| 40 to 45 | Your questions | Nothing | Curiosity |

![[diagram: 10-session-timeline | A 45-minute session by phase. The cross marks where candidates usually lose the room.]]

## 2. Minutes 0 to 8: requirements, then the numbers that change a decision

The prompt is "design a ticket-selling service". You do not draw yet. You say aloud what you will build, and ask for corrections.

Above the line go the top three features, because a long list "will hurt you more than it will help you" [HelloDelivery]: browse events and see a seat map, hold seats for a few minutes, and pay for them (Lecture 1, section 1). Below the line, said aloud so nobody pictures a different service, go refunds, resale, organizer tools and recommendations; the buyer's ticket list stays only as one plain read in the API, with no deep dive. Keyword search is a core feature in the Hello Interview version of this prompt [HelloTicket]; here it is below the line, and you say you will bring it back if asked. The same breakdown puts privacy rules, fault tolerance, secure payments, CI/CD and backups below its line [HelloTicket]. Write them in a corner of the board, so that leaving them out is a choice and not an omission (Lecture 8, section 2).

Then the qualities, ranked and quantified (Lecture 1, sections 1 and 5). No seat is sold twice. A confirmed order is never lost. A sale of 15,000 buyers in one minute does not break the service. A hold answers in under a second at p99. Browsing takes 300 ms at p99 and is 99.9% available. The first two are audits, not ratios: one failure is an incident. Then ask the four questions whose answers change the design, and say what you will assume if the answer is "up to you": how big a big sale is (15,000 buyers in a minute), how long a hold lasts (10 minutes), whether seats are assigned (yes), and who takes payment (an outside provider).

Minutes 5 to 8 are the numbers. Hello Interview and Lecture 1 agree: do only the arithmetic that changes a decision. A candidate who computes storage and queries per second and concludes "ok, so it's a lot" has shown arithmetic and nothing else [HelloDelivery]. The script is Lecture 1's worked example in compact form. Every input marked ASSUMPTION is an assumption, not a measurement.

```python
# l10_sheet.py: the Box Office numbers sheet. Every input is Lecture 1's; ASSUMPTION marks the ones that are not measurements.
import gzip, json, random

sessions, req_per_session = 40_000, 25                   # ASSUMPTION
daily = sessions * req_per_session
avg, peak_hour = daily / 86_400, daily * 0.12 / 3600     # ASSUMPTION: 12% of the day falls in the busiest hour
buyers = 15_000
burst = buyers * 6 / 60                                  # ASSUMPTION: 6 requests per buyer in the first minute
print(f"requests: {daily:,}/day, average {avg:.1f}/s, peak hour {peak_hour:.1f}/s, sale burst {burst:,.0f}/s = {burst / peak_hour:.0f}x the peak hour")
print(f"holds: {buyers / 60:,.0f}/s over the minute, {buyers / 30:,.0f}/s in the first 30 s; one primary does 400/s (ASSUMPTION: measure it)")
print(f"inventory: {50 * 20_000 * 100 / 1e6:.0f} MB for 50 events x 20,000 seats x 100 B: it fits in memory, so the problem is contention")

random.seed(7)
statuses = ["free"] * 12_000 + ["held"] * 3_000 + ["sold"] * 5_000
random.shuffle(statuses)
verbose = json.dumps([{"seat_id": i, "status": s, "price_cents": 3000 + (i % 10) * 500} for i, s in enumerate(statuses)]).encode()
compact = "".join({"free": "f", "held": "h", "sold": "s"}[s] for s in statuses).encode()
for name, body in (("one JSON object per seat", verbose), ("one byte per seat", compact)):
    print(f"seat map, {name}: {len(body) / 1e3:,.1f} KB raw, {len(gzip.compress(body)) / 1e3:.1f} KB gzip; "
          f"2 fetches per buyer in the first minute = {buyers * 2 * len(body) * 8 / 60 / 1e6:,.0f} Mbit/s raw")

base, burst_s = 2 * 200, 60                              # 2 servers x 200 requests/s; the burst lasts 60 s
served = sum(min(burst, base if t < 60 else 8 * 200) for t in range(burst_s)) / (burst * burst_s)
print(f"an autoscaler ready 60 s into the burst: {served:.1%} of burst requests met capacity")

month = 30 * daily + buyers * 6 + buyers * 10            # 30 normal days and one sale
print(f"99.9% of {month:,} requests: {month * 0.001:,.0f} may fail; of a 30-day month, {30 * 24 * 60 * 0.001:.1f} minutes")
```

Output:

```text
requests: 1,000,000/day, average 11.6/s, peak hour 33.3/s, sale burst 1,500/s = 45x the peak hour
holds: 250/s over the minute, 500/s in the first 30 s; one primary does 400/s (ASSUMPTION: measure it)
inventory: 100 MB for 50 events x 20,000 seats x 100 B: it fits in memory, so the problem is contention
seat map, one JSON object per seat: 1,168.9 KB raw, 56.9 KB gzip; 2 fetches per buyer in the first minute = 4,676 Mbit/s raw
seat map, one byte per seat: 20.0 KB raw, 4.5 KB gzip; 2 fetches per buyer in the first minute = 80 Mbit/s raw
an autoscaler ready 60 s into the burst: 26.7% of burst requests met capacity
99.9% of 30,240,000 requests: 30,240 may fail; of a 30-day month, 43.2 minutes
```

Read the output as a list of decisions. The burst is 45 times the peak hour, so you do not size for the average, and an autoscaler ready after a minute meets 26.7% of it (Lecture 1, section 10). The inventory is 100 MB, so it fits in one machine's memory and the hard part is contention on a few rows (Lecture 1, section 3). The seat map is 1.17 MB as one JSON object per seat and 20 KB as one byte per seat, 4.7 Gbit/s against 80 Mbit/s for the burst: a payload design removes the bandwidth problem, and since every buyer gets the same bytes, a cache removes the rest. 99.9% leaves 43.2 minutes, which rules out a failover that needs a person for half an hour (Lecture 1, section 9).

One number is missing, and you say so. The sale sends 500 holds per second in its first 30 seconds; this lecture, like Lectures 4, 6 and 8, assumes one primary completes 400. "My design depends on one number I do not have. I will assume 400, and I would load test it first" (Lecture 8, section 5).

## 3. Minutes 8 to 17: entities, API, data model, and the invariant

**Entities** take two minutes: Event, Seat, Order, Payment, and the Buyer, who arrives inside the token. A hold is not an entity but the set of seat rows that share one `hold_id` and one expiry, so a hold and a seat's state change in one atomic update (Lecture 3, section 2).

**The API** takes five. Write six lines, not the nine of Lecture 2's table, and say four things about them (Lecture 2, section 1):

```text
GET  /v1/events?page_token=             one page of events, cursor not offset
GET  /v1/events/{id}/seats              compact seat map, ETag
GET  /v1/events/{id}/seat-updates       server-sent events; the GET above is the truth
PUT  /v1/holds/{hold_id}                event_id, seat_ids -> 201 or 200 with expires_at; 409, 422, 429
POST /v1/payments                       Idempotency-Key, hold_id, payment_token -> 201 or 202; 409, 422
GET  /v1/orders?page_token=             my tickets
```

The four things. Identity comes from the token, never the body, so nobody holds seats for someone else. The hold is a `PUT` with a client-chosen ID, so a retry cannot create a second hold (Lecture 2, section 3). The payment is a `POST` with a key, because paying is an action, and a crash between the processor and your database needs a recovery path (Lecture 2, sections 4 and 5). A per-client overrun returns 429 with `Retry-After` and a service-wide overload 503, because the first tells the caller to slow down and the second says the service is the problem (Lecture 2, section 7). Hello Interview defaults to REST unless there is a reason not to [HelloDelivery], and Box Office has none.

**The data model** is drawn at the moment the first request reaches a database: four tables, with only the columns that matter. Seats are keyed by `(event_id, seat_id)` and carry `status`, `holder_id`, `hold_id`, `hold_expires_at` and `version`. Orders and payments point at holds and orders by ID. One relational database, one primary and two replicas, because the data fits on one machine and the problem is a few contended rows. The public breakdown agrees that "anything from MySQL to DynamoDB would be fine choices (just needs ACID properties)" [HelloTicket]. Lecture 3, section 2, compares stores by access pattern.

Then say the **invariant** aloud, before the picture: *a seat has at most one holder at a time, and a sold seat is never held again.* It is the rule your design exists to protect. Say where it is enforced: in one statement, so the check and the write cannot be separated (Lecture 3, section 5), with an expired hold counted as free inside that statement, so no background job is needed for correctness (section 6).

```sql
-- Adapted from Lecture 3, section 6 (run there on PostgreSQL 16.2 with a parameter for the hold length). One statement; the row count is the answer.
UPDATE seats SET status = 'held', holder_id = :buyer, hold_id = :hold, hold_expires_at = now() + interval '10 minutes', version = version + 1
WHERE event_id = :event AND seat_id = :seat
  AND (status = 'free' OR (status = 'held' AND hold_expires_at <= now()));   -- 1 row: the seat is yours; 0 rows: 409
```

A second invariant, "a confirmed order is never lost", rests on a majority commit (Lecture 5, section 7) and a reconciliation job for the window between the card charge and the confirm (Lecture 3, section 11). Say it in a sentence and move on.

## 4. Minutes 17 to 25: the whole diagram, and one request through it

Draw the diagram in three passes. The first is the smallest design that meets the API: buyers, an API gateway, a hold service, a pay service and a read service, one primary with two replicas, and the payment provider dashed because it is someone else's. Build it one API line at a time, and when you want a cache or a queue, "note these areas with a simple verbal callout and written note, and then move on" [HelloDelivery]. The second pass, in the deep dives, adds the edge cache, the seat-map cache and the waiting room. The third adds the outbox and its consumers. The diagram below is the finished picture, which the course lacked before this lecture.

![[diagram: 10-box-office-system | Box Office on one page. The edge cache, waiting room and outbox answer the deep dives and are drawn last.]]

Then walk one request through it, because an interviewer cannot check a diagram but can check a story. Take `PUT /v1/holds/h-7`. State what changes at each box and what it does when something goes wrong.

![[diagram: 10-hold-request | One hold request, box by box. The three failure answers sit under the timeline.]]

The edge passes it on, since a write is never cached. The gateway authenticates, applies the per-client limit, and sets an absolute 800 ms deadline that every later hop shortens (Lecture 6, section 2). The hold service checks the admission token and runs the one statement. The primary commits on a majority and writes an outbox row in the same transaction, so the seat-update event survives a crash after the commit (Lecture 3, section 12, names the problem; Lecture 9, section 5, teaches the outbox). The answer is 201 with `expires_at` from the server's clock, never the browser's. The deadline arithmetic is small enough to run.

```python
# l10_hold_budget.py: the deadline arithmetic of one hold request (Lecture 6, section 2), in milliseconds.
deadline, gateway, service, db_timeout, margin = 800, 120, 20, 180, 50   # 800 and 120: Lecture 6; 180: the p99.9 of Lecture 2; 20 and 50: ASSUMPTIONS
t, attempts = gateway + service, 0
while deadline - t >= db_timeout + margin:               # another attempt fits only if its timeout plus the margin fits
    attempts += 1
    print(f"attempt {attempts}: starts at {t} ms with {deadline - t} ms left; worst case it ends at {t + db_timeout} ms")
    t += db_timeout
print(f"{attempts} attempts fit; the policy allows 2 (one retry), which ends by {gateway + service + 2 * db_timeout} ms in the worst case, {deadline - gateway - service - 2 * db_timeout} ms before the deadline")
print(f"false timeouts at the p99.9 setting, 500 holds/s: {500 * 0.001:.1f} per second; each retry reuses the same hold_id, so it is harmless")
```

Output:

```text
attempt 1: starts at 140 ms with 660 ms left; worst case it ends at 320 ms
attempt 2: starts at 320 ms with 480 ms left; worst case it ends at 500 ms
attempt 3: starts at 500 ms with 300 ms left; worst case it ends at 680 ms
3 attempts fit; the policy allows 2 (one retry), which ends by 500 ms in the worst case, 300 ms before the deadline
false timeouts at the p99.9 setting, 500 holds/s: 0.5 per second; each retry reuses the same hold_id, so it is harmless
```

One retry fits, and it is safe because a `PUT` with a client ID is idempotent by construction (Lecture 2, section 3). Lecture 6, section 3, allows 3 attempts and retries under 10% of requests; here I allow one retry, leaving 300 ms of the deadline unused. The three answers under the timeline are the ones a listener hopes to hear: no row means 409 and the buyer picks another seat, a timeout means one retry with the same ID, and an over-limit client gets 429 with `Retry-After`.

## 5. Minutes 25 to 37: deep dives, chosen by where the numbers hurt

Pick the dives from the sheet, and say so: "The numbers hurt in three places: the sale is 45 times the peak hour and its holds exceed one primary, reads are bandwidth-heavy, and the seat map goes stale in seconds. I will take them in that order; tell me if you want another." Hello Interview says that in a mid-level interview the interviewer may drive most of the deep dives [HelloTicket], while senior candidates "should be able to identify these places themselves and lead the discussion" [HelloDelivery]. Give each dive about four minutes, and finish it with its decision, what it gave up and what would reverse it.

**Contention and holds.** Two buyers read a seat as free and both write. Do not hold a database lock while a person decides: the public breakdown rates long-running locks the bad solution [HelloTicket]. A status with an expiry plus a cron job works, but the seat stays unavailable until the job runs. Put status and expiry in the row and treat an expired hold as free inside the one statement of section 3. The breakdown rates that and a Redis lock with a time limit as great, and notes that with the lock the database still prevents double booking [HelloTicket]. The course picks the statement because it is one system fewer, and because a lock that expires under a paused holder needs a fencing check at the database anyway (Lecture 8, section 12).

**The burst.** The sale sends 500 holds per second against 400. The comparison is the model of Lecture 8, section 3, in closed form.

```python
# l10_burst.py: the three answers to the sale burst, in closed form (the model of Lecture 8, section 3).
buyers, secs, mu = 15_000, 30, 400                       # one hold per buyer in 30 s; one primary completes 400 holds/s
demand = buyers / secs
excess = demand - mu
qlimit = 1_600
fill = qlimit / excess
rejected = (secs - fill) * excess
print(f"demand {demand:.0f}/s against {mu}/s: the backlog grows by {excess:.0f}/s")
print(f"A bounded queue of {qlimit}: full after {fill:.0f} s, then {rejected:,.0f} rejected ({rejected / buyers:.1%}); accepted buyers wait at most {qlimit / mu:.0f} s")
backlog = excess * secs
print(f"B waiting room: {backlog:,.0f} waiting at second {secs}; last buyer waits {backlog / mu:.1f} s, median {excess * secs / 2 / mu:.2f} s; clears in {buyers / mu:.1f} s")
print(f"C four sections: no waiting while the hottest section has at most {mu / demand:.0%} of demand; at 85% it rejects {(0.85 * demand - mu) * secs:,.0f}")
print(f"a 5 s wait target allows {5 * mu:,} waiting buyers in the room; the revisit trigger is a primary that does more than {mu}/s")
```

Output:

```text
demand 500/s against 400/s: the backlog grows by 100/s
A bounded queue of 1600: full after 16 s, then 1,400 rejected (9.3%); accepted buyers wait at most 4 s
B waiting room: 3,000 waiting at second 30; last buyer waits 7.5 s, median 3.75 s; clears in 37.5 s
C four sections: no waiting while the hottest section has at most 80% of demand; at 85% it rejects 750
a 5 s wait target allows 2,000 waiting buyers in the room; the revisit trigger is a primary that does more than 400/s
```

Choose B, and say it with its number inside: "a waiting room, given 400 holds per second per primary". Say what it gives up: a component with failure modes of its own, such as lost places, stale admission tokens and one person with many tabs (Lecture 8, section 8). Say that 7.5 seconds is a product number to put to the product owner. Say what reverses the choice: a load test showing 800 holds per second means no room (Lecture 8, section 5).

**Reads, the live map and search.** The seat map is the same bytes for every buyer, so an edge cache with `Cache-Control: public, max-age=2, stale-while-revalidate=5` lets each location ask the origin about once every two seconds (Lecture 4, section 8). It may serve what the buyer sees, never what decides a hold. The map goes stale quickly, so push seat changes by server-sent events and keep the `GET` as the truth, so the next read repairs a missed event (Lecture 2, section 10). If the interviewer brings search back, it is a derived copy of the database fed from its change log, never the source of truth (Lecture 3, section 2; the how is Lecture 9, sections 7 to 10).

## 6. Minutes 37 to 40: failure, growth, and what you left out

Take each dependency through **slow, dead and wrong** (Lecture 8, section 6). A slow payment provider meets a deadline and a bulkhead, so browsing continues. A dead one opens a breaker, and the hold stays until it expires. A wrong one, a duplicated charge, meets the idempotency key and a reconciliation job (Lecture 6, sections 5 and 6; Lecture 3, section 11). A dead primary leaves two replicas that can elect a leader, with hold requests failing until they do: say you would time that in a drill. A lost cache sends 1,200 reads per second at a backend that survives 300, so it must shed (Lecture 4, section 7). Say what pages a person: the burn rate of the availability budget, then a trace to the slow span and its log line (Lecture 7, sections 6 to 11).

Then the two evolution questions every interviewer has in a pocket: ten times the traffic, and a second region. Both can be run.

```python
# l10_growth.py: the evolution questions. "10x" reruns the burst model; "two regions" prices the commit and the loss window.
mu, secs = 400, 30
for mult in (1, 3, 10):
    buyers = 15_000 * mult
    demand = buyers / secs
    wait = max(0, demand - mu) * secs / mu
    print(f"{mult:>2}x: {buyers:>7,} buyers, {demand:>5,.0f} holds/s; waiting room: last buyer waits {wait:5.1f} s; primaries for no wait at an even split: {-(-demand // mu):.0f}")

rtt, path, slo = 150, 120 + 20 + 180, 1_000              # rtt: Dean's 2009 round trip, California to the Netherlands (Lecture 1); path: the hold sketch's worst case
print(f"synchronous second region: a hold takes up to {path + rtt} ms instead of {path} ms, against an SLO of {slo} ms")
for lag in (0.2, 1, 5):
    print(f"asynchronous second region, copy lag {lag} s: up to {mu * lag:,.0f} acknowledged holds lost if the region is lost")
```

Output:

```text
 1x:  15,000 buyers,   500 holds/s; waiting room: last buyer waits   7.5 s; primaries for no wait at an even split: 2
 3x:  45,000 buyers, 1,500 holds/s; waiting room: last buyer waits  82.5 s; primaries for no wait at an even split: 4
10x: 150,000 buyers, 5,000 holds/s; waiting room: last buyer waits 345.0 s; primaries for no wait at an even split: 13
synchronous second region: a hold takes up to 470 ms instead of 320 ms, against an SLO of 1000 ms
asynchronous second region, copy lag 0.2 s: up to 80 acknowledged holds lost if the region is lost
asynchronous second region, copy lag 1 s: up to 400 acknowledged holds lost if the region is lost
asynchronous second region, copy lag 5 s: up to 2,000 acknowledged holds lost if the region is lost
```

Ten times the buyers do not need ten times the cleverness. They change the product: the last buyer in the room waits almost six minutes, so the sale is rescheduled, or buyers are admitted in rounds, or events are split into sections on separate primaries (Lecture 5, section 4). Say that. A hot event is resharded by event and block, at the price of operations that now span partitions (Lecture 5, section 4 and its worked example). For a second region, state the choice and its price. A synchronous commit adds one round trip, about 150 ms on Lecture 1's 2009 figure, which fits inside the one-second SLO; an asynchronous copy keeps holds fast and loses up to 400 per second of lag. Route every hold for an event to one home region, so the same seat is never written in two places, and start active-passive (Lecture 6, section 11). Re-measure the round trip for your regions.

Last, say what you left out, in one breath: privacy and retention, backups and a restore drill, deploy and rollback with a canary, and the people cost of the room (Lecture 8, section 2). "I left them out; I would not ship without them."

## 7. How candidates lose the room

Rooms are lost by a few habits, and each has a repair that costs a sentence.

| What it sounds like | Why it loses | The repair |
|---|---|---|
| "I'll use Kafka, a load balancer and Redis" at minute one | No scope, so no box can be judged | Features, qualities and assumptions first |
| "So it's 10,000 requests per second. Okay." | Arithmetic that decides nothing [HelloDelivery] | Name the decision each number moves, or skip it |
| A diagram with no stated rule | Nobody can check it is correct | State the invariant first; point to where it is enforced |
| "I'll use X" with no price | A choice with no trade-off is a preference | "I give up A for B; revisit if C" (Lecture 8, section 10) |
| Silence while the interviewer waits | More initiative is expected at higher levels [HelloLevels] | Announce the plan and the time; check in at each phase |
| Caches and queues in the first sketch | "Layering on complexity too early" leaves no working design [HelloDelivery] | Call it out, write a note, move on |
| Folding at the first "why not X?" | Strong answers use the numbers (Lecture 8, section 12) | Agree it is a number, show the trade, write it down |

Driving is a habit, not a mood. At each phase boundary say where you are, what is decided and what comes next: "So far: three features, five qualities, one number to measure. Next the API." It costs five seconds and lets the interviewer redirect you cheaply.

## 8. A second prompt: an LLM API gateway, scope and numbers

Now the same procedure on a different prompt: "Design one endpoint in front of several model providers, for many internal teams." Start at minute zero again.

**Scope.** Above the line, three things: a team sends a chat request, streamed or not, through an OpenAI-style API; the platform team authenticates teams, sets limits and budgets, and sees usage and cost; the gateway routes between providers and survives one being slow or down. Below the line: prompt management, evals, fine-tuning, content filtering, a console, a semantic cache and agent tool execution. Qualities, ranked: usage is billed to the right team exactly once; a team cannot overspend its budget by more than a stated margin; the gateway adds little to time to first token (I assume 25 ms at p99); one provider's outage does not stop the service; a team's prompts never reach another team or a log by accident. Ask how many requests, whether streaming is required, and how sensitive the prompts are.

**Numbers.** The sheet is mine; every input marked ASSUMPTION is an assumption. Prices are Anthropic's list prices on 25 November 2026 [AnthropicPricing]. OpenAI's small and mid models (gpt-6-luna, gpt-6.2-sol) had the same input and output prices that day, and its large model (gpt-6.2-astra, \$8 and \$40) matched Claude Fable 5.2, not the large tier used here [OpenAIPricing]. Limits are Anthropic's Scale tier [AnthropicLimits]. Three request classes stand for a mix: streamed chat on a mid-size model with a 2,000-token stable prefix, non-streamed extraction on a small model, and rare long-document analysis on a large one. Cache reads do not count toward the input limit [AnthropicLimits], so the sheet counts only uncached input. Open requests follow Little's law (Lecture 1, section 7).

```python
# l10_gw_sheet.py: numbers sheet for the LLM gateway. ASSUMPTION = mine. Prices and limits: list values read on 25 Nov 2026.
import math

PRICE = {  # USD per million tokens: input, output, 5-minute cache write, cache hit (Anthropic pricing page)
    "small": (0.10, 0.50, 0.125, 0.01),   # Claude Haiku 5.5, prompts up to 100,000 tokens
    "mid":   (2.00, 10.00, 2.50, 0.10),   # Claude Sonnet 5.5
    "large": (4.00, 20.00, 5.00, 0.20),   # Claude Opus 5.5
}
LIMIT = {"small": (10e6, 2e6), "mid": (10e6, 2e6), "large": (10e6, 2e6)}   # input and output tokens per minute, Scale tier
# class: (share of requests, model, input tokens, of which stable prefix, output tokens, seconds to first token, seconds per output token)
MIX = {"chat":    (0.55, "mid",   3_000, 2_000,   350, 0.8,  0.025),         # streamed
       "extract": (0.44, "small", 1_200,     0,    60, 0.5,  0.0083),        # not streamed
       "longdoc": (0.01, "large", 80_000,    0, 1_500, 4.0,  0.030)}         # streamed
HIT = 0.90                                # ASSUMPTION: share of prefix tokens read from the provider's prompt cache
PER_DAY = 4_000_000                       # ASSUMPTION: requests per day
PEAK = PER_DAY * 0.12 / 3600              # requests/s in the busiest hour (Lecture 1's 12% share)

def cost(cls, hit=HIT):
    share, model, tin, prefix, tout, *_ = MIX[cls]
    pin, pout, pwrite, phit = PRICE[model]
    return ((tin - prefix) * pin + prefix * (hit * phit + (1 - hit) * pwrite) + tout * pout) / 1e6

def sheet(rate=PEAK, hit=HIT):
    rows, streams, daily = {}, 0, 0
    for cls, (share, model, tin, prefix, tout, ttft, tpot) in MIX.items():
        rps = rate * share
        itpm = rps * 60 * ((tin - prefix) + prefix * (1 - hit))     # uncached input tokens per minute (cache reads do not count)
        otpm = rps * 60 * tout
        busy = rps * (ttft + tout * tpot)                            # Little's law: open requests = rate x time each is open
        rows[cls] = (rps, itpm / LIMIT[model][0], otpm / LIMIT[model][1], busy)
        streams += busy
        daily += PER_DAY * (rate / PEAK) * share * cost(cls, hit)
    return rows, streams, daily


rows, streams, daily = sheet()
print(f"{PER_DAY:,} requests/day -> {PEAK:.1f}/s in the busiest hour; the table is that hour")
print(f"{'class':8} {'req/s':>6} {'ITPM used':>10} {'OTPM used':>10} {'open':>6} {'$/request':>10} {'$/day':>8}")
for cls, (rps, i, o, busy) in rows.items():
    print(f"{cls:8} {rps:6.1f} {i:10.0%} {o:10.0%} {busy:6.0f} {cost(cls):10.5f} {PER_DAY * MIX[cls][0] * cost(cls):8,.0f}")
print(f"open requests {streams:,.0f} (a 50 ms service at the same rate holds {PEAK * 0.05:.1f}); cost {daily:,.0f} USD/day")
rows2, streams2, _ = sheet(rate=2 * PEAK)
over = [f"{c} {kind} {v:.0%}" for c, (_, i, o, _) in rows2.items() for kind, v in (("ITPM", i), ("OTPM", o)) if v > 1]
print(f"at 2x the peak: {streams2:,.0f} open; over their per-minute limit: {', '.join(over)}")
longdoc_share = MIX["longdoc"][0] * cost("longdoc") / sum(MIX[c][0] * cost(c) for c in MIX)
print(f"longdoc is {MIX['longdoc'][0]:.0%} of requests and {longdoc_share:.0%} of spend")
```

Output:

```text
4,000,000 requests/day -> 133.3/s in the busiest hour; the table is that hour
class     req/s  ITPM used  OTPM used   open  $/request    $/day
chat       73.3        53%        77%    700    0.00618   13,596
extract    58.7        42%        11%     59    0.00015      264
longdoc     1.3        64%         6%     65    0.35000   14,000
open requests 824 (a 50 ms service at the same rate holds 6.7); cost 27,860 USD/day
at 2x the peak: 1,648 open; over their per-minute limit: chat ITPM 106%, chat OTPM 154%, longdoc ITPM 128%
longdoc is 1% of requests and 50% of spend
```

Read it as decisions again. At the peak hour no limit is broken, but chat uses 77% of its output limit, so that limit binds first. At twice the peak three limits are over, and one Scale-tier key cannot carry it: unless the provider grants a custom tier, the first argument for several providers is capacity, before resilience. The service holds 824 requests open where a 50 ms service holds 7. One request in a hundred is half the spend. The next section names what these change.

## 9. Five places where an LLM workload breaks the first design's habits

The method carried over unchanged: scope, numbers, API, data, picture, deep dives. What did not carry over is five habits of Box Office that quietly assumed a short, cheap, repeatable request.

**Requests are long.** A Box Office hold call takes at most 180 ms at p99.9; a chat answer lasts about nine and a half seconds and the sheet's document class 49. Open connections equal rate times duration (Lecture 1, section 7), so 133 requests per second hold 824 connections where a 50 ms service holds 7. Proxy idle timeouts must outlast the stream, a deploy must drain streams for as long as the longest one, and timeouts split in three: to the first token, between tokens, and for the whole request (Lecture 6, section 2).

**Cost varies by orders of magnitude.** Box Office requests cost about the same. The block below prices a short request on Claude Haiku 5.5 against a long one on Claude Fable 5.2, the newest models at the two ends of the price page, and a runaway loop. Older Fable models, fast mode and batch prices stretch the spread further.

```python
# l10_gw_cost.py: continues the sheet. Why a gateway limits tokens and dollars, not requests.
cheap = (200 * 0.10 + 20 * 0.50) / 1e6                  # 200 tokens in, 20 out, Claude Haiku 5.5
dear = (200_000 * 8.00 + 8_000 * 40.00) / 1e6           # 200,000 in, 8,000 out, Claude Fable 5.2 ($8 and $40 per million)
print(f"Claude Haiku 5.5 short request and Claude Fable 5.2 long request: {cheap:.5f} and {dear:.2f} USD, a ratio of {dear / cheap:,.0f}")
for team, cls in (("team X", "extract"), ("team Y", "longdoc")):
    print(f"{team}, 10 requests/s of '{cls}': {10 * 86_400 * cost(cls):>9,.0f} USD/day, {10 * 3600 * cost(cls):>7,.0f} USD in the first hour of a runaway loop")
ratio = (80_000 + 1_500) / (1_200 + 60)
print(f"a limit of 600 requests per minute treats the two teams alike; counted in tokens they differ {ratio:.0f} to 1")
```

Output:

```text
Claude Haiku 5.5 short request and Claude Fable 5.2 long request: 0.00003 and 1.92 USD, a ratio of 64,000
team X, 10 requests/s of 'extract':       130 USD/day,       5 USD in the first hour of a runaway loop
team Y, 10 requests/s of 'longdoc':   302,400 USD/day,  12,600 USD in the first hour of a runaway loop
a limit of 600 requests per minute treats the two teams alike; counted in tokens they differ 65 to 1
```

The ratio is 64,000, not 1,000. So the limits count tokens, the budgets count dollars, and a hard cap must exist before the first runaway loop, not after.

**Limits are in tokens, and each provider counts differently.** Anthropic limits requests, input tokens and output tokens per minute with a token bucket, counts only uncached input, and counts output as it is produced: `max_tokens` "does not factor into OTPM rate limit calculations" [AnthropicLimits]. OpenAI limits requests and tokens per minute and says the limit is the larger of `max_tokens` and an estimate from the request's characters [OpenAILimits]. One reserves the ceiling and the other does not, so the gateway keeps its own books per provider and per team.

**Generation is not repeatable.** A retried card charge returns the same result. A retried generation runs again, costs again, and may answer differently. In the provider pages I opened (the rate-limit, pricing, errors, streaming and caching pages of both, listed in the sources) I found no idempotency key for a generation request. The gateway therefore needs its own (Lecture 2, section 4).

**Provider trouble is ordinary.** Anthropic returns 529 when the API is overloaded and 429 for a rate limit, a ramp limit or a spend cap, and an error can arrive after the 200 inside a stream [AnthropicErrors]. OpenAI separates 429 `slow_down` from 503 `server_is_overloaded` and may send `Retry-After` on both [OpenAILimits]. Both SDKs retry by default, so a retrying gateway multiplies attempts (Lecture 6, section 3).

## 10. The gateway's shape: API, data, architecture, one request

**API.** One endpoint does the work: `POST /v1/chat/completions` with `model`, `messages`, `max_tokens` and `stream`, the team's key in `Authorization`, and an optional `Idempotency-Key` honored for calls that are not streamed. The answer is JSON, or a server-sent event stream that ends with the provider's usage block. Errors follow Lecture 2, section 7: 401 for a bad key, 403 for a model the team may not use, 429 with `Retry-After` for a per-team rate or concurrency limit, 503 with `Retry-After` for provider trouble. A spent budget is also 429, with its own error code and no `Retry-After`, since retrying cannot help until the reset; Anthropic's spend-cap 429 works the same way [AnthropicLimits]. Identity comes from the key, never from a `team` field in the body.

**Data.** Teams and their policy: allowed models, tokens per minute, open-stream cap, monthly budget. Keys, stored hashed and mapped to a team. Counters in a shared in-memory store: bucket levels, open streams, spend so far. A usage ledger with one row per request: request ID as primary key, team, model, provider, input, output and cached tokens, dollars, status. Counters are fast and may be lost, so they can be rebuilt from the ledger, which is the record.

![[diagram: 10-gateway-system | The gateway: authenticate, limit, cache, route, meter, with shared counters, a ledger and a log store.]]

**One request.** Authenticate the key to a team. Reserve tokens in the limiter, or answer 429. Look in the cache if the request is eligible. Choose a provider whose breaker is closed and send with a deadline. Stream tokens through, counting them. At the end settle the reservation against the provider's usage block and write one usage event. If the client leaves, cancel upstream and charge what was seen. The added latency is a budget like any other: I assume 2 ms to find the key, 2 ms for the limiter's round trip, 1 ms for the cache and 1 ms to route, against a provider time to first token of 0.5 to 4 seconds in the sheet. Counters follow Lecture 4, section 12: a shared counter is exact and costs a round trip, local limits divide the rate. What happens inside a model server is Inference and Serving, lectures 3 and 7; own servers get admission by estimated wait (Lecture 4, section 11).

## 11. Deep dive: limit and bill by tokens

The limiter has a problem Box Office never had: a request's cost is unknown when it arrives. Input tokens can be counted; output tokens cannot, because the model has not written them. Charging afterwards lets a burst through, and charging the worst case at the door wastes the limit. The simulation compares five rules on one team: 600,000 tokens per minute, a bucket holding ten seconds of allowance, 5 requests per second offered, 3,000 input tokens, lognormal output lengths with mean 350 tokens, and `max_tokens` set to 16,384. It is my model, with fixed seeds.

```python
# l10_gw_limiter.py: five ways to charge one team's tokens-per-minute bucket. My simulation, fixed seeds.
import heapq, math, random

TEAM_LIMIT, CAP = 600_000, 100_000       # ASSUMPTIONS: tokens per minute for one team; the bucket holds 10 s of allowance
RATE, SECS = 5.0, 600                   # ASSUMPTION: the team offers 5 requests/s for 10 minutes
TIN, MAXTOK, MEAN_OUT = 3_000, 16_384, 350

def requests(seed):
    rng, t, out = random.Random(seed), 0.0, []
    mu = math.log(MEAN_OUT) - 0.9 ** 2 / 2          # ASSUMPTION: lognormal output lengths, mean 350, capped at max_tokens
    while True:
        t += rng.expovariate(RATE)
        if t >= SECS: return out
        n = min(MAXTOK, int(rng.lognormvariate(mu, 0.9)) + 1)
        out.append((t, n, 0.8 + n * 0.025))         # arrival, output tokens, seconds the request stays open

def run(est, mode):
    """Hold TIN + est tokens at admission. mode: 'none' never settles, 'settle' refunds or debits the difference, 'post' charges after."""
    level, last, pending, used, ok, no = CAP, 0.0, [], [0.0] * 12, 0, 0
    def settle(upto):
        nonlocal level
        while pending and pending[0][0] <= upto:
            te, hold, actual = heapq.heappop(pending)
            refill(te)
            if mode == "settle": level = min(CAP, level + hold - actual)
            if mode == "post": level -= actual
            used[int(te // 60)] += actual
    def refill(t):
        nonlocal level, last
        level, last = min(CAP, level + (t - last) * TEAM_LIMIT / 60), t
    for t, n, dur in requests(1):
        settle(t); refill(t)
        hold = 0 if mode == "post" else TIN + est
        if level >= max(hold, 1):
            level -= hold; ok += 1; heapq.heappush(pending, (t + dur, hold, TIN + n))
        else:
            no += 1
    settle(SECS + 120)
    return ok / SECS, no / (ok + no), sum(used[1:10]) / 9 / TEAM_LIMIT, max(used[1:10]) / TEAM_LIMIT

history = sorted(n for _, n, _ in requests(2))      # the team's own recent output lengths
p90 = history[int(0.9 * len(history))]
print(f"offered {RATE * (TIN + MEAN_OUT) * 60:,.0f} tokens/min against a limit of {TEAM_LIMIT:,}; p90 of recent outputs {p90} tokens")
print(f"{'strategy':44} {'admitted/s':>10} {'refused':>8} {'avg use':>8} {'worst min':>10}")
cases = [("1 hold max_tokens, never settle", MAXTOK, "none"),
         ("2 hold max_tokens, settle at the end", MAXTOK, "settle"),
         ("2b the same with max_tokens set to 65,536", 65_536, "settle"),
         ("3 charge the actual tokens afterwards", 0, "post"),
         ("4 hold the p90 estimate, settle at the end", p90, "settle")]
for name, est, mode in cases:
    adm, ref, avg, worst = run(est, mode)
    print(f"{name:44} {adm:10.2f} {ref:8.0%} {avg:8.0%} {worst:10.0%}")
```

Output:

```text
offered 1,005,000 tokens/min against a limit of 600,000; p90 of recent outputs 712 tokens
strategy                                     admitted/s  refused  avg use  worst min
1 hold max_tokens, never settle                    0.52      90%      17%        20%
2 hold max_tokens, settle at the end               2.65      48%      92%       107%
2b the same with max_tokens set to 65,536          0.55      89%      19%        21%
3 charge the actual tokens afterwards              3.05      41%     101%       112%
4 hold the p90 estimate, settle at the end         3.03      41%     100%       107%
```

![[diagram: 10-token-limiter | Average use of the limit under five charging rules; the dot is the busiest minute.]]

Read it in order. Rule 1 holds 19,384 tokens per request and keeps them: 90% of requests are refused and 17% of the allowance is used. Rule 2 returns the unused part when the request finishes, and use jumps to 92%. Settling at the end is the change that matters. Rule 2b shows a caller with a huge `max_tokens`: even with settling, each hold takes 68,536 of the bucket's 100,000 tokens, so after one admission the next request waits for refill or a refund, and use falls to 19%. Rule 3 admits whenever the bucket is positive, reaches 101%, and has the worst busiest minute, 112%, because many requests are in flight when it finally charges. Rule 4 holds the team's own recent p90 and settles both ways, a refund if the answer was shorter and a debit if longer: 100%, with a busiest minute of 107%. A bucket holding ten seconds of allowance can exceed a minute's limit by about that much, the price of a burst allowance (Lecture 4, section 12).

Three more decisions go on the board. A cap on open streams per team, because open streams are rate times duration. A dollar budget, a third counter reserved at admission from the same estimate. And what happens when the counter store fails: LiteLLM's documentation says its budgets are enforced against a database, and that its global budget "fails open" when none is connected, so requests continue past the limit [LiteLLMBudgets]. Decide in advance. I would fail closed for a hard spend cap and open for a soft rate limit, and test the failure of the control itself (Lecture 6, section 9).

## 12. Deep dive: streams, retries, and providers

**Latency and deadlines.** The two latency indicators are time to first token and time per output token (Inference and Serving, lecture 7, lists what a server exports for each). The gateway needs three deadlines: to the first token, between tokens, and for the whole request. When the client leaves, the gateway cancels upstream, because tokens nobody reads cost money (Lecture 6, section 2).

![[diagram: 10-stream-failover | One streamed request: failover is safe before the first token and not after.]]

**What may be retried.** Before the first byte reaches the client nothing has been seen, so the gateway can try another provider and the client sees only a slower start. After it, a failure cannot be hidden. Both providers can send an error inside a stream that began with a 200: Anthropic's SDK does not retry it [AnthropicErrors], and OpenAI says not to replay a request after output was consumed [OpenAILimits]. A resume, sending the partial text with an instruction to continue [AnthropicStreaming], is a new request with a new cost and possibly different words: a product decision.

**Retries without double billing.** An attempt may be refused before generating (free), lose its reply between provider and gateway, lose it between gateway and client, or run slow enough that the client retries while it still runs. The probabilities are mine.

```python
# l10_gw_retry.py: continues the sheet. What a retry costs when a generation cannot be un-run. My simulation; fixed seed.
import random

rng = random.Random(5)
N, UNIT = 10_000, cost("chat")             # requests, not streamed; USD per generation of the 'chat' class
P_REFUSED, P_LOST_UP, P_LOST_DOWN, P_SLOW = 0.02, 0.015, 0.015, 0.02    # ASSUMPTIONS, per attempt (see the text)

def serve(keyed):
    generations = delivered = 0
    for _ in range(N):
        stored = False                                    # the gateway holds a finished answer under this key
        for attempt in range(3):                          # the client tries at most 3 times
            if stored:
                delivered += 1; break                     # replayed from the key store: no new generation
            r = rng.random()
            if r < P_REFUSED:
                continue                                  # refused before generating: free, try again
            generations += 1                              # from here on a generation ran and is billed
            if r < P_REFUSED + P_LOST_UP:
                continue                                  # the reply died between provider and gateway: nothing to replay
            if r < P_REFUSED + P_LOST_UP + P_LOST_DOWN:
                stored = keyed; continue                  # the gateway has the answer; the client does not
            if r < P_REFUSED + P_LOST_UP + P_LOST_DOWN + P_SLOW:
                if keyed: delivered += 1; break           # the retry joins the generation still running
                continue                                  # unkeyed: the retry starts a second generation
            delivered += 1; break
    return delivered, generations

for name, keyed in (("no key", False), ("key, stored answers, joined retries", True)):
    delivered, generations = serve(keyed)
    wasted = generations - delivered
    print(f"{name:36} delivered {delivered:,}; generations {generations:,}; wasted {wasted:,} = {wasted * UNIT:,.2f} USD, "
          f"{wasted / N * PER_DAY * MIX['chat'][0] * UNIT:,.0f} USD/day at the sheet's volume")
```

Output:

```text
no key                               delivered 9,997; generations 10,532; wasted 535 = 3.31 USD, 727 USD/day at the sheet's volume
key, stored answers, joined retries  delivered 9,998; generations 10,175; wasted 177 = 1.09 USD, 241 USD/day at the sheet's volume
```

The key does two jobs: it stores a finished answer for replay, and it lets a retry join a generation still running (request coalescing, Lecture 4, section 6). Together they cut the waste by two thirds. What remains is a reply lost between provider and gateway, which nothing can replay. This differs from the payment key of Lecture 2, section 5: a crash there needed recovery to finish exactly once, while here a crash costs at most one extra generation, an amount you can bound. Retry at one layer: both providers' SDKs retry by default, and OpenAI says to disable them or count them so that nested loops do not multiply [OpenAILimits] (Lecture 6, section 3).

**An outage.** Provider A answers "overloaded" for ten minutes. The sheet's chat traffic, 73 requests per second, meets a second provider that takes 50. The breaker is Lecture 6's window breaker (open at 25% failures in the last 50 calls, at least 20 calls, one probe), with the pause raised from 5 to 10 seconds.

```python
# l10_gw_outage.py: continues the sheet. A provider answers "overloaded" for 10 minutes. My simulation; deterministic arrivals.
from collections import deque

LAM, SECS, OUT_FROM, OUT_TO, B_CAP = PEAK * 0.55, 900, 120, 720, 50   # chat requests/s; A fails from s=120 to s=720; B takes 50/s (ASSUMPTION)

def simulate(policy):
    calls_a = by_a = by_b = shed = errors = 0
    recent, state, reopen_at, used_b = deque(maxlen=50), "closed", 0.0, {}   # breaker as in Lecture 6: open at 25% failures of the last 50 (20 calls minimum)
    for i in range(int(LAM * SECS)):
        t = i / LAM
        a_up = not (OUT_FROM <= t < OUT_TO)
        if state == "open" and t >= reopen_at:
            state = "half"                                           # let one probe through
        if policy != "breaker" or state != "open":
            calls_a += 1
            if a_up:
                by_a += 1
                if state == "half": state = "closed"
                recent.append(True)
                continue
            if state == "half":
                state, reopen_at = "open", t + 10.0                  # the probe failed: open again
            else:
                recent.append(False)
                if len(recent) >= 20 and recent.count(False) / len(recent) >= 0.25:
                    state, reopen_at = "open", t + 10.0; recent.clear()
        if policy == "none":
            errors += 1; continue                                    # the client sees the provider's error
        sec = int(t)
        if used_b.get(sec, 0) < B_CAP:
            used_b[sec] = used_b.get(sec, 0) + 1; by_b += 1
        else:
            shed += 1                                                # B is full: 429 with Retry-After
    return calls_a, by_a, by_b, shed, errors

print(f"chat traffic {LAM:.1f}/s for {SECS} s; provider A is down for {OUT_TO - OUT_FROM} s; provider B takes {B_CAP}/s")
print(f"{'policy':28} {'calls to A':>10} {'by A':>8} {'by B':>8} {'shed 429':>9} {'errors':>8}")
for name, pol in (("no failover", "none"), ("fail over on each failure", "each"), ("breaker, then fail over", "breaker")):
    print(f"{name:28} " + " ".join(f"{v:>{w},}" for v, w in zip(simulate(pol), (10, 8, 8, 9, 8))))
print(f"if the overflow went one tier up, from the mid model to the large one, each request would cost {PRICE['large'][0] / PRICE['mid'][0]:.0f}x in input and {PRICE['large'][1] / PRICE['mid'][1]:.0f}x in output tokens")
```

Output:

```text
chat traffic 73.3/s for 900 s; provider A is down for 600 s; provider B takes 50/s
policy                       calls to A     by A     by B  shed 429   errors
no failover                      66,000   22,000        0         0   44,000
fail over on each failure        66,000   22,000   30,000    14,000        0
breaker, then fail over          22,020   21,948   30,050    14,002        0
if the overflow went one tier up, from the mid model to the large one, each request would cost 2x in input and 2x in output tokens
```

Without failover 44,000 requests fail. With it none fail: 30,000 go to B and 14,000 are shed with 429 and `Retry-After`, set by B's capacity. The breaker serves no one differently; it saves 44,000 doomed calls to A, each of which would add a failed attempt's latency. Shed by team priority, not arrival order (Lecture 6, section 6). Two caveats. First, Lecture 6 defines failover as another copy of the same thing, such as the same model through a second route, which Anthropic lists on several cloud platforms [AnthropicPricing]. Another vendor's model is a **fallback**: the answer and price may differ, so a product owner approves it. LiteLLM files fallbacks under the name failover [LiteLLMFallbacks], so ask which a tool means. One tier up costs twice as much per token here, and a small-model class moved to the mid model would cost 20 times as much. Second, providers have ramp limits and answer 429 to a failover that arrives all at once [AnthropicLimits] [OpenAILimits], so failover traffic must ramp.

## 13. Deep dive: caches, logs, and cost accounting

**Two caches that are not alike.** The provider's prompt cache saves money; the gateway's response cache saves calls. Anthropic's matches an exact prefix, lives five minutes refreshed on use, costs 1.25 times the input price to write and a fraction to read, and is isolated by organization and workspace [AnthropicCaching] [AnthropicPricing].

```python
# l10_gw_cache.py: continues the sheet. Where caching saves money, and the key that keeps a response cache safe.
import hashlib, json

p_in, p_out, p_write, p_hit = PRICE["mid"]
print(f"a prefix cache that writes at {p_write / p_in:.2f}x pays off above a {(p_write - p_in) / (p_write - p_hit):.1%} hit rate; the sheet assumes {HIT:.0%}")
chat_requests = PER_DAY * MIX["chat"][0]
plain = (MIX["chat"][2] * p_in + MIX["chat"][4] * p_out) / 1e6      # the same request with no caching at all
print(f"provider prefix cache on 'chat' at a {HIT:.0%} hit rate: saves {chat_requests * (plain - cost('chat')):,.0f} USD/day")
extract_requests = PER_DAY * MIX["extract"][0]
print(f"gateway response cache on 'extract' at an assumed 30% repeat rate: saves {0.30 * extract_requests * cost('extract'):,.0f} USD/day")

cache = {}
def key(team, body, with_team):
    return hashlib.sha256("|".join(([team] if with_team else []) + [json.dumps(body, sort_keys=True)]).encode()).hexdigest()[:12]
def serve(team, body, with_team):
    k = key(team, body, with_team)
    if k in cache: return "HIT: " + cache[k]
    cache[k] = f"an answer built from {team}'s documents"      # the model's answer depends on a team-scoped index the body only names
    return "MISS: " + cache[k]
body = {"model": "docs-assistant", "temperature": 0, "messages": [{"role": "user", "content": "Which incidents are open?"}]}
for with_team in (False, True):
    cache.clear(); serve("team-a", body, with_team)
    print(f"key {'with' if with_team else 'without'} the team: team-b asks the same text and gets {serve('team-b', body, with_team)}")
```

Output:

```text
a prefix cache that writes at 1.25x pays off above a 20.8% hit rate; the sheet assumes 90%
provider prefix cache on 'chat' at a 90% hit rate: saves 7,304 USD/day
gateway response cache on 'extract' at an assumed 30% repeat rate: saves 79 USD/day
key without the team: team-b asks the same text and gets HIT: an answer built from team-a's documents
key with the team: team-b asks the same text and gets MISS: an answer built from team-b's documents
```

The money is in the prefix cache, about 90 times the response cache here, and it is earned by putting the stable prefix first. A timestamp at the front of every prompt breaks it, and every request then pays the write price (the worked example). The risk is in the response cache, which is safe only when the answer depends on nothing but the key: same text, model and parameters, temperature zero, no side-effecting tools, no personal data, nothing the gateway adds, and an answer that stays valid for the entry's life. The key must hold every input that changes the answer or who may see it. Cloudflare's gateway keeps caching off by default, matches only identical requests, builds its key from provider, endpoint, model, credential and body, and advises custom keys that "group only requests with equivalent responses" [CFCaching]. A hit costs no tokens, so it is not charged to the token limit, but it counts as a request.

**Logs, with privacy.** Log metadata for every request: team, model, provider, token counts, cost, latency, status, request and trace IDs. Log bodies only by exception, for a team that asked, with short retention. Metrics may carry a team label, since teams are few, but never a request or user ID (Lecture 7, section 5). Tail sampling keeps slow and failed traces (Lecture 7, section 10), with bodies off.

**Cost accounting.** Usage events travel at least once, so the ledger keeps one row per request ID and ignores a repeat. Some streams end before the final usage block arrives, because the client left; Anthropic reports usage in a cumulative final message delta [AnthropicStreaming]. Estimate from what was seen, mark the row, and reconcile against the provider's cost report. Treat the cost of an interrupted stream as unknown and measure it with a probe.

```python
# l10_gw_ledger.py: continues the sheet. The usage ledger absorbs duplicate events. My simulation; fixed seed.
import random, sqlite3

rng, db = random.Random(11), sqlite3.connect(":memory:")
db.execute("CREATE TABLE usage (request_id TEXT PRIMARY KEY, team TEXT, usd REAL, estimated INTEGER)")
true_total, events = 0.0, []
for i in range(100_000):
    usd = round(cost("chat") * rng.uniform(0.2, 3.0), 6)             # ASSUMPTION: spend varies by request
    true_total += usd
    estimated = rng.random() < 0.008                                 # ASSUMPTION: 0.8% of streams end before the provider's final usage block
    events.append((f"req-{i}", f"team-{i % 40}", usd * (0.9 if estimated else 1.0), int(estimated)))   # an estimate from the chunks seen runs 10% low
    if rng.random() < 0.04:
        events.append(events[-1])                                    # ASSUMPTION: the relay publishes 4% of events twice
naive = sum(e[2] for e in events)
for e in events:
    db.execute("INSERT OR IGNORE INTO usage VALUES (?,?,?,?)", e)
ledger, est = db.execute("SELECT sum(usd), sum(estimated) FROM usage").fetchone()
print(f"events {len(events):,} for 100,000 requests; true spend {true_total:,.2f} USD")
print(f"sum of events {naive:,.2f} ({naive / true_total - 1:+.2%}); ledger with a unique request_id {ledger:,.2f} ({ledger / true_total - 1:+.2%}); {est:,} rows are estimates")
```

Output:

```text
events 103,980 for 100,000 requests; true spend 989.53 USD
sum of events 1,028.21 (+3.91%); ledger with a unique request_id 988.75 (-0.08%); 792 rows are estimates
```

Summing the events overbills teams by 3.9%. The ledger is within 0.1%, and its remaining error is the estimated rows. Billing a team twice is the failure that costs trust. Publishing the events through an outbox so none is lost is Lecture 9, section 5. The dashboards follow Lecture 7: rate, errors and duration per team and provider (section 2); first-token and per-token histograms per provider and model class; saturation of open streams and of the limiter's store; and a burn-rate alert on each budget (section 6).

## 14. The procedure, the checklist, the rubric, and practice

### The one-page procedure

| Minutes | Output on the board | Questions | Lecture |
|---|---|---|---|
| 0 to 5 | Three features; below the line; five ranked qualities | What is it for? What is out? What is the burst? | 1 (1, 5), 8 (2) |
| 5 to 8 | A sheet of rates and sizes; one number to measure | Which number moves which decision? | 1 (2, 3, 10) |
| 8 to 15 | Entities; six API lines | Who is the caller? What is retried? | 2 (1, 3, 4, 7) |
| 15 to 25 | The invariant; key columns; the diagram; one request | Where is the rule enforced? What changes at each box? | 3 (2, 5, 6, 11), 6 (2) |
| 25 to 37 | Two or three dives, each ending in a decision | Where do the numbers hurt? What did I give up? | 4, 5, 8 (3, 5, 12) |
| 37 to 40 | Failure table; ten times; second region; left out | Slow, dead, wrong? | 6, 7, 8 (6) |

### The checklist

1. Scope and three features said before drawing.
2. Every quality has a number, marked assumed or measured.
3. Only decision-changing arithmetic, and one number named to measure.
4. Identity from the token; every write says how it is retried.
5. The invariant said aloud, with the place that enforces it.
6. The first diagram has no cache or queue; every box answers a requirement.
7. One request walked through, with a deadline and a failure at each hop.
8. Each deep dive ends in a decision, what it gave up and what reverses it.
9. Each dependency taken through slow, dead and wrong.
10. Ten times the load, a second region, and what was left out, said aloud.

### The rubric

Levels are used loosely and differ by company. Rows marked "published" restate a preparation site whose author says he interviewed at a large company [HelloLevels] [HelloTicket]. Rows marked "synthesis" are my reading of this course and nobody's official bar.

| Dimension | Mid-level | Senior | Staff |
|---|---|---|---|
| Driving (published) | Drives the early phases; the interviewer drives the later ones [HelloLevels] | Sees early what makes the system hard, and the limits of its own design [HelloLevels] | Leads almost the whole session [HelloLevels]; the interviewer focuses, not steers [HelloTicket] |
| Depth (published) | About 80% breadth to 20% depth [HelloTicket] | About 60 to 40, with hands-on detail in about two places [HelloTicket] [HelloLevels] | About 40 to 60; the interviewer learns something [HelloTicket] |
| Ticketmaster (published) | A working design to view and book; status, expiry and a cron job for holds [HelloTicket] | Moves fast through the first design to reach search, a quality double-booking answer, popular events [HelloTicket] | Two or three areas in real depth [HelloTicket] |
| Numbers (synthesis) | Computes rates | Computes only what decides; names the number to measure | Finds the assumption that flips the decision; writes the revisit trigger |
| Trade-offs (synthesis) | Names alternatives | States what each gives up | Puts product-owned numbers, such as a 7.5-second wait, to the product owner |
| Failure and growth (synthesis) | "Add replicas" | Slow, dead, wrong per dependency | Sees that ten times the load changes the product; chooses a region design with its loss window |
| The gateway (synthesis) | A proxy with a cache and a queue | A token limiter that settles; retries that cannot double-bill | Treats fallback, caching and accounting as product decisions; names what to measure |

### Practice prompts

Each turns on two or three decisions; find them in the first ten minutes.

- **A rate limiter as a service.** The counting algorithm and its burst; where counters live and what a failed store does; 429 against 503 (Lecture 4, section 12; Lecture 2, section 7).
- **A URL shortener.** Keys without collisions at the write rate; the hit rate a cache needs (Lecture 4, section 5); clicks counted without slowing the redirect.
- **A chat service with presence.** The partition key, one conversation per key (Lecture 5, section 1), and ordering within it (Lecture 9, section 3); open connections as rate times duration; offline delivery.
- **A payments ledger.** The invariant and the transaction boundary (Lecture 3, section 11); the key stuck in `started` (Lecture 2, section 5); reconciliation.
- **A notification service.** A commit that must cause a message (Lecture 3, section 12); per-user and per-provider limits (Lecture 6, section 6); at-least-once delivery.
- **A question-answering service over internal documents.** How stale the index may be; permissions at query time; the cache key and logs (section 13).


## Worked example

Which assumption flips the gateway design? A design review asks which input would change the answer (Lecture 8, section 5). This script continues the sheet and changes one assumption at a time. The instance count assumes one gateway instance holds 1,000 open streams, a number to load test.

```python
# l10_gw_flip.py: continues the sheet. Which assumption flips the design? One change at a time.
import math

PER_INSTANCE = 1_000                       # ASSUMPTION: open streams one gateway instance holds; load test it
def case(label, rate=PEAK, hit=HIT, out=1.0, longdoc=0.01):
    saved = dict(MIX)
    s, m, tin, pre, tout, a, b = MIX["longdoc"]
    MIX["longdoc"] = (longdoc, m, tin, pre, tout, a, b)
    c = MIX["chat"]
    MIX["chat"] = (c[0] - (longdoc - 0.01), *c[1:4], c[4] * out, *c[5:])      # chat gives up share; replies scale by `out`
    rows, streams, daily = sheet(rate, hit)
    MIX.clear(); MIX.update(saved)
    worst = max(((max(i, o), cls, "ITPM" if i >= o else "OTPM") for cls, (_, i, o, _) in rows.items()))
    print(f"{label:38} binding limit {worst[1]} {worst[2]} {worst[0]:>5.0%}; open {streams:>6,.0f} -> {math.ceil(streams / PER_INSTANCE)} instances; {daily:>8,.0f} USD/day")

case("the sheet as it stands")
case("replies twice as long", out=2)
case("replies six times as long (reasoning)", out=6)
case("a timestamp breaks the prefix cache", hit=0)
case("demand doubles", rate=2 * PEAK)
case("longdoc doubles to 2% of requests", longdoc=0.02)
```

Output:

```text
the sheet as it stands                 binding limit chat OTPM   77%; open    824 -> 1 instances;   27,860 USD/day
replies twice as long                  binding limit chat OTPM  154%; open  1,466 -> 2 instances;   35,560 USD/day
replies six times as long (reasoning)  binding limit chat OTPM  462%; open  4,033 -> 5 instances;   66,360 USD/day
a timestamp breaks the prefix cache    binding limit chat ITPM  132%; open    824 -> 1 instances;   37,364 USD/day
demand doubles                         binding limit chat OTPM  154%; open  1,648 -> 2 instances;   55,720 USD/day
longdoc doubles to 2% of requests      binding limit longdoc ITPM  128%; open    877 -> 1 instances;   41,613 USD/day
```

1. **As it stands.** Chat's output limit binds first, at 77%. One instance is enough, and the day costs about \$27,900.
2. **Replies twice as long.** Chat's output limit reaches 154% with the same request count, the bill rises to \$35,600 a day, and a second instance is needed. A change in how teams prompt, not in traffic, forced a second provider.
3. **Six times as long.** Models that think before they answer produce more output per request. Output reaches 4.6 times the limit, 4,033 streams are open, and the cost is \$66,400.
4. **A timestamp breaks the cache.** The prefix no longer matches, every request writes a new cache entry at 1.25 times the input price, and uncached input reaches 132% of its limit. The cost rises \$9,500 a day with no change in traffic: the cheapest bug in the list to prevent and the most expensive to miss.
5. **Demand doubles.** The limit break and the instance count both double. A second provider, or a custom tier from the first, helps here; nothing inside the gateway does.
6. **Longdoc doubles to 2%.** Its input limit breaks first, at 128%, and two requests in a hundred now carry two thirds of the spend, \$41,600 a day.

The sheet carries its own revisit line, in the style of Lecture 8's ADR: split chat across a second provider when output use passes 80% of its limit at the peak hour.

## Limits and open questions

**Interview guidance is one view.** The phases, time boxes and level bars come from two sources: one company's candidate page from 2022 and a preparation site whose authors say they interviewed at large companies [MetaPrep] [HelloDelivery] [HelloLevels]. Interviews differ by company, role and interviewer. The minute budget is mine, built on theirs, and the rows marked synthesis are my reading, not a standard. Use them to structure practice, not to predict a verdict.

**The gateway numbers are assumptions.** The mix, shares, output lengths, cache hit rate, failure probabilities and the second provider's capacity are mine. Prices and limits are list values read on 25 November 2026 and will change; some limits are "maximum allowed usage, not guaranteed minimums" [AnthropicLimits]. Re-read both vendors' pages before you quote a figure, and date it.

**The simulations are toys.** Arrivals are deterministic or Poisson, failures are independent, output lengths are lognormal, the limiter is a single process and the breaker sees instant failures. A real provider fails partially and in correlated ways. The limiter results show a mechanism: settling at the end is what matters, and the learned estimate adds a little.

**What the providers leave unsaid.** I found no rule in the pages I opened for how a cancelled or errored stream is billed [InfroCancel], and no idempotency key for generation. Other pages, or contracts, may differ, so the design assumes the worst and measures. The 150 ms cross-continent round trip is a 2009 figure from Lecture 1, kept as an order of magnitude.

**What is contested.** Whether a gateway should cache responses at all, and whether a semantic cache, matching meaning and not text, is safe for anything personal; I did not evaluate one. Whether failover to another vendor's model should be automatic is a product question.

## In practice

**Use the order for a real design document.** The headings are the phases: scope with a below-the-line list; the numbers sheet, each input marked assumed or measured; the API table; the invariant in one sentence with what enforces it; the diagram; one request walked through; two or three decisions, each with "gave up", "because" and "revisit if"; the failure table; the test list; and what was left out. Lecture 8's agenda and decision record are the same artifacts in meeting form.

**For a gateway or any metered service, add four lines.** Count the unit the supplier charges, and keep your own books in it. Settle an estimate at the end. Make the usage record idempotent by request ID. Write down what the supplier does not document and measure it before launch.

**Common mistakes.** Starting with technology names. Computing for completeness. Drawing a cache before the base design works. Defending a choice with a model result as if it were a measurement. Forgetting the failure of the control itself: the limiter's store, the breaker, the waiting room. In LLM systems: limiting requests when cost is in tokens, trusting `max_tokens` as the estimate, and letting a prompt change quietly break a cache.

## Explain it back

<details><summary>Explain to a colleague how you would spend 45 minutes on a design prompt, and why in that order.</summary>

A good explanation covers:
- The design gets about 40 minutes; the order is scope, numbers, API, data and invariant, diagram, deep dives, failure and what was left out.
- Each phase makes the input of the next: numbers pick the hard operations, and the deep dives go where the numbers say the first diagram is weak.
- Numbers only when they change a decision, with one marked as the number to measure.
- The first diagram has no cache or queue; those arrive in the deep dives, each ending in a decision, what it gave up and what would reverse it.
</details>

<details><summary>Explain why a token limiter has to settle its estimate, and what happens if it does not.</summary>

A good explanation covers:
- Input can be counted at admission, output cannot.
- Holding the worst case and never settling used 17% of the allowance in the simulation; settling raised it to 92%, and a learned estimate to 100%.
- Charging afterwards reaches the limit but lets in bursts, with the worst minute at 112%.
- Providers count differently, so the gateway keeps its own books.
</details>

<details><summary>Explain what carried over from Box Office to the gateway, and what an LLM workload broke.</summary>

A good explanation covers:
- Carried over: the procedure, the numbers sheet, identity from the token, 429 against 503, deadlines, breakers, retry budgets, the ledger idea.
- Broken: long requests (open connections are rate times duration), cost spread of tens of thousands, generation that is not repeatable, and provider trouble as a routine event.
- Failover is safe only before the first token.
</details>

## Interview questions

<details><summary>You get a design prompt and 45 minutes. What do you do in the first ten minutes, and what do you not do?</summary>

**Model answer.** I say the scope aloud before I draw: three features, what is below the line, five qualities with numbers. I ask the few questions that change the design and state my assumptions. I do only the arithmetic that changes a decision and name the one number I would measure. Then entities and six API lines, with identity from the token and a retry story for every write. I do not draw components, pick technologies or compute for completeness.

**Common weak answer.** "I start by drawing the load balancer, the servers and the database." Without scope nobody can judge a box; without numbers nothing says why.

**Follow-up.** "Assume 10 million users." How do you use that? *Answer:* A user count is not a rate. I ask what a user does in the peak minute, write down an assumed share and request count, compute a peak and a burst, and say which decision it moves.
</details>

<details><summary>Design a ticketing service for a high-demand sale. Answer in phase order.</summary>

**Model answer.** Scope: browse and seat map, hold, pay; search, refunds and resale below the line; no double sale, no lost order, a 15,000-buyer minute. Numbers: a burst 45 times the peak hour; a 100 MB inventory, so the problem is contention; a seat map of 1.17 MB or 20 KB by payload design; one primary assumed at 400 holds per second, to be measured. API: a `PUT` hold with a client ID, a `POST` payment with a key. Data: seats keyed by event and seat; the invariant is one holder per seat, enforced by one conditional statement that counts an expired hold as free. Diagram: gateway, three services, a primary with replicas, a dashed payment provider; one hold walked through. Deep dives: the statement and why a Redis lock still needs the database; the burst and a waiting room given 400 per second; edge cache and server-sent events. Closing: slow, dead, wrong; ten times; a second region.

**Common weak answer.** Components with a queue in front of every operation. A queue turns refusal into unbounded waiting and never says how a seat is protected.

**Follow-up.** Which number does the design depend on? *Answer:* Holds per second one primary completes; at 800 the room is not needed, so the decision carries the number.
</details>

<details><summary>Design an LLM API gateway for many internal teams.</summary>

**Model answer.** Scope: chat requests, streamed or not; authentication, limits, budgets and cost reports per team; routing across providers. Below the line: prompt management, evals, filtering, a semantic cache. Qualities: billed once to the right team, bounded overspend, small added latency, survives a provider outage, private prompts. Numbers from stated assumptions: requests per second, tokens per minute against provider limits, open streams by Little's law, cost per day at dated prices; the output limit binds first, and one Scale-tier key will not carry twice the peak. API: one chat endpoint, a team key, an optional idempotency key; 429 for a team, 503 for provider trouble. Data: teams, keys, a ledger by request ID, shared counters. Deep dives: a limiter that settles an estimate; retries that cannot double-bill; failover only before the first token; cache keys with the team; logs without bodies.

**Common weak answer.** "A reverse proxy with a per-team limit in requests per second." Requests do not measure cost, and it ignores streams and provider limits.

**Follow-up.** What does the gateway add to latency? *Answer:* A few milliseconds for key lookup, limiter and routing, assumed and to be measured, against a time to first token of 0.5 to 4 seconds.
</details>

<details><summary>How do you rate-limit by tokens when you do not know the output length?</summary>

**Model answer.** A token bucket per team. At admission I count the input and add an output estimate from the team's recent p90, not `max_tokens`. At the end I settle against the provider's usage block, refunding the difference or debiting the excess. I add a cap on open streams and a dollar budget. In my simulation, holding `max_tokens` and never settling used 17% of the allowance, settling 92%, the learned estimate 100%. A short bucket gets 429 with `Retry-After`.

**Common weak answer.** "Count requests, or charge tokens after the response." Requests hide a cost spread of tens of thousands, and charging afterwards admits whatever is in flight.

**Follow-up.** A caller sets `max_tokens` to 65,536. *Answer:* Holding the ceiling makes each request take two thirds of the bucket, so requests wait for each other; use fell to 19% in my run. The learned estimate is unaffected, and I would cap `max_tokens` per team.
</details>

<details><summary>A provider answers 429 or 529 for ten minutes. What does the gateway do?</summary>

**Model answer.** Tell the cases apart: a team's rate limit is that team's; a spend cap has no `Retry-After` and retrying is pointless; overload is the provider's. A breaker per provider opens on a failure rate and probes after a pause. Failover happens before the first token, within the deadline, and ramps up on the second provider because ramp limits exist. Overflow past its capacity is shed with 429 and `Retry-After`, by team priority. Another vendor's model is a fallback, not failover, so I mark it and get it approved. Retries happen at one layer. In my run none failed: 30,000 went to the second provider and 14,000 were shed.

**Common weak answer.** "Retry until it works." Retries add load to what is failing, and nested retries multiply.

**Follow-up.** A stream dies after 200 tokens. Retry? *Answer:* Not transparently: the client has seen words. Send an error event, bill what was seen, and let the client decide on a resume request, with its own cost.
</details>

<details><summary>Your Box Office design must now serve two regions. What do you say?</summary>

**Model answer.** I ask for the loss target, then give the choice with its price. A synchronous commit adds a round trip, about 150 ms on the 2009 figure, so a hold takes 470 ms against a one-second SLO. An asynchronous copy keeps holds fast and loses up to 400 holds per second of lag. One seat written in two regions needs conflict handling, so every hold for an event goes to its home region. I start active-passive, keep point-in-time backups because replication copies corruption, and drill the failover.

**Common weak answer.** "Replicate the database to the other region." No target, no price, no loss window, no drill.

**Follow-up.** What changes at ten times the buyers? *Answer:* The last buyer in the room waits 345 seconds. The product changes first: rounds, a different on-sale rule, or sections on separate primaries.
</details>

<details><summary>You have ten minutes left and the design is incomplete. What do you cut?</summary>

**Model answer.** I say the plan aloud, stop adding components, and check that the base design meets my requirements. I finish the one deep dive where the numbers hurt most, with its decision, what it gave up and what would reverse it. I spend two minutes on slow, dead and wrong for the main dependencies, and list what comes next. I cut the other deep dives, not the failure pass.

**Common weak answer.** One sentence on every remaining item: nothing at depth, and no time to check that the design works.

**Follow-up.** The interviewer asks about a topic you cut. *Answer:* Follow them; a probe is the signal they want, so I trade my next item for theirs and say what I skip.
</details>

## Check yourself

<details><summary>How are 45 minutes split, and why do the deep dives follow the diagram?</summary>

About 40 for design, since the last five are the candidate's questions: scope 5, numbers 3, entities 2, API 5, data, diagram and one request 10, deep dives 12, failure 3. The deep dives go where the numbers say the first design is weak.
</details>

<details><summary>Which one number does the waiting-room decision depend on?</summary>

Holds per second one primary completes, assumed at 400. At 800 the sale's 500 per second need no room.
</details>

<details><summary>Why does the gateway sheet say the output limit binds first?</summary>

Chat uses 77% of its output limit and 53% of its input limit, since cache reads do not count toward input. At twice the peak its output reaches 154%.
</details>

<details><summary>What does an idempotency key buy a gateway, and what does it not?</summary>

Replays and joined retries cut wasted generations from 535 to 177 in 10,000. It cannot recover a reply lost between provider and gateway.
</details>

<details><summary>When may a response cache serve a hit?</summary>

Only when the answer depends on nothing but the key, and the key holds the team and every input that changes the answer or who may see it.
</details>

## References
