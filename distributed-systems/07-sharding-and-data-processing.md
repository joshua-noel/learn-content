---
format: 2
course: distributed-systems
order: 7
slug: sharding-and-data-processing
title: Sharding and data processing
promise: Choose how to split data and work across machines, predict the cost of a request that fans out, and explain how a map, shuffle and reduce job survives crashes, stragglers and retries.
visibility: public
video: false
minutes: 36
objectives:
  - Compare hash and range sharding by where a stream of rising keys lands and how many shards a range query touches.
  - Compute the chance that a request fanning out to k shards meets a slow one, and say what hedging buys and costs.
  - Trace a MapReduce job through its map, shuffle and reduce stages, and say which state lives where.
  - Explain why re-executing tasks gives the same output when functions are deterministic and the output commit is atomic, and what breaks when they are not.
  - Say what a combiner, a partition function and backup tasks each fix, and what skew each leaves.
prerequisites: [partitioning-replication-consistency, rpc-and-retries, distributed-transactions]
sources:
  - { id: MapReduce, title: "Dean and Ghemawat, MapReduce: Simplified Data Processing on Large Clusters (OSDI 2004)", url: "https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf", used_for: "the programming model; the execution overview; master data structures; worker and master failure; semantics with deterministic and nondeterministic functions; backup tasks; partitioning function; combiner; side effects; the paper's own measurements" }
  - { id: TailAtScale, title: "Dean and Barroso, The Tail at Scale (Communications of the ACM 56(2), February 2013)", url: "https://cacm.acm.org/research/the-tail-at-scale/", used_for: "fan-out amplifies rare slow responses; hedged requests; micro-partitions; selective replication" }
  - { id: MongoRanged, title: "MongoDB 8.0 manual: Ranged Sharding (read 2026-11-25)", url: "https://www.mongodb.com/docs/v8.0/core/ranged-sharding/", used_for: "ranged sharding is the default; contiguous ranges; shard key traits; the balancer migrates ranges; resharding since 5.0" }
  - { id: MongoHashed, title: "MongoDB 8.0 manual: Hashed Sharding (read 2026-11-25)", url: "https://www.mongodb.com/docs/v8.0/core/hashed-sharding/", used_for: "hashed shard keys spread monotonic keys; the cost is broadcast operations for range queries; equality matches are targeted" }
  - { id: Spanner, title: "Corbett et al., Spanner: Google's Globally-Distributed Database (OSDI 2012)", url: "https://www.usenix.org/system/files/conference/osdi12/osdi12-final-16.pdf", used_for: "directories as the unit of placement and movement; movedir moves data in the background and finishes with a transaction" }
checked: 2026-11-25
---

## In brief

Suppose a company has a billion invoices to add up by customer. One clerk cannot do it. So the work is cut into piles. Each clerk takes a pile, adds up the invoices for every customer in it, and writes one card per customer. The cards are then sorted into boxes, one box for each range of customers, so that every card for the same customer lands in the same box. A second set of clerks each take one box and add up the cards in it. That is the whole idea of **sharding** (cutting the data into pieces held by different machines) and of a **map, shuffle and reduce** job (cutting the work into pieces that run where the data is, then regrouping the results by key).

Two questions decide whether this works at scale. How do you decide which box a key goes in, so that no box is overloaded and a question about many keys does not have to visit every box? And what happens when a clerk falls ill halfway, or works ten times slower than the others, or the same pile is accidentally counted twice?

The answers in this lecture are concrete. For sharding: the rule for choosing a box (hash or range) trades even load against cheap range queries. A request that must wait for many boxes meets the slowest one far more often than any single box suggests. For data processing: a crashed clerk's work can simply be done again, if the work is deterministic and the finished result is stored in one atomic step.

Where the analogy breaks: clerks in an office finish a card and hand it over. In a cluster, a finished intermediate result lives on the worker's own disk, so when that worker dies, the finished work dies with it.

## 1. What sharding is for, and what it costs

A single database server has a ceiling on storage, on writes per second and on memory. **Sharding**, or partitioning, removes the ceiling by giving each machine a **shard**: a subset of the rows chosen by a rule applied to a **shard key**. Something must then answer the question "which machine holds key $k$?". That is the **shard map**: either a function (hash the key and take it modulo the number of shards) or a table of ranges or slots that a router consults.

The earlier lecture on partitioning showed the basics: hash-mod-$N$ moves most keys when $N$ changes, and consistent hashing moves only the new node's share. This lecture assumes that and asks what happens in operation. Which key do you shard by, how do hot keys behave, how do you move data while clients are running, and what does a query across shards cost?

Sharding buys capacity and parallelism. It costs three things, and the rest of the first half of this lecture is about them.

- **Cross-shard work.** An operation touching two shards needs either a distributed transaction (lecture 6) or a design that avoids it.
- **Fan-out.** A query that must ask many shards is as slow as the slowest answer.
- **Imbalance.** Shards are balanced by key count, but load follows traffic. One shard can be hot while others idle.

I name the system and version whenever a behavior belongs to one product: MongoDB 8.0 and Spanner for sharding, the MapReduce paper for data processing. Other products or versions may differ.

## 2. Hash or range: the first decision

There are two ways to turn a key into a shard. **Hash sharding** hashes the key and uses the result. **Range sharding** divides the sorted key space into contiguous ranges and gives each range to a shard. MongoDB's manual describes both. Range-based sharding divides data "into contiguous ranges determined by the shard key values", so that "documents with 'close' shard key values are likely to be in the same chunk or shard", which makes "efficient queries where reads target documents within a contiguous range"; it is the default in MongoDB 8.0 when nothing else is configured [MongoRanged]. Hashed sharding "provides a more even data distribution across the sharded cluster at the cost of reducing" targeted operations: documents with close key values "are unlikely to be on the same chunk or shard", so a ranged query is more likely to become a broadcast to every shard, while an equality match can still go to one shard [MongoHashed].

The same manual names the classic failure of range sharding. With a monotonically increasing key, "the chunk with an upper bound of MaxKey receives the majority incoming writes", which "restricts insert operations to the single shard containing this chunk" [MongoHashed]. That is the lecture's first experiment. I ran it with 8 shards and 100,000 ids that rise with time. The shard function for hashing is `crc32(key) mod 8`, with CRC-32 chosen because, unlike Python's built-in `hash`, it gives the same answer in every run.

```python
import bisect, random, zlib
from collections import Counter

SHARDS, KEYS = 8, 100_000
shard_of_hash = lambda key: zlib.crc32(str(key).encode()) % SHARDS            # hash sharding (crc32 is stable across runs, unlike Python's hash())
bounds = [KEYS * i // SHARDS for i in range(1, SHARDS)]                       # range sharding: 8 contiguous ranges of the key space
shard_of_range = lambda key: bisect.bisect_right(bounds, key)

print(f"{SHARDS} shards, ids 0..{KEYS - 1}. Share of the LAST 10,000 inserts (ids rise with time) that each shard receives:")
for name, f in (("hash ", shard_of_hash), ("range", shard_of_range)):
    c = Counter(f(k) for k in range(KEYS - 10_000, KEYS))
    print(f"  {name}:", " ".join(f"{c.get(s, 0) / 100:5.1f}%" for s in range(SHARDS)))

span = 100                                                                     # a range query for 100 consecutive ids
for name, f in (("hash ", shard_of_hash), ("range", shard_of_range)):
    touched = [len({f(k) for k in range(start, start + span)}) for start in range(0, KEYS - span, 997)]
    print(f"  range query of {span} consecutive ids on {name} sharding: shards touched, mean {sum(touched) / len(touched):.2f}, max {max(touched)}")

# Skewed reads: key i is requested with probability proportional to 1 / i (a Zipf law, exponent 1) over 10,000 keys.
rnd = random.Random(7)
N_KEYS, REQUESTS = 10_000, 200_000
weights = [1 / (i + 1) for i in range(N_KEYS)]
reqs = rnd.choices(range(N_KEYS), weights, k=REQUESTS)
top_share = Counter(reqs)[0] / REQUESTS
print(f"\nskewed reads: the single hottest key gets {top_share * 100:.1f}% of {REQUESTS:,} requests")
for n in (8, 64, 512):
    load = Counter(zlib.crc32(str(k).encode()) % n for k in reqs)
    print(f"  {n:3d} shards: busiest shard takes {max(load.values()) / REQUESTS * 100:5.1f}% of requests (a perfect split would be {100 / n:5.2f}%)")

# Slots: many more small partitions than machines. A key maps to a slot by hash; a small table maps slots to machines.
SLOTS = 1024
table = {s: s % 4 for s in range(SLOTS)}                                       # 4 machines own 256 slots each
slot_of = lambda key: zlib.crc32(str(key).encode()) % SLOTS
before = {k: table[slot_of(k)] for k in range(KEYS)}
load = Counter(table.values())
moved_slots = []
while load[4] < SLOTS // 5:                                                    # a 5th machine joins: take a slot from the fullest machine until it owns 1/5
    donor = max(load, key=lambda m: load[m] if m != 4 else -1)
    s = next(s for s in range(SLOTS) if table[s] == donor)
    table[s] = 4; load[donor] -= 1; load[4] += 1; moved_slots.append(s)
after = {k: table[slot_of(k)] for k in range(KEYS)}
moved = sum(before[k] != after[k] for k in range(KEYS))
print(f"\nslot table, 4 -> 5 machines: {len(moved_slots)} of {SLOTS} slots moved; {moved / KEYS * 100:.1f}% of keys changed owner; loads {sorted(load.values())}")
mod_moved = sum(zlib.crc32(str(k).encode()) % 4 != zlib.crc32(str(k).encode()) % 5 for k in range(KEYS))
print(f"hash(key) mod N, 4 -> 5 machines: {mod_moved / KEYS * 100:.1f}% of keys changed owner")
```

Output:

```text
8 shards, ids 0..99999. Share of the LAST 10,000 inserts (ids rise with time) that each shard receives:
  hash :  12.5%  12.5%  12.5%  12.5%  12.5%  12.5%  12.5%  12.5%
  range:   0.0%   0.0%   0.0%   0.0%   0.0%   0.0%   0.0% 100.0%
  range query of 100 consecutive ids on hash  sharding: shards touched, mean 8.00, max 8
  range query of 100 consecutive ids on range sharding: shards touched, mean 1.01, max 2

skewed reads: the single hottest key gets 10.2% of 200,000 requests
    8 shards: busiest shard takes  19.1% of requests (a perfect split would be 12.50%)
   64 shards: busiest shard takes  11.8% of requests (a perfect split would be  1.56%)
  512 shards: busiest shard takes  10.3% of requests (a perfect split would be  0.20%)

slot table, 4 -> 5 machines: 204 of 1024 slots moved; 19.9% of keys changed owner; loads [204, 205, 205, 205, 205]
hash(key) mod N, 4 -> 5 machines: 80.1% of keys changed owner
```

The first two output lines show the writes. Of the last 10,000 inserts, hash sharding gives every shard 12.5%. Range sharding sends 100.0% to the last shard, because the newest ids are always in the last range. Seven shards sit idle and one takes everything, however many shards you add. The next two lines show the price of hashing. A query for 100 consecutive ids touches 8.00 of 8 shards under hash sharding, and 1.01 under range sharding (it is 2 only when the range straddles a boundary).

![[diagram: 07-shard-schemes | Where the newest inserts land, and how many shards a range query touches, under hash and range sharding. My experiment: 8 shards, 100,000 rising ids.]]

Neither is right in general. If the workload reads recent time ranges, such as "the last hour of events", range sharding on time makes those reads cheap and the writes hot. MongoDB's documentation mentions a middle path: compound hashed sharding "also supports shard keys with a hashed prefix for resolving data distribution issues related to monotonically increasing fields" [MongoHashed]. The shard key is the most consequential design decision in a sharded system. Since MongoDB 5.0 a collection can be resharded by changing its shard key [MongoRanged], which is possible and moves the data.

## 3. Skew: when balanced keys are not balanced load

Hashing balances the number of keys, not the number of requests. If one key is hot, its shard is hot, whatever the hash. The second experiment draws 200,000 reads over 10,000 keys, where key $i$ is requested with probability proportional to $1/(i+1)$, a Zipf law with exponent 1. Real access patterns are often skewed this way, though I chose this exponent for illustration.

In the output above, the hottest key alone receives 10.2% of all requests. With 8 shards the busiest takes 19.1% (a perfect split is 12.5%). With 64 shards it takes 11.8% where a perfect split would be 1.56%. With 512 shards it takes 10.3%. Adding shards drives the busiest shard's share toward the share of the hottest key, and no further. A hot key is a floor, set by one key, that no partitioning of keys can lower.

What lowers it is not more shards but treating the key differently. The Tail at Scale paper names two techniques from Google's systems. **Selective replication** detects or predicts the items that cause imbalance and creates extra replicas of just those, so load spreads without moving partitions. And **micro-partitions** make many more partitions than machines, so that load balancing means moving one small partition from one machine to another [TailAtScale]. The point of the first is the choice of what to replicate: the few hot items, not everything.

> **Common mistake.** Answering a hot shard by adding shards. If one key carries 10% of the traffic, the busiest shard stays at least that busy at any shard count. Cache that key, replicate it, split it into several keys that are summed on read, or give it its own shard.

## 4. Moving data: small slices, moved in the background

Resizing a cluster means moving data, and how much depends on the unit of movement. The earlier lecture measured it for hash-mod-$N$. In the experiment above, going from 4 to 5 machines changes the owner of 80.1% of the keys under `hash(key) mod N`. The third experiment uses a **slot table**: 1,024 slots, a key maps to a slot by hash, and a small table maps each slot to a machine. A fifth machine takes slots from the fullest machines until it owns a fifth. That moved 204 of 1,024 slots, and 19.9% of the keys, which is the new machine's fair share and no more. The loads came out at 204 to 205 slots each.

The Tail at Scale paper describes this in Google's systems: with an average of, say, 20 partitions per machine, load can be shed in roughly 5% increments and in 1/20th of the time it would take with one partition per machine, and recovery is faster too, "since many machines pick up one unit of work when a machine failure occurs" [TailAtScale]. The MapReduce paper makes the same choice for tasks (section 7) [MapReduce].

Moving a slice while clients keep using it is the hard part. Spanner's unit of placement is the **directory**, a set of contiguous keys with a common prefix, and "directories can be moved while client operations are ongoing". The background task `movedir` "is not implemented as a single transaction, so as to avoid blocking ongoing reads and writes on a bulky data move". It registers that a move has started and copies in the background; "when it has moved all but a nominal amount of the data, it uses a transaction to atomically move that nominal amount and update the metadata for the two Paxos groups" [Spanner]. This is lecture 6 in miniature: do the bulky copy outside any lock, and spend the atomic commit on the small final step that flips ownership.

## 5. Fan-out: a request is as slow as its slowest shard

A query that needs data from many shards, such as a search over an index split into pieces, or a "scatter-gather" read, asks them all in parallel and waits for the answers. The Tail at Scale paper states the consequence: "variability in the latency distribution of individual components is magnified at the service level". Its example: if each server typically answers in 10 ms but has a 99th-percentile latency of one second, a request handled by one such server is slow one time in 100, but a request that must collect answers from 100 such servers in parallel is slow 63% of the time; and with one in 10,000 requests slow per server and 2,000 servers, "almost one in five" requests exceed one second [TailAtScale].

The arithmetic is short. If each of $k$ shards is independently slow with probability $p$, then a request that waits for all of them is slow with probability $1 - (1 - p)^k$. I checked it by simulation and added the paper's remedy, **hedged requests**: if the first copy has not answered after some time, send a second copy to another replica and take whichever answers first. My model, with my assumptions, is a shard that answers in a median of 10 ms, except that 1% of the time it takes 1,000 ms; a hedge is sent at 20 ms.

```python
import math, random

# One shard answers in a lognormal time (median 10 ms) except in 1% of requests, when it takes 1,000 ms (a hiccup: a log compaction,
# a garbage collection, a busy neighbor). The numbers 10 ms, 1% and 1 s are my assumptions; they follow the example in Dean and Barroso, "The Tail at Scale".
P_SLOW, SLOW_MS, N = 0.01, 1000.0, 100_000

def shard_ms(rnd):
    return SLOW_MS if rnd.random() < P_SLOW else rnd.lognormvariate(math.log(10), 0.3)

pct = lambda xs, p: sorted(xs)[int(len(xs) * p) - 1]
print(f"{'shards asked':>13s} {'P(at least one slow), exact':>28s} {'simulated':>10s} {'p50':>7s} {'p99':>8s}   with a hedge after 20 ms: {'P(slow)':>8s} {'p99':>7s} {'extra requests':>15s}")
for k in (1, 10, 100):
    rnd = random.Random(k)
    plain = [max(shard_ms(rnd) for _ in range(k)) for _ in range(N)]
    rnd = random.Random(k)
    hedges = 0
    hed = []
    for _ in range(N):
        worst = 0.0
        for _ in range(k):
            first = shard_ms(rnd)
            if first > 20.0: hedges += 1
            worst = max(worst, first if first <= 20.0 else min(first, 20.0 + shard_ms(rnd)))
        hed.append(worst)
    exact = 1 - (1 - P_SLOW) ** k
    print(f"{k:13d} {exact * 100:27.1f}% {sum(x >= SLOW_MS for x in plain) / N * 100:9.1f}% {pct(plain, .5):6.1f}ms {pct(plain, .99):7.1f}ms"
          f"   {'':24s} {sum(x >= SLOW_MS for x in hed) / N * 100:7.2f}% {pct(hed, .99):6.1f}ms {hedges / (N * k) * 100:13.1f}%")
```

Output:

```text
 shards asked  P(at least one slow), exact  simulated     p50      p99   with a hedge after 20 ms:  P(slow)     p99  extra requests
            1                         1.0%       1.0%   10.0ms  1000.0ms                               0.01%   26.6ms           2.1%
           10                         9.6%       9.5%   16.0ms  1000.0ms                               0.10%   34.9ms           2.0%
          100                        63.4%      63.5% 1000.0ms  1000.0ms                               0.93%   46.4ms           2.0%
```

With one shard, 1.0% of requests are slow. With 10 shards, 9.6% by formula and 9.5% simulated. With 100 shards, 63.4% and 63.5%, the paper's figure, and the median of the whole request is itself the slow value. With a hedge after 20 ms the slow share falls to 0.01%, 0.10% and 0.93%, and the 99th percentile for 100 shards drops from 1,000 ms to 46.4 ms, for about 2.0% more requests. The hedge works because slowness is not tied to the request. The technique "is effective only when the phenomena that causes variability does not tend to simultaneously affect multiple request replicas" [TailAtScale].

![[diagram: 07-fanout | Share of requests that wait for at least one slow shard, with and without a second copy after 20 ms. My simulation.]]

The paper also gives a measured case: reading 1,000 keys from a Bigtable table spread over 100 servers, a hedged request after a 10 ms delay "reduces the 99.9th-percentile latency for retrieving all 1,000 values from 1,800ms to 74ms while sending just 2% more requests" [TailAtScale]. Hedging is for reads and for operations that are safe to repeat, as lecture 2 warned.

This is why the shard key choice in section 2 matters for latency and not just load. A query that includes the shard key goes to one shard, and one shard's tail is 1%. A query that does not goes to all of them, and the tail is whatever $1 - (1 - p)^k$ says.

## 6. From sharded storage to sharded computation

Sharding answers where data lives. Processing data that does not fit on one machine asks a related question: where does the computation run, and how do partial results meet? The MapReduce paper's answer is a programming model. The user writes two functions. A **map** function "processes a key/value pair to generate a set of intermediate key/value pairs", and a **reduce** function "merges all intermediate values associated with the same intermediate key" [MapReduce]. The run-time system "takes care of the details of partitioning the input data, scheduling the program's execution across a set of machines, handling machine failures, and managing the required inter-machine communication".

The paper's types make the shape exact: $\text{map}: (k_1, v_1) \to \text{list}(k_2, v_2)$ and $\text{reduce}: (k_2, \text{list}(v_2)) \to \text{list}(v_2)$. The input keys come from one domain, the intermediate keys from another. The paper's example is counting word occurrences. The map function reads a document and emits `(word, "1")` for each word. The reduce function receives a word and the list of its counts and adds them [MapReduce]. Other examples in the paper show the model's reach: distributed grep (reduce is the identity), URL access counts, a reverse web-link graph, an inverted index, and distributed sort.

The step in the middle is the one that gives MapReduce its power and its cost. Between map and reduce, every intermediate pair must reach the reduce task responsible for its key. This regrouping by key is the **shuffle**. In effect it is a repartition of the data by a new key, the same operation as moving a row to the shard that owns its key. Everything the first half of this lecture said about partition functions applies to it. The paper's default is `hash(key) mod R`, with $R$ the number of reduce tasks, and it lets the user supply another: for example `hash(Hostname(urlkey)) mod R` puts all URLs of one host in one output file [MapReduce]. A custom partition function is the shard key of a job.

## 7. How a job runs

The execution overview in the paper has a fixed shape (see the diagram). The input is split into $M$ pieces of typically 16 to 64 MB. One copy of the program is the **master**; the rest are workers. There are $M$ map tasks and $R$ reduce tasks. A worker given a map task reads its split, runs the map function, and buffers the intermediate pairs in memory. Periodically it writes them to its **local disk**, "partitioned into $R$ regions by the partitioning function", and tells the master where they are. When a reduce worker is told those locations, it "uses remote procedure calls to read the buffered data from the local disks of the map workers", sorts everything by key (with an external sort if it does not fit in memory), and calls the reduce function for each key. Its output is appended to a final output file for that reduce partition [MapReduce].

![[diagram: 07-mapreduce-flow | One MapReduce job. Intermediate data lives on map workers' local disks. Output goes to a shared file system.]]

Three details of the design matter for what follows.

**The master holds the bookkeeping, and only that.** For every map and reduce task it records the state (idle, in-progress or completed) and, for non-idle tasks, the worker. For each completed map task it stores the locations and sizes of its $R$ intermediate regions. The master makes $O(M + R)$ scheduling decisions and keeps $O(M \times R)$ state [MapReduce].

**Intermediate data lives on the map worker's local disk, final output in a shared file system.** That asymmetry is deliberate: intermediate data is bulky and temporary, so writing it to a replicated file system would be expensive. It is also the root of the fault-tolerance rules in the next section.

**Many small tasks.** The paper says $M$ and $R$ should be "much larger than the number of worker machines", because that improves load balancing and speeds recovery. It often uses $M = 200{,}000$ and $R = 5{,}000$ with 2,000 workers [MapReduce]. The worked example at the end computes what that implies: about one gigabyte of master state and about 100 map tasks per worker.

## 8. Failure: run it again

Everything in section 7 happens on machines that fail. The paper's fault-tolerance rules are short and worth knowing exactly.

The master pings every worker and marks a silent one failed. "Any map tasks completed by the worker are reset back to their initial idle state", and any task in progress on it is reset too. Then comes the asymmetry: "Completed map tasks are re-executed on a failure because their output is stored on the local disk(s) of the failed machine and is therefore inaccessible. Completed reduce tasks do not need to be re-executed since their output is stored in a global file system." Reduce workers that have not yet read the lost data read it from the new execution [MapReduce]. In one run, network maintenance made groups of 80 machines unreachable for several minutes, and the master "simply re-executed the work done by the unreachable worker machines" [MapReduce]. The master itself is a single process: "given that there is only a single master, its failure is unlikely; therefore our current implementation aborts the MapReduce computation if the master fails", and clients can retry [MapReduce].

Why is re-execution safe? The paper gives the condition. "When the user-supplied map and reduce operators are deterministic functions of their input values, our distributed implementation produces the same output as would have been produced by a non-faulting sequential execution of the entire program." And the mechanism: "We rely on atomic commits of map and reduce task outputs." A task writes to private temporary files. When a map task completes, the worker tells the master the names of its $R$ files, and "if the master receives a completion message for an already completed map task, it ignores the message." When a reduce task completes, the worker "atomically renames its temporary output file to the final output file". If the same reduce task ran on several machines, several renames happen, and "we rely on the atomic rename operation provided by the underlying file system to guarantee that the final file system state contains just the data produced by one execution" [MapReduce].

This reuses lectures 2 and 6. Re-running a task is at-least-once execution. The master ignoring a second completion, and the rename keeping one file, are the dedup of lecture 2: the task identity is the request ID. The rename is the atomic commit of lecture 6, made cheap by being one operation on one file system. I built a miniature: 12 map tasks, 8 reduce tasks and 4 workers, in time steps. A worker may die in a step (it loses its task and its local disk, and a fresh one takes its place), or the master may lose contact with a live worker and reset its tasks while the worker carries on, one step late. It follows the paper's rules: the master resets all of a lost worker's map tasks, ignores a second completion report, and the first reduce output wins.

```python
"""A tiny MapReduce master and workers, run in ticks. It follows the paper's rules (Dean and Ghemawat, OSDI 2004, section 3):
map output lives on the worker's LOCAL disk, reduce output goes to the shared file system by an atomic rename that the first
finisher wins, the master ignores a second completion report, and when a worker is lost the master resets ALL its map tasks."""
import random, zlib
from collections import Counter

M, R, W = 12, 8, 4                         # map tasks, reduce tasks, workers: one task per worker per tick
VOCAB, WORDS_PER_SPLIT = 40, 300
rnd0 = random.Random(5)
WEIGHTS = [1 / (i + 1) for i in range(VOCAB)]                                   # word frequencies follow Zipf's law, as in the paper's word count
SPLITS = [rnd0.choices([f"w{i}" for i in range(VOCAB)], WEIGHTS, k=WORDS_PER_SPLIT) for _ in range(M)]
partition = lambda key: zlib.crc32(key.encode()) % R                            # hash(key) mod R, with a hash that is stable across runs

def sequential():                                                               # the reference: one machine, no failures
    c = Counter(w for s in SPLITS for w in s)
    c["__total__"] = sum(c.values())
    return dict(c)

def map_fn(m, rng, nondeterministic):
    """Emit (word, 1) and (__total__, 1) for every word. The nondeterministic version drops 10% of the words, differently on every execution."""
    out = [[] for _ in range(R)]
    for w in SPLITS[m]:
        if nondeterministic and rng.random() < 0.1:
            continue
        out[partition(w)].append((w, 1)); out[partition("__total__")].append(("__total__", 1))
    return out

def run(seed, q=0.0, z=0.0, nondeterministic=False, gantt=False):
    """q: chance per worker per tick that the worker dies (it loses its task and its local disk, a fresh one starts next tick).
    z: chance per worker per tick that the master LOSES CONTACT with a live worker, resets its tasks, and the worker carries on."""
    rnd = random.Random(seed)
    state = {("map", i): "idle" for i in range(M)} | {("reduce", i): "idle" for i in range(R)}
    where, disk, running, stall = {}, [dict() for _ in range(W)], [None] * W, [0] * W   # where[m] = (worker, buckets): the master's table
    output, ignored, executions, rows = {}, 0, Counter(), [[] for _ in range(W)]
    for tick in range(1000):
        if len(output) == R: break
        for w in range(W):                                                       # the master hands out work
            if running[w]: rows[w].append("~~"); continue                        # a worker the master lost contact with is still busy
            idle_maps = [i for i in range(M) if state[("map", i)] == "idle"]
            idle_reduces = [i for i in range(R) if state[("reduce", i)] == "idle"]
            if idle_maps:
                i = idle_maps[0]; state[("map", i)] = "running"
                running[w] = ("map", i, map_fn(i, random.Random(f"{seed}-{i}-{executions[('map', i)]}"), nondeterministic))
            elif idle_reduces and all(state[("map", i)] == "done" for i in range(M)):
                i = idle_reduces[0]; state[("reduce", i)] = "running"
                data = [kv for m in range(M) for kv in where[m][1][i]]            # the reduce worker reads the map outputs now
                running[w] = ("reduce", i, data)
            if running[w]: executions[running[w][:2]] += 1
            rows[w].append(f"{'M' if running[w] and running[w][0] == 'map' else 'R'}{running[w][1]}" if running[w] else "--")
        for w in range(W):                                                       # failures, in the middle of the tick
            dead = rnd.random() < q
            lost = dead or rnd.random() < z
            if dead and running[w]: rows[w][-1] += "!"
            if lost:
                for m in range(M):                                               # all map tasks that worker completed go back to idle
                    if state[("map", m)] == "done" and where[m][0] == w: state[("map", m)] = "idle"
                if running[w] and state[running[w][:2]] == "running":
                    state[running[w][:2]] = "idle"                               # the master gives up on the task ...
                if running[w] and not dead:
                    stall[w] = 1                                                 # ... but the live worker keeps running it, one tick late: a "zombie"
            if dead:
                running[w] = None; disk[w].clear()                               # a dead worker loses its task and its local disk
        for w in range(W):                                                       # completions at the end of the tick
            if not running[w]: continue
            if stall[w]: stall[w] -= 1; continue
            kind, i, payload = running[w]; running[w] = None
            if kind == "map":
                if state[("map", i)] == "done": ignored += 1                     # a second completion report: the master ignores it
                else: state[("map", i)] = "done"; where[i] = (w, payload); disk[w][i] = payload
            else:
                result = Counter()
                for k, v in payload: result[k] += v
                if i in output: ignored += 1                                     # the atomic rename: the first finisher's file stays
                else: output[i] = dict(result)
                state[("reduce", i)] = "done"
    final = {k: v for r in range(R) for k, v in output.get(r, {}).items()}
    return dict(final=final, ticks=tick, map_runs=sum(executions[("map", i)] for i in range(M)),
                reduce_runs=sum(executions[("reduce", i)] for i in range(R)), ignored=ignored, rows=rows)

if __name__ == "__main__":
    want = sequential()
    print(f"{M} map tasks, {R} reduce tasks, {W} workers, {sum(len(s) for s in SPLITS)} words; sequential count of 'w0' = {want['w0']}")
    base = run(0)
    print(f"no failures: {base['ticks']} ticks, {base['map_runs']} map runs, {base['reduce_runs']} reduce runs, same as sequential: {base['final'] == want}")

    r = run(1, 0.08)
    print(f"\none run with worker deaths (seed 1, q = 0.08). Mn = map task n, Rn = reduce task n, '!' = the worker died that tick: its task and every map output on its disk are lost")
    print("tick  " + " ".join(f"{t:<4d}" for t in range(r["ticks"])))
    for w, row in enumerate(r["rows"]):
        print(f"w{w}    " + " ".join(f"{c:<4s}" for c in row))
    print(f"{r['ticks']} ticks, {r['map_runs']} map runs (12 needed), {r['reduce_runs']} reduce runs (8 needed), same as sequential: {r['final'] == want}")

    print("\ndeterministic functions, 300 seeds per row: does the output equal the sequential run?")
    print(f"{'worker dies q':>14s} {'contact lost z':>15s} {'identical':>10s} {'mean ticks':>11s} {'mean map runs':>14s} {'mean reduce runs':>17s} {'mean ignored':>13s}")
    for q, z in ((0.0, 0.0), (0.02, 0.0), (0.05, 0.0), (0.10, 0.0), (0.0, 0.10), (0.05, 0.10)):
        runs = [run(s, q, z) for s in range(300)]
        same = sum(r["final"] == want for r in runs)
        mean = lambda key: sum(r[key] for r in runs) / len(runs)
        print(f"{q:14.2f} {z:15.2f} {same:7d}/300 {mean('ticks'):11.1f} {mean('map_runs'):14.1f} {mean('reduce_runs'):17.1f} {mean('ignored'):13.2f}")

    print("\nnondeterministic map (drops about 10% of words, differently on each execution), q = 0.05, 300 seeds:")
    def consistent(final): return sum(v for k, v in final.items() if k != "__total__") == final["__total__"]
    bad = sum(not consistent(run(s, 0.05, 0.0, True)["final"]) for s in range(300))
    redone = sum(run(s, 0.05, 0.0, True)["map_runs"] > M for s in range(300))
    print(f"  {redone} of 300 runs re-executed at least one map task; in {bad} of them the per-word counts do not add up to __total__")
    base_bad = sum(not consistent(run(s, 0.0, 0.0, True)["final"]) for s in range(300))
    print(f"  with no failures, runs whose counts do not add up: {base_bad}")
```

Output:

```text
12 map tasks, 8 reduce tasks, 4 workers, 3600 words; sequential count of 'w0' = 838
no failures: 5 ticks, 12 map runs, 8 reduce runs, same as sequential: True

one run with worker deaths (seed 1, q = 0.08). Mn = map task n, Rn = reduce task n, '!' = the worker died that tick: its task and every map output on its disk are lost
tick  0    1    2    3    4    5    6    7   
w0    M0   M4   M8   M2   R0   M10  R2   R7  
w1    M1   M5   M9   M6   R1   --   R4   --  
w2    M2   M6   M10! M10  R2!  --   R5   --  
w3    M3   M7   M11  --   R3   --   R6   --  
8 ticks, 16 map runs (12 needed), 9 reduce runs (8 needed), same as sequential: True

deterministic functions, 300 seeds per row: does the output equal the sequential run?
 worker dies q  contact lost z  identical  mean ticks  mean map runs  mean reduce runs  mean ignored
          0.00            0.00     300/300         5.0           12.0               8.0          0.00
          0.02            0.00     300/300         5.6           13.0               8.2          0.00
          0.05            0.00     300/300         6.6           15.1               8.4          0.00
          0.10            0.00     300/300         8.5           20.0               8.9          0.00
          0.00            0.10     300/300         7.6           17.8               8.1          1.22
          0.05            0.10     300/300        10.4           24.9               8.6          1.42

nondeterministic map (drops about 10% of words, differently on each execution), q = 0.05, 300 seeds:
  205 of 300 runs re-executed at least one map task; in 90 of them the per-word counts do not add up to __total__
  with no failures, runs whose counts do not add up: 0
```

![[diagram: 07-reexecution | The run printed above. Worker 2 dies twice. Tasks outlined in the highlight color ran again.]]

Read the schedule. Worker 2 died in step 2: its task M10 was lost, and so were its finished M2 and M6, which had to run again in step 3. In step 4 it died again, losing R2 and the freshly finished M10. In my model no reduce task starts until every map output exists, so in step 5 only M10 ran and three workers waited. (The paper's reduce workers may fetch earlier, but cannot call the reduce function before they have read all the data.) In all, 16 map runs happened for 12 map tasks and 9 reduce runs for 8, and the output equals the sequential result. The table is the experiment at scale: in 300 seeded runs per row the output was identical to the sequential run every time, including with the master losing contact with live workers, where the "mean ignored" column shows second completion reports being discarded (1.22 per run with $z = 0.10$). Failures cost time and repeated work: with $q = 0.10$ the job took 8.5 steps instead of 5.0 and ran 20.0 map tasks instead of 12.

## 9. When re-execution is not safe

The guarantee has two conditions, and each can be broken. The first is determinism. The paper says what happens without it: "In the presence of non-deterministic operators, the output of a particular reduce task R1 is equivalent to the output for R1 produced by a sequential execution of the non-deterministic program. However, the output for a different reduce task R2 may correspond to the output for R2 produced by a different sequential execution." The reason is that $e(R_1)$ may have read the output of one execution of map task $M$, and $e(R_2)$ the output of a different one [MapReduce].

The last block of the program demonstrates it. Each map task also emits a `__total__` record per word, so the per-word counts must add up to the total. The nondeterministic mapper drops about 10% of the words, differently on every execution. With no failures it is consistent, since every map task runs once: 0 broken runs. With the worker death rate $q = 0.05$, 205 of 300 runs re-executed at least one map task, and in 90 of them the counts do not add up. The reducer for `__total__` read one execution of a map task and the reducers for the words read another. No single reducer's output is wrong in isolation; the job's outputs together are inconsistent. A deterministic version of the same job never produced a mismatch.

The second condition is that output is committed atomically. The paper is explicit about the limit: a task's side effects must be atomic and idempotent, and typically the application "writes to a temporary file and atomically renames this file once it has been fully generated". Then: "We do not provide support for atomic two-phase commits of multiple output files produced by a single task. Therefore, tasks that produce multiple output files with cross-file consistency requirements should be deterministic" [MapReduce]. This is lecture 6 in one sentence. Rename gives atomic commit of one file. Several files that must agree would need a distributed commit, which the system does not provide, and so the escape is determinism: if re-execution always writes the same bytes, a duplicate is harmless.

## 10. Stragglers: the last tasks decide the finish time

A job finishes when its last task finishes. The paper calls a machine that takes unusually long on one of the last few tasks a **straggler**. Causes include a bad disk whose read speed fell from 30 MB/s to 1 MB/s, competing tasks on the same machine, and a bug that disabled processor caches and slowed a machine by more than a factor of 100 [MapReduce]. The remedy is **backup tasks**: "when a MapReduce operation is close to completion, the master schedules backup executions of the remaining in-progress tasks. The task is marked as completed whenever either the primary or the backup execution completes". It "typically increases the computational resources used by the operation by no more than a few percent", and "the sort program described in Section 5.3 takes 44% longer to complete when the backup task mechanism is disabled" [MapReduce]. In that run all but 5 reduce tasks had finished after 960 seconds, and the stragglers took 300 seconds more: 1,283 seconds instead of 891.

Backup tasks are safe for the reason of section 8: the first completion wins, and a duplicate is ignored. I simulated the policy with my assumptions: 1,000 tasks on 100 workers, a median task time of 10 s with a lognormal spread, and a share of workers that run 10 times slower for the whole job. Workers pull tasks; once none are waiting, an idle worker starts a second copy of the longest-running task that has none, and the loser is canceled.

```python
import heapq, math, random

TASKS, WORKERS = 1000, 100
SLOWDOWN = 10                      # a straggling machine runs everything 10 times slower (the paper's bad disk: 30 MB/s down to 1 MB/s is 30 times)

def makespan(seed, p_slow, backups):
    """Workers pull tasks. A task takes a lognormal time (median 10 s). With p_slow a worker is a straggler for the whole job.
    With backups, once no task is waiting, an idle worker starts a second copy of the longest-running task that has none."""
    rnd = random.Random(seed)
    factor = [SLOWDOWN if rnd.random() < p_slow else 1 for _ in range(WORKERS)]
    duration = lambda w: rnd.lognormvariate(math.log(10), 0.3) * factor[w]
    waiting, done = list(range(TASKS)), set()
    running = {}                                   # task -> list of (finish time, worker)
    started = {}                                   # task -> first start time
    events, copies = [], 0                         # heap of (finish time, worker, task)
    def assign(w, now):
        nonlocal copies
        if waiting:
            t = waiting.pop(); started[t] = now; running[t] = []
        elif backups:
            cands = [t for t in running if len(running[t]) == 1 and t not in done]
            if not cands: return
            t = min(cands, key=lambda t: started[t])
        else:
            return
        end = now + duration(w); running[t].append((end, w)); copies += 1
        heapq.heappush(events, (end, w, t))
    for w in range(WORKERS): assign(w, 0.0)
    now, canceled = 0.0, set()
    while len(done) < TASKS:
        now, w, t = heapq.heappop(events)
        if (w, t) in canceled: continue               # this copy was canceled when the other copy finished
        done.add(t)
        for _, other in running[t]:                    # the other copy, if any, is canceled and its worker is free
            if other != w: canceled.add((other, t)); assign(other, now)
        assign(w, now)
    return now, copies

print(f"{TASKS} tasks, {WORKERS} workers, median task 10 s, a straggler is {SLOWDOWN}x slower. Mean over 200 seeds (my simulation).")
print(f"{'straggler share':>16s} {'no backups':>11s} {'backups':>9s} {'saved':>7s} {'extra copies run':>17s}")
for p in (0.0, 0.01, 0.03, 0.10):
    a = [makespan(s, p, False) for s in range(200)]
    b = [makespan(s, p, True) for s in range(200)]
    ma, mb = sum(x[0] for x in a) / 200, sum(x[0] for x in b) / 200
    extra = sum(x[1] for x in b) / 200 - TASKS
    print(f"{p * 100:15.0f}% {ma:10.1f}s {mb:8.1f}s {(1 - mb / ma) * 100:6.1f}% {extra:12.1f} ({extra / TASKS * 100:.1f}%)")
```

Output:

```text
1000 tasks, 100 workers, median task 10 s, a straggler is 10x slower. Mean over 200 seeds (my simulation).
 straggler share  no backups   backups   saved  extra copies run
              0%      116.8s    114.3s    2.2%         82.8 (8.3%)
              1%      154.5s    115.6s   25.1%         82.1 (8.2%)
              3%      190.2s    118.9s   37.5%         81.2 (8.1%)
             10%      237.5s    131.1s   44.8%         76.3 (7.6%)
```

![[diagram: 07-stragglers | Mean time to finish 1,000 tasks with and without backup copies. My simulation, 200 runs per bar.]]

With no stragglers, backups change little (116.8 s against 114.3 s). With 1% of workers slow: 154.5 s without backups, 115.6 s with, a 25.1% saving. With 3% slow, 37.5%. With 10% slow, 44.8%, and with backups the job (131.1 s) is nearly as fast as with no stragglers. The cost is about 8% extra task copies, because idle workers launch a copy for most of the last 100 tasks. They run on workers that would otherwise idle, but they are real load on a shared cluster, which is why the paper tuned its mechanism to add a few percent. My 44.8% is not a reproduction of the paper's 44%: the setups differ.

## 11. Skew in the reduce phase: partition function and combiner

Shuffle load follows the key distribution, so a hot key is a hot reducer, exactly as in section 3. The word-count example has the problem built in. The paper says word frequencies "tend to follow a Zipf distribution", so each map task "will produce hundreds or thousands of records of the form <the, 1>", all sent to a single reduce task [MapReduce]. The fix is the **combiner**: an optional function that does partial merging inside the map worker before the data crosses the network. It needs the reduce function to be commutative and associative, as addition is. "Typically the same code is used to implement both the combiner and the reduce functions", the difference being where the output goes [MapReduce].

I measured the effect on 40 map tasks of 25,000 words each, words drawn with probability proportional to $1/(i+1)$ over a vocabulary of 5,000.

```python
import random, zlib
from collections import Counter

SPLITS, WORDS, VOCAB = 40, 25_000, 5_000            # 40 map tasks of 25,000 words each; word i is drawn with probability proportional to 1/(i+1)
rnd = random.Random(11)
weights = [1 / (i + 1) for i in range(VOCAB)]
splits = [rnd.choices(range(VOCAB), weights, k=WORDS) for _ in range(SPLITS)]
total = SPLITS * WORDS
reducer_of = lambda word, r: zlib.crc32(str(word).encode()) % r

top = Counter(w for s in splits for w in s).most_common(1)[0]
print(f"{total:,} words, {VOCAB:,} distinct; the most common word is {top[0]} with {top[1]:,} occurrences = {top[1] / total * 100:.1f}% of the input")

for r in (8, 64):
    for combiner in (False, True):
        load = Counter()
        for s in splits:
            if combiner:
                for word, n in Counter(s).items():          # the combiner adds up each word inside the map task before the shuffle
                    load[reducer_of(word, r)] += 1
            else:
                for word in s:                              # no combiner: one (word, 1) record per occurrence crosses the network
                    load[reducer_of(word, r)] += 1
        shuffled = sum(load.values())
        print(f"R = {r:2d}, combiner {'on ' if combiner else 'off'}: {shuffled:9,} records shuffled; busiest reducer gets {max(load.values()):8,} = {max(load.values()) / (shuffled / r):.2f} x the mean")

hot_reducer = reducer_of(top[0], 8)
print(f"R = 8: the reducer that owns word {top[0]} is reducer {hot_reducer}; without a combiner it receives {top[1]:,} records for that one word, with one it receives at most {SPLITS}")
```

Output:

```text
1,000,000 words, 5,000 distinct; the most common word is 0 with 109,669 occurrences = 11.0% of the input
R =  8, combiner off: 1,000,000 records shuffled; busiest reducer gets  195,909 = 1.57 x the mean
R =  8, combiner on :   140,098 records shuffled; busiest reducer gets   17,566 = 1.00 x the mean
R = 64, combiner off: 1,000,000 records shuffled; busiest reducer gets  126,013 = 8.06 x the mean
R = 64, combiner on :   140,098 records shuffled; busiest reducer gets    2,349 = 1.07 x the mean
R = 8: the reducer that owns word 0 is reducer 1; without a combiner it receives 109,669 records for that one word, with one it receives at most 40
```

The most common word is 11.0% of the input. Without a combiner, 1,000,000 records cross the network, and with 8 reducers the busiest receives 1.57 times the mean. With a combiner only 140,098 records are shuffled, a reduction to 14%, and the busiest reducer is within 1.00 times the mean. With 64 reducers the imbalance without a combiner is much worse: the busiest reducer gets 8.06 times the mean, because it owns the hot word, and no number of reducers lowers a hot key's load (section 3 again). With a combiner it is 1.07. The reducer that owns the hottest word receives 109,669 records for it without a combiner and at most 40 with one, one per map task. When the reduction is not associative, a combiner is impossible, and the fix is to change the key: split a hot key into several keys by adding a salt, and merge their partial results in a second step.

## 12. Stages: jobs that feed jobs

Real pipelines have several stages. The paper notes that the $R$ output files of one job are often passed "as input to another MapReduce call", or used by another distributed application that can read input partitioned into multiple files [MapReduce]. That gives stage boundaries a precise meaning: a stage is finished when all its output files exist, and the next stage starts from them.

A few design rules follow from the sections above. They are my synthesis, not claims from the paper. First, a stage's output must be **committed atomically**, so a downstream stage never reads partial files: write under a temporary name and rename, as the paper's tasks do. Second, a stage must be **safe to run again** as a whole, because the paper's master aborts the job on its own failure and leaves retry to the client [MapReduce]. A rerun that overwrites the same output with the same bytes is safe. A rerun that appends is not. Third, know where the barriers are. Inside a job, the reduce function cannot run until all the map output has been read, so one slow map task delays every reducer; between jobs, the stage boundary is a barrier as well, so stragglers matter twice. Fourth, record in an external place which stages have committed, so that a restarted orchestrator resumes instead of redoing everything. It is the saga idea from lecture 6 applied to batch work: a sequence of local commits with a record of progress, where the compensation is usually "run it again".

## Worked example

The numbers of the MapReduce paper's typical job, computed, followed by the two measurements the paper reports, recomputed from its own figures.

```python
# Arithmetic from the MapReduce paper (Dean and Ghemawat, OSDI 2004) and from the fan-out example of "The Tail at Scale".
M, R, WORKERS = 200_000, 5_000, 2_000            # the paper: "we often perform MapReduce computations with M = 200,000 and R = 5,000, using 2,000 worker machines"
BYTES_PER_PAIR = 1                                # the paper: "approximately one byte of data per map task/reduce task pair"
print(f"master state: {M:,} x {R:,} pairs x {BYTES_PER_PAIR} byte = {M * R * BYTES_PER_PAIR / 1e9:.1f} GB")
print(f"intermediate regions on local disks: {M * R:,}; map tasks per worker: {M / WORKERS:.0f}; reduce tasks per worker: {R / WORKERS:.1f}")

# One worker dies after finishing all of its map tasks. Who redoes them?
lost = M / WORKERS
print(f"one worker dies: about {lost:.0f} finished map tasks are lost; spread over the other {WORKERS - 1:,} workers that is {lost / (WORKERS - 1):.3f} tasks each")

# The paper's machine-failure experiment (section 5.5): 200 of 1,746 workers killed several minutes into a sort.
killed, total, normal_s, with_failures_s = 200, 1746, 891, 933
print(f"killing {killed} of {total} workers = {killed / total * 100:.1f}% of the cluster: {with_failures_s} s against {normal_s} s = {(with_failures_s / normal_s - 1) * 100:.1f}% longer (the paper says 5%)")
no_backup_s = 1283
print(f"sort without backup tasks: {no_backup_s} s against {normal_s} s = {(no_backup_s / normal_s - 1) * 100:.1f}% longer (the paper says 44%)")

# Fan-out: if each of k servers is slow with probability p, a request that waits for all of them is slow with probability 1 - (1 - p)^k.
for p, k in ((0.01, 1), (0.01, 100), (0.0001, 2000)):
    print(f"p = {p:<7} k = {k:5d}: P(at least one slow) = {1 - (1 - p) ** k:.3f}")
```

Output:

```text
master state: 200,000 x 5,000 pairs x 1 byte = 1.0 GB
intermediate regions on local disks: 1,000,000,000; map tasks per worker: 100; reduce tasks per worker: 2.5
one worker dies: about 100 finished map tasks are lost; spread over the other 1,999 workers that is 0.050 tasks each
killing 200 of 1746 workers = 11.5% of the cluster: 933 s against 891 s = 4.7% longer (the paper says 5%)
sort without backup tasks: 1283 s against 891 s = 44.0% longer (the paper says 44%)
p = 0.01    k =     1: P(at least one slow) = 0.010
p = 0.01    k =   100: P(at least one slow) = 0.634
p = 0.0001  k =  2000: P(at least one slow) = 0.181
```

1. **Master state.** With $M = 200{,}000$ map tasks and $R = 5{,}000$ reduce tasks, the master keeps one byte per map-reduce pair: $200{,}000 \times 5{,}000 = 10^9$ bytes, 1.0 GB. That is why the paper says $M$ and $R$ have "practical bounds".
2. **Intermediate regions.** Each map task writes $R$ regions, so $10^9$ regions exist on local disks, about 100 map tasks and 2.5 reduce tasks per worker with 2,000 workers.
3. **One worker dies.** About 100 finished map tasks are lost. Spread over the other 1,999 workers, that is about 0.05 tasks each: recovery is a small wave of work, not a long single-machine rerun. This is the benefit of many small tasks.
4. **The paper's failure run.** Killing 200 of 1,746 workers, 11.5% of the cluster, took 933 s against 891 s: 4.7% longer, which the paper rounds to 5%.
5. **The paper's backup run.** Without backup tasks, 1,283 s against 891 s: exactly 44.0% longer.
6. **Fan-out.** $1 - 0.99^{100} = 0.634$, the 63% in the paper. For $p = 0.0001$ and $k = 2000$ it is 0.181, "almost one in five".

The lesson: with many small tasks a dead worker's loss is a small parallel recovery, and backup tasks cost a few percent while their absence cost 44%.

## Limits and open questions

**What is established.** The design of MapReduce, its failure rules, its semantics for deterministic and nondeterministic functions, the backup-task measurement and the machine-failure measurement come from one paper, written about Google's clusters in 2003 and 2004, with 2 to 4 GB of memory per machine and 100 Mb/s to 1 Gb/s networks. The 44% and the 5% are single measurements of one sort program there. Section 5's hedging numbers come from a Google benchmark described in the Tail at Scale paper. The sharding behaviors cited come from MongoDB 8.0's manual and from Spanner's 2012 paper, and may differ in other versions.

**What is mine.** Every simulation: the shard experiments (crc32, 8 shards, Zipf exponent 1), the fan-out model (a 1% chance of a 1,000 ms hiccup), the miniature MapReduce (one task per step, one kind of failure model), the straggler model (10 times slower, 1,000 tasks). They show mechanisms and their direction. They do not predict your cluster. In particular, the straggler model makes every slow worker slow for the whole job and every task cost the same on every worker, and real stragglers vary in time.

**Not covered.** Later systems that replaced MapReduce's disk-based shuffle with in-memory or pipelined designs, and streaming systems that process unbounded data. I did not open sources for them, and they change the fault-tolerance story (for example, what has to be recomputed when intermediate data is not on disk). The paper's skipping of bad records, its ordering guarantee and its status pages are also left out.

**Open.** How to pick the number of tasks $M$ and $R$: the paper gives a rule of thumb (much larger than the number of workers, with tasks of 16 to 64 MB). The right value depends on your master's capacity, your shuffle's overhead per task and your skew. And how to detect a hot key early enough to act. Both are tuning problems, with no formula.

## In practice

**Choose the shard key from the queries, not from the data.** List the queries by frequency. The key should make the common ones target one shard, and it should not rise with time. If it must, put a hashed or high-cardinality field first.

**Watch the shard that is busiest, not the average.** Per-shard request rate, storage and p99 latency, and the ratio of the busiest to the mean. In section 3, adding shards did not move the busiest shard's share below the hot key's 10.2%. An alert on that ratio finds a hot key before an outage does.

**Know your fan-out.** In a review, for every request, ask how many shards it touches. A query without the shard key is a broadcast, and its tail is $1 - (1 - p)^k$. If $k$ is large, consider hedged requests for reads, with a hedge delay near the 95th percentile of a single call, which the paper says limits the extra load to about 5% [TailAtScale]. Do not hedge writes unless they are idempotent.

**Make tasks idempotent.** Whether it is a batch job or a queue consumer: the output of a retried task should replace, not add to, the earlier output. Write to a temporary location and rename. Give each task an identity and let the coordinator accept the first completion only. A retried task that appends to a shared table is the double charge of lecture 2.

**Keep tasks deterministic, or isolate what is not.** No clock reads, no random numbers without a fixed seed, no iteration over unordered collections whose order changes the output, no network calls in the middle of a map. If something must be non-deterministic, make sure that no two outputs of the job need to agree with each other.

**Use a combiner, and watch reducer skew.** Compare the largest reducer's input with the mean. A ratio far above 1 is a hot key; a combiner or a salted key are the first fixes.

## Explain it back

<details><summary>Explain to a colleague why a rising key is a bad range-shard key, and what you would use.</summary>

A good explanation covers:
- Range shards own contiguous slices, so the newest key always falls in the last slice.
- All inserts then go to one shard while the others idle, regardless of the number of shards.
- In my experiment 100.0% of the last 10,000 inserts went to one of 8 shards under range sharding, and 12.5% each under hashing.
- Hashing fixes the writes and costs range queries, which become broadcasts: 8.00 of 8 shards touched against 1.01.
- A compound key with a spreading prefix, or hashing the key when range queries are not needed, are the usual answers.
</details>

<details><summary>Explain why a request that fans out to 100 shards is slow far more often than any shard.</summary>

A good explanation covers:
- The request must wait for all of the answers, so it is as slow as the slowest.
- If each shard is slow with probability $p$, the request is slow with probability $1-(1-p)^k$.
- For $p = 1\%$ and $k = 100$ that is 63.4%, so the median request is slow.
- A hedged request, a second copy sent after a short delay, cut it to 0.93% at the cost of about 2% more requests in my model.
- Hedging works only when slowness is independent across replicas, and is safe only for reads and idempotent work.
</details>

<details><summary>Explain what happens in a MapReduce job when a worker dies after finishing some map tasks.</summary>

A good explanation covers:
- The master notices by pings and resets the worker's in-progress tasks and all its completed map tasks to idle.
- The completed map outputs lived on the dead worker's local disk, so they are gone and must be recomputed.
- Completed reduce tasks are not redone, since their output is in the shared file system.
- Reduce workers that had not yet read the lost data are told the new location.
- No reduce function can run until every map output has been read, so the re-executed map tasks delay the whole reduce phase.
</details>

<details><summary>Explain why re-executing a task gives the same final output, and when it does not.</summary>

A good explanation covers:
- Deterministic functions give the same bytes on every execution.
- Output is committed atomically: the master accepts the first completion of a map task and ignores later ones; reduce output is renamed into place, and the first rename wins.
- If the functions are nondeterministic, two reduce tasks may read different executions of the same map task, and the outputs no longer agree with each other.
- Multiple output files that must agree need a distributed commit, which the paper does not provide.
- My experiment: 90 of 205 runs with re-executions were inconsistent with a nondeterministic mapper, and none with a deterministic one.
</details>

## Interview questions

<details><summary>Warm-up: What is the difference between hash sharding and range sharding?</summary>

**Model answer.** Hash sharding applies a hash to the key and uses the result to choose the shard, which spreads keys evenly and spreads rising keys over all shards, but scatters neighbors, so a range query must visit every shard. Range sharding gives each shard a contiguous interval of the sorted key space, which makes range queries cheap and lets neighbors live together, but a key that rises with time sends all new writes to the last range.

**Common weak answer.** "Hash is faster." Speed is not the difference. The difference is where neighbors and new keys land.

**Follow-up.** Which would you pick for an event log read mostly by "the last hour"? Range on time, if write rate is low enough for one shard, or a compound key that spreads writes across tenants and keeps time ordered within each. Hashing the timestamp makes every recent-hour query a broadcast.
</details>

<details><summary>Adding shards did not fix a hot shard. Why?</summary>

**Model answer.** One key carries a large share of the traffic, and a key lives on one shard whatever the number of shards. In my experiment the hottest key had 10.2% of requests, and the busiest shard stayed at 10.3% with 512 shards. The fix is to treat the key: cache it, replicate it, split it into several keys that are summed on read, or give it its own shard.

**Common weak answer.** "Use a better hash function." The hash is balancing keys fine; the imbalance is in the traffic per key.

**Follow-up.** How would you detect it? Per-shard request rate against the mean, and the share of the top few keys.
</details>

<details><summary>A request fans out to 50 shards, each with a 99th-percentile latency of 800 ms. What can you say about the request?</summary>

**Model answer.** If slowness is independent, the chance that at least one of 50 shards is above its own 99th percentile is $1 - 0.99^{50} = 39.5\%$, so about two in five requests will see a shard slower than 800 ms, and the request's own 99th percentile is well beyond the shard's. Remedies: hedged requests after about the shard's 95th percentile, fewer shards per request (a better key), and good-enough partial results where the product allows them.

**Common weak answer.** "The p99 will be 800 ms." That treats the request as one shard. The slowest of 50 decides.

**Follow-up.** When is a hedge unsafe? For operations that are not idempotent, because both copies may run.
</details>

<details><summary>Describe how MapReduce handles a worker failure.</summary>

**Model answer.** The master pings workers and marks a silent one failed. It resets the worker's in-progress tasks and all of its completed map tasks to idle, because map output is on the local disk of the dead worker. Completed reduce tasks are kept, since their output is in the shared file system. Reduce workers that have not read the lost data are pointed to the re-executed map task. The master itself is not replicated in the paper; if it fails, the job is aborted and the client retries.

**Common weak answer.** "It restarts the failed task." That misses that completed map tasks are redone too, which is the point of the design.

**Follow-up.** Why not write the intermediate data to the shared file system? It is bulky and temporary, so replicated writes would be expensive; the cost is recomputation after a failure.
</details>

<details><summary>Hard: a word count job's reduce phase takes ten times longer than the map phase. Where do you look, and what do you change?</summary>

**Model answer.** Look at the input size of each reduce task, since a hot key makes one reducer's partition far bigger than the mean. Then at the bytes shuffled. If the reduce function is associative, add a combiner so each map task sends one record per key; in my run that cut the shuffle to 14% and brought the busiest of 8 reducers from 1.57 to 1.00 times the mean. If the function cannot be pre-merged, salt the hot key into several keys and merge their partial results in a second step. More reducers alone do not help, since one key still lands on one reducer (8.06 times the mean at 64 reducers in my run). Check for stragglers last: a few slow reduce tasks look like skew in the tail of the job.

**Common weak answer.** "Add more reducers." One hot key goes to one reducer regardless.

**Follow-up.** How do you tell skew from a straggler? Skew has one big partition on a healthy machine, and the same partition is slow on every rerun. A straggler is a normal partition on a slow machine, and a backup copy finishes it fast.
</details>

## Check yourself

<details><summary>In the experiment, what share of the last 10,000 inserts did the busiest shard get under hash sharding and under range sharding?</summary>Under hash sharding every one of the 8 shards got 12.5%. Under range sharding one shard got 100.0%, because ids rise with time and the newest ids always belong to the last range.</details>

<details><summary>If each of 100 shards is slow in 1% of requests, how often does a request that waits for all of them meet a slow one?</summary>$1 - 0.99^{100} = 63.4\%$, and the simulation gave 63.5%. A single shard gives 1%. A hedge after 20 ms in my model brought it to 0.93%.</details>

<details><summary>Why are a dead worker's completed map tasks re-executed, but its completed reduce tasks are not?</summary>Map output sits on the worker's local disk and disappears with it, so reducers that still need it cannot read it. Reduce output is written to the shared file system, which survives the worker.</details>

<details><summary>What two things make re-executing a MapReduce task safe?</summary>The functions are deterministic, so every execution produces the same data, and outputs are committed atomically: the master ignores a second completion report for a map task, and a reduce task's output is renamed into place so that the file holds one execution's data.</details>

<details><summary>What did the combiner change in the skew experiment?</summary>It cut the records shuffled from 1,000,000 to 140,098, and brought the busiest of 8 reducers from 1.57 times the mean to 1.00 times, because each map task sent at most one record per word.</details>

## References
