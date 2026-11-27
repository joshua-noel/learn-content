---
format: 2
course: system-design
order: 2
slug: api-contracts-safe-change
title: API contracts and safe change
promise: Design an API boundary whose errors tell callers what to do, whose retries cannot double an effect even when a server dies mid-request, and whose changes you can classify as safe or breaking.
visibility: public
video: false
minutes: 45
objectives:
  - Explain why a timeout leaves the outcome of a request unknown, and which HTTP methods may be retried automatically.
  - Design an idempotency-key flow, including the replay, conflict, reuse and stuck-key recovery cases.
  - Choose status codes and error bodies that separate retriable from non-retriable failures, including 429 against 503, and paginate a list with a cursor.
  - Classify a proposed change to a request or response as backward compatible, forward compatible, both or neither, and name a change that no schema check can catch.
  - List what can go wrong when a payment provider reports the outcome by webhook.
prerequisites:
  - requirements-workload-slos
sources:
  - { id: HTTP9110, title: "RFC 9110, HTTP Semantics", url: "https://httpwg.org/specs/rfc9110.html", used_for: "sections 9.2.2 (idempotent methods), 9.3.4 (PUT), 10.2.3 (Retry-After), 13.1.1 (If-Match), 15.3.3 (202), 15.5.10 (409), 15.5.13 (412), 15.5.21 (422), 15.6.4 (503)" }
  - { id: RFC6585, title: "RFC 6585, Additional HTTP Status Codes (April 2012), section 4: 429 Too Many Requests", url: "https://www.rfc-editor.org/rfc/rfc6585", used_for: "the definition of 429, Retry-After, not cacheable" }
  - { id: RateLimit, title: "IETF Internet-Draft draft-ietf-httpapi-ratelimit-headers-12, RateLimit header fields for HTTP (20 November 2026)", url: "https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/", used_for: "RateLimit-Policy and RateLimit header fields; draft status" }
  - { id: AIP158, title: "Google API Improvement Proposal AIP-158: Pagination (approved; text read from the aip-dev repository, 25 Nov 2026)", url: "https://google.aip.dev/158", used_for: "page_size, page_token, next_page_token, opaque tokens, pagination from the start" }
  - { id: Brandur, title: "Brandur Leach, Implementing Stripe-like Idempotency Keys in Postgres (27 October 2017)", url: "https://brandur.org/idempotency-keys", used_for: "foreign state mutations, atomic phases, recovery points, locked_at, key unique per user" }
  - { id: StripeWebhooks, title: "Stripe documentation: Receive Stripe events in your webhook endpoint (opened 25 Nov 2026)", url: "https://docs.stripe.com/webhooks", used_for: "one provider's webhook rules: quick 2xx, signature over timestamp and raw body, duplicates, no ordering guarantee, retries for up to three days" }
  - { id: MDNSSE, title: "MDN, Using server-sent events (opened 25 Nov 2026)", url: "https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events", used_for: "one-way connection, text/event-stream, six-connection limit over HTTP/1.1" }
  - { id: Proto3, title: "Protocol Buffers Language Guide (proto3), field numbers and reserved fields (opened 25 Nov 2026)", url: "https://protobuf.dev/programming-guides/proto3/", used_for: "field numbers must never be reused; reserved" }
  - { id: ConfluentEvolution, title: "Confluent Schema Registry documentation: Schema evolution and compatibility (opened 25 Nov 2026)", url: "https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html", used_for: "the definitions of backward and forward compatibility as used for schemas" }
  - { id: PGInsert, title: "PostgreSQL documentation (version 16), INSERT: ON CONFLICT", url: "https://www.postgresql.org/docs/16/sql-insert.html", used_for: "ON CONFLICT DO UPDATE guarantees an atomic insert or update outcome" }
  - { id: PGUnique, title: "PostgreSQL documentation (version 16), 64.5 Index Uniqueness Checks", url: "https://www.postgresql.org/docs/16/index-unique-checks.html", used_for: "a would-be inserter waits for the other transaction to end" }
  - { id: HelloDelivery, title: "Hello Interview, System Design Delivery Framework (opened 25 Nov 2026)", url: "https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery", used_for: "protocol choice in an interview: REST by default, GraphQL, RPC" }
  - { id: OpenAPI, title: "OpenAPI Specification 3.1.1", url: "https://spec.openapis.org/oas/v3.1.1.html", used_for: "what an API description contains; Schema Object as JSON Schema 2020-12; info.version; versioning of the specification itself" }
  - { id: MCP, title: "Model Context Protocol specification, version 2026-07-28: overview, versioning and compatibility", url: "https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning", used_for: "per-request version, UnsupportedProtocolVersionError, extension negotiation, legacy and modern era matrix" }
  - { id: MCPCancel, title: "Model Context Protocol specification, version 2026-07-28: cancellation", url: "https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/cancellation", used_for: "cancellation notifications; servers MAY ignore them" }
  - { id: AWSReliability, title: "AWS Well-Architected Reliability Pillar, REL04-BP04 Make mutating operations idempotent", url: "https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_prevent_interaction_failure_idempotent.html", used_for: "idempotency tokens, anti-patterns (timestamps as keys, whole payloads)" }
  - { id: IdemKey, title: "IETF Internet-Draft draft-ietf-httpapi-idempotency-key-header-09, The Idempotency-Key HTTP Header Field (21 November 2026)", url: "https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/", used_for: "key uniqueness, fingerprint, 409 and 422 behavior; draft status" }
  - { id: ProblemDetails, title: "RFC 9457, Problem Details for HTTP APIs", url: "https://www.rfc-editor.org/rfc/rfc9457.html", used_for: "type, title, status, detail, instance members" }
  - { id: JSONSchema, title: "JSON Schema, Understanding JSON Schema: object (additionalProperties)", url: "https://json-schema.org/understanding-json-schema/reference/object", used_for: "additional properties are valid by default" }
  - { id: SRECascade, title: "Google SRE book, Chapter 22: Addressing Cascading Failures", url: "https://sre.google/sre-book/addressing-cascading-failures/", used_for: "retriable versus non-retriable errors; a specific status when overloaded" }
  - { id: AWSBuilders, title: "Amazon Builders' Library: Timeouts, retries, and backoff with jitter", url: "https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter", used_for: "choosing a timeout from downstream percentiles; side effects and retries" }
  - { id: Raft, title: "Ongaro and Ousterhout, In Search of an Understandable Consensus Algorithm (extended version)", url: "https://raft.github.io/raft.pdf", used_for: "section 8: client serial numbers to avoid executing a command twice" }
  - { id: SQS, title: "Amazon SQS Developer Guide: What is Amazon SQS?", url: "https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html", used_for: "at-least-once delivery; default 4-day retention" }
checked: 2026-11-25
---
## In brief

Imagine you phone a pizza shop. You give your order. The line goes dead before they say anything. Did they get it?

You do not know. If you call back and order again, you might get two pizzas. If you do nothing, you might get none. The problem is not the pizza. A lost reply looks exactly the same whether the order was received or not.

The fix is simple. When you first call, you give an order number that you made up: "Order 4471." If you call back, you say "Order 4471" again. The shop looks at its list. "We already have 4471. It is on the way." You get one pizza, however many times you call.

Software calls each other over networks that lose replies all the time. Any call that does something, like charging a card or holding a seat, needs this order number. Then the caller can retry without fear.

The same care applies when you change a service that other people's programs rely on. Think of a menu. Adding a new dish does not bother anyone. Renaming the dish that regulars order by name breaks them all in one night. A good contract says which changes are like adding a dish and which are like renaming one.

Where the analogy breaks: a person at the shop remembers order numbers forever and uses judgment if someone reuses a number for a different pizza. A computer has to be told exactly how long to remember, what counts as "the same order," and what to say when someone reuses a number with different contents. It must also write down the number and start the cooking in one indivisible step. And if the shop starts the cooking at a kitchen next door, it can record the number, phone the kitchen, and die before it writes down the answer. Then the customer is stuck unless the shop has a way to find out what the kitchen did.

## 1. A contract is more than a schema

An **API contract** is everything a caller may rely on: the shape of requests and responses, the meaning of each error, the effects of each operation, timing limits, and rules for change. A schema describes the first of these. The OpenAPI Specification is a format for describing an HTTP API in a document that humans and tools can read [OpenAPI]. Its schemas are JSON Schema, which by default accepts extra properties unless told not to [JSONSchema]. That fact decides much of what counts as a safe change, in section 11.

For Box Office, here is the whole surface in one place. Write the same table for your own service: for each operation, what it needs, what it returns, what errors it can produce, and whether it may be retried. The last column is where contracts usually stay silent and where incidents begin.

| Operation | Request | Success | Typical errors (problem `type`) | Retry |
|---|---|---|---|---|
| List events | `GET /v1/events?page_size=&page_token=` | 200, one page and `next_page_token` | 400 bad-token | Yes (safe) |
| One event | `GET /v1/events/{id}` | 200 | 404 | Yes |
| Seat map | `GET /v1/events/{id}/seats` | 200, compact map, `ETag` | 404 | Yes |
| Live seat changes | `GET /v1/events/{id}/seat-updates` | 200, event stream | 404 | Reconnect |
| Hold seats | `PUT /v1/holds/{hold_id}` with `event_id`, `seat_ids` | 201 new, 200 replay, with `expires_at` | 409 seat-unavailable, 422 too-many-seats, 429 | Yes (idempotent by construction) |
| Pay | `POST /v1/payments` with `Idempotency-Key`, `hold_id`, `payment_token` | 201 paid, or 202 and a status link | 409 request-in-progress, 409 hold-expired, 422 card-declined, 422 key-reused | Yes, with the same key |
| Payment status | `GET /v1/payments/{id}` | 200 | 404 | Yes |
| My tickets | `GET /v1/orders?page_size=&page_token=` | 200, one page | 401 | Yes |
| Provider callback | `POST /webhooks/processor` (called by the provider, not by clients) | 2xx | 400 bad-signature | The provider retries |

Four things in the table are decisions, not formatting. The hold is a `PUT` with an ID the client chose, so a retry cannot create a second hold (section 3). The payment is a `POST` with a key, because paying is an action and not a named thing (section 4). Both lists are paginated from the first version: adding pagination later is a breaking change, and the Google API guidance says collections must paginate "at the outset" for that reason [AIP158]. And no request carries a buyer ID. The caller's identity comes from the authenticated token, never from the body or the path, so a client cannot hold seats for another user by writing that user's ID. How the token is issued and checked is taught in Security Foundations, lecture 2, "Authentication and authorization".

## 2. A timeout leaves the outcome unknown

A client sends a payment request. No response arrives within the timeout. Three things may have happened: the server never got the request, the server did the work and the reply was lost, or the server is still working.

![[diagram: 02-timeout-unknown | A lost response and a lost request look the same to the client, so the client cannot tell whether the charge happened.]]

HTTP defines a way out for some methods. A method is **idempotent** if "the intended effect on the server of multiple identical requests with that method is the same as the effect for a single such request". PUT, DELETE, and the **safe** methods, the read-only ones such as GET, are idempotent. POST is not [HTTP9110]. The reason it matters is stated plainly: idempotent requests "can be repeated automatically if a communication failure occurs before the client is able to read the server's response". For the rest, a client SHOULD NOT retry automatically "unless it has some means to know that the request semantics are actually idempotent", and a proxy MUST NOT [HTTP9110].

Cancelling does not remove the doubt. In MCP, a client that gives up on a request SHOULD send a cancellation, and the server MAY ignore it "if processing has already completed" or "the request cannot be cancelled"; the client SHOULD ignore any response that arrives afterward [MCPCancel]. Cancellation asks the server to stop work. It does not report what happened. An operation that changes state needs the designs below even when the protocol offers cancellation.

## 3. Idempotent by construction: PUT with a client ID

You can avoid keys by making the create idempotent by construction: the client chooses the ID and uses `PUT /v1/holds/{hold_id}`. PUT "requests that the state of the target resource be created or replaced", and the server answers 201 if it created the resource and 200 or 204 if it replaced one [HTTP9110]. A retry replaces the same hold with the same content. Box Office defines one extra rule: a `PUT` for an existing hold with a different seat list is a 409, not a silent change.

| | POST + Idempotency-Key | PUT with client ID |
|---|---|---|
| Standard status | Draft only | Defined in RFC 9110 |
| Server state | Key table, with expiry | The resource itself |
| Retry after key or ID expiry | Duplicate possible | Same resource, no duplicate |
| Client must generate | A key per request | An ID per resource |
| Fits | Actions: pay, send, charge | Creating named things: holds, drafts |

For actions that are not resources, such as "charge this card", the key is the natural fit. For things that will have an identity anyway, the client ID is simpler and needs no expiry rules.

## 4. Idempotency keys

Payments are actions, which POST handles. To make a POST repeatable, the client attaches a unique value to each logical request, and the server remembers it. An **idempotency key** is "a unique value generated by the client which the resource uses to recognize subsequent retries of the same request" [IdemKey]. The AWS reliability guidance describes the same mechanism: the service checks whether the token was used, returns the stored response if so, and otherwise does the work and stores the response with the token [AWSReliability].

![[diagram: 02-idempotency-flow | The server decides among four outcomes by looking up the key and comparing a fingerprint of the request.]]

The server needs four rules:

- **New key:** do the work, store the response under the key, reply.
- **Same key, same request, finished:** return the stored response. Do no new work.
- **Same key, request still running:** reply 409 Conflict. The retry came too early.
- **Same key, different request:** reply 422. The draft suggests detecting this by storing a **fingerprint**, a checksum of the payload, next to the key. That is optional (MAY), and a server without one cannot notice the reuse [IdemKey].

The central rule is that the key and the effect commit together. If you record the key, then crash before charging, the retry sees the key and replays nothing. If you charge and crash before recording the key, the retry charges again. When the effect is a row in your own database, one transaction removes both gaps. This is the code behind the numbers below, using SQLite so that it runs anywhere. The driver simulates 10,000 payments whose responses are lost 3% of the time, with up to three attempts each; the server always finishes the work.

```python
import hashlib, json, random, sqlite3

def new_db():
    db = sqlite3.connect(":memory:")
    db.execute("CREATE TABLE idem(key TEXT PRIMARY KEY, fp TEXT, response TEXT)")
    db.execute("CREATE TABLE charges(id INTEGER PRIMARY KEY, amount INTEGER)")
    return db

def pay_idem(db, key, body):
    fp = hashlib.sha256(json.dumps(body, sort_keys=True).encode()).hexdigest()
    try:
        with db:   # one transaction: key row and charge commit together, or not at all
            db.execute("INSERT INTO idem(key, fp) VALUES (?, ?)", (key, fp))
            cur = db.execute("INSERT INTO charges(amount) VALUES (?)", (body["amount"],))
            resp = {"charge_id": cur.lastrowid}
            db.execute("UPDATE idem SET response = ? WHERE key = ?", (json.dumps(resp), key))
        return 201, resp
    except sqlite3.IntegrityError:          # key already present: PRIMARY KEY did the locking
        stored_fp, stored = db.execute("SELECT fp, response FROM idem WHERE key = ?", (key,)).fetchone()
        if stored_fp != fp:
            return 422, {"type": "idempotency-key-reused"}
        return 200, json.loads(stored)

def pay_plain(db, body):                     # no key: every request creates a charge
    with db:
        cur = db.execute("INSERT INTO charges(amount) VALUES (?)", (body["amount"],))
    return 201, {"charge_id": cur.lastrowid}

def run(use_key, n=10_000, p_lost=0.03, attempts=3, seed=5):
    rng, db = random.Random(seed), new_db()
    unanswered = 0
    for i in range(n):
        for attempt in range(attempts):
            body = {"order": i, "amount": 5000}
            pay_idem(db, f"pay-{i}", body) if use_key else pay_plain(db, body)   # the server always finishes the work
            if rng.random() >= p_lost:       # the response arrived
                break
        else:
            unanswered += 1                  # all responses lost: the app shows an error
    charges = db.execute("SELECT count(*) FROM charges").fetchone()[0]
    return charges, unanswered

for use_key in (False, True):
    charges, unanswered = run(use_key)
    print(f"key={use_key!s:5}: {charges:,} charges for 10,000 payments, {charges-10_000} duplicates, {unanswered} payments never got a response")

db = new_db()
print(pay_idem(db, "k1", {"amount": 5000}), pay_idem(db, "k1", {"amount": 5000}), pay_idem(db, "k1", {"amount": 9000}))
print("charge rows:", db.execute("SELECT count(*) FROM charges").fetchone()[0])
print(f"expected extra attempts: {10_000 * (0.03 + 0.03**2):.0f}; all three lost: {10_000 * 0.03**3:.2f}")
```

Output:

```text
key=False: 10,284 charges for 10,000 payments, 284 duplicates, 0 payments never got a response
key=True : 10,000 charges for 10,000 payments, 0 duplicates, 0 payments never got a response
(201, {'charge_id': 1}) (200, {'charge_id': 1}) (422, {'type': 'idempotency-key-reused'})
charge rows: 1
expected extra attempts: 309; all three lost: 0.27
```

Without a key, every attempt creates a charge: 284 duplicates on 10,000 payments. The expected number of extra attempts is $0.03 + 0.03^2 = 0.0309$ per payment, 309 in 10,000, and this seeded run drew 284, which is ordinary variation. With a key, the retry finds the stored row and returns the saved response: 10,000 charges, no duplicates. The chance that all three responses of one payment are lost is $0.03^3 = 0.0027\%$, 0.27 payments in 10,000, and none did in this run; that customer would see an error but be charged once, and the next retry with the same key returns the stored result. In the last block, the same key with the same body returned 200 and the same charge, and the same key with an amount of 9,000 instead of 5,000 returned 422. One charge row exists.

**What the database does with two first attempts.** The primary key on `key` is the lock. In PostgreSQL the second insert does not fail at once: it waits for the first transaction to end, and fails with a unique violation only if that transaction commits [PGUnique]. This run shows it.

The PostgreSQL blocks in this lecture and the next need PostgreSQL 16 on 127.0.0.1, port 48100, with a superuser named postgres and trust authentication on the local machine only. With the binaries that come with the pgserver package (or any PostgreSQL 16 install):

```bash
initdb -D pgdata -U postgres -A trust -E UTF8 --locale=C
pg_ctl -D pgdata -o "-p 48100 -c listen_addresses=127.0.0.1" -l pg.log start
```

```python
import threading, time, psycopg

DSN = "host=127.0.0.1 port=48100 user=postgres dbname=apis"
admin = psycopg.connect(DSN.replace("dbname=apis", "dbname=postgres"), autocommit=True)
admin.execute("DROP DATABASE IF EXISTS apis"); admin.execute("CREATE DATABASE apis")
a = psycopg.connect(DSN, autocommit=True); b = psycopg.connect(DSN, autocommit=True)
a.execute("CREATE TABLE idem (key text PRIMARY KEY, response text)")

a.execute("BEGIN"); a.execute("INSERT INTO idem VALUES ('k1', 'from A')")       # A holds the key, not yet committed
result = {}
def second():
    t0 = time.perf_counter()
    try:
        b.execute("INSERT INTO idem VALUES ('k1', 'from B')")
        result["b"] = "inserted"
    except psycopg.errors.UniqueViolation as e:
        result["b"] = f"{type(e).__name__}, SQLSTATE {e.sqlstate}"
    result["waited"] = time.perf_counter() - t0
t = threading.Thread(target=second); t.start()
time.sleep(1.0)
print("after 1.0 s, B finished?", "b" in result)                                 # False: B is blocked behind A
a.execute("COMMIT"); t.join()
print(f"A committed; B result: {result['b']}, B waited {result['waited']:.1f} s")
print("rows:", a.execute("SELECT key, response FROM idem").fetchall())
```

Output:

```text
after 1.0 s, B finished? False
A committed; B result: UniqueViolation, SQLSTATE 23505, B waited 1.0 s
rows: [('k1', 'from A')]
```

B was blocked for as long as A held the key, then failed with SQLSTATE 23505. The wait is why an `INSERT ... ON CONFLICT` form, which PostgreSQL guarantees to end in an insert or an update even under concurrency [PGInsert], is the usual choice for the real handler (section 5).

Three details decide whether a key scheme works.

**Scope.** Brandur Leach's design makes the key unique per user, `(user_id, idempotency_key)`, so that two buyers who happen to pick the same string do not collide [Brandur]. A key shared across clients is both a bug and an information leak.

**Lifetime.** A stored key can be purged on expiry; the draft says a resource MAY require time-based keys, and SHOULD document the validity [IdemKey]. The danger is a retry that arrives after the purge, which then looks new. A client that retries with backoff for 30 seconds needs a key lifetime of minutes. A queue is different: SQS retention defaults to 4 days and can be set from 60 seconds to 14 days [SQS], so a consumer that deduplicates for 24 hours can process a stale redelivery twice. Size the key lifetime to the longest delay any path can introduce, not to the typical case.

**Fingerprint scope.** The draft allows fingerprinting "selected element(s)" of the payload, and warns that if the fingerprint covers only part of it, "requests that differ only outside that part are treated as the same request" [IdemKey]. If the fingerprint covers only `order` and not `amount`, a changed amount under the same key replays the old charge silently. Hashing the whole payload is stricter but can reject a harmless retry whose JSON key order changed, so canonicalize first, as the code does with `sort_keys`. Two warnings from the AWS guidance: do not use timestamps as keys, because clock skew and simultaneous clients break them, and do not save the entire payload of every request for idempotency, which degrades performance [AWSReliability]. The draft recommends a random UUID. As of 25 November 2026 it is still an Internet-Draft (revision -09, dated 21 November 2026, a working-group document), not a finished standard, so check what your platform and clients support.

## 5. When the effect is outside your database: a key stuck in `started`

The SQLite code hides the hard case. When the effect is a call to a card processor, you cannot commit the charge and the key row in one transaction. You need a stored state per key, and a plan for the key whose server died in the middle.

Leach gives the vocabulary [Brandur]. A **foreign state mutation** is a call that changes data on another system. Once you make one you are committed one way or another; unlike local work, you cannot roll it back with your database. An **atomic phase** is a set of local changes committed in one transaction between foreign calls. A **recovery point** is a name, stored on the key row, for the last phase completed, so that a retry resumes where the last attempt stopped. All keys start at `started` and end at `finished`. Phases are committed before the foreign call, so that a failed call leaves a record that can be retried.

![[diagram: 02-key-recovery | Two places a crash can strand a key. In both, a stale lock lets a retry or a sweeper repeat the processor call with the same key, so exactly one charge exists.]]

There are two crash points. Crash A is after phase 1 and before the processor was reached: nothing was charged. Crash B is after the processor charged and before phase 2: the charge exists, the key says `started`, and the client's retry will see "in progress". Without a recovery path, the key is stuck forever, and the customer sees an error while the card is charged.

The recovery path has three parts:

1. **A lock with a timeout.** `locked_at` says someone is working on the key. A retry that finds a fresh lock gets 409 `request-in-progress`. A retry that finds a stale lock, one older than any live request could be, takes it over.
2. **The same key goes downstream.** The processor deduplicates on the key we send, so repeating the call after crash B returns the same charge, and after crash A makes it for the first time. If a processor offers no keys, the recovery step must first look the payment up by your own reference, and a processor with neither cannot be made safe by you.
3. **A sweeper.** Do not wait for the client to retry; a client may have given up. A background job finds keys that are not finished and whose lock is stale, and completes them with the parameters stored on the row. Alert on the count and age of such keys: one older than N minutes means a path that is broken, not a slow request.

```python
import hashlib, json, time, psycopg

DSN = "host=127.0.0.1 port=48100 user=postgres dbname=apis"
class Crash(Exception): pass                      # stands for the server process dying: no handler runs

class Processor:                                  # a card processor that deduplicates by the key it is given
    def __init__(self): self.by_key = {}
    def charge(self, key, amount):
        return self.by_key.setdefault(key, {"ref": f"ch_{len(self.by_key) + 1}", "amount": amount})

def setup():
    admin = psycopg.connect(DSN.replace("dbname=apis", "dbname=postgres"), autocommit=True)
    admin.execute("DROP DATABASE IF EXISTS apis"); admin.execute("CREATE DATABASE apis")
    c = psycopg.connect(DSN, autocommit=True)
    c.execute("""CREATE TABLE idempotency_keys (
        buyer_id        bigint      NOT NULL,
        key             text        NOT NULL,
        fingerprint     text        NOT NULL,
        params          jsonb       NOT NULL,
        recovery_point  text        NOT NULL DEFAULT 'started',   -- started -> finished
        locked_at       timestamptz,
        response        jsonb,
        PRIMARY KEY (buyer_id, key))""")
    return c

def pay(c, proc, buyer, key, body, lock_s=1.0, crash=None):
    fp = hashlib.sha256(json.dumps(body, sort_keys=True).encode()).hexdigest()
    # Atomic phase 1: create the key, or take over a key whose lock has gone stale. Nothing external has happened yet.
    row = c.execute("""INSERT INTO idempotency_keys (buyer_id, key, fingerprint, params, locked_at)
                       VALUES (%s, %s, %s, %s, now())
                       ON CONFLICT (buyer_id, key) DO UPDATE SET locked_at = now()
                         WHERE idempotency_keys.recovery_point <> 'finished'
                           AND idempotency_keys.locked_at < now() - make_interval(secs => %s)
                       RETURNING recovery_point""", (buyer, key, fp, json.dumps(body), lock_s)).fetchone()
    if row is None:                               # key exists and we did not get the lock
        fp0, point, resp = c.execute("SELECT fingerprint, recovery_point, response FROM idempotency_keys "
                                     "WHERE buyer_id = %s AND key = %s", (buyer, key)).fetchone()
        if fp0 != fp: return 422, {"type": "idempotency-key-reused"}
        return (200, resp) if point == "finished" else (409, {"type": "request-in-progress"})
    if crash == "before_charge": raise Crash()
    # Foreign state mutation: the processor gets OUR key, so repeating this call cannot charge twice.
    charge = proc.charge(f"{buyer}:{key}", body["amount"])
    if crash == "after_charge": raise Crash()
    # Atomic phase 2: record the result and release the lock.
    c.execute("UPDATE idempotency_keys SET recovery_point = 'finished', response = %s, locked_at = NULL "
              "WHERE buyer_id = %s AND key = %s", (json.dumps({"charge": charge["ref"]}), buyer, key))
    return 201, {"charge": charge["ref"]}

def sweep(c, proc, lock_s=1.0):                   # complete keys that a dead server left unfinished
    done = 0
    with c.transaction():
        rows = c.execute("""SELECT buyer_id, key, params FROM idempotency_keys
                            WHERE recovery_point <> 'finished' AND locked_at < now() - make_interval(secs => %s)
                            FOR UPDATE SKIP LOCKED""", (lock_s,)).fetchall()
        for buyer, key, params in rows:
            charge = proc.charge(f"{buyer}:{key}", params["amount"])
            c.execute("UPDATE idempotency_keys SET recovery_point = 'finished', response = %s, locked_at = NULL "
                      "WHERE buyer_id = %s AND key = %s", (json.dumps({"charge": charge["ref"]}), buyer, key))
            done += 1
    return done

c, proc = setup(), Processor()
try: pay(c, proc, 7, "k-A", {"amount": 5000}, crash="after_charge")        # dies after the processor charged
except Crash: print("server died after the charge; processor holds", len(proc.by_key), "charge")
print("retry at once        :", pay(c, proc, 7, "k-A", {"amount": 5000}))
time.sleep(1.2)
print("retry after the lock :", pay(c, proc, 7, "k-A", {"amount": 5000}))
print("replay               :", pay(c, proc, 7, "k-A", {"amount": 5000}))
print("same key, new amount :", pay(c, proc, 7, "k-A", {"amount": 9000}))
print("processor charges    :", len(proc.by_key))

try: pay(c, proc, 8, "k-B", {"amount": 3000}, crash="before_charge")       # dies before it reaches the processor
except Crash: print("server died before the charge; processor holds", len(proc.by_key), "charge")
time.sleep(1.2)
print("sweeper completed    :", sweep(c, proc), "key; processor charges:", len(proc.by_key))
print("keys not finished    :", c.execute("SELECT count(*) FROM idempotency_keys WHERE recovery_point <> 'finished'").fetchone()[0])
```

Output:

```text
server died after the charge; processor holds 1 charge
retry at once        : (409, {'type': 'request-in-progress'})
retry after the lock : (201, {'charge': 'ch_1'})
replay               : (200, {'charge': 'ch_1'})
same key, new amount : (422, {'type': 'idempotency-key-reused'})
processor charges    : 1
server died before the charge; processor holds 1 charge
sweeper completed    : 1 key; processor charges: 2
keys not finished    : 0
```

Read the output top to bottom. The server died after the charge, and the processor held one charge. An immediate retry got 409. After the lock went stale a retry got 201 with the same charge `ch_1`, a later retry got the stored 200, and a changed amount got 422. The processor still held one charge. The second scenario, a crash before the charge, left a key that the sweeper completed: the processor then held two charges, one per payment, and no key was left unfinished.

The phase 1 statement is the key to the handler. `INSERT ... ON CONFLICT DO UPDATE ... WHERE` either creates the key, or takes over a stale one, or returns no row, all in one atomic statement [PGInsert]. The sweeper uses `FOR UPDATE SKIP LOCKED` so that two sweepers do not complete the same key. This is my own implementation of Leach's pattern, with the lock timeout set to one second for the demonstration; production values are minutes. Lecture 3 uses the same PostgreSQL server; stop it with `pg_ctl -D pgdata stop` when you are done.

## 6. Exactly once is about effects, and webhooks arrive at least once

The AWS text says an idempotent service "promises that each request is processed exactly once" [AWSReliability]. Read it as a statement about effects. The network delivers a request zero, one, or more times; idempotent handling makes the visible effect happen once. Queues are the same: SQS standard queues provide at-least-once delivery, and the AWS guidance notes that a message "published only once may be accidentally delivered more than once" [SQS] [AWSReliability]. Raft solves the same problem at its client boundary: each command carries a serial number, and the state machine replies from a stored response if it sees the number again [Raft]. At-least-once delivery plus a record of what was done gives effectively-once. Distributed Systems, lecture 2, teaches the mechanism; this course keeps the API view. Publishing your own events reliably after a commit, the outbox, is Lecture 9 (sections 1 and 5), and the Box Office API, condensed to what fits on a whiteboard, from a blank page is Lecture 10.

A payment provider's **webhook**, a request it sends to your server to report an event, is the other half of the unknown-outcome problem, and a place where real payment bugs live. One provider's documentation, Stripe's, states the rules that every receiver needs [StripeWebhooks]:

- **Verify the sender.** The provider signs each event with an HMAC over the timestamp and the exact raw body, and the receiver must recompute it with the shared secret. A framework that reformats the body breaks the check. The receiver rejects an old timestamp to stop replay; the library default is a 5-minute tolerance.
- **Answer fast.** Return a 2xx before any complex work.
- **Expect duplicates.** "Webhook endpoints might occasionally receive the same event more than once", so record the event IDs you have processed.
- **Do not rely on order.** Events can arrive out of order, and timestamps can tie. Use the API to retrieve the current state of the object.
- **The provider retries.** Failed deliveries are retried for up to three days with exponential backoff in live mode.

Because delivery is asynchronous, an event can also reach you before your own `POST /v1/payments` call has returned (my inference, not a documented guarantee), so the handler must tolerate a payment it has not finished recording. Treat an event as a hint that something changed, and read the truth.

```python
import hashlib, hmac, json

SECRET = b"whsec_demo_secret_for_this_lecture"             # a made-up secret, one per endpoint
TOLERANCE = 300                                            # seconds between signing time and now

def sign(body: bytes, t: int) -> str:                      # what the provider does: HMAC-SHA256 over "<t>.<raw body>"
    return f"t={t},v1=" + hmac.new(SECRET, f"{t}.".encode() + body, hashlib.sha256).hexdigest()

def verify(header: str, body: bytes, now: int) -> bool:
    parts = dict(p.split("=", 1) for p in header.split(","))
    expected = hmac.new(SECRET, f"{parts['t']}.".encode() + body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, parts["v1"]) and abs(now - int(parts["t"])) <= TOLERANCE

seen_events, orders = set(), {"o1": "pending"}             # our state; the provider's state is fetched, not trusted from the event
provider = {"o1": "succeeded"}                             # stands for GET /payments/o1 at the provider

def handle(header, body, now):
    if not verify(header, body, now): return 400, "bad signature or too old"
    event = json.loads(body)
    if event["id"] in seen_events: return 200, "duplicate, ignored"          # at-least-once delivery
    seen_events.add(event["id"])
    orders[event["order"]] = provider[event["order"]]       # treat the event as a hint: re-read the current state
    return 200, f"order {event['order']} is now {orders[event['order']]}"

body = json.dumps({"id": "evt_1", "type": "payment.succeeded", "order": "o1"}).encode()
good = sign(body, t=1_000_000)
print(handle(good, body, now=1_000_010))                   # first delivery
print(handle(good, body, now=1_000_020))                   # redelivery of the same event
print(handle(good, body.replace(b"o1", b"o2"), now=1_000_030))   # body changed after signing
print(handle(good, body, now=1_000_000 + 3600))            # a captured request replayed an hour later
```

Output:

```text
(200, 'order o1 is now succeeded')
(200, 'duplicate, ignored')
(400, 'bad signature or too old')
(400, 'bad signature or too old')
```

The first delivery updates the order from the provider's current state. The redelivery is ignored by event ID. A body changed after signing fails verification, and so does a validly signed request replayed an hour later. The secret in the code is made up for this lecture.

## 7. Errors that tell the caller what to do

A caller reading an error has two questions: is it my fault, and should I try again? Status codes answer them if you use them precisely [HTTP9110]:

| Situation | Code | Retry? |
|---|---|---|
| The request is malformed | 400 | No. Fix it first. |
| Not authenticated | 401 | No, until it has credentials. |
| Request is well formed but cannot be processed | 422 | No. Change the request. |
| Conflicts with current state (seat already held) | 409 | Not the same request. |
| Precondition failed (`If-Match` did not match) | 412 | After re-reading. |
| This caller sent too many requests | 429, with `Retry-After` | Yes, after the wait. |
| The service is overloaded or down | 503, optionally with `Retry-After` | Yes, later, with backoff. |

**429 against 503.** The 429 status means "the user has sent too many requests in a given amount of time", the rate-limiting case, and the response "MAY include a Retry-After header indicating how long to wait" [RFC6585]. The 503 status means the server "is currently unable to handle the request due to a temporary overload or scheduled maintenance, which will likely be alleviated after some delay" [HTTP9110]. The difference is who must change. After a 429 the caller is the problem and can fix it by slowing down, while the service is healthy and other callers are unaffected. After a 503 the service is the problem, whoever calls. Return 503 for a per-client quota and a well-behaved client looks like an outage to its owner, an alert fires on the wrong team, and monitoring that counts 5xx as your own failures spends your error budget on a customer's burst. Return 429 for a global overload and clients that are not over any quota keep hammering you. RFC 6585 does not say how the server identifies the caller or counts requests, which is your design, and 429 responses must not be cached [RFC6585].

`Retry-After` is either a number of seconds or an HTTP date [HTTP9110], and it is how the server tells the client what the SRE book asks for: separate retriable and nonretriable errors, "don't retry permanent errors or malformed requests", and return a specific status when overloaded "so that clients and other layers back off and do not retry" [SRECascade]. A draft, still in progress, defines `RateLimit-Policy` and `RateLimit` header fields so that servers can advertise their quotas and the current limit before the client hits it; one member of the draft's example is `burst;q=100;w=60`, a quota of 100 in a 60-second window [RateLimit]. As of 25 November 2026 it is draft revision -12, dated 20 November 2026, and expires on 24 May 2027. Do not build a client that depends on it yet.

```python
import math

class Limiter:
    """Per-client token bucket (429) in front of a service-wide in-flight cap (503)."""
    def __init__(self, rate, burst, max_in_flight):
        self.rate, self.burst, self.cap = rate, burst, max_in_flight
        self.tokens, self.t, self.in_flight = {}, 0.0, 0

    def handle(self, client, now):
        tokens, last = self.tokens.get(client, (self.burst, now))
        tokens = min(self.burst, tokens + (now - last) * self.rate)
        if tokens < 1:                                   # this client is over ITS quota: the caller can fix that
            self.tokens[client] = (tokens, now)
            wait = math.ceil((1 - tokens) / self.rate)
            return 429, {"Retry-After": str(wait)}
        if self.in_flight >= self.cap:                   # the SERVICE is out of room, whoever is asking
            return 503, {"Retry-After": "5"}
        self.tokens[client] = (tokens - 1, now)
        self.in_flight += 1
        return 200, {}

lim = Limiter(rate=2, burst=3, max_in_flight=5)          # each client: 2 requests/s, bursts of 3; service: 5 at a time
for i in range(5):
    print("client a, request", i + 1, "->", lim.handle("a", now=0.0))
print("client b, same instant ->", lim.handle("b", now=0.0), "(a is throttled; b is not)")
lim.in_flight = 5                                        # the service is now full
print("client c, service full ->", lim.handle("c", now=0.0))
```

Output:

```text
client a, request 1 -> (200, {})
client a, request 2 -> (200, {})
client a, request 3 -> (200, {})
client a, request 4 -> (429, {'Retry-After': '1'})
client a, request 5 -> (429, {'Retry-After': '1'})
client b, same instant -> (200, {}) (a is throttled; b is not)
client c, service full -> (503, {'Retry-After': '5'})
```

The bucket gives client `a` three requests and then a 429 with `Retry-After: 1`: one token refills in 0.5 seconds at 2 per second, rounded up to the whole seconds that Retry-After carries. Client `b` is unaffected. When the whole service is out of room, client `c` gets a 503 with a longer wait, whatever its own quota. Lecture 4 develops the token bucket; Lecture 6 covers retry budgets.

A **Problem Details** body, `application/problem+json`, gives the error a stable machine-readable identity: a `type` URI that "consumers MUST use … as the problem type's primary identifier", plus `title`, `status`, `detail`, and `instance` [ProblemDetails]. Callers branch on `type`, not on message text.

Status codes are partly convention. RFC 9110 defines 409 as a conflict with current resource state where "the user might be able to resolve the conflict and resubmit", 412 for a failed precondition, and 422 for content that is valid in syntax but cannot be processed [HTTP9110]. The Idempotency-Key draft uses three: 400 for a missing key, 422 for a reused key, and 409 for a request still in flight [IdemKey]. No RFC says which code to use for "seat already held". What is established is the meaning of each code. What is convention is the mapping of your domain errors to them. Choose once, document it, and put a stable `type` in the body.

The usual advice is "retry server errors, never retry client errors". The Amazon Builders' Library warns that eventual consistency blurs the line: "a client error one moment may change into a success the next moment as state propagates" [AWSBuilders]. A buyer creates a hold, the next request is served by a replica that has not yet received it, and the reply is 404. By code a client error; a retry a moment later would succeed. The same source calls retries "selfish": they ask the service to spend more of its resources on your request [AWSBuilders]. So the contract should say, for each operation, which errors may be retried, how many times, and after what delay. Lecture 5 covers why replicas lag, and Lecture 6 how to bound retries.

## 8. Conditional requests and lost updates

Two staff members open the same event record and both save. The second save silently erases the first. HTTP has a tool for this. A server gives each version of a resource an **ETag**, a tag that identifies that version. The client reads the resource and keeps the tag. It later sends its change with `If-Match: "<tag>"`. The server compares the tag with the current one, using the strong comparison the RFC requires for this header. If they match, it applies the change and issues a new tag. If not, it refuses with 412 and the client must read again and decide [HTTP9110]. The RFC names the purpose: to prevent "the 'lost update' problem". The rule costs one header and removes a class of silent data loss. Lecture 3 shows the same idea inside a database.

There is a useful detail for retries. If the tag does not match but the change "appears to have already been applied", the server MAY answer 2xx instead of 412. The RFC gives the reason: the earlier response may have been lost, or an equivalent change was made by someone else [HTTP9110]. So a conditional PUT that timed out can be repeated safely: it can never apply twice. The server either applies it, recognizes it as already done, or answers 412. A 412 after a retry may mean your own first attempt succeeded, so read the resource again before you report a conflict. This gives you idempotency without a key table for updates of existing resources. It does not help creates, because there is no version to match yet.

## 9. Work that outlasts a request

Some operations take longer than a client will wait. HTTP's answer is 202 (Accepted): "the request has been accepted for processing, but the processing has not been completed", and "there is no facility in HTTP for re-sending a status code from an asynchronous operation" [HTTP9110]. So the 202 response points to a status resource the client can poll, as `POST /v1/payments` does when the processor is slow. The contract must then say how long that resource lives, which results it can show, and what a client sees after a cancel. The idempotency key still applies to the first request, so a retried "start payment" does not start two.

## 10. Lists and live data

**Pagination.** A list that grows cannot be returned whole. Offset pagination, `?offset=40&limit=20`, is easy to build and breaks when the list changes under the reader, because positions shift. A cursor, a pointer to the last item read, does not. This run reads ten events in pages of four, and changes the data after page 1. The offset reader asks for "skip 4", the cursor reader for "after (date, id) of the last item".

```python
import base64, json, sqlite3

def fresh():
    db = sqlite3.connect(":memory:")
    db.execute("CREATE TABLE events (event_id INTEGER PRIMARY KEY, starts_at TEXT NOT NULL)")
    db.execute("CREATE INDEX events_by_start ON events (starts_at, event_id)")
    for i in range(1, 11):                                  # ten events, one per day
        db.execute("INSERT INTO events VALUES (?, ?)", (i, f"2027-03-{i:02d}"))
    return db

def by_offset(db, offset, size):
    rows = db.execute("SELECT event_id FROM events ORDER BY starts_at, event_id LIMIT ? OFFSET ?", (size, offset))
    return [r[0] for r in rows]

def by_cursor(db, token, size):                             # keyset: continue after the last (starts_at, event_id) seen
    after = json.loads(base64.urlsafe_b64decode(token)) if token else ["", 0]
    rows = db.execute("""SELECT event_id, starts_at FROM events WHERE (starts_at, event_id) > (?, ?)
                         ORDER BY starts_at, event_id LIMIT ?""", (*after, size)).fetchall()
    nxt = base64.urlsafe_b64encode(json.dumps([rows[-1][1], rows[-1][0]]).encode()).decode() if len(rows) == size else ""
    return [r[0] for r in rows], nxt                        # an empty token means the end of the collection

def read_all(db, mode, change, size=4):
    seen, token, offset = [], "", 0
    for page in range(10):
        if mode == "offset":
            ids = by_offset(db, offset, size); offset += size; end = len(ids) < size
        else:
            ids, token = by_cursor(db, token, size); end = token == ""
        seen += ids
        if page == 0: change(db)                            # the world changes after the client read page 1
        if end: break
    return seen

def insert_early(db): db.execute("INSERT INTO events VALUES (99, '2027-02-20')")     # sorts before everything read so far
def delete_read(db):  db.execute("DELETE FROM events WHERE event_id = 2")            # removes something already read

for label, change in (("an event is added before page 1's range", insert_early), ("an event already read is deleted", delete_read)):
    print(label)
    for mode in ("offset", "cursor"):
        seen = read_all(fresh(), mode, change)
        dupes = sorted({x for x in seen if seen.count(x) > 1})
        expected = [x for x in range(1, 11) if not (change is delete_read and x == 2)]
        missed = [x for x in expected if x not in seen]
        print(f"  {mode:6}: read {seen}  repeated {dupes}  missed {missed}")
```

Output:

```text
an event is added before page 1's range
  offset: read [1, 2, 3, 4, 4, 5, 6, 7, 8, 9, 10]  repeated [4]  missed []
  cursor: read [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]  repeated []  missed []
an event already read is deleted
  offset: read [1, 2, 3, 4, 6, 7, 8, 9, 10]  repeated []  missed [5]
  cursor: read [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]  repeated []  missed []
```

![[diagram: 02-pagination | An event inserted at the front after page 1 shifts every position by one, so offset pagination reads event 4 twice; the cursor continues after event 4.]]

When an event is added at the front, the offset reader sees event 4 twice. When an event that was already read is deleted, the offset reader skips event 5 and never sees it. The cursor reader has neither problem. It also generally scales better: a large `OFFSET` makes the database walk and discard that many rows, while the keyset condition can use the index, here `(starts_at, event_id)`. The cursor needs a sort key that is unique and stable, which is why the event ID is the tiebreaker.

The Google API guidance gives the contract [AIP158]. The request has an optional `page_size`; if absent the API chooses and documents a default, and above a maximum it coerces down. It has a `page_token` that must be opaque, and "all other parameters provided … must match the call that provided the page token". The response has `next_page_token`, which must be empty at the end of the collection; the guide calls that "the only way to communicate "end-of-collection" to users". Tokens must be opaque because "if users are able to deconstruct these, they will do so", which makes your internals part of your API. My demo base64-encodes JSON for readability. The guide warns that base64 alone "is not a sufficient obfuscation mechanism", and allows a server that stores its tokens to expire them after a reasonable time; it suggests three days. Signing or encrypting the token is my suggestion, not the guide's. A total count may be offered but may be an estimate.

**Live data.** A seat map goes stale in seconds during a sale. The options, in order of cost: polling every few seconds, which is simple and cacheable but wastes requests and lags; long polling; **server-sent events** (SSE), where the server keeps one HTTP response open and writes events to it as `text/event-stream`; and WebSocket, a two-way channel. SSE is one-way, which is all a seat map needs, and the browser reconnects by itself. Over HTTP/1.1 browsers limit SSE to six open connections per browser and domain, which hurts with many tabs; HTTP/2 lifts it [MDNSSE]. Keep the push path as a hint and the `GET` as the truth, so a missed event is repaired by the next read. Keyword search over events is Lecture 9, sections 8 to 10.

**REST, gRPC or GraphQL.** A widely read interview guide makes REST the default, with GraphQL for diverse clients that need different data, and RPC systems such as gRPC for internal calls where performance is critical [HelloDelivery]. For Box Office, the public API above is REST. Whatever the protocol, every operation still needs the answers in sections 2 to 9.

## 11. Change without breaking callers

Callers you do not control will not update when you do. Two words describe a change. A change is **backward compatible** when new code can handle data written by old code, and **forward compatible** when old code can handle data written by new code. The Confluent schema registry defines them for consumers of data: backward means "consumers using new schema can read data written with old schema", forward means "consumers using old schema can read data written with new schema" [ConfluentEvolution]. People use the words both ways for APIs: "backward compatible" often means that old clients keep working against a new server. Always say who reads what. The rules below sidestep the ambiguity: classify each change by the direction the data flows.

- **Responses** flow from you to the caller. Adding an optional field is safe for callers that ignore unknown fields. Removing a field, renaming it, changing its type, or adding a new value to an enum is not safe, because a caller may depend on the old shape.
- **Requests** flow from the caller to you. Accepting more is safe: a new optional field, a looser limit. Requiring more is not: a new required field, a tighter limit.

Binary formats make the rule concrete. In Protocol Buffers a field is identified on the wire by its number, so numbers must never be reused; deleted numbers go on a `reserved` list so that no one reuses them by accident [Proto3]. Old readers skip fields they do not know, which is the "tolerant reader" the additive rule depends on.

The direction rules become a short function. This is our own rule set derived from the direction of data flow; the OpenAPI specification describes an API but, in version 3.1.1 (the latest is 3.2.1 as of November 2026), I found no rule defining which API changes are breaking.

```python
def check(direction, old, new):
    out = []
    for name, o in old.items():
        n = new.get(name)
        if n is None: out.append(f"{name}: removed"); continue
        if n["type"] != o["type"]: out.append(f"{name}: type changed")
        if direction == "response":
            if o["required"] and not n["required"]: out.append(f"{name}: no longer always present")
            if o["enum"] and n["enum"] and not n["enum"] <= o["enum"]: out.append(f"{name}: new enum values")
        else:
            if not o["required"] and n["required"]: out.append(f"{name}: now required")
            if o["max"] and n["max"] and n["max"] < o["max"]: out.append(f"{name}: limit tightened")
    if direction == "request":
        out += [f"{k}: new required field" for k, v in new.items() if k not in old and v["required"]]
    return out

def f(type_, required=True, enum=None, max=None):
    return {"type": type_, "required": required, "enum": enum, "max": max}

hold_response = {"hold_id": f("string"), "expires_at": f("string"), "status": f("string", enum={"held", "sold"})}
hold_request = {"seat_ids": f("array", max=10), "quantity": f("integer")}

changes = [
    ("rename expires_at",               "response", hold_response, {"hold_id": f("string"), "valid_until": f("string"), "status": hold_response["status"]}),
    ("add status value expired",        "response", hold_response, {**hold_response, "status": f("string", enum={"held", "sold", "expired"})}),
    ("add required field channel",      "request",  hold_request,  {**hold_request, "channel": f("string")}),
    ("lower seat_ids limit 10 to 4",    "request",  hold_request,  {**hold_request, "seat_ids": f("array", max=4)}),
    ("make expires_at optional",        "response", hold_response, {**hold_response, "expires_at": f("string", required=False)}),
    ("quantity integer to string",      "request",  hold_request,  {**hold_request, "quantity": f("string")}),
    ("add optional response field",     "response", hold_response, {**hold_response, "section": f("string", required=False)}),
    ("add optional request field",      "request",  hold_request,  {**hold_request, "promo_code": f("string", required=False)}),
    ("hold lasts 5 minutes, not 10",    "response", hold_response, dict(hold_response)),     # no field changed
]
for name, direction, old, new in changes:
    problems = check(direction, old, new)
    print(f"{name:32s} {'BREAKING: ' + '; '.join(problems) if problems else 'passes'}")
```

Output:

```text
rename expires_at                BREAKING: expires_at: removed
add status value expired         BREAKING: status: new enum values
add required field channel       BREAKING: channel: new required field
lower seat_ids limit 10 to 4     BREAKING: seat_ids: limit tightened
make expires_at optional         BREAKING: expires_at: no longer always present
quantity integer to string       BREAKING: quantity: type changed
add optional response field      passes
add optional request field       passes
hold lasts 5 minutes, not 10     passes
```

Run on eight proposed Box Office changes, it flags six as breaking: renaming `expires_at`; adding the status value `expired`; adding a required request field `channel`; lowering the `seat_ids` limit from 10 to 4; making `expires_at` optional; and changing `quantity` from integer to string. It passes two as safe: adding an optional response field `section` and an optional request field `promo_code`.

![[diagram: 02-compat-direction | Data flowing toward the server can be loosened but not tightened. Data flowing toward the client can be added to but not removed from.]]

The ninth line of the output is the hold duration dropping from 10 minutes to 5. The checker reports nothing, because no field changed. Callers who show a "10 minute" countdown now lie to their users. Schemas cannot see meaning. A price changing from cents to dollars, a "sorted" list becoming unsorted, a retry now producing a different error: tests that encode behavior and a written statement of semantics next to the schema are the only defense. Whether to treat a behavior change as breaking depends on whether any caller relied on it, and you cannot always know.

The safety of "add an optional field" also depends on callers ignoring unknown fields. JSON Schema allows additional properties by default, but a schema author may forbid them, and a client library may validate strictly [JSONSchema]. One strict consumer turns your additive change into an outage for that consumer. Before shipping, find out how your most important callers parse, or test with a canary release.

## 12. Versioning and negotiation

When a breaking change is unavoidable, make the version explicit and say what happens on mismatch. In common practice, which is not a standard, public HTTP APIs put the version in the URL path (`/v1/`) or a header, run old and new side by side, and announce a deprecation window of months. Before you remove anything, count who still calls it: log the version and the client on every request and watch the per-version traffic fall. Remove only when the number is zero or the owners have been told.

The Model Context Protocol specification of 2026-07-28 shows a different design, and it is one protocol's choice, not the model for all APIs. There is no handshake: "Every request carries its protocol version, and the server accepts or rejects each request independently". On an unsupported version, the server returns an error listing the versions it supports, and the client retries with one of them [MCP]. Older versions opened a session with an `initialize` handshake, and a server may support both; a client works out which by probing with `server/discover`, or by trying a modern request and reading the error. The compatibility matrix is blunt about one cell: a modern client talking to a legacy server "fails". Optional features follow a second rule: "if one party supports an extension but the other does not, the supporting party MUST either revert to core protocol behavior or reject the request" [MCP]. Two lessons carry over. Put the version on every request so that servers can judge each call alone, and define the fallback for each optional feature before shipping it.

![[diagram: 02-version-negotiation | A client sends a version with each request. An unsupported version gets an error that lists what the server supports.]]

## 13. Choosing the timeout, and testing the contract

A timeout is part of the contract, because it decides when the unknown outcome begins. Too short and healthy requests turn into retries; too long and resources stay held. The Amazon Builders' Library suggests starting from the downstream service's latency: choose an acceptable rate of false timeouts, such as 0.1%, and set the timeout near the matching percentile, here p99.9. It lists exceptions: clients with large network latency, and services whose p99.9 is close to p50, which need padding [AWSBuilders]. If the downstream hold call has a p99.9 of 180 ms, a 180 ms timeout turns about 0.1% of healthy calls into false timeouts. With 1,500 requests per second at the sale peak, that is about 1.5 retries per second, each of which the idempotency key must absorb. The timeout and the key are one design decision. Lecture 6 sums timeouts across hops.

A contract that nobody tests drifts. Three cheap tests catch most of it. The first runs the compatibility checker from section 11 in the build: compare the schema on the main branch with the schema on the change, and fail on any breaking difference unless the version is bumped. The second is a behavior test for retries: send the same payment twice with one key and assert that the second reply is the stored one and that exactly one charge exists; send the same key with a different amount and assert the 422; kill the handler between phases and assert that the sweeper finishes the key with one charge. The third, for an API with many callers, is a **consumer-driven contract test**: each consumer publishes the requests it makes and the fields it reads, and the provider's build runs them, so that you learn who a change would break before you ship it. None of these proves the contract is good. They prove it is the contract you wrote down. Pair them with a note on every operation saying whether it may be retried, which errors are retriable, and how long a key stays valid.

## Worked example

Box Office's payment endpoint receives 10,000 payment requests. Assume the server always finishes the work, and each response is lost with probability 3%. The client retries after a lost response, up to 3 attempts in all. The code is the driver in section 4.

1. **Expected extra attempts.** The second attempt happens when the first response is lost: probability 0.03. The third happens when the first two are lost: $0.03^2 = 0.0009$. Extra attempts per payment: $0.03 + 0.0009 = 0.0309$. For 10,000 payments, 309 duplicates are expected.
2. **Without a key.** Every attempt creates a charge. The run counted 10,284 charges: 284 duplicates, against 309 expected, within random variation.
3. **With a key.** The server stored the key and the response together. A retry hit the stored row and returned the saved response: 10,000 charges, 0 duplicates.
4. **Residual failure.** A payment that loses all three responses has probability $0.03^3$, expected $0.27$ in 10,000; none did here. That customer's app would show an error, but the card is charged once, and the next retry or a status lookup with the same key returns the stored result.
5. **Key reuse.** The same key with the same body returned 201, then 200 with the same charge ID. The same key with an amount of 9,000 instead of 5,000 returned 422. Only one charge row existed.
6. **A crash.** When the server dies between the processor call and the record, the processor holds one charge and the key stays `started`. An immediate retry gets 409. After the lock goes stale, a retry returns 201 with that same charge, and the processor still holds one charge.

The key did not make the network reliable. It made the unknown outcome harmless, and the recovery path made it harmless after a crash as well.

## Limits and open questions

**The SQLite example is the easy case.** It makes idempotency look like one transaction. That is only so when the effect is in your own database. With an external processor, the key needs states, a lock, a recovery path and a sweeper (section 5), and the processor must deduplicate. A processor that cannot is a risk that no handler design removes. The PostgreSQL demonstration used a toy processor of my own and one-second locks; it shows the control flow, not production timing.

**Idempotency-Key is still a draft.** As of 25 November 2026 it is an active Internet-Draft (revision -09, dated 21 November 2026), not a standard, and its details can change before any publication. The `RateLimit` header fields are also a draft (revision -12). Stripe-style key handling is a convention you can follow, not an RFC.

**Compatibility rules are practice, not standard.** The direction rules are widely used engineering practice but, as far as these sources show, not defined by the OpenAPI Specification itself. The specification does say of its own versioning that "occasionally, non-backwards compatible changes may be made in minor versions" where the impact is judged low [OpenAPI]. Even the spec's authors apply judgment about whom a change will hurt, and so must you. Schema tools cannot see meaning, and tolerance of unknown fields cannot be verified for callers you do not control.

**Webhook rules come from one provider's documentation.** Stripe's rules are representative, and other providers differ in signature schemes, retry windows and ordering guarantees. Read your provider's documentation and test its redelivery, not these lines.

**MCP is one protocol's versioning.** Most public HTTP APIs version by path or header with long deprecation windows. The per-request version is a clean design for a protocol with many young clients, and not a rule.

**What is established.** In the primary sources: the idempotency definitions and retry rules of RFC 9110; the meaning of the status codes, including 429 and 503; the Problem Details format; JSON Schema's default of allowing additional properties; the unique-index wait and the atomic ON CONFLICT outcome in PostgreSQL 16. **What is my own:** the stuck-key implementation, the simulations and the Limiter are my code, with assumptions stated.

## In practice

**Review checklist for an API change.**

- Every mutating endpoint has an idempotency story: a client-chosen ID, or a key with a documented scope, lifetime and fingerprint.
- Every call to an external system sits between atomic phases, passes your key downstream, and has a recovery path. Ask "what if we die right here?" at each arrow.
- Every list endpoint is paginated from day one with an opaque cursor, a default and a maximum page size.
- Every error has a stable `type` and a retry class. 429 for a caller over its quota, 503 for the service over its capacity, both with `Retry-After`.
- Every endpoint states its timeout and its rate limit.
- Identity comes from the authenticated token, never from the body.

**Webhook handlers.** Verify the signature against the raw body, check the timestamp, deduplicate by event ID, answer 2xx quickly, and read the current state instead of trusting the order of events.

**Metrics and alerts.** Count requests per API version and per client before you remove anything. Alert on keys older than N minutes that are not finished: the stuck-key sweeper's backlog is the early warning that a downstream call is failing between phases. Watch the rate of 409 `request-in-progress`, 422 `key-reused` and 429.

**Debugging duplicate charges.** "Duplicate charges appear for 0.3% of payments after a deploy." Check, in order: whether every hop forwards the key (a gateway or a new SDK that generates a fresh key per attempt); whether the key's scope is per client; whether its lifetime is shorter than the longest retry; whether the fingerprint covers the amount; whether a retry layer was added above the handler so each attempt now gets a new key; whether a new code path calls the processor before the key row is committed.

**Compatibility in CI.** Run the checker on the schema, add consumer-driven contract tests for the callers that matter, and write behavior changes, such as the hold duration, into a changelog that callers read.

**Common mistakes.** Returning 503 for a per-client quota. Offset pagination on a list that changes. Putting the buyer ID in the request body. Treating the webhook as the source of truth. Treating the idempotency key as only a table, with no plan for the key that never finishes.

## Explain it back

<details><summary>Explain what a timeout tells a client, and what it should do about a payment.</summary>

A good explanation covers:

- Three possible worlds: request lost, response lost, still working; the client cannot tell them apart.
- Idempotent methods may be retried automatically; POST may not unless the server can recognize the repeat.
- The idempotency key, sent unchanged on every retry, and the stored response.
- Cancelling does not tell the client what happened.
- The timeout choice from the downstream p99.9 and the retries it creates.

</details>

<details><summary>Explain the four rules of an idempotency key and where each can go wrong.</summary>

A good explanation covers:

- New key, replay of a finished key, request still running (409), and a reused key with a different body (422).
- The key and the effect must commit together when the effect is local.
- Scope per client, lifetime longer than the longest retry, fingerprint over the whole canonical payload.
- Why PostgreSQL's second insert waits and then fails.

</details>

<details><summary>Explain what happens to a key when the server dies after calling the card processor but before recording the result, and how you recover.</summary>

A good explanation covers:

- Foreign state mutation, atomic phases and recovery points.
- Crash A (before the call) and crash B (after the call): the processor's state differs.
- The lock with a timeout, 409 while it is fresh, takeover when stale.
- Passing the same key to the processor, so that repeating the call cannot charge twice.
- The sweeper and the alert on old unfinished keys.

</details>

<details><summary>Explain when to return 429 and when 503, and what the client does with each.</summary>

A good explanation covers:

- 429: this caller is over its quota; the service is healthy; `Retry-After` says when.
- 503: the service cannot take the request, whoever asks; back off with jitter.
- What goes wrong when you swap them: false outages, wrong alerts, error budget spent on a customer's burst, or unthrottled clients.
- The advertised-quota header draft as an option, not yet a standard.

</details>

<details><summary>Explain how you would decide whether a change to an API is safe.</summary>

A good explanation covers:

- Direction of data flow: responses may gain, requests may loosen; the opposite is breaking.
- Backward and forward compatibility, and saying who reads what.
- Enum values, required fields, limits, field renames and tolerant readers.
- Changes in meaning that no schema check sees.
- Per-version traffic metrics, consumer-driven tests, and a deprecation window.

</details>

## Interview questions

<details><summary>Design the API for holding and buying seats.</summary>

**Model answer.** Name the entities (event, seat, hold, order, payment) and the operations, with the retry story for each. Browse with `GET /v1/events` (paginated, cursor) and `GET /v1/events/{id}/seats`. Hold with `PUT /v1/holds/{hold_id}`, with a client-chosen ID, so a retry cannot make a second hold; the response carries `expires_at`. Pay with `POST /v1/payments` and an `Idempotency-Key`, returning 201 or a 202 with a status link. Errors are problem+json with stable types: 409 seat-unavailable or hold-expired, 422 card-declined or key-reused, 429 for a caller over its quota. Identity comes from the token, not the body. Mention that a payment provider will also call back by webhook.

**Common weak answer.** `POST /buy` with `user_id` and `seat_id` in the body. It has no retry story, takes identity from the client, and hides the hold and its expiry.

**Follow-up.** *Why is the hold a PUT and the payment a POST?* A hold is a named thing the client can name in advance, so repeating the create is harmless. A payment is an action, so it needs a key for the server to recognize the repeat.

</details>

<details><summary>A client times out on a payment. What does it do?</summary>

**Model answer.** It does not know whether the charge happened. It retries the same request with the same idempotency key, not a new one, with backoff and a limit. If it never gets an answer it queries the payment status using the key or the payment ID instead of paying again. Cancelling does not tell it the outcome. The server stores the response under the key and replays it.

**Common weak answer.** "Retry the payment." Without a key, that charges twice. The opposite weak answer, "show an error and let the user try again," has the same problem.

**Follow-up.** *May it retry a PUT automatically?* Yes: PUT is idempotent by definition, so repeating it has the same intended effect.

</details>

<details><summary>How do you implement idempotency keys, and what if the server crashes after calling the card processor but before recording the result?</summary>

**Model answer.** A table keyed by `(client, key)` with a fingerprint, a recovery point, a lock time and the stored response. Phase 1, in one transaction, creates the key or takes over a stale one. Then the processor call, with our key passed downstream. Phase 2 records the response and releases the lock. A crash between the call and phase 2 leaves the key `started`; an immediate retry gets 409, and once the lock is stale a retry or a sweeper repeats the call with the same key, so the processor returns the same charge, and finishes the key. Alert on old unfinished keys.

**Common weak answer.** "Insert the key and the payment in one transaction." That is right only when the effect is in your own database; an external charge cannot be rolled back with it.

**Follow-up.** *What if the processor does not accept keys?* Look the payment up by your own reference before repeating the call; if the processor cannot be queried either, you cannot make the operation safe and must reconcile by hand.

</details>

<details><summary>Which status do you return when a client exceeds its rate limit? When the whole service is overloaded?</summary>

**Model answer.** 429 with `Retry-After` for a client over its quota: the caller must slow down, the service is healthy. 503, optionally with `Retry-After`, when the service cannot take the request whoever asks. The client retries both later with backoff and jitter, but only a 429 says the caller's own behavior is at fault.

**Common weak answer.** "503 for both." It makes a per-client throttle look like an outage and spends your error budget on one customer's burst.

**Follow-up.** *How can a client avoid hitting the limit?* The server can advertise its quota with the draft `RateLimit-Policy` and `RateLimit` headers, and a client can pace itself; the draft is not a standard yet.

</details>

<details><summary>How do you paginate the event list, and why not with offsets?</summary>

**Model answer.** A `page_size` with a default and a maximum, and an opaque `page_token`; the response carries `next_page_token`, empty at the end. Underneath, keyset pagination: continue after the last `(starts_at, event_id)` seen, using an index on those columns. Offsets break when rows are inserted or deleted between pages, which repeats or skips items, and they get slower as the offset grows. Make the list paginated from the first version, since adding pagination later is a breaking change.

**Common weak answer.** "Use `?page=3&limit=20`." It breaks under concurrent changes and costs more with each page.

**Follow-up.** *Why must the token be opaque?* If callers can parse it, they will, and your storage details become part of the contract.

</details>

<details><summary>Is this change breaking: add a field, add an enum value, make a field required?</summary>

**Model answer.** Say which direction the data flows. Adding an optional response field is safe for tolerant readers. Adding an enum value in a response can break a caller that switches on the old set. Making a request field required breaks every existing caller that does not send it. In terms of compatibility: a new server reading old requests must still work (backward), and old clients must survive new responses (forward). I would check with a compatibility checker in CI and consumer-driven tests, and I would know who calls the endpoint from per-version metrics.

**Common weak answer.** "Adding is always safe." It ignores enums, strict parsers and meaning changes.

**Follow-up.** *Give a change a schema check cannot catch.* The hold duration dropping from 10 minutes to 5: no field changed, but callers' countdowns are now wrong.

</details>

<details><summary>The payment provider tells you the outcome by webhook. What can go wrong?</summary>

**Model answer.** Events are delivered at least once, so duplicates arrive: deduplicate by event ID. They can arrive out of order, and before your own API call returns: treat the event as a hint and read the current state. A forged or replayed request can be sent to your endpoint: verify the signature over the timestamp and raw body and reject old timestamps. A slow handler makes the provider retry: answer 2xx quickly and do the work after. If your endpoint is down the provider retries for days, so the handler must be safe to run late.

**Common weak answer.** "Just update the order when the webhook arrives." It processes duplicates, trusts unauthenticated input and the arrival order.

**Follow-up.** *What if no webhook ever arrives?* Reconcile: poll or list the provider's payments for pending orders and compare.

</details>

<details><summary>Duplicate charges appear for 0.3% of payments after a deploy. How do you diagnose it?</summary>

**Model answer.** Ask what changed in the key path. Check whether every hop forwards the key, whether a new retry layer or SDK now generates a fresh key per attempt, whether the key scope is per client, whether the key lifetime is shorter than the longest retry, whether the fingerprint covers the amount, and whether a new path calls the processor before the key row commits. Group the duplicates by client, version and time between charges; a gap equal to the timeout points at a retry without a key. Then reproduce by killing the handler between phases.

**Common weak answer.** "The processor is double charging." It blames the dependency before checking your own retries and keys.

**Follow-up.** *How would you have caught it before release?* A behavior test that sends the same payment twice with one key and asserts one charge, and a crash test between phases.

</details>

## Check yourself

<details><summary>A client sends a PUT and the connection closes before a response. May it retry automatically?</summary>Yes. PUT is idempotent by definition, so repeating it has the same intended effect as sending it once. The response may differ, since a retry might return 200 where the first would have returned 201.</details>

<details><summary>A client reuses an idempotency key with a different amount. What should the server do?</summary>It should reject the request, with 422 under the draft guidance, and not return the first result. A fingerprint of the payload stored with the key is how the server notices. Treating it as a duplicate would silently ignore the new amount.</details>

<details><summary>A key is stuck in <code>started</code> because the server died after the card was charged. What lets the system finish it without charging again?</summary>A lock timeout lets a retry or a sweeper take the key over, and the same key is sent to the processor, which returns the charge it already made. The key then moves to finished with one charge.</details>

<details><summary>A client exceeds its quota while the service is healthy. Which status, and why not 503?</summary>429 with Retry-After. The caller must change its behavior and the service is fine. A 503 would read as an outage, send the alert to the wrong team and spend your error budget on one customer's burst.</details>

<details><summary>Why does offset pagination repeat or skip items, and what fixes it?</summary>Positions shift when rows are inserted or deleted between pages, so "skip 4" no longer means "after the last item I read". A cursor continues after the last item's sort key, which does not move.</details>

## References
