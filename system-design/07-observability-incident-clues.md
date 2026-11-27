---
format: 2
course: system-design
order: 7
slug: observability-incident-clues
title: Observability and incident clues
promise: Connect an SLO to the metrics, traces, and logs that find a slow or failing request, and run the first hour of an incident, undoing the last change before you diagnose.
visibility: public
video: false
minutes: 45
objectives:
  - Explain the difference between a symptom and a cause, and say which one should page a person.
  - Compute why a mean latency can look healthy while the tail breaks the SLO and how long a multiwindow alert takes to fire, and choose the right metric type for a number.
  - Describe how a trace ID travels between services and through a queue, and what breaks when one hop drops it.
  - Compare head and tail sampling, and say what each costs and what each misses.
  - Run the first steps of an incident in order (assess, mitigate, diagnose) and say what a useful postmortem contains.
prerequisites:
  - requirements-workload-slos
  - reliability-controls
sources:
  - { id: SREMonitor, title: "Google SRE book, Chapter 6: Monitoring Distributed Systems", url: "https://sre.google/sre-book/monitoring-distributed-systems/", used_for: "symptoms and causes, black-box and white-box, four golden signals, the tail, page rules, case studies, simplicity" }
  - { id: SRESLO, title: "Google SRE book, Chapter 4: Service Level Objectives", url: "https://sre.google/sre-book/service-level-objectives/", used_for: "SLIs, measuring at the client" }
  - { id: SREBurn, title: "Google SRE Workbook, Alerting on SLOs", url: "https://sre.google/workbook/alerting-on-slos/", used_for: "burn rate; 14.4 / 6 / 1 page and ticket thresholds; short windows" }
  - { id: WorkbookIR, title: "Google SRE Workbook, Chapter 9: Incident Response (opened 25 November 2026)", url: "https://sre.google/workbook/incident-response/", used_for: "mitigate before root cause, the principles, roles, generic mitigations, declaring early, status updates" }
  - { id: WorkbookPM, title: "Google SRE Workbook, Chapter 10: Postmortem Culture (opened 25 November 2026)", url: "https://sre.google/workbook/postmortem-culture/", used_for: "blameless postmortems, what a good one contains, action items, timing" }
  - { id: WorkbookTriggers, title: "Google SRE Workbook, Appendix C: Results of Postmortem Analysis (opened 25 November 2026)", url: "https://sre.google/workbook/postmortem-analysis/", used_for: "Table C-1: outage triggers 2010 to 2017" }
  - { id: WorkbookCanary, title: "Google SRE Workbook, Chapter 16: Canarying Releases (opened 25 November 2026)", url: "https://sre.google/workbook/canarying-releases/", used_for: "most incidents triggered by binary or configuration pushes; canary against control" }
  - { id: OTel, title: "OpenTelemetry Specification 1.63.0: overview, trace API, context propagation", url: "https://opentelemetry.io/docs/specs/otel/overview/", used_for: "traces as DAGs of spans, SpanContext, SpanKind, status, links; default propagators at /context/api-propagators/" }
  - { id: OTelSDK, title: "OpenTelemetry Specification: Trace SDK (samplers)", url: "https://opentelemetry.io/docs/specs/otel/trace/sdk/", used_for: "default sampler, TraceIdRatioBased, sampled flag" }
  - { id: OTelMetrics, title: "OpenTelemetry Specification: Metrics SDK and data model", url: "https://opentelemetry.io/docs/specs/otel/metrics/sdk/", used_for: "default histogram buckets, cardinality limit and overflow, exemplars" }
  - { id: OTelModel, title: "OpenTelemetry Specification: Metrics Data Model (opened 25 November 2026)", url: "https://opentelemetry.io/docs/specs/otel/metrics/data-model/", used_for: "sum, gauge and histogram points; delta and cumulative temporality" }
  - { id: OTelLogs, title: "OpenTelemetry Specification: Logs data model", url: "https://opentelemetry.io/docs/specs/otel/logs/data-model/", used_for: "TraceId, SpanId and severity fields on a log record" }
  - { id: OTelMessaging, title: "OpenTelemetry Semantic conventions: messaging spans (status Development; opened 25 November 2026)", url: "https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/", used_for: "producer and consumer spans, context in messages, links" }
  - { id: OTelProfiles, title: "OpenTelemetry Specification: Profiles (status Alpha; opened 25 November 2026)", url: "https://opentelemetry.io/docs/specs/otel/profiles/", used_for: "profile samples that can carry a span link" }
  - { id: TailSampling, title: "OpenTelemetry Collector contrib: tail sampling processor README (main branch, stability beta for traces; opened 25 November 2026)", url: "https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/processor/tailsamplingprocessor/README.md", used_for: "grouping by trace ID, decision_wait, num_traces, policies, late spans, scaling" }
  - { id: LBExporter, title: "OpenTelemetry Collector contrib: load balancing exporter README (opened 25 November 2026)", url: "https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/exporter/loadbalancingexporter/README.md", used_for: "routing by trace ID so one collector sees a whole trace" }
  - { id: PromTypes, title: "Prometheus documentation: Metric types (opened 25 November 2026)", url: "https://prometheus.io/docs/concepts/metric_types/", used_for: "counter, gauge, histogram, summary" }
  - { id: PromRate, title: "Prometheus documentation: Query functions, rate() (opened 25 November 2026)", url: "https://prometheus.io/docs/prometheus/latest/querying/functions/#rate", used_for: "counter resets, rate before sum" }
  - { id: PromHist, title: "Prometheus documentation: Histograms and summaries (opened 25 November 2026)", url: "https://prometheus.io/docs/practices/histograms/", used_for: "quantiles cannot be aggregated; histograms can" }
  - { id: GreggUSE, title: "Brendan Gregg, The USE Method (page last updated 24 August 2017; opened 25 November 2026)", url: "https://www.brendangregg.com/usemethod.html", used_for: "utilization, saturation, errors for every resource" }
  - { id: WilkieRED, title: "Grafana Labs, The RED Method: How to Instrument Your Services (post of 3 August 2018 on Tom Wilkie's talk; opened 25 November 2026)", url: "https://grafana.com/blog/the-red-method-how-to-instrument-your-services/", used_for: "rate, errors, duration; RED against USE and the golden signals" }
  - { id: W3C2, title: "W3C Trace Context Level 2 (Candidate Recommendation Draft, 28 March 2024)", url: "https://www.w3.org/TR/trace-context-2/", used_for: "random-trace-id flag" }
  - { id: W3C, title: "W3C Trace Context (Level 1, W3C Recommendation, 23 November 2021)", url: "https://www.w3.org/TR/trace-context/", used_for: "traceparent header format, sampled flag, forwarding a trace" }
checked: 2026-11-25
---
## In brief

Imagine a parcel that arrives late. You want two answers. How often are parcels late? And why was this one late?

For the first, the depot keeps a count: of the day's 1,000 parcels, 15 were more than a day late. The count does not say which ones or why, but it says something is wrong and how badly. That is a **metric**. For the second, every parcel carries a tracking number, and each depot that handles it scans the label and records the time. Afterward you can read the journey of one parcel: two hours at the first depot, an hour on the van, thirty hours in the sorting hall. That is a **trace**. The sorting hall's notebook says "Machine 4 jammed, restarted at 9:12". That is a **log**.

The three work as a chain. The count tells you to look, the journey tells you where, the notebook tells you why. The bell should ring on the count of late parcels, which is what customers feel, and not on every jam of every machine.

One rule comes from emergency work and not from tools. When the bell rings, the first question is what changed today: a new machine, a new route. If something did, put the old one back first and investigate afterward. Customers do not care that you understand the jam. They care that parcels move.

Where the analogy breaks: parcels carry their labels by themselves. In software, every service must copy the tracking number into its next call, and one service that forgets cuts the journey in two. Recording every journey is costly, so systems keep only a share, and the one you need may not be in it. And you cannot add a label to a parcel that is already lost, so the instruments must be in place before the incident.

## 1. Symptoms page you, causes explain

**Observability** is how well you can work out what a system is doing from what it emits. The SRE monitoring chapter says a monitoring system should answer two questions: "what's broken, and why?" The first is the **symptom**, the second a possibly intermediate **cause**. It calls this "one of the most important distinctions in writing good monitoring with maximum signal and minimum noise" [SREMonitor].

The distinction depends on where you stand. Slow database reads are a symptom for the database team and a cause for the team whose website is slow. Each team should alert on what its own users feel, and look at the layers below only to explain.

Paging is expensive. A page should be urgent, actionable, and about something actively or imminently user-visible; "every page should be actionable" and "require intelligence" [SREMonitor]. The SLO and error budget from Lecture 1 give the rule: page when the budget is burning fast enough to matter (Section 6).

A noisy alert is not harmless. The chapter tells how Bigtable's SLO was once based on the mean performance of a synthetic client. Because of a long tail, "the worst 5% of requests were often significantly slower than the rest". Email alerts fired as the SLO approached, pages fired when it was exceeded, and "both types of alerts were firing voluminously". The team could not find the few actionable alerts and missed real user problems. Their remedy was to dial the SLO back to the 75th percentile temporarily, disable email alerts, and fix the underlying problems [SREMonitor]. An alert that fires 40 times a week and gets no action is the same failure: delete it, fix the cause, or change what it measures, but do not leave it to teach people to ignore the next page.

The chapter also advises keeping the rules that catch real incidents "as simple, predictable, and reliable as possible", and says signals "collected, but not exposed in any prebaked dashboard nor used by any alert, are candidates for removal" [SREMonitor]. Every layer of cleverness is one more thing that can be wrong during an incident.

## 2. What to measure: golden signals, RED, and USE

For any user-facing system the SRE book names four **golden signals**: **latency**, **traffic**, **errors**, and **saturation** [SREMonitor]. Two details matter.

First, track the latency of failures separately from successes. A request that fails fast looks great on a latency graph, and a slow error is "even worse than a fast error". If 50 of 1,000 requests fail in 5 ms and the rest take 70 ms, the mean is $(50 \times 5 + 950 \times 70)/1000 = 66.8$ ms, better than the 70 ms users see on success.

Second, use the tail, not the mean. The same chapter warns that a service with a 100 ms average may have 1% of requests taking 5 seconds.

Interviewers use two shorter names. **RED**, from Tom Wilkie (he created it in 2015), is for every request-driven service: **rate** (requests per second), **errors** (how many of those fail), and **duration** (how long they take). It is "a good proxy to how happy your customers will be", and giving every service the same three graphs lets people go on call for code they did not write [WilkieRED]. **USE**, from Brendan Gregg, is for every resource such as a CPU, a disk, a connection pool or a queue: **utilization** (the share of time it was busy), **saturation** (extra work it cannot service, often a queue length) and **errors** (a count of error events) [GreggUSE]. Wilkie's summary is that RED is about your users and USE is about your machines, two views of one system; the golden signals are RED plus saturation [WilkieRED].

| Question | RED, per service | USE, per resource |
|---|---|---|
| How much work? | Rate | Utilization |
| Is work waiting? | (not covered; the golden signals add saturation) | Saturation: queue length |
| Is anything failing? | Errors | Errors |
| How slow is it for a user? | Duration | (not covered) |

Gregg's page makes three points worth keeping. Any saturation above zero can be a problem. Averages hide bursts: a customer's monitoring showed CPU utilization never above 80% while five-minute averages hid seconds at 100%. And the method finds bottlenecks and errors only; Gregg calls it one tool in a larger toolbox, and his estimate that it solves about 80% of server issues with 5% of the effort is his own claim [GreggUSE]. A good default is one RED row per service and one USE row per resource the service depends on: for Box Office, worker threads, the database connection pool, and the queue depth.

Black-box and white-box monitoring look at different things. **Black-box** monitoring tests behavior as a user would see it and is symptom-oriented: "the system isn't working correctly, right now". **White-box** monitoring uses internals such as logs and metrics endpoints; it can detect imminent problems and failures masked by retries [SREMonitor]. A retry that hides a failure from users still burns capacity, as Lecture 6 showed, so retry counters belong on the dashboard. An external probe is a good SLI source for availability, because it sees DNS, certificates and the load balancer too. The SLO chapter adds that "not measuring behavior at the client can miss a range of problems that affect users but don't affect server-side metrics", for example a page whose JavaScript is slow while the backend is healthy [SRESLO]. A trace that starts at the gateway inherits that blind spot. Starting it in the browser or app makes the first span the user's wait, at the price of more data from devices you do not control and more care about what is sent.

## 3. A system to measure

Every number in the rest of this lecture comes from one script. It runs Box Office's hold request through the real OpenTelemetry SDK (Python, version 1.45.2) across three services: a gateway, a hold service, and the database call. The 1,000 requests arrive at 900 per second, and 15 of them wait on a row lock. The IDs and timestamps are seeded and set by the script, so every run prints the same figures. The latencies are drawn from a made-up distribution and the lock waits are injected: this is a synthetic demo, not a measurement of any real system.

```python
import json, logging, random
from opentelemetry import trace, propagate
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
from opentelemetry.sdk.trace.id_generator import IdGenerator
from opentelemetry.sdk.metrics import MeterProvider
from opentelemetry.sdk.metrics.export import InMemoryMetricReader
from opentelemetry.trace import SpanKind

rng = random.Random(7)                                    # every number below is repeatable

class SeededIds(IdGenerator):                             # the SDK's own generator is random
    def generate_span_id(self): return rng.getrandbits(64) or 1
    def generate_trace_id(self): return rng.getrandbits(128) or 1
    def is_trace_id_random(self): return True

exporter = InMemorySpanExporter()
provider = TracerProvider(id_generator=SeededIds())
provider.add_span_processor(SimpleSpanProcessor(exporter))
reader = InMemoryMetricReader()
meter = MeterProvider(metric_readers=[reader]).get_meter("boxoffice")
gw = provider.get_tracer("gateway")
hs = provider.get_tracer("hold-service")
hold_ms = meter.create_histogram("boxoffice.hold.duration", unit="ms")
hold_count = meter.create_counter("boxoffice.hold.requests")

class JsonFormatter(logging.Formatter):                   # one JSON object per line, with the trace ID
    def format(self, rec):
        c = trace.get_current_span().get_span_context()
        return json.dumps({"level": rec.levelname, "msg": rec.getMessage(),
                           "trace_id": f"{c.trace_id:032x}" if c.is_valid else None,
                           "span_id": f"{c.span_id:016x}" if c.is_valid else None})
log_lines = []
class Keep(logging.Handler):
    def emit(self, rec): log_lines.append(self.format(rec))
handler = Keep(); handler.setFormatter(JsonFormatter())
log = logging.getLogger("boxoffice.hold"); log.addHandler(handler); log.setLevel(logging.INFO)

T0, NS = 1_700_000_000 * 10**9, 10**6                     # a fixed clock; times below are in ms

def hold_request(start_ms, lock_wait=0.0, forward_header=True, seat=1, tracers=None, record=True):
    """One POST /holds through three services. All timestamps are set here, so runs repeat."""
    ns = lambda ms: T0 + int(round(ms * NS))
    validate = rng.gauss(4.0, 0.3)
    update = rng.lognormvariate(3.66, 0.35) + lock_wait   # median about 39 ms, plus any lock wait
    c0 = start_ms + 2.0 + rng.random()                    # gateway work, then the outgoing call
    h0 = c0 + 2.8                                         # network and queueing to the hold service
    v0 = h0 + 1.0
    u0 = v0 + validate + 0.1
    h1 = u0 + update + 1.2
    c1 = h1 + 2.8
    end = c1 + 1.5
    gw_t, hs_t = tracers or (gw, hs)
    root = gw_t.start_span("POST /holds", kind=SpanKind.SERVER, start_time=ns(start_ms))
    client = gw_t.start_span("POST hold-service", context=trace.set_span_in_context(root),
                           kind=SpanKind.CLIENT, start_time=ns(c0))
    carrier = {}
    propagate.inject(carrier, context=trace.set_span_in_context(client))     # writes traceparent
    parent = propagate.extract(carrier) if forward_header else None          # a dropped header: no parent
    server = hs_t.start_span("hold_seat", context=parent, kind=SpanKind.SERVER, start_time=ns(h0))
    sctx = trace.set_span_in_context(server)
    v = hs_t.start_span("validate", context=sctx, kind=SpanKind.INTERNAL, start_time=ns(v0))
    v.end(end_time=ns(v0 + validate))
    u = hs_t.start_span("UPDATE seats", context=sctx, kind=SpanKind.CLIENT, start_time=ns(u0),
                      attributes={"db.system.name": "postgresql", "db.operation.name": "UPDATE"})
    if lock_wait:
        with trace.use_span(u, end_on_exit=False):
            log.info(f"waited {lock_wait:.0f} ms for row lock on seat {seat}")
    u.end(end_time=ns(u0 + update))
    server.end(end_time=ns(h1))
    client.end(end_time=ns(c1))
    if record:
        hold_ms.record(end - start_ms, {"http.route": "/holds", "http.response.status_code": 200},
                       context=trace.set_span_in_context(root))
        hold_count.add(1, {"http.route": "/holds", "http.response.status_code": 200})
    root.end(end_time=ns(end))
    return end - start_ms, carrier["traceparent"]

N, SLOW = 1000, 15
slow_at = set(rng.sample(range(N), SLOW))                 # the requests that wait on a row lock
durations, header = [], None
for i in range(N):
    wait = rng.uniform(900, 1200) if i in slow_at else 0.0
    d, tp = hold_request(i * 1000 / 900, wait, seat=rng.randint(1, 30))
    durations.append(d); header = header or tp

spans = exporter.get_finished_spans()
print(len(spans), "spans in", len({s.context.trace_id for s in spans}), "traces")
print("traceparent:", header)
```

Output:

```text
5000 spans in 1000 traces
traceparent: 00-953f48f1a09f76b5a170b33839263059-95e60af593bd04cf-03
```

Each request makes five spans. The gateway's `POST /holds` is a SERVER span. Its call to the hold service is a CLIENT span, and the header travels between them. The hold service's `hold_seat` is a SERVER span with two children: `validate`, internal work, and `UPDATE seats`, a CLIENT span for the database call. The script also records the request duration in a histogram and a counter, and writes one JSON log line, with the trace ID, for each request that waits on a lock. That is the three signals from one request. The blocks below that start with `# continues` run after this one, in the same program.

## 4. Metrics: counters, gauges, histograms, and rates

A **metric** is a number recorded over time. The type tells you what operations make sense on it.

A **counter** only goes up, or resets to zero when the process restarts: requests served, errors, bytes sent. A **gauge** goes up and down: queue depth, requests in flight, memory in use. Prometheus says not to use a counter for a value that can decrease [PromTypes]. A **histogram** counts how many observations fell into each range of values, so you can estimate percentiles later and add histograms from many servers. A **summary** computes quantiles inside the process over a sliding window; those precomputed quantiles cannot be combined into an overall percentile across instances, while histogram buckets can be summed [PromTypes] [PromHist]. This is why Lecture 1 told you not to average percentiles.

OpenTelemetry has the same ideas under other names. A **Sum** point is a counter when it is monotonic, with delta or cumulative temporality; a **Gauge** point is the last sampled value in a window; a **Histogram** point holds bucket counts [OTelModel]. OpenTelemetry's default histogram buckets have upper bounds 0, 5, 10, 25, 50, 75, 100, 250, 500, 750, 1000, 2500, 5000, 7500, 10000 and then infinity. The specification gives them no unit; they suit a duration recorded in milliseconds [OTelMetrics].

You almost never graph a raw counter. A counter that says 2,200 tells you nothing, while its **rate**, the increase per second, tells you the traffic. The catch is the restart. Taking the last value minus the first across a restart gives a negative traffic. Prometheus's `rate()` treats a drop as a reset and counts from zero, and extrapolates to the ends of the window. Its documentation adds a rule: when you combine `rate()` with `sum()`, take the rate first, then aggregate, "otherwise `rate()` cannot detect counter resets when your target restarts" [PromRate].

```python
# A counter scraped every 15 s: 40 requests per second, and the process restarts between the 30 s and 45 s scrapes.
samples = [(0, 1000), (15, 1600), (30, 2200), (45, 150), (60, 750)]       # (seconds, counter value)

def rate(samples):
    """Per-second increase of a counter. A drop means a reset, so the new value counts from zero.
    This is the simple core of what Prometheus rate() does; the real function also extrapolates to the window edges."""
    total, prev = 0.0, samples[0][1]
    for _, v in samples[1:]:
        total += v - prev if v >= prev else v
        prev = v
    return total / (samples[-1][0] - samples[0][0])

print(f"last minus first, no reset handling: {(samples[-1][1] - samples[0][1]) / 60:6.1f} per second")
print(f"with reset handling:                 {rate(samples):6.1f} per second")

# A gauge is sampled, not summed. Queue depth once a second for a minute, with a 5-second burst at the end.
depth = [0] * 55 + [800, 900, 850, 700, 400]
print(f"queue depth: mean over the minute {sum(depth) / len(depth):.0f}, maximum {max(depth)}")
```

Output:

```text
last minus first, no reset handling:   -4.2 per second
with reset handling:                   32.5 per second
queue depth: mean over the minute 61, maximum 900
```

The simplified function recovers 32.5 per second, not the true 40: a reset loses whatever the counter did between the last scrape before the restart and the restart itself. The gauge shows why averages mislead. A queue that is empty for 55 seconds and holds 900 for a few seconds has a mean depth of 61, a number that describes no moment of the minute. Saturation needs the maximum, or a high percentile of samples, and a short sampling interval.

For latency use a histogram, and set its bucket boundaries around your SLO threshold. Lecture 1 showed how a percentile is estimated from buckets. The point here is the warning: if the threshold sits inside a wide bucket, the histogram cannot say which side of it a request fell on. With the default buckets, a 300 ms threshold sits inside the 250 to 500 bucket. The worked example below shows the same data with a boundary placed at 300.

An **exemplar** is "a recorded value that associates OpenTelemetry context to a metric event". One use is "to link Trace signals w/ Metrics" [OTelMetrics]. A histogram bucket holding a slow observation can carry the trace ID of one request that landed in it, which removes the guess about which trace to open. The worked example uses one.

## 5. Cardinality and the overflow series

Every different combination of label values creates its own time series. With 20 routes, 5 status codes, and 3 regions, that is $20 \times 5 \times 3 = 300$ series. Add a user ID label with 100,000 users and it becomes 30,000,000. Metrics answer how many and how slow. They do not store individual requests, and a user ID belongs in a trace attribute or a log line.

OpenTelemetry guards against runaway labels with a **cardinality limit**: by default 2,000 combinations per metric, after which extra measurements go to a single series marked `otel.metric.overflow` [OTelMetrics]. This prevents runaway cost and also hides detail silently. If a well-meaning change adds a customer ID label, the metric keeps working and becomes less useful. Alert on the appearance of the overflow attribute, and choose labels whose values you can enumerate: routes, status classes, regions.

## 6. Alerting on the budget

Lecture 1 defined the burn rate: how many times faster than allowed the budget is being spent. The Workbook's page thresholds are a burn rate of 14.4 over 1 hour (2% of a 30-day budget) and 6 over 6 hours (5%), with a ticket at 1 over 3 days (10%) [SREBurn]. The workbook pairs each long window with a short one, a twelfth of its length, so that an alert resets soon after the problem ends [SREBurn]. Both windows must exceed the threshold for the alert to fire.

How long does that take? The long window sets how fast the alert fires. This simulation of mine makes the slow share jump from zero at minute 10 and stay constant, and finds the first minute at which both windows pass the threshold.

```python
import numpy as np

PERIOD_MIN, ALLOWED = 30 * 24 * 60, 0.01          # a 30-day budget, a 99% objective

def detect(share, burn, long_min, short_min, onset=10, horizon=5 * 24 * 60):
    """Minutes after onset when the slow share over BOTH windows exceeds burn x allowed, else None.
    The slow share is zero until minute `onset`, then constant: my own simulation of the Workbook's rule."""
    ratio = np.r_[np.zeros(onset), np.full(horizon, share)]
    c = np.r_[0.0, np.cumsum(ratio)]
    for m in range(1, len(ratio) + 1):
        long_avg = (c[m] - c[max(0, m - long_min)]) / long_min
        short_avg = (c[m] - c[max(0, m - short_min)]) / short_min
        if long_avg > burn * ALLOWED and short_avg > burn * ALLOWED:
            return m - onset
    return None

TIERS = [("page: burn 14.4, 1 h and 5 min", 14.4, 60, 5),
         ("page: burn 6, 6 h and 30 min", 6, 360, 30),
         ("ticket: burn 1, 3 days and 6 h", 1, 3 * 24 * 60, 360)]
print(f"{'slow share':>10}  {'tier that fires':<33} {'after':>9}  {'budget spent':>12}")
for share in (1.0, 0.30, 0.15, 0.07, 0.035):
    for name, burn, lg, sh in TIERS:
        t = detect(share, burn, lg, sh)
        if t:
            spent = share / ALLOWED * t / PERIOD_MIN
            print(f"{share:>10.1%}  {name:<33} {t:>5} min  {spent:>11.1%}")
            break
```

Output:

```text
slow share  tier that fires                       after  budget spent
    100.0%  page: burn 14.4, 1 h and 5 min        9 min         2.1%
     30.0%  page: burn 14.4, 1 h and 5 min       29 min         2.0%
     15.0%  page: burn 14.4, 1 h and 5 min       58 min         2.0%
      7.0%  page: burn 6, 6 h and 30 min        309 min         5.0%
      3.5%  ticket: burn 1, 3 days and 6 h     1235 min        10.0%
```

The result is easy to miss. Whatever the severity, the 1-hour page spends about 2% of the monthly budget before it fires, because it fires when the hour's average burn crosses 14.4. A total outage fires after 9 minutes and a 15% slow share after 58, and both have used about the same budget. The 6-hour tier spends 5%, and the ticket tier 10%. A faster alert needs a shorter long window, which fires on shorter blips. So choose the tier so that the budget spent before a page is a number you accept, and write that number next to the alert.

## 7. Traces and spans

A **trace** is the journey of one request. In OpenTelemetry it is "a directed acyclic graph (DAG) of Spans", where a **span** is one operation with a name, start and end times, a parent, and attributes [OTel]. A span holds a name, an immutable **SpanContext** (trace ID, span ID, trace flags, trace state), a parent, a kind, timestamps, attributes, events, links to other spans, and a status. Every span carries a trace ID of 16 bytes (32 hexadecimal characters) and its own span ID of 8 bytes. All spans of one request share the trace ID, and a root span starts a new one [OTel].

![[diagram: 07-trace-waterfall | The slowest trace's five spans on a time axis, from the demo run. Almost all of the time is in the database span.]]

The **kind** says how a span relates to its neighbors. A CLIENT span is an outgoing call that waits for a reply. A SERVER span is the handling of a call from outside. The usual picture is a CLIENT span in the caller that becomes the parent of a SERVER span in the callee. INTERNAL is work inside one process. PRODUCER and CONSUMER describe deferred work such as a queue, where "an initiating span often ends before the correlated CONSUMER span, possibly even before the CONSUMER span starts", so parent-child timing does not apply. A **link** connects such a span to another span without making it a child [OTel].

Status is Unset by default; Error marks failure; and "instrumentation libraries SHOULD NOT set the status code to Ok", leaving Ok for application owners to set explicitly [OTel]. Rules that look at status, such as the tail sampling policy in Section 10, depend on it being set when a request fails.

## 8. The trace ID has to travel

A service receiving a request knows nothing about its caller unless the caller says so. The standard way is the `traceparent` HTTP header from W3C Trace Context. The demo printed one:

```
traceparent: 00-953f48f1a09f76b5a170b33839263059-95e60af593bd04cf-03
```

| Field | Example | Meaning |
|---|---|---|
| version | `00` | The format version |
| trace-id | `953f48f1...3059` | 32 lowercase hex characters. All zeros is forbidden. |
| parent-id | `95e60af593bd04cf` | 16 hex characters: the span that made this call |
| trace-flags | `03` | 8 bits. The lowest bit is the sampled flag. |

If the trace ID is invalid, vendors "MUST ignore the traceparent" [W3C]. The value `03` also has the second bit set. Trace Context Level 2, a W3C Candidate Recommendation Draft of 28 March 2024, defines it as the random-trace-id flag: at least the right-most 7 bytes of the trace ID were chosen at random. Level 1, the 2021 Recommendation, defines only the sampled bit [W3C2]. A receiver creates a child span whose parent is the received parent ID, gives it a new span ID, and sends its own span ID as the parent ID in outgoing calls. Each component either "participates" by changing `traceparent` or just "forwards" it unchanged, and "at a minimum they MUST propagate the traceparent and tracestate headers and guarantee traces are not broken" [W3C]. Where an OpenTelemetry distribution pre-configures propagators, the default is W3C Trace Context together with W3C Baggage [OTel].

What happens when one hop drops the header? This test runs 100 requests twice, in a separate pipeline so the metrics above are untouched.

```python
# continues
test = InMemorySpanExporter()                             # a separate pipeline, so the metrics above stay untouched
p2 = TracerProvider(id_generator=SeededIds())
p2.add_span_processor(SimpleSpanProcessor(test))
pair = (p2.get_tracer("gateway"), p2.get_tracer("hold-service"))
for forward in (True, False):
    test.clear()
    for i in range(100):
        hold_request(5000 + i * 2.0, forward_header=forward, tracers=pair, record=False)
    traces = {s.context.trace_id for s in test.get_finished_spans()}
    print(f"header forwarded: {forward!s:<5}  {len(traces)} traces from 100 requests")
```

Output:

```text
header forwarded: True   100 traces from 100 requests
header forwarded: False  200 traces from 100 requests
```

Forwarded, 100 requests make 100 traces. With one dropped hop they make 200, each cut in two, with no link between the halves.

**Baggage** is a set of name and value pairs propagated with the trace so that a later service can annotate its telemetry with facts from an earlier one, such as the kind of customer [OTel]. Anything placed in baggage or headers is sent to every downstream service the request touches, including ones run by other teams or companies. Do not put personal data or secrets in context. That rule is my engineering judgment, not a statement from the specification, but it follows from how propagation works.

### The queue hop

A queue breaks the call chain: the producer finishes before the consumer starts. The messaging conventions say the producer attaches a **message creation context** to each message, a PRODUCER or CLIENT "send" span, and the consumer's CONSUMER "process" span links to it. Links are the default because a span has only one parent, which is not enough for batches, and because consumption may happen inside some other ambient context. For a single message, the process span may instead use the creation context as its parent [OTelMessaging]. The conventions are at status Development as of 25 November 2026, and they do not fix how the context is attached to a message, so the code puts it in the message attributes.

```python
from opentelemetry import trace, propagate
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
from opentelemetry.trace import SpanKind

exporter = InMemorySpanExporter()
provider = TracerProvider()
provider.add_span_processor(SimpleSpanProcessor(exporter))
tracer = provider.get_tracer("payments")

def publish(queue, order):
    """Producer side: a PRODUCER span, and its context written into the message attributes."""
    with tracer.start_as_current_span("publish payments", kind=SpanKind.PRODUCER):
        attrs = {}
        propagate.inject(attrs)                           # traceparent now rides with the message
        queue.append({"body": order, "attributes": attrs})

def consume_one(msg):
    """One message per span: the consumer joins the producer's trace as a child (the spec allows this)."""
    parent = propagate.extract(msg["attributes"])
    with tracer.start_as_current_span("process payments", context=parent, kind=SpanKind.CONSUMER):
        pass

def consume_batch(msgs):
    """A batch: a span has one parent but many messages, so the consumer starts its own trace and LINKS to each."""
    links = [trace.Link(trace.get_current_span(propagate.extract(m["attributes"])).get_span_context()) for m in msgs]
    with tracer.start_as_current_span("process payments (batch)", kind=SpanKind.CONSUMER, links=links):
        pass

queue = []
for order in ("o-1", "o-2", "o-3"):
    publish(queue, order)
consume_one(queue[0])
consume_batch(queue)

spans = exporter.get_finished_spans()
by_trace = {}
for s in spans:
    by_trace.setdefault(s.context.trace_id, []).append(s.name)
print("traces:", len(by_trace), "for", len(spans), "spans")
single = next(v for v in by_trace.values() if "process payments" in v)
print("single message, parent-child:", single)
batch = next(s for s in spans if s.name == "process payments (batch)")
print("batch span links:", len(batch.links), "producer contexts; its parent:", batch.parent)
```

Output:

```text
traces: 4 for 5 spans
single message, parent-child: ['publish payments', 'process payments']
batch span links: 3 producer contexts; its parent: None
```

The single-message consumer joined the producer's trace. The batch consumer started its own trace, with three links to the three producers. A trace backend that follows links can then take you from the slow batch to each order that was in it. If a message is published without its context, the consumer's trace has no way back to the request that caused it.

## 9. Head sampling

Recording every span is costly. Box Office at 900 requests per second, with 5 spans per trace, produces $900 \times 5 = 4{,}500$ spans per second, or $4{,}500 \times 86{,}400 = 388{,}800{,}000$ spans a day. A 1% sample is 45 spans per second and 3,888,000 a day. I have not priced a byte of it, and prices differ by vendor. The ratio of 100 forces the question: which requests are worth keeping?

**Head sampling** decides when a trace starts. The SDK calls a **Sampler** when a span is created. The default is `ParentBased(root=AlwaysOn)`: record everything that starts a trace, and follow the parent's decision for everything else [OTelSDK]. `TraceIdRatioBased` keeps a fixed fraction chosen deterministically from the trace ID, so services using the same SDK reach the same decision for the same trace. The specification warns that "the exact algorithm was never specified", so different language SDKs, or versions, "may produce inconsistent results for the same input". It recommends the sampler only for root spans, inside `ParentBased`, since it ignores the parent's sampled flag. Specification 1.63.0 (checked 25 November 2026) marks it as deprecated in favor of the composable `ProbabilitySampler`, which is still at Development status, and tells SDKs to keep the old behavior until at least January 1, 2027 [OTelSDK].

The decision comes before the request has finished. That is my reading of the interface: the sampler receives the trace ID, name, kind, attributes and links, and no duration. It cannot know the request will be slow.

The chance of missing a rare event follows from the sampling rate $r$ and the number $k$ of events: $P(\text{miss all}) = (1 - r)^k$. At $r = 1\%$ and $k = 15$, $0.99^{15} = 86\%$ miss, so only 14.0% of the time does the sample hold at least one. To be 95% sure of keeping at least one of $k$ events you need $k \ge \ln 0.05 / \ln(1 - r)$, which is 299 events at 1%. A failure that happens twice an hour will almost never show in a 1% sample.

![[diagram: 07-sampling-odds | The chance that a 1 percent random sample keeps at least one slow trace rises with the number of slow requests.]]

High volume rescues sampling: 15 slow requests in a thousand are easily lost, but at 900 requests per second a minute holds 810 slow ones and a 1% sample keeps about 8. A rarer problem is not rescued. Options are a higher rate, always sampling errors, or deciding after the trace completes.

## 10. Tail sampling: deciding after the trace

**Tail sampling** decides once the trace is complete, so it can keep every error and every slow request. The sampler cannot do this, since it runs when a span starts. It is done in a collector, a separate process that receives spans from many services. The OpenTelemetry Collector's tail sampling processor works like this, as its README describes it [TailSampling]:

1. Spans are grouped by trace ID. "All spans for a given trace MUST be received by the same collector instance."
2. The first span of a trace starts a timer. After `decision_wait` (default 30 seconds) the processor evaluates its **policies** on whatever it has: a latency policy (duration from the earliest start to the latest end), a status code policy, an attribute policy, a probabilistic policy that hashes the trace ID, rate limits, and combinations. The trace is kept if a policy votes to sample it and no drop policy vetoes it.
3. All spans of undecided traces sit in memory, at most `num_traces` of them (default 50,000). When the buffer is full the oldest trace is removed and dropped without a decision.
4. A span arriving after the decision inherits it while the decision is in the buffer, and a configurable decision cache can remember keep decisions longer.

![[diagram: 07-tail-sampling | Spans go to a layer that routes by trace ID, so one collector holds every span of a trace. It waits, applies policies, and forwards only the traces worth keeping.]]

Because step 1 is a hard requirement, scaling is a two-layer design. The first layer uses the load balancing exporter, whose default routing key for traces is the trace ID, so every span of a trace goes to the same backend; the README says this is "especially useful for backends configured with tail-based samplers". When the list of backends changes, about $R/N$ of the routes move [LBExporter]. The second layer runs the tail sampling processor, and the README recommends separate layers for failure isolation [TailSampling].

This script is my own model of those rules, not the processor's code: the same 5-span traces as the demo at 900 requests per second, with 1.5% of requests slow and, as my own assumption, 0.8% failing fast.

```python
import hashlib, random
from collections import deque

# My own model of a collector that decides after the trace. It follows the tail sampling processor README
# (OpenTelemetry Collector contrib, checked 25 Nov 2026): spans are grouped by trace ID, held for decision_wait
# (default 30 s), held in at most num_traces traces (default 50,000), and kept if any policy votes to sample.
class TailSampler:
    def __init__(self, wait=30.0, num_traces=50_000, slow_s=0.3, keep_pct=1.0):
        self.wait, self.cap, self.slow_s, self.keep = wait, num_traces, slow_s, keep_pct / 100
        self.buf, self.first, self.order = {}, {}, deque()   # spans by trace; first arrival; arrival order
        self.kept, self.by_policy = set(), {}
        self.too_early = self.peak_traces = self.peak_spans = self.held_spans = 0

    def vote(self, tid, spans):                          # the three policies of the example
        if any(s[3] == "ERROR" for s in spans): return "status_code"
        if max(s[2] for s in spans) - min(s[1] for s in spans) > self.slow_s: return "latency"
        if int(hashlib.sha256(str(tid).encode()).hexdigest(), 16) % 10_000 < self.keep * 10_000:
            return "probabilistic"

    def on_span(self, now, tid, start, end, status):
        if tid not in self.buf:
            if len(self.buf) >= self.cap:                # buffer full: the oldest trace is dropped unsampled
                old = self.order.popleft(); self.held_spans -= len(self.buf.pop(old)); self.too_early += 1
                del self.first[old]
            self.buf[tid] = []; self.order.append(tid); self.first[tid] = now
        self.buf[tid].append((tid, start, end, status)); self.held_spans += 1
        self.peak_traces = max(self.peak_traces, len(self.buf))
        self.peak_spans = max(self.peak_spans, self.held_spans)
        self.tick(now)

    def tick(self, now):                                 # decide on every trace that has waited long enough
        while self.order and (self.order[0] not in self.buf or now - self.first[self.order[0]] >= self.wait):
            tid = self.order.popleft()
            if tid not in self.buf: continue
            spans = self.buf.pop(tid); self.held_spans -= len(spans); del self.first[tid]
            why = self.vote(tid, spans)
            if why: self.kept.add(tid); self.by_policy[why] = self.by_policy.get(why, 0) + 1

def workload(rps, seconds, seed=11):
    """Span-end events of 5-span traces. 1.5% wait on a row lock (about 1 s); 0.8% fail fast. My assumptions."""
    rng, events, slow, failed = random.Random(seed), [], set(), set()
    for i in range(int(rps * seconds)):
        t0, u = i / rps, rng.random()
        dur = rng.uniform(0.9, 1.25) if u < 0.015 else rng.uniform(0.03, 0.09)
        status = "ERROR" if 0.015 <= u < 0.023 else "OK"
        (slow if u < 0.015 else failed if status == "ERROR" else set()).add(i)
        for name, a, b in (("root", 0, dur), ("client", 0.002, dur - 0.0015), ("server", 0.005, dur - 0.0043),
                           ("validate", 0.006, 0.010), ("update", 0.0103, dur - 0.0055)):
            events.append((t0 + b, i, t0 + a, t0 + b, status if name == "root" else "OK"))
    events.sort()
    return events, slow, failed

def run(rps, seconds, flush=True, **cfg):
    events, slow, failed = workload(rps, seconds)
    ts = TailSampler(**cfg)
    for now, tid, a, b, st in events: ts.on_span(now, tid, a, b, st)
    if flush: ts.tick(events[-1][0] + ts.wait + 1)      # let the traces still waiting reach their decision
    return ts, slow, failed, len({e[1] for e in events})

ts, slow, failed, n = run(900, 60)
print(f"900 requests/s for 60 s: {n} traces, {len(slow)} slow, {len(failed)} failed")
print(f"  kept {len(ts.kept)} traces ({len(ts.kept) / n:.1%}): {ts.by_policy}")
print(f"  slow kept {len(slow & ts.kept)} of {len(slow)}; failed kept {len(failed & ts.kept)} of {len(failed)}")
print(f"  held at the peak: {ts.peak_traces} traces, {ts.peak_spans} spans (900 x 30 = {900 * 30} traces)")

rng = random.Random(5)                                    # head sampling at 1%: each trace kept by a coin flip
for k in (15, len(slow)):
    head = [sum(rng.random() < 0.01 for _ in range(k)) for _ in range(2_000)]
    print(f"head 1%, {k} slow traces: {sum(head) / len(head):.2f} kept on average; "
          f"at least one kept in {sum(h > 0 for h in head) / len(head):.1%} of {len(head):,} runs")

ts2, slow2, failed2, n2 = run(2000, 100, flush=False)
print(f"2,000 requests/s for 100 s, num_traces=50,000: {ts2.too_early} of {n2} traces dropped before a decision; "
      f"slow kept {len(slow2 & ts2.kept)} of {len(slow2)}")
print(f"a 30 s wait fits {50_000 / 30:,.0f} new traces per second in 50,000")
```

Output:

```text
900 requests/s for 60 s: 54000 traces, 841 slow, 436 failed
  kept 1797 traces (3.3%): {'latency': 841, 'status_code': 436, 'probabilistic': 520}
  slow kept 841 of 841; failed kept 436 of 436
  held at the peak: 27002 traces, 134834 spans (900 x 30 = 27000 traces)
head 1%, 15 slow traces: 0.15 kept on average; at least one kept in 13.9% of 2,000 runs
head 1%, 841 slow traces: 8.32 kept on average; at least one kept in 100.0% of 2,000 runs
2,000 requests/s for 100 s, num_traces=50,000: 150000 of 200000 traces dropped before a decision; slow kept 0 of 3024
a 30 s wait fits 1,667 new traces per second in 50,000
```

Tail sampling kept all 841 slow traces and all 436 failed ones, plus a 1% sample of the rest, 3.3% of traces in all. A 1% head sample kept about 8 of the 841. The price is memory and traffic. At the peak the collector held 27,002 traces and 134,834 spans, which is rate times `decision_wait`. Every span is shipped to the collector and buffered, and only a few percent of them survive. When the rate rose to 2,000 per second the default buffer, 50,000 traces, held only 25 seconds of traffic against a 30-second wait. In the model 150,000 of the 200,000 traces were evicted before a decision, the last 50,000 were still waiting when the run ended, and none of the 3,024 slow ones was kept. The README names this failure (`sampling_trace_dropped_too_early`) and the two fixes, a bigger `num_traces` or a shorter `decision_wait`, both of which have a cost [TailSampling]. Watch that metric, and size the buffer as the peak trace rate times the wait.

Tail sampling is also stateful and can still decide on partial data. A trace that is longer than `decision_wait` is judged on what has arrived by then, and spans that come later inherit that decision.

## 11. Logs that join to traces

A **log** is a timestamped record of something that happened. An OpenTelemetry log record has a timestamp, a severity, a body and attributes, plus optional `TraceId` and `SpanId` fields "for logs that are part of request processing" [OTelLogs]. Its `SeverityNumber` orders the levels, so that 17 is an error that is less critical than 20 [OTelLogs]. Write logs as structured records, one JSON object per line, not as sentences to be searched with a pattern. The demo's formatter adds the trace and span ID from the current span, so a log line looks like this one from the run:

```
{"level": "INFO", "msg": "waited 1181 ms for row lock on seat 6", "trace_id": "4b0d51bcb468b1dcbdb6bf5bc370744b", "span_id": "da5a55fdf13838a8"}
```

With that field, the incident ladder has no gap between a slow span and the one log record that explains it: an exact key, not a time window and a guess. Two practices keep logs affordable, and both are my own advice and not from the cited sources: sample or drop high-volume debug lines before they leave the process, and keep logs for a time that depends on their class, so that a security audit trail and a debug line are not stored for the same period.

## 12. Responding to an incident

Everything so far is equipment. This section is the method. The SRE Workbook separates two jobs. **Resolving** an incident means mitigating the impact or restoring the service. **Managing** it means coordinating the responders and making sure information flows. Its principles are: maintain a clear line of command, designate clearly defined roles, keep a working record of debugging and mitigation as you go, and declare incidents early and often [WorkbookIR].

**Mitigate first.** The Workbook states that Google "always aims to first stop the impact of an incident, and then find the root cause". Its order for an active incident is: assess the impact, mitigate it, find the root cause, then fix what caused it and write a postmortem. "Customers do not care whether or not you fully understand what caused an outage. What they want is to stop receiving errors." A **generic mitigation** is an action first responders take to reduce user pain before the cause is understood, for example rolling back a recent release or draining traffic from a failing region. These are "blunt instruments", but "you don't have to fully understand the details—you only need to know the location of the root cause" [WorkbookIR]. In the Workbook's GKE case, the team found a corrupt image's general location at 9:56 a.m. and fixed it at 12:11 p.m.; the authors say that rolling back all images to a known good state after the first finding would have mitigated the incident by about 10 a.m.

**Ask first what changed.** Google's postmortem data gives the reason. In a sample of thousands of postmortems from 2010 to 2017, 37% of outages were triggered by a binary push and 31% by a configuration push, so 68% by a change we made. User behavior change was next at 9% [WorkbookTriggers]. That is Google's experience, not a law, but it sets the order of the first question: what was deployed, flipped or migrated in the last hour, and can it be undone safely? Canarying exists for the same reason: the Workbook notes that most incidents are triggered by binary or configuration pushes, and canarying a change on a small share of traffic limits the damage and the time to find it [WorkbookCanary].

**Roles.** The person who declares the incident normally becomes the **Incident Commander** (IC), who directs the response and, by default, holds every role not yet delegated. The **Operations Lead** (OL) applies the tools to mitigate and resolve. The **Communications Lead** (CL) is the public face: periodic updates to responders and stakeholders, and inquiries. The goals are the "three Cs": coordinate, communicate, and keep control [WorkbookIR]. When three or more people work on an incident, keep a shared document with working theories, eliminated causes and useful debugging data. Say that an incident is happening and that someone is on it, and give regular status updates; otherwise people assume nobody is acting [WorkbookIR].

![[diagram: 07-incident-timeline | Two orders for the same incident. Diagnosing first leaves users hurt until the cause is understood. Mitigating first ends the user impact when the change is undone. The time scale is illustrative, not measured.]]

**Diagnose with the ladder.** When nothing recent explains the problem, or after the mitigation, each rung uses a different signal and narrows the question.

![[diagram: 07-incident-ladder | An alert from the SLO leads to a metric view, then a trace, then a span, then a log line. Each step narrows the question.]]

1. **Alert.** The SLO burn-rate alert fires: users are affected, and how fast the budget is going.
2. **Metrics.** Break the symptom down: which route, which region, which status; check the golden signals and the USE rows for each resource on the path.
3. **Trace.** Open a slow trace from the affected route, or follow an exemplar from a slow bucket. Find the span that holds the time.
4. **Log.** Search the logs by the trace ID of that span.
5. **Fix and verify.** Change something, then watch the same metric come back.

## 13. Postmortems

A **postmortem** is the written record of an incident, made after it is over so that it does not happen again. The Workbook's chapter compares a bad example with a good one. The practices it lists [WorkbookPM]:

- **Blameless.** The document says what in the system allowed the failure, not who caused it. Naming and shaming makes people hide facts. Its advice is that changing automated systems and processes is more reliable than trying to change human behavior.
- **Numbers.** Say how many users, how long, how much traffic. "A well-informed estimate is better than no data at all."
- **Root cause and trigger.** The trigger is what set it off; the root cause is the flaw that made it possible. A paragraph with no depth is a sign of a weak postmortem.
- **Action items that can be checked.** Each has one owner, a priority, a tracking number, a verifiable end state (the Workbook's example: "add an alert when more than X% of our machines have been taken away from us"), and at least one preventive item, not only mitigations. "Improve" and "make better" are not end states.
- **Plain language and prompt.** No dramatic wording. The good example went out in under a week; the bad one waited four months, and in between the incident recurred.
- **Shared widely**, and its action items tracked to closure; the chapter warns that rewarding postmortem writing without rewarding the closing of action items makes an unvirtuous cycle.

## Worked example

This is the ladder run on the demo, with the blocks below continuing the script from Section 3. In this synthetic run there is no deploy to undo, so after the page the diagnosis rungs are the right tool. In a real incident, ask what changed first.

```python
# continues
import numpy as np
from opentelemetry.sdk.metrics import MeterProvider as MP
from opentelemetry.sdk.metrics.view import View, ExplicitBucketHistogramAggregation

d = np.array(durations)
print(f"mean {d.mean():.1f}  p50 {np.percentile(d, 50):.1f}  p90 {np.percentile(d, 90):.1f}  "
      f"p99 {np.percentile(d, 99):.1f}  max {d.max():.1f} ms")

LIMIT_MS, ALLOWED = 300, 0.01                             # the SLO: 99% of holds under 300 ms
slow_share = (d > LIMIT_MS).mean()
burn = slow_share / ALLOWED
print(f"{(d > LIMIT_MS).sum()} of {len(d)} over {LIMIT_MS} ms = {slow_share:.1%}; "
      f"burn rate {burn:.1f}; a 30-day budget lasts {30 / burn:.0f} days")

point = reader.get_metrics_data().resource_metrics[0].scope_metrics[0].metrics[0].data.data_points[0]
print("bucket upper bounds:", [int(b) for b in point.explicit_bounds])
print("bucket counts      :", list(point.bucket_counts))
cum = np.cumsum(point.bucket_counts)
i = int(np.searchsorted(cum, 0.99 * point.count))         # the bucket that holds the 990th request
lo, hi = point.explicit_bounds[i - 1], point.explicit_bounds[i]
inside = (0.99 * point.count - cum[i - 1]) / point.bucket_counts[i]
print(f"p99 from buckets: {lo:.0f} + {inside:.3f} x {hi - lo:.0f} = {lo + inside * (hi - lo):.1f} ms")

slow_bucket = [e for e in point.exemplars if e.value > LIMIT_MS][-1]
print(f"exemplar in the slow buckets: {slow_bucket.value:.1f} ms, trace {slow_bucket.trace_id:032x}")

fine = InMemoryMetricReader()                             # the same durations, boundaries chosen around the SLO
m2 = MP(metric_readers=[fine], views=[View(instrument_name="hold.fine",
        aggregation=ExplicitBucketHistogramAggregation([50, 100, 200, 300, 500, 1000, 2000]))]).get_meter("b")
h2 = m2.create_histogram("hold.fine", unit="ms")
for x in durations: h2.record(x)
p2 = fine.get_metrics_data().resource_metrics[0].scope_metrics[0].metrics[0].data.data_points[0]
print("with a boundary at 300:", dict(zip([int(b) for b in p2.explicit_bounds] + ["inf"], p2.bucket_counts)))
```

Output:

```text
mean 71.8  p50 53.4  p90 76.4  p99 1034.6  max 1246.9 ms
15 of 1000 over 300 ms = 1.5%; burn rate 1.5; a 30-day budget lasts 20 days
bucket upper bounds: [0, 5, 10, 25, 50, 75, 100, 250, 500, 750, 1000, 2500, 5000, 7500, 10000]
bucket counts      : [0, 0, 0, 0, 383, 505, 86, 11, 0, 0, 4, 11, 0, 0, 0, 0]
p99 from buckets: 1000 + 0.091 x 1500 = 1136.4 ms
exemplar in the slow buckets: 1227.7 ms, trace 4b0d51bcb468b1dcbdb6bf5bc370744b
with a boundary at 300: {50: 383, 100: 591, 200: 11, 300: 0, 500: 0, 1000: 4, 2000: 11, 'inf': 0}
```

1. **Metric view.** Mean 71.8 ms, p50 53.4, p90 76.4, p99 1,034.6, max 1,246.9. The mean and median look fine and the p99 does not.
2. **SLO check.** The SLO is 99% of holds under 300 ms. 15 of 1,000 exceeded it: 1.5%, against 1.0% allowed. The burn rate is $1.5\% / 1\% = 1.5$, so a 30-day budget lasts $30 / 1.5 = 20$ days. A page needs 14.4 over an hour or 6 over six hours, so this is a ticket. A slow share of 15% would give a burn rate of 15 and page.
3. **Histogram.** 985 observations are at or below 250 ms; 4 fall in 750 to 1,000 and 11 in 1,000 to 2,500. The 990th request is the first one inside the last bucket, so the estimate is $1000 + \tfrac{1}{11} \times 1500 = 1{,}136.4$ ms, 101.8 ms above the true 1,034.6. Both are far above 300, so the alert is right. Here nothing fell between 250 and 500, so the count over 300 is exact; with requests in that bucket it would not be. The same durations in buckets with a boundary at 300 give the count directly.
4. **Exemplar.** The slow bucket carries the trace ID of one request, 1,227.7 ms long. That removes the guess about which trace to open.

```python
# continues
from collections import defaultdict

by_trace = defaultdict(list)
for s in spans:
    by_trace[s.context.trace_id].append(s)
ms = lambda s: (s.end_time - s.start_time) / 1e6
root_of = lambda t: next(s for s in t if s.parent is None)

def show(trace_spans):                                    # print the span tree, children indented
    kids = defaultdict(list)
    for s in trace_spans:
        kids[s.parent.span_id if s.parent else None].append(s)
    def walk(s, depth):
        print(f"{'  ' * depth}{s.name:<22}{s.kind.name:<9}{ms(s):8.1f} ms")
        for c in sorted(kids[s.context.span_id], key=lambda c: c.start_time):
            walk(c, depth + 1)
    walk(kids[None][0], 0)

print("the exemplar's trace:")
show(by_trace[slow_bucket.trace_id])

slow = [t for t in by_trace.values() if ms(root_of(t)) > LIMIT_MS]
fast = [t for t in by_trace.values() if ms(root_of(t)) <= LIMIT_MS]
span_ms = lambda traces, name: np.mean([ms(s) for t in traces for s in t if s.name == name])
for name in ("validate", "UPDATE seats"):
    print(f"{name:<13} slow {span_ms(slow, name):7.1f} ms   fast {span_ms(fast, name):6.1f} ms")
leaf = lambda t: max((s for s in t if s.name in ("validate", "UPDATE seats")), key=ms).name
print(len(slow), "slow traces;", sum(leaf(t) == "UPDATE seats" for t in slow), "have UPDATE seats as the longest leaf")

wanted = f"{slow_bucket.trace_id:032x}"
print("log line for that trace:", next(l for l in log_lines if wanted in l))
```

Output:

```text
the exemplar's trace:
POST /holds           SERVER     1227.7 ms
  POST hold-service     CLIENT     1223.3 ms
    hold_seat             SERVER     1217.7 ms
      validate              INTERNAL      3.5 ms
      UPDATE seats          CLIENT     1211.9 ms
validate      slow     4.0 ms   fast    4.0 ms
UPDATE seats  slow  1100.4 ms   fast   40.0 ms
15 slow traces; 15 have UPDATE seats as the longest leaf
log line for that trace: {"level": "INFO", "msg": "waited 1181 ms for row lock on seat 6", "trace_id": "4b0d51bcb468b1dcbdb6bf5bc370744b", "span_id": "da5a55fdf13838a8"}
```

5. **Trace.** In that trace, the gateway span is 1,227.7 ms, the hold service 1,217.7, `validate` 3.5, and `UPDATE seats` 1,211.9. Nearly all the time is in one span.
6. **Slow against fast.** Over the 15 slow traces and 985 fast ones, `UPDATE seats` averages 1,100.4 ms against 40.0, and `validate` 4.0 against 4.0. In all 15 slow traces `UPDATE seats` was the longest of the innermost spans. Only the database span changed.
7. **Log.** The record on that trace ID says the request waited 1,181 ms for a row lock on seat 6. The cause is a hot seat, as Lecture 3 predicted.
8. **Sampling.** With a 1% head sample, the chance of keeping at least one of the 15 slow traces is 14.0%. A tail sampler would have kept all 15.

Three signals answered three questions: how many, where, and why.

## Limits and open questions

**The demo is synthetic.** The latencies came from a made-up distribution, the lock waits were injected, and the timestamps were set by the script. The slow requests have one clean cause in one span. Real incidents often spread time across many spans, or put it outside any span: a queue before the first instrumented hop, a wait for a thread, a garbage collection. A parent span longer than the sum of its children has unexplained time, and the trace cannot say if it was CPU, GC or waiting; that follows from what a span records and is my reading, not a claim from the sources. Continuous profiling is one answer. OpenTelemetry's profiles signal can attach a span link to a profile sample, which would tie a CPU profile to the slow span, but its status is Alpha as of 25 November 2026 [OTelProfiles]. I have not run it. The SRE chapter is wary of the opposite move as well: it advises against blending monitoring with other inspection such as profiling and log analysis, which makes "overly complex and fragile systems" [SREMonitor]. Keep the profile one link away, not inside the alerting path.

**Clocks.** Spans from different hosts use different clocks, and the OpenTelemetry API warns that "an event's timestamp might be before the start or after the end of the span" [OTel]. When a child appears to start before its parent, suspect skew before the code.

**Sampling is a bias you chose.** A random sample is unbiased and useless for rare events. Keeping all errors and slow requests biases the sample toward what you will look at. Whatever you pick, write the rate on the dashboard: sampled traces understate rare things. That tail sampling is the best answer is not established by these sources; they describe the mechanism and its cost. My simulation of it is my own model with assumed rates, and its collector figures are not measurements of the real processor.

**Is "three signals" the right model?** The vendor framing of three pillars is one view. The SRE chapter's is different: simple rules, few signals, and tools for analysis afterward. Google "has trended toward simpler and faster monitoring systems, with better tools for post hoc analysis", avoids systems that "try to learn thresholds or automatically detect causality", and has had "only limited success with complex dependency hierarchies" [SREMonitor]. That is one organization's experience, and tools have changed since the chapter was written. The chapter also says that some of its own ideas are "still aspirational". Treat the incident ladder as a working method to test against your own outages and revise after each one.

**Postmortem statistics are Google's.** The trigger table covers one company over 2010 to 2017 [WorkbookTriggers]. Your own postmortems are the data that should decide what you check first.

**Not covered here:** how to price each signal, which depends on the vendor; change data capture and search, which belong to Lecture 9; and shipping logs through a log-based pipeline, which this course does not cover.

## In practice

**The first ten minutes of a page.** Open the incident and say so in a channel. Name a commander. Ask what changed in the last hour: deploys, flags, configuration, schema, traffic source, a dependency's announcement. If something did and rolling back is safe, roll back before you diagnose, and watch the same SLO metric to see whether it worked. Post a status update at an interval you choose and keep it. Write down the timeline as you go. Only then climb the ladder.

**Instrumentation in code review.**
- Every outgoing call is a CLIENT span; every queue publish carries context in the message, and the consumer links or joins it.
- Every log line is structured and includes `trace_id`; a failed request sets the span status to Error.
- No unbounded label: no user, order or session IDs on metrics.
- Histogram boundaries sit around each SLO threshold.
- Nothing personal or secret goes into baggage, headers or attributes.

**Dashboards and alerts.** One RED row per service, one USE row per resource on its path, saturation as a queue length or a pool in use. Page on the burn rate, with the budget spent before the page written beside it. Alert when `otel.metric.overflow` appears. Every alert has an owner and an action; an alert that nobody acts on is deleted or fixed. Put the sampling rate on every dashboard built from traces.

**Tail sampling.** Size `num_traces` for the peak trace rate times `decision_wait`, alert on traces dropped too early, route by trace ID in a layer in front of the collectors, and keep errors and slow traces plus a small random share to see normal.

**Postmortem template.** Summary and impact in numbers; timeline; trigger and root cause; what went well and what went badly; where we got lucky; action items, each with one owner, a priority, a tracking number and a verifiable end state, and at least one that prevents recurrence. Publish it within a week.

## Explain it back

<details><summary>Prompt: A colleague says "just page on high CPU, it's the cause of everything". Explain what should page, and why.</summary>

A good explanation covers:
- The difference between a symptom (what users feel: errors, slow requests) and a cause (CPU, a full queue), and that the answer depends on who is asking.
- That a page must be urgent, actionable and user-visible, and CPU at 90% may be harmless.
- That the SLO burn rate gives a rule for paging, and a ticket for slow burns.
- That causes belong on dashboards and in traces, used after the page; the Bigtable noisy-alert story.
- The detection-time trade-off: the 1-hour page spends about 2% of the monthly budget whatever the severity.
</details>

<details><summary>Prompt: You are paged at 14:05 because p99 doubled. Walk a new teammate through the first hour.</summary>

A good explanation covers:
- Assess impact and declare an incident; name a commander and a channel.
- Ask what changed in the last hour, with the 68% figure from Google's postmortems as the reason, and undo it if safe, before diagnosing.
- Mitigation does not need the full cause; a generic mitigation is a blunt instrument.
- If nothing changed, the ladder: metrics by route and status, a slow trace or exemplar, the span that holds the time, the log by trace ID.
- Verify in the same metric, then write the postmortem with owned, checkable action items.
</details>

<details><summary>Prompt: Explain how one request stays one trace across a gateway, a service, and a queue.</summary>

A good explanation covers:
- The `traceparent` header: version, trace ID, parent span ID, flags; each hop must at least forward it.
- What a dropped header does (100 requests became 200 traces) and what a receiver does with the parent ID.
- That a queue needs the context written into the message attributes.
- Parent-child for a single message, links for a batch, and why a span has only one parent.
- Baggage rides everywhere, so keep personal data out of it.
</details>

<details><summary>Prompt: Argue for tail sampling to a team that uses a 1% head sample, then say what it will cost them.</summary>

A good explanation covers:
- The miss probability $(1-r)^k$: 15 slow requests at 1% are missed 86% of the time.
- That the sampler runs at span start and does not know the duration or the outcome.
- The mechanism: group by trace ID, wait, apply policies, keep errors and slow traces plus a small random share.
- The costs: every span shipped and buffered, memory of rate times wait, a routing layer so one collector sees a whole trace, dropped-too-early when the buffer is too small, and decisions on partial data for long traces.
- Writing the sampling rate on the dashboard.
</details>

## Interview questions

<details><summary>Metrics, logs and traces: what does each answer, and what does each cost?</summary>

**Model answer.** Metrics are cheap numbers aggregated over time. They say how many and how slow, they are what you alert on, and they cost per series, so labels must be bounded. Traces follow one request across services and say where its time went; they cost per span, so you sample them. Logs are timestamped records that say what happened and why; they cost per byte, and become useful for incidents when they carry the trace ID. They work as a chain: metric tells you to look, trace tells you where, log tells you why. Add that the SRE view favors few signals and simple rules, so a signal nobody uses should be removed.

**Common weak answer.** "Metrics are numbers, logs are text, traces are for microservices." It lists formats and gives no question, no cost and no link between them.

**Follow-up.** *Why can you not store every request in a metric?* Each distinct label combination is a separate series: 300 with 20 routes, 5 statuses and 3 regions, and 30 million with 100,000 user IDs. OpenTelemetry's default limit is 2,000 series per metric and then data goes to an overflow series, so detail is lost silently. Put identifiers in traces and logs.
</details>

<details><summary>p99 latency doubled at 14:05. Walk me through it.</summary>

**Model answer.** First confirm user impact and declare an incident, so that one person commands, roles are clear and status updates go out; the Workbook's rule is to declare early and often. Then ask what changed around 14:05: a deploy, flag, config change or dependency. Google's postmortems attribute 68% of outage triggers to binary and configuration pushes, so this is the most likely cause, and rolling back is a generic mitigation that does not need the cause understood. Check the SLO metric afterward to see if it recovered. If nothing changed, climb the ladder: break the symptom down by route, region and status; check golden signals and USE for each resource; open a slow trace or follow an exemplar to the span that holds the time; search logs by that trace ID. Fix, verify in the same metric, then write the postmortem.

**Common weak answer.** "Check the logs and find the error." It skips impact, skips the change question, has no method to choose which log lines, and fixes forward while users hurt.

**Follow-up.** *The trace shows time spread over many spans and a gap before the first span. Now what?* Time before the first instrumented hop, for example a queue at the load balancer, is not in any span, and a gap between parent and children is unexplained time. Look at saturation (USE) for the resources involved, at queue depth and thread pools, and at client-side or load-balancer measurements; a profile can show CPU or GC inside a gap.
</details>

<details><summary>What would you page on for the hold service, and how fast will the page fire?</summary>

**Model answer.** Page on the symptom: a burn rate on the SLO "99% of holds under 300 ms" and on the availability SLO, using multiwindow, multi-burn-rate rules: 14.4 over 1 hour with a 5-minute window, 6 over 6 hours with a 30-minute window, and a ticket at 1 over 3 days. Causes such as CPU, queue depth and pool use go on dashboards. The page is not instant: the 1-hour tier fires after about 58 minutes at a 15% slow share and after 9 minutes in a total outage, and either way spends about 2% of the monthly budget first. So write the budget spent before a page beside the alert and choose the tier you accept.

**Common weak answer.** "Alert when p99 is above 300 ms for 5 minutes, and when CPU is above 80%." One threshold flaps, ignores the budget, and the CPU alert pages on a cause nobody can act on.

**Follow-up.** *Why pair a long window with a short one?* The long window sets how fast the alert fires; the short one, a twelfth of its length, makes the alert stop soon after the problem ends, so you are not paged for something already over.
</details>

<details><summary>Head or tail sampling? What does each miss?</summary>

**Model answer.** Head sampling decides when the trace starts, in the SDK: cheap, but random with respect to outcome. At 1% and 15 slow requests you keep at least one with probability $1 - 0.99^{15} = 14\%$, and you need 299 events for 95%. It misses rare things. Tail sampling decides after the trace completes, in a collector that groups spans by trace ID, waits `decision_wait`, and applies policies, so it can keep every error and slow request. The costs: all spans are shipped and buffered, memory scales with rate times wait (27,000 traces at 900 requests per second and 30 seconds), a routing layer is required so one collector sees a whole trace, and an undersized buffer drops traces before deciding. Either way, record the rate so dashboards from sampled data are read correctly.

**Common weak answer.** "Tail sampling is better because it is smarter." It names no mechanism and no cost, and tail sampling is not free or universally better.

**Follow-up.** *Why can't the SDK sampler keep slow traces?* The decision is made when a span is created, with the trace ID, name, kind, attributes and links; the duration does not exist yet.
</details>

<details><summary>Counter, gauge, histogram: which for what? Why a rate, and why is a user ID label a problem?</summary>

**Model answer.** A counter only increases (requests, errors); a gauge goes up and down (queue depth, in flight); a histogram counts observations per bucket (latency), and can be summed across servers, which precomputed quantiles cannot. A raw counter is meaningless and resets on restart, so you graph its rate, taking the rate before summing so resets are detected. For latency set bucket boundaries near the SLO threshold. A user ID label makes every user a separate time series: 100,000 users multiply the series count 100,000 times. Cost explodes, and OpenTelemetry's default cap of 2,000 sends the excess to one overflow series, hiding detail.

**Common weak answer.** "Use a gauge for everything and compute averages." Averages of gauges hide bursts, and averaging percentiles is wrong.

**Follow-up.** *How do you know the label limit has been hit?* Alert on the `otel.metric.overflow` attribute appearing.
</details>

<details><summary>You are instrumenting a new payment flow that goes through a queue. What do you do?</summary>

**Model answer.** Make the payment API call a SERVER span and each outgoing call a CLIENT span. Publishing to the queue is a PRODUCER span; inject the trace context into the message attributes. The consumer extracts it. For one message per process span, it may join the producer's trace as a child; for batches it starts its own trace and links to each producer context, since a span has one parent. The messaging conventions recommend links as the default and are at status Development. Put the trace ID in every log line, set status to Error on failures, keep errors and slow traces under tail sampling, and put no personal data in baggage or attributes. A test: run requests with the header dropped on purpose and count traces.

**Common weak answer.** "Add a request ID and log it on both sides." That works for one flow but gives no span timing, no standard propagation, and breaks for batches.

**Follow-up.** *How do you test that propagation works?* Send a known number of requests and count traces: forwarded, 100 requests made 100 traces; with one hop dropping the header they made 200.
</details>

<details><summary>What makes a postmortem useful and blameless?</summary>

**Model answer.** It records impact in numbers, a timeline, the trigger and the root cause, and focuses on what in the system allowed the failure and not on who made a mistake. Action items each have one owner, a priority, a tracking number and a verifiable end state, and include preventive items, because changing automation is more reliable than changing human behavior. It is published within about a week, shared widely, and its action items are tracked to closure.

**Common weak answer.** "Find who caused it and make sure they are trained." It teaches people to hide facts, and "retrain" is an action item that cannot be verified.

**Follow-up.** *Rewrite "improve monitoring" as an action item.* "Add an alert that fires when the share of slow holds exceeds the burn-rate threshold on both windows, owned by the hold-service team, due next sprint, with a test that injects slow responses." It names an owner, a measurable end state, and a way to check it.
</details>

## Check yourself

<details><summary>Why should the SLO, not a cause such as CPU load, page a person?</summary>The SLO measures what users feel, so a page on it is urgent and actionable by definition. A cause such as high CPU may be harmless and produce pages with no action. Causes belong on dashboards and in traces, used for diagnosis after the page.</details>

<details><summary>Mean latency is 71.8 ms and p99 is 1,034.6 ms. Which number matters for a 99% latency SLO?</summary>The p99. If 1.5% of requests exceed the 300 ms limit, the objective's 1% is broken even though the mean is low. The mean hides a tail of slow requests behind many fast ones.</details>

<details><summary>What happens to a trace if one service does not forward the traceparent header?</summary>The next service starts a new trace with a new trace ID. The journey splits into two traces that nothing links; in the test, 100 requests became 200 traces. Every hop must extract the header and pass it on.</details>

<details><summary>A counter reads 2,200, then 150 after a restart. What does a rate function do?</summary>It treats the drop as a reset and counts the new value from zero, so the traffic is not negative. It cannot recover what happened between the last scrape before the restart and the restart.</details>

<details><summary>A page fires right after a deploy. What do you do before you start diagnosing?</summary>Open an incident, then roll back the change if it is safe. Mitigating first stops user impact, and it does not require knowing the cause. Diagnose afterward, with the metrics, traces and logs.</details>

## References
