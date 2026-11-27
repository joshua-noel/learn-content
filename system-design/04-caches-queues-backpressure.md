---
format: 2
course: system-design
order: 4
slug: caches-queues-backpressure
title: Caches, queues, and backpressure
promise: Decide when to cache, buffer, shed, or reject work, and compute what each choice does to load, latency, staleness, and recovery time.
visibility: public
video: false
minutes: 38
objectives:
  - Compute the load a cache leaves on its backend for a given hit rate, and the load when the cache is empty.
  - Choose a cache write strategy (cache-aside, read-through, write-through, write-behind) and say what each costs in staleness and in lost writes.
  - Trace the interleaving that leaves a stale value in a cache after a write, and name three ways to prevent or bound it.
  - Explain why a queue turns an overload into latency, compute how long a backlog takes to drain, and compare FIFO, bounded, deadline-aware and LIFO queues and admission by depth with admission by estimated wait.
  - Compare fixed-window, sliding-window, and token-bucket rate limiters by the burst each lets through and by the state each keeps.
prerequisites:
  - requirements-workload-slos
  - api-contracts-safe-change
  - data-models-transaction-boundaries
sources:
  - { id: SREOverload, title: "Google SRE book, Chapter 21: Handling Overload", url: "https://sre.google/sre-book/handling-overload/", used_for: "capacity measured in resources; per-customer limits; client-side throttling; reject early" }
  - { id: SRECascade, title: "Google SRE book, Chapter 22: Addressing Cascading Failures", url: "https://sre.google/sre-book/addressing-cascading-failures/", used_for: "queue management, load shedding, LIFO and CoDel, latency cache versus capacity cache, cold caches" }
  - { id: SQS, title: "Amazon SQS Developer Guide: What is Amazon SQS? and Standard queues", url: "https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html", used_for: "message lifecycle; at-least-once delivery; default retention of 4 days" }
  - { id: SQSVisibility, title: "Amazon SQS Developer Guide: Visibility timeout", url: "https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html", used_for: "30-second default; message reappears if not deleted" }
  - { id: SQSDLQ, title: "Amazon SQS Developer Guide: Dead-letter queues", url: "https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html", used_for: "maxReceiveCount and the dead-letter queue; FIFO order caveat" }
  - { id: AWSReliability, title: "AWS Well-Architected Reliability Pillar, REL05-BP02 Throttle requests and REL05-BP04 Fail fast and limit queues", url: "https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_mitigate_interaction_failure_fail_fast.html", used_for: "bounded queues, stale-request backlogs, token bucket throttling, age of messages" }
  - { id: AWSBacklogs, title: "Amazon Builders' Library: Avoiding insurmountable queue backlogs", url: "https://builder.aws.com/content/3EuRcgkTP1MI0c7zM8W6HL3WIqA/avoiding-insurmountable-queue-backlogs", used_for: "bimodal behavior, recovery capacity, LIFO, sidelining, measuring age, backpressure limits" }
  - { id: AWSCache, title: "Amazon Builders' Library: Caching challenges and strategies", url: "https://builder.aws.com/content/3K9TeXp6strMiJ4vhakpRD7BQWO/caching-challenges-and-strategies", used_for: "cold starts, cache addiction, soft and hard TTL, request coalescing, negative caching" }
  - { id: Memcache, title: "Nishtala et al., Scaling Memcache at Facebook (NSDI 2013, USENIX final PDF)", url: "https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf", used_for: "look-aside cache, delete instead of update, leases (stale sets and herds), Gutter, replication within a pool, remote markers; all figures are Facebook's own, from 2013" }
  - { id: MITMemcache, title: "MIT 6.5840 (2026) Lecture 16 notes: Scaling Memcache at Facebook", url: "https://pdos.csail.mit.edu/6.824/notes/l-memcached.txt", used_for: "1% fall in hit rate doubles database load; the two races; sharding versus replicating" }
  - { id: Metastable, title: "Bronson, Aghayev, Charapko, Zhu, Metastable Failures in Distributed Systems (HotOS 2021)", url: "https://sigops.org/s/conferences/hotos/2021/papers/hotos21-s11-bronson.pdf", used_for: "definition; the look-aside cache and retry cases; read-through versus look-aside priority; hidden capacity" }
  - { id: AzureAside, title: "Cache-Aside pattern, Azure Architecture Center (page updated 24 November 2026)", url: "https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside", used_for: "cache-aside emulates read-through; write the store, then invalidate; staleness after writes" }
  - { id: ElastiCache, title: "Caching strategies for Memcached, Amazon ElastiCache User Guide (opened 25 November 2026)", url: "https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Strategies.html", used_for: "lazy loading, write-through, TTL: advantages and disadvantages" }
  - { id: Coherence, title: "Oracle Coherence 15.1.1, Caching Data Sources (opened 25 November 2026)", url: "https://docs.oracle.com/en/middleware/standalone/coherence/15.1.1/develop-applications/caching-data-sources.html", used_for: "write-through and write-behind: the write-behind queue, coalescing, the requirement that database writes must not fail" }
  - { id: RFC9111, title: "RFC 9111, HTTP Caching (June 2022)", url: "https://www.rfc-editor.org/rfc/rfc9111", used_for: "s-maxage for shared caches; s-maxage forbids serving stale (5.2.2.10, 4.2.4)" }
  - { id: RFC5861, title: "RFC 5861, HTTP Cache-Control Extensions for Stale Content (May 2010)", url: "https://www.rfc-editor.org/rfc/rfc5861", used_for: "stale-while-revalidate" }
  - { id: Cloudflare, title: "Cloudflare, How we built rate limiting capable of scaling to millions of domains (published 7 June 2017)", url: "https://blog.cloudflare.com/counting-things-a-lot-of-different-things/", used_for: "fixed counter, request log, leaky bucket, sliding window counter formula; Cloudflare's own accuracy figures" }
  - { id: RedisINCR, title: "Redis documentation, INCR, pattern: rate limiter (opened 25 November 2026)", url: "https://redis.io/docs/latest/commands/incr/", used_for: "a per-second counter with an expiry; the race between INCR and EXPIRE" }
  - { id: RFC6585, title: "RFC 6585, Additional HTTP Status Codes (April 2012)", url: "https://www.rfc-editor.org/rfc/rfc6585", used_for: "429 Too Many Requests with Retry-After" }
checked: 2026-11-25
---
## In brief

Think about a coffee shop at the morning rush. One barista makes a coffee every 30 seconds. That is the shop's speed. If people arrive faster than that, a line forms. A long line does not make coffee faster. It only makes everyone wait.

Three ideas help. First, keep some coffee ready: a pot of plain drip on the counter takes work off the barista, and you pay in freshness. This is a **cache**. Second, let the line absorb a short rush: if the rush lasts ten minutes and then the shop is quiet, everyone is served. This is a **queue**. Third, say no early. If thirty people are waiting and the rush will last an hour, the ones at the back will give up, but the barista still makes their coffee because the order was taken. A sign that says "line full, come back in ten minutes" serves more people. This is **backpressure**.

Each has a price: stale coffee, long waits, or customers turned away. Design is choosing which price to pay, and for whom.

This lecture also looks closer at two things the shop hides. A pot of coffee goes stale by itself. A cache entry can also be wrong because a reader and a writer raced, and then it stays wrong. And the sign on the door, a **rate limit**, comes in several kinds that count the people differently.

Where the analogy breaks: in a shop you can see the line, and customers walk away by themselves. In software the sender cannot see the queue, and a sender who gets no answer usually asks again. A long queue makes the load worse as well as the wait. Also, there is one pot in the shop. A real cache is many machines, and when it fails, the whole line suddenly reaches the barista.

## 1. Rates decide everything

Each stage of a system has an arrival rate, the work coming in, and a service rate, the work it can finish per second. When arrivals stay below the service rate, queues stay short. When arrivals exceed it, the backlog grows by the difference every second, with no ceiling.

Let $\lambda$ be the arrival rate, $\mu$ the service rate, both in requests per second, and $T$ the length of the burst in seconds. The backlog after the burst is $B = (\lambda - \mu)T$, and a new request waits $B / \mu$. Box Office's seat-hold step completes 400 holds per second. The sale sends 500 per second for 30 seconds. The holds are 250 per second averaged over the minute, but buyers press "hold" in the first seconds: if all 15,000 holds come in the first 30 seconds, that is 500 per second, the figure Lectures 4, 6 and 8 use. After 20 seconds the backlog is $100 \times 20 = 2{,}000$ requests, and the next request waits $2000 / 400 = 5$ seconds just to start. Lecture 1 named the rule behind this: the number of items in a system equals the arrival rate times the time each spends there (Little's law).

![[diagram: 04-backlog-growth | A queue grows by 100 requests per second when 500 arrive and 400 are served. Past 2,000 requests, a waiting request is older than a 5-second client timeout.]]

Recovery is the part people forget. After the burst, arrivals return to a normal rate $\lambda_0 < \mu$, and the backlog drains at $\mu - \lambda_0$ per second, in $B / (\mu - \lambda_0)$ seconds. The Builders' Library puts it this way: after an hour-long outage, "recovering from the outage requires double the system's capacity for another hour" [AWSBacklogs]. Take arrivals of 400 per second and a 10-minute outage. The backlog is $400 \times 600 = 240{,}000$ messages.

| Service rate $\mu$ | Drain rate $\mu - 400$ | Time to drain |
|---|---|---|
| 500 per second | 100 | 2,400 s (40 min) |
| 800 per second | 400 | 600 s (10 min) |
| 1,200 per second | 800 | 300 s (5 min) |

A 25% spare capacity turns a 10-minute outage into 40 more minutes of lateness after the service returns. Doubling capacity makes the recovery time equal to the outage time, as the quotation said. The same source warns that downstream systems might not be ready for the extra rate of replaying a backlog.

## 2. What a cache does to load

A cache stores the result of recent work. The load that reaches the backend is $\text{arrival rate} \times (1 - \text{hit rate})$, so the hit rate matters more than it looks. At 1,200 cacheable reads per second:

| Hit rate | Backend load | Against a 300 per second limit |
|---|---|---|
| 95% | 60 per second | 20% |
| 90% | 120 per second | 40% |
| 80% | 240 per second | 80% |
| 0% (empty cache) | 1,200 per second | 400% |

A drop from 95% to 90% looks small and doubles the backend load. The MIT notes on Facebook's memcache make the same point at a higher hit rate: about 99% means a 100-fold cut in database reads, and "a 1% decrease in hit rate *doubles* DB load" [MITMemcache]. The notes also say what the cache is for: "it's about protecting the DB servers from massive overload", not about reducing delay.

![[diagram: 04-hit-rate-load | The backend sees the miss share of the traffic. Falling from a 95 percent hit rate to 90 percent doubles the load, and a cold cache is four times the backend limit.]]

The table assumes every miss costs the backend the same. Real misses are often the expensive ones, because the rarely requested items are the slow ones to build. Treat the table as a lower bound on the pain.

The SRE book separates two kinds of cache. With a **latency cache**, the service "can sustain its expected load with an empty cache." With a **capacity cache**, it cannot [SRECascade]. A capacity cache is a hard dependency that looks like an optimization. The Builders' Library calls the result a service "addicted to its cache", with "modal behavior" when the mix of cached and uncached requests shifts [AWSCache]. The test is simple: can the backend survive with the cache empty? If not, plan for a cold start (section 7).

## 3. Cache write strategies

A cache has to be filled, and it has to hear about changes. There are four standard arrangements, and the first two are about reads and the last two about writes.

| Strategy | Who talks to the database | On a write | What it costs |
|---|---|---|---|
| **Cache-aside** (look-aside) | The application: on a miss it reads the database and fills the cache | The application writes the database, then deletes the key | Stale until the next fill; the application owns the race in section 4 |
| **Read-through** | The cache loads from the database itself | Not defined: pair it with one of the two below | The cache needs a loader; the first read is slow |
| **Write-through** | The cache writes the database before it returns | The cache and the database are updated in one operation | Every write pays for both; data nobody reads still fills the cache |
| **Write-behind** (write-back) | The cache writes the database later | The cache keeps the change and writes it after a delay | Changes not yet written are lost if the cache node dies |

Azure's pattern page says that many commercial caches offer read-through and write-through or write-behind, and that cache-aside is how an application emulates read-through when the cache does not [AzureAside]. The ElastiCache guide lists the trade-offs of the first two. Lazy loading (its name for cache-aside) caches only what is requested and survives a node failure, but each miss costs three trips and the data can go stale. Write-through keeps the cache current, but every write makes two trips, a new node starts with missing data, and "most data is never read", which wastes memory. A time to live (TTL) bounds the staleness and the waste [ElastiCache].

Write-behind is the one that loses data. Oracle's Coherence documentation says it plainly: the cache transaction usually completes before the database transaction begins, so "the database transactions must never fail", or you must handle rollbacks [Coherence]. The benefit is fewer database writes, because several changes to one object inside the delay are "coalesced" into one write. Here is the arithmetic for one hot key, written 50 times per second for 60 seconds, with a flush every 5 seconds and a cache node that dies at second 57.3:

```python
rate, seconds, flush = 50, 60, 5
writes_through = rate * seconds                       # every update goes to the database
writes_behind = seconds // flush                      # one coalesced write per flush interval
crash = 57.3                                          # the cache node dies at this time
last_flush = int(crash // flush) * flush
lost = int((crash - last_flush) * rate)               # updates since the last flush are gone
print(writes_through, writes_behind, lost)            # 3000 12 114
```

Write-through sends 3,000 writes to the database. Write-behind sends 12 and loses 114 acknowledged updates. That is a good trade for a view counter and a terrible one for a payment.

For Box Office, my suggestion is cache-aside with a short TTL for the seat map and the event page, no cache in the path of the hold decision, and write-behind only for data you could regenerate, such as view counts. The rest of this lecture assumes cache-aside, because it is the common default and the one with a subtle failure.

## 4. The invalidation race

Facebook's description of its cache is the standard teaching case. Memcache is "a demand-filled look-aside cache". On a read miss the web server reads the database and sets the cache. On a write it updates the database and then deletes the key. They delete instead of update "because deletes are idempotent", and memcache "is not the authoritative source of the data" [Memcache]. Even so, there is an interleaving that leaves a stale value in the cache for good. The paper calls it a **stale set**: a server "sets a value in memcache that does not reflect the latest value that should be cached" [Memcache].

![[diagram: 04-stale-set-race | A reader misses the cache and reads the old value. A writer then updates the database and deletes the key. The reader then sets the old value into the cache.]]

The reader read the database before the write and set the cache after the delete. The delete found nothing to remove, and the old value now sits in the cache until something else writes or deletes that key [MITMemcache]. The window is small, which is why it survives testing and shows up in production under load.

You can check every order. One reader has three steps in a fixed order (get, read database, set), and one writer has two. There are 10 ways to interleave them. This code runs each one and counts the orders that end with a cache that disagrees with the database. It is my model: one key, atomic steps, one reader and one writer.

```python
import itertools

def interleavings(a, b):
    """All orders of two step lists that keep each list's own order."""
    n, m = len(a), len(b)
    for pos in itertools.combinations(range(n + m), n):
        ia, ib, out = iter(a), iter(b), []
        for i in range(n + m):
            out.append(next(ia) if i in pos else next(ib))
        yield out

def reader_aside():                      # miss, read the database, fill the cache
    def get(s):  s["seen"] = s["cache"].get("k")
    def read(s): s["row"] = s["db"]["k"]
    def fill(s):
        if s["seen"] is None: s["cache"]["k"] = s["row"]
    return [get, read, fill]

def reader_lease():                      # the miss also takes a lease token
    def get(s):
        s["seen"] = s["cache"].get("k")
        if s["seen"] is None: s["lease"] = s["leases"].setdefault("k", object())
    def read(s): s["row"] = s["db"]["k"]
    def fill(s):
        if s["seen"] is None and s["leases"].get("k") is s["lease"]: s["cache"]["k"] = s["row"]
    return [get, read, fill]

def writer(value, how):
    def db(s):  s["db"]["k"] = value
    def inval(s):
        s["cache"].pop("k", None); s["leases"].pop("k", None)   # a delete also voids the lease
    def put(s): s["cache"]["k"] = value
    return {"delete_after": [db, inval], "delete_before": [inval, db], "set_after": [db, put]}[how]

def stale(order):
    s = {"db": {"k": 1}, "cache": {}, "leases": {}}
    for step in order: step(s)
    return "k" in s["cache"] and s["cache"]["k"] != s["db"]["k"]

def count(steps_a, steps_b):
    runs = [stale(o) for o in interleavings(steps_a, steps_b)]
    return sum(runs), len(runs)

print("one reader fills the cache while one writer sets the value to 2")
for name, r, w in [("cache-aside, write DB then delete", reader_aside, "delete_after"),
                   ("cache-aside, delete then write DB", reader_aside, "delete_before"),
                   ("cache-aside, write DB then set cache", reader_aside, "set_after"),
                   ("cache-aside with a lease, write DB then delete", reader_lease, "delete_after")]:
    bad, total = count(r(), writer(2, w))
    print(f"  {name}: {bad} of {total} orders leave a stale value")

def two_writers(how):                     # writers set the value to 2 and to 3
    bad = total = 0
    for order in interleavings(writer(2, how), writer(3, how)):
        s = {"db": {"k": 1}, "cache": {}, "leases": {}}
        for step in order: step(s)
        total += 1
        bad += "k" in s["cache"] and s["cache"]["k"] != s["db"]["k"]
    return bad, total
print("two writers set the value to 2 and to 3")
for how in ("set_after", "delete_after"):
    bad, total = two_writers(how)
    print(f"  {how}: {bad} of {total} orders leave a stale value")
```

It prints:

| Case | Orders that leave a stale value |
|---|---|
| Write the database, then delete the key | 1 of 10 |
| Delete the key, then write the database | 6 of 10 |
| Write the database, then set the key | 1 of 10 |
| Write the database, then delete, reader holds a lease | 0 of 10 |
| Two writers, each writes the database then sets the key | 2 of 6 |
| Two writers, each writes the database then deletes the key | 0 of 6 |

Four rules follow from the table. Write the database first, then delete: Azure's page makes the same point about order [AzureAside]. Delete instead of set, because two writers' sets can reach the cache in the opposite order from their database writes, and a delete is correct in either order [MITMemcache]. Do not trust either rule to close the one remaining order. And bound the damage with a TTL, which turns "stale until the next write" into "stale for at most the TTL".

The fix for the remaining order is a **lease**. When a reader misses, the cache hands it a token bound to that key. The reader must present the token when it sets the value. A delete of the key voids the token, so the late set is refused and the next reader refills from the database. The Facebook paper says leases prevent stale sets "in a manner similar to how load-link/store-conditional operates" [Memcache]. A version number stored with the value, with sets refused if they carry an older version, does the same job (my suggestion, not from the sources here).

Replicas add one more way in. If the refill reads from a database replica that lags, the cache can be filled with a value the primary has already replaced. Facebook sets a short-lived "remote marker" on the key before a write from a non-master region, so reads for that key go to the master until the replica catches up [Memcache]. They also send invalidations from a daemon that reads the committed SQL from the database's log, so a lost delete can be replayed. Reading a database's own log to drive other systems is the pattern Lecture 9 teaches as change data capture (section 6).

## 5. Sizing a cache, and hot keys

Hit rate depends on how skewed the traffic is. Assume 10,000 distinct pages with Zipf popularity, where the $k$-th most popular page gets traffic proportional to $1/k$. This is a model, not a measurement of any real site. This code feeds 400,000 requests to a least-recently-used (LRU) cache of several sizes:

```python
import collections
import numpy as np

pages, requests = 10_000, 400_000
weights = 1 / np.arange(1, pages + 1); weights /= weights.sum()      # Zipf: page k has weight 1/k
stream = np.random.default_rng(1).choice(pages, size=requests, p=weights).tolist()

def lru_hit_rate(size):
    cache, hits = collections.OrderedDict(), 0
    for page in stream:
        if page in cache: hits += 1; cache.move_to_end(page)
        else:
            cache[page] = True
            if len(cache) > size: cache.popitem(last=False)
    return hits / requests

for size in (100, 500, 1000, 3000, 6000, 8000):
    print(f"cache of {size:>5} pages ({size / pages:4.0%} of the catalog): hit rate {lru_hit_rate(size):.1%}")
```

| Cache holds | Share of pages | LRU hit rate |
|---|---|---|
| 100 | 1% | 39.2% |
| 500 | 5% | 58.7% |
| 1,000 | 10% | 67.5% |
| 3,000 | 30% | 82.2% |
| 6,000 | 60% | 91.8% |
| 8,000 | 80% | 95.5% |

Hit rate grows slowly with size. The 95% of section 2 would need 80% of the whole catalog under this model. Another seed moves each figure by a few tenths of a point. The Builders' Library says the right size comes from "a model of the anticipated volume of requests and the distribution of cached objects", and warns against choosing a size and TTL "arbitrarily" and never revisiting them [AWSCache]. Measure your own distribution before promising a hit rate.

Skew also makes **hot keys**. Facebook notes that a single key can account for 20% of a server's requests [Memcache]. Adding cache nodes does not help, because one key lives on one node. The MIT notes lay out the choice. Sharding is memory-efficient but does nothing for a few very popular keys. Replicating the key onto several servers spreads its reads, at the cost of memory and of sending every invalidation to every copy [MITMemcache]. The paper replicates a category of keys when applications fetch many keys at once, the whole data set fits on one or two servers, and the request rate is far above what one server can handle. Its example is a server holding 100 items that can answer 500,000 requests per second, where each request asks for all 100. To serve 1,000,000 requests per second, splitting the keys over two servers does not help: every request still needs both halves, so each server still gets 1,000,000 requests per second. Replicating all 100 keys on both lets each request go to one of them, and the load per server drops to 500,000 [Memcache].

For Box Office, the seat map of the one hot event is a hot key. Serve it from several replicas, give it a short TTL, and keep the hold decision out of the cache. A copy held in each application server's memory is another option, with the cost the Builders' Library names: such local caches can disagree with each other, so a client sees a newer value on one call and an older one on the next [AWSCache].

## 6. Stampedes, soft TTLs, and negative caching

When a popular entry expires, every request for it misses at once. By the rule that concurrency equals rate times latency, the number of simultaneous misses is the rate times the refill latency. With 1,200 reads per second on one hot page and an 80 ms backend call, that is $1200 \times 0.08 = 96$ calls for one key. The Builders' Library names this the "thundering herd" and prescribes **request coalescing**, so "only one pending request is out for uncached resources" [AWSCache]. The first thread to miss becomes the leader and fetches. The others wait on an event that the leader sets:

```python
import threading, time

calls, inflight, lock = 0, {}, threading.Lock()

def backend(key):
    global calls
    with lock: calls += 1
    time.sleep(0.08)                                  # an 80 ms database call
    return f"value-of-{key}"

def get(key, coalesce):
    if not coalesce: return backend(key)
    with lock:
        entry = inflight.get(key)
        leader = entry is None
        if leader: entry = inflight[key] = {"done": threading.Event(), "value": None}
    if leader:                                        # the first miss fetches
        entry["value"] = backend(key)
        with lock: del inflight[key]
        entry["done"].set()
    else:                                             # everyone else waits for the leader
        entry["done"].wait()
    return entry["value"]

for coalesce in (False, True):
    calls = 0
    start = threading.Barrier(96)
    def worker():
        start.wait(); get("hot-page", coalesce)
    threads = [threading.Thread(target=worker) for _ in range(96)]
    [t.start() for t in threads]; [t.join() for t in threads]
    print(f"coalesce={coalesce}: {calls} backend calls for 96 simultaneous misses")
```

Without coalescing, 96 threads made 96 backend calls. With it, they made 1. This coalesces inside one process. Across a fleet, the cache can do the same job: the lease from section 4 also stops herds. The cache hands a token to the first missing client and tells the others to retry in a few milliseconds, and by default it issues one token per key every 10 seconds. For keys prone to herds, Facebook measured a peak database query rate of 17,000 per second without leases and 1,300 with them over one week [Memcache]. That is their workload, not a prediction for yours.

Two more tools come from the Builders' Library. A **soft TTL** triggers a refresh, and a longer **hard TTL** is the point where stale data must be dropped. Between the two, if the backend is unavailable, the client keeps serving the cached item. A **negative cache** stores an error or an "absent" answer briefly, so a failing backend is not asked repeatedly for the same thing [AWSCache].

## 7. When the cache goes away

A cache that was lost, restarted, or never warmed sends its full load to the backend. Sometimes that load is not temporary, and this is the failure worth understanding. Bronson and colleagues define a **metastable failure**: a failure in an open system, where load comes from outside, in which a trigger pushes the system into a bad state that persists after the trigger is removed. Goodput stays low and a "sustaining effect", often work amplification, keeps it there. Only a strong corrective push, such as a reboot or a sharp cut in load, gets the system out [Metastable].

Their look-aside cache case shows the loop. With a 90% hit rate, the application can take 10 times the load the database can handle alone. Lose the cache and the database is overloaded. Queries now time out, so the application never gets to fill the cache, and the low hit rate keeps the database slow. In the paper's numbers, losing a 90% cache is a 10-fold amplification. They call the load the system survives without the cache its hidden capacity, and the load it carries when healthy its advertised capacity. Box Office's backend in section 2 handles 300 reads per second, so at a 95% hit rate its advertised capacity is $300 / 0.05 = 6{,}000$ reads per second and its hidden capacity is 300. At 1,200 reads per second it runs in the vulnerable state, and a cache restart is a possible trigger [Metastable].

The paper also notes the fix that a read-through cache allows. When the system is in the bad state, filling the cache should have priority over answering clients. A read-through cache can use a patient timeout for its database query, so the cache fills even after the client has given up. A look-aside cache cannot, because the application owns the fill [Metastable].

Other defenses, from the sources: shed load or serve stale data instead of letting the backend fail, and load test with the cache disabled [AWSCache]. Warm slowly, adding load to a restarted cluster so the small initial rate fills the cache [SRECascade]. Facebook also keeps a small "Gutter" pool, about 1% of the servers in a cluster, to take over for failed cache servers. Gutter entries expire quickly so invalidation is not needed. They report that it cuts client-visible failures by 99% [Memcache].

One design rule follows. A cache may speed up what users see, and it must not be the authority on what they can do. A cached seat map may show a seat as free that was just held. That is acceptable if the hold itself is decided against the database with the conditional update of Lecture 3.

## 8. Caching at the edge

A page for ten million viewers should not reach your servers ten million times. A content delivery network (CDN) is a shared cache near the viewer, and HTTP tells it what it may keep. The `s-maxage` directive sets the freshness for shared caches only, and overrides `max-age` for them [RFC9111]. The `stale-while-revalidate` extension lets a cache serve a stale response for an extra number of seconds while it checks with the origin in the background [RFC5861]. RFC 9111 forbids that to a shared cache when `s-maxage` is present, because `s-maxage` carries the meaning of `proxy-revalidate` [RFC9111]; so the stale window goes with `max-age`, which browsers also obey. The Computer Networks course (lecture 6, Proxies and caches) demonstrates the rule. For Box Office, my suggestion for the seat map is:

```
Cache-Control: public, max-age=2, stale-while-revalidate=5
```

Each cache location asks the origin at most about once every two seconds for this resource, however many viewers it has. If 100 locations hold it (an assumption), the origin sees about 50 requests per second. The cost is that a viewer can see a seat that is up to a few seconds old. That is the trade of section 2, moved to the edge. The edge may serve what the user sees. It must not serve what decides whether a hold succeeds, which stays in the database.

## 9. Queues: lifecycle and delivery

A **queue** accepts work now and delivers it to workers later. Amazon SQS describes the lifecycle: a producer sends a message, a consumer receives it, the message stays in the queue but becomes invisible for the visibility timeout, and the consumer deletes it when done. If the consumer does not delete it in time, it becomes visible again for another consumer [SQS] [SQSVisibility]. Standard queues deliver each message at least once, and "more than one copy of a message might be delivered" [SQS]. So consumers must be idempotent, as Lecture 2 explained.

Queues fit work the user does not wait for: a confirmation email, a receipt, an analytics event. They do not fit a request that a person is waiting on, except behind a strict bound. Three SQS details change a design.

- **Visibility timeout.** The default is 30 seconds. A job that sometimes takes 45 seconds will run twice. Set the timeout above your slowest job, or extend it with `ChangeMessageVisibility`, and keep the work idempotent [SQSVisibility].
- **Dead-letter queue (DLQ).** After `maxReceiveCount` receives without a delete, the message moves to a DLQ for inspection. A value of 1 sends a message there after one failed receive, so set it high enough to allow retries. With a FIFO queue, moving a message to the DLQ can "break the exact order of messages" [SQSDLQ].
- **Retention.** Messages are deleted after the retention period. The default is 4 days, and the maximum is 14 [SQS].

![[diagram: 04-sqs-lifecycle | A consumer receives a message and has until the visibility timeout to delete it. Otherwise the message returns to the queue, and after too many receives it moves to the dead-letter queue.]]

> **Note.** These are SQS's rules. A log-based broker, where messages stay in ordered partitions after they are read, behaves differently. Lecture 9 teaches it (sections 2 to 4 and 11). Do not carry SQS's per-message visibility, its lack of ordering, or its delete-on-acknowledge to other brokers.

## 10. A long queue wastes work

The SRE book gives the arithmetic. If the queue holds ten times as many requests as there are threads, and each request takes 100 ms on a thread, a request that joins a full queue waits about 1.1 seconds, "most of which time is spent on the queue" [SRECascade]. For steady traffic it advises small queues, "50% or less" of the thread pool, so that the server rejects requests early when it cannot sustain the incoming rate.

The bigger danger is stale work. AWS says to avoid a backlog "that can result in processing stale requests that a client has already given up on" [AWSReliability]. If a search request sat in a queue for 10 seconds, the user has probably refreshed, and "there's no point in responding to the first one" [SRECascade]. A queue-based system also has two modes. With no backlog it is fast. After a burst or failure it flips into a mode where latency keeps rising "and it can take a great deal of time to work through the backlog" [AWSBacklogs]. The Builders' Library calls this **bimodal** behavior: two distinct modes, fast and slow, with a feedback loop between them, since lateness causes timeouts, timeouts cause retries, and retries add to the backlog.

This function runs four policies against the sale of section 1: unbounded FIFO that serves everything, FIFO that skips expired requests, a FIFO bounded at 1,600, and LIFO that skips expired requests. It uses deterministic service, evenly spaced arrivals (500 per second for 30 seconds), no retries, and a 5-second client timeout. (The code blocks in this lecture belong to one file. Later blocks reuse names from earlier ones.)

```python
import collections, statistics

def run(policy, arrivals, mu=400, timeout=5.0, qlimit=None):
    svc, q, t, i = 1 / mu, collections.deque(), 0.0, 0
    ok = wasted = rejected = skipped = 0
    waits = []
    while i < len(arrivals) or q:
        while i < len(arrivals) and arrivals[i] <= t:          # admit arrivals up to now
            if qlimit is not None and len(q) >= qlimit: rejected += 1
            else: q.append(arrivals[i])
            i += 1
        if not q: t = arrivals[i]; continue
        a = q.pop() if policy == "lifo" else q.popleft()
        if policy in ("fifo_deadline", "lifo") and t + svc - a > timeout:
            skipped += 1; continue                              # cannot finish in time: skip for free
        t += svc
        if t - a <= timeout: ok += 1; waits.append(t - a - svc)
        else: wasted += 1                                       # served after the client left
    return ok, wasted, rejected, skipped, statistics.median(waits)

arrivals = [k / 500 for k in range(15_000)]                     # 500 per second for 30 seconds
for name, policy, limit in [("FIFO, serve all", "fifo", None), ("FIFO, skip expired", "fifo_deadline", None),
                            ("FIFO, bounded at 1,600", "fifo", 1600), ("LIFO, skip expired", "lifo", None)]:
    ok, wasted, rejected, skipped, med = run(policy, arrivals, qlimit=limit)
    print(f"{name:24} answered {ok:6,} wasted {wasted:5,} rejected {rejected:5,} skipped {skipped:5,} median wait {med:.1f} s")
```

| Policy | Answered in time | Wasted | Rejected at door | Skipped | Median wait of answered |
|---|---|---|---|---|---|
| FIFO, serve all | 9,995 | 5,005 | 0 | 0 | 2.5 s |
| FIFO, skip expired | 13,999 | 0 | 0 | 1,001 | 3.5 s |
| FIFO, bounded at 1,600 | 13,600 | 0 | 1,400 | 0 | 3.4 s |
| LIFO, skip expired | 12,400 | 0 | 0 | 2,600 | 0.0 s |

![[diagram: 04-policies | Answered, wasted, and refused requests for four queue policies on the same 15,000 arrivals.]]

Compare the first and third rows. The bounded queue turned away 1,400 requests and still answered 3,605 more than the unbounded one. Refusing work early produced more finished work, because the server stopped spending effort on requests nobody was waiting for.

Two lessons. First, the deadline check is what removes waste, and it must count the service time itself. My first version skipped a request only if it had already waited longer than the timeout. That left 4,005 requests wasted, because requests hovering just under the limit began service and finished just after it. Second, the policies differ in who is hurt. Skipping expired work makes clients wait the full timeout before they fail. A bounded queue tells them at once, which frees them to try something else. LIFO serves the freshest request first and leaves the oldest to expire. The Builders' Library says real-time customers "prefer to see their fresh data processed immediately" [AWSBacklogs]. That is a good policy for page loads and a bad one where order or completeness matters. The SRE book recommends LIFO or controlled delay (CoDel) for overload, "removing requests that are unlikely to be worth processing" [SRECascade]. Say in the contract which requests may be dropped.

## 11. Backpressure, and what to admit by

**Backpressure** is any signal that makes the sender slow down. The strongest forms are a bounded queue that rejects new work when full, a rate limit that refuses requests over a rate, and a clear error. AWS recommends this style: requests under the limit are processed, and requests over it "are rejected with a return message indicating the request was throttled" [AWSReliability]. And "when a service is unable to respond successfully to a request, fail fast", so that resources are released.

The SRE book adds a point that surprises many people: an overloaded backend should not stop accepting traffic. "We actually want the backend to continue accepting as much traffic as possible, but to only accept that load as capacity frees up" [SREOverload]. Reject the excess, serve the rest. It also warns that modeling capacity as queries per second "often makes for a poor metric", since queries differ widely in cost, and recommends measuring in resources such as CPU.

A bound on queue depth is a guess about time. The wait of a new request is the depth divided by the service rate, so a limit of 1,600 requests means a 4-second wait only while the service does 400 per second. If the backend slows to 200 per second, the same 1,600 requests mean 8 seconds, past a 5-second client timeout, and the bounded queue is full of work nobody wants. There are three better signals. The **estimated wait** of a new arrival is the depth divided by the current service rate. It reacts the moment the rate changes. The **age of the oldest request** is the latency a waiting customer feels, and it needs no estimate of the service rate. It is the signal AWS has in mind when it lists "not measuring the age of messages in a queue" as an anti-pattern [AWSReliability]. But age is known only at the head. A new arrival must wait for the whole queue, while the head has waited only so far. So age lags as an admission rule, though it is the right alarm. The worked example below measures all three. In practice, use a hard depth cap to protect memory and an estimated-wait or age limit to protect latency.

Backpressure is also a business decision. For order processing, Amazon tends "to prefer to accept orders even if a backlog builds up", handled with prioritization, rather than prevent new orders [AWSBacklogs]. A rejected buyer may never come back. An accepted buyer who waits 20 minutes may be angrier. Neither answer is universal.

Shared queues complicate this. The same article observes that SQS can report queue depth but not depth per workload, so throttling on depth "would unfairly put backpressure on innocent workloads" sharing the queue. Its fixes are separate queues per workload, a fixed pool of queues with hashing, or spillover queues for excess and old traffic [AWSBacklogs]. It also describes **sidelining old traffic**: a worker checks a message's age when it dequeues it, and if the message is too old, moves it to a separate queue worked "only after we're caught up on the live queue". New work stays fast, and old work is delayed instead of lost. Each of these costs polling and complexity, and sidelined work needs its own capacity and an expiry rule. Decide them before the sale, and test them with a synthetic noisy customer.

## 12. Rate limiting

A **rate limit** refuses requests above a rate, per caller or per service, before they join any queue. AWS suggests the **token bucket**: "a token counts for a request. Tokens are refilled at a throttle rate per second and emptied asynchronously by one token per request" [AWSReliability]. The bucket's capacity sets how large a burst it tolerates.

```python
class TokenBucket:
    def __init__(self, rate, burst):
        self.rate, self.burst, self.tokens, self.t = rate, burst, burst, 0.0

    def allow(self, now):
        self.tokens = min(self.burst, self.tokens + (now - self.t) * self.rate)
        self.t = now
        if self.tokens >= 1:
            self.tokens -= 1
            return True
        return False

bucket = TokenBucket(rate=400, burst=200)
admitted = sum(bucket.allow(k / 500) for k in range(15_000))     # 500 per second for 30 seconds
print(admitted, 15_000 - admitted)                               # 12199 2801
```

Set to 400 per second with a burst of 200, the bucket accepted 12,199 requests and rejected 2,801. That equals $200 + 400 \times 30 = 12{,}200$, within one request. The burst allowance of 200 tokens is spent in the first second, after which the limit is the refill rate.

![[diagram: 04-token-bucket | Tokens refill at a fixed rate up to a capacity. Each admitted request removes a token. A request that finds the bucket empty is rejected.]]

A rate limit and a bounded queue solve different problems. The limit caps how fast work is admitted and keeps no queue. The bounded queue caps how long admitted work waits. Their counts are not comparable: the bucket admitted fewer than the bounded queue's 13,600 here because it protects the backend without any waiting at all. The reply to a limited caller is `429 Too Many Requests`, which may carry a `Retry-After` header [RFC6585].

The token bucket is one of several ways to count. The Cloudflare engineers compare the others [Cloudflare]. A **fixed window** counter resets at the start of each period. It is cheap, but the reset lets regular spikes through. A **sliding log** stores the time of every request and counts those inside the period. It is exact, with "huge processing and memory requirements". A **leaky bucket** is a counter that rises per request and drains at the allowed rate, with its capacity as the burst. A **sliding window counter** keeps two fixed-window counts and estimates the rate. With 42 requests in the previous minute and 18 in the 15 seconds of the current one, it computes $42 \times (60 - 15)/60 + 18 = 49.5$. It assumes the previous period's requests were evenly spread. In Cloudflare's analysis of 400 million requests from 270,000 sources, 0.003% were wrongly allowed or limited, and the average gap between true and estimated rate was 6% (their traffic, as of 2017).

The code below runs five of these against two tests with a limit of 100 requests per 10 seconds. The burst test sends 100 requests in the last 5 seconds of one window and 100 in the first 5 of the next. The second sends random arrivals at 15 per second, 50% over the limit, for 600 seconds. For each limiter it reports the total admitted and the most admitted in any 10-second span, and the numbers it keeps per client. The sliding window counter counts only admitted requests, and the leaky bucket is run as a meter. This code is my simulation, and it reuses `TokenBucket` from above.

```python
import collections, random

class FixedWindow:
    def __init__(self, limit, window):
        self.limit, self.w, self.idx, self.n = limit, window, -1, 0
    def allow(self, t):
        if int(t // self.w) != self.idx: self.idx, self.n = int(t // self.w), 0
        if self.n < self.limit: self.n += 1; return True
        return False
    def state(self): return 2

class SlidingLog:
    def __init__(self, limit, window):
        self.limit, self.w, self.log, self.peak = limit, window, collections.deque(), 0
    def allow(self, t):
        while self.log and self.log[0] <= t - self.w: self.log.popleft()
        if len(self.log) < self.limit:
            self.log.append(t); self.peak = max(self.peak, len(self.log)); return True
        return False
    def state(self): return self.peak

class SlidingCounter:                       # the two-counter estimate described by Cloudflare
    def __init__(self, limit, window):
        self.limit, self.w, self.idx, self.prev, self.cur = limit, window, 0, 0, 0
    def allow(self, t):
        idx = int(t // self.w)
        if idx != self.idx:
            self.prev = self.cur if idx == self.idx + 1 else 0
            self.cur, self.idx = 0, idx
        est = self.prev * (1 - (t % self.w) / self.w) + self.cur
        if est < self.limit: self.cur += 1; return True
        return False
    def state(self): return 3

class LeakyMeter:                           # a counter that fills per request and drains at the rate
    def __init__(self, rate, capacity):
        self.rate, self.cap, self.level, self.t = rate, capacity, 0.0, 0.0
    def allow(self, now):
        self.level = max(0.0, self.level - (now - self.t) * self.rate); self.t = now
        if self.level + 1 <= self.cap: self.level += 1; return True
        return False
    def state(self): return 2

TokenBucket.state = lambda self: 2

def max_in_window(times, w):                # most admitted requests inside any window of w seconds
    best, lo = 0, 0
    for hi in range(len(times)):
        while times[hi] - times[lo] >= w: lo += 1
        best = max(best, hi - lo + 1)
    return best

def measure(limiter, arrivals):
    ok = [t for t in arrivals if limiter.allow(t)]
    return len(ok), max_in_window(ok, 10)

L, W = 100, 10                              # 100 requests per 10 seconds
makers = {"fixed window": lambda: FixedWindow(L, W), "sliding log": lambda: SlidingLog(L, W),
          "sliding counter": lambda: SlidingCounter(L, W),
          "token bucket, burst 100": lambda: TokenBucket(L / W, 100),
          "token bucket, burst 20": lambda: TokenBucket(L / W, 20),
          "leaky meter, capacity 20": lambda: LeakyMeter(L / W, 20)}

burst = [5 + i * 0.05 for i in range(100)] + [10 + i * 0.05 for i in range(100)]
rnd, t, poisson = random.Random(1), 0.0, []
while t < 600:
    t += rnd.expovariate(15); poisson.append(t)
print(f"{'algorithm':26} {'burst: total / max in 10 s':>26} {'Poisson: total / max in 10 s':>30} {'numbers kept':>13}")
for name, make in makers.items():
    a, b, lim = measure(make(), burst), measure(make(), poisson), make()
    measure(lim, poisson)
    print(f"{name:26} {a[0]:>12} / {a[1]:<11} {b[0]:>14} / {b[1]:<13} {lim.state():>13}")
```

| Algorithm | Numbers kept per caller | Burst test: most in any 10 s | Poisson test: total admitted, most in any 10 s |
|---|---|---|---|
| Fixed window | 2 | 200 | 6,001, 137 |
| Sliding log | up to 100 | 100 | 5,893, 100 |
| Sliding counter | 3 | 150 | 5,958, 107 |
| Token bucket, burst 100 | 2 | 199 | 6,100, 169 |
| Token bucket, burst 20 | 2 | 119 | 6,020, 119 |
| Leaky bucket as a meter, capacity 20 | 2 | 119 | 6,020, 119 |

![[diagram: 04-limiter-windows | In the burst test, the fixed window admitted 200 requests in a 10-second span against a limit of 100. The sliding log held the limit. The others fall between.]]

Read the table in four steps. The fixed window lets through twice the limit across a boundary. The sliding log never exceeds the limit and is the only one that keeps up to 100 numbers per caller. The sliding counter is cheap and lets 150 through here, because this test breaks its assumption that the previous period was even. The token bucket's burst allowance adds to the limit: a burst of 100 on top of a refill of 10 per second admits up to 199 in 10 seconds. To keep that near 100, set the burst to a fraction of the limit. With a burst of 20 the most is 119, as the arithmetic $20 + 10 \times 10 = 120$ predicts. The leaky bucket run as a meter admitted exactly what the token bucket of the same rate and capacity did, so the two differ in how you think about them, not in what they count.

Now spread the limit over many servers. There are three designs. A shared counter is exact, and every request pays a network round trip to a store such as Redis. Redis documents the pattern: increment a counter named for the caller and the current second, and give it an expiry. Without care the increment and the expiry can be separated by a crash, which leaks the key, so the documentation wraps both in a transaction or a Lua script [RedisINCR]. Local limits divide the rate across servers, with no network cost, but they waste capacity when the load balancer spreads a caller unevenly. This code limits 130 requests per second to 100, over four servers with a limit of 25 each. With an even spread the local limits admitted 99.1 per second against the shared counter's 100.0. With a skewed spread of 55%, 15%, 15% and 15% they admitted 82.7:

```python
import random

# A global limit of 100 requests per second, enforced on 4 servers, with 130 requests per second arriving.
rnd, servers, limit, seconds = random.Random(7), 4, 100, 2000
def arrivals_in_one_second(rate):                 # Poisson count of arrivals in one second
    n, t = 0, rnd.expovariate(rate)
    while t < 1.0: n += 1; t += rnd.expovariate(rate)
    return n

for name, share in (("even spread", [0.25, 0.25, 0.25, 0.25]), ("skewed spread", [0.55, 0.15, 0.15, 0.15])):
    shared = local = 0
    for _ in range(seconds):
        n = arrivals_in_one_second(130)
        shared += min(n, limit)                   # one shared counter: exact
        per = [0] * servers
        for _ in range(n): per[rnd.choices(range(servers), share)[0]] += 1
        local += sum(min(c, limit // servers) for c in per)    # each server enforces 100 / 4 = 25
    print(f"{name}: shared counter admits {shared / seconds:.1f} per second, four local limits of 25 admit {local / seconds:.1f}")
```

The third design is Cloudflare's. Counting is asynchronous and off the request path: when a caller's rate passes the threshold, a flag is stored that tells every server in that location to start limiting that caller, and requests check only the flag. Once a limit starts, its end time is known, so servers cache it in memory and stop asking [Cloudflare]. The price is a short delay before the limit takes effect. Per-customer limits also matter for fairness: the SRE book describes quotas where only the over-quota customer gets errors while others are unaffected, and client-side throttling, where a client that sees many rejections caps its own traffic so rejected requests do not reach the network [SREOverload]. Without them, the Builders' Library estimates that it might take "on the order of 30 minutes for an operator to be engaged, to figure out what's going on, and to mitigate" one customer's spike [AWSBacklogs]. A limit acts in milliseconds; a person acts in minutes.

## 13. Choosing among them

| If the work is... | And the user... | Use |
|---|---|---|
| A repeated read of slow-changing data | Can accept data a few seconds old | Cache, with a TTL and the write order of section 4 |
| One key read far above what a node can serve | Can accept a second of lag | Replicate the key, short TTL, or serve it at the edge |
| A background effect (email, receipt) | Does not wait | Queue, with a dead-letter queue, an age alarm, and an idempotent consumer |
| A request that must finish in 1 second | Waits | Bounded queue with an estimated-wait limit, or a limit that rejects early |
| A caller sending more than its share | Is one of many | Per-caller rate limit with a burst allowance set on purpose |
| A burst that exceeds capacity for minutes | Waits for a chance to buy | Reject or admit in turns (a waiting room), not an unbounded queue |
| A write that must not be lost | Waits | Do the write synchronously, and fail loudly |

## Worked example

Box Office's hold step serves 400 per second. At the sale, 15,000 requests arrive evenly over 30 seconds. Each client gives up after 5 seconds. Section 10 ran this against four queue policies and found that a bound of 1,600 requests answered 13,600 in time. Now make the backend slow down: for 10 seconds in the middle (from second 10 to second 20), its speed halves to 200 per second, perhaps because of a degraded disk. Compare three admission rules. The depth limit rejects when 1,600 requests are waiting. The head-age limit rejects a new arrival when the oldest waiting request has waited more than 4 seconds. The estimated-wait limit rejects when depth divided by the current service rate exceeds 4 seconds. This is my model, with the same assumptions as section 10:

```python
import collections

def simulate(arrivals, mu, timeout=5.0, max_depth=None, max_age=None, max_wait=None):
    q, t, i = collections.deque(), 0.0, 0
    ok = wasted = rejected = 0
    while i < len(arrivals) or q:
        while i < len(arrivals) and arrivals[i] <= t:
            a = arrivals[i]; i += 1
            if (max_depth is not None and len(q) >= max_depth) or \
               (max_age is not None and q and a - q[0] > max_age) or \
               (max_wait is not None and len(q) / mu(t) > max_wait): rejected += 1
            else: q.append(a)
        if not q: t = arrivals[i]; continue
        a = q.popleft()
        t += 1 / mu(t)                                   # service time at the current speed
        if t - a <= timeout: ok += 1
        else: wasted += 1
    return ok, wasted, rejected

slow = lambda t: 200 if 10 <= t < 20 else 400            # the backend halves its speed for 10 seconds
for name, kw in [("no limit", {}), ("depth limit 1,600", {"max_depth": 1600}),
                 ("head age limit 4 s", {"max_age": 4.0}), ("estimated wait limit 4 s", {"max_wait": 4.0})]:
    for label, mu in (("steady 400/s", lambda t: 400), ("400/s, 200/s from 10 to 20 s", slow)):
        ok, wasted, rejected = simulate(arrivals, mu, **kw)
        print(f"{name:24} {label:30} answered {ok:6,} wasted {wasted:5,} rejected {rejected:5,}")
```

| Admission rule | Steady 400 per second: answered, wasted, rejected | With the 10-second slowdown: answered, wasted, rejected |
|---|---|---|
| None | 9,995, 5,005, 0 | 4,999, 10,001, 0 |
| Depth limit 1,600 | 13,600, 0, 1,400 | 9,398, 2,202, 3,400 |
| Head age limit 4 s | 12,489, 10, 2,501 | 9,163, 1,670, 4,167 |
| Estimated wait limit 4 s | 13,601, 0, 1,399 | 11,601, 0, 3,399 |

Read it in order. With no limit, the slowdown leaves two thirds of the work wasted. With steady service, the depth limit and the estimated-wait limit are the same rule, because 1,600 requests at 400 per second is 4 seconds, and they give the same answer to within one request. When the speed halves, the fixed depth of 1,600 becomes an 8-second wait. The requests already in the queue, and those admitted behind them, finish after their clients left: 2,202 are wasted. The estimated-wait limit shrinks the allowed depth to 800 as soon as the rate drops, rejects about as many at the door (3,399 against 3,400), and wastes nothing, so it answers 2,203 more requests than the depth limit. The head-age limit fares worst here: it reacts only after the oldest request has aged, wastes 1,670, and in steady service oscillates between admitting and refusing, answering 1,111 fewer than the depth limit. The model's honest result is narrow: with a service rate that changes, a rule that uses the current rate beats one that does not. Real service rates are noisy, so measure them over a short window.

## Limits and open questions

**What is established.** The backlog and drain arithmetic, the hit-rate arithmetic, the write-strategy trade-offs, the lease mechanism, the definition of a metastable failure, and the algorithms of the rate limiters are all documented in the sources above. The figures from Facebook (the 17,000 to 1,300 drop in database queries per second, Gutter's 99%) are Facebook's own, from 2013, for their workload. Cloudflare's accuracy figures are theirs, from 2017, on their traffic.

**What is mine.** Every simulation here is mine, and each one is simple: constant service time and evenly spaced arrivals in the queue tests, no retries, one queue; one key, one reader and one writer, atomic steps in the race enumeration; one process, exact clocks, and a single caller in the limiter tests; a Zipf popularity model for the cache. The ranking of queue policies could change with bursty arrivals and variable service times. The gap between "FIFO, skip expired" (13,999) and the bounded queue (13,600) is about 3% and depends on the assumed timeout and limit. What I would defend: an unbounded FIFO that serves expired work performs worst on useful work, and any policy that avoids serving the abandoned wins by a wide margin. What I would not defend: that one of the remaining policies is best in general. The enumeration of interleavings shows where a stale set can occur. It does not prove that a lease closes every race in a real system with several readers, several writers and replicas.

**What is open.** There is no universal threshold at which a queue-based system flips into its slow mode, or at which a cache loss turns metastable. You find yours by load testing, which the SRE book calls "the most important exercise you should conduct" [SRECascade], and the Bronson paper adds that small-scale tests may not show a loop whose strength depends on scale [Metastable]. There is no formula for queue length either. The SRE book says bursty systems "may do better with a queue size based on the current number of threads in use, processing time for each request, and the size and frequency of bursts" [SRECascade]. Measure your bursts, set the bound, and revisit it when traffic changes. A bound set once and never reviewed is the same kind of mistake as a TTL set once and never reviewed.

**Contested.** Leases and deletes leave a short window in which a reader can see an old value. Facebook accepts that on purpose: they treat "the probability of reading transient stale data as a parameter to be tuned" [Memcache]. Whether that is acceptable is a product decision. And whether to prefer backpressure over accepting a backlog depends on the business, as the Amazon order example shows.

**Left for other lectures.** Log-based brokers (ordered partitions, consumer offsets, replay) and driving caches and search indexes from the database's own log are taught in Lecture 9 (sections 2 to 7).

## In practice

**In a code review, for every cached value ask five questions.** What invalidates this key? What is the TTL, and why that number? What happens when the cache is down, and does the backend survive it? Is the value safe to be stale for TTL seconds? Is the number of distinct keys bounded? If a write path updates the cache with a set instead of a delete, or deletes before it writes, ask for the reason. The enumeration in section 4 shows what that costs.

**Test the backend with the cache empty**, at the load of the peak hour. If it fails, the cache is a capacity cache, and it needs a warm-up plan, a read-through fill path, or a replica to take over.

**Metrics to watch.** Hit rate per key family, and alert on its drop, since a change of one point can double the backend load. Eviction rate and memory headroom. For queues, the age of the oldest message (not just depth), the arrival rate against the service rate, DLQ arrivals, and consumer errors. For limiters, requests refused per caller and per rule.

**Every queue consumer must be idempotent.** A dedupe table or an idempotent write attached to each consumer is the standard answer, since the queue may deliver twice (Lecture 2).

**An example of a cache header** for a read that tolerates a few seconds of lag, from section 8 and as my suggestion:

```
Cache-Control: public, max-age=2, stale-while-revalidate=5
```

**Common mistakes at work.** Using a queue to "add capacity" to a synchronous path: it adds delay, not capacity. Setting a queue bound or a TTL once and never revisiting it. Caching a value that also decides an action, such as availability of a seat. Setting a token bucket's burst equal to the whole limit, which doubles the effective limit across a boundary. Letting the dead-letter queue fill with nobody watching it. Putting one limit across all customers, so that the noisiest one fills the queue for everyone.

## Explain it back

<details><summary>Explain to a colleague how a cache entry can stay wrong after the database is updated, and what to do about it.</summary>

A good explanation covers:
- the cache-aside read path (miss, read the database, set) and write path (update the database, delete the key)
- the interleaving: the reader reads the old row, the writer updates and deletes, and the reader sets the old value afterward
- why the window is small but real under load, and why the entry then stays stale until the next write or the TTL
- the order rule (database first, then delete), delete instead of set, and a lease or a version check for the last order
- a TTL as a bound on the damage, not a fix
</details>

<details><summary>Explain why rejecting some requests can increase the number of requests that succeed.</summary>

A good explanation covers:
- work spent on a request whose client has already left is wasted
- an unbounded FIFO serves old requests first, so under overload it serves mostly abandoned ones
- the numbers: 9,995 answered against 13,600 with a bound, with 1,400 turned away at once
- why a depth bound is a guess about time, and what an estimated-wait limit does when the service slows
- the cost: the rejected clients need a clear signal to retry later or leave
</details>

<details><summary>Explain how to choose a rate-limiting algorithm for a public API, and how to run it on many servers.</summary>

A good explanation covers:
- fixed window: cheap, but a caller can send up to twice the limit across a boundary
- sliding log: exact, but it stores a timestamp per request
- sliding counter: two counters, an estimate that assumes even spread in the previous period
- token bucket: a burst allowance that adds to the limit, so choose the burst on purpose
- a shared counter against local limits against asynchronous counting, and what each loses
</details>

<details><summary>Explain what happens to the database when a cache cluster restarts, and how to prepare.</summary>

A good explanation covers:
- backend load equals arrivals times the miss rate, so an empty cache sends everything through
- latency cache against capacity cache, and the test with an empty cache
- the metastable loop: timeouts stop the cache from refilling, so the low hit rate persists
- the defenses: warm slowly, fill from a warm cluster, read-through with a patient timeout, shed load, a small spare pool
- why the hold decision must not depend on the cache
</details>

## Interview questions

<details><summary>Cache-aside, read-through, write-through, or write-behind: which would you use for Box Office, and why?</summary>

**Model answer.** Name the four by who talks to the database and what each costs. Cache-aside means the application fills on a miss and deletes on a write, so it can be stale between a write and the next fill. Read-through moves the loading into the cache. Write-through updates cache and database in one operation, so every write is slower and unread data fills the cache. Write-behind writes later and coalesces updates, but loses acknowledged writes if the node dies. For Box Office: cache-aside with a short TTL for the seat map and event page, no cache in the hold decision, and write-behind only for regenerable data such as view counts.

**Common weak answer.** "Write-through, so the cache is never stale." It ignores the extra write latency and the fact that the database stays the authority for holds. It also does not say what happens on a failure or a race.

**Follow-up.** *When would write-behind be wrong?* When the data cannot be regenerated. A node failure loses the updates since the last flush (114 of 3,000 in the lecture's example), and the database writes must never fail.
</details>

<details><summary>Walk me through a race that leaves a stale value in the cache forever.</summary>

**Model answer.** Cache-aside. The reader misses and reads the database, getting the old value. The writer updates the database and deletes the key, which is empty. The reader then sets the old value. Nothing removes it until the next write or the TTL. Fixes: write the database before the delete, delete instead of set, and use a lease or a version check so a late set is refused. A TTL bounds the damage. A check of all 10 interleavings shows 1 bad order for write-then-delete, 6 for delete-then-write, and 0 with a lease.

**Common weak answer.** "Update the cache on every write." Two writers' updates can reach the cache in the opposite order from their database writes (2 of 6 orders go wrong), so the cache can disagree with the database for good.

**Follow-up.** *Why does Facebook delete instead of set?* A delete is idempotent and correct in either order, and the next reader fills from the database.
</details>

<details><summary>One key gets 100,000 reads per second. What do you do?</summary>

**Model answer.** More cache nodes do not help, because one key lives on one node. Replicate the key across several nodes so reads spread, and send every invalidation to every copy. Add a short TTL, and consider a copy in each application server, accepting that servers may briefly disagree. If the key is a public page, serve it at the edge with a short shared-cache lifetime so most reads never reach you. Coalesce refills so an expiry does not send a herd to the database.

**Common weak answer.** "Shard it." Sharding spreads different keys, not reads of one key.

**Follow-up.** *What does replication cost?* Memory, and every write must invalidate all copies.
</details>

<details><summary>Your queue backlog is 240,000 messages. How long to recover, and what do you do now?</summary>

**Model answer.** Backlog divided by the drain rate, which is the service rate minus the arrival rate. With 400 arriving per second and a service rate of 500, the drain is 100 per second, so 2,400 seconds. With 800, it is 600 seconds. Meanwhile, check how old the oldest message is and whether clients still want the work. Sideline old messages to a separate queue, serve fresh work first, skip work whose deadline has passed, and scale consumers only if downstream systems can take the extra rate.

**Common weak answer.** "Add consumers until it drains." It ignores that downstream systems may not be ready, and that most of the backlog may be work nobody waits for.

**Follow-up.** *Why alarm on age and not depth?* Age is the delay a customer feels. A deep queue of fast work is fine and a shallow one of slow work is not.
</details>

<details><summary>Design a rate limiter.</summary>

**Model answer.** Ask what is limited (caller, key, endpoint), the limit, and whether bursts are allowed. Pick an algorithm: a token bucket gives a burst allowance with two numbers per caller, a sliding counter gives a smooth window with three, and a sliding log is exact but keeps a timestamp per request. Say what a fixed window gets wrong (up to twice the limit across a boundary). For many servers, use a shared counter with an expiry (and an atomic increment), local limits that divide the rate, or asynchronous counting with a flag that servers check. Return 429 with Retry-After.

**Common weak answer.** "Count requests per minute in a map." That is a fixed window on one machine: it allows twice the limit across a boundary and does not work behind a load balancer.

**Follow-up.** *What does dividing the limit across 4 servers cost?* With a skewed spread of load, it admitted 82.7 requests per second against a limit of 100.
</details>

<details><summary>After a cache cluster restart, the database fell over and stayed down even after the cache came back. Why?</summary>

**Model answer.** Backend load is arrivals times the miss rate, so an empty cache can send 10 or 20 times the load to the database. If the application fills the cache and its queries now time out, the cache never fills and the low hit rate keeps the database slow. It is a metastable failure: the trigger is gone and a feedback loop sustains the failure. Recovery needs a cut in load, not waiting. Prevention: test with the cache empty, warm slowly, fill from a warm cluster, shed load, and limit retries.

**Common weak answer.** "The cache was down, so the database got too much traffic." That explains the trigger and not why it stayed down.

**Follow-up.** *How does a read-through cache help?* It can fill with a patient timeout even after the client has given up, so the hit rate climbs.
</details>

## Check yourself

<details><summary>Arrivals are 500 per second and the service rate is 400. How long is the wait for a request that arrives after 20 seconds?</summary>The backlog grows 100 per second, so it holds 2,000 requests at 20 seconds. At 400 per second, the new request waits 2,000 / 400 = 5 seconds. A client with a 5-second timeout is already gone by the time its turn comes.</details>

<details><summary>A cache has a 99% hit rate and it falls to 98%. What happens to the backend load?</summary>The miss share goes from 1% to 2%, so backend load doubles. At a 95% hit rate, a fall to 90% does the same. Alert on hit rate and test the backend with an empty cache.</details>

<details><summary>Why should a write delete the cached key after updating the database, instead of setting the new value?</summary>Two writers' sets can reach the cache in the opposite order from their database writes, leaving the older value. In the enumeration, 2 of 6 orders went wrong with sets and none with deletes. A delete is correct in either order, and the next reader refills from the database. Update the database first, because deleting first leaves a window for a reader to refill with the old row.</details>

<details><summary>A fixed-window limiter allows 100 requests per 10 seconds. How many can a caller send in a 10-second span?</summary>Up to 200: 100 at the end of one window and 100 at the start of the next. A sliding log held the limit at 100, the sliding counter let 150 through in the same test, and a token bucket with a burst of 100 let 199 through.</details>

<details><summary>The backend halves its speed. Why does an estimated-wait limit beat a fixed depth limit?</summary>A depth of 1,600 is a 4-second wait at 400 per second and an 8-second wait at 200 per second. The depth limit keeps admitting work that will finish after the client leaves (2,202 wasted in the example). The estimated-wait limit divides the depth by the current rate, so it shrinks the allowed depth at once and wasted nothing.</details>

## References
