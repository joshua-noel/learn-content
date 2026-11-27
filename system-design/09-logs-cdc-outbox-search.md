---
format: 2
course: system-design
order: 9
slug: logs-cdc-outbox-search
title: Logs, change data capture, the outbox, and search
promise: Keep a cache, a search index and an email queue in step with the database without losing or duplicating an event, and explain what each guarantee costs.
visibility: public
video: false
minutes: 70
objectives:
  - Show why writing to a database and then to a broker loses events, and fix it with a transactional outbox and with change data capture.
  - Choose a partition key, and say what ordering, hot-partition and repartitioning behavior follows from the choice.
  - Make a consumer safe under redelivery, and say what an "exactly once" claim covers and what it does not.
  - Build an inverted index and BM25 scoring by hand, and decide when PostgreSQL full-text search is enough.
  - Choose between a queue and a log, and between store types, from the access pattern and not from habit.
prerequisites:
  - requirements-workload-slos
  - api-contracts-safe-change
  - data-models-transaction-boundaries
  - caches-queues-backpressure
  - partitioning-replication-consistency
sources:
  - { id: OutboxPattern, title: "Chris Richardson, Pattern: Transactional outbox (microservices.io; opened 25 Nov 2026)", url: "https://microservices.io/patterns/data/transactional-outbox.html", used_for: "the problem of a database update plus a message; two-phase commit as not viable; the outbox table and the message relay; the relay may publish more than once, so consumers must be idempotent" }
  - { id: LogTailing, title: "Chris Richardson, Pattern: Transaction log tailing (microservices.io; opened 25 Nov 2026)", url: "https://microservices.io/patterns/data/transaction-log-tailing.html", used_for: "tailing the MySQL binlog, the Postgres WAL or DynamoDB table streams; its listed drawbacks: database specific and tricky to avoid duplicate publishing" }
  - { id: PGLogical, title: "PostgreSQL 16 documentation, 49.2 Logical Decoding Concepts (16.16 documentation; opened 25 Nov 2026)", url: "https://www.postgresql.org/docs/16/logicaldecoding-explanation.html", used_for: "logical decoding reads the write-ahead log; a slot is a stream of changes in order; a change is emitted once in normal operation but may be sent again after a crash, so the client must cope; an unread slot keeps WAL and can fill the disk; exported snapshot at slot creation" }
  - { id: PGLogicalFormats, title: "PostgreSQL 16 documentation, 55.9 Logical Replication Message Formats (opened 25 Nov 2026)", url: "https://www.postgresql.org/docs/16/protocol-logicalrep-message-formats.html", used_for: "the Begin, Commit, Relation, Insert, Update and Delete messages that my decoder reads; the old row or key is sent only for a changed key or REPLICA IDENTITY FULL" }
  - { id: PGFTSIndexes, title: "PostgreSQL 16 documentation, 12.9 Preferred Index Types for Text Search (opened 25 Nov 2026)", url: "https://www.postgresql.org/docs/16/textsearch-indexes.html", used_for: "GIN as the preferred full-text index type: an inverted index with a list of matches per word" }
  - { id: PGFTSControls, title: "PostgreSQL 16 documentation, 12.3 Controlling Text Search (opened 25 Nov 2026)", url: "https://www.postgresql.org/docs/16/textsearch-controls.html", used_for: "ts_rank ranks by the frequency of matching lexemes, with optional length normalization; ranking consults each matching document's tsvector and can be slow" }
  - { id: KafkaDesign, title: "Apache Kafka 4.4 documentation, Design (opened 25 Nov 2026)", url: "https://kafka.apache.org/44/design/design/", used_for: "key to partition; totally ordered partitions, each read by one consumer per group; the offset as the whole consumer state and rewinding; retention for a week as an example; delivery semantics and the warning about exactly-once claims; idempotent producer; transactions; storing the offset with the output; log compaction and tombstones; share groups (records acknowledged individually, delivery attempts counted)" }
  - { id: KafkaOps, title: "Apache Kafka 4.4 documentation, Basic Kafka Operations (opened 25 Nov 2026)", url: "https://kafka.apache.org/44/operations/basic-kafka-operations/", used_for: "adding partitions changes the default key-to-partition mapping and can break ordering for existing keys; existing data is not redistributed; dead-letter queues on share groups" }
  - { id: DebeziumOutbox, title: "Debezium documentation 3.7, Outbox Event Router (opened 25 Nov 2026)", url: "https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html", used_for: "the expected outbox columns id, aggregatetype, aggregateid, type, payload; the id as a header for removing duplicates; aggregateid as the message key to keep order in partitions; routing by aggregate type" }
  - { id: SQSStandard, title: "Amazon SQS Developer Guide, Standard queues (opened 25 Nov 2026)", url: "https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html", used_for: "at-least-once delivery, duplicates and best-effort ordering" }
  - { id: SQSFifo, title: "Amazon SQS Developer Guide, Exactly-once processing (opened 25 Nov 2026)", url: "https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-exactly-once-processing.html", used_for: "deduplication only inside a 5-minute interval" }
  - { id: SQSFifoLogic, title: "Amazon SQS Developer Guide, FIFO queue delivery logic (opened 25 Nov 2026)", url: "https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-understanding-logic.html", used_for: "order within a message group ID" }
  - { id: SQSQuotas, title: "Amazon SQS Developer Guide, Message quotas (opened 25 Nov 2026)", url: "https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html", used_for: "retention of 4 days by default, 1 minute to 14 days; the FIFO limit of 300 transactions per second per API action and partition without high-throughput mode" }
  - { id: ESNRT, title: "Elastic documentation, Near real-time search (opened 25 Nov 2026)", url: "https://www.elastic.co/docs/manage-data/data-store/near-real-time-search", used_for: "a stored document is searchable in near real time, within 1 second; per-segment search; the in-memory buffer and refresh" }
  - { id: ESSettings, title: "Elasticsearch Reference, General index settings (opened 25 Nov 2026)", url: "https://www.elastic.co/docs/reference/elasticsearch/index-settings/index-modules", used_for: "index.refresh_interval, and that when it is not set explicitly, shards without search traffic for index.search.idle.after (default 30s) get no background refresh until a search arrives" }
  - { id: BM25Paper, title: "Robertson and Zaragoza, The Probabilistic Relevance Framework: BM25 and Beyond (Foundations and Trends in Information Retrieval 3(4), 2009; opened 25 Nov 2026)", url: "https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf", used_for: "the idf weight of equation 3.3, the BM25 weight of equation 3.15, saturation of term frequency, length normalization, and the suggested ranges 0.5 < b < 0.8 and 1.2 < k1 < 2" }
  - { id: LuceneBM25, title: "Apache Lucene 9.11.1 API, BM25Similarity (opened 25 Nov 2026)", url: "https://lucene.apache.org/core/9_11_1/core/org/apache/lucene/search/similarities/BM25Similarity.html", used_for: "the defaults k1 = 1.2 and b = 0.75 in one widely used library; its idf, log(1 + (N - n + 0.5)/(n + 0.5))" }
  - { id: DynamoTx, title: "Amazon DynamoDB Developer Guide, Transactions: How it works (opened 25 Nov 2026)", url: "https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html", used_for: "TransactWriteItems: up to 100 actions on up to 100 items, 4 MB, all or nothing, idempotent" }
  - { id: DynamoStreams, title: "Amazon DynamoDB Developer Guide, Change data capture for DynamoDB Streams (opened 25 Nov 2026)", url: "https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html", used_for: "a time-ordered log of item changes kept for up to 24 hours" }
  - { id: DynamoCond, title: "Amazon DynamoDB Developer Guide, Condition expressions (opened 25 Nov 2026)", url: "https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html", used_for: "a conditional write succeeds only if its condition is true" }
  - { id: DynamoGSI, title: "Amazon DynamoDB Developer Guide: Global secondary indexes (opened 25 November 2026)", url: "https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html", used_for: "a global index is updated asynchronously and is eventually consistent" }
  - { id: S3Intro, title: "Amazon S3 User Guide, What is Amazon S3? (opened 25 Nov 2026)", url: "https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html", used_for: "strong read-after-write consistency for object PUT and DELETE" }
  - { id: Memcache, title: "Nishtala et al., Scaling Memcache at Facebook (NSDI 2013)", url: "https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf", used_for: "the invalidation pipeline of section 4.1 and Figure 6: a daemon, mcsqueal, reads each storage server's commit log and deletes cached keys; figures are Facebook's own, from 2013" }
checked: 2026-11-25
---
## In brief

A company's accounts office keeps one ledger. Pages are numbered and nothing is erased. Shipping, billing and the auditors each keep a bookmark in it and copy what they need into their own files. If shipping loses its files, it re-reads the ledger from page one and has them back. Nobody asks the ledger clerk to phone each department after every entry, because the one phone call that fails is the one nobody will notice.

This lecture is that ledger for Box Office. The database is the ledger. A cache, a search index, an email queue and a seat-map stream are the departments' files, and each is a copy that can be thrown away and rebuilt. The hard part is the phone call. If the service commits a sale and then tells a broker, a crash between the two loses the news. The fixes are a transactional outbox and change data capture, and both make one commit the only decision. After that come the log itself, with partitions, keys, offsets and consumer groups; what "exactly once" really means; a search index built by hand with BM25 scoring; when PostgreSQL's own full-text search is enough; and a plain comparison of store types by access pattern. I ran the database parts on PostgreSQL 16.2 on this machine. The queue, consumer and lag parts are my own models, and each says so.

Where the analogy breaks: a paper ledger has one clerk and no crash between "wrote the page" and "told shipping". A real system has two machines that fail separately, and a copy that is late is wrong for a while.

## 1. The dual write

A Box Office sale changes the database: the seat becomes sold and an order row appears (Lecture 3, sections 6 and 11). It must also reach the email service, the seat-map stream and the search index. The service therefore writes to two systems that share no transaction. Lecture 3, section 12 named this a dual write and promised two remedies. This lecture gives both.

There are only two orders. The service can commit and then publish, or publish and then commit. The script runs both against PostgreSQL 16 on port 48440 with 2,000 sales. Start the server as in Lecture 2, section 4, with two changes: the port, and logical decoding switched on for section 6, which takes effect only at server start: `pg_ctl -D pgdata -o "-p 48440 -c listen_addresses=127.0.0.1 -c wal_level=logical" -l pg.log start`. The broker is a Python list, and the crash comes from a seeded generator: I assume the service dies between its two writes in 5% of sales. The rate is an assumption. The shape of the result does not depend on it.

```python
# l09_dualwrite.py: the dual write on PostgreSQL 16 (port 48440). The broker is a Python list; crashes come from a seeded generator.
import random, psycopg

DSN = "host=127.0.0.1 port=48440 user=postgres"

def fresh(name):
    admin = psycopg.connect(f"{DSN} dbname=postgres", autocommit=True)
    admin.execute(f"DROP DATABASE IF EXISTS {name} WITH (FORCE)")
    admin.execute(f"CREATE DATABASE {name}")
    admin.close()
    return psycopg.connect(f"{DSN} dbname={name}", autocommit=True)

db = fresh("l09")
db.execute("CREATE TABLE sales (sale_id int PRIMARY KEY, seat_id int NOT NULL)")

CRASH = 0.05   # my assumption: the service dies between its two writes in 5% of sales

def dual_write(order, n, seed):
    rng, broker = random.Random(seed), []
    db.execute("TRUNCATE sales")
    for sale_id in range(n):
        crash = rng.random() < CRASH
        if order == "commit-then-publish":
            db.execute("INSERT INTO sales VALUES (%s, %s)", (sale_id, sale_id))
            if not crash:
                broker.append(sale_id)
        else:                                   # publish-then-commit
            broker.append(sale_id)
            if not crash:
                db.execute("INSERT INTO sales VALUES (%s, %s)", (sale_id, sale_id))
    sold = {r[0] for r in db.execute("SELECT sale_id FROM sales")}
    sent = set(broker)
    return len(sold), len(sent), len(sold - sent), len(sent - sold)

for order in ("commit-then-publish", "publish-then-commit"):
    sold, sent, lost, ghost = dual_write(order, 2000, seed=4)
    print(f"{order}: rows {sold}, events {sent}, sale with no event {lost}, event with no sale {ghost}")
```

Output:

```text
commit-then-publish: rows 2000, events 1913, sale with no event 87, event with no sale 0
publish-then-commit: rows 1913, events 2000, sale with no event 0, event with no sale 87
```

Commit first loses 87 events: the sale is stored and the world is never told. Publish first sends 87 ghosts: an event exists for a sale that never happened, so a buyer would get a confirmation for a seat nobody holds. Retries in the service do not help, because the crash kills the thing that would retry. Making the publish synchronous does not help either. A timeout after a publish leaves the service unsure whether the broker has the message, which is the same problem moved one step.

![[diagram: 09-dual-write | Two orders of the same two writes. Each has a crash that loses the news or invents it.]]

A distributed transaction across the database and the broker is the textbook answer and the wrong one. The outbox pattern's own page says it is not viable: the database or the broker may not support two-phase commit, and coupling the service to both is usually undesirable [OutboxPattern]. The two real fixes share one idea. **One commit decides what happened, and everything else is derived from it.**

- **Outbox.** Write the event as a row in the same transaction as the sale (section 5).
- **Change data capture.** Let the database's own log be the event source (section 6).

Either way a crash at any point leaves the system in a state that a later step can finish.

## 2. A log is not a queue

Lecture 4, section 9 described the SQS lifecycle: a message is received, hidden for a visibility timeout, and deleted when the consumer acknowledges it. A queue exists to hand each task to one worker. A **log** is a different structure: an append-only sequence of records, each with a number called an **offset**. Reading does not remove anything. Each reader keeps its own position, and Kafka's design page says that position is the whole state of a consumer in a partition: one integer, the offset of the next record to read [KafkaDesign]. Two things follow.

- Many independent readers can read the same records at their own speed: email, search and the seat map each have a position.
- A reader can go back. The Kafka design page says a consumer can rewind to an old offset and re-read, which "violates the common contract of a queue" and turns out to be essential for consumers of this kind [KafkaDesign]. A new consumer, or one that lost its state, replays from the start and rebuilds.

The cost is retention. A log is kept by time or size, and the same page gives a week as an example of a long period [KafkaDesign]. Replay reaches back only as far as the oldest kept record. Kafka also offers compaction, which keeps at least the latest record for every key, so a consumer can rebuild a table from a log without the whole history [KafkaDesign].

This block is my model of the idea, not Kafka. It has partitions, a hash of the key, per-group offsets, and retention.

```python
# l09_log.py: a log in miniature (my model): partitions, keys, offsets, consumer groups, replay, retention.
import zlib

class Log:
    def __init__(self, partitions):
        self.parts = [[] for _ in range(partitions)]
        self.base = [0] * partitions               # offset of the oldest record still kept
        self.committed = {}                        # (group, partition) -> next offset to read

    def append(self, key, value):
        p = zlib.crc32(str(key).encode()) % len(self.parts)
        self.parts[p].append((key, value))
        return p, self.base[p] + len(self.parts[p]) - 1

    def read(self, group, p, n=100, start=None):
        off = self.committed.get((group, p), 0) if start is None else start
        off = max(off, self.base[p])               # an offset older than retention starts at the oldest kept record
        i = off - self.base[p]
        return off, self.parts[p][i:i + n]

    def commit(self, group, p, offset):
        self.committed[(group, p)] = offset

    def trim(self, p, keep):                       # retention: drop the oldest records
        drop = max(0, len(self.parts[p]) - keep)
        del self.parts[p][:drop]
        self.base[p] += drop

log = Log(partitions=3)
for i in range(12):
    log.append(f"order-{i % 4}", f"event-{i}")
print("partition sizes:", [len(p) for p in log.parts])

off, recs = log.read("email", 0, n=2)              # the email group reads two records and commits
log.commit("email", 0, off + len(recs))
print("email group, partition 0, committed offset:", log.committed[("email", 0)])
off, recs = log.read("search", 0)                  # the search group has its own position
print("search group reads from", off, "and sees", len(recs), "records")

log.trim(0, keep=2)                                # retention drops old records; the log does not care who read them
print("after trim, partition 0 starts at offset", log.base[0])
off, recs = log.read("new-group", 0, start=0)      # ask for offset 0: the log answers from the oldest kept record
print("asked for offset 0, got", len(recs), "records starting at offset", off)
```

Output:

```text
partition sizes: [6, 3, 3]
email group, partition 0, committed offset: 2
search group reads from 0 and sees 6 records
after trim, partition 0 starts at offset 4
asked for offset 0, got 2 records starting at offset 4
```

Read the output as the three properties. The email group's position is its own, and the search group still starts at 0. Trimming moved the start of partition 0 to offset 4, and a request for offset 0 is answered from there, so the replay horizon is a number to know. The `Log` class returns to work in sections 3, 4 and 5.

## 3. Partitions, keys, and ordering

One partition is a single ordered sequence, and one consumer per group reads it at a time. That is the limit on its throughput. To scale, split the topic into partitions and spread records across them by a **key**. Kafka hashes the key to choose the partition, and the design page's own example is a user id, so all data for one user lands together [KafkaDesign]. Ordering follows directly: order is guaranteed inside a partition and nowhere else.

The first model compares two producers. Both write 200 orders, each as the events `created`, `paid`, `ticketed` and `emailed`, interleaved. One keys by order id and the other leaves the key out, so each message hashes alone. A single consumer reads four partitions in turns.

```python
# l09_order.py: order holds only inside one partition, so the key decides what stays ordered (my simulation; uses Log from l09_log).
import random, zlib
STEPS = ["created", "paid", "ticketed", "emailed"]

def out_of_order(keyed, seed, orders=200, partitions=4):
    rng, log = random.Random(seed), Log(partitions)
    todo, n = {o: list(STEPS) for o in range(orders)}, 0
    while todo:                                    # producers interleave orders; each order's own events are produced in order
        o = rng.choice(list(todo))
        step = todo[o].pop(0)
        if not todo[o]:
            del todo[o]
        log.append(f"order-{o}" if keyed else f"msg-{n}", (o, step))
        n += 1
    seen, pos = {}, [0] * partitions
    while any(pos[p] < len(log.parts[p]) for p in range(partitions)):
        for p in range(partitions):                # one consumer reads 5 records from each partition in turn
            _, recs = log.read("g", p, n=5, start=pos[p])
            pos[p] += len(recs)
            for _, (o, step) in recs:
                seen.setdefault(o, []).append(step)
    return sum(1 for s in seen.values() if s != sorted(s, key=STEPS.index))

print("keyed by order id:", out_of_order(True, 1), "of 200 orders saw events out of order")
print("no key:           ", out_of_order(False, 1), "of 200 orders saw events out of order")

keys = [f"order-{i}" for i in range(10_000)]
moved = sum(zlib.crc32(k.encode()) % 4 != zlib.crc32(k.encode()) % 5 for k in keys)
print(f"going from 4 to 5 partitions moves {moved / len(keys):.0%} of keys to a different partition")

rng, P = random.Random(7), 8
def busiest(key_of):                               # one on-sale event takes 60% of 100,000 messages (my assumption)
    load = [0] * P
    for _ in range(100_000):
        event = 0 if rng.random() < 0.6 else rng.randrange(1, 50)
        seat = rng.randrange(20_000)
        load[zlib.crc32(key_of(event, seat).encode()) % P] += 1
    return max(load) / sum(load)
print(f"busiest partition, key = event id:        {busiest(lambda e, s: f'event-{e}'):.0%} of messages")
print(f"busiest partition, key = event id + seat: {busiest(lambda e, s: f'event-{e}/seat-{s}'):.0%} of messages (even share is {1 / P:.1%})")
```

Output:

```text
keyed by order id: 0 of 200 orders saw events out of order
no key:            19 of 200 orders saw events out of order
going from 4 to 5 partitions moves 80% of keys to a different partition
busiest partition, key = event id:        64% of messages
busiest partition, key = event id + seat: 13% of messages (even share is 12.5%)
```

With the order id as key, no order is seen out of order. Without it, 19 of 200 are, and the consumer is not at fault. The producer scattered one order's events across partitions, and the partitions are read at different speeds.

The rule is: **key by the smallest unit that needs order.** Box Office uses these keys.

- Order events use `order_id`: created, paid, ticketed.
- Seat events use `(event_id, seat_id)`. Keying by `event_id` would also order the seats of one event, which nobody needs, and a sale concentrates traffic on one event. The simulation puts 60% of 100,000 messages on one event (my assumption). The busiest partition of eight takes 64% of all messages with the event as key, and 13% with event and seat, where an even split is 12.5%. Lecture 5, section 4 gave hot partitions their names and remedies. A key is where you choose to have one.
- A chat service keys by conversation id. Messages within a conversation stay in order, and no order is promised between conversations, which no user can observe. Clients also need a per-conversation sequence number assigned when the message is stored, so that they detect a gap. That is my design, and it answers the chat prompt that Lecture 10, section 14 left for this lecture.

The partition count is hard to change. The model shows 4 to 5 partitions moving 80% of keys to another partition. Kafka's operations page says the same: after an increase, records with one key may go to a different partition, which can break ordering for existing keys, and existing data is not moved [KafkaOps]. It is the log version of Lecture 5, section 2: choose a count with room, since a change is a migration.

![[diagram: 09-partitions-groups | Three partitions, each with its keys and offsets. Two consumer groups keep separate next offsets, so one can be behind the other.]]

## 4. Delivery guarantees, offsets, and what "exactly once" means

A consumer does two things for each record: it has an effect (sends an email, updates an index) and it records progress (commits its offset). A crash can fall between them, and the order chosen decides the failure. Kafka's design page lists the options in the same terms [KafkaDesign].

- **Commit, then act.** A crash after the commit loses the work. This is at most once.
- **Act, then commit.** A crash after the effect repeats it. This is at least once.

The simulation below is mine. It runs 1,000 "seat sold" events in batches of 10, with a 3% chance per batch of a crash after half the batch. The third mode keeps a set of event ids it has handled.

```python
# l09_consumer.py: a consumer that dies near the offset commit (my simulation; uses Log from l09_log).
import random

def run(mode, seed=3, n=1000, batch=10, crash_rate=0.03):
    rng, src, effects, seen = random.Random(seed), Log(1), [], set()
    for i in range(n):
        src.append("seats", f"sold-{i}")
    while True:
        off, recs = src.read("email", 0, n=batch)
        if not recs:
            break
        crash = rng.random() < crash_rate
        if mode == "commit, then act":             # at most once
            src.commit("email", 0, off + len(recs))
        todo = recs[: len(recs) // 2] if crash else recs     # a crash comes after half the batch
        for _, event in todo:
            if mode == "act, commit, dedupe by id" and event in seen:
                continue
            effects.append(event)
            seen.add(event)
        if mode != "commit, then act" and not crash:
            src.commit("email", 0, off + len(recs))
    return len(effects), len(set(effects)), n - len(set(effects))

for mode in ("commit, then act", "act, then commit", "act, commit, dedupe by id"):
    sent, distinct, missing = run(mode)
    print(f"{mode:27} effects {sent}, distinct {distinct}, duplicates {sent - distinct}, never done {missing}")
```

Output:

```text
commit, then act            effects 995, distinct 995, duplicates 0, never done 5
act, then commit            effects 1005, distinct 1000, duplicates 5, never done 0
act, commit, dedupe by id   effects 1000, distinct 1000, duplicates 0, never done 0
```

At most once never repeats and loses 5. At least once loses nothing and repeats 5. The third mode, at least once plus a check of the event id, produces 1,000 effects for 1,000 events. In the model the id set survives the crash. In a real system it must be stored together with the effect, or the crash can fall between them again.

That settles the phrase. **"Exactly once" means at least once delivery plus an effect that happens once.** Kafka's own page warns that many systems claim exactly-once and that the claims break when a consumer or producer fails, when there are several consumer processes, or when data is lost [KafkaDesign]. What Kafka offers, by its page:

- An idempotent producer, so a resend does not add a duplicate to the log. The broker deduplicates by producer id and sequence number [KafkaDesign].
- Transactions that write to several partitions atomically. For read, process, write inside Kafka, the offset is stored in the same transaction as the output [KafkaDesign].
- For an outside system, the page says the simple and general answer is to store the offset in the same place as the output [KafkaDesign].

The practical forms are three. Write the dedupe key and the effect in one database transaction. Make the effect naturally idempotent, such as an upsert by key. Or give the outside system your id: an email provider that accepts an idempotency key (Lecture 2, section 4) can drop the repeat. SQS FIFO deduplication is real but bounded. It drops a resent message only within a 5-minute interval [SQSFifo], so it does not replace a consumer that checks ids.

## 5. The transactional outbox

The outbox writes the event into the database, in the same transaction as the sale. A separate **relay** reads the new rows and publishes them. The pattern's page lists the parts: the sender, the database, an outbox table, and a relay. It also lists the cost: the relay may publish a row more than once, since it can crash after publishing and before recording that fact, so consumers must be idempotent [OutboxPattern]. The column set most people use comes from Debezium's outbox router: `id`, `aggregatetype`, `aggregateid`, `type`, `payload`, with the id usable to drop duplicates and the aggregate id used as the message key to keep order within partitions [DebeziumOutbox]. This script uses those columns, plus a `published` flag.

The relay below polls for unpublished rows, takes them with `FOR UPDATE SKIP LOCKED` (Lecture 3, section 8) so that two relays do not take the same row, publishes to the log, and marks them in the same transaction. In 20% of batches it crashes after publishing part of the batch, before the mark. The sales loop uses the same 5% crash rate as section 1.

```python
# l09_outbox.py: the same 5% service crash, now with a transactional outbox, a polling relay and an idempotent consumer. Continues l09_dualwrite (db); uses Log from l09_log.
import random, psycopg
from psycopg.types.json import Jsonb

db.execute("DROP TABLE IF EXISTS outbox")
db.execute("""CREATE TABLE outbox (
    id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    aggregate_id int     NOT NULL,
    type         text    NOT NULL,
    payload      jsonb   NOT NULL,
    published    boolean NOT NULL DEFAULT false)""")
db.execute("TRUNCATE sales")

class RelayCrash(Exception):
    pass

def sell(sale_id, crash):
    with db.transaction():                         # the sale and its event commit together or not at all
        db.execute("INSERT INTO sales VALUES (%s, %s)", (sale_id, sale_id))
        if crash:
            raise psycopg.Rollback()               # the service dies inside the transaction: neither row commits
        db.execute("INSERT INTO outbox (aggregate_id, type, payload) VALUES (%s, 'SeatSold', %s)",
                   (sale_id, Jsonb({"sale_id": sale_id})))

def relay_batch(log, rng, crash_rate, batch=100):
    try:
        with db.transaction():
            rows = db.execute("SELECT id, aggregate_id, payload FROM outbox WHERE NOT published "
                              "ORDER BY id LIMIT %s FOR UPDATE SKIP LOCKED", (batch,)).fetchall()
            crash_at = rng.randrange(len(rows)) if rows and rng.random() < crash_rate else None
            for i, (oid, agg, payload) in enumerate(rows):
                if i == crash_at:
                    raise RelayCrash                # dies after publishing i rows, before marking any
                log.append(agg, {"outbox_id": oid, **payload})
            db.execute("UPDATE outbox SET published = true WHERE id = ANY(%s)", ([r[0] for r in rows],))
        return len(rows)
    except RelayCrash:
        return -1

rng, log = random.Random(4), Log(4)
for sale_id in range(2000):
    sell(sale_id, crash=rng.random() < 0.05)       # same crash rate and seed as the dual write
relay_rng, polls = random.Random(11), 0
while True:
    polls += 1
    if relay_batch(log, relay_rng, crash_rate=0.2) == 0:
        break

applied, ignored = set(), 0                        # the consumer's dedupe set (a table with a unique key in real life)
for p in range(4):
    for _, event in log.read("indexer", p, n=10**6)[1]:
        if event["outbox_id"] in applied:
            ignored += 1
        else:
            applied.add(event["outbox_id"])
sales = db.execute("SELECT count(*) FROM sales").fetchone()[0]
records = sum(len(p) for p in log.parts)
print(f"sales {sales}, log records {records}, duplicates in the log {records - len(applied)}")
print(f"consumer applied {len(applied)} distinct events and ignored {ignored}; sales with no event: {sales - len(applied)}")
```

Output:

```text
sales 1913, log records 2157, duplicates in the log 244
consumer applied 1913 distinct events and ignored 244; sales with no event: 0
```

The 87 service crashes now fall inside the transaction, so each rolls back the sale and its event together: the buyer gets an error and can retry, and no event is invented. All 1,913 committed sales have an event, so no sale is lost. The log holds 2,157 records because relay crashes republished 244. The consumer ignored exactly those 244 by outbox id and applied 1,913. The crash that lost 87 events in section 1 now costs nothing that a retry cannot repair, since the service's work finishes at the commit and publishing is a different process that can be retried.

![[diagram: 09-outbox-relay | The sale and its event commit together. The relay may repeat a row. Consumers drop the repeat by event id.]]

Two details decide whether this works in production. The first is a trap with ids. An identity column hands out a number when the row is inserted, not when the transaction commits. The next block has two parts. The first holds one transaction open while a later one commits, then compares a relay that remembers the last id with a relay that reads the `published` flag. The second runs two transactions on one seat and prints what the relay publishes, in which order, and what a consumer ends with.

```python
# l09_gap.py: ids are handed out when a row is inserted, not when it commits. A relay that remembers "last id seen" can skip an event. Continues l09_outbox (db, DSN, Jsonb and the outbox table).
import threading, time, psycopg

db.execute("TRUNCATE outbox RESTART IDENTITY")
slow = psycopg.connect(f"{DSN} dbname=l09")        # not autocommit: its transaction stays open
slow.execute("INSERT INTO outbox (aggregate_id, type, payload) VALUES (1, 'SeatSold', '{}')")   # takes id 1, not yet committed
db.execute("INSERT INTO outbox (aggregate_id, type, payload) VALUES (2, 'SeatSold', '{}')")     # takes id 2, commits at once

last_seen = 0                                      # relay A: a cursor on the id
batch = db.execute("SELECT id FROM outbox WHERE id > %s ORDER BY id", (last_seen,)).fetchall()
last_seen = batch[-1][0]
print("cursor relay publishes", [r[0] for r in batch])
flagged = [r[0] for r in db.execute("UPDATE outbox SET published = true WHERE NOT published RETURNING id")]
print("flag relay publishes  ", flagged)

slow.commit()                                      # id 1 commits late
print("cursor relay, next poll:", [r[0] for r in db.execute("SELECT id FROM outbox WHERE id > %s", (last_seen,))])
print("flag relay, next poll:  ", [r[0] for r in db.execute("UPDATE outbox SET published = true WHERE NOT published RETURNING id")])

# Order for one seat. Both transactions touch seat 7; T1 locks the seat first, T2 inserts its outbox row first and then waits for the lock.
db.execute("DROP TABLE IF EXISTS seat")
db.execute("CREATE TABLE seat (seat_id int PRIMARY KEY, status text, version int)")
db.execute("INSERT INTO seat VALUES (7, 'free', 0)")
db.execute("TRUNCATE outbox RESTART IDENTITY")
t1 = psycopg.connect(f"{DSN} dbname=l09", autocommit=True)
t2 = psycopg.connect(f"{DSN} dbname=l09", autocommit=True)
t1.execute("BEGIN")
v1 = t1.execute("UPDATE seat SET status = 'held', version = version + 1 WHERE seat_id = 7 RETURNING version").fetchone()[0]   # T1 takes the row lock

def second():                                      # T2 writes its outbox row BEFORE the statement that locks the seat
    t2.execute("BEGIN")
    oid = t2.execute("INSERT INTO outbox (aggregate_id, type, payload) VALUES (7, 'T2: sold', '{}') RETURNING id").fetchone()[0]
    v2 = t2.execute("UPDATE seat SET status = 'sold', version = version + 1 WHERE seat_id = 7 RETURNING version").fetchone()[0]   # waits for T1
    t2.execute("UPDATE outbox SET payload = %s WHERE id = %s", (Jsonb({"status": "sold", "version": v2}), oid))
    t2.execute("COMMIT")

worker = threading.Thread(target=second)
worker.start()
while not db.execute("SELECT count(*) FROM pg_stat_activity WHERE wait_event_type = 'Lock'").fetchone()[0]:
    time.sleep(0.05)                               # T2 now holds outbox id 1 and waits on the seat
t1.execute("INSERT INTO outbox (aggregate_id, type, payload) VALUES (7, 'T1: held', %s)", (Jsonb({"status": "held", "version": v1}),))
t1.execute("COMMIT")
worker.join()

published = db.execute("SELECT type, payload FROM outbox ORDER BY id").fetchall()      # the relay publishes in id order
print("relay publishes:", [t for t, _ in published])
print("seat in the database:", db.execute("SELECT status, version FROM seat").fetchone())
plain, guarded = None, (None, 0)
for _, p in published:
    plain = p["status"]                                              # apply in arrival order
    if p["version"] > guarded[1]:                                    # apply only a newer version
        guarded = (p["status"], p["version"])
print("consumer in arrival order ends with:", plain, "; with a version check:", guarded[0])
t1.close(); t2.close(); slow.close()
```

Output:

```text
cursor relay publishes [2]
flag relay publishes   [2]
cursor relay, next poll: []
flag relay, next poll:   [1]
relay publishes: ['T2: sold', 'T1: held']
seat in the database: ('sold', 2)
consumer in arrival order ends with: held ; with a version check: sold
```

The cursor relay saw id 2, moved to 2, and will never see id 1 when it commits. The flag relay delivered 1 late, so it lost nothing, and a late event is the safe failure. The second part shows when order for one aggregate survives. T1 locked seat 7 first. T2 inserted its outbox row, which took id 1, and then waited for the lock. T1 inserted its row, which took id 2, and committed, and then T2 committed. The relay publishes in id order, so it sent "sold" before "held". The database says sold, and a consumer that applies events in arrival order ends with held. The version check of section 7 ends with sold. So the rule is to insert the outbox row after the statement that locks the aggregate's row, as `sell` does: two writers of one seat then serialize on the lock, and the second cannot take the lower id. A writer that inserts first and then waits breaks it, and only a version taken from the locked row, carried in the event and checked by the consumer, repairs it. Order between different aggregates is not promised, and by section 3 nobody needs it.

The second detail is scale. Two relays using `SKIP LOCKED` take different batches and can publish them out of order. If order matters per aggregate, run one relay per shard of the aggregate id, or one relay. Delete or archive published rows on a schedule, and index the unpublished ones, so the table stays small.

## 6. Change data capture

Change data capture (CDC) reads the database's own log instead of a table the application writes. PostgreSQL's write-ahead log (WAL) already records every committed change. **Logical decoding** turns it into row changes. A **replication slot** is a named, persistent position in that stream: the documentation calls a slot "a stream of changes that can be replayed to a client in the order they were made", and slots persist across crashes [PGLogical]. An output plugin chooses the format. The microservices.io page lists the same idea for MySQL's binlog and DynamoDB streams, and its drawbacks: it is database specific and "tricky to avoid duplicate publishing" [LogTailing].

I ran this on PostgreSQL 16.2, started with `wal_level=logical`. The build in this environment does not include the `test_decoding` plugin, so I used the built-in `pgoutput` plugin, which sends a binary protocol, and wrote a small decoder from the message formats in the documentation [PGLogicalFormats]. It reads only text-format columns and the message types this run produces. The script makes four committed transactions and one rolled back, then reads the slot.

```python
# l09_cdc.py: change data capture with PostgreSQL 16 logical decoding (pgoutput plugin) and a small decoder of my own. Uses fresh() from l09_dualwrite.
import struct, psycopg

cdc = fresh("l09cdc")
cdc.execute("CREATE TABLE seats (event_id int, seat_id int, status text, version int, PRIMARY KEY (event_id, seat_id))")
cdc.execute("CREATE TABLE orders (order_id int PRIMARY KEY, event_id int, seat_id int)")
cdc.execute("CREATE TABLE filler (id int, pad text)")        # not published; used to produce unrelated WAL
cdc.execute("CREATE PUBLICATION box_office FOR TABLE seats, orders")
cdc.execute("SELECT pg_create_logical_replication_slot('search_feed', 'pgoutput')")

with cdc.transaction():
    cdc.execute("INSERT INTO seats VALUES (1, 7, 'free', 0), (1, 8, 'free', 0)")
with cdc.transaction():                                        # two holds in one transaction
    cdc.execute("UPDATE seats SET status = 'held', version = 1 WHERE seat_id IN (7, 8)")
with cdc.transaction():                                        # a sale touches two tables
    cdc.execute("UPDATE seats SET status = 'sold', version = 2 WHERE seat_id = 7")
    cdc.execute("INSERT INTO orders VALUES (1001, 1, 7)")
cdc.execute("UPDATE seats SET status = 'free', version = 2 WHERE seat_id = 8")   # the hold on seat 8 expires
with cdc.transaction():                                        # a rolled-back change must never appear
    cdc.execute("UPDATE seats SET status = 'sold' WHERE seat_id = 8")
    raise psycopg.Rollback()

QUERY = ("SELECT data FROM pg_logical_slot_{}_binary_changes('search_feed', NULL, NULL, "
         "'proto_version', '1', 'publication_names', 'box_office')")
relations = {}

def cstring(b, i):
    j = b.index(0, i)
    return b[i:j].decode(), j + 1

def tuple_data(b, i, cols):
    (n,), i, row = struct.unpack_from(">h", b, i), i + 2, {}
    for c in range(n):
        kind, i = chr(b[i]), i + 1
        if kind == "t":
            (size,) = struct.unpack_from(">i", b, i)
            row[cols[c]], i = b[i + 4:i + 4 + size].decode(), i + 4 + size
        else:
            row[cols[c]] = None if kind == "n" else "<unchanged>"
    return row, i

def decode(b):
    kind = chr(b[0])
    if kind in "BC":
        return {"B": "BEGIN", "C": "COMMIT"}[kind]
    if kind == "R":
        (oid,) = struct.unpack_from(">i", b, 1)
        _, i = cstring(b, 5)                               # schema name
        name, i = cstring(b, i)
        (n,), i, cols = struct.unpack_from(">h", b, i + 1), i + 3, []   # skip the replica-identity byte
        for _ in range(n):
            col, i = cstring(b, i + 1)
            cols.append(col)
            i += 8                                         # column type oid and type modifier
        relations[oid] = (name, cols)
        return None
    (oid,) = struct.unpack_from(">i", b, 1)
    name, cols = relations[oid]
    if kind == "I":
        return f"  INSERT {name} {tuple_data(b, 6, cols)[0]}"
    if kind == "U":
        i, old = 5, None
        if chr(b[i]) in "KO":
            old, i = tuple_data(b, i + 1, cols)
        return f"  UPDATE {name} {tuple_data(b, i + 1, cols)[0]}   (old row sent: {old is not None})"
    return f"  {kind} {name}"

peeked = [decode(bytes(r[0])) for r in cdc.execute(QUERY.format("peek"))]       # look without consuming
taken = [decode(bytes(r[0])) for r in cdc.execute(QUERY.format("get"))]         # read and confirm
again = cdc.execute(QUERY.format("get")).fetchall()
print("\n".join(m for m in taken if m))
print(f"peek then get returned the same changes: {[m for m in peeked if m] == [m for m in taken if m]}; a second get returned {len(again)} messages")

cdc.execute("SELECT pg_create_logical_replication_slot('idle_consumer', 'pgoutput')")
cdc.execute("INSERT INTO filler SELECT g, repeat('x', 100) FROM generate_series(1, 50000) g")
lag = cdc.execute("SELECT pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) FROM pg_replication_slots "
                  "WHERE slot_name = 'idle_consumer'").fetchone()[0]
print(f"a slot nobody reads is holding more than 5 MB of WAL after 50,000 unrelated inserts: {lag > 5_000_000}")
for slot in ("idle_consumer", "search_feed"):
    cdc.execute("SELECT pg_drop_replication_slot(%s)", (slot,))
print("slots left after dropping both:", cdc.execute("SELECT count(*) FROM pg_replication_slots").fetchone()[0])
```

Output:

```text
BEGIN
  INSERT seats {'event_id': '1', 'seat_id': '7', 'status': 'free', 'version': '0'}
  INSERT seats {'event_id': '1', 'seat_id': '8', 'status': 'free', 'version': '0'}
COMMIT
BEGIN
  UPDATE seats {'event_id': '1', 'seat_id': '7', 'status': 'held', 'version': '1'}   (old row sent: False)
  UPDATE seats {'event_id': '1', 'seat_id': '8', 'status': 'held', 'version': '1'}   (old row sent: False)
COMMIT
BEGIN
  UPDATE seats {'event_id': '1', 'seat_id': '7', 'status': 'sold', 'version': '2'}   (old row sent: False)
  INSERT orders {'order_id': '1001', 'event_id': '1', 'seat_id': '7'}
COMMIT
BEGIN
  UPDATE seats {'event_id': '1', 'seat_id': '8', 'status': 'free', 'version': '2'}   (old row sent: False)
COMMIT
peek then get returned the same changes: True; a second get returned 0 messages
a slot nobody reads is holding more than 5 MB of WAL after 50,000 unrelated inserts: True
slots left after dropping both: 0
```

Read it in five parts.

- A transaction's changes arrive together between `BEGIN` and `COMMIT`, in commit order. The sale changed a seat and inserted an order, and a consumer sees them as one unit.
- The rolled-back update never appears. A consumer sees only committed facts.
- The update messages carry the new row and, by default, no old row. The documentation says the old row or key arrives only when a key column changes or the table has `REPLICA IDENTITY FULL` [PGLogicalFormats]. A consumer that needs the previous state must be given it by setting that option.
- Peeking twice returned the same changes, and one `get` consumed them. Reading and confirming are separate steps, so a reader that dies before confirming is sent them again. The documentation says the same of a crash: a slot's position is saved only at checkpoints, so recent changes may be sent again, and the client must handle a repeat [PGLogical]. A CDC consumer needs the idempotence of section 4.
- A slot nobody reads kept more than 5 MB of WAL after 50,000 inserts into an unrelated table. The documentation's caution is exact: a slot keeps WAL and catalog rows whether or not anything is connected, and in extreme cases the server shuts down to avoid transaction id wraparound [PGLogical]. **Alert on slot lag in bytes, and drop slots you no longer use.**

![[diagram: 09-cdc-fanout | The service is unchanged. The database log feeds a slot; a reader decodes it into a log that several consumers read.]]

When a slot is created over the streaming protocol, PostgreSQL exports a snapshot that shows the database exactly as of the slot's start. A new copy can read its initial state from that snapshot and then apply the stream without a gap [PGLogical]. This is how a CDC tool starts: snapshot first, then follow the log. In practice you do not write the decoder. Debezium is a connector that reads the slot and publishes to Kafka, and its outbox router turns outbox rows into events with the aggregate id as key [DebeziumOutbox].

**Outbox or CDC on business tables?** CDC on the `seats` table needs no change in the service, but every consumer is now bound to your table layout, and a column rename becomes everyone's outage (Lecture 2, section 11). An outbox row is an event you designed. The common pairing is the outbox for the contract and CDC as the relay that reads the outbox table, which removes polling and its lag.

## 7. Keeping derived data in step

A **derived copy** is data computed from the source of truth: a cache entry, a search document, a seat-map byte array. The rule is that a derived copy may be wrong for a while and must be repairable. Four mechanisms make that so.

**Invalidate from the commit.** Lecture 4, section 4 showed the stale-set race and why Facebook deletes cache entries and does not update them. Their invalidation pipeline puts the keys to delete in the SQL statements, and a daemon, mcsqueal, reads each storage server's commit log and sends the deletes to the caches (Facebook's own description, 2013) [Memcache]. That is CDC: the cache is driven by the log, so a delete cannot be forgotten by a code path.

**Version everything.** Events can arrive twice or in a different order, as with retries, parallel consumers, or a cache fill racing an invalidation. The `version` column in the CDC output is the fix: a copy applies an event only if its version is higher than the one it holds. The simulation below applies 1,000 seats' events with local reordering and 5% redelivery.

```python
# l09_derived.py: a derived copy (one entry per seat) fed from the log. Versions make reordering, redelivery and replay harmless (my simulation).
import random

def make_events(seats=1000, seed=5):
    rng, events = random.Random(seed), []
    for s in range(seats):
        path = ["held", "sold"] if rng.random() < 0.6 else ["held", "free", "held", "sold"]
        events += [(s, v, status) for v, status in enumerate(path, start=1)]
    return events

def disturb(events, seed):                         # local reordering plus 5% redelivery, as retries and parallel consumers cause
    rng = random.Random(seed)
    sent = events + [e for e in events if rng.random() < 0.05]
    return [e for _, e in sorted(((i + rng.uniform(0, 6), e) for i, e in enumerate(sent)), key=lambda x: x[0])]

def apply(arrivals, guard):
    store = {}                                     # seat -> (version, status)
    for seat, version, status in arrivals:
        if not guard or version > store.get(seat, (0, None))[0]:
            store[seat] = (version, status)
    return store

events = make_events()
truth = {s: (v, st) for s, v, st in events}        # the last event of each seat is the true state
for guard in (False, True):
    store = apply(disturb(events, seed=8), guard)
    wrong = sum(store[s] != truth[s] for s in truth)
    print(f"apply in arrival order, version guard {'on ' if guard else 'off'}: {wrong} of {len(truth)} seats wrong")
rebuilt = apply(disturb(events, seed=99), guard=True)       # rebuild: replay the whole log into an empty store
print("rebuild from offset 0 into an empty store equals the truth:", rebuilt == truth)
```

Output:

```text
apply in arrival order, version guard off: 394 of 1000 seats wrong
apply in arrival order, version guard on : 0 of 1000 seats wrong
rebuild from offset 0 into an empty store equals the truth: True
```

In arrival order, 394 of 1,000 seats end wrong. With the version guard, none do. Deletes need a version too: store a tombstone with the delete's version, or a late update will bring the row back.

**Rebuild by replay.** The last line shows the property that justifies the log. Replaying everything into an empty store gives the correct state, so a corrupted or newly designed copy is rebuilt and not repaired. A rebuild needs the history: the log's retention, or compaction, or a snapshot plus the stream from the snapshot's offset. The last is the exported-snapshot method of section 6.

**Keep a backstop.** Give every cache entry a TTL (Lecture 4, section 3) even when the log drives invalidation. A lost or poisoned event then costs one TTL of staleness and not forever. For a search index, run a periodic comparison of a sample of documents against the database and alert on any mismatch. Event-driven copies fail quietly, and the comparison is what makes the failure loud.

**Backfill.** To add a new consumer, such as a new search index, copy the table at a recorded point, then apply the log from that point. The version guard makes the overlap harmless.

## 8. Search: the inverted index and BM25

Searching "jazz lisbon" by scanning every event's text reads all of it, every time. An **inverted index** inverts the relation. For each word it stores the list of documents that contain it, with the count in each. A query then reads the lists for its words and nothing else. PostgreSQL's documentation describes its GIN index in the same terms: an entry for each word with a compressed list of matching places [PGFTSIndexes].

A hit list must be ordered. BM25 is the standard scoring rule. Robertson and Zaragoza define a term's weight as an idf factor, rarer words count more, times a saturating function of the term's count in the document, normalized by document length [BM25Paper]. With $N$ documents and $n$ of them containing the term, their equation 3.3 gives $\mathrm{idf}=\ln\frac{N-n+0.5}{n+0.5}$. Equation 3.15 gives the weight for a document of length $dl$:

$$w=\mathrm{idf}\cdot\frac{tf}{k_1\left((1-b)+b\,\frac{dl}{avdl}\right)+tf}$$

Saturation means that repeating a word has diminishing value. Length normalization means a short title that matches beats a long text that matches by chance. The paper suggests $0.5<b<0.8$ and $1.2<k_1<2$ as reasonable in many settings [BM25Paper], and Lucene defaults to $k_1=1.2$, $b=0.75$ [LuceneBM25]. The script builds the index over 40 made-up Box Office events, scores "jazz lisbon", and checks the index against a scan.

```python
# l09_index.py: an inverted index and BM25 by hand on 40 made-up Box Office events (Robertson and Zaragoza 2009, equations 3.3 and 3.15).
import math, random, re

rng = random.Random(9)
performers = ["Midnight Orchestra", "Blue Harbor Quartet", "The Paper Tigers", "Aurora Brass", "Stone Garden", "Velvet Static"]
kinds = ["jazz night", "rock festival", "classical gala", "comedy show", "folk evening", "opera night"]
cities = ["Lisbon", "Austin", "Berlin", "Osaka", "Denver", "Toronto"]
extras = ["acoustic", "summer", "reunion", "tour", "sold", "outdoor", "late", "show"]
docs = {i: " ".join([rng.choice(performers), rng.choice(kinds), "in", rng.choice(cities)] + rng.sample(extras, rng.randrange(0, 4)))
        for i in range(40)}

tokens = lambda text: re.findall(r"[a-z0-9]+", text.lower())
index, length = {}, {}                             # term -> {doc: term frequency}; doc -> length in words
for doc, text in docs.items():
    words = tokens(text)
    length[doc] = len(words)
    for w in words:
        postings = index.setdefault(w, {})
        postings[doc] = postings.get(doc, 0) + 1
N = len(docs)
avdl = sum(length.values()) / N

def idf(term):                                     # equation 3.3
    n = len(index.get(term, ()))
    return math.log((N - n + 0.5) / (n + 0.5))

def part(tf, dl, k1=1.2, b=0.75):                  # the saturating term-frequency factor of equation 3.15
    return tf / (k1 * ((1 - b) + b * dl / avdl) + tf)

def bm25(query):
    scores = {}
    for term in tokens(query):
        for doc, tf in index.get(term, {}).items():
            scores[doc] = scores.get(doc, 0.0) + idf(term) * part(tf, length[doc])
    return sorted(scores.items(), key=lambda kv: (-kv[1], kv[0]))

def scan(query):                                   # no index: read every document
    out = {}
    for doc, text in docs.items():
        words = tokens(text)
        s = sum(idf(t) * part(words.count(t), len(words)) for t in tokens(query) if t in words)
        if s:
            out[doc] = s
    return out

query = "jazz lisbon"
hits = bm25(query)
print(f"{N} documents, {len(index)} distinct terms, average length {avdl:.2f} words")
print(f"'jazz' is in {len(index['jazz'])} documents, 'lisbon' in {len(index['lisbon'])}; the index reads {len(index['jazz']) + len(index['lisbon'])} postings, a scan reads {N} documents")
for doc, score in hits[:3]:
    print(f"  {score:.4f}  doc {doc}: {docs[doc]}")
best = hits[0][0]
tf_j, tf_l = index["jazz"].get(best, 0), index["lisbon"].get(best, 0)
by_hand = idf("jazz") * part(tf_j, length[best]) + idf("lisbon") * part(tf_l, length[best])
print(f"checked: by hand {by_hand:.4f} = idf(jazz) {idf('jazz'):.4f} x {part(tf_j, length[best]):.4f} + idf(lisbon) {idf('lisbon'):.4f} x {part(tf_l, length[best]):.4f}")
print("index scores equal the full scan:", all(abs(s - scan(query)[d]) < 1e-12 for d, s in hits) and len(hits) == len(scan(query)))
print("term frequency 1, 2, 5, 20 in an average-length document:", [round(part(tf, avdl), 3) for tf in (1, 2, 5, 20)])
common = sorted(((len(p), t) for t, p in index.items() if len(p) > N / 2), reverse=True)
print("terms in more than half the documents get a negative idf:", [(t, round(idf(t), 2)) for _, t in common])
```

Output:

```text
40 documents, 39 distinct terms, average length 7.58 words
'jazz' is in 10 documents, 'lisbon' in 6; the index reads 16 postings, a scan reads 40 documents
  1.1546  doc 24: Stone Garden jazz night in Lisbon late tour reunion
  0.8292  doc 16: Velvet Static folk evening in Lisbon
  0.8292  doc 30: Stone Garden rock festival in Lisbon
checked: by hand 1.1546 = idf(jazz) 1.0664 x 0.4221 + idf(lisbon) 1.6692 x 0.4221
index scores equal the full scan: True
term frequency 1, 2, 5, 20 in an average-length document: [0.455, 0.625, 0.806, 0.943]
terms in more than half the documents get a negative idf: [('in', -4.39)]
```

The query reads 16 postings instead of 40 documents. Score 1.1546 is rebuilt by hand from its pieces, and the index and the full scan agree to 12 decimals, which is the check that matters: an index is a faster way to get the same answer. The saturation line shows a word seen 20 times is worth 0.943 and one seen once 0.455, not twenty times as much.

The last line is a warning about equation 3.3. A term in more than half the documents gets a negative idf: "in" appears in all 40 and gets $-4.39$. That is my computation from the paper's formula. A query with such a word would push matching documents down, so an engine or a script needs a rule for common words. Lucene's is to add one inside the logarithm, $\ln\left(1+\frac{N-n+0.5}{n+0.5}\right)$, which is never negative [LuceneBM25]. With it "in" scores 0.0123, and the hit list for "jazz lisbon" comes out in the same order on these 40 events (my check). Do not copy equation 3.3 without such a rule.

PostgreSQL's `ts_rank` is a different rule. It ranks by the frequency of matching lexemes and offers optional length normalization [PGFTSControls]. I did not compare its order with BM25's, so do not assume they agree.

## 9. When the database is enough, and when search is its own system

Before adding a search engine, try the database. PostgreSQL stores a document as a `tsvector`, matches with `@@`, and speeds it with a GIN index [PGFTSIndexes]. The script generates 200,000 events from the same vocabulary, queries them three ways, and writes a new row to see when it can be found.

```python
# l09_fts.py: PostgreSQL 16 full-text search on 200,000 generated Box Office events: a scan, then a GIN index, then a write. Uses fresh() from l09_dualwrite.
import re, time

fts = fresh("l09fts")
fts.execute("SELECT setseed(0.42)")
fts.execute("""CREATE TABLE events (id serial PRIMARY KEY, title text NOT NULL,
               doc tsvector GENERATED ALWAYS AS (to_tsvector('english', title)) STORED)""")
fts.execute("""INSERT INTO events (title)
    SELECT (ARRAY['Midnight Orchestra','Blue Harbor Quartet','The Paper Tigers','Aurora Brass','Stone Garden','Velvet Static'])[1 + floor(random() * 6)::int]
        || ' ' || (ARRAY['jazz night','rock festival','classical gala','comedy show','folk evening','opera night'])[1 + floor(random() * 6)::int]
        || ' in ' || (ARRAY['Lisbon','Austin','Berlin','Osaka','Denver','Toronto'])[1 + floor(random() * 6)::int]
    FROM generate_series(1, 200000)""")
fts.execute("ANALYZE events")

Q = "SELECT count(*) FROM events WHERE doc @@ to_tsquery('english', 'jazz & lisbon')"
def nodes(sql):
    plan = [r[0] for r in fts.execute("EXPLAIN " + sql)]
    return [m for line in plan for m in re.findall(r"(Seq Scan|Bitmap Index Scan|Bitmap Heap Scan)", line)]
def seconds(sql, runs=5):
    t = time.perf_counter()
    for _ in range(runs):
        fts.execute(sql, prepare=False).fetchall()    # no cached plan, so the settings below take effect
    return (time.perf_counter() - t) / runs

print("matches for 'jazz & lisbon':", fts.execute(Q).fetchone()[0], "of 200,000")
print("ILIKE '%jazz%' plan nodes:    ", nodes("SELECT count(*) FROM events WHERE title ILIKE '%jazz%'"))
print("without an index, plan nodes: ", nodes(Q))
fts.execute("CREATE INDEX events_doc_gin ON events USING gin (doc)")
fts.execute("ANALYZE events")
print("with a GIN index, plan nodes: ", nodes(Q))
size = lambda rel: fts.execute("SELECT pg_relation_size(%s) / 1048576", (rel,)).fetchone()[0]
print(f"table {size('events')} MB, GIN index {size('events_doc_gin')} MB")

fts.execute("INSERT INTO events (title) VALUES ('Aurora Brass polka marathon in Reykjavik')")
RARE = "SELECT count(*) FROM events WHERE doc @@ to_tsquery('english', 'polka & reykjavik')"
print("a row written a moment ago is found by the next query:", fts.execute(RARE).fetchone()[0] == 1)
fast = seconds(RARE)
fts.execute("SET enable_bitmapscan = off")                    # forbid the index to time the scan
fts.execute("SET enable_indexscan = off")
scan = seconds(RARE)
fts.execute("RESET enable_bitmapscan")
fts.execute("RESET enable_indexscan")
print(f"one match in 200,001 rows, index against scan: more than 10x faster: {scan / fast > 10}")
```

Output:

```text
matches for 'jazz & lisbon': 5493 of 200,000
ILIKE '%jazz%' plan nodes:     ['Seq Scan']
without an index, plan nodes:  ['Seq Scan']
with a GIN index, plan nodes:  ['Bitmap Heap Scan', 'Bitmap Index Scan']
table 29 MB, GIN index 1 MB
a row written a moment ago is found by the next query: True
one match in 200,001 rows, index against scan: more than 10x faster: True
```

5,493 events match. `ILIKE '%jazz%'` and the unindexed query both read the whole table (`Seq Scan`), and the GIN index changed the plan to a bitmap index scan. The index is 1 MB for a 29 MB table, because this vocabulary has few distinct words. For a query that matches one row in 200,001 the index was more than ten times faster than a scan on this machine. The row written a moment ago was found by the next query, since the index is updated in the same transaction as the row. **That is the main advantage of the database: no second system, no lag, no copy to repair.**

What it does not give you, and the point at which to move:

- **Relevance work.** `ts_rank` has the frequency and length options of section 8 and little more. The documentation says ranking requires reading the `tsvector` of every matching document, which can be slow when there are many matches [PGFTSControls]. A search team tuning field weights, synonyms and typo tolerance wants an engine built for it.
- **Load.** Search queries share the primary's CPU and cache with holds and sales. A replica helps, and a separate engine isolates the load completely.
- **Shape of the corpus.** Many languages, faceted counts, "more like this".

If you move, the engine is a **derived copy**, fed by sections 5 to 7. It is also a sharded system (Lecture 5, section 5). Each shard indexes its own documents, so a query goes to every shard and the results are merged, the scatter-gather of that lecture. Each shard computes $N$ and $n$ from its own documents, so idf differs by shard unless statistics are shared. Popular queries are cached in front (Lecture 4). To **rebuild without downtime**, my design is: build a second index from a snapshot, apply the log from the snapshot's offset until it is caught up, compare counts and a sample of queries, switch readers to it, and keep the old index for a rollback window. The version guard of section 7 makes the overlap safe.

## 10. How fresh is the copy?

Every derived copy is late by some amount. Say how much, in seconds, in the requirement. The stages in order: the transaction commits; the relay or the slot picks it up; the log and the consumer deliver it; the indexer batches it; the engine makes it searchable. Elasticsearch's own page says a stored document is searchable "within 1 second" [ESNRT]. The delay is the refresh interval, a setting [ESSettings]. The same page says that when `index.refresh_interval` is not set explicitly, a shard that has had no search traffic for `index.search.idle.after`, 30 seconds by default, gets no background refresh until a search arrives [ESSettings]. A setting made for bulk loading can quietly become your freshness number.

This model is mine. Its stage times are assumptions: relay polls every 200 ms, the consumer adds 50 ms on average, the indexer sends a batch every 500 ms. It runs 100,000 events at 100 per second. One run has the consumer down for 30 seconds and then draining at 300 per second.

```python
# l09_lag.py: how long after a commit can a search see the change? (my model; every stage time is an assumption)
import random

def freshness(refresh, stall, seed=1, n=100_000, rate=100, drain=300):
    rng, lags = random.Random(seed), []
    for i in range(n):
        commit = i / rate
        t = commit + rng.uniform(0, 0.2) + 0.01              # relay polls every 200 ms
        t += rng.expovariate(1 / 0.05)                       # log and consumer: mean 50 ms
        if stall and stall[0] <= t < stall[1]:               # the consumer is down for 30 s, then drains at 300 events/s
            t = stall[1] + (t - stall[0]) * rate / drain
        t += rng.uniform(0, 0.5)                             # the indexer sends a bulk request every 500 ms
        t += rng.uniform(0, refresh)                         # the engine makes new documents searchable at its next refresh
        lags.append(t - commit)
    lags.sort()
    pct = lambda q: lags[int(q * (n - 1))]
    return pct(0.5), pct(0.99), pct(0.999), sum(l <= 5 for l in lags) / n

print("refresh  stall   p50      p99      p99.9    within 5 s")
for refresh, stall in ((1, None), (1, (400, 430)), (30, None)):
    p50, p99, p999, ok = freshness(refresh, stall)
    print(f"{refresh:>4} s  {'30 s' if stall else 'none'}  {p50:6.2f} s {p99:6.2f} s {p999:7.2f} s  {ok:7.2%}")
```

Output:

```text
refresh  stall   p50      p99      p99.9    within 5 s
   1 s  none    0.91 s   1.60 s    1.73 s  100.00%
   1 s  30 s    0.93 s  24.23 s   30.25 s   97.00%
  30 s  none   15.54 s  30.11 s   30.52 s   15.31%
```

With a 1-second refresh the median is 0.91 s and the 99th percentile 1.60 s. A 30-second stall leaves the median alone and moves the 99th percentile to 24.23 s: only 97.00% of changes meet a 5-second target, and the median would never show it. With a 30-second refresh, 15.31% do. A freshness target belongs on a high percentile, as in Lecture 1, section 4.

**Measure it as an SLI.** Stamp each event with its commit time. When the indexer's change becomes searchable, emit the difference. Also watch the consumer's lag in offsets, which is the leading indicator, and the slot's lag in bytes (section 6).

**Read your writes.** An organizer who edits an event and searches for it at once, and does not see the change, will file a bug. Options: read the organizer's own events from the database; return the new version in the response and have the search request wait or fall back until the index reports that version; or say "updating". The version of section 7 is what makes the second possible.

## 11. SQS or a log?

Lecture 4 deferred this question. It turns on what you need, not on which is more modern.

| Need | Queue (SQS) | Log (Kafka-style) |
|---|---|---|
| Hand each job to one worker, retry one failed job, park it in a dead-letter queue | Built in (Lecture 4, section 9) | Consumer groups: you build it (retry topic or a table). Kafka 4.4 share groups acknowledge each record, count delivery attempts and so allow automated handling of unprocessable records [KafkaDesign], with a dead-letter option [KafkaOps] |
| Several independent consumers of one stream | A queue per consumer, fed by a fan-out | Each group reads the same records |
| Replay, new consumer, rebuild from the start | Not possible: a deleted message is gone | Yes, within retention |
| Order | Standard: best effort [SQSStandard]. FIFO: within a message group ID [SQSFifoLogic] | Within a partition |
| Duplicates | Standard delivers at least once [SQSStandard]. FIFO drops resends for 5 minutes [SQSFifo] | Idempotent producer; consumers still dedupe |
| Retention | 4 days by default, 1 minute to 14 days [SQSQuotas] | Chosen per topic; a week was the docs' example [KafkaDesign] |
| Throughput limit | FIFO: 300 transactions per second per API action and partition without high-throughput mode [SQSQuotas] | By partitions |
| Running it | A managed service with nothing to size | Brokers, partitions, upgrades, or a managed offering |

Box Office's choice, as a default. The **sale events** go to a log: three consumers (email, search, seat-map stream), a search index that must be rebuildable, and per-order order, as in section 3. The **"send this email" jobs** that the email consumer produces go to a queue, since each job is retried alone, parked when it keeps failing, and never replayed. On Kafka 4.4 this split is no longer forced, because share groups acknowledge records one by one and count delivery attempts [KafkaDesign], and a dead-letter topic can be set on a share group [KafkaOps]. One system can then offer both models, and the case for a separate queue becomes operational and not a missing feature. A small system with one consumer and no replay need should use the queue and avoid running a log. The cost of the log is not the code. It is partitions you must choose now (section 3), offsets to monitor and retention to size. The honest reversal condition is the replay requirement. If a design lets search and cache be rebuilt from the database, the log's main advantage is smaller.

## 12. Operating the pipeline

**Poison messages.** A record that makes the consumer crash, a malformed payload or an unhandled case, is read again after every restart, and in a partition it blocks everything behind it. Count attempts. After a limit, copy the record and its error to a dead-letter topic, commit the offset, and page a person. A queue gives you this with a redrive policy (Lecture 4, section 9). With a log's consumer groups you write it; Kafka 4.4's share groups count delivery attempts per record, and a dead-letter topic can be configured on a share group [KafkaDesign] [KafkaOps]. Never skip silently.

**Schema evolution.** An event outlives the code that wrote it: the log holds records from last month. Add fields, never repurpose them, carry a version field, and let consumers ignore what they do not know (Lecture 2, section 11). Replaying a year-old record through today's consumer is a test to run.

**Retention against replay.** Write down how far back a rebuild must reach and set retention above it, or rebuild from a snapshot as in section 7.

**Personal data in an immutable log.** A deletion request meets a structure that is designed not to forget. Choices, best first: keep personal data out of events and send an id to look it up; use compaction with tombstones, since Kafka's page says a null-payload record deletes earlier records with the same key, and that the markers are themselves cleaned later [KafkaDesign], which is a deletion that happens when compaction runs and not at once; or encrypt per person and discard the key, which is my suggestion and not a source's rule. Derived stores need the same deletion, and the replay path must not bring the person back.

**Monitoring.** Consumer lag per group, slot lag in bytes, oldest unpublished outbox row, dead-letter count, and the freshness SLI of section 10. Lecture 7 covers the alerting rules.

## 13. Which store, by access pattern

"Why not DynamoDB?" is the question after any design that names PostgreSQL. The honest answer is by access pattern, not brand. This table is my own judgment on Box Office's patterns, with the documented facts marked.

| Access pattern | A good fit | Why |
|---|---|---|
| Hold one seat if free | PostgreSQL or DynamoDB | One conditional write in both (Lecture 3, section 5); DynamoDB's succeeds only if the condition is true [DynamoCond] |
| Sale: seat and order and payment record, all or nothing | PostgreSQL | An ordinary multi-table transaction. DynamoDB's `TransactWriteItems` does this for up to 100 items and 4 MB [DynamoTx], enough here |
| The seat map of one event | Either | A range read of one event's seats |
| A buyer's orders, newest first; sales by city by week | PostgreSQL | A new question needs an index or a query. In DynamoDB it needs a global secondary index, which is eventually consistent [DynamoGSI], or a design made in advance |
| Keyword search | Search engine, or PostgreSQL's built-in search | Sections 8 to 10 |
| Posters and exported statements | Object storage | Large, written once; S3 gives strong read-after-write consistency [S3Intro] |
| Stream of changes for other systems | A log | Sections 2 to 6. DynamoDB has its own change log, kept up to 24 hours [DynamoStreams] |

DynamoDB could hold Box Office's hold and sale. Its transaction limits are generous for this and a conditional write is the same idea as Lecture 3's guarded `UPDATE`. What would change is the cost of the questions you have not asked yet. The questions are a buyer's order history, a refund report, "all events in Lisbon in March". In PostgreSQL they are a new index or a query. In a key-value store they are a table designed for them before launch, or a global secondary index with its lag, and a hot partition is a risk you design around (Lecture 5, section 4). If the access patterns are all known and few, and the team already runs it, DynamoDB is a reasonable choice. For a system whose invariant spans several rows and whose questions will change, a relational database leaves more doors open, and the whole inventory fits on one machine (Lecture 10, section 2). Say that, and name the number that would reverse it.

## Worked example

Take the 37-second burst of the sale: 15,000 holds at 400 per second, because one primary completes 400 holds per second and a waiting room keeps admissions to that (Lecture 10, section 5). Each hold writes an outbox row. After the burst, 60 rows per second of sales and expiries continue for a few minutes. The 60 is my assumption. The requirement: the seat-map stream and the search index show a change within 2 seconds.

The question is the relay's setting. A relay is a loop with a poll interval and a batch size, so its capacity is batch divided by interval. The script takes four settings and runs the backlog second by second, with lag as backlog over capacity plus half a poll.

```python
# l09_sizing.py: Box Office's sale as outbox rows. 15,000 holds at 400 per second, then 60 rows per second of sales and expiries (ASSUMPTION).
def lag_profile(poll, batch, seconds=600):
    capacity = batch / poll                                  # rows the relay can publish per second
    backlog, worst, over = 0.0, 0.0, 0
    for t in range(seconds):
        arriving = 400 if t < 37 else 200 if t == 37 else 60 if t < 300 else 0
        backlog = max(0.0, backlog + arriving - capacity)
        lag = backlog / capacity + poll / 2                  # time the newest row waits behind the backlog, plus half a poll
        worst, over = max(worst, lag), over + (lag > 2)
    return capacity, worst, over

print("relay setting            rows/s  worst lag  seconds over the 2 s target")
for poll, batch in ((1.0, 100), (0.2, 50), (0.2, 100), (0.05, 100)):
    cap, worst, over = lag_profile(poll, batch)
    print(f"poll {poll:4.2f} s, batch {batch:>3}  {cap:6,.0f}  {worst:7.1f} s  {over:>4}")
```

Output:

```text
relay setting            rows/s  worst lag  seconds over the 2 s target
poll 1.00 s, batch 100     100    112.5 s   305
poll 0.20 s, batch  50     250     22.3 s    61
poll 0.20 s, batch 100     500      0.1 s     0
poll 0.05 s, batch 100   2,000      0.0 s     0
```

At 1 poll per second and a batch of 100, the relay publishes 100 rows per second and 400 arrive, so the backlog grows by 300 per second. It ends the burst 11,200 rows behind, the newest row waits 112.5 seconds, and the lag is above 2 seconds for 305 seconds. This is Lecture 4's queue arithmetic applied to a table. A relay at 0.2-second polls and batches of 50 has capacity 250 and peaks at 22.3 seconds. Polling at 0.2 s with batches of 100 has capacity 500, above the 400 arriving, and lag stays at 0.1 s. Polling at 0.05 s costs 20 queries per second and has 2,000 rows per second of capacity, which leaves room for the sale's 500 per second if the waiting room is dropped.

![[diagram: 09-freshness-lag | Outbox lag during the sale. Capacity below the arrival rate (400 rows per second) never recovers inside the burst.]]

Choose 0.2 s with a batch of 100 for the sale, with a stated condition: it has only 25% headroom over 400. If the load test gives 600 holds per second, a 0.05 s poll costs little. The downstream limit is next: the indexer must sustain the same rate, or the lag moves one stage later and the chart looks the same. The design decision is the number, rows per second at the relay and at the indexer, and the alert is lag in seconds against 2.

## Limits and open questions

- **My models are models.** The crash rates, stage times, burst arrivals and the 60 rows per second are assumptions. The PostgreSQL parts ran on version 16.2; the queue, the consumers and the freshness model are Python, not a broker.
- **I did not run Kafka, SQS or Elasticsearch.** The statements about them come from their documentation as opened on 25 Nov 2026: Kafka 4.4, the current Elasticsearch and SQS pages. Defaults and limits change, so check the version you run.
- **Logical decoding used `pgoutput` and my decoder.** Production uses a tested connector such as Debezium, which also handles schema changes, large transactions and restarts that my script ignores.
- **BM25 here is the paper's form.** Engines differ in the idf variant, analyzers and field weights, and I did not read an engine's source.
- **Exactly once inside Kafka is a narrow guarantee.** I summarized what the design page says. Failure cases at its edges, such as a consumer writing to an outside system, remain the application's.
- **The store table is judgment.** The facts about DynamoDB and S3 are sourced. The advice that follows from them is mine.
- **Open.** Whether a team should run its own log at all, against a managed service, depends on skills and cost, and no number here settles it.

## In practice

- **Never write to a database and a broker in one code path.** Write an outbox row in the transaction, or let CDC read the log.
- **Write the key down.** Every topic has a stated key, why it is the smallest unit that needs order, and the partition count with its reason.
- **Every consumer is idempotent, and the proof is a test.** Deliver each event twice and assert one effect.
- **Put a version and a commit time on every event.** The first makes copies repairable, the second makes freshness measurable.
- **Alert on three lags.** Oldest unpublished outbox row, consumer lag per group, replication slot bytes.
- **Rehearse a rebuild.** Create the index from nothing on a copy and time it. An untested rebuild is a hope.
- **Try the database's own search first,** and write down the measurement that would move you off it.
- **Treat the outbox as a product.** Delete or archive published rows on a schedule, index only the unpublished ones, and alert on the age of the oldest unpublished row. A relay that stops is silent until a customer notices.
- **Name the replay horizon.** Write down how far back a rebuild can reach and what is rebuilt from a snapshot beyond it. A retention setting changed for cost can quietly end the ability to replay.
- **Choose a queue or a log from the need,** and write the need next to the choice: replay, several consumers, order by key, or one job per worker.

## Explain it back

<details><summary>Explain to a colleague why the service must not publish to the broker after committing, and what you do instead.</summary>

A good explanation covers:
- Two writes to two systems share no transaction, so a crash between them loses the event, or the other order invents one. Show the 87 and 87 out of 2,000.
- Retries and a synchronous publish do not fix it.
- The outbox row is written in the sale's transaction, so one commit decides, and a relay publishes it later.
- The relay can repeat a row, so consumers dedupe by id.
- CDC is the other fix: read the database log, with the cost of coupling to table layout and a slot that must be watched.
</details>

<details><summary>Explain what "exactly once" means, using a consumer that sends emails.</summary>

A good explanation covers:
- The crash falls between the effect and the offset commit; the order chosen gives at most once or at least once.
- Exactly once is at least once plus an effect that happens once: the dedupe key stored with the effect, an upsert, or an idempotency key given to the email provider.
- Kafka's transactions cover read, process and write inside Kafka, and for an outside system the offset goes where the output goes.
- A deduplication window, such as SQS FIFO's 5 minutes, is bounded.
</details>

<details><summary>Explain why a log can rebuild a search index and a queue cannot, and what limits the rebuild.</summary>

A good explanation covers:
- Reading does not delete, and each reader has its own offset, so a new index replays from the start.
- A queue deletes on acknowledgement.
- Retention bounds the replay, so compaction, or a snapshot plus the stream from its offset, covers older state.
- A version guard makes duplicates and overlap harmless.
- The rebuild is run as a drill, and the old index is kept until the new one is checked.
</details>

## Interview questions

<details><summary>Order events must reach the email service, the search index and the seat-map stream. Do you use SQS or a Kafka-style log?</summary>

**Model answer.** I ask what each consumer needs. Three consumers want the same events, search must be rebuildable, and order matters per order. That is a log, keyed by order id, with partition count chosen up front. The email jobs themselves go to a queue, because each is retried alone and parked in a dead-letter queue when it keeps failing. The log's price is partitions, offsets and retention to run. I say what reverses it: one consumer and no replay need means a queue and no log.

**Common weak answer.** "Kafka, because it scales." It names a tool and skips the need: it does not say what is replayed, what is ordered, or what it costs to run.

**Follow-up.** Could SQS FIFO give you the ordering? *Answer:* Yes, within a message group ID, with the group ID as the order id [SQSFifoLogic]. Not the replay or the separate consumer positions, and without high-throughput mode a FIFO partition is limited to 300 transactions per second per action [SQSQuotas].
</details>

<details><summary>A consumer processed the same order twice. How did that happen and what do you change?</summary>

**Model answer.** At-least-once delivery makes this normal. The consumer acted, then crashed before committing its offset, or the relay republished after a crash, or a slot sent a change again. The change is in the consumer, not the broker: record the event id (the outbox id) in the same transaction as the effect, and skip an id already seen, or make the effect an upsert by key with a version guard. For an outside effect such as email, pass an idempotency key. Then test it by delivering every event twice.

**Common weak answer.** "Turn on exactly-once." That setting covers parts of one system's own writes. The crash between an outside effect and the offset is still the consumer's.

**Follow-up.** The dedupe set grows forever. *Answer:* Keep ids for the longest redelivery window, or use a per-key version so no id set is needed. Say the window out loud.
</details>

<details><summary>Design keyword search over events, with filters by city and date. What do you say about freshness?</summary>

**Model answer.** Start with the database: a `tsvector` column with a GIN index covers a corpus of this size, and the change is visible in the same transaction. I would measure it on the real data. If relevance tuning, facets or the primary's load say no, I add an engine as a derived copy: events flow through the outbox to a log and an indexer, with a version guard. I state the freshness target, for example 99% within 5 seconds, measure it from the commit time, and name the stages: relay, consumer, indexer batch, refresh interval. An organizer's own edits are read from the database, so they see them at once. I would shard by event, query every shard and merge, and cache popular queries.

**Common weak answer.** "Use Elasticsearch" with no source of truth, no feed, no staleness and no reason the database could not do it.

**Follow-up.** Rank results by relevance. *Answer:* BM25: rarer words weigh more, repeats saturate, short documents are favored. Tune $k_1$ and $b$ against judged queries and add field weights.
</details>

<details><summary>Search shows changes minutes late. How do you find the cause?</summary>

**Model answer.** I follow one event through the stages, using its commit time. Oldest unpublished outbox row, or slot lag in bytes, tells me if the relay is behind. Consumer lag in offsets tells me if the log is backed up. The indexer's bulk rate tells me about the batch stage. The refresh interval and idle-shard behavior tell me about the engine's last step. A stall shows in the 99th percentile before the median, so I look at percentiles, not averages.

**Common weak answer.** "Restart the indexer." That hides the stage that fell behind, and it can lose the evidence.

**Follow-up.** Lag is growing at 300 rows per second. *Answer:* Arrivals exceed capacity at some stage. Find it, scale or batch that stage, and decide what to shed while it drains, as in Lecture 4.
</details>

<details><summary>You must rebuild the search index with a new analyzer and no downtime. What do you do?</summary>

**Model answer.** Build a second index beside the old one from a snapshot, recording the log offset. Apply events from that offset until lag is near zero. Version guards make the overlap safe. Compare counts and a sample of queries. Switch readers, keep the old index for a rollback window, and then drop it. If the log's retention is shorter than the rebuild needs, use a snapshot of the table.

**Common weak answer.** "Delete the index and re-index." Search is down for the whole rebuild, and changes during it are lost.

**Follow-up.** Events change during the copy. *Answer:* That is why the stream starts at the snapshot's offset. Changes made after the snapshot are in the log, and the version guard makes a repeat harmless.
</details>

<details><summary>Why not DynamoDB for Box Office's seats?</summary>

**Model answer.** It could work. A conditional write holds a seat [DynamoCond], and `TransactWriteItems` handles a sale of a few items [DynamoTx]. I decide by access pattern. The inventory is 100 MB and the invariant spans seat, order and payment, which a relational transaction states directly. The questions I expect to add, such as order history and refund reports, are an index or a query in PostgreSQL. In DynamoDB they are tables designed in advance or an eventually consistent global index [DynamoGSI]. I would choose DynamoDB if the patterns were few, known and key-shaped, and the team ran it. I say the number that reverses it.

**Common weak answer.** "SQL is better" or "NoSQL scales." Neither names an access pattern, an invariant or a cost.

**Follow-up.** What would you add to a DynamoDB design to feed search? *Answer:* Its change stream, which keeps item changes up to 24 hours [DynamoStreams], into a log and an indexer. The same rules apply: duplicates, versions, a rebuild path.
</details>

<details><summary>In a chat service, how do you keep messages in order?</summary>

**Model answer.** Order matters within a conversation, so the conversation id is the partition key and the store assigns a sequence number per conversation when it writes. Clients show messages by that number and notice a gap. No order is promised across conversations. I choose the partition count with room, since changing it moves keys. A hot conversation is the one case to watch.

**Common weak answer.** "Use timestamps." Clocks on different machines disagree, and two messages in one millisecond tie.

**Follow-up.** A group has 100,000 members. *Answer:* The message is still one record in one partition. The fan-out to members is a separate step, and I would read it on demand and not write 100,000 copies. That is my design and not a published rule.
</details>

## Check yourself

<details><summary>How many sales lost their event in the commit-then-publish run, and why did the outbox run lose none?</summary>

87 of 2,000. The outbox writes the event in the sale's transaction, and the relay's crashes only repeated 244 rows, which the consumer ignored by id.
</details>

<details><summary>Why did 19 of 200 orders arrive out of order without a key?</summary>

The producer scattered one order's events across partitions, and partitions are read at different speeds. Keyed by order id, none did.
</details>

<details><summary>Why can a cursor relay on an identity column lose an event, and a flag relay not?</summary>

Ids are assigned at insert, not at commit. A relay that remembers the last id moves past an id that has not committed yet. A relay that reads unpublished rows sees it when it commits, so it can be late but not lost.
</details>

<details><summary>What do 4 to 5 partitions and a busiest partition at 64% each show?</summary>

The first moves 80% of keys, so repartitioning breaks per-key order during the change and is a migration. The second shows that keying by event id sent 64% of a sale's messages to one partition, where event and seat gave 13%.
</details>

<details><summary>Why does a 30-second refresh interval put only 15.31% of changes inside 5 seconds?</summary>

A change waits for the next refresh, which is uniform over 30 seconds in my model, so most waits are above 5 seconds. The median is 15.54 s.
</details>

## References
