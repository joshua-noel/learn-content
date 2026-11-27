---
format: 2
course: system-design
order: 6
slug: reliability-controls
title: Reliability controls
promise: Choose deadlines, retry limits, breakers, isolation, load balancing, safe deployment, and recovery targets so that a slow or dead dependency, a bad release, or a lost region costs one feature instead of the whole service.
visibility: public
video: false
minutes: 52
objectives:
  - Compute how retries multiply across layers, and set a retry budget that caps the multiplication.
  - Propagate a deadline through a chain of calls and say what each service should do when little time remains.
  - Explain why a timeout without a breaker or bulkhead can exhaust a shared worker pool, and choose between the controls with the numbers from a simulation.
  - Compare load balancing policies, including how a fast-failing backend attracts traffic under least-connections, and say what a health check must test.
  - Describe a canary release and the recovery targets RPO and RTO, and pick a recovery strategy for each part of Box Office.
prerequisites:
  - requirements-workload-slos
  - api-contracts-safe-change
  - caches-queues-backpressure
sources:
  - { id: SREOverload, title: "Google SRE book, Chapter 21: Handling Overload", url: "https://sre.google/sre-book/handling-overload/", used_for: "per-request and per-client retry budgets, retry only at the layer above, overloaded-don't-retry error, criticality, adaptive throttling and its formula (Equation 21-1, an image on the page)" }
  - { id: SRECascade, title: "Google SRE book, Chapter 22: Addressing Cascading Failures", url: "https://sre.google/sre-book/addressing-cascading-failures/", used_for: "retry amplification, deadlines and propagation, bimodal latency, graceful degradation, crash loops, health checks, exercising rarely used paths" }
  - { id: SRELB, title: "Google SRE book, Chapter 20: Load Balancing in the Datacenter", url: "https://sre.google/sre-book/load-balancing-datacenter/", used_for: "round robin spread, least-loaded and weighted round robin, subsetting, lame duck state" }
  - { id: AWSDegrade, title: "AWS Well-Architected Reliability Pillar, REL05-BP01 Implement graceful degradation", url: "https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_mitigate_interaction_failure_graceful_degradation.html", used_for: "hard and soft dependencies, circuit breaker description, simpler degraded paths, fallback caution" }
  - { id: AWSRetries, title: "AWS Well-Architected Reliability Pillar, REL05-BP03 Control and limit retry calls", url: "https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_mitigate_interaction_failure_limit_retries.html", used_for: "backoff, jitter, limits, retry anti-patterns, metastable failures" }
  - { id: AWSTimeouts, title: "AWS Well-Architected Reliability Pillar, REL05-BP05 Set client timeouts", url: "https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_mitigate_interaction_failure_client_timeouts.html", used_for: "do not rely on default timeouts" }
  - { id: AWSBuilders, title: "Amazon Builders' Library: Timeouts, retries, and backoff with jitter", url: "https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter", used_for: "layered retry multiplication, token bucket, circuit breaker caution, jitter, retries are selfish" }
  - { id: AWSJitter, title: "Marc Brooker, Exponential Backoff and Jitter (AWS Architecture Blog)", url: "https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/", used_for: "capped exponential backoff and full jitter" }
  - { id: AWSFallback, title: "Amazon Builders' Library: Avoiding fallback in distributed systems", url: "https://builder.aws.com/content/3EuS9Sakq7L3VLQIF3qzfMfke1Y/avoiding-fallback-in-distributed-systems", used_for: "four strategies for critical failures; why fallback paths carry latent bugs; exercising them" }
  - { id: Metastable, title: "Bronson, Aghayev, Charapko, Zhu, Metastable Failures in Distributed Systems (HotOS 2021)", url: "https://sigops.org/s/conferences/hotos/2021/papers/hotos21-s11-bronson.pdf", used_for: "definition; the retry case with its numbers; changing policy during overload" }
  - { id: TailAtScale, title: "Dean and Barroso, The Tail at Scale (Communications of the ACM, February 2013)", url: "https://www.barroso.org/publications/TheTailAtScale.pdf", used_for: "hedged requests, tied requests, micro-partitions, selective replication, latency-induced probation; Google's own benchmark figures" }
  - { id: EnvoyLB, title: "Envoy documentation, Load balancers: weighted least request (opened 25 November 2026)", url: "https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers", used_for: "power of two choices (P2C), resistance to herding" }
  - { id: Canarying, title: "Google SRE Workbook, Chapter 16: Canarying Releases", url: "https://sre.google/workbook/canarying-releases/", used_for: "definition of canary and control, the 5% by 20% arithmetic, representativeness, comparing canary with control" }
  - { id: Postmortems, title: "Google SRE Workbook, Appendix C: Results of Postmortem Analysis (outage triggers, 2010 to 2017)", url: "https://sre.google/workbook/postmortem-analysis/", used_for: "binary pushes 37 percent and configuration pushes 31 percent of outage triggers in Google's postmortems" }
  - { id: GoogleDR, title: "Google Cloud, Disaster recovery planning guide (opened 25 November 2026)", url: "https://cloud.google.com/architecture/dr-scenarios-planning-guide", used_for: "definitions of RTO and RPO" }
  - { id: AWSDR, title: "AWS Whitepaper, Disaster Recovery of Workloads on AWS: Disaster recovery options in the cloud (opened 25 November 2026)", url: "https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html", used_for: "backup and restore, pilot light, warm standby, multi-site active/active; replication does not protect against corruption; data plane against control plane" }
checked: 2026-11-25
---
## In brief

Think about a ship. A ship has watertight compartments. A hole in one room floods that room, and the doors between rooms close. The ship floats with a wet cargo hold. Without the doors, one hole sinks the ship.

Software needs the same doors. When one part of a service breaks, you want the damage to stay in that part. Five habits build the doors.

**Set a time limit on every call**, and tell the people you call how much time is left. **Retry a little, not a lot.** If everyone tries three more times, the broken thing gets four times the traffic at exactly the moment it is weakest. Retry with a budget, and wait a random time between tries. **Stop calling what is broken.** When ten calls in a row fail, the eleventh will probably fail too. Stop for a while, and check back now and then. **Keep rooms separate, and keep a simpler mode.** Give each risky dependency its own set of workers, and decide in advance what a smaller, plainer answer looks like. **Change carefully.** Most outages start with a change that the team made. Release to a small part of the traffic first, compare it with the rest, and know how fast you can go back, and how you would recover if you lost a whole site.

Where the analogy breaks: a ship's doors are shut by a crew that can see the flooding. A service's doors are code, and they cannot see the water. They guess from timeouts and error counts, and they can guess wrong. A door that closes too soon cuts off a healthy room. A door that closes too late is useless. Also, the doors are rarely used, so they rarely get tested, and an untested door is one more thing that can fail.

## 1. Failure has states, so plan each one

A service is rarely simply up or down. It moves through states, and each state needs its own response. The SRE book notes that overload and dependency failures often start small and grow through positive feedback: one failing part keeps "increasing the probability that other portions of the system fail" [SRECascade].

![[diagram: 06-failure-states | Four states of a service with what triggers each, what the service does, and what the user sees.]]

Writing the chart before an incident is the work. During an incident nobody has time to decide what "degraded" means.

Recovery is harder than the trigger. The SRE book gives a number for crash loops. A service is healthy at 10,000 requests per second and starts a cascade at 11,000. Dropping to 9,000 "will almost certainly not stop the crashes", because the surviving servers are handling load with reduced capacity and new servers die as they start. If only 10% of servers are healthy enough, the load must fall to about 1,000 requests per second for the system to stabilize [SRECascade]. The load that triggers a cascade is far above the load that lets it recover. Controls that act early, before servers crash, are worth far more than rescue after.

The general pattern has a name. Bronson and colleagues call a **metastable failure** one where a trigger pushes a system into a bad state that persists after the trigger is removed, kept there by a feedback loop (Lecture 4 defines it). Their first example is a retry loop. A web application sends 280 queries per second to a database that copes below 300. A 10-second network outage ends, and the backlog and the retries overload the database. Each query now times out and is retried, so the load is 560 per second, and the database cannot recover. It stays down until the load falls below 150 per second or retries are limited to under 20 per second [Metastable]. The controls in this lecture exist to cut such loops.

## 2. Every call gets a deadline

A call with no deadline can wait forever, and the caller's resources wait with it. The SRE book states the consequence: servers spend resources on requests that will exceed the client's deadline, and "you don't get credit for late assignments with RPCs" [SRECascade]. AWS says the same about defaults: set timeouts deliberately and "do not rely on default values as they are not aware of workload specifics" [AWSTimeouts].

A deadline should travel with the request. With **deadline propagation**, the first service sets an absolute deadline, and each service passes on the time that remains. If server A starts with 30 seconds, uses 7, and calls B, then B has 23 seconds. If B uses 4 and calls C, C has 19 [SRECascade]. Use an absolute time so that nothing needs to subtract elapsed time from a relative one. Check the remaining time before each stage, reduce the outgoing deadline a little "to account for network transit times and post-processing", and set an upper bound for calls to non-critical backends [SRECascade]. A service that receives a request with too little time left should refuse it at once. Working on a request that nobody will read helps no one.

```python
def call_chain(deadline, hops, clock):                   # deadline is an absolute time on the same clock
    for name, work in hops:
        remaining = deadline - clock["now"]
        if remaining < work + 0.05:                      # not enough time, even for network margin
            return f"{name}: refuse, {remaining * 1000:.0f} ms left"
        clock["now"] += work                             # do the work (a real service would compute or sleep)
    return f"ok, {(deadline - clock['now']) * 1000:.0f} ms left"

hops = [("gateway", 0.12), ("inventory", 0.09), ("payment", 0.40)]
print(call_chain(0.80, hops, {"now": 0.0}))              # gateway deadline 800 ms
print(call_chain(0.80, [("gateway", 0.12), ("inventory", 0.09), ("payment", 0.62)], {"now": 0.0}))

# The SRE book's bimodal case: 1,000 threads, 1,000 requests per second at 100 ms, 5% never finish.
def threads_needed(deadline_s, stuck=0.05, rate=1000, normal=0.1):
    return rate * (1 - stuck) * normal + rate * stuck * deadline_s
for deadline in (100, 1):
    need = threads_needed(deadline)
    print(f"deadline {deadline} s: {need:,.0f} threads needed; share served with 1,000 threads {min(1, 1000 / need):.1%}")
```

The gateway sets 800 ms. After 120 ms of its own work it calls inventory with 680 ms. Inventory uses 90 ms, then calls payment with 590 ms. The first call finishes with 190 ms to spare. If payment needs 620 ms, it refuses at once with 590 ms left. The bimodal case shows why the deadline value matters. If 5% of requests never finish and the deadline is 100 seconds, those need $50 \times 100 = 5{,}000$ threads, and the rest need 95. The share served is $1000 / 5095 = 19.6\%$, an error rate of 80.4% [SRECascade]. A deadline of 1 second holds 50 threads for the stuck requests, and 1,000 threads serve everything.

Choose the timeout per hop with Lecture 2's rule: pick a false-timeout rate, such as 0.1%, and set the timeout at the matching percentile of the dependency's latency [AWSBuilders]. Then check the sum against the deadline. If the payment provider's p99.9 is 400 ms, a 400 ms timeout fails about 0.1% of healthy calls. At 270 payment requests per second that is 0.27 false timeouts per second, each one a retry that the idempotency key absorbs. If the gateway deadline is 800 ms, a retry of a 400 ms call after 210 ms of earlier work no longer fits. So either the timeout is shorter, or the retry is skipped when the remaining deadline is smaller than the timeout. Write this rule into the client library, not into each caller. One service that ignores the incoming deadline breaks propagation for everything below it.

## 3. Bound the retries

A retry helps when failures are rare and random. When failures come from overload, a retry adds load to the thing that is overloaded. The Amazon Builders' Library puts it bluntly: "retries are selfish" [AWSBuilders].

The danger multiplies across layers. A user action may pass from the browser to a frontend, a backend, and a database. If the browser, the frontend, and the backend each make up to 4 attempts, one user action can cause $4^3 = 64$ attempts on the database [SRECascade]. The Builders' Library gives a five-deep stack with 3 attempts per layer: $3^5 = 243$ times the load [AWSBuilders]. Both sources give the same rule: retry at one layer only, the layer immediately above the one that is rejecting. A service that has given up should return a specific "overloaded; don't retry" error so that upper layers do not multiply the load. That needs a shared error vocabulary across teams, which is organizational work as much as code [SREOverload].

![[diagram: 06-retry-amplification | Each layer that retries multiplies the attempts below it. Three layers of 4 attempts each send up to 64 requests to the database.]]

Google's design adds two budgets. A request gets at most 3 attempts. And each client allows retries only while they are under 10% of its requests. The per-request limit alone lets load grow to just under 3 times the base. Adding the 10% budget "reduces the growth to just 1.1x in the general case" [SREOverload]. Retries also need three more conditions. The operation must be idempotent, as Lecture 2 showed. The error must be retriable, so permanent errors are not repeated. And waits between attempts need **backoff** and **jitter**: wait longer each time, by a random amount, so failing clients do not all return at the same instant [AWSRetries].

### A storm in numbers

The model has 0.1-second steps. 900 new requests arrive per second. Each step, the backend can do $C \cdot dt$ units of work. Serving a request costs 1 unit, and rejecting one costs 0.1. If $L$ requests arrive in a step, the fraction served is $p$ with $pL + (1 - p) \cdot 0.1 L = C \cdot dt$, so

$$p = \frac{C\,dt/L - 0.1}{0.9}, \qquad 0 \le p \le 1.$$

This is the SRE observation that a backend "can become overloaded even though the vast majority of its CPU is spent just rejecting requests" [SREOverload], in a form you can compute. The backend normally does 1,000 per second. For 30 seconds (from second 20 to 50) it can do 500. The policies differ only in what happens to a rejected request. Clients retry up to 3 more times (4 attempts in all; Google's limit is 3). This is one seeded run of my model:

```python
import random, collections

def storm(policy, seed=1, A=900, C0=1000, Cdeg=500, fault=(20, 50), T=120,
          reject_cost=0.1, tries=4):
    rnd, dt = random.Random(seed), 0.1
    due = collections.defaultdict(list)            # step -> attempt numbers due then
    budget = 0.0
    offered, done = collections.Counter(), collections.Counter()   # per second
    for step in range(int(T / dt)):
        t = step * dt
        C = Cdeg if fault[0] <= t < fault[1] else C0
        lam = A * dt
        n_new = int(lam) + (rnd.random() < lam - int(lam))
        budget = min(budget + 0.1 * n_new, 20)     # retry budget: 10% of new requests
        reqs = [1] * n_new + due.pop(step, [])
        L = len(reqs)
        offered[int(t)] += L
        if L == 0:
            continue
        p = min(1, max(0, (C * dt / L - reject_cost) / (1 - reject_cost)))   # fraction served
        for attempt in reqs:
            if rnd.random() < p:
                done[int(t)] += 1
                continue
            if policy == "none" or attempt >= tries:
                continue
            if policy == "budget":
                if budget < 1:
                    continue
                budget -= 1
            if policy == "immediate":
                delay = 1
            else:
                delay = 1 + int(rnd.uniform(0, min(10, 0.1 * 2 ** attempt)) / dt)
            due[step + delay].append(attempt + 1)
    return offered, done

def rate(d, a, b):                                  # average per second over seconds a..b
    return sum(d[s] for s in range(a, b)) / (b - a)

for policy in ["none", "immediate", "backoff_jitter", "budget"]:
    offered, done = storm(policy, seed=1)
    print(policy, round(rate(offered, 25, 45)), round(rate(done, 25, 45)))   # seconds 25-45 of the fault
```

It prints `none 900 456`, `immediate 3312 182`, `backoff_jitter 3307 187` and `budget 990 445`: offered load and goodput (useful completions per second) during the fault. With no retries, goodput is 456. Immediate retries raise the offered load to 3,312 and cut goodput to 182, less than half of doing nothing. Backoff with jitter spreads the retries, but with the backend still overloaded it barely reduces them: 3,307 offered, 187 goodput. A budget of 10% of traffic keeps goodput at 445. After the fault, goodput returned to 900 under every policy, because retries are capped at 4 attempts. A system with unbounded retries might not recover without help. The AWS guidance says to set a maximum "to avoid creating backlogs that produce metastable failures" [AWSRetries], and the Builders' Library warns that retries "can even delay recovery by keeping the load high long after the original issue is resolved" [AWSBuilders].

Changing `reject_cost` gives the next table, in goodput per second during the fault. Another seed moves each figure by a few requests per second. An expected-value solution of the same equations gives about 3,303 offered and 189 goodput for immediate retry, so differences of that size are sampling noise.

| Reject cost | No retry | Immediate retry | Budget |
|---|---|---|---|
| 0 | 501 | 497 | 502 |
| 0.1 | 456 | 182 | 445 |
| 0.3 | 327 | 0 | 290 |

With free rejections, retries are harmless. As the cost of a rejection rises, immediate retries drive goodput toward zero. The absolute numbers are assumptions of my model; the dependence on the rejection cost is the finding, and nobody should quote "retries cut goodput by 60%" as a fact.

![[diagram: 06-retry-policies | Offered load and goodput during a 30-second fault for four retry policies, from one seeded run of the model, with a backend that can do 500 requests per second.]]

### Backoff and jitter

Capped exponential backoff sleeps $\min(\text{cap}, \text{base} \cdot 2^n)$ before attempt $n$. Without randomness, clients that failed together retry together. Marc Brooker's analysis calls the fix **full jitter**: sleep a random amount between 0 and that value. He found that no-jitter backoff "is the clear loser" in both work and completion time, that full jitter and decorrelated jitter are close, and that "equal jitter" does slightly more work than full jitter and takes much longer [AWSJitter]. This code sends 1,000 clients that fail at the same moment, each retrying 4 times with a base of 1 second:

```python
def retry_times(jitter, rnd, attempts=4, base=1.0, cap=10.0):
    t, out = 0.0, []
    for n in range(attempts):
        wait = min(cap, base * 2 ** n)
        t += rnd.uniform(0, wait) if jitter else wait       # full jitter: a random wait between 0 and the cap
        out.append(t)
    return out

for jitter in (False, True):
    rnd, buckets, total = random.Random(1), collections.Counter(), 0
    for client in range(1000):                              # 1,000 clients fail at the same moment
        for t in retry_times(jitter, rnd):
            buckets[int(t / 0.1)] += 1; total += 1          # 100 ms buckets
    print(f"jitter={jitter}: {total} retries, peak {max(buckets.values())} per 100 ms bucket, spread over {len(buckets)} buckets")
```

Without jitter, all 1,000 retried in the same 100 ms bucket, four times in a row: a peak of 1,000 calls per bucket in 4 buckets. With full jitter the peak was 155 per bucket, spread over 137 buckets. Both sent exactly 4,000 retries, because in this test every attempt fails. When spreading the load lets some attempts succeed, jitter also reduces the total: in Brooker's simulation the jittered approaches "cut down work substantially relative to both the no-jitter approaches" [AWSJitter]. Only a budget sets a hard cap. The Builders' Library adds that jitter helps beyond retries: periodic jobs and timers should get jitter too, since clients on a regular schedule "can line up and trigger their requests at the same time" [AWSBuilders].

## 4. Client-side throttling

Retry budgets limit what a client adds. **Adaptive throttling** limits what a client sends at all once the backend is refusing. Each client keeps two counts for the last two minutes: `requests` it attempted and `accepts` the backend accepted. It sends freely until `requests` reaches $K$ times `accepts`, then rejects new requests locally with probability

$$\max\left(0,\ \frac{\text{requests} - K \times \text{accepts}}{\text{requests} + 1}\right)$$

[SREOverload]. Here $K$ is the multiplier. Locally rejected requests still count as requests, which the SRE book calls "the preferred behavior": as the application keeps trying, the rejection probability climbs until the client carries no more than the backend accepts.

```python
def reject_probability(requests, accepts, K=2.0):
    return max(0.0, (requests - K * accepts) / (requests + 1))
for requests, accepts in [(1000, 1000), (1000, 600), (1000, 400), (1000, 100)]:
    print(f"requests {requests}, accepts {accepts}: K=2 rejects {reject_probability(requests, accepts):.1%}, K=1.1 rejects {reject_probability(requests, accepts, 1.1):.1%}")
```

$K$ is a dial. With the backend accepting 600 of 1,000, $K = 2$ rejects nothing locally, since the backend still takes more than half. $K = 1.1$ already rejects 34.0%. With 400 accepted, $K = 2$ rejects 20.0% and $K = 1.1$ rejects 55.9%. At $K = 2$, the usual choice, the backend ends up rejecting about one request for each one it processes. At $K = 1.1$ only about one in 11 is rejected by the backend. The cost of the lower $K$ is slower recovery, since a client that rejects locally learns of a healed backend only through the few requests it still sends. The SRE chapter says "we generally prefer the 2x multiplier". It also warns that the method works poorly for clients that send only sporadically, whose view of the backend is thin [SREOverload].

## 5. Stop calling what is failing

Suppose the payment provider hangs. Each payment call holds a worker until its timeout. By Little's law (Lecture 1), the workers held equal the rate times the wait: 270 payment requests per second with a 1-second timeout hold 270 workers. A pool of 200 is gone in under a second, and every other request now waits for a worker.

A **circuit breaker** stops that. It watches calls to a dependency. While calls succeed, it is closed and passes them through. When failures cross a threshold, it opens and rejects calls at once, without trying. After a pause, it lets a few calls through to test, in a half-open state. If they succeed, it closes. AWS describes this: "it will stop sending more requests to the downstream system and only occasionally let calls through to test whether the downstream system is available again" [AWSDegrade].

![[diagram: 06-breaker-states | A breaker is closed while calls succeed, opens after repeated failures, and lets a few probes through before closing again.]]

> **Note.** The AWS page describes the stopped state as "a closed state where no additional call are made". The usual convention comes from electrical circuits, where an open circuit carries no current, so the stopped state is called open. This lecture uses open for stopped. Check the vocabulary of your library before you read its documentation.

Here are two breakers. The first opens after a number of failures in a row. The second opens when the failure rate over a window of recent calls is high. Each lets one probe through after the pause. The test calls a dependency that fails 30% of the time:

```python
class Breaker:
    """Opens after `threshold` failures in a row. After `pause` seconds it lets one probe through."""
    def __init__(self, threshold=20, pause=5.0):
        self.state, self.fails, self.threshold, self.pause, self.reopen_at, self.probing = "closed", 0, threshold, pause, 0.0, False

    def allow(self, now):
        if self.state == "open":
            if now < self.reopen_at: return False          # fail fast, use no worker
            self.state, self.probing = "half_open", False
        if self.state == "half_open":
            if self.probing: return False                  # one probe at a time
            self.probing = True
        return True

    def record(self, ok, now):
        if ok:
            self.state, self.fails, self.probing = "closed", 0, False
        else:
            self.fails += 1
            if self.state == "half_open" or self.fails >= self.threshold:
                self.state, self.fails, self.probing, self.reopen_at = "open", 0, False, now + self.pause

class WindowBreaker(Breaker):
    """Opens when at least `min_calls` of the last `window` calls are known and `rate` of them failed."""
    def __init__(self, window=50, min_calls=20, rate=0.25, pause=5.0):
        super().__init__(threshold=10**9, pause=pause)
        self.recent, self.window, self.min_calls, self.rate = [], window, min_calls, rate
    def record(self, ok, now):
        if self.state == "half_open":
            return super().record(ok, now)
        self.recent = (self.recent + [ok])[-self.window:]
        if len(self.recent) >= self.min_calls and self.recent.count(False) / len(self.recent) >= self.rate:
            self.state, self.recent, self.reopen_at, self.probing = "open", [], now + self.pause, False

for name, make in (("20 failures in a row", Breaker), ("25% of the last 50", WindowBreaker)):
    rnd, b, opened_at = random.Random(1), make(), None
    for call in range(1, 2001):                             # a dependency that fails 30% of its calls
        if b.allow(call / 100):
            b.record(rnd.random() > 0.30, call / 100)
        if b.state == "open" and opened_at is None: opened_at = call
    print(f"{name}: first opened at call {opened_at}")
```

The consecutive-failure breaker never opened in 2,000 calls: twenty failures in a row at a 30% failure rate has a chance of about $0.3^{20} \approx 3.5 \times 10^{-11}$. The window breaker opened at call 20. Partial failure is the common case, and it is the one a "20 in a row" rule misses. A breaker has four settings that matter: the failure threshold or rate, the pause, how many probes to allow, and what counts as a failure. Counting only timeouts and 5xx errors is usual. Counting a 400 would open the breaker on the caller's own mistakes. A breaker is per dependency, ideally per endpoint, since one failing operation should not shut off a healthy one.

Breakers are widely promoted, and they are contested. The Builders' Library says why it does not rely on them: they "introduce modal behavior into systems that can be difficult to test, and can introduce significant addition time to recovery." Its alternative is a **token bucket** that limits retries locally (Lecture 4's algorithm, used here on retries): calls may retry while tokens last, then retry at a fixed slow rate when tokens are exhausted, as the AWS SDK has done since 2016 [AWSBuilders]. The AWS reliability pillar still describes breakers as a way to handle a failing downstream service [AWSDegrade]. On 23 November 2026, its best-practice pages carried a notice that they are "for historical reference only and will be deprecated in the future". These are two documented positions from one company, and they do not conflict as much as they seem: a breaker and a retry budget both aim to stop sending work that will fail. A half-open state that admits only a few probes matters, since a breaker that closes at full traffic on a cold dependency can cause the failure it just recovered from.

## 6. Keep failures in separate rooms

A **bulkhead** reserves resources for one purpose so that another cannot use them. A separate pool of workers for payment calls means a hung provider can only block those workers. Per-customer limits are a bulkhead too: when overload happens, "it's vital that the service only delivers error responses to misbehaving customers, while other customers remain unaffected" [SREOverload]. Criticality is another: requests are tagged `CRITICAL_PLUS`, `CRITICAL`, `SHEDDABLE_PLUS`, or `SHEDDABLE`, and when a task overloads it "will reject requests of lower criticalities sooner" [SREOverload].

This simulation of my own runs 900 requests per second for 60 seconds. 70% are browse requests needing 10 ms of work, and 30% are payments against a provider that hangs for 1 second. There are 200 workers, and clients give up after 2 seconds in the queue. A hung call ends as a timeout, and the breaker counts it. It uses the `Breaker` from the previous section.

```python
import heapq

def pools(mode, seed=1, rate=900, T=60, workers=200, pay_pool=40, timeout=2.0):
    rnd, dt = random.Random(seed), 0.01
    cap = {"all": workers} if mode in ("shared", "breaker") else {"browse": workers - pay_pool, "pay": pay_pool}
    free, queue, busy = dict(cap), collections.defaultdict(collections.deque), []
    breaker = Breaker() if mode in ("breaker", "both") else None
    c = collections.Counter()
    for step in range(int(T / dt)):
        now = step * dt
        while busy and busy[0][0] <= now:                         # finished work frees its worker
            _, pool, kind = heapq.heappop(busy); free[pool] += 1
            if kind == "pay" and breaker: breaker.record(False, now)   # a hung call ends as a timeout
        lam = rate * dt
        for _ in range(int(lam) + (rnd.random() < lam - int(lam))):
            kind = "pay" if rnd.random() < 0.3 else "browse"
            c["pay_arrived" if kind == "pay" else "browse_arrived"] += 1
            if kind == "pay" and breaker and not breaker.allow(now): c["pay_failed_fast"] += 1; continue
            pool = "all" if mode in ("shared", "breaker") else ("pay" if kind == "pay" else "browse")
            queue[pool].append((now, kind))
        for pool, q in queue.items():
            while free[pool] > 0 and q:
                arrived, kind = q.popleft()
                if now - arrived > timeout: c[kind + "_gave_up"] += 1; continue
                free[pool] -= 1
                heapq.heappush(busy, (now + (1.0 if kind == "pay" else 0.01), pool, kind))
                c["browse_ok" if kind == "browse" else "pay_hung"] += 1
    return c

for mode in ("shared", "breaker", "bulkhead", "both"):
    c = pools(mode)
    print(f"{mode:9} browse success {c['browse_ok'] / c['browse_arrived']:6.1%}  payment calls hung on the provider {c['pay_hung']:6,}  "
          f"browse gave up {c['browse_gave_up']:6,}  payment gave up {c['pay_gave_up']:6,}  payment failed fast {c['pay_failed_fast']:6,}")
```

| Setup | Browse success | Payment calls hung on the provider | Browse gave up | Payment gave up | Payment failed fast |
|---|---|---|---|---|---|
| One pool, no breaker | 72.8% | 11,700 | 9,054 | 3,887 | 0 |
| One pool, breaker | 100% | 283 | 0 | 0 | 15,828 |
| 40-worker payment pool | 100% | 2,400 | 0 | 12,972 | 0 |
| Both | 100% | 146 | 0 | 137 | 15,828 |

![[diagram: 06-bulkhead | One shared pool is drained by hung payment calls. A separate payment pool leaves the browse workers free.]]

Without protection, hung payments take the workers and more than a quarter of browse requests, which never touch payment, fail. The two controls protect in different ways. A bulkhead caps the damage and is simple: hung calls are capped at 2,400, which is one per payment worker per second for 60 seconds. But payment requests still wait up to the client timeout before they fail, and 12,972 gave up in the queue. A breaker makes them fail at once, but it needs a threshold and a recovery rule, and it did not act instantly: 283 calls hung before it opened, since it counts a failure only when a call times out after a second, and about 270 payment calls start in that second. Using both gives fast failure with a cap. The SRE book recommends a similar split for load from batch clients: a batch proxy "acts like a fuse", so a flood from a big batch job hits the proxy and not the real backends [SREOverload]. The assumptions here are mine: a provider that is either healthy or fully hung, round numbers for pools and thresholds.

## 7. Load balancing and health checks

A load balancer picks the backend for each request. The policy matters more than it looks. The SRE book reports that simple **round robin**, which takes no information about backend state, "can result in a spread of up to 2x in CPU consumption from the least to the most loaded task". It lists reasons: clients that send at different rates, requests that differ in cost (the most expensive can use "1000x (or more)" the CPU of the cheapest), machines of different speed, and performance that changes in ways nobody can predict statically [SRELB]. Two refinements follow. **Least-loaded round robin** keeps a count of active requests per backend and balances among those with the fewest. **Weighted round robin** has each backend report its query rate, error rate and CPU utilization in its responses, and clients weight their traffic by a capability score, with a penalty for failed requests. Google reports that it "significantly reduced the difference between the most and the least utilized tasks" [SRELB].

A third idea avoids global state. **Power of two choices** (P2C) picks two random backends and sends the request to the one with fewer active requests. Envoy's documentation says that Mitzenmacher et al. showed this to be nearly as good as a full scan of all backends, and that it resists herding, where everyone piles on the same least-loaded host [EnvoyLB]. Large systems also limit how many backends each client talks to, since every connection costs memory and CPU at both ends. The SRE book uses subsets of 20 to 100 backends, chosen deterministically, because random subsets leave some backends with far more clients than others [SRELB].

There is a trap in "least connections". A backend that fails fast has few active requests, so it looks idle and attracts traffic. This toy simulation (mine) has 10 backends, one of which answers every request with an error after 1 ms. The other nine take 20 ms on average. Requests arrive at 600 per second. The last two rows add a penalty to the score of a backend in proportion to its recent error rate, in the spirit of weighted round robin.

```python
def balance(policy, seed=1, backends=10, rate=600, T=60, mean_work=0.02, penalty=0.0):
    """Backend 0 is broken: it answers every request with an error after 1 ms. The others take 20 ms on average."""
    rnd, dt = random.Random(seed), 0.001
    active, done, errors, sent, rr = [0] * backends, [], 0, [0] * backends, 0
    ewma = [0.0] * backends                                   # recent error rate per backend
    for step in range(int(T / dt)):
        now = step * dt
        while done and done[0][0] <= now:
            _, b, bad = heapq.heappop(done)
            active[b] -= 1
            ewma[b] += 0.05 * ((1.0 if bad else 0.0) - ewma[b])
            errors += bad
        if rnd.random() < rate * dt:
            score = lambda b: active[b] + penalty * ewma[b]
            if policy == "random": b = rnd.randrange(backends)
            elif policy == "round robin": b, rr = rr % backends, rr + 1
            elif policy == "least connections": b = min(range(backends), key=lambda x: (score(x), rnd.random()))
            else:                                              # power of two choices
                b = min(rnd.sample(range(backends), 2), key=score)
            bad = b == 0
            active[b] += 1; sent[b] += 1
            heapq.heappush(done, (now + (dt if bad else rnd.expovariate(1 / mean_work)), b, bad))
    return sent[0] / sum(sent), errors / sum(sent)

print("one broken backend of 10 that fails fast; fair share would be 10.0%")
for policy, penalty in [("random", 0), ("round robin", 0), ("least connections", 0), ("power of two choices", 0),
                        ("least connections", 20), ("power of two choices", 20)]:
    share, err = balance(policy, penalty=penalty)
    label = policy + (" with an error penalty" if penalty else "")
    print(f"  {label:42} {share:6.1%} of requests go to the broken backend; {err:6.1%} of all requests fail")
```

![[diagram: 06-lb-fast-failing | Share of requests that reach one broken backend that fails fast, for six policies, out of a fair share of 10 percent.]]

Random and round robin send 9.7% and 10.0% of requests to the broken backend, its fair share, so 10% of all requests fail. Least connections sent it 40.5%, and P2C 17.5%, because a backend that answers instantly always looks emptiest. With the error penalty, neither sent any after the first few errors. This toy never sends the penalized backend a request again, so a real system needs probing, as the Tail at Scale paper's latency-induced probation does: it keeps sending shadow requests to an excluded server to collect statistics and reincorporate it when the problem abates [TailAtScale]. The lesson is the one from the SRE book: balance on signals that reflect success, not only on load.

The penalty has a failure mode of its own. The SRE book warns that load balancing that avoids servers that have returned errors "can exacerbate problems further" in an overload: a few backends serve some errors, stop counting toward capacity, and the load on the rest rises [SRECascade]. My toy has one broken backend and nine healthy ones; in an overload many healthy backends return errors at once. Cap the share of the fleet that can be excluded at the same time (my suggestion), and tell an overloaded backend from a broken one by its error type.

Health checks are the other half. A control that removes sick servers can remove healthy ones. The SRE book notes that servers can "appear unhealthy to the load balancing layer", for instance by failing health checks while overloaded without crashing, with an effect "very similar to crashing". The healthy servers then take requests "for a very brief period of time before becoming unhealthy" [SRECascade]. A check should test that the server can do useful work, and must not fail simply because the server is busy. For planned shutdowns, the SRE book describes a **lame duck** state: a task that is shutting down tells its clients to send new requests elsewhere while it finishes what it has, so no unlucky request is cut off [SRELB]. Test what your health check does under overload, since that is when it matters.

## 8. Hedging and the tail

Lecture 1 showed that a request fanning out to many backends is slow if any one of them is. The Tail at Scale paper lists techniques that use replicas to cut latency variability. A **hedged request** sends the same request to one replica and, after a brief delay, to a second, uses whichever answers first, and cancels the other. Naive versions add too much load. One variation waits until the first request has been outstanding for more than the 95th-percentile latency, which "limits the additional load to approximately 5%". In a Google benchmark (2013) that read 1,000 keys from a BigTable table spread over 100 servers, a hedge after a 10 ms delay cut the 99.9th-percentile latency for the whole read from 1,800 ms to 74 ms with 2% more requests [TailAtScale]. **Tied requests** go further: the request is sent to two servers, each told about the other, and when one starts executing, it cancels its twin. That removes most duplicate work, apart from the brief window of one network message delay. The paper also describes micro-partitions (many more partitions than machines, so load can be rebalanced in small pieces), selective replication of hot partitions, and the latency-induced probation of slow machines [TailAtScale].

The load cost is easy to compute and the benefit depends on an assumption. This simulation (mine) draws latencies from a lognormal distribution with a 20 ms median, independent between replicas, and hedges after the 95th percentile:

```python
import math
rnd = random.Random(3)
lat = lambda: rnd.lognormvariate(math.log(20), 0.7)        # ms; slowness independent between replicas (an assumption)
base = sorted(lat() for _ in range(200_000))
p95 = base[int(.95 * len(base))]
hedged, extra = [], 0
for _ in range(200_000):
    first = lat()
    if first > p95:                                          # send a second copy after waiting p95 ms
        extra += 1
        first = min(first, p95 + lat())                      # the faster of the two answers wins
    hedged.append(first)
hedged.sort()
pct = lambda xs, q: xs[int(q * len(xs))]
print(f"p95 delay {p95:.1f} ms; extra requests {extra / len(hedged):.1%}")
print(f"p99 {pct(base, .99):.1f} ms -> {pct(hedged, .99):.1f} ms; p99.9 {pct(base, .999):.1f} ms -> {pct(hedged, .999):.1f} ms")
```

The p95 is 63.3 ms, so 5.0% of requests get a second copy. The p99 falls from 101.3 ms to 83.7 ms and the p99.9 from 174.0 ms to 107.6 ms. If slowness is caused by the request itself, such as a hot seat or a shared database, it is slow on every replica and hedging only adds load. Hedge idempotent calls only, set the delay from a measured percentile, and count hedges against the retry budget so that a bad hour cannot double the load. The Builders' Library points out that quorum reads already work this way, and that the pattern of constant work has a benefit: the "failure path" is also the normal path, so it is always tested. The price is a constant increase in load that you must have the capacity for [AWSFallback].

## 9. Degrade on purpose, and avoid fallback

**Graceful degradation** means returning a lesser answer instead of an error. AWS calls it turning hard dependencies into soft ones: components "should continue to perform their core function even if dependencies become unavailable," perhaps "serving slightly stale data, alternate data, or even no data" [AWSDegrade]. In Box Office the seat map can come from a cache that is a minute old. The recommendations panel can simply vanish. The payment step cannot be faked, so it stays a hard dependency, and the service should say so.

Two warnings, and the way they fit together. A degraded path must be simple. AWS notes it should be "significantly simpler than the primary pathway" and that "generally, fallback strategies should be avoided" [AWSDegrade]. The Builders' Library separates four strategies for critical failures: retry, proactive retry (send in parallel and use the first answer), failover (another copy), and **fallback** (a different mechanism for the same result). It says Amazon "almost never" uses fallback, because distributed fallback strategies "often have latent bugs that show up only when an unlikely set of coincidences occur, potentially months or years after their introduction". Its example: a service fell back to querying the database directly when its cache failed. If the database could carry that load, the cache was unnecessary. If it could not, the fallback would overload it [AWSFallback]. These two sources seem to disagree, and they agree on the risk. The consistent reading is to degrade by doing less of the same work, not by switching to a different mechanism, and to exercise the path regularly. Serving a stale cached seat map is the first kind. Querying the database directly when the cache is down is the second. The Builders' Library's own remedy is to turn fallback into failover and to run both paths all the time, so that neither is a surprise [AWSFallback].

The SRE book says why exercise matters: "the code path you never use is the code path that (often) doesn't work", and it suggests running a few servers near overload on purpose to keep it used [SRECascade]. It also warns that "complex load shedding and graceful degradation can cause problems themselves", with excessive complexity tripping a system into a degraded mode when it is not wanted, and advises a way to turn them off quickly. Controls interact: a breaker, a retry budget, load shedding and degradation together make a system whose behavior in a bad hour nobody can predict from the code. Test each under load, including the failure of the control itself. Cold caches after a restart are the same family of problem; Lecture 4 covers them.

## 10. Changing the system safely

Many outages are caused by the team's own changes. In Google's analysis of thousands of postmortems from 2010 to 2017, binary pushes were the trigger of 37% of outages and configuration pushes of 31%, together more than two thirds [Postmortems]. The control that prevents the most incidents is a careful release.

The SRE Workbook defines **canarying** as "a partial and time-limited deployment of a change in a service and its evaluation". The part of the service that gets the change is the canary and the rest is the control, so canarying is an A/B comparison [Canarying]. The error-budget arithmetic is simple. A bad release that fails 20% of requests, deployed to everyone, risks 20%. Deployed to a 5% canary, it risks $0.05 \times 0.20 = 1\%$ of requests, since "impact on the budget is directly proportional to the amount of traffic exposed to defects" [Canarying]. The same example shows the evaluation trap: fleet-wide monitoring sees only that 1% and may not distinguish it from other errors, while a breakdown by canary and control shows a clear 20% against the baseline [Canarying].

```python
import math
share, bad, base = 0.05, 0.20, 0.001
print(f"whole fleet sees {share * bad + (1 - share) * base:.2%} errors; canary alone sees {bad:.0%}")
def z_test(n1, e1, n2, e2):                                    # two-proportion z statistic, canary vs control
    p = (e1 + e2) / (n1 + n2)
    return (e1 / n1 - e2 / n2) / math.sqrt(p * (1 - p) * (1 / n1 + 1 / n2))
print(f"after 2,000 canary and 38,000 control requests: z = {z_test(2000, 400, 38000, 38):.0f} (canary 400 errors, control 38)")
```

A control at 0.1% errors (my assumption) makes the fleet-wide number 1.10%, while the canary alone sees 20%. A comparison after 2,000 canary requests gives a z statistic of 83, a difference no noise explains. The Workbook lists what makes a canary representative: it must be large enough and last long enough to see diverse requests, it must be compared with a control that shares its conditions (the same time and day: a release on Monday compared with weekend behavior introduces "a large amount of noise"), and its metrics must be attributable to the canary and not to shared infrastructure. It also warns that canary and control can share backends, so a bad canary may hurt the control, and that absolute measures such as the SLO should back up the A/B comparison [Canarying].

My suggestions for Box Office, beyond the Workbook: automate the rollback from the comparison, tied to the burn rate of Lecture 1; roll out in stages (a small percentage, then more, with a pause at each); put every degraded mode and risky new path behind a flag that turns it off without a deploy; and treat configuration changes as releases, since they are nearly a third of triggers. During sale season, freeze changes that are not needed, and keep the rollback path exercised, since an untested rollback is the same kind of door as an untested breaker.

## 11. Losing a zone or a region

Two numbers define recovery. Google Cloud's planning guide defines the **recovery time objective (RTO)** as the maximum acceptable length of time that the application can be offline, and the **recovery point objective (RPO)** as the maximum acceptable length of time during which data might be lost. The RPO describes only the length of time, "it doesn't address the amount or quality of the data that's lost" [GoogleDR]. They differ by data: frequently modified user data might need an RPO of minutes and infrequently modified data hours. The guide also notes that smaller values usually cost more and bring more complexity.

AWS describes four strategies, from cheap and slow to costly and fast [AWSDR]:

| Strategy | What is running in the second site | Recovery |
|---|---|---|
| Backup and restore | Nothing: backups, and the infrastructure must be redeployed | Slowest; suits loss of one data center for a well-built workload |
| Pilot light | Replicated data and switched-off core resources | Must turn on servers and scale up |
| Warm standby | A scaled-down but fully functional copy, always on | Only scaling up is needed; can take traffic at reduced capacity at once |
| Multi-site active/active | Full copies in several regions, all serving traffic | Fastest, and the most complex |

Two cautions come from the same paper. Continuous replication has the shortest time to back up data, "but may not protect against disaster events such as data corruption or malicious attack", as a deletion or a corrupt write is copied too, so point-in-time backups remain necessary. And a failover should use "only data plane operations" where possible, because "the data planes typically have higher availability design goals than the control planes": a plan that needs a console to work may not work during the disaster [AWSDR]. Its guidance for choosing is to use the RTO and RPO needs, and to test the strategy regularly. A restore you have never run is a hope.

For Box Office, set the targets per part. Lecture 5's seat holds commit on a majority, so a zone loss costs nothing if the majority survives, and a region loss with an asynchronous copy elsewhere loses what had not yet replicated. At the 400 holds per second of Lecture 4, an RPO of one second means up to 400 holds could be lost, so decide whether that is tolerable, or whether holds need a synchronous second region and its commit latency (Lecture 5). Receipts and analytics can have an RPO of hours. Write each RPO and RTO down with the strategy that meets it, drill the failover, and time it.

## Worked example

The product team adds a fraud check to the payment path. It is a new dependency, and the procedure is the same as for any: give it a deadline, a budget, a breaker, a bulkhead, a degraded mode and a way to release it. The gateway deadline is 800 ms. The chain is the gateway (120 ms of work), inventory (90 ms), the fraud check, then payment (400 ms at its p99.9). The fraud service's p99.9 is 150 ms (an assumption for the example).

```python
hops = lambda fraud: [("gateway", 0.12), ("inventory", 0.09), ("fraud", fraud), ("payment", 0.40)]
print(call_chain(0.80, hops(0.15), {"now": 0.0}))          # fraud timeout at its p99.9: 150 ms
print(call_chain(0.80, hops(0.10), {"now": 0.0}))          # fraud timeout cut to 100 ms
```

1. **Deadline.** With the fraud check allowed 150 ms, payment starts with $800 - 120 - 90 - 150 = 440$ ms left. Payment needs 400 ms plus the 50 ms margin of the code, so the chain refuses at payment with 440 ms left (the first call prints it). The timeouts add up to more than the deadline allows.
2. **Choose.** Cut the fraud timeout to 100 ms, and payment starts with 490 ms and succeeds with 90 ms to spare (the second call). The price: a 100 ms limit on a service whose p99.9 is 150 ms times out in more than 0.1% of healthy calls, at 270 calls per second more than 0.27 per second. Or call fraud in parallel with inventory, so its time comes off a different part of the budget. A parallel call needs the same deadline arithmetic on the longer branch.
3. **Soft or hard.** Decide with whoever owns the fraud losses. Failing closed (no payment without a check) makes it a hard dependency, and its outage is a payment outage. Failing open for small amounts, with a flag for review, makes it soft. Whichever you pick, write it in the design and exercise it.
4. **Retries.** No retries from the gateway to fraud unless the call is idempotent and the remaining deadline covers it. The fraud service gets the same retry budget as every other client.
5. **Breaker and bulkhead.** A per-endpoint window breaker for fraud, and a small worker pool of its own, so that a hung fraud service cannot use the payment workers (section 6).
6. **Release.** Ship the call behind a flag, canary it on 5% of payment traffic, compare the payment success rate and latency of canary and control, and have the rollback ready before the sale.
7. **Metrics.** Deadline-exceeded count at the fraud hop, breaker state changes, pool saturation, and the share of payments that took the degraded path.

## Limits and open questions

**What is established.** The retry multiplication arithmetic, the budget figures from Google's design, the deadline propagation rules, the description of breaker states, the warnings about fallback and untested paths, the adaptive throttling formula, the definitions of canary, RTO and RPO, and the DR strategies are in the sources above. The hedging and canary figures quoted from Google (the 1,800 ms to 74 ms benchmark, the 37% and 31% triggers) are Google's own, from 2013 and 2010 to 2017.

**What is mine.** Every simulation is a toy: a rejection that costs 10% of serving it, smooth arrivals, a dependency that is healthy or fully hung, round numbers for thresholds and pools, independent replica latencies, one broken backend and nine identical ones. Real systems have partial failures and correlated slowness. The goodput numbers illustrate the mechanism, and they change with the rejection cost, as the table shows. The 5-second pause in the breaker is my own choice, not from any source.

**Open.** How to tune thresholds, pauses and budgets. The sources give starting values (3 attempts, 10% ratio, $K = 2$) and agree that the right values come from load tests and incident history. The SRE book calls load testing "the most important exercise you should conduct" to prevent overload [SRECascade]. Do it with your real retry and breaker settings enabled, and with a dependency that fails in each of the ways above. Whether breakers belong at all is contested (section 5). Whether partial failures, which do not trip consecutive-failure breakers, need a window rate or something else depends on the dependency.

**Contested.** AWS's guidance to avoid fallback and its guidance to design degraded modes sit in tension, resolved in section 9 by degrading with the same mechanism. Reasonable teams disagree on active/active against warm standby: the first costs more and is harder to build correctly, and the second pays with recovery time.

**Left out.** Safe database migrations and schema changes (see the API change rules of Lecture 2), and an in-depth treatment of multi-region data design, which Lecture 5 touches. Lecture 10 runs a whole design and uses these controls in order.

## In practice

**Put the controls in the client library, not in each caller.** A checklist for that library: a required default timeout (never the library default); a retry policy object with a budget and a maximum of 3 attempts; deadline propagation as an absolute time, and refusal when too little time remains; idempotency key pass-through; a breaker per endpoint, counting only 5xx and timeouts, with a window rate and not only a streak; and metrics for attempts against first tries.

**Metrics to watch.** The retry ratio (attempts divided by first attempts), breaker state changes, saturation per bulkhead pool, deadline-exceeded counts by hop, requests shed by criticality, and the age of the last verified restore. A rising retry ratio is an early warning of a storm.

**Release practice.** The canary percentage and duration written down for each service; an automatic rollback trigger tied to the SLO burn rate; a flag for every degraded mode; a change freeze rule for the sale; configuration changes held to the same process as code.

**Common mistakes.** Timeouts left at library defaults. Retries at every layer. A health check that fails when the server is merely busy. A breaker that counts 4xx. Least-connections balancing with a backend that fails fast. Comparing a canary with last week's baseline. A DR plan that depends on a control plane that is down, or a backup that was never restored. A degraded mode that is never exercised and so does not work when needed.

**A review question for any new dependency.** What is its deadline, its retry rule, its breaker, its pool, its degraded answer, and how do we turn it off? The worked example shows the walk.

## Explain it back

<details><summary>Explain to a colleague how retries cause an outage, and how to bound them.</summary>

A good explanation covers:
- retries help for rare random errors and add load when the cause is overload
- layers multiply: three layers of 4 attempts make 64 attempts on the database
- the numbers from the storm model: immediate retries took goodput from 456 to 182, a 10% budget kept it at 445
- retry at one layer, a per-request cap of 3, a per-client budget of 10%, backoff with full jitter, and an overloaded-don't-retry signal
- why jitter spreads load but does not cap it
</details>

<details><summary>Explain why a hung dependency can take down unrelated endpoints, and what stops it.</summary>

A good explanation covers:
- workers held equal rate times wait: 270 payment calls per second at 1 second hold 270 workers, more than a pool of 200
- the simulation: with one pool, 72.8% of browse requests succeeded, and none of them touched payment
- the bulkhead caps the damage at its own pool but lets requests wait; the breaker fails fast but needs time to notice (283 hung calls)
- deadlines so that nothing waits without a bound
- why using both gives fast failure with a cap
</details>

<details><summary>Explain how a load balancer should choose a backend, and what goes wrong with least connections.</summary>

A good explanation covers:
- round robin ignores load and can leave a 2x spread in CPU
- least-loaded, weighted round robin and power of two choices use more information
- a fast-failing backend has few active requests, so it looks idle and attracts traffic (40.5% against a fair 10%)
- the fix: score on success, not only load, and probe excluded backends again
- health checks that test useful work and do not fail when the server is only busy
</details>

<details><summary>Explain how you would deploy a change to the hold service during sale season.</summary>

A good explanation covers:
- most outages come from the team's own binary and configuration pushes (37% and 31% in Google's analysis)
- a canary on a small share of traffic, compared with a control at the same time, by canary and control separately
- the arithmetic: a 20% failure on 5% of traffic costs 1% of requests and looks small on fleet-wide graphs
- automatic rollback tied to the burn rate, staged rollout, and a flag for the new path
- a change freeze for what is not needed, and an exercised rollback
</details>

## Interview questions

<details><summary>How do retries cause outages? How do you bound them?</summary>

**Model answer.** A retry adds load to a dependency at the moment it is weakest. Layers multiply: if three layers each make 4 attempts, one user action becomes 64 attempts on the database. In the lecture's model, immediate retries cut goodput from 456 to 182 requests per second. Bound them: retry at one layer, at most 3 attempts per request, a per-client budget of about 10% of requests, capped exponential backoff with full jitter, and an "overloaded, don't retry" signal from below. Only retry idempotent operations and retriable errors.

**Common weak answer.** "Use exponential backoff." Backoff and jitter spread retries in time but barely reduce them while the backend stays overloaded (3,307 offered against 990 with a budget).

**Follow-up.** *Which jitter?* Full jitter: sleep a random time between 0 and the capped backoff. It does the least work and finishes fastest in Brooker's tests, and equal jitter does more work and takes longer.
</details>

<details><summary>Explain a circuit breaker's states. When would you not use one?</summary>

**Model answer.** Closed passes calls and counts failures. When failures cross a threshold, it opens and rejects calls at once, which saves workers. After a pause it goes half-open and lets a few probes through. If they succeed it closes, otherwise it reopens. Count only timeouts and 5xx, keep one per dependency or endpoint, and use a failure rate over a window, because a streak rule never opens at a 30% failure rate. The Builders' Library avoids breakers because they add modal behavior that is hard to test and can slow recovery, and prefers a retry token bucket. Skip a breaker when a retry budget and a deadline already bound the load, and when the dependency's failures are not predictive of the next call.

**Common weak answer.** "It stops calls after errors." It leaves out half-open recovery and the choice of what counts as a failure, which is where breakers go wrong.

**Follow-up.** *What does a breaker not stop?* The calls already in flight: 283 payment calls hung before it opened in the simulation.
</details>

<details><summary>A dependency hangs. How do you stop it taking down unrelated endpoints?</summary>

**Model answer.** Start from the arithmetic: workers held equal rate times wait, so a 1-second hang at 270 calls per second needs 270 workers. A shared pool of 200 is drained, and browse requests, which never touch payment, wait too (72.8% success in the simulation). Put the dependency in its own pool (a bulkhead) so only its workers hang, add a breaker so payment requests fail at once, and set deadlines so nothing waits without a bound. Decide what the user sees: payment is a hard dependency and says so, and the recommendations panel can vanish.

**Common weak answer.** "Add a timeout." A timeout bounds each call, but with enough calls the pool is still drained.

**Follow-up.** *What does the bulkhead cost?* Idle capacity when the pool is not needed, and requests in its pool still wait up to the client timeout.
</details>

<details><summary>How does your load balancer pick a backend? What happens when one backend is slow but healthy, or fast and failing?</summary>

**Model answer.** Round robin is simple and ignores load, and it can leave a 2x CPU spread. Least-loaded and power of two choices use active request counts: P2C picks two at random and takes the one with fewer, nearly as good as a full scan and resistant to herding. Weighted round robin uses backend-reported utilization and penalizes failures. A slow backend is handled by load-aware policies, because it accumulates active requests and gets less traffic. A fast-failing backend looks idle and attracts traffic under least connections (40.5% against a fair 10% in my toy), so use error-aware scoring or outlier ejection, probe ejected backends again, and cap how much of the fleet can be ejected at once, since in an overload ejecting busy backends moves their load onto the rest. Health checks must test useful work and must not fail on mere busyness.

**Common weak answer.** "Least connections is the best." It sends the most traffic to a backend that errors instantly.

**Follow-up.** *Why subsetting?* Every connection costs memory and CPU at both ends, so each client talks to a subset of 20 to 100 backends.
</details>

<details><summary>How do you deploy a change to the hold service safely during sale season?</summary>

**Model answer.** Binary and configuration pushes are the two largest outage triggers (37% and 31% in Google's postmortems), so treat all changes as releases. Canary on a small share of traffic, compare canary and control side by side, since a 20% failure on 5% of traffic looks like 1% on fleet-wide graphs. Roll out in stages, with automatic rollback tied to the SLO burn rate. Put the new path behind a flag that can be turned off without a deploy. Freeze changes that are not needed during the sale, and keep the rollback exercised.

**Common weak answer.** "Test it in staging and deploy at night." Staging does not carry production traffic, and nothing limits the damage of a bad push.

**Follow-up.** *What makes a canary representative?* Enough traffic and time to see diverse requests, a control run at the same time, and metrics attributable to the canary and not to shared infrastructure.
</details>

<details><summary>What are your RPO and RTO? What happens if the region is lost?</summary>

**Model answer.** RTO is how long the service may be down. RPO is how much time of data may be lost. Set them per part. Holds commit on a majority, so a zone loss is survivable; with an asynchronous copy in another region, a region loss can lose what had not replicated, up to 400 holds per second of lag at the lecture's rate. Receipts can tolerate hours. Match a strategy to each target: backup and restore, pilot light, warm standby, or active/active, each faster and costlier. Keep point-in-time backups as well, since replication copies corruption, and fail over with data-plane operations only. Drill the failover and the restore, and time them.

**Common weak answer.** "We replicate to a second region." It does not give targets, does not cover corruption, and does not say how long recovery takes or whether it was ever tested.

**Follow-up.** *Why can replication not replace backups?* A bad write or a deletion is replicated too.
</details>

## Check yourself

<details><summary>Three layers each make up to 4 attempts. How many requests can the database receive for one user action?</summary>The attempts multiply: $4 \times 4 \times 4 = 64$. Each layer retries what the layer below already retried. The fix is to retry at one layer only, and to return an "overloaded, don't retry" signal from below.</details>

<details><summary>A dependency hangs for 1 second per call and you have 200 workers. At what call rate do the workers run out?</summary>At 200 calls per second. Workers held equal rate times wait, so 200 per second times 1 second is 200 workers. Above that rate every other request queues behind the hung calls.</details>

<details><summary>Why does a breaker that opens after 20 failures in a row never open for a dependency that fails 30% of the time?</summary>Twenty failures in a row at a 30% failure rate has a chance of about $0.3^{20}$, roughly 3.5 in $10^{11}$. A window breaker, which opens when a share of the last calls failed, opened at call 20 in the test.</details>

<details><summary>Why does a least-connections balancer send extra traffic to a backend that fails fast?</summary>Its requests finish in a millisecond, so it has few active requests and looks the least loaded. In the toy it received 40.5% of requests against a fair share of 10%. Score on recent errors as well, and probe excluded backends again.</details>

<details><summary>A bad release fails 20% of requests. You deploy it to a 5% canary. What share of all requests fails, and why can that be hard to see?</summary>$0.05 \times 0.20 = 1\%$ of requests, directly proportional to the traffic exposed. Fleet-wide monitoring sees only about 1% and may not tell it from other errors. Break the metrics down by canary and control, and the canary shows 20%.</details>

## References
