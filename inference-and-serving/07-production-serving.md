---
format: 2
course: inference-and-serving
order: 7
slug: production-serving
title: Production serving
promise: Define latency, goodput and cost objectives for a single-node model service, find the capacity that meets them, plan the fleet and its cost per token, and read the signals that tell you which limit you have hit.
visibility: public
video: false
minutes: 58
objectives:
  - Write latency objectives for time to first token and inter-token latency as percentile targets, and explain why means mislead.
  - Find the arrival rate a server can carry within its objectives (its goodput), and explain why it is below the saturation rate and why bursty arrivals lower it.
  - Compute an error budget and burn rate, and write a multiwindow burn-rate alert from histogram buckets.
  - Fill in a capacity and cost worksheet from input and output tokens, prefix-cache hits and utilization.
  - Map a symptom, such as rising first-token latency, rising preemptions or a slow decode step, to the metric to read first and the limit that is likely binding, and order the levers to pull in an overload or a rollout.
prerequisites: [prefill-and-decode, kv-cache-and-gqa, batching-and-scheduling, quantization, speculative-decoding]
sources:
  - { id: vLLM, title: "vLLM documentation (stable)", url: "https://docs.vllm.ai/en/stable/", used_for: "docs read 25 Nov 2026 (v0.34.0 was shown on 23 Nov): Production Metrics page (metric names, types, MFU counters behind --enable-mfu-metrics), design/metrics (TPOT definition, bucket remark), Optimization and Tuning page (preemption, chunked prefill, startup and compile cache), benchmark CLI page (request rate, burstiness, max concurrency)" }
  - { id: TensorRT, title: "NVIDIA TensorRT LLM documentation", url: "https://nvidia.github.io/TensorRT-LLM/", used_for: "docs read 23 Nov 2026 (1.4.0rc4): Paged Attention, IFB, and Request Scheduling page (token budget advice against time-to-first-token and time-per-output-token targets); Disaggregated Serving page (motivation); index (Prometheus metrics example)" }
  - { id: SRESLO, title: "Google SRE book, Chapter 4: Service Level Objectives", url: "https://sre.google/sre-book/service-level-objectives/", used_for: "definitions of SLI, SLO, SLA; percentiles instead of averages; error budgets; choosing targets; safety margin; client-side collection" }
  - { id: SREWorkbook, title: "Google SRE workbook, Chapter 5: Alerting on SLOs", url: "https://sre.google/workbook/alerting-on-slos/", used_for: "burn rate; multiwindow, multi-burn-rate alerts; Table 5-6 (2 percent in 1 hour = 14.4, 5 percent in 6 hours = 6, 10 percent in 3 days = 1); short window one twelfth of the long one" }
  - { id: OTel, title: "OpenTelemetry Metrics Data Model", url: "https://opentelemetry.io/docs/specs/otel/metrics/data-model/", used_for: "histogram data point (count, sum, buckets, inclusive upper bounds), exponential histogram, Prometheus translation" }
  - { id: Prometheus, title: "Prometheus documentation: query functions (latest, read 25 Nov 2026)", url: "https://prometheus.io/docs/prometheus/latest/querying/functions/", used_for: "histogram_quantile and the le label of classic histograms" }
  - { id: DistServe, title: "DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving (arXiv 2401.09670 v3, 6 Jun 2024, OSDI 2024)", url: "https://arxiv.org/abs/2401.09670", used_for: "definition of per-GPU goodput; TTFT and TPOT as the two latency measures" }
  - { id: OpenClosed, title: "Open Versus Closed: A Cautionary Tale (Schroeder, Wierman and Harchol-Balter, NSDI 2006)", url: "https://www.usenix.org/legacy/event/nsdi06/tech/full_papers/schroeder/schroeder.pdf", used_for: "closed and open workload generators; mean response time under open arrivals can exceed that under closed ones by an order of magnitude or more at the same load" }
  - { id: Databricks, title: "LLM Inference Performance Engineering: Best Practices (Databricks, 12 Oct 2023)", url: "https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices", used_for: "definition of model bandwidth utilization (MBU) and its example; TTFT and TPOT" }
  - { id: NVML, title: "NVML API Reference Guide: nvmlUtilization_t (read 25 Nov 2026)", url: "https://docs.nvidia.com/deploy/nvml-api/api/structnvmlUtilization__t.html", used_for: "what the 'GPU utilization' number measures" }
  - { id: Miller, title: "Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations (Miller, arXiv 2411.00640, Nov 2024)", url: "https://arxiv.org/abs/2411.00640", used_for: "standard errors, paired differences and the sample-size formula for a quality gate" }
  - { id: PyTorchProfiler, title: "PyTorch documentation: torch.profiler (2.15, read 25 Nov 2026)", url: "https://docs.pytorch.org/docs/2.15/profiler.html", used_for: "profile, ProfilerActivity, key_averages" }
  - { id: AWQ, title: "AWQ: Activation-aware Weight Quantization for On-Device LLM Compression and Acceleration (arXiv 2306.00978 v6)", url: "https://arxiv.org/abs/2306.00978v6", used_for: "the remark that small kernels take about as long as a launch, so fusion gives direct speedups" }
  - { id: PagedAttention, title: "Efficient Memory Management for Large Language Model Serving with PagedAttention", url: "https://arxiv.org/abs/2309.06180", used_for: "section 4.5 (preemption); background for the memory-limited regime" }
  - { id: AnthropicPricing, title: "Anthropic: Pricing (Claude API documentation, read 25 November 2026)", url: "https://platform.claude.com/docs/en/about-claude/pricing", used_for: "dated per-token prices of Claude Sonnet 5.5 and Claude Haiku 5.5 (prompts up to 100,000 tokens), as examples for the self-host break-even" }
  - { id: Sarathi, title: "SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked Prefills", url: "https://arxiv.org/abs/2308.16369", used_for: "abstract (prefill saturates compute; chunked prefill), as background for the interference signals" }
checked: 2026-11-25
---
## In brief

Running a restaurant on a Friday night is not the same as cooking a good dinner. A good dinner is about one plate. A restaurant is about every plate, for every table, all evening.

So the owner watches different things. How long until the first dish reaches the table? How long between courses? Are tables waiting at the door? Is the kitchen running out of counter space? How much does each plate cost to make? And the question that matters most: on a bad night, how long do the unluckiest tables wait? Averages hide that. A restaurant whose average wait is ten minutes may still keep one table in ten waiting for forty.

A model service has the same concerns. It is judged on how quickly the first word appears, how steadily the rest arrives, how many people it can serve at once, and what each answer costs. A good owner sets a promise in advance, such as "99 of 100 guests see their first word within one second." That promise is measured, and the number of broken promises you can afford in a month is called a budget. The owner also learns where the kitchen breaks: at some rate of arriving guests the wait stops growing slowly and starts to explode, and a wise owner plans to stay a safe distance below it, further below if guests arrive in clumps.

Where the analogy breaks: in a restaurant, guests are independent. In a model server they share a GPU and a memory, so one long order can slow every other table, and the memory for each table grows as its conversation grows. Also, a guest can see their plate arrive. The quality of a model's answer is much harder to measure, and it can silently get worse after a change that keeps every speed number the same.

## 1. What to measure

Lectures 1 to 6 gave every limit a name. A production dashboard needs a signal for each. The vLLM engine exposes these as Prometheus metrics, served from a `/metrics` endpoint [vLLM]. This is the course's one metric table; the earlier lectures show only the metrics their section uses.

| Question | vLLM metric (selection) |
|---|---|
| How long until the first token? | `time_to_first_token_seconds` (histogram) |
| How steady is streaming? | `inter_token_latency_seconds` (histogram); `request_time_per_output_token_seconds` (per request) |
| Where does a request spend time? | `request_queue_time_seconds`, `request_prefill_time_seconds`, `request_decode_time_seconds` |
| Is work waiting? | `num_requests_waiting`, `num_requests_running` |
| Is memory the limit? | `kv_cache_usage_perc`, `num_preemptions` |
| How much work is flowing? | `prompt_tokens`, `generation_tokens` (counters), `iteration_tokens_total` |
| Is the prefix cache working? | `prefix_cache_hits`, `prefix_cache_queries`, `prompt_tokens_cached` |
| Is the server refusing work? | `admission_rejections` |
| Is the hardware busy with useful work? | `estimated_flops_per_gpu_total`, `estimated_read_bytes_per_gpu_total` (with `--enable-mfu-metrics`) |
| Did speculation pay? | `spec_decode_num_accepted_tokens_per_pos` |
| Is anything numerically wrong? | `corrupted_requests` (requests with NaNs in logits) |

In the exported data each name has the prefix `vllm:`, for example `vllm:time_to_first_token_seconds`, and a histogram appears as `_bucket`, `_sum` and `_count` series. TensorRT LLM's documentation index lists a Prometheus metrics example [TensorRT]. Names differ by engine. The questions do not.

![[diagram: 07-request-timeline | One request, from arrival to its last token, with the vLLM histogram that measures each part.]]

Definitions differ too. vLLM's per-request time per output token is the end-to-end latency minus the time to first token, divided by the number of output tokens minus one [vLLM]. The inter-token histogram records every gap. As Lecture 1 noted, the two diverge under stalls: a request with one long pause has an ordinary average and a bad gap. The metric set also grows between versions; pin the engine version in your dashboards, and read the definition before building an alert on it.

Quality does not appear in this table, because no engine counter measures it. It needs separate checks that run on sample outputs (section 11).

## 2. Objectives, not averages

The Google SRE book defines the vocabulary. A **service level indicator** (SLI) is a carefully defined quantitative measure of some aspect of the service, such as request latency. A **service level objective** (SLO) is a target value or range for an SLI. A **service level agreement** (SLA) is a contract with consequences if the objectives are missed [SRESLO].

Its central advice for latency is to use distributions, not averages. Its example: a typical request is served in about 50 ms but 5 percent are 20 times slower, and an average would show no change while the tail shifts. It writes objectives like "99% of Get RPC calls will complete in less than 100 ms", and allows separate objectives for different classes of client, such as a bulk pipeline and an interactive client [SRESLO]. For a model service that gives two latency objectives, one per phase:

- 99 percent of requests see the first token within 1 second.
- 99 percent of gaps between tokens are under 50 ms.

No source I opened sets objectives for LLM services. These targets are chosen for the worked numbers; they are not standards. What users care about depends on the product: a chat interface cares about the first token and a steady stream, a batch classification job about throughput, a coding assistant about the time to a complete suggestion. The SRE book says to start from what users care about, to have as few SLOs as possible, to avoid absolutes, and not to pick a target because it matches current performance [SRESLO]. DistServe uses the same two measures, time to first token and time per output token, and notes that applications weight them differently: a chatbot prioritizes the first token, while TPOT matters only until it is faster than a human reads [DistServe].

Measure at the user where you can. The SRE book notes that some indicators should be collected on the client, because behavior at the client can show problems that server metrics miss [SRESLO]. For a streamed response the server's time to first token starts when the server receives the request, and the user's starts when they press the button; network, load balancers and retries sit between them. Add a client-side measurement, at least on a sample.

## 3. Capacity is not saturation

A GPU saturates when its arithmetic is fully used. In Lecture 3's cost model each token of a prompt or an output costs 0.0533 ms of arithmetic on the 8B model. A request with 1,000 prompt tokens and about 200 output tokens costs $1200 \times 0.0533 = 64$ ms, so one GPU saturates near $1/0.064 = 15.6$ requests per second. Queueing makes the usable rate lower: as arrival approaches saturation the wait grows without bound, as Lecture 1's queueing formula showed.

The simulator below is Lecture 3's scheduler with three changes: every prompt has 1,000 tokens, the pass time includes the cache read of Lecture 2, and the sequence cap is 256. It is printed in full, with options used later in this lecture. It models one GPU, Poisson arrivals, exponential outputs with mean 200 and a token budget of 512 per pass, runs 120 simulated seconds, and uses a fixed seed. Run this lecture's code blocks in one session, in order.

```python
import random, statistics as st

MS_TOK, READ_MS, KV_BYTES, BW = 16e9 / 300e12 * 1e3, 8.0, 131072, 2e12      # ms of arithmetic per token; weight-read ms; cache bytes per token; bytes/s

def workload(rate, horizon, seed, prompt=1000, burstiness=1.0, max_out=None):
    """Open loop: arrivals at `rate` per second whatever the server does. Gaps are gamma distributed with shape `burstiness`
    (1.0 is a Poisson process, below 1 is bursty, as in vLLM's benchmark option of that name). Outputs: exponential, mean 200 tokens."""
    rng, t, out = random.Random(seed), 0.0, []
    while True:
        t += rng.gammavariate(burstiness, 1 / (rate * burstiness))
        if t > horizon: return out
        out.append(dict(arr=t * 1000, prompt=prompt, gen=min(max(1, int(rng.expovariate(1 / 200))), max_out or 10**9), pre=0, made=0, times=[]))

def simulate(rate, budget=512, max_seqs=256, horizon=120, seed=1, prompt=1000, burstiness=1.0, max_out=None, max_wait=None):
    """One GPU, lecture 03's scheduler (decodes first, then partial prefills, then new requests, first come first served),
    with the cache reads of lecture 02 added to every pass."""
    waiting, running, now, done, shed = workload(rate, horizon, seed, prompt, burstiness, max_out), [], 0.0, [], 0
    offered = len(waiting)
    while waiting or running:
        if not running and waiting[0]["arr"] > now: now = waiting[0]["arr"]
        ready = [r for r in waiting if r["arr"] <= now]
        if max_wait:                                                   # load shedding: drop requests that have waited too long
            for r in [r for r in ready if now - r["arr"] > max_wait]: waiting.remove(r); ready.remove(r); shed += 1
            if not running and not waiting: break
        tokens, work = 0, []
        for r in running:                                              # 1. decodes first: one token each
            if r["pre"] == r["prompt"]: work.append((r, 1)); tokens += 1
        for r in running:                                              # 2. continue unfinished prefills
            n = min(r["prompt"] - r["pre"], budget - tokens)
            if r["pre"] < r["prompt"] and n > 0: work.append((r, n)); tokens += n
        while len(running) < max_seqs and ready:                       # 3. admit new requests
            r = ready[0]; n = min(r["prompt"], budget - tokens)
            if n <= 0: break
            ready.pop(0); waiting.remove(r); running.append(r); work.append((r, n)); tokens += n
        kv = sum(r["pre"] + r["made"] for r in running) * KV_BYTES     # cached tokens read this pass
        now += max((16e9 + kv) / BW * 1e3, tokens * MS_TOK)            # pass time in ms: memory against arithmetic
        for r, n in work:
            if r["pre"] < r["prompt"]:
                r["pre"] += n
                if r["pre"] == r["prompt"]: r["made"] += 1; r["times"].append(now)      # first token
            else: r["made"] += 1; r["times"].append(now)
        for r in [r for r in running if r["made"] >= r["gen"]]:
            running.remove(r); done.append(r)
    pct = lambda xs, p: sorted(xs)[int(p * (len(xs) - 1))]
    ttft = [r["times"][0] - r["arr"] for r in done]
    gaps = [b - a for r in done for a, b in zip(r["times"], r["times"][1:])]
    return dict(offered=offered, shed=shed, ttft=ttft, n=len(done), p50=round(pct(ttft, .5)), p99=round(pct(ttft, .99)), gap99=round(pct(gaps, .99), 1),
                within1s=round(sum(t <= 1000 for t in ttft) / len(ttft), 4), good=sum(t <= 1000 for t in ttft), gaps_ok=round(sum(g <= 50 for g in gaps) / len(gaps), 4))

print("rate  p50 TTFT  p99 TTFT  p99 gap  within 1 s")
for rate in (8, 12, 14, 14.5, 15, 16):
    m = simulate(rate); print(f"{rate:4} {m['p50']:8} {m['p99']:9} {m['gap99']:8} {m['within1s']:10.2%}")
```

```
rate  p50 TTFT  p99 TTFT  p99 gap  within 1 s
   8       87       230     27.3    100.00%
  12      116       411     27.3    100.00%
  14      179       781     27.3    100.00%
14.5      215       883     27.3     99.88%
  15      300      1149     27.3     97.09%
  16     1332      3128     27.3     38.95%
```

![[diagram: 07-capacity-curve | The 99th percentile of time to first token stays under a second until about 14.5 requests per second in one simulated run, then explodes as arrivals approach the arithmetic limit of 15.6.]]

In the run shown, the objective holds at 14.5 requests per second and fails at 15. Two-minute runs vary with the random arrivals: over eight random seeds, the objective held at 14.5 in six runs, at 14 in seven, and at 15 in none, and the p99 at 14.5 ranged from 814 to 1,868 ms. So capacity within the objective is about 14 requests per second, 90 percent of saturation. The curve is nearly flat, then vertical. The gap objective holds everywhere, because the token budget caps every pass at $512 \times 0.0533 = 27.3$ ms; that flat 27.3 is a property of this model. In real engines the pass time also grows with the cached context (Lecture 3). The TensorRT LLM documentation gives the same advice for the budget as this lecture gives for load: choose one high enough for good GPU use and low enough to meet targets for time to first token and time per output token [TensorRT].

**Headroom is a rule about the method, not the number.** The 90 percent comes from this model with Poisson arrivals and fixed 1,000-token prompts. Real traffic has burstier arrivals and wider length mixes, which push the knee lower. The block below keeps the mean rate and changes only the burstiness of the arrivals (gamma-distributed gaps; vLLM's benchmark tool has a `--burstiness` option with the same meaning: 1.0 is Poisson, lower values are bursty [vLLM]):

```python
print("p99 TTFT (ms), median over seeds 1 to 5, same mean rate, different arrival burstiness (gamma shape; 1.0 = Poisson)")
print(f"{'rate':>5} {'burst 3.0':>10} {'burst 1.0':>10} {'burst 0.3':>10} {'burst 0.1':>10}")
for rate in (10, 12, 14):
    row = [st.median(simulate(rate, burstiness=b, seed=s)["p99"] for s in range(1, 6)) for b in (3.0, 1.0, 0.3, 0.1)]
    print(f"{rate:5} " + " ".join(f"{v:10.0f}" for v in row))
```

```
p99 TTFT (ms), median over seeds 1 to 5, same mean rate, different arrival burstiness (gamma shape; 1.0 = Poisson)
 rate  burst 3.0  burst 1.0  burst 0.3  burst 0.1
   10        145        291        758       1928
   12        189        407       1048       2792
   14        316        744       1815       4342
```

![[diagram: 07-burstiness | The p99 of time to first token against mean arrival rate for four arrival patterns in the simulation. The same mean rate gives a very different tail: bursty arrivals cross the one-second objective at rates where Poisson arrivals are far below it.]]

At 12 requests per second, which is 77 percent of saturation, Poisson arrivals give a p99 of 407 ms and fairly bursty ones (shape 0.3) give 1,048 ms, a failed objective. A planning rule follows: size for the load at which the objective holds with margin on the arrival pattern you measured, not for the load at which a smooth test just holds. A modest change in the workload also moves the edge: at 1,100-token prompts the arithmetic limit is $1/(1300 \times 0.0533\ \text{ms}) = 14.4$ requests per second, below the 14.5 at which this lecture's objective held in one run. This is the argument for the SRE book's advice to keep a safety margin and use a tighter internal objective than the one you advertise [SRESLO]. How much margin to keep depends on your arrivals; the method is to measure it.

## 4. Goodput

Peak throughput is the wrong score for a serving system, because a server can emit many tokens per second while every user sees a miss. DistServe defines per-GPU **goodput** as the maximum request rate that can be served while meeting the SLO attainment goal (for example 90 percent of requests) for each GPU provisioned, and notes that higher per-GPU goodput directly means lower cost per query [DistServe]. Lecture 3 uses it to compare scheduler settings. Here the point is the generalization to two objectives at once: a rate counts only if the first-token objective and the gap objective both hold. The block finds goodput for several token budgets: the highest rate on a 0.5 grid at which, in each of three seeds, 99 percent of requests have a first token within 1 s and 99 percent of gaps are at most 50 ms.

```python
def attained(m): return m["within1s"] >= 0.99 and m["gaps_ok"] >= 0.99              # both objectives hold for 99 percent
def goodput(budget, seeds=(1, 2, 3)):
    """Highest request rate on a 0.5 grid at which BOTH objectives hold in every seed (DistServe's goodput, with our two SLOs)."""
    best = 0.0
    for rate in [x / 2 for x in range(16, 36)]:                                        # 8.0 to 17.5 requests per second
        if not all(attained(simulate(rate, budget=budget, seed=s)) for s in seeds): break
        best = rate
    return best

print("budget  p99 gap at 14/s   goodput (requests/s with TTFT<=1 s and gap<=50 ms for 99 percent)")
for budget in (128, 256, 512, 1024, 2048):
    m = simulate(14, budget=budget); print(f"{budget:6} {m['gap99']:16} {goodput(budget):10.1f}")
```

```
budget  p99 gap at 14/s   goodput (requests/s with TTFT<=1 s and gap<=50 ms for 99 percent)
   128             10.3        9.0
   256             13.7       14.0
   512             27.3       14.5
  1024             54.6        0.0
  2048             109.2        0.0
```

Budgets of 1,024 and 2,048 have zero goodput: they fail the 50 ms gap objective at every rate tried, because a pass with a full chunk takes $1024 \times 0.0533 = 54.6$ ms. A budget of 128 serves the gaps but cannot move prompts fast enough, and its goodput is 9. The best setting here, 256 to 512, has the highest goodput and is not the one with the most tokens per second. Two limits of the block: the objectives are mine, and the numbers are the model's. The method is what carries over: state the objectives, find the highest rate that meets all of them in a load test, and plan from that number.

## 5. Percentiles from histograms

Latency metrics are histograms. An OpenTelemetry histogram data point carries a count, a sum, optional minimum and maximum, and bucket counts, where each bucket's upper bound is inclusive and its lower bound exclusive [OTel]. Prometheus stores a classic histogram as cumulative `_bucket` series with an `le` label, and `histogram_quantile` estimates a percentile by interpolating inside the bucket where the target rank falls [Prometheus]. The estimate is only as good as the buckets. The block recomputes the p99 of the 1,646 first-token latencies from the 14 requests per second run, interpolating linearly inside a bucket:

```python
def bucket_quantile(samples, bounds, q):                 # Prometheus style: count per bucket, then interpolate linearly inside the bucket
    counts = [sum(1 for x in samples if lo < x <= hi) for lo, hi in zip([0] + bounds, bounds + [float("inf")])]
    rank, seen = q * len(samples), 0
    for (lo, hi), c in zip(zip([0] + bounds, bounds + [float("inf")]), counts):
        if seen + c >= rank:
            return lo if hi == float("inf") else lo + (hi - lo) * (rank - seen) / c
        seen += c

ttft = simulate(14)["ttft"]                              # the 14 requests per second run (seed 1)
exact = sorted(ttft)[int(0.99 * (len(ttft) - 1))]
print(len(ttft), "requests; exact p99", round(exact), "ms; mean", round(st.mean(ttft)), "ms")
for bounds in ([50, 100, 200, 400, 800, 1600, 3200], [100, 250, 500, 1000, 2500], [500, 5000]):
    est = bucket_quantile(ttft, bounds, 0.99)
    print(f"buckets {str(bounds):42s} p99 estimate {est:6.0f} ms ({est / exact - 1:+.1%})")
print("share within 1,000 ms, counted exactly at a bucket boundary:", f"{sum(t <= 1000 for t in ttft) / len(ttft):.2%}")
```

```
1646 requests; exact p99 781 ms; mean 224 ms
buckets [50, 100, 200, 400, 800, 1600, 3200]       p99 estimate    793 ms (+1.5%)
buckets [100, 250, 500, 1000, 2500]                p99 estimate    924 ms (+18.3%)
buckets [500, 5000]                                p99 estimate   4314 ms (+452.4%)
share within 1,000 ms, counted exactly at a bucket boundary: 100.00%
```

![[diagram: 07-histogram-percentile | The distribution has a long right tail. The mean and median sit far to the left of the p99, and a percentile estimated from coarse buckets can be badly wrong.]]

Two lessons follow. Choose bucket boundaries around your objectives, with fine resolution near the threshold; vLLM's own documentation says the choice of buckets that serves many users is not straightforward [vLLM]. And count compliance directly where you can: the fraction of requests under 1,000 ms is an exact count when 1,000 ms is a bucket boundary, so "97.1 percent within 1 second" needs no interpolation. The OpenTelemetry data model also defines an exponential histogram, which adapts its bucket scale to the data [OTel]; I did not test how its percentile estimates compare.

## 6. Error budgets and burn rate

The SRE book says it is unrealistic and undesirable to insist an objective be met 100 percent of the time, and recommends an **error budget**, a rate at which the objective may be missed, tracked daily or weekly and compared against the violation rate to decide when to ship changes [SRESLO]. The **burn rate** is how fast the budget is being consumed relative to a rate that would use it up exactly at the end of the window [SREWorkbook]. For a 99 percent first-token objective over 30 days at 15 requests per second:

```python
# Error budget and burn rate, from the simulated miss rate at 15 requests per second (this lecture's model)
rate, days, slo = 15, 30, 0.99
m = simulate(rate); miss = 1 - m["within1s"]
requests = rate * 86400 * days
print(f"requests in {days} days: {requests / 1e6:.1f} M; budget {requests * (1 - slo):,.0f}; misses at this rate {miss:.2%} = {requests * miss / 1e6:.2f} M, {requests * miss / days:,.0f} per day")
burn = miss / (1 - slo); print(f"burn rate {burn:.1f}: the budget lasts {days / burn:.1f} days")
print("multiwindow thresholds (SRE workbook): fraction of the 30-day budget spent in the window -> burn rate to alert on")
for frac, hours in ((0.02, 1), (0.05, 6), (0.10, 72)):
    b = frac * days * 24 / hours
    print(f"  {frac:.0%} in {hours:2d} h: burn rate {b:5.1f}  (error ratio {b * (1 - slo):.1%} for a {slo:.0%} objective; whole budget gone in {days * 24 / b:6.1f} h)")
```

```
requests in 30 days: 38.9 M; budget 388,800; misses at this rate 2.91% = 1.13 M, 37,714 per day
burn rate 2.9: the budget lasts 10.3 days
multiwindow thresholds (SRE workbook): fraction of the 30-day budget spent in the window -> burn rate to alert on
  2% in  1 h: burn rate  14.4  (error ratio 14.4% for a 99% objective; whole budget gone in   50.0 h)
  5% in  6 h: burn rate   6.0  (error ratio 6.0% for a 99% objective; whole budget gone in  120.0 h)
  10% in 72 h:  burn rate   1.0  (error ratio 1.0% for a 99% objective; whole budget gone in  720.0 h)
```

A burn rate above 1 means the budget runs out before the window ends. The SRE workbook's recommendation, which replaces my earlier suggestion of two windows, is multiwindow, multi-burn-rate alerts: page when 2 percent of the budget is spent in one hour (burn rate 14.4) or 5 percent in six hours (burn rate 6), open a ticket for 10 percent in three days (burn rate 1), and require the short window, one twelfth of the long one, to be over the threshold too, so the alert resets quickly when the problem ends [SREWorkbook]. In Prometheus, with the first-token histogram and a 1-second bucket (read the `le` strings of your own `/metrics` first), the error ratio and a page-level rule are:

```
# fraction of requests that missed the 1 s objective over a window (not run here: needs a Prometheus with vLLM metrics)
1 - (sum(rate(vllm:time_to_first_token_seconds_bucket{le="1.0"}[1h])) / sum(rate(vllm:time_to_first_token_seconds_count[1h])))

# page when both the 1 h and the 5 min windows exceed 14.4 times the 1 percent budget
(1 - sum(rate(vllm:time_to_first_token_seconds_bucket{le="1.0"}[1h])) / sum(rate(vllm:time_to_first_token_seconds_count[1h]))) > 14.4 * 0.01
and
(1 - sum(rate(vllm:time_to_first_token_seconds_bucket{le="1.0"}[5m])) / sum(rate(vllm:time_to_first_token_seconds_count[5m]))) > 14.4 * 0.01
```

For a percentile on a dashboard, `histogram_quantile(0.99, sum by (le) (rate(vllm:time_to_first_token_seconds_bucket[5m])))` [Prometheus]. The thresholds are the workbook's starting numbers, and it says the right values depend on the service. A rule like this assumes the objective is on the client-visible latency you can measure; server-side metrics are an approximation of it (section 2).

## 7. Where the money goes

Cost per token is the hourly price divided by the tokens produced per hour, and tokens per hour is set by goodput, not by peak throughput. Four things change it.

**Input tokens are in the bill.** With 1,000-token prompts the GPU spends 83 percent of its arithmetic on input. A price quoted per million output tokens counts only the output; a fair comparison with a provider needs a blended price over input and output, and a price for each. The worksheet in the worked example computes all three.

**Prefix cache hits.** If a prefix cache serves 60 percent of each prompt, a request costs $(400 + 200) \times 0.0533 = 32$ ms instead of 64 ms, and saturation doubles to 31 requests per second. How an API provider prices cached input is a separate matter taught in `agent-systems` lecture 4; the self-hosted version of the lever is that the cached tokens cost no arithmetic, and the metrics `prefix_cache_hits` and `prompt_tokens_cached` show whether it works [vLLM]. A deploy that changes the prompt template can silently move the hit rate.

**Utilization.** The same GPU at half the load costs twice as much per token.

**Self-host or call an API.** Self-hosting costs the hourly price whether or not requests arrive. With goodput $g$ requests per second per GPU, a price of $h$ dollars per GPU-hour and $n$ tokens per request, the self-hosted cost per million tokens is $h \cdot 10^6 / (3600\,g\,n\,u)$ at utilization $u$ of that goodput. Self-hosting beats an API whose price is $p$ dollars per million tokens when $u > h \cdot 10^6 / (3600\,g\,n\,p)$. Both prices change, and models of different quality are not comparable. As dated examples, Anthropic's pricing page on 25 November 2026 lists Claude Sonnet 5.5 at \$2 per million input tokens and \$10 per million output tokens, and Claude Haiku 5.5 at \$0.10 and \$0.50 for prompts up to 100,000 tokens [AnthropicPricing]. The worked example below applies the formula to them: against Haiku 5.5, self-hosting the 8B model wins above about 27 percent utilization, but only if the quality were equal, which you must measure on your own tasks. The decision also carries costs the formula leaves out: engineering time, on-call, and idle capacity for peaks.

A 70B model needs a replica of several GPUs; how to choose between replicas and tensor parallelism, how many replicas, and how to route to them is the subject of the next lecture, "Serving across GPUs" (sections 6 and 8). This lecture's numbers are for one GPU.

## 8. Failure modes and first moves

Each symptom points to a limit, and each limit has a metric that confirms it. This table combines vLLM's tuning advice with the lectures [vLLM].

| Symptom | Read first | Likely limit | First move |
|---|---|---|---|
| First-token latency up, token streaming normal | `request_queue_time_seconds`, `num_requests_waiting` | Capacity: arrivals exceed what the objective allows | Add replicas, shed load, or raise the sequence cap if memory allows |
| First-token latency up, queue short | `request_prefill_time_seconds`, prefix cache hits | Long prompts, or the cache stopped hitting | Check prompt lengths and hit rate; raise the token budget |
| Gaps between tokens up | `iteration_tokens_total`, prefill share | Prefill is crowding decodes | Lower the token budget; keep chunked prefill on |
| Preemptions rising | `kv_cache_usage_perc`, `num_preemptions` | Cache memory | Fewer concurrent sequences, more cache memory, more parallelism |
| Throughput falls at the same load, no errors | Engine, kernel, quantization or model version | A change in the stack | Compare against the previous version; roll back |
| Any value of `corrupted_requests` | Logs for the model and version | Numerical failure | Treat as an incident |
| New replicas slow to serve | Startup time | Cold compile and graph capture | Reuse the compile cache |

![[diagram: 07-dashboard-layout | A dashboard of six panels, one per question, each with the metrics to chart and the condition to alert on. The curves are schematic.]]

**Roll back first.** If a deploy is the likely cause, the first move is to roll back to the last version that met the objectives, and then to diagnose on the side. A debugging session on live traffic spends error budget.

**Preemption on the dashboard.** Lecture 2 described preemption by recomputation, and the serving paper's policy of evicting the newest request first [PagedAttention]. On the dashboard it shows up in three places at once: `num_preemptions` climbs, `kv_cache_usage_perc` sits near 1, and the affected requests show a long decode time with a visible gap in their token stream. In the cost model a request preempted at 1,000 tokens of context costs $1000 \times 0.0533 = 53$ ms of extra arithmetic and takes budget from other requests' prefill chunks. A few preemptions are cheap; a steady stream turns the server into a prefill machine. The vLLM remedies are more cache memory, a lower sequence cap or token budget, and more parallelism; the first question is whether the sequence cap is simply set higher than the cache can support [vLLM].

**Interference is by design.** Chunked prefill exists because prefill saturates the GPU's arithmetic at small batch while decode leaves it mostly idle, and mixing them in one pass uses both [Sarathi]. The token budget then trades first-token latency against gap length, and a latency regression can come from the traffic mix and not from the code: a handful of very long prompts arriving together will lengthen gaps for everyone. Split latency by prompt-length class and tenant to see it; a single p99 shows only that something got worse. Speculation changes the shape too: if a round streams several accepted tokens together, the observed gaps are bimodal, near zero within a round and a round's duration between rounds (my derivation; I did not find it measured). Check the histogram, not its mean.

**"GPU utilization is fine" proves nothing.** The `utilization.gpu` figure from NVML is the percent of the sample period during which one or more kernels was executing on the GPU [NVML]. A GPU that runs one tiny kernel all the time reports 100 percent. It does not say how much of the arithmetic or the memory bandwidth was used. For a deploy that raised tail latency while utilization and throughput stayed flat, the checks are the queue and prefill times, the prefix-cache hit rate, and the latency split by prompt-length class.

**GPU-level first moves.** When decode is slower than the bandwidth arithmetic predicts, compute the **model bandwidth utilization** (MBU): the bytes moved per token step (the weights plus the cache) divided by the time per output token, as a fraction of the hardware's peak bandwidth. The Databricks example: a 7B model in 16 bits with a TPOT of 14 ms moves 14 GB in 14 ms, 1 TB/s, which is 50 percent of a 2 TB/s machine [Databricks]. vLLM can export estimated FLOPs and bytes counters for this, behind `--enable-mfu-metrics`; I did not run them [vLLM]. Then take one profiler trace [PyTorchProfiler]. On a GPU, add `ProfilerActivity.CUDA` and compare kernel time with the gaps between kernels: gaps mean the CPU side cannot launch kernels fast enough, which is why kernel fusion gives direct speedups when each kernel runs for about as long as a launch [AWQ]. The block below does the MBU arithmetic and runs the profiler on the CPU, on one decode step of GPT-2 small, to show the workflow (this CPU run is mine, on one machine that may have been busy):

```python
import torch, time
from torch.profiler import profile, ProfilerActivity
# Model bandwidth utilization from a measured time per output token (Databricks' definition): bytes moved per token step / TPOT / peak bandwidth.
def mbu(weight_gb, kv_gb, tpot_ms, peak_tbs): return (weight_gb + kv_gb) * 1e9 / (tpot_ms * 1e-3) / (peak_tbs * 1e12)
print("8B model, 16 GB of weights, batch 1, 2 TB/s:", [f"TPOT {t} ms -> MBU {mbu(16, 0, t, 2):.0%}" for t in (8.0, 10.0, 16.0)])
print("same model, 64 requests with 2,000 cached tokens each (128 KiB per token = 16.8 GB of cache):", f"TPOT 20 ms -> MBU {mbu(16, 16.8, 20, 2):.0%}")

# The workflow of a profile, on the CPU: which operators take the time in one decode step of GPT-2 small (author's run, one machine).
from transformers import AutoModelForCausalLM
m = AutoModelForCausalLM.from_pretrained("gpt2").eval()
ids = torch.randint(0, 50000, (1, 64))
with torch.no_grad():
    out = m(ids, use_cache=True); step = torch.randint(0, 50000, (1, 1))
    with profile(activities=[ProfilerActivity.CPU]) as prof:
        m(step, cache=out.cache)
rows = sorted(prof.key_averages(), key=lambda e: -e.self_cpu_time_total)[:5]
for e in rows: print(f"  {e.key[:28]:28s} self CPU {e.self_cpu_time_total / 1e3:6.2f} ms, {e.count:4d} calls")
```

```
8B model, 16 GB of weights, batch 1, 2 TB/s: ['TPOT 8.0 ms -> MBU 100%', 'TPOT 10.0 ms -> MBU 80%', 'TPOT 16.0 ms -> MBU 50%']
same model, 64 requests with 2,000 cached tokens each (128 KiB per token = 16.8 GB of cache): TPOT 20 ms -> MBU 82%
  aten::addmm                  self CPU  18.14 ms,   48 calls
  aten::mm                     self CPU  13.49 ms,    1 calls
  aten::tanh                   self CPU   7.65 ms,   12 calls
  aten::cat                    self CPU   3.69 ms,   24 calls
  aten::_scaled_dot_product_fl self CPU   2.64 ms,   12 calls
```

At 8 ms a pass is at the bandwidth floor of the 8B model (100 percent); at 16 ms the machine is at 50 percent and half the time is unexplained. With 64 requests of 2,000 cached tokens, the cache adds 16.8 GB to the 16 GB of weights, and a 20 ms step is 82 percent. In the CPU profile, the weight matrices (`addmm` and the output projection `mm`) take the largest share, and the elementwise `tanh` of the activation function and the cache concatenation (`cat`) come next; the order of the smaller entries and the milliseconds change from run to run. This is a CPU run of a small model, shown for the workflow. On a GPU the question to ask of the same list is whether the matrix kernels dominate, and whether gaps separate them.

## 9. Scaling and cold starts

A new replica must load weights, compile, and capture graphs before it serves. The vLLM documentation describes three levers: reuse the compile cache, which can be copied between machines or baked into an image and is invalidated by any change to the model, configuration, relevant environment variables, PyTorch build, or GPU model; skip memory profiling by passing the logged cache size; or start in eager mode for the fastest boot at the cost of steady-state decode speed. It names a setting to fail loudly instead of silently recompiling on a cache miss [vLLM].

The consequence for scaling is arithmetic, and it is mine. A service that scales out only after latency has already broken adds capacity after the objective is violated. Scaling must act on a leading signal, such as queue length or cache usage, and keep headroom that covers the startup time:

```python
# Cold start and headroom: how much spare capacity covers the time to bring a replica up? (simple arithmetic)
startup_min = 5                                           # minutes from scale-out decision to a replica serving (weights, compile, graph capture)
for growth in (0.5, 1.0, 2.0):                            # load growth in requests per second per minute during a ramp
    need = growth * startup_min
    print(f"load grows {growth} req/s per minute and a replica needs {startup_min} min: keep {need:.1f} req/s of headroom, "
          f"{need / 14:.2f} of a replica's goodput (14/s), above the load at the moment you decide")
```

```
load grows 0.5 req/s per minute and a replica needs 5 min: keep 2.5 req/s of headroom, 0.18 of a replica's goodput (14/s), above the load at the moment you decide
load grows 1.0 req/s per minute and a replica needs 5 min: keep 5.0 req/s of headroom, 0.36 of a replica's goodput (14/s), above the load at the moment you decide
load grows 2.0 req/s per minute and a replica needs 5 min: keep 10.0 req/s of headroom, 0.71 of a replica's goodput (14/s), above the load at the moment you decide
```

Which signal, how many replicas and how warm pools work across a fleet belong to the next lecture. One rule belongs here: the lead time of a replica sets the headroom you must carry.

## 10. Overload: degrade on purpose

Overload is a policy, not an accident (Lecture 3). When traffic doubles and no GPUs arrive, the choice is which requests to lose and which quality to give up, before the queue chooses for you. Admission control and backpressure are taught in `system-design` lecture 4, and the reliability controls around them (deadlines, retries, shedding, degradation) in lecture 6; this section only shows what the levers buy in the cost model. The block offers 28 requests per second, twice the goodput, to the simulated server and applies levers one at a time. "Good" counts requests whose first token came within 1 s.

```python
# What do the degradation levers buy at twice the load? Offered 28 requests per second to a server whose goodput is about 14 (120 s runs).
base = simulate(28)
def row(name, **kw):
    m = simulate(28, **kw)
    print(f"{name:42s} served {m['n']:5d} of {m['offered']} offered, shed {m['shed']:5d}, p99 TTFT {m['p99']:6d} ms, good (TTFT <= 1 s) {m['good'] / 120:5.1f}/s")
row("nothing")
row("cap outputs at 100 tokens", max_out=100)
row("shed requests that wait over 500 ms", max_wait=500)
row("shed over 500 ms and cap outputs at 100", max_wait=500, max_out=100)
row("shorter prompts (500 tokens), as with RAG trimming", prompt=500)
```

```
nothing                                    served  3285 of 3285 offered, shed     0, p99 TTFT  87539 ms, good (TTFT <= 1 s)   0.5/s
cap outputs at 100 tokens                  served  3285 of 3285 offered, shed     0, p99 TTFT  67851 ms, good (TTFT <= 1 s)   0.5/s
shed requests that wait over 500 ms        served  1900 of 3285 offered, shed  1385, p99 TTFT    608 ms, good (TTFT <= 1 s)  15.8/s
shed over 500 ms and cap outputs at 100    served  2100 of 3285 offered, shed  1185, p99 TTFT    601 ms, good (TTFT <= 1 s)  17.5/s
shorter prompts (500 tokens), as with RAG trimming served  3285 of 3285 offered, shed     0, p99 TTFT   2001 ms, good (TTFT <= 1 s)  12.1/s
```

At 28 requests per second, twice the goodput, doing nothing leaves 0.5 requests per second inside the objective: the queue grows for the whole run and the p99 first-token time is 88 seconds. Capping output length alone changes nothing, because in this workload prefill is 83 percent of the arithmetic and the overload is in prefill. Shedding requests that have already waited 500 ms keeps the p99 at 608 ms and serves 15.8 good requests per second, about the goodput, at the price of refusing 42 percent of the offered requests. Adding the output cap on top raises it to 17.5 and refuses fewer (1,185). Halving the prompts helps most among the quality-costing levers without shedding (12.1 good per second), but still leaves a p99 of 2 seconds. So order the levers by what they cost: refuse or defer low-priority work first, then trim the work per request, then change the model, and decide the order before the incident. Which requests to shed (by priority, tenant or class) is a policy; the simulator here sheds in arrival order. Quality costs are not measured by this model: a shorter output or a trimmed prompt is a product change.

## 11. Rollouts, quality and load tests

Every change in the serving stack changes some number in this lecture: weights, precision (Lecture 5), kernels (Lecture 4), speculation (Lecture 6), the engine version, the prompt template. A pre-deploy checklist:

1. **Pin the engine version**, and diff the prompt template for prefix-cache effects.
2. **Record the baseline**: p50 and p99 first-token latency and gaps at a fixed load, tokens per second at saturation, and the quality score on a fixed task set.
3. **Run the quality gate** (below) and a **load test** at the planned peak, then compare the same quantities.
4. **Canary**: keep the old version running beside the new one for a trial period, and use the error budget to decide how much risk a rollout may spend.
5. **Roll back** on a burn-rate alert, before debugging.

For speculative decoding compare the accepted tokens per position [vLLM]. If quality drops while speed rises, suspect lower precision or an approximate kernel first.

**Silent quality loss** is the failure the dashboard cannot show. The one quality-adjacent engine signal I found is `corrupted_requests`, which catches only loud failures such as NaNs. A precision change that harms rare tasks, a kernel with different rounding, or a lossy speculation rule pass every speed metric. The defense is a standing evaluation on prompts that matter to you, run on every release. How large it must be is a statistics question that Miller's paper answers: compare the old and new version item by item, and use $n = (z_{\alpha/2} + z_\beta)^2\,\text{Var}(\text{paired difference})/\delta^2$ to size the suite [Miller]. Lecture 5 works an example: detecting a 1-point drop at 77 percent accuracy takes about 27,800 questions if the two versions are scored as independent runs and about 4,700 if they are compared on the same items with 6 percent of questions flipping. A suite of a few hundred prompts catches only large regressions.

**Fairness among tenants** is also hard to see in aggregate metrics. A p99 over all requests can meet its objective while one customer's requests, perhaps the long ones, consistently fail it. Break latency down by the dimensions that matter, such as prompt-length class and customer, before trusting a global percentile; the cost is more metric series.

**Load testing method.** A load generator is **closed** when each simulated user sends a request only after the previous response, and **open** when requests arrive on a schedule whatever the server does. The NSDI 2006 paper shows that the choice matters: at a fixed load, the mean response time of an open system can exceed that of a closed one by an order of magnitude or more [OpenClosed]. Real users are mostly open: they do not wait for other people's answers. A closed test with a fixed number of clients throttles itself when the server slows, so it cannot show the cliff of section 3. vLLM's benchmark tool defaults to an infinite request rate, which sends everything at once; with a finite `--request-rate` it uses Poisson arrivals or gamma-distributed gaps (`--burstiness`), and `--max-concurrency` caps outstanding requests to simulate backpressure [vLLM]. So: test at several arrival rates, with arrivals as bursty as your traffic, and read goodput.

## Worked example

**Question.** Plan the fleet and the cost for 100 requests per second at peak, with about 2,000 input and 300 output tokens per request, on the 8B model of this course, at an illustrative \$2.50 per GPU-hour (not a quote).

1. **Demand in tokens.** 100 requests per second is 200,000 prefill tokens per second and 30,000 decode tokens per second.
2. **Arithmetic per request.** $(2000 + 300) \times 0.0533 = 123$ ms, so one GPU saturates at 8.2 requests per second.
3. **Goodput.** Plan on 90 percent of saturation, the share this model's load test gave (section 3), so 7.3 requests per second per GPU. Replace this with your own load test.
4. **Fleet.** $100/7.3 = 13.6$ GPUs, plus one spare for failures and deploys: 15.
5. **Cost.** \$2.50 divided by $7.3 \times 3600$ requests per hour is \$0.095 per thousand requests, which is \$0.32 per million output tokens counting output only, \$0.05 per million input tokens, and \$0.04 per million tokens counting both.
6. **Levers.** With a 60 percent prefix-cache hit rate, 59 ms of arithmetic per request, 15.3 requests per second per GPU, 6.5 GPUs plus one is 8, and the cost halves. At lower utilization, cost per million blended tokens rises from \$0.04 at full goodput to \$0.08 at 50 percent, \$0.16 at 25 percent and \$0.41 at 10 percent.
7. **Self-host or API.** At full goodput the GPU costs \$0.041 per million tokens. Claude Haiku 5.5's list price blends to \$0.152 for this request, so self-hosting is cheaper above 27 percent utilization; Claude Sonnet 5.5's blends to \$3.04, above 1.4 percent. These are not equal-quality models. The break-even says what utilization the 8B deployment must reach, and the quality gate says whether it is the right comparison.

```python
# Capacity and cost worksheet (this lecture's arithmetic-only model; replace the measured goodput with your own load test).
MS = MS_TOK                                              # ms of arithmetic per token for the 8B model
peak_rps, n_in, n_out = 100, 2000, 300                   # demand: 100 requests per second at peak, about 2,000 input and 300 output tokens
price = 2.50                                             # dollars per GPU-hour: an illustrative number, not a quote
print("demand: prefill", f"{peak_rps * n_in:,}", "tokens/s, decode", f"{peak_rps * n_out:,}", "tokens/s")
for hit in (0.0, 0.6):                                   # share of each prompt served from the prefix cache
    arith_ms = ((1 - hit) * n_in + n_out) * MS           # arithmetic per request
    sat = 1000 / arith_ms                                # saturation rate of one GPU
    good = 0.9 * sat                                     # headroom: this model's goodput was about 90 percent of saturation (section 3)
    gpus = peak_rps / good; fleet = -(-gpus // 1) + 1    # round up, plus one spare for failures and deploys
    per_hr = good * 3600
    c_req = price / per_hr
    print(f"prefix hit {hit:.0%}: {arith_ms:5.0f} ms of arithmetic per request, saturation {sat:5.1f}/s, goodput {good:5.1f}/s per GPU, "
          f"{gpus:5.1f} GPUs + 1 = {fleet:.0f}; ${c_req * 1e3:.3f} per 1,000 requests")
    print(f"           per million output tokens ${c_req / n_out * 1e6:5.2f}  |  per million input tokens ${c_req / n_in * 1e6:5.2f}  |  blended per million tokens ${c_req / (n_in + n_out) * 1e6:5.2f}")
print("the same GPU at lower utilization of its goodput (cost per million blended tokens, no prefix cache):")
c1 = price / (0.9 * 1000 / ((n_in + n_out) * MS) * 3600) / (n_in + n_out) * 1e6
for u in (1.0, 0.5, 0.25, 0.10): print(f"  {u:4.0%} utilized: ${c1 / u:6.2f}")
c = price / (14 * 3600)                                   # the 1,000-in, 200-out workload of the capacity test, at 14 requests per second
print(f"capacity-test workload at 14/s: ${c / 200 * 1e6:.3f} per million output tokens counting output only; ${c / 1200 * 1e6:.3f} per million tokens counting input and output")

# Self-host against an API (worked break-even). The prices are Anthropic's list of 25 Nov 2026 for two models; neither is equal in quality to this 8B model.
api = {"Claude Haiku 5.5": (0.10, 0.50), "Claude Sonnet 5.5": (2.00, 10.00)}      # dollars per million input / output tokens (prompts up to 100,000 tokens)
good = 0.9 * 1000 / ((n_in + n_out) * MS)                # goodput per GPU in requests per second, no prefix cache (7.3)
host_req = price / (good * 3600)                         # self-hosted dollars per request at full goodput
for name, (p_in, p_out) in api.items():
    api_req = (n_in * p_in + n_out * p_out) / 1e6        # dollars per request through the API
    print(f"{name:18s} API ${api_req / (n_in + n_out) * 1e6:.3f} per million tokens; self-host at full goodput ${host_req / (n_in + n_out) * 1e6:.3f}; "
          f"self-hosting is cheaper above {host_req / api_req:.1%} utilization")
```

```
demand: prefill 200,000 tokens/s, decode 30,000 tokens/s
prefix hit 0%:   123 ms of arithmetic per request, saturation   8.2/s, goodput   7.3/s per GPU,  13.6 GPUs + 1 = 15; $0.095 per 1,000 requests
           per million output tokens $ 0.32  |  per million input tokens $ 0.05  |  blended per million tokens $ 0.04
prefix hit 60%:    59 ms of arithmetic per request, saturation   17.0/s, goodput   15.3/s per GPU,  6.5 GPUs + 1 = 8; $0.045 per 1,000 requests
           per million output tokens $ 0.15  |  per million input tokens $ 0.02  |  blended per million tokens $ 0.02
the same GPU at lower utilization of its goodput (cost per million blended tokens, no prefix cache):
  100% utilized: $  0.04
   50% utilized: $  0.08
   25% utilized: $  0.16
   10% utilized: $  0.41
capacity-test workload at 14/s: $0.248 per million output tokens counting output only; $0.041 per million tokens counting input and output
Claude Haiku 5.5   API $0.152 per million tokens; self-host at full goodput $0.041; self-hosting is cheaper above 27.0% utilization
Claude Sonnet 5.5  API $3.043 per million tokens; self-host at full goodput $0.041; self-hosting is cheaper above 1.4% utilization
```

This is arithmetic from the model, not a quote. It leaves out the cache reads and the extra decode steps of a larger context, which push the real knee lower, and the fleet needs a load test at the planned peak, with the arrival burstiness you measured, before anything is ordered.

## Limits and open questions

**What is established.** The vocabulary of SLIs, SLOs and error budgets, and the advice to use percentiles, come from long operating experience and apply without change [SRESLO][SREWorkbook]. Engines export the signals listed, in the formats their documentation describes [vLLM]. Histograms are the standard way to export latency, and percentiles from them are estimates [OTel]. Goodput is defined, for per-GPU planning, by DistServe [DistServe].

**What is the model's, not the world's.** The 14 requests per second, the 90 percent headroom, the flat 27.3 ms gap, the cost per million tokens and the levers table are results of one cost model with Poisson (or gamma) arrivals, 1,000-token prompts and one GPU. Over eight seeds a two-minute run at 14.5 requests per second passed in six. Real passes also grow with the cached context, so the real gap curve is not flat. Use the method (state objectives, measure the knee with your arrivals, plan below it), not the numbers.

**What is not established.** No source I opened sets objectives for LLM services; the one-second and 50 ms targets are mine. Metric definitions differ between engines and versions, and I read vLLM's list in detail. Nothing I opened evaluates early-warning signals for saturation in model servers, such as queue growth rate. An error budget for answer quality needs a definition of a bad answer, and the sources give none. The percentile estimate of an exponential histogram was not tested. The MFU counters of vLLM and a GPU profile were not run here: I have no GPU.

**Open.** What an LLM SLO should look like when time to first token and gap ignore the total time to a complete answer and treat all tokens as equal; whether disaggregating prefill and decode beats a chunked single pool for your traffic (TensorRT LLM states the motivation, that context work delays token generation on a shared GPU, and vLLM exposes metrics for KV transfer between machines, including counters for failed transfers and expired KV; no source I opened compares the two designs on one workload [TensorRT][vLLM]).

## In practice

**Decisions it informs.** What to promise users and how to word it as percentiles; how many GPUs to order and how much headroom to carry; what to alert on and at what burn rate; what to turn off first in an overload; whether a new model or quantization may ship.

**A concrete check.** Before a launch, run the load test of section 3 at your arrival pattern, record the highest rate at which every objective holds, and plan from 70 to 90 percent of it. Put the objectives, the percentile queries and the burn-rate rules of section 6 in code review like any other code.

**In a design or code review, look for:** a latency target stated as an average; buckets with no boundary at the objective; an alert on one window; a cost per million output tokens compared with a provider's blended price; a load test that is closed-loop or smooth; no stated engine version; a deploy with no quality gate or rollback; and a prompt-template change with no check of the prefix-cache hit rate.

**Pre-deploy checklist.** Version pinned; template diffed; baseline recorded; quality gate passed; load test at planned peak with bursty arrivals; canary and rollback ready; alerts on burn rate.

**Metrics to watch.** The table of section 1: first-token and gap percentiles split by prompt-length class and tenant, queue length, cache usage, preemptions, prefix hit rate, rejections, burn rate; MBU from TPOT when decode looks slow.

**Common mistakes.** Planning at saturation; trusting a 2-minute test at one arrival pattern; reading nvidia-smi utilization as capacity; quoting output-only prices; debugging on live traffic instead of rolling back; and measuring quality with perplexity or a few hundred prompts.

## Explain it back

<details><summary>Prompt: Explain to a colleague why a server's capacity within its latency objective is below its saturation rate, and how you would find it.</summary>

A good explanation covers:

- Saturation is where arithmetic is fully used: 15.6 requests per second in the model; waiting time grows without bound as arrivals approach it.
- The p99 curve is flat, then vertical; the objective fails near 15 in one run and capacity is about 14 over several seeds.
- Bursty arrivals lower it further (at 12 per second the p99 went from 407 to 1,048 ms), so test with your own arrival pattern, open loop.
- Plan from the measured goodput with margin.
</details>

<details><summary>Prompt: Explain goodput, and why it is a better benchmark than tokens per second.</summary>

A good explanation covers:

- Goodput is the highest request rate at which the SLO attainment goal holds, per GPU (DistServe), here for two objectives at once.
- Throughput can be high while users see misses; budgets of 1,024 and 2,048 gave zero goodput at a 50 ms gap objective.
- Cost per query follows goodput.
- It requires stated objectives and a load test.
</details>

<details><summary>Prompt: Explain a multiwindow burn-rate alert and how you would build it from histogram buckets.</summary>

A good explanation covers:

- Error budget is 1 percent for a 99 percent objective; burn rate is the observed miss rate divided by that.
- Page at 14.4 (2 percent of a 30-day budget in an hour), 6 (5 percent in six hours); ticket at 1.
- Require the short window (one twelfth) too, so it resets.
- The miss rate comes from `_bucket{le=...}` over `_count`, which is exact when the objective is a bucket boundary.
</details>

<details><summary>Prompt: Explain how you would debug a tail-latency regression after a deploy when throughput and GPU utilization did not change.</summary>

A good explanation covers:

- Roll back first, diagnose on the side.
- Utilization is time with any kernel running, so it proves nothing.
- Split time into queue, prefill and decode; check the prefix-cache hit rate and the prompt-length mix; check preemptions and cache usage.
- If decode is slow, compute MBU from TPOT and take one profiler trace.
</details>

## Interview questions

<details><summary>Question: Design the SLOs for a chat feature. Why percentiles, not means?</summary>

**Model answer.** Two objectives, one per phase: 99 percent of requests see the first token within 1 second, and 99 percent of gaps between tokens are under 50 ms, chosen from what users care about and not from current performance; a batch class gets its own objectives. Percentiles, because a mean hides the tail: 95 requests at 100 ms and 5 at 2,000 ms have a mean of 195 ms and a p99 of 2,000 ms. Measure at the user where possible, set a tighter internal objective, track an error budget (1 percent of requests over 30 days) and alert on burn rate.

**Common weak answer.** "Average latency under 200 ms." It would pass while 5 percent of users wait ten times longer.

**Follow-up.** What are the SLI, SLO and SLA? The measured quantity, the target for it, and a contract with consequences if the target is missed.
</details>

<details><summary>Question: Plan capacity for 100 requests per second at peak, about 2,000 input and 300 output tokens. Estimate the fleet and the cost per million tokens.</summary>

**Model answer.** Demand is 200,000 prefill and 30,000 decode tokens per second. Arithmetic per request is $(2000 + 300) \times 0.0533 = 123$ ms, so a GPU saturates at 8.2 per second; at 90 percent that is 7.3 goodput, so 13.6 GPUs plus one spare is 15 (replace the 90 percent with a load test). Cost at \$2.50 per GPU-hour: \$0.095 per thousand requests, which is \$0.32 per million output tokens, \$0.05 per million input and \$0.04 blended. A 60 percent prefix hit rate halves it. A 70B model needs a multi-GPU replica, which changes the plan.

**Common weak answer.** "Divide 100 by the peak throughput." Peak throughput ignores the latency objective, the headroom and the failure spare.

**Follow-up.** What moves the cost most? Utilization (half loaded doubles it), the prefix-cache hit rate, and the model size.
</details>

<details><summary>Question: Define goodput. Why is it the right benchmark?</summary>

**Model answer.** The maximum request rate a GPU can serve while meeting the SLO attainment goal, for example 99 percent of requests meeting both the first-token and the gap objective [DistServe]. Peak throughput counts tokens that arrive too late to matter. In the simulation, budgets of 1,024 and 2,048 give similar throughput to 512 but zero goodput at a 50 ms gap objective, and 256 to 512 give 14 to 14.5. It is found by a load test over arrival rates, and cost per query follows from it.

**Common weak answer.** "Throughput divided by GPUs." That ignores the objectives.

**Follow-up.** What does it need? Stated objectives, an open-loop load test with realistic arrivals, and a percentile or attainment definition.
</details>

<details><summary>Question: After a deploy, p99 TTFT went from about 600 ms to 4 s; throughput and GPU utilization are unchanged. Debug it.</summary>

**Model answer.** First roll back, since debugging on live traffic spends error budget. Then: utilization only says that kernels ran, so ignore it. Split time into queue, prefill and decode (`request_queue_time_seconds`, `request_prefill_time_seconds`). A long queue with flat prefill means capacity; long prefill means longer prompts or a fallen prefix-cache hit rate (a template change can do it); high `num_preemptions` with cache usage near 1 means memory. Segment by prompt-length class and tenant: a few long prompts can lengthen everyone's gaps by design. Compare the old and new version at a fixed load.

**Common weak answer.** "GPU utilization is fine, so it is the network." Utilization is not capacity.

**Follow-up.** How do you tell prefix-cache failure from capacity? Prefill time rises with a short queue, and `prefix_cache_hits` over `prefix_cache_queries` falls.
</details>

<details><summary>Question: Decode is slower than the bandwidth math predicts. What do you check?</summary>

**Model answer.** Compute MBU: (weights + cache bytes) / TPOT / peak bandwidth. For the 8B model, a 10 ms TPOT is 80 percent at batch 1 on 2 TB/s, 16 ms is 50 percent. Low MBU means the step is not limited by reading memory: take a profiler trace and compare kernel time with the gaps between kernels. Gaps mean the CPU cannot launch kernels fast enough, which fusion and graph capture address; small kernels, scattered cache reads, or a different engine or kernel version are other causes. Check that the change coincides with a deploy.

**Common weak answer.** "Buy a faster GPU." If MBU is low, more bandwidth will not be used.

**Follow-up.** What does the cache do to the formula? Add its bytes to the weights; at batch 64 and 2,000-token contexts the cache is 16.8 GB, as large as the weights.
</details>

<details><summary>Question: What do you monitor, and what pages someone at 3 a.m.? How do cold starts change autoscaling?</summary>

**Model answer.** The dashboard has a panel per question: first-token and gap percentiles, queue length, cache usage and preemptions, prefix hit rate, token rates, rejections. A page fires on a multiwindow burn rate (14.4 over 1 hour and 5 minutes), a ticket on a slow burn. For autoscaling, a replica needs minutes to load weights and compile, so scaling on latency adds capacity after the objective is broken. Scale on a leading signal such as queue length or cache usage and carry headroom equal to the load growth over the startup time: 1 request per second per minute and 5 minutes is 5 per second.

**Common weak answer.** "Alert when p99 is over the SLO." It fires late and pages on spikes.

**Follow-up.** How do you shorten startup? Reuse the compile cache (copied or baked into the image), skip memory profiling with the logged cache size, or boot in eager mode at the cost of decode speed.
</details>

<details><summary>Question: Traffic doubles and no GPUs arrive for a week. What do you degrade, in what order?</summary>

**Model answer.** First admission control: shed requests that have waited too long instead of serving them late. In the model at 28 requests per second, doing nothing gives 0.5 good requests per second, while shedding after 500 ms gives 15.8. Then reduce work per request: output caps help only when they cut real work (alone they changed nothing here because prefill dominated; with shedding they added to 17.5 good per second), prompt trimming, a smaller or quantized model for some traffic, and speculation off if it hurts at peak. Prioritize important classes, and tell users. Each lever has a quality or availability cost, so decide the order in advance.

**Common weak answer.** "Add a bigger queue." A queue converts overload into latency for everyone.

**Follow-up.** Where do deadlines and retries fit? `system-design` lectures 4 and 6.
</details>

## Check yourself

<details><summary>95 requests take 100 ms and 5 take 2,000 ms. What are the mean and the 99th percentile?</summary>The mean is $(95 \times 100 + 5 \times 2000) / 100 = 195$ ms. The 99th percentile is 2,000 ms, because the slowest 5 percent are all at that value. The mean looks acceptable while 5 percent of users wait twenty times longer than the typical request.</details>

<details><summary>An objective of 99.5 percent over 30 days on 10 million requests has 20,000 failures in the first 3 days. When is the budget exhausted at this rate?</summary>The budget is 0.5 percent of 10 million, which is 50,000 requests. The rate is 20,000 over 3 days, about 6,667 per day. The budget lasts $50{,}000 / 6{,}667 = 7.5$ days, so it runs out on day 7 or 8, well before the month ends.</details>

<details><summary>First-token latency is rising, token streaming looks normal, and the queue time is flat while prefill time is rising. Where do you look?</summary>The time is in prefill, not in the queue. Check prompt lengths for a shift to longer prompts, and check whether the prefix cache hit rate fell. A drop in hits means more of each prompt is recomputed.</details>

<details><summary>Why put a histogram bucket boundary exactly at an SLO threshold?</summary>The share of requests below the threshold is then an exact count, not an interpolation. Percentile estimates from buckets interpolate within a bucket, so their error depends on bucket width, but a count at a bucket boundary has no such error.</details>

<details><summary>A 14.4 burn rate is sustained against a 99 percent objective over 30 days. How long until the whole budget is gone, and how much of it does one hour spend?</summary>The error ratio is 14.4 percent, and the budget lasts $720 / 14.4 = 50$ hours. One hour spends $14.4 / 720 = 2$ percent of the budget, which is why the workbook pages at this rate over one hour.</details>

## References
