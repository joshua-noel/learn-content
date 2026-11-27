---
format: 2
course: system-design
order: 5
slug: partitioning-replication-consistency
title: Partitioning, replication, and consistency
promise: Decide how to split data across machines, how to move it and find it, how many copies to keep, and what a reader is allowed to see when copies disagree or a network link fails.
visibility: public
video: false
minutes: 48
objectives:
  - Compare hash-mod-N, consistent hashing, and a fixed number of partitions by the share of keys that move when a node is added, and say what each costs.
  - Say how a client finds the right shard and what happens when its map is stale, and choose a shard key from the workload with three remedies for a hot partition.
  - Explain how a query on a non-key attribute runs across shards with a local index and with a global index, and what each costs.
  - Compute whether a read quorum and a write quorum overlap, and explain why overlap alone does not make reads linearizable.
  - Predict which side of a network partition keeps serving, and state the choice in CAP and PACELC terms.
prerequisites:
  - data-models-transaction-boundaries
  - caches-queues-backpressure
sources:
  - { id: Raft, title: "Ongaro and Ousterhout, In Search of an Understandable Consensus Algorithm (extended version)", url: "https://raft.github.io/raft.pdf", used_for: "the majority quorum and its failure tolerance" }
  - { id: SREConsensus, title: "Google SRE book, Chapter 23: Managing Critical State: Distributed Consensus for Reliability", url: "https://sre.google/sre-book/managing-critical-state/", used_for: "CAP statement, split-brain case studies, 2f+1 replicas, failure domains, adding a sixth replica, quorums at a distance" }
  - { id: MIT5840, title: "MIT 6.5840 (2026) schedule, with lecture notes: Lecture 8 Consistency and Linearizability, Lecture 12 Spanner", url: "https://pdos.csail.mit.edu/6.824/schedule.html", used_for: "definition of linearizability; Spanner replicas and external consistency" }
  - { id: MITZooKeeper, title: "MIT 6.5840 (2026) Lecture 9 notes: ZooKeeper", url: "https://pdos.csail.mit.edu/6.824/notes/l-zookeeper.txt", used_for: "a coordination service used for configuration and for helping servers find each other" }
  - { id: MITMemcache, title: "MIT 6.5840 (2026) Lecture 16 notes: Scaling Memcache at Facebook", url: "https://pdos.csail.mit.edu/6.824/notes/l-memcached.txt", used_for: "a central configuration manager tells clients how to hash" }
  - { id: Memcache, title: "Nishtala et al., Scaling Memcache at Facebook (NSDI 2013)", url: "https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf", used_for: "a client library or a standalone routing proxy (mcrouter)" }
  - { id: Dynamo, title: "DeCandia et al., Dynamo: Amazon's Highly Available Key-value Store (SOSP 2007)", url: "https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf", used_for: "consistent hashing, virtual nodes, N R W quorums, sloppy quorum, vector clocks, last write wins" }
  - { id: Abadi, title: "Abadi, Consistency Tradeoffs in Modern Distributed Database System Design (IEEE Computer, February 2012)", url: "https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf", used_for: "the three ways to replicate; the consistency and latency trade-off; PACELC; quorums are not enough for linearizability" }
  - { id: RedisCluster, title: "Redis Cluster specification (redis.io, opened 25 November 2026)", url: "https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/", used_for: "16,384 hash slots, moving slots to add or remove nodes, MOVED redirection and the client slot map" }
  - { id: ESIndex, title: "Elasticsearch Reference, Index modules: index.number_of_shards (opened 25 November 2026)", url: "https://www.elastic.co/guide/en/elasticsearch/reference/current/index-modules.html", used_for: "the number of primary shards is set at index creation" }
  - { id: ESRouting, title: "Elasticsearch Reference, _routing field (opened 25 November 2026)", url: "https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-routing-field.html", used_for: "hash(_routing) modulo the number of shards; custom routing avoids fanning a search out to all shards" }
  - { id: DynamoGSI, title: "Amazon DynamoDB Developer Guide: Global secondary indexes (opened 25 November 2026)", url: "https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html", used_for: "a global index is updated asynchronously and is eventually consistent" }
  - { id: DynamoLSI, title: "Amazon DynamoDB Developer Guide: Local secondary indexes (opened 25 November 2026)", url: "https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/LSI.html", used_for: "a local index is organized by the same partition key as the base table" }
  - { id: DynamoSharding, title: "Amazon DynamoDB Developer Guide: Using write sharding to distribute workloads evenly (opened 25 November 2026)", url: "https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-sharding.html", used_for: "random suffixes on a hot key, and the cost of reading all of them" }
  - { id: DeanNumbers, title: "Jeff Dean, Designs, Lessons and Advice from Building Large Distributed Systems (LADIS 2009 keynote), slide Numbers Everyone Should Know", url: "https://www.cs.cornell.edu/projects/ladis2009/talks/dean-keynote-ladis2009.pdf", used_for: "reference latencies (2009 figures): a round trip within a datacenter and California to the Netherlands" }
checked: 2026-11-25
---
## In brief

Imagine a library with branches in five towns.

One branch cannot hold every book, so each branch holds a share. Which branch holds which book? You need a rule that everyone can follow without asking. A good rule also survives a change: if a sixth town opens a branch, you do not want to move almost every book. And readers need a way to find the right branch, even if the rule changed since they last looked.

Now a popular book. You keep copies in three branches, so that a flood or a fire in one town does not lose it. A new problem appears. When the due date on that book changes, three branch catalogs must agree. If you update one and a reader checks another, the reader sees the old date.

You can say a change counts only after two of the three branches have written it down. Then any reader who asks two branches sees at least one up-to-date card. This is slower, since you wait for two. And if two branches lose their phone lines, you cannot change anything. Or you can let each branch change its own card at once and sort out the differences later. That is fast and always available. It also means two branches might each lend the last copy to a different person.

Every system that keeps copies in several places picks a point on this line, and nothing makes the choice for you. **Partitioning** splits the data by key. **Replication** keeps copies. A **quorum** is the common way to make copies agree. This lecture covers each, and what a reader may see.

Where the analogy breaks: library staff can walk between branches and see whether a branch is closed. Computers can only send messages. When a message gets no reply, they cannot tell a broken branch from a slow phone line. Most of the hard design is about acting safely while not knowing which it is.

## 1. Locating data by key

To find a seat, the system must map its key to a machine. The simplest rule is to hash the key and take it modulo the number of machines. It spreads keys evenly, and it breaks when the number changes. The code below uses 100,000 keys named `seat-0` to `seat-99999` and nodes named `node0` to `node4`. Going from 4 machines to 5 changes the owner of 80.1% of the keys.

**Consistent hashing** avoids this. The Dynamo paper describes it: the output of a hash function is treated as a ring, each node gets a position on the ring, and a key belongs to the first node found walking clockwise from the key's position. A node joining or leaving "only affects its immediate neighbors" [Dynamo]. A lookup is a binary search over the sorted positions, wrapping around.

```python
import bisect, hashlib

def h(s): return int(hashlib.sha256(s.encode()).hexdigest()[:12], 16)

def ring(nodes, vnodes):
    points = sorted((h(f"{n}#{v}"), n) for n in nodes for v in range(vnodes))
    hashes = [p[0] for p in points]
    def owner(key):
        return points[bisect.bisect(hashes, h(key)) % len(points)][1]
    return owner

keys = [f"seat-{i}" for i in range(100_000)]
four, five = [f"node{i}" for i in range(4)], [f"node{i}" for i in range(5)]

def moved(old, new): return sum(old(k) != new(k) for k in keys) / len(keys)
def spread(owner, nodes):                      # busiest and quietest node, as multiples of the mean load
    load = {n: 0 for n in nodes}
    for k in keys: load[owner(k)] += 1
    mean = len(keys) / len(nodes)
    return max(load.values()) / mean, min(load.values()) / mean

mod = lambda nodes: (lambda key: nodes[h(key) % len(nodes)])
print(f"hash mod N: {moved(mod(four), mod(five)):.1%} of keys move when a fifth node joins")
for vn in (1, 100):
    hi, lo = spread(ring(five, vn), five)
    print(f"ring, {vn:>3} points per node: {moved(ring(four, vn), ring(five, vn)):.1%} move; busiest {hi:.2f}x, quietest {lo:.2f}x the mean")
```

It prints 80.1% for hash mod N. With one position per node, the ring moved 10.8% of the keys, and the busiest node held 2.18 times the mean load while the quietest held 0.29 times. Random positions leave uneven arcs. Dynamo's answer is to give each node many positions, called virtual nodes. With 100 positions per node, 22.1% of the keys moved, close to the new node's fair share of 20%, and the load ranged from 0.91 to 1.10 times the mean. The exact figure depends on where the points fall: with other node names the same test has given 20.0%. Dynamo lists the benefits of virtual nodes: when a node fails, its load is "evenly dispersed across the remaining available nodes", and the number of virtual nodes per machine can be adjusted for its capacity [Dynamo].

Hash partitioning has a cost that follows from its definition. The hash scatters neighboring keys, so a range query such as "all seats in row 7" must visit every partition. If you need ranges, partition by key range, and then handle hot ranges by splitting them (section 4).

## 2. Rebalancing with a fixed number of partitions

The ring is not the only fix for the reshuffle problem, and it is not the one most systems use. A simpler one is to fix the number of partitions, large and well above the number of nodes, and keep a table from partition to node. A key's partition never changes. Adding a node means moving whole partitions to it and updating the table.

Redis Cluster is the plain example. Its key space is "split into 16384 slots", the slot of a key is `CRC16(key) mod 16384`, and each master node handles a subset of the slots. Adding or removing a node is "abstracted into the same operation: moving a hash slot from one node to another", and so is rebalancing [RedisCluster]. Elasticsearch fixes the count too: the number of primary shards of an index "can only be set at index creation time", and a document goes to the shard `hash(_routing) % number_of_shards` [ESIndex] [ESRouting]. Here is the idea with 1,024 partitions on 4 nodes, and a fifth node joining:

```python
import hashlib
def h(s): return int(hashlib.sha256(s.encode()).hexdigest()[:12], 16)
keys = [f"seat-{i}" for i in range(100_000)]

P = 1024                                                  # the partition count is fixed for the life of the system
partition = lambda key: h(key) % P                        # a key never changes partition
table = {p: f"node{p % 4}" for p in range(P)}             # partition -> node, 256 partitions on each of 4 nodes

def add_node(table, new):
    nodes = sorted(set(table.values()))
    target = P // (len(nodes) + 1)                         # fair share of the new node
    new_table, taken = dict(table), 0
    for n in nodes:                                        # each node gives up its excess partitions
        give = sum(v == n for v in table.values()) - (P - target) // len(nodes)
        for p in [p for p, v in table.items() if v == n][:max(give, 0)]:
            if taken < target: new_table[p] = new; taken += 1
    return new_table

after = add_node(table, "node4")
moved_partitions = sum(table[p] != after[p] for p in range(P))
moved_keys = sum(table[partition(k)] != after[partition(k)] for k in keys)
loads = [sum(v == n for v in after.values()) for n in sorted(set(after.values()))]
print(f"{moved_partitions} of {P} partitions move ({moved_partitions / P:.1%}); {moved_keys / len(keys):.1%} of keys; partitions per node afterward {loads}")
```

It prints that 204 of 1,024 partitions move (19.9%), the same 19.9% of keys, and that the partitions end up as 205, 205, 205, 205 and 204 per node. The move is exactly the new node's share, because the unit of movement is a whole partition, and the table says where each one is.

![[diagram: 05-ring-vs-mod | Adding a fifth node moves most keys under hash-mod-N, and about the new node's share under a ring with many points and under a fixed set of partitions.]]

The trade-offs run both ways. A fixed count is easy to reason about and to move, because a partition is a unit that can be copied, throttled and verified. The cost is the count itself. Too few partitions cap the cluster, since a partition cannot be split across nodes; Redis Cluster's 16,384 slots set "an upper limit for the cluster size" [RedisCluster]. Too many raise the overhead of tracking them. The ring needs no table but gives you less control over what moves and where. Both approaches have to copy data and keep serving while they do. Redis moves a slot by moving the keys that hash into it, which is why the spec says a slot is "just a set of keys" [RedisCluster].

## 3. Routing: how a client finds the shard

Someone must know which node owns a partition, and clients need to find out. The sources show four arrangements.

- **The client holds the map.** A Redis Cluster client computes the slot of a key and sends the request to the node it believes owns the slot. If the guess is wrong, the node replies `-MOVED 3999 127.0.0.1:6381`, naming the slot and the node that can serve it. The client "should try to memorize" the answer, or refresh its whole map when it sees a redirection, since "it is likely multiple slots were reconfigured rather than just one". In a stable cluster, clients reach the right node directly, "without redirections, proxies or other single point of failure entities" [RedisCluster].
- **A routing tier.** Facebook's memcache clients are provided "as two components: a library that can be embedded into applications or as a standalone proxy named mcrouter" [Memcache]. The routing logic sits in one place and applications stay simple.
- **A configuration service.** In the MIT notes on Facebook's design, "a central configuration manager tells clients how to hash" [MITMemcache].
- **A coordination service.** ZooKeeper is described as a system that can serve "configuration management": keeping track of a collection of servers and helping servers find each other [MITZooKeeper]. The shard map is a small, critical piece of state of exactly this kind. Lecture 04 of the Distributed Systems course (Consensus and Raft) teaches how such a service stays consistent.

All of them share one rule: the map can be stale, so the receiving node must check. A request that reaches the wrong node must be refused or redirected, never served from a copy that was handed off. Redis's nodes answer from their own map and say where to go [RedisCluster]. If an old owner could still accept writes, two nodes would believe they own the partition. The remedy on the storage side is a **fencing token**: a number that grows with each ownership change, which the storage checks and uses to reject a late request from a former owner. Lecture 01 of the Distributed Systems course ("Pauses, leases and fencing tokens") teaches it.

## 4. Hot partitions

A partition scheme balances keys, not traffic. Suppose Box Office partitions by event. During a sale, one event gets 1,500 requests per second and the other 49 get about 0.7 each. The node that owns the hot event takes about 98% of all traffic. Adding machines does nothing for it. The whole seat inventory is small, which makes the point sharper: 50 events of 20,000 seats at 100 bytes each is 100 MB. The problem is the load on one key, not the size of the data.

Choose the partition key with the workload in mind: what is the hottest key at peak, which queries must stay on one shard, and which can fan out? The remedies, in the order to try them:

1. **Split the key.** Partition by event and section, so a hot event spreads across several nodes. The price is that a transaction touching two sections now spans nodes, which Lecture 3 explained is expensive. The key decides which operations stay local.
2. **Add a suffix to the hot key.** DynamoDB's guide describes adding "a random number to the end of the partition key values", such as 1 to 200 on a date key, so writes spread across partitions. The price is on the read side: to read everything for the day, "you would have to query the items for all the suffixes and then merge the results" [DynamoSharding]. It suits write-heavy keys that are read in bulk later.
3. **Serve the hot reads elsewhere.** A cache or a replica takes read load off the owner (Lecture 4). It does nothing for hot writes.
4. **Move the shard.** Give the hot partition a bigger node or a node to itself. With a fixed partition table this is one table change, and it helps only if the heat is one partition and not one key.

The worked example below computes the first remedy. Which one fits depends on whether the heat is in reads or writes, and whether the hot items must be transactional with their neighbors.

## 5. Secondary indexes across shards

Users search events by city and date, but you shard by event ID. How does the query run? There are two designs, and both cost something.

With a **local index**, each shard indexes only its own data. A query by city must ask every shard and merge the answers, which is called scatter-gather. Writes are cheap, because a write touches one shard and its own index. DynamoDB's local secondary index is of this kind in one respect: it "is organized by the same partition key as the base table", so it is an alternative ordering inside one partition, not a way to find data across partitions [DynamoLSI]. Elasticsearch searches fan out to all the shards of an index unless you supply a routing value, in which case "the request can be sent to just the shard that matches" [ESRouting].

With a **global index**, the index is itself partitioned, by the indexed value. A query for one city goes to one index partition, which lists the matching seat or event IDs. Reads are cheap, but a write now touches the shard that holds the data and the shards that hold its index entries. Doing that synchronously needs a transaction across shards. DynamoDB's global secondary indexes avoid it: they are "updated asynchronously, using an eventually consistent model" [DynamoGSI]. So a new event may not appear in a search for a short while.

![[diagram: 05-secondary-index | A local index sends the query to every shard and merges the results. A global index sends it to one index partition, which is updated later than the data.]]

Fan-out has a tail cost. If each shard answers within 10 ms 99% of the time, a query that needs all 8 of them waits for the slowest. This is Lecture 1's fan-out rule:

```python
shards, p_fast = 8, 0.99                      # each shard answers within 10 ms 99% of the time
print(f"one shard: {1 - p_fast:.1%} of queries slower than 10 ms; all {shards}: {1 - p_fast ** shards:.1%}")
```

One shard exceeds 10 ms for 1.0% of queries and eight shards for 7.7% (assuming independent slowness). Choose the design from the query mix: if the search is rare and the writes are hot, scatter-gather is fine; if search is the main read path, a global index, accepting its delay, is the usual answer. For search with relevance ranking, Lecture 9 teaches the ranking (section 8) and a separate search index fed from the database (sections 7 and 9).

## 6. Replication: leader, multi-leader, leaderless

With **replication**, each partition has several copies on different machines. Abadi lists three ways to send an update to copies, and each trades consistency against latency [Abadi]:

| Design | How writes flow | Conflicts | What it costs |
|---|---|---|---|
| **Single leader** | Updates go to an agreed-upon master first. It picks the order, and replicas apply the same order | None, since one node orders writes | Writers far from the leader pay the distance. If the leader fails, writes pause until a replacement takes over |
| **Multi-leader** | Updates are accepted at more than one location and propagated | Two locations can accept conflicting updates at the same time; they must be detected and resolved | Low write latency near each leader, and conflict resolution |
| **Leaderless** | The writer sends updates to several replicas, and readers ask several (a quorum) | Concurrent writes can land in different orders on different replicas | Reads and writes involve several nodes; consistency depends on the settings |

In the single-leader design, the leader answers the client at one of two moments. If it answers before any follower has the write, a leader crash loses the write. This is **asynchronous** replication. If it waits for every follower, one slow or dead follower stalls everything. This is **synchronous** replication. Abadi describes the middle path: some replicas synchronously, the rest asynchronously, with consistency depending on how reads are routed [Abadi]. If reads go to the leader, nothing is lost in consistency but the latency problems of distance and load on one node remain. If reads go to any replica, they are fast and can be stale.

For failover, the consequence is this. With asynchronous replication, a leader crash can drop writes that it acknowledged, and a returning old leader may hold writes the new one never saw. The Distributed Systems course measures this in lecture 03 ("The loss window, measured" and "Failover leaves two histories"). The design rule for Box Office follows: a seat hold must not be lost, so it commits on a majority. A seat map can be served from an asynchronous replica.

Leaderless and multi-leader systems must resolve conflicts. The simplest policy is last write wins, which is simple and silently discards one side's write. The Dynamo paper mentions it as the simplest policy and says applications that need more can reconcile. Dynamo itself uses **vector clocks**, a list of (node, counter) pairs per version, to tell whether two versions are in a cause-and-effect order or on parallel branches. For parallel branches it returns both versions and the client reconciles them. Its shopping-cart example merges the versions, so an "add to cart" is never lost [Dynamo]. The SRE book adds that "latest timestamp wins" can give surprising results, because clock drift "is inevitable in distributed systems" [SREConsensus]. For a seat, no merge exists: two buyers cannot both have it.

Dynamo also describes a **sloppy quorum** with hinted handoff: when a node is unreachable, a write goes to another node temporarily and is passed back later. Availability goes up, and the overlap guarantee of the next section no longer holds for those writes [Dynamo]. Know which of these a datastore's default setting gives you.

## 7. Quorums: wait for a majority

A **quorum** is a group of replicas big enough that any two groups share a member. For $N$ replicas, a majority is $\lfloor N/2 \rfloor + 1$. A write counts when a majority has it. The Raft paper states the property: such a system is "fully functional (available) as long as any majority of the servers are operational", so a five-server cluster "can tolerate the failure of any two servers", and "a minority of slow servers need not impact overall system performance" [Raft]. The SRE book writes it as $2f + 1$ replicas to tolerate $f$ failures, and says the minimum is three, since with two there is no tolerance for failure [SREConsensus].

If writes need $W$ acknowledgments and reads ask $R$ replicas, and $R + W > N$, every read set shares at least one replica with every write set. Dynamo calls this setting "a quorum-like system" [Dynamo]. This code enumerates the pairs for $N = 3$, simulates reads from one random replica after a write to two, and computes the availability of a majority when each machine is down 1% or 5% of the time, independently:

```python
import itertools, math, random

N = 3
for W, R in [(2, 2), (2, 1)]:
    pairs = list(itertools.product(itertools.combinations(range(N), W), itertools.combinations(range(N), R)))
    miss = sum(not set(w) & set(r) for w, r in pairs)
    print(f"N={N} W={W} R={R}: {miss} of {len(pairs)} (write set, read set) pairs miss each other")

rnd, stale = random.Random(1), 0
for _ in range(100_000):                                   # W=2, R=1: write to two replicas, read one at random
    written = rnd.sample(range(N), 2)
    stale += rnd.randrange(N) not in written
print(f"W=2, R=1: a read from a random replica returned an old value in {stale / 100_000:.1%} of 100,000 reads")

def majority_up(n, down):
    need = n // 2 + 1
    return sum(math.comb(n, k) * (1 - down) ** k * down ** (n - k) for k in range(need, n + 1))
for n in (1, 3, 5, 6):
    print(f"{n} replicas: majority up {majority_up(n, 0.01):.4%} (1% down), {majority_up(n, 0.05):.3%} (5% down)")
```

With $W = 2$ and $R = 2$, 0 of the 9 pairs miss. With $W = 2$ and $R = 1$, 3 of 9 miss, and a simulation of 100,000 reads returned an old value in about a third of them. A single machine is up 99% of the time, a majority of three 99.9702%, and a majority of five 99.9990%. At 5% down, the same three rows read 95%, 99.275% and 99.884%. The figures assume independent failures, which real failures are not: the point of failure domains in section 10.

![[diagram: 05-quorum-write | A write counts when two of three replicas have it. A read of two replicas must include at least one of them.]]

### Why the majority sets the speed

A leader needs acknowledgments from enough followers to reach a majority, counting itself. With 5 servers it needs 2 of 4 followers. So commit latency is the second-smallest of four acknowledgment times, not the largest:

```python
import random, math
rnd = random.Random(2)
lat = lambda: rnd.lognormvariate(math.log(5), 0.8)       # ms per follower
runs = [sorted(lat() for _ in range(4)) for _ in range(100_000)]
wait_all = sorted(r[3] for r in runs)                      # slowest follower
majority = sorted(r[1] for r in runs)                      # second-fastest follower
pct = lambda xs, q: xs[int(q * len(xs))]
print(f"all followers: median {pct(wait_all, .5):.1f} ms, p99 {pct(wait_all, .99):.1f} ms")
print(f"majority:      median {pct(majority, .5):.1f} ms, p99 {pct(majority, .99):.1f} ms")
```

Waiting for all four followers gave a median of 11.1 ms and a p99 of 46.9 ms. Waiting for the second-fastest gave 4.0 ms and 11.8 ms. The model, a lognormal with a median of 5 ms, is an assumption. The shape of the result is not: any heavy-tailed distribution leaves a gap between the slowest and the second-fastest. The Dynamo paper says the same of its quorums: "the latency of a get (or put) operation is dictated by the slowest of the R (or W) replicas", which is why $R$ and $W$ are usually set below $N$ [Dynamo]. Abadi names the same trade-off: synchronous replication is "limited by the slowest entity" [Abadi]. The cost of the majority rule is that slow replicas fall behind and must catch up later.

![[diagram: 05-commit-latency | The leader commits when the second-fastest of four followers answers. The slow follower does not delay the commit.]]

### Why overlap is not linearizability

$R + W > N$ reads as "every read sees the latest write", and that is not what it guarantees. It says each read set contains a replica that stored any write that already completed. It says nothing about a write that is still in flight. Suppose a write of the new value has reached only replica 0, with its other acknowledgment still on the way. Reader A reads replicas 0 and 1, sees the higher version, and returns the new value. Reader B starts afterward and reads replicas 1 and 2, which both hold the old value, and returns it. A read that finishes before another begins went backward in time. This code counts the inversions over all 9 pairs of read sets, without and with **read repair**, in which a reader writes the newest value back to the stale replicas it just read:

```python
import itertools

# N = 3, W = 2, R = 2. A write of value 2 (version 2) has reached only replica 0 so far; the other
# write acknowledgment is still in flight. Reader A reads two replicas, then reader B starts and reads two.
def read(replicas, subset, repair):
    best = max((replicas[i] for i in subset), key=lambda r: r[0])        # highest version wins
    if repair:                                                           # read repair: push it back to stale replicas read
        for i in subset: replicas[i] = best
    return best[1]

for repair in (False, True):
    inversions = 0
    for a, b in itertools.product(itertools.combinations(range(3), 2), repeat=2):
        replicas = [(2, "new"), (1, "old"), (1, "old")]
        first = read(replicas, a, repair)
        second = read(replicas, b, repair)                                # starts after the first has returned
        inversions += first == "new" and second == "old"
    print(f"read repair {'on ' if repair else 'off'}: {inversions} of 9 read pairs return new and then old")
```

Without repair, 2 of 9 pairs return the new value and then the old one. With repair, none do in this toy. It is a toy: one key, one in-flight write, no failures. Abadi states the general point: "simply using a quorum protocol is not sufficient to guarantee consistency to the level defined by Gilbert and Lynch", and Dynamo-style systems "cannot achieve full consistency as defined by Gilbert and Lynch, even if R + W > N" [Abadi]. Concurrent writes, a write that fails part of the way, and sloppy quorums add more cases. If a read must be linearizable, route it through a leader or a consensus system, as the next section and the Distributed Systems course describe.

## 8. Consistency models for designers

A **consistency model** is a specification of what results clients may see when operations overlap or copies lag. The strongest common one is **linearizability**: each operation appears to take effect at one instant between its start and its finish, and results match a one-at-a-time execution in that order [MIT5840]. The MIT notes call it "usually what people mean by strong consistency," and say it "rules out stale reads." Weaker models let a reader see old data. The SRE book describes the common weak form, eventual consistency, where "writes can be committed to different processes concurrently, and there is some mechanism to resolve conflicts (often as simple as 'latest timestamp wins')", and warns it "can lead to surprising results" with clock drift or partitions [SREConsensus].

Choose by asking what a stale answer costs. A seat map shown a second late is fine. A hold decision made on an old copy sells a seat twice. The choice can differ per operation in the same service.

Two bridges to other material. First, Lecture 3 used **serializable** for transactions: the result equals some one-at-a-time order. Linearizable is a property of single operations, and the one-at-a-time order must also respect real time. The MIT Spanner notes use "external consistency (== linearizable == 'strict' serializability)" for the combination [MIT5840]. Do not assume that your database's "serializable" means a transaction sees the latest write from another client's point of view. Check which definition the documentation uses. Second, the full taxonomy, the checker that tests a history against a model, the cost of linearizable reads in a consensus system, and monotonic reads and consistent prefix are in lectures 04 and 05 of the Distributed Systems course (Consensus and Raft; Consistency models). This lecture keeps the designer's view.

The most common practical failure is a user who saves a change and reloads from a follower. With asynchronous replication, a follower may apply a write some time after the leader. Model the lag as exponential with a mean of 100 ms (an assumption; treat the numbers as an illustration). The chance a follower is still behind after $t$ ms is $e^{-t/100}$:

```python
import math

for t in (100, 300, 1000):
    print(f"reload {t:>4} ms after the write: still stale {math.exp(-t / 100):.4%} of the time")
```

A reload 100 ms after the write is stale 36.8% of the time, at 300 ms 5.0%, and at 1 second 0.0045%. Quorum reads fix this at a cost. A cheaper pattern is **read-your-writes**: the write returns a version number, the client sends it with later reads, and a follower answers only if it has applied at least that version, otherwise the request goes to the leader. This is a design option, not a feature of any source cited here. Its cost is a version check on every read and extra leader load right after writes, so measure that load before relying on it during a sale. Abadi notes the same idea: the reduced consistency of asynchronous replicas "can be bounded by keeping track of update sequence numbers" to give read-your-writes consistency [Abadi].

## 9. A partition forces a choice

A **network partition** splits the machines into groups that cannot talk. The SRE book states the trade-off plainly. If two nodes cannot communicate, the system either must "stop serving some or all requests" or serve as usual, "which results in inconsistent views of the data" [SREConsensus]. Partitions "are inevitable", so the real question is which you prefer when one happens.

With three replicas and $W = 2$, a partition that isolates one node leaves a majority of two on one side. That side keeps accepting writes. The isolated node cannot reach two replicas, so it refuses. If instead $W = 1$, both sides accept writes, and when the link heals the system holds two conflicting histories.

![[diagram: 05-partition-sides | A partition splits three replicas into a majority of two and a minority of one. Only the majority side can commit.]]

**CAP in its precise form.** The theorem's consistency is linearizability, which Abadi quotes from the proof: "There must exist a total order on all operations such that each operation looks as if it were completed at a single instant." CAP's availability is a strong property. Abadi notes that a system whose minority partition is unavailable is not available by the CAP definition, and says so of MongoDB. A majority system whose minority side refuses is therefore not available in CAP's sense. It chooses consistency over availability, which is the CP side, even though the majority side keeps serving. Interviewers hear these two meanings of "available" mixed, so use the words carefully. Abadi also warns that CAP "only posits limitations in the face of certain types of failures" and "does not constrain any system capabilities during normal operation" [Abadi].

**PACELC** adds the missing half. Abadi's formulation: if there is a partition (P), how does the system trade off availability and consistency (A and C); else (E), when the system is running normally, how does it trade off latency (L) and consistency (C)? [Abadi]. The second half is the one section 7 demonstrated: the majority rule that waited for the second-fastest follower instead of all of them is a latency choice made with no partition in sight. By Abadi's classification, the default Dynamo, Cassandra and Riak are PA/EL, MongoDB is PA/EC, and fully ACID systems such as VoltDB are PC/EC. Treat those labels as his 2012 classification of those systems' original designs. For Box Office, the hold service is PC/EC and the seat map can be PA/EL, in the same deployment. The SRE book puts it the same way: "understanding distributed consensus really amounts to understanding how consistency and availability work for your particular application" [SREConsensus].

A tempting fix for partitions is to detect failure with heartbeats and timeouts. The SRE book's case studies show why not. A pair of file servers used heartbeats and STONITH ("shoot the other node in the head") and, when the network turned slow, ended with both nodes active or both shut down. A sharded database promoted a secondary when a health checker said the primary was unhealthy, and fell back to a human when the primary could not tell. A cluster using gossip for membership elected a leader on each side of a partition, and both accepted writes. The book concludes that "leader election is a reformulation of the distributed asynchronous consensus problem, which cannot be solved correctly by using heartbeats" [SREConsensus]. An unreachable peer and a slow peer look identical. A consensus protocol such as Raft escapes by never letting a minority commit, so a wrong guess about who is alive cannot create a second history. Lecture 04 of the Distributed Systems course shows how. Its operational perimeter, such as membership changes and restarts, is where outages happen, as the Raft paper itself describes for servers removed from a cluster [Raft].

## 10. Placing replicas

Failure domains matter more than machine count. The SRE book defines a failure domain as "the set of components of a system that can become unavailable as a result of a single failure" and notes that you trade the failures you survive against latency [SREConsensus]. Three replicas in one rack tolerate one disk failure and no rack failure.

It also gives a counterintuitive result: adding a replica can reduce availability. With five replicas, a quorum needs three, so the system progresses with 40% unavailable. With six, a quorum needs four, so only 33% can be unavailable. The code of section 7 shows the effect with 1% independent node failures: a majority of five is up 99.9990%, and a majority of six 99.9980%. The sixth replica made it slightly worse. The SRE book recommends five replicas where a planned maintenance outage plus one unplanned failure must be survived: no manual action is needed with four of five up, and with three you should add a replica [SREConsensus].

Replicas far apart make the speed depend on geography. The SRE book describes five replicas placed so that two are central in the US, one on the east coast, and two in Europe. In the common case, North America reaches a quorum without waiting for Europe, and Europe needs only the east coast replica. The east coast replica is the "linchpin" where two quorums overlap. Lose it, and latency changes "drastically": the nearest quorum for Europe now runs through the central replicas, whose round trip is about 50% higher [SREConsensus]. Its remedy is a hierarchical quorum: nine replicas in three groups of three, where a majority of groups forms a quorum and a group counts if two of its three members are up. A replica can then be lost in the central group without a large change in latency. The cost is nine processes instead of five. Which replicas answer fastest, and which failures change that order, are as much a part of the design as how many must be alive. A cross-region commit costs at least one round trip to the nearest quorum. Jeff Dean's 2009 table in Lecture 1 puts a California to Netherlands round trip at 150 ms, against 0.5 ms within a datacenter [DeanNumbers], so a hold that must wait for a European replica waits hundreds of times longer than one committed inside a region. Measure that round trip for your own regions before choosing where the voting replicas go.

## Worked example

Box Office stores 50 events, 20,000 seats each, at 100 bytes per seat. One event goes on sale and gets 1,500 requests per second; the other 49 get 0.7 each. There are 64 fixed partitions on 4 nodes. This code compares four partition keys by the busiest node's load:

```python
import hashlib
def h(s): return int(hashlib.sha256(s.encode()).hexdigest()[:12], 16)

P, nodes = 64, 4
table = {p: p % nodes for p in range(P)}
def node_loads(key_of_request):
    load = [0.0] * nodes
    for event in range(50):
        rate = 1500 if event == 7 else 0.7
        keys = key_of_request(event)                       # the keys this event's requests are spread over
        for k in keys: load[table[h(k) % P]] += rate / len(keys)
    return load
cases = {"event": lambda e: [f"event-{e}"],
         "event and 8 sections": lambda e: [f"event-{e}/section-{s}" for s in range(8)],
         "event and 32 blocks": lambda e: [f"event-{e}/block-{s}" for s in range(32)],
         "event and 256 blocks": lambda e: [f"event-{e}/block-{s}" for s in range(256)]}
for name, key_of in cases.items():
    load = node_loads(key_of)
    print(f"key = {name:22} busiest node {max(load):7.1f} requests/s ({max(load) / sum(load):.0%} of all), loads {[round(x) for x in load]}")
print(f"seat inventory: {50 * 20_000 * 100 / 1e6:.0f} MB for 50 events x 20,000 seats x 100 bytes")
```

1. **The whole inventory is small.** The last line prints 100 MB, which fits in memory on one machine. The design problem is contention, not capacity.
2. **Key by event.** The busiest node takes 1,508 of about 1,534 requests per second, 98% of all. A second machine would sit idle.
3. **Key by event and section.** Eight keys spread over four nodes cannot balance well by hashing alone: the busiest node takes 571 requests per second (37%) and the quietest 196. The spread is limited by how many keys the hot event has.
4. **Key by event and block.** With 32 blocks the busiest node takes 524 requests per second (34%), and with 256 blocks 477 (31%), against an ideal of 25%. Hashing a few keys leaves some luck in the loads, and more keys narrow it. The price is the one from section 4: an operation that touches seats in two blocks is now a cross-partition operation.
5. **Partition.** The last seat. 100 buy attempts arrive during a 2-versus-1 partition: 60 reach the 2-node side and 40 the 1-node side. With $W = 2$ only the 2-node side accepts a hold, and 40 attempts get a refusal. With $W = 1$ both sides accept a hold for the same seat, so one seat is held twice. The $W = 1$ system was "more available" and held a seat twice.

## Limits and open questions

**Established by the sources.** The quorum properties and the majority rule, the Dynamo design, the SRE case studies and the failure-domain arithmetic, the definition of linearizability, Redis's slot mechanism and the other systems' documented behavior in sections 2, 3 and 5, and Abadi's argument about the consistency and latency trade-off. My own computations: the hashing, partition and quorum figures, the availability sums, the inversion toy, and the Box Office partition-key comparison.

**Model assumptions, not facts about your system.** Independent failures at 1% (real failures correlate, which is the point of failure domains); lognormal acknowledgment times; evenly random write sets; exponential replication lag; independent slow shards in the scatter-gather figure. The 99.97% of a majority of three assumes the three do not share a rack or a deploy. The hashing figures are single runs: the ring moved 22.1% with these names and 20.0% with others, and a spread of two points is normal. The inversion toy has one key and one in-flight write.

**Simplified.** CAP is stated here in its precise form because the popular form ("pick two") hides that availability in the theorem is a strong property. Abadi's PA/EL and PC/EC labels are his classification of original designs from 2012. Vendors change defaults, and many of these systems have since made consistency adjustable. Read the documentation of the version you run.

**Open.** How much of this is worth building yourself. The SRE book recommends consensus systems "that have been formally proven and tested thoroughly" for leader election, critical shared state, and distributed locking, and warns that informal approaches "can lead to outages, and more insidiously, to subtle and hard-to-fix data consistency problems" [SREConsensus]. Use an existing system for that part, and spend your effort on keys, partition counts, quorums, read paths and the index design. I have not covered dynamic splitting of range partitions, rebalancing under load, or resharding procedures in production; the sources opened here do not describe them in enough detail to teach.

**Handed to other lectures.** Raft in full, the linearizability checker, and the full list of consistency models are in the Distributed Systems course. Search indexes and change data capture are in Lecture 9 (sections 6, 8 and 9).

## In practice

**Shard-key review.** For every table that will be sharded, write down: the hottest key at peak and its request rate; the queries that must stay on one shard; the queries that become scatter-gather and how many shards they touch; how a partition is split or moved; and how clients learn the new map. If the answer to "how do clients learn" is "they reconnect", find out what happens to the requests in flight.

**Write the datastore's real defaults into the design document**: the consistency level of reads and writes, whether replication is synchronous or asynchronous, and the failover behavior. Dynamo-style systems ship with defaults that give weaker guarantees than the quorum arithmetic suggests, and the setting decides what you get.

**Metrics to watch.** Per-shard request rate and CPU, and the skew ratio (busiest divided by the mean), since one hot shard looks like a healthy cluster on average. Replication lag per follower. Failover time, measured in drills and not read from documentation. The share of requests redirected because a client map was stale.

**Common mistakes.** Reading from followers right after a write without a version check, which is the reload that shows old data. Choosing the shard key by what is easy to hash instead of what the workload hammers. Putting all replicas in one failure domain. Believing that $R + W > N$ makes reads linearizable. Adding a sixth replica to "be safer". Using timeouts to pick a leader without a consensus system behind them.

**A design-review question to ask aloud.** For each operation, is it CP or PA, and what does the user see during a partition? Write the answer next to the operation, not only for the service as a whole.

## Explain it back

<details><summary>Explain to a colleague why hash-mod-N is a poor way to place data, and what you would use instead.</summary>

A good explanation covers:
- the owner is the hash modulo the node count, so changing the count changes the owner of most keys (80.1% in the 4-to-5 test)
- a ring with many points per node moves about the new node's share (22.1% in the test), and virtual nodes even out the load
- a fixed number of partitions with a table from partition to node moves whole partitions (204 of 1,024), and is what Redis Cluster and Elasticsearch use
- the cost of a fixed count: the cluster cannot have more nodes than partitions, and too many partitions add overhead
- how clients find the owner, and what happens when their map is stale
</details>

<details><summary>Explain how a search by city runs when the data is sharded by event, and what each design costs.</summary>

A good explanation covers:
- a local index: every shard indexes its own data, so the query fans out to all of them and merges
- the tail cost of fan-out: the slowest shard decides, 7.7% of queries slow at 8 shards when each is slow 1% of the time
- a global index: partitioned by the indexed value, one lookup, but writes touch several shards
- why a global index is usually updated asynchronously, so results lag the data
- routing the query when the key is known, and when to choose each design
</details>

<details><summary>Explain why R + W > N does not make reads linearizable.</summary>

A good explanation covers:
- what the overlap guarantees: a read set contains a replica that stored any completed write
- what it does not: a write still in flight can be seen by one reader and missed by the next
- the example: reader A sees the new value, reader B starts later and sees the old (2 of 9 read-set pairs in the toy)
- read repair as a partial remedy, and why concurrent writes and sloppy quorums add other cases
- what to use when a read must be linearizable: the leader or a consensus system
</details>

<details><summary>Explain CAP and PACELC for a seat-hold service and a seat-map service in the same deployment.</summary>

A good explanation covers:
- the precise meaning of consistency (linearizability) and availability (a minority side that refuses means the system is not available in CAP's sense)
- a majority-quorum hold service refuses on the minority side, so it chooses consistency in CAP's terms, and says why that is right for holds
- PACELC's second half: without a partition, the trade is latency against consistency, such as waiting for a majority
- the seat map from asynchronous replicas: fast and possibly stale, with a note on how stale
- writing the choice down per operation
</details>

## Interview questions

<details><summary>How do you shard the seat data, and what is the shard key?</summary>

**Model answer.** Start from the workload, not the key space. The inventory is small (100 MB for 50 events) so the issue is contention. Sharding by event keeps a hold on one shard but puts a hot sale on one node (98% of the traffic in the example). Sharding by event and a section or block spreads the hot event, and the price is that an operation touching two blocks spans shards. Use a fixed number of partitions with a table to nodes so that adding a node moves whole partitions. State which queries stay single-shard and which become scatter-gather.

**Common weak answer.** "Hash the seat ID modulo the number of servers." It spreads keys evenly, moves 80% of them when a node is added, and ignores that traffic, not keys, creates the hot spot.

**Follow-up.** *What if one block is still hot?* Split it further, cache the reads, or give that partition its own node.
</details>

<details><summary>Why consistent hashing? What else solves the reshuffle problem?</summary>

**Model answer.** Hash mod N changes the owner of most keys when N changes. A ring ties a key to the next node clockwise, so a new node takes only a slice from its neighbors, and many virtual nodes per machine even out the load. The common alternative is a fixed, large number of partitions with a table from partition to node, as in Redis Cluster's 16,384 slots and Elasticsearch's shard count. It moves whole partitions and is easy to control, but caps the cluster at the partition count. Either needs a way for clients to learn the map.

**Common weak answer.** "Consistent hashing is what everyone uses." Many systems use fixed partitions, and the answer does not say what a node join moves.

**Follow-up.** *How does a client find the owner after a move?* It holds a map, and a node that is not the owner redirects it, as Redis does with MOVED. Or a proxy or a coordination service holds the map.
</details>

<details><summary>Users search events by city and date, but you shard by event ID. How does the query run?</summary>

**Model answer.** There are two designs. A local index per shard: the query goes to all shards and the results are merged. Writes are cheap, reads fan out, and the slowest shard sets the latency (7.7% of queries slow at 8 shards if each is slow 1%). A global index partitioned by city: the query goes to one index partition, which returns event IDs, and the data are fetched. Reads are cheap, but writes touch several shards, so the index is usually updated asynchronously and lags. Choose by the read and write mix, and send the query to one shard when the key is in it.

**Common weak answer.** "Add an index." An index on one shard does not find rows on the others, and the answer does not say what a query costs.

**Follow-up.** *What does the user see with an asynchronous global index?* A new event may be missing from search for a short time.
</details>

<details><summary>With N = 3, R = 2 and W = 2, are reads linearizable?</summary>

**Model answer.** No. The overlap guarantees that a read set contains a replica that stored any write that finished. A write that is still in flight can be seen by one reader and missed by a later one, so a read can go backward in time (2 of 9 read-set pairs in the toy). Read repair helps in the toy. Concurrent writes, a write that fails part of the way, and sloppy quorums make it worse. For linearizable reads, read through a leader or use a consensus system.

**Common weak answer.** "Yes, because R + W > N means every read overlaps the write." It stops at the arithmetic and does not consider writes in progress.

**Follow-up.** *What does a sloppy quorum change?* A write may land on a stand-in node, so the overlap guarantee no longer holds for it.
</details>

<details><summary>Is your hold service CP or AP? What is PACELC?</summary>

**Model answer.** Hold decisions use a majority quorum. During a partition, the minority side refuses, so in CAP's terms (consistency means linearizability, availability fails if the minority side refuses) the service chooses consistency. That is right: an accepted hold on both sides sells a seat twice (one seat held twice with $W = 1$). PACELC adds the normal case: if there is a partition, availability against consistency; else latency against consistency. Waiting for a majority instead of all followers is that second trade (p99 of 11.8 ms against 46.9 ms). The seat map can be PA/EL in the same deployment.

**Common weak answer.** "It is AP because the majority side keeps serving." That uses a different meaning of available. The minority is unavailable, so the service is not available in CAP's sense.

**Follow-up.** *Why not elect a leader with heartbeats?* A slow peer and a dead peer look alike, so both sides can elect a leader. A consensus protocol never lets a minority commit.
</details>

<details><summary>One shard is at 95% CPU and the others at 10%. What do you do?</summary>

**Model answer.** First find whether the heat is one key or a whole partition, and whether it is reads or writes. Then choose the remedy. Split the key, for example event and section, at the cost of cross-section transactions. Add a suffix to a hot write key and fan reads in over all suffixes. Cache or replicate hot reads. Move the hot partition to a bigger node. Check the skew ratio, since averages hide it. Fixed partitions make a move a table change.

**Common weak answer.** "Add more nodes." Rebalancing does not help if the heat is one key, because one key lives on one node.

**Follow-up.** *What does the suffix technique cost?* Reads must query every suffix and merge.
</details>

## Check yourself

<details><summary>Why does hash-mod-N move most keys when a node is added, and what does a fixed partition table move?</summary>The owner is the hash modulo the node count, so changing the count from 4 to 5 changes the owner of nearly every key (80.1% in the test). With 1,024 fixed partitions, a key never changes partition, and only the partitions given to the new node move: 204 of 1,024, about a fifth.</details>

<details><summary>With 5 replicas and a majority quorum, how many can fail, and why?</summary>Two can fail. A majority is 3 of 5, and 3 replicas remain. Any two majorities share a member, so a later majority always includes a replica that saw the earlier commit.</details>

<details><summary>A system uses N=3, W=2, R=1. Can a read return stale data?</summary>Yes. R + W is 3, which is not greater than N, so a read set can miss the write set. In 3 of 9 pairs it does, and a simulation returned an old value in about a third of reads. Set R to 2, or read from the leader. Even with R + W > N, reads are not guaranteed to be linearizable.</details>

<details><summary>A client's map says partition 3999 lives on node A, but it moved to node B. What happens in a Redis-style cluster?</summary>Node A is not the owner, so it replies with a redirection that names the slot and node B. The client retries on B and should update its map, or refresh the whole map, since several slots probably moved together.</details>

<details><summary>A partition cuts a 3-replica group into 2 and 1. What can each side do under a majority quorum?</summary>The side with 2 replicas can still form a majority and commit writes. The side with 1 cannot, so it must refuse writes, or serve reads that may be stale. Writes accepted by the minority would conflict with the majority's. In CAP's terms the service has chosen consistency over availability.</details>

## References
