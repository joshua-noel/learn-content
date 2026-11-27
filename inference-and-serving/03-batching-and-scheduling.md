---
format: 2
course: inference-and-serving
order: 3
slug: batching-and-scheduling
title: Batching and scheduling
promise: Explain how a serving engine decides, pass by pass, which requests share the GPU, set the three limits from latency targets, and measure the result as goodput, not peak throughput.
visibility: public
video: false
minutes: 50
objectives:
  - Compare static, dynamic and continuous batching, and explain how one pass can hold requests of different lengths without padding.
  - Explain how a per-pass token budget and chunked prefill protect inter-token latency, and derive a budget from a latency target.
  - Compare first-come-first-served, shortest-first, priority and fair-share ordering, and say what each does to the mean, the tail and starvation.
  - Use Little's law to size the sequence cap, and say what a scheduler can and cannot do under overload.
  - Define goodput and use it, with open-loop load tests, to compare scheduler settings.
prerequisites: [prefill-and-decode, kv-cache-and-gqa]
sources:
  - { id: PagedAttention, title: "Efficient Memory Management for Large Language Model Serving with PagedAttention", url: "https://arxiv.org/abs/2309.06180", used_for: "section 2.3 (batching techniques, iteration-level scheduling), section 4.5 (first-come-first-served scheduling, preemption, swapping and recomputation)" }
  - { id: Orca, title: "Orca: A Distributed Serving System for Transformer-Based Generative Models (Yu et al., OSDI 2022)", url: "https://www.usenix.org/system/files/osdi22-yu.pdf", used_for: "iteration-level scheduling, selective batching (sections 3.1 and 3.2), attention kernel fusion, the 36.9 times result against FasterTransformer" }
  - { id: vLLM, title: "vLLM documentation (stable; vLLM 0.34.0, released 16 November 2026, read 25 November 2026)", url: "https://docs.vllm.ai/en/stable/", used_for: "optimization page (preemption, chunked prefill, max_num_batched_tokens guidance), home page (continuous batching), production metrics page (queue, preemption and admission metrics), speculative decoding page (batch changes and logprobs)" }
  - { id: vLLMArgs, title: "vLLM engine arguments (stable, read 25 November 2026)", url: "https://docs.vllm.ai/en/stable/configuration/engine_args/", used_for: "--max-num-seqs, --max-num-batched-tokens, --scheduling-policy (fcfs or priority), --long-prefill-token-threshold, --async-scheduling" }
  - { id: TensorRT, title: "NVIDIA TensorRT LLM documentation", url: "https://nvidia.github.io/TensorRT-LLM/", used_for: "Paged Attention, IFB, and Request Scheduling page (in-flight batching with packed input, max_batch_size, max_num_tokens, chunked context, scheduler walk-through); Overlap Scheduler page; Disaggregated Serving page" }
  - { id: Sarathi, title: "SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked Prefills", url: "https://arxiv.org/abs/2308.16369", used_for: "abstract (chunked prefills, decode-maximal batching, reported gains)" }
  - { id: SarathiServe, title: "Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve (arXiv 2403.02310, OSDI 2024)", url: "https://arxiv.org/abs/2403.02310", used_for: "generation stalls, stall-free batching (section 4.2), choosing the token budget (section 4.3), tile quantization, chunking overhead, SLO definitions, capacity gains" }
  - { id: DistServe, title: "DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving (arXiv 2401.09670)", url: "https://arxiv.org/abs/2401.09670", used_for: "definition of per-GPU goodput; the cost of chunked prefill; evaluation baselines" }
  - { id: DBBlog, title: "LLM Inference Performance Engineering: Best Practices (Databricks and MosaicML, 12 October 2023)", url: "https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices", used_for: "static, dynamic and continuous batching and when each wins; the throughput and latency trade-off with batch size" }
  - { id: VTC, title: "Fairness in Serving Large Language Models (Sheng et al., arXiv 2401.00588, OSDI 2024)", url: "https://arxiv.org/abs/2401.00588", used_for: "fairness definition by weighted token counts, the Virtual Token Counter algorithm with counter lift, the 2 times bound, request-rate limits as a weaker notion" }
  - { id: SLoRA, title: "S-LoRA: Serving Thousands of Concurrent LoRA Adapters (arXiv 2311.03285)", url: "https://arxiv.org/abs/2311.03285", used_for: "abstract (adapters in host memory, unified paging, heterogeneous batching, the authors' throughput claim)" }
  - { id: SGLang, title: "SGLang: Efficient Execution of Structured Language Model Programs (arXiv 2312.07104)", url: "https://arxiv.org/abs/2312.07104", used_for: "cache-aware scheduling by longest shared prefix and its starvation caveat" }
  - { id: Little, title: "Little's law (Wikipedia)", url: "https://en.wikipedia.org/wiki/Little%27s_law", used_for: "the statement L = lambda W for a stationary system" }
checked: 2026-11-25
---

## In brief

Picture a minibus on a long route. In the old way of running it, the bus waits at the depot until every seat is taken, drives everyone to their destinations, and refuses new riders until the last passenger gets off. Some riders go three stops. One goes thirty. For most of the trip the bus carries mostly empty seats, and a person waiting at the depot cannot board even though seats are free.

The better way is to make a stop after every block. At each stop, riders whose trip is done step off, and people waiting step on. The seats stay full, and nobody waits for a stranger's long trip.

Serving language models works the same way. Each stop is one pass through the model. After every pass, finished requests leave the group and waiting requests join. This is called continuous batching, and it is the basis of the major serving engines, such as vLLM and TensorRT LLM.

Boarding has its own problem. A passenger with a mountain of luggage can hold up the whole bus while it is loaded. The fix is to load a big piece of luggage in small portions across several stops. In a language model, the luggage is a long prompt, and loading it in portions is called chunked prefill.

Someone also has to decide who boards first when more people wait than seats exist. First come, first served is simple and fair to the order of arrival. It does not protect a light rider from a crowd that arrived first, and a better rule has to count what each rider has already used.

Here is where the analogy breaks. On a real bus, everyone moves at the same speed whether the bus is full or empty. On a GPU, a heavier pass takes longer for everyone on it, so the settings that decide who boards also decide how long each rider waits between stops. Also, each rider needs a seat of a different size, because a long conversation needs more cache memory than a short one.

## 1. Static batching wastes the GPU

Lecture 1 showed that decode is cheap to batch: one pass costs about the same for 1 request or 64. The question is how to form the batch. The obvious plan is to collect a group of requests, run them together, and return the results.

Requests differ in length. The serving paper describes the two bad options. Early arrivals can wait for later ones, or new arrivals can wait for the whole running group to end, which produces long queueing delays. And padding requests to equal length wastes compute and memory [PagedAttention]. In a static batch, short requests finish early and their slots sit idle until the longest request ends. The Worked example puts numbers on it: with four slots and eight requests, 44.7 percent of the slot-passes do useful work.

Databricks names three styles [DBBlog]. In **static batching** the client packs several prompts into one request and gets the response when every sequence has finished. In **dynamic batching** the server groups prompts on the fly; they report that it usually performs worse than static batching but can get close to optimal when responses are short or of uniform length, and that it does not work well when requests have different parameters. In **continuous batching**, the next section, the group is rebuilt at the level of one pass. They call continuous batching usually the best choice for shared services, and report that it can reach 10 to 20 times the throughput of dynamic batching (their claim, from their benchmarks). They also name the cases where the simpler styles win: at low request rates dynamic batching can beat continuous batching; and for offline batch jobs static batching avoids overhead and can give better throughput, because nobody is waiting for a single response [DBBlog]. So the choice depends on whether the workload is a stream of users or a job.

## 2. Continuous batching, and how a ragged pass runs

The fix for the idle slots is to make the batching decision at the finest grain. The serving paper calls it iteration-level scheduling. After each iteration, completed requests are removed from the batch and new ones are added, so a new request waits for one iteration and not for an entire batch [PagedAttention]. The idea comes from Orca [Orca]. TensorRT LLM calls it in-flight batching, and notes that it also lets requests in the prompt phase run in the same pass as requests in the generation phase [TensorRT]. The vLLM documentation lists continuous batching first among its features [vLLM].

![[diagram: 03-static-vs-continuous | The same eight requests on four slots: static batching needs 380 passes and leaves slots idle, continuous batching refills freed slots and needs 250.]]

### How one pass holds requests of different lengths

Iteration-level scheduling creates a puzzle. In one pass, some requests are decoding at different positions (they have cached 5, 9 or 2 tokens), and a new request brings a prompt chunk of another length. A GPU batch is normally a rectangular tensor, and these requests do not fit one. Orca names three cases that cannot be batched the usual way: two prompts of different lengths; two decodes at different positions, whose attention keys and values have different shapes; and one request in each phase [Orca].

Its answer is **selective batching**: batch only the operations that can take it. Operations such as the non-attention matrix multiplications, layer normalization, residual addition and the activation function treat every token on its own, so they run on a flattened tensor of shape (total tokens, hidden size) with no batch dimension at all. Attention is different: a token may only attend to tokens of its own request, so the engine splits the packed tensor, runs attention separately for each request against that request's own cache, and merges the results back into the packed tensor [Orca]. TensorRT LLM's statement that in-flight batching "requires the input tensors to be packed (no padding)" describes the same layout [TensorRT]. The weight-heavy layers see one big matrix of real tokens, so the weights are read once for everyone, as in lecture 1. Orca's reasoning for the split is that attention has no model weights to reuse across requests, so batching it would gain little; its kernels fuse the per-request attention work into one launch by concatenating the thread blocks [Orca]. Modern engines use variable-length or paged kernels for the same purpose. The authors report that, with iteration-level scheduling and selective batching, Orca reaches 36.9 times the throughput of FasterTransformer at the same latency on a GPT-3 341B setup; that is their measurement against their baseline [Orca].

![[diagram: 03-selective-batching | Three requests in one pass: two decodes and one 4-token prompt chunk. Padding them to a rectangle computes 12 token slots for 6 real tokens. Selective batching packs the 6 real tokens for the token-wise layers and runs attention per request.]]

The code below builds this case in PyTorch: a request with 5 cached tokens decoding, one with 9, and one with 2 cached tokens plus a 4-token prompt chunk. It computes the answer twice, once ragged and once padded with masks, and compares:

```python
import torch, torch.nn.functional as F
torch.manual_seed(0)
H, heads = 64, 4
lin, qkv = torch.nn.Linear(H, H), torch.nn.Linear(H, 3 * H)     # lin stands for every token-wise layer
ctx, new = [5, 9, 2], [1, 1, 4]                                  # cached tokens, and tokens in this pass (two decodes, one 4-token prefill chunk)
past = [torch.randn(c, H) for c in ctx]                          # hidden states behind each request's cache
x = [torch.randn(n, H) for n in new]                             # this pass's new tokens

def split(t): return t.view(*t.shape[:-1], heads, H // heads).transpose(-3, -2)       # (..., T, H) -> (..., heads, T, H/heads)

with torch.no_grad():
    # RAGGED (selective batching): token-wise layers see one packed (6, H) tensor; attention runs per request on its own cache
    packed = torch.cat(x)
    att = []
    for xi, pi in zip(x, past):
        q, k, v = [split(t) for t in qkv(torch.cat([pi, xi])).chunk(3, -1)]
        n, T = len(xi), len(pi) + len(xi)
        mask = torch.arange(T)[None, :] <= torch.arange(T - n, T)[:, None]            # causal over past + new
        att.append(F.scaled_dot_product_attention(q[:, -n:], k, v, attn_mask=mask).transpose(0, 1).reshape(n, H))
    ragged = lin(torch.cat(att))                                                       # (6, H)

    # PADDED: every request padded to the longest context and the longest chunk, with masks
    C, L, B = max(ctx), max(new), len(x)
    seq = torch.zeros(B, C + L, H); keep = torch.zeros(B, L, C + L, dtype=torch.bool)
    for i, (xi, pi) in enumerate(zip(x, past)):
        seq[i, :len(pi)] = pi; seq[i, C:C + len(xi)] = xi
        keep[i, :, :len(pi)] = True                                                    # real cached keys
        for r in range(len(xi)): keep[i, r, C:C + r + 1] = True                        # causal over the new tokens
        keep[i, len(xi):, :] = True                                                    # pad rows: anything, discarded later
    q, k, v = [split(t) for t in qkv(seq).chunk(3, -1)]
    out = F.scaled_dot_product_attention(q[:, :, C:], k, v, attn_mask=keep[:, None]).transpose(1, 2).reshape(B, L, H)
    padded = lin(out)
    padded = torch.cat([padded[i, :new[i]] for i in range(B)])

print("tokens computed by token-wise layers: ragged", sum(new), "padded", B * L, f"({1 - sum(new) / (B * L):.0%} wasted)")
print("key/value positions scored: ragged", sum(ctx) + sum(new), "padded", B * (C + L))
print("same answers:", torch.allclose(ragged, padded, atol=1e-5), "| largest difference", f"{(ragged - padded).abs().max().item():.1e}")
```

```
tokens computed by token-wise layers: ragged 6 padded 12 (50% wasted)
key/value positions scored: ragged 22 padded 39
same answers: True | largest difference 1.8e-07
```

(PyTorch 2.15, CPU. This is my toy, with random weights and one layer.) The answers agree, so selective batching changes the cost and not the result. In this small case the padded form does twice the token-wise work and scores 39 key positions where 22 are real. With a long prompt in the pass and many short decodes, the padded form would be far worse.

## 3. Three limits on a pass

Each pass is bounded by three limits, which engines expose as settings.

- **Number of sequences.** A cap on how many requests are in the batch. TensorRT LLM calls it `max_batch_size` and vLLM calls it `max_num_seqs` [TensorRT][vLLMArgs].
- **Token budget.** A cap on the total tokens in one pass: every decode counts as one, every prompt token counts as one. TensorRT LLM calls it `max_num_tokens` and sets 8,192 by default. vLLM calls it `max_num_batched_tokens` [TensorRT][vLLMArgs].
- **Cache memory.** Each request in the batch needs blocks of the KV cache, as lecture 2 explained. If the free blocks run out, the engine cannot admit more.

The token budget exists because of the shape of the time curve from lecture 1. Below the break-even size a pass costs about the same whatever it holds. Above it, time grows with tokens. TensorRT LLM's documentation advises a reasonably high budget for good use of the GPU, but not so high that it breaks the targets for time to first token and time per output token [TensorRT]. TensorRT LLM's scheduler walk-through shows how the limits interact: with a maximum of 4 sequences and 12 tokens, a fifth request cannot start even when token budget is free, because the sequence cap is full [TensorRT].

The third limit is stateful in a way the other two are not. A pass's token budget resets every iteration, but a request's blocks stay allocated for its whole life. Admitting a request means promising it blocks now and room to grow later. A scheduler can be optimistic and admit as long as there are free blocks, relying on preemption when growth runs out of room. Or it can be conservative and reserve each request's maximum. The first gets better utilization and sometimes pays with recomputation. The second never preempts and holds memory idle, which is the waste paging was built to avoid. The serving paper's design is the optimistic one [PagedAttention].

## 4. Prefill and decode in the same pass

A prompt is many tokens. If a 6,000-token prompt enters a pass whole, that pass takes about 322 ms in lecture 1's model, and every user who is decoding gets no token for that long. Sarathi-Serve's authors call these **generation stalls**, and show a trace where one lasts several seconds in vLLM, because a scheduler that prioritizes prefills runs as many as it can before returning to the decodes [SarathiServe]. **Chunked prefill** avoids this. The engine splits the prompt into pieces and gives each pass one piece, next to the decodes. In vLLM's current engine, chunked prefill is on by default whenever possible, and the policy puts decodes first: it batches all pending decodes before scheduling any prefill work, and then fills the leftover token budget with prefill, chunking a prompt that does not fit [vLLM]. That policy describes vLLM 0.34.0, the version read for this lecture; scheduling policy is exactly the kind of thing that changes between releases.

![[diagram: 03-token-budget | A 6,000-token prompt as one pass, as 3 passes under a 2,048-token budget, and as 13 passes under a 512-token budget. The tick marks show when decoding users receive a token.]]

Sarathi-Serve calls the rule **stall-free batching** (its Algorithm 3): pack all running decodes first, then any partly finished prefill, then new requests, and cut each prefill chunk to fit the token budget that is left. By bounding the work in every pass, decodes never wait behind a prefill [SarathiServe]. The earlier Sarathi paper described the effect from the decode side: decodes that ride along with a prefill chunk cost up to an order of magnitude less than in a decode-only batch [Sarathi]. The vLLM documentation states the trade-off: smaller budgets, such as 2,048, give better inter-token latency because fewer prefill tokens slow the decodes, and larger budgets give better time to first token because more prefill fits in a pass [vLLM].

A token is not a unit of cost, and a token budget treats it as one. A decode token's cost includes reading that request's cache, which grows with its context (lecture 2), so a decode at 100,000 tokens of context is far more expensive than one at 100. A prefill token's cost includes attention against everything before it, and each later chunk of a prompt must read the keys and values of the earlier chunks again [DistServe]. So a budget of 512 tokens can be a 27 ms pass or a much longer one, depending on who is in it. I derived this from the formulas of lectures 1 and 2; I did not find a source that quantifies the error.

## 5. A scheduler you can run

The best way to see the dials is to turn them. The simulator below models one GPU with lecture 1's cost model: a pass takes the larger of an 8 ms weight read and 0.0533 ms per token. **The model treats every token as equal cost, ignores cache reads and attention arithmetic, and never runs out of memory.** Two results below, that a smaller budget is nearly free and that chunking also improves time to first token, are results of that model, and section 6 says where real engines differ. Arrivals are Poisson: random and independent at a fixed average rate. Ten percent of prompts have 6,000 tokens and the rest are uniform from 200 to 1,000. Outputs are exponential with a mean of 200 tokens. Each pass puts decodes first, then continues partial prefills, then admits new requests. It runs 120 simulated seconds of traffic with a fixed seed, so every setting sees the same arrivals. The `tenants` argument and the `vtc` policy are used in section 7, and `full=True` returns the finished requests for sections 9 and 10; run the later blocks in the same session.

```python
import random, statistics as st

MS_TOK, READ_MS = 16e9 / 300e12 * 1e3, 8.0     # compute ms per token; weight-read ms per pass

def workload(rate, horizon, seed, tenants=None):
    rng, t, out = random.Random(seed), 0.0, []
    trng = random.Random(seed + 1000)                      # separate stream: tenant labels never change the arrivals
    while True:
        t += rng.expovariate(rate)
        if t > horizon: return out
        prompt = 6000 if rng.random() < 0.10 else rng.randint(200, 1000)
        tenant = trng.choices(range(len(tenants)), tenants)[0] if tenants else 0
        out.append(dict(arr=t * 1000, prompt=prompt, gen=max(1, int(rng.expovariate(1 / 200))), tenant=tenant,
                        pre=0, made=0, times=[]))

def simulate(budget, chunked, rate, policy="fifo", horizon=120, max_seqs=64, seed=1, tenants=None, full=False):
    waiting, running, now, done = workload(rate, horizon, seed, tenants), [], 0.0, []
    served, busy_area = {}, 0.0                            # VTC counters (input tokens + 2 x output tokens); time-weighted running count
    def pick():
        ready = [r for r in waiting if r["arr"] <= now]
        if not ready: return None
        if policy == "fifo": return ready[0]
        if policy == "sjf": return min(ready, key=lambda r: r["prompt"])
        return min(ready, key=lambda r: (served.get(r["tenant"], 0), r["arr"]))   # vtc: least-served tenant first
    while waiting or running:
        if not running and waiting[0]["arr"] > now: now = waiting[0]["arr"]
        tokens, work = 0, []
        for r in running:                                  # 1. decodes first: one token each
            if r["pre"] == r["prompt"]: work.append((r, 1)); tokens += 1
        for r in running:                                  # 2. continue unfinished prefills
            n = min(r["prompt"] - r["pre"], budget - tokens)
            if r["pre"] < r["prompt"] and n > 0: work.append((r, n)); tokens += n
        while len(running) < max_seqs and pick():          # 3. admit new requests
            r = pick()
            n = min(r["prompt"], budget - tokens) if chunked else (r["prompt"] if tokens + r["prompt"] <= budget else 0)
            if n <= 0: break
            waiting.remove(r); running.append(r); work.append((r, n)); tokens += n
            served[r["tenant"]] = served.get(r["tenant"], 0) + r["prompt"]       # VTC: charge the prompt on admission
        if not work: now += 1.0; continue
        dt = max(READ_MS, tokens * MS_TOK)
        busy_area += dt * len(running); now += dt          # duration of this pass
        for r, n in work:
            if r["pre"] < r["prompt"]:
                r["pre"] += n
                if r["pre"] == r["prompt"]: r["made"] += 1; r["times"].append(now)   # first token
            else:
                r["made"] += 1; r["times"].append(now); served[r["tenant"]] = served.get(r["tenant"], 0) + 2   # VTC: output token weighs 2
        for r in [r for r in running if r["made"] >= r["gen"]]:
            running.remove(r); done.append(r)
    pct = lambda xs, p: sorted(xs)[int(p * (len(xs) - 1))]
    ttft = [r["times"][0] - r["arr"] for r in done]
    itl = [b - a for r in done for a, b in zip(r["times"], r["times"][1:])]
    res = dict(ttft_mean=round(st.mean(ttft)), ttft_p99=round(pct(ttft, .99)), itl_p99=round(pct(itl, .99), 1))
    if full: res.update(done=done, end_ms=now, avg_running=busy_area / now)
    return res

for rate in (10, 14):
    for name, budget, chunked, policy in (("whole prompt, 8192", 8192, False, "fifo"), ("chunked 2048", 2048, True, "fifo"),
                                          ("chunked 512", 512, True, "fifo"), ("chunked 512, shortest first", 512, True, "sjf")):
        print(rate, name, simulate(budget, chunked, rate, policy))
```

```
10 whole prompt, 8192 {'ttft_mean': 262, 'ttft_p99': 1081, 'itl_p99': 323.4}
10 chunked 2048 {'ttft_mean': 245, 'ttft_p99': 1005, 'itl_p99': 109.2}
10 chunked 512 {'ttft_mean': 231, 'ttft_p99': 912, 'itl_p99': 27.3}
10 chunked 512, shortest first {'ttft_mean': 169, 'ttft_p99': 1039, 'itl_p99': 27.3}
14 whole prompt, 8192 {'ttft_mean': 8922, 'ttft_p99': 19918, 'itl_p99': 323.4}
14 chunked 2048 {'ttft_mean': 8351, 'ttft_p99': 18671, 'itl_p99': 109.2}
14 chunked 512 {'ttft_mean': 4501, 'ttft_p99': 9646, 'itl_p99': 27.3}
14 chunked 512, shortest first {'ttft_mean': 1280, 'ttft_p99': 20282, 'itl_p99': 27.3}
```

In unchunked mode (`chunked=False`), a prompt is admitted only if the whole prompt fits in the budget, which is how older engines worked. Here are the results at 10 requests per second, where the server is busy but keeps up:

| Setting | Mean time to first token | p99 time to first token | p99 inter-token latency |
|---|---:|---:|---:|
| Whole prompt, budget 8,192 | 262 ms | 1,081 ms | 323 ms |
| Chunked, budget 2,048 | 245 ms | 1,005 ms | 109 ms |
| Chunked, budget 512 | 231 ms | 912 ms | 27 ms |

![[diagram: 03-budget-tradeoff | In the simulation at 10 requests per second, shrinking the token budget cuts the tail of inter-token latency twelvefold and also trims time to first token.]]

The inter-token tail shrinks twelvefold, and in this model time to first token does not get worse. It improves a little. The reason is head-of-line blocking. In whole-prompt mode, a 6,000-token prompt at the front of the queue needs a pass with almost the entire budget, and requests behind it wait for it. With chunking, the big prompt takes small slices, and shorter prompts behind it can start sooner. TensorRT LLM's documentation makes a similar observation: chunking lowers time to first token on average and can raise it for a small number of requests that would have fitted in a single pass [TensorRT]. The inter-token tail is exactly the budget: 27.3 ms is $512 \times 0.0533$, and 109.2 ms is $2048 \times 0.0533$.

## 6. Setting the budget

The simulator says a smaller budget is nearly free. Real engines disagree somewhat, and the reason is a limit of the cost model. In the model a pass above the break-even size takes time proportional to its tokens, so slicing a prompt loses nothing. On real hardware, larger matrix multiplications use the GPU better. TensorRT LLM's documentation states that GPUs yield higher utilization with larger multiplications, until utilization plateaus, and that going beyond the plateau can hurt first-token and end-to-end latency [TensorRT]. Sarathi-Serve measured the cost of small chunks: at a budget of 512 the chunked prefill ran at most about 25 percent slower than unchunked on one of their setups, and at 2,048 the overhead was almost negligible [SarathiServe]. Two causes, in their words: lower GPU utilization, and repeated reads of the cache of earlier chunks. They add that matrix multiplication is computed in tiles, so a budget that does not match the tile size wastes work (tile quantization) [SarathiServe]. The vLLM documentation recommends setting the budget above 8,192 for throughput, especially for smaller models on large GPUs, and notes that smaller values such as 2,048 give better inter-token latency [vLLM].

So the right budget sits between two numbers: the plateau where the hardware is well used, and the largest pass your inter-token target can tolerate. The first comes from a benchmark on your hardware. Sarathi-Serve's procedure for the second is one-time profiling: time batches with different token counts and take the largest count that keeps the pass within the target [SarathiServe]. In this lecture's model that is arithmetic, target divided by time per token:

```python
MS_TOK = 16e9 / 300e12 * 1e3
for itl_ms in (27, 50, 100, 150):
    print(f"inter-token target {itl_ms:3d} ms -> token budget at most {int(itl_ms / MS_TOK)} (decodes included)")
```

```
inter-token target  27 ms -> token budget at most 506 (decodes included)
inter-token target  50 ms -> token budget at most 937 (decodes included)
inter-token target 100 ms -> token budget at most 1875 (decodes included)
inter-token target 150 ms -> token budget at most 2812 (decodes included)
```

A real engine needs its own profile, because passes grow with cache size and attention (section 4). Sarathi-Serve defined its latency targets as 5 times (strict) and 25 times (relaxed) the time of a decode iteration without prefill interference, and used budgets of 256 for Mistral-7B on one A100 and 512 for LLaMA2-70B on four A100s in one experiment [SarathiServe]. Those are their numbers on their hardware.

The dials, and what each moves:

| Dial | Raise it | Lower it |
|---|---|---|
| Sequence cap | More throughput while memory and compute allow; more cache use; longer passes | Less throughput; lower inter-token latency |
| Token budget | Better time to first token for long prompts and better GPU use; longer passes, worse inter-token latency | Better inter-token latency; long prompts take more passes |
| Chunked prefill | Off: long prompts block everyone | On: smooth latency, slightly later prompt completion |
| Cache memory | More concurrent sequences; fewer preemptions | More preemptions |

## 7. Who goes first: order and fairness

When more requests wait than the limits allow, the scheduler needs a rule. The serving paper's rule is first-come-first-served, which ensures fairness in order of arrival and prevents starvation; Orca's scheduler has the same iteration-level first-come-first-served property [PagedAttention][Orca]. It is not the only order. Admit the shortest waiting prompt first, and short requests stop queueing behind long ones. The simulator supports it with `policy="sjf"`. Here is the effect, with a budget of 512:

| Rate | Policy | Mean TTFT | p99 TTFT |
|---:|---|---:|---:|
| 10 / s | first come first served | 231 ms | 912 ms |
| 10 / s | shortest first | 169 ms | 1,039 ms |
| 14 / s | first come first served | 4,501 ms | 9,646 ms |
| 14 / s | shortest first | 1,280 ms | 20,282 ms |

At 14 requests per second the server is overloaded, and the difference is large. Shortest-first cuts the mean wait by a factor of 3.5, and doubles the 99th-percentile wait. Long prompts starve: their mean time to first token under shortest-first was 11.9 seconds in this run, against 4.8 seconds under first-come-first-served. The mean is the wrong number to optimize if your service has an objective on tail latency. SGLang's cache-aware scheduler, which runs requests with the longest shared prefix first, has the same flaw, and its authors say that the greedy order can starve requests and leave a fix to future work [SGLang].

### Priority, aging and fair share

Two further tools are common. **Priority classes** serve premium traffic first: vLLM offers `--scheduling-policy priority`, where a lower priority value is handled earlier and arrival time breaks ties, besides the default `fcfs` [vLLMArgs]. Pure priority has the shortest-first problem in another form: a steady stream of high-priority requests can starve the rest. The standard remedy is **aging**: let a request's effective priority improve the longer it waits, so no class waits forever. I describe aging as a general scheduling technique; I did not find it in the engine documentation I opened, so check what your engine does.

Priorities also do not stop one tenant from flooding the queue. Many services use request-rate limits for that, and the fairness paper points out that this notion wastes resources when there is spare capacity and gives poor client experience [VTC]. Its alternative defines service as a weighted token count, $W = w_p \cdot n_p + w_q \cdot n_q$ for input tokens $n_p$ and output tokens $n_q$, and schedules by a **Virtual Token Counter**: each tenant has a counter of the service it has received; the scheduler admits the waiting request of the tenant with the smallest counter; a tenant that arrives with an empty queue has its counter lifted to the level of the others, so that idle time does not become a stockpile of credit. The authors prove a 2 times bound on the service difference between two backlogged tenants, and the scheduler stays work-conserving: it never idles capacity while anyone waits [VTC]. In the simulator, the `vtc` policy uses weights 1 for an input token and 2 for an output token, charged as tokens are admitted and generated. (The counter lift is left out of this toy because both tenants stay backlogged; it is my simplification, not the paper's algorithm.) Two tenants send 90 and 10 percent of the same overloaded traffic at 14 requests per second:

```python
for policy in ("fifo", "vtc"):
    r = simulate(512, True, 14, policy, tenants=[9, 1], full=True)
    for t, name in ((0, "heavy tenant (90%)"), (1, "light tenant (10%)")):
        d = [x for x in r["done"] if x["tenant"] == t]
        ttft = sorted(x["times"][0] - x["arr"] for x in d)
        print(f"{policy:5} {name}: {len(d):4d} requests, mean TTFT {st.mean(ttft):6.0f} ms, p99 {ttft[int(.99 * (len(ttft) - 1))]:6.0f} ms")
```

```
fifo  heavy tenant (90%): 1603 requests, mean TTFT   4526 ms, p99   9595 ms
fifo  light tenant (10%):  156 requests, mean TTFT   4246 ms, p99   9646 ms
vtc   heavy tenant (90%): 1603 requests, mean TTFT   4926 ms, p99  10008 ms
vtc   light tenant (10%):  156 requests, mean TTFT    181 ms, p99    622 ms
```

Under first-come-first-served the light tenant waits as long as everyone, 4.2 seconds, because the heavy tenant's backlog is ahead of it. Under the counter rule the light tenant, which asks for far less than its share, is served at once (181 ms) and the heavy tenant absorbs the queue (4.5 to 4.9 seconds). The total work is the same; the order changed who waits. This is my toy of the paper's idea on my cost model, and it shows the mechanism, not the paper's measured results.

## 8. Preemption and recovery

When memory runs out, the serving paper's policy preempts the latest arrivals first, so the earliest requests are served first, and evicts all of a request's blocks or none [PagedAttention]. The newest request has usually made the least progress, so preempting it usually wastes the least work, though a newest request with a long prompt can still be costly to recompute. Recovery is by recomputation or by swapping to CPU memory; lecture 2, section 9, holds the arithmetic for choosing between them and the break-even link speed. In vLLM's current engine, recomputation is the default [vLLM].

![[diagram: 03-scheduler-loop | One iteration of the scheduler: admit while the three limits allow, run a pass with decodes first, free finished requests, and preempt the newest request if blocks run out.]]

Preemption by recomputation is cheap once, and ruinous in a loop. Suppose memory is tight. A request is preempted. When it returns it needs its blocks again, which may force the next newest request out. If the pattern repeats, the GPU spends its passes recomputing prefills and makes little progress on decoding. The vLLM documentation warns that preemption "can adversely affect end-to-end latency" and lists remedies that reduce load: lower the number of concurrent sequences or the token budget, give the cache more memory, or add parallelism [vLLM]. It exposes `vllm:num_preemptions`, a per-request histogram of preemptions, and `vllm:kv_cache_usage_perc` to detect the pattern [vLLM]. I did not find a source that characterizes how often thrashing occurs in practice.

## 9. Sizing concurrency with Little's law

The sequence cap looks like a minor knob. It is the width of the doorway. **Little's law** says that the average number of requests in a stationary system equals the arrival rate times the average time each spends in it: $L = \lambda W$ [Little]. In the simulation at 10 requests per second, a request spends about 3.2 seconds in the system on average: its wait and prefill, then about 200 decode passes that average about 15 ms each, since passes range from 8 to 27 ms. So about $10 \times 3.2 = 32$ requests are in flight on average. The simulation agrees: the arrival-to-last-token time is 3,182 ms, and the pass-time-weighted count of running requests is 29.4, plus about 2 waiting to start. A cap below that cannot keep up. The sweep confirms it, at a token budget of 512:

```python
for cap in (8, 16, 32, 64, 128):
    print(cap, simulate(512, True, 10, max_seqs=cap))
r = simulate(512, True, 10, full=True)
in_system = [x["times"][-1] - x["arr"] for x in r["done"]]
print("mean time in system", round(st.mean(in_system)), "ms; time-weighted running count", round(r["avg_running"], 1))
for h in (60, 120, 240): print("horizon", h, "s: mean TTFT at 14/s", simulate(512, True, 14, horizon=h)["ttft_mean"], "ms")
```

```
8 {'ttft_mean': 83876, 'ttft_p99': 175332, 'itl_p99': 27.3}
16 {'ttft_mean': 24476, 'ttft_p99': 53574, 'itl_p99': 27.3}
32 {'ttft_mean': 1583, 'ttft_p99': 3584, 'itl_p99': 27.3}
64 {'ttft_mean': 231, 'ttft_p99': 912, 'itl_p99': 27.3}
128 {'ttft_mean': 231, 'ttft_p99': 912, 'itl_p99': 27.3}
mean time in system 3182 ms; time-weighted running count 29.4
horizon 60 s: mean TTFT at 14/s 1905 ms
horizon 120 s: mean TTFT at 14/s 4501 ms
horizon 240 s: mean TTFT at 14/s 8883 ms
```

| Sequence cap | Mean time to first token | p99 time to first token |
|---:|---:|---:|
| 8 | 83,876 ms | 175,332 ms |
| 16 | 24,476 ms | 53,574 ms |
| 32 | 1,583 ms | 3,584 ms |
| 64 | 231 ms | 912 ms |
| 128 | 231 ms | 912 ms |

With a cap of 8 or 16, the queue grows for the whole run. At 32 the cap sits right at the average of about 30, so every burst queues. At 64 and 128 the results are identical, because the cap is never reached. Raising a cap that is not binding changes nothing. This is also why the cap cannot be chosen alone: in a real engine, more sequences mean more cache memory, so the cap and the cache budget must be sized together, as lecture 2 showed. To use Little's law for a real service, take the arrival rate you must serve at peak and the mean time a request spends in the system (queue plus prefill plus all its decode passes), multiply, and set the cap with headroom above it; then check that the cache pool holds that many requests of the typical length.

## 10. Overload, admission and goodput

When arrivals exceed capacity, a queue grows without limit unless something refuses work. The last lines of the code above show it: at 14 requests per second with a budget of 512, mean time to first token was 1.9 seconds for a 60-second run, 4.5 seconds for 120 seconds and 8.9 seconds for 240 seconds. It roughly doubles each time the run doubles, because the queue keeps growing. A real service must choose: reject new requests, shed low-priority ones, or let latency grow. The vLLM metrics list includes `vllm:admission_rejections`, "admission attempts rejected by a queue limit" [vLLM], so queue limits exist in the engine. A rejection should tell the client to retry later, and `system-design/04-caches-queues-backpressure` treats queue limits and backpressure. The point for this lecture is that the scheduler cannot make an overloaded server fast. It can only decide who suffers.

Peak throughput is therefore the wrong score for a scheduler. DistServe defines **goodput** as "the maximum request rate that can be served adhering to the SLO attainment goal (say, 90%) for each GPU provisioned" [DistServe]: the rate at which requests are served within the latency objectives, not just served. Here is that measure on the simulator, with objectives I chose: a request meets them if its time to first token is at most 1 second and no gap between its tokens is longer than 150 ms; attainment is the share of requests that do; goodput is the highest tested rate at which attainment is at least 90 percent.

```python
def attainment(budget, chunked, rate, ttft_slo=1000, gap_slo=150):
    r = simulate(budget, chunked, rate, full=True)
    ok = sum(1 for x in r["done"] if x["times"][0] - x["arr"] <= ttft_slo and max([b - a for a, b in zip(x["times"], x["times"][1:])] or [0]) <= gap_slo)
    return ok / len(r["done"]), sum(x["gen"] for x in r["done"]) / (r["end_ms"] / 1000)

rates = (6, 8, 9, 10, 11, 12, 13, 14)
for name, b, c in (("whole prompt, 8192", 8192, False), ("chunked 2048", 2048, True), ("chunked 512", 512, True)):
    row = [(rt,) + attainment(b, c, rt) for rt in rates]
    good = max([rt for rt, a, _ in row if a >= 0.9], default=None)
    print(f"{name:20}", " ".join(f"{rt}:{a:.0%}" for rt, a, _ in row), "| goodput:", good, "| output tok/s at 14:", round(row[-1][2]))
```

```
whole prompt, 8192   6:47% 8:37% 9:32% 10:28% 11:22% 12:8% 13:6% 14:5% | goodput: None | output tok/s at 14: 2197
chunked 2048         6:100% 8:100% 9:100% 10:99% 11:87% 12:32% 13:25% 14:21% | goodput: 10 | output tok/s at 14: 2215
chunked 512          6:100% 8:100% 9:100% 10:100% 11:96% 12:86% 13:29% 14:23% | goodput: 11 | output tok/s at 14: 2354
```

![[diagram: 03-goodput | Share of requests meeting the objectives against arrival rate for three settings. The line at 90 percent marks the goodput rule. Whole-prompt scheduling never reaches it at the rates tried; chunked prefill with a 2,048 budget reaches it at 10 requests per second and with a 512 budget at 11.]]

Output throughput at 14 requests per second differs by 7 percent across the three settings (2,197, 2,215 and 2,354 tokens per second). Goodput differs from zero to 11 requests per second. Peak throughput hardly sees the difference that users see. This is a result of my simulation under objectives I picked, not a measurement of an engine, and the objectives matter: with a looser gap limit the whole-prompt setting would score above zero.

## 11. Testing and reading the scheduler

The experiments above used an open-loop workload: arrivals come on a schedule that does not depend on the server's answers, as real users do. A common shortcut is a closed-loop load generator, where $N$ clients each send a request, wait for the response, and send the next. By construction it never has more than $N$ requests in flight, so it cannot show the collapse seen at 14 requests per second. Its apparent request rate falls as latency rises. A server can look healthy in a closed-loop test and fail in production. This follows from how the two generators are defined, and I did not find a source that measures the difference. The protocol it implies: test at several fixed arrival rates, record goodput against your objectives at each, and stop at the knee where first-token latency turns upward. Set capacity below that point.

**Reading the scheduler from its metrics.** Every quantity in the preceding sections has a metric in vLLM's production list [vLLM]. `vllm:num_requests_running` is the number of requests in model execution batches, and adding `vllm:num_requests_waiting`, the queue, gives $L$ in Little's law. `vllm:iteration_tokens_total` is a histogram of tokens per engine step, so it shows how much of the token budget real passes use. `vllm:kv_cache_usage_perc` and `vllm:num_preemptions` show the memory limit. Together they tell you which of the three limits is binding right now, which is the first question to ask before touching any dial: if waiting climbs while running sits at the cap, the cap binds; if iteration tokens sit at the budget, the budget binds; if cache usage is near 100 percent and preemptions rise, memory binds.

**The scheduler is itself on the critical path.** Between passes the CPU must check stop conditions, update responses and build the next batch; if the GPU waits for that work, it idles. TensorRT LLM's overlap scheduler launches the GPU work for step $n+1$ without waiting for the CPU work of step $n$. Its documentation states the cost plainly: the optimization "introduces one extra decoding step" and "significantly improves throughput" [TensorRT]. I read this to mean that a request that has just hit its stop condition may run one more pass before the engine notices, though the page does not spell it out. vLLM's `--async-scheduling` is described as helping "to avoid gaps in GPU utilization" [vLLMArgs]. This matters at the small end: in our model a decode pass is 8 ms, and a CPU step of 1 to 2 ms would be a large share of that. I have no measurement of CPU scheduling time in any engine, so that range is only an illustration.

**Across replicas and adapters.** Several replicas behind a router add a layer above the scheduler. The router decides which engine's queue a request joins, and for prefix caching that choice decides the hit rate: lecture 2, section 7, shows 23 percent against 83 percent in a toy; lecture 8, Serving across GPUs, treats routing, autoscaling and fairness across replicas (sections 8 and 11). A related case is one base model with many fine-tuned LoRA adapters. S-LoRA keeps all adapters in host memory, fetches those needed by the running requests, pages adapter weights and cache tensors in one pool, and uses custom kernels to batch requests that use different adapters; the authors report up to 4 times the throughput of naive LoRA serving in vLLM and many more adapters served [SLoRA]. The point for scheduling is that requests for different adapters can still share one pass, as in the ragged batch of section 2.

## Worked example

**Part A: static against continuous.** Eight requests arrive together. They need 20, 200, 40, 100, 60, 30, 180 and 50 output tokens. The engine has 4 slots. Assume each decode pass takes 8 ms, the memory-bound cost from lecture 1 at this small batch size. **Part B: a 6,000-token prompt with 40 users decoding.** Use lecture 1's model: 0.0533 ms of arithmetic per token, and a floor of 8 ms per pass. Each pass carries the 40 decode tokens plus a prefill chunk. Every number below comes from this code:

```python
import heapq, math
need, slots, PASS_MS = [20, 200, 40, 100, 60, 30, 180, 50], 4, 8.0

# static: groups of 4 run until their longest member finishes
batches = [need[i:i + slots] for i in range(0, len(need), slots)]
static_end, t = [], 0
for b in batches:
    t += max(b); static_end += [t] * len(b)
print("static:", t, "passes =", t * PASS_MS, "ms; mean finish", sum(static_end) / len(need), "passes;",
      f"utilization {sum(need) / (slots * t):.1%}")

# continuous: a freed slot is refilled at once with the next waiting request
free, finish = [0] * slots, []
for n in need:
    start = heapq.heappop(free); heapq.heappush(free, start + n); finish.append(start + n)
total = max(finish)
print("continuous:", total, "passes =", total * PASS_MS, "ms; finish times", finish, "; mean", sum(finish) / len(need),
      f"passes = {sum(finish)/len(need)*PASS_MS:.0f} ms; utilization {sum(need) / (slots * total):.0%}; static/continuous mean {sum(static_end)/sum(finish):.1f}x")

MS_TOK = 16e9 / 300e12 * 1e3                                   # 0.0533 ms of arithmetic per token
for label, budget in (("whole prompt (6,040 tokens)", 6040), ("2,048", 2048), ("512", 512)):
    chunk = min(6000, budget - 40)
    passes = math.ceil(6000 / chunk)
    ms = max(8.0, budget * MS_TOK) if budget < 6040 else max(8.0, (6000 + 40) * MS_TOK)
    done = (passes - 1) * max(8.0, budget * MS_TOK) + max(8.0, (6000 - (passes - 1) * chunk + 40) * MS_TOK)
    print(f"{label:28} chunk {chunk:5d}  passes {passes:2d}  pass time {ms:6.1f} ms  prompt done after {done:6.1f} ms")
print("extra work of 13 passes against 1:", 13 * 40 - 40, "tokens =", round((13 * 40 - 40) * MS_TOK, 1), "ms")
```

```
static: 380 passes = 3040.0 ms; mean finish 290.0 passes; utilization 44.7%
continuous: 250 passes = 2000.0 ms; finish times [20, 200, 40, 100, 80, 70, 250, 130] ; mean 111.25 passes = 890 ms; utilization 68%; static/continuous mean 2.6x
whole prompt (6,040 tokens)  chunk  6000  passes  1  pass time  322.1 ms  prompt done after  322.1 ms
2,048                        chunk  2008  passes  3  pass time  109.2 ms  prompt done after  326.4 ms
512                          chunk   472  passes 13  pass time   27.3 ms  prompt done after  347.7 ms
extra work of 13 passes against 1: 480 tokens = 25.6 ms
```

1. **Static.** Batch 1 holds requests 1 to 4. The longest needs 200 passes, so the batch runs 200 passes. Batch 2 holds requests 5 to 8. The longest needs 180 passes. Total: 380 passes, 3,040 ms.
2. **Static results arrive at the end of each batch**, at pass 200 for four requests and pass 380 for four. Mean time to result: $(4 \times 200 + 4 \times 380)/8 = 290$ passes, 2,320 ms.
3. **Useful work.** Total tokens: $20 + 200 + 40 + 100 + 60 + 30 + 180 + 50 = 680$. Slot-passes available: $4 \times 380 = 1{,}520$. Utilization: 44.7 percent.
4. **Continuous.** Request 1 finishes at pass 20, and request 5 takes its slot. Request 3 finishes at 40, and request 6 takes its slot. Following the same rule, requests finish at passes 20, 200, 40, 100, 80, 70, 250 and 130. Total: 250 passes, 2,000 ms.
5. **Mean time to finish:** $(20 + 200 + 40 + 100 + 80 + 70 + 250 + 130)/8 = 111.25$ passes, 890 ms. That is 2.6 times better than static. Utilization: $680 / (4 \times 250) = 68$ percent.
6. **Part B.** Going from the whole prompt to a 512 budget cut the stall that the 40 users feel from 322 ms to 27 ms, a factor of 12. The new prompt finished 8 percent later, because each of the 13 passes also carried the 40 decodes, 12 passes more than the single whole-prompt pass, and that is 480 extra tokens of work, 25.6 ms. The arithmetic of prefill is the same either way. Chunking only decides who waits.

Continuous batching finished the workload in 250 passes against 380, which is 34 percent less time, and the average request got its answer 2.6 times sooner. The remaining idle slots at the end are the tail of the workload, not a flaw: no requests are left to fill them.

## Limits and open questions

**The size of the gains is the authors' measurement.** Sarathi reports, for LLaMA-13B on an A6000 GPU, up to 10 times higher decode throughput and up to 1.33 times higher end-to-end throughput. For LLaMA-33B on an A100, it reports 1.25 times end-to-end throughput, and with pipeline parallelism on GPT-3 a 6.29 times reduction in pipeline bubbles [Sarathi]. Sarathi-Serve reports 2.6 times higher capacity than vLLM for Mistral-7B on one A100 and up to 3.7 times for Yi-34B on two [SarathiServe]. Orca reports 36.9 times against FasterTransformer [Orca]. Each depends on the model, the GPU, the lengths and the baseline, and the baselines are older systems. They show the effect is real; they do not predict yours. That continuous batching beats static batching for a stream of users is established: every engine I opened implements it and the arithmetic of Part A is not subtle.

**The simulator is a model.** It treats every token as equal, ignores cache reads and attention growth, and has no memory limit. Its results that a smaller budget is nearly free and that chunking helps time to first token are results of that model. Real engines see overhead from small chunks (up to about 25 percent in one Sarathi-Serve measurement) and passes that grow with context. The VTC and goodput results are my toys on this model, with objectives and weights I chose.

**Which order is fair?** First-come-first-served protects against starvation. Shortest-first lowers the mean and, in my simulation, starves long prompts. Priority classes serve premium traffic and can starve the rest without aging. Fair-share counters protect light tenants, at the cost of weights that someone must choose, and the fairness paper's bound is the authors' proof for their model. I opened no source that compares all of these on real production traffic.

**Where should the phases run?** Chunked prefill mixes them on one GPU. TensorRT LLM's documentation describes serving them on separate GPUs, and says aggregated serving makes time to first token and time per output token trade against each other [TensorRT]. DistServe's authors report large goodput gains from disaggregation against baselines that include a chunked-prefill system [DistServe]. Lecture 1 sets out why no source settles it.

**Does batch composition change outputs?** The result a request receives could depend on what else shared its pass, because the order of floating-point additions can change with batch shape. The vLLM speculative decoding page warns that changes in batch size may cause variations in logprobs and output probabilities [vLLM]. Lecture 1 measures the effect between two code paths in a small model; I have no measurement of how often visible text changes in a production engine.

**Policy changes between versions.** The decodes-first policy, chunked prefill by default and the argument names describe vLLM 0.34.0. TensorRT LLM's defaults (a token budget of 8,192) are those of the version read. Check the version you run.

**Open.** How often preemption thrashing occurs in practice, how large the token-cost error is in real passes, and how aging and fair share perform against real multi-tenant traffic are not measured in the sources I opened.

## In practice

**A worked configuration: from objectives to the three settings.** Suppose the objectives are p99 time to first token 1,000 ms, p99 inter-token latency 50 ms, and a peak of 10 requests per second, with prompts and outputs like the simulation's. (1) Token budget: in this lecture's model, 50 ms divided by 0.0533 ms is at most 937 tokens per pass; round down to 512 for headroom, which gave a 27 ms tail. On a real engine profile passes of different token counts and take the largest that keeps the tail inside 50 ms, and check that the budget is not below the hardware's utilization plateau (section 6). (2) Sequence cap: Little's law, $10 \times 3.2 \approx 32$ in flight on average; set the cap at 64 for headroom. (3) Cache pool: it must hold 64 requests of the typical length; at 128 KiB per token and 1,500 tokens that is 12 GiB (lecture 2). In vLLM these are `--max-num-batched-tokens`, `--max-num-seqs` and the memory settings of lecture 2 [vLLMArgs]. Then load-test at several fixed rates and check the objectives.

**A runbook: which limit binds?** Check four metrics in order. Is `vllm:num_requests_waiting` rising while `vllm:num_requests_running` sits at the cap? The cap binds: raise it, if memory allows. Do `vllm:iteration_tokens_total` samples sit at the budget and inter-token latency exceed the objective? The budget binds: lower it. Is `vllm:kv_cache_usage_perc` near 100 percent with `vllm:num_preemptions` rising? Memory binds: shrink the cap or the context, quantize the cache, or add GPUs. None of these? Look at the queue: arrivals exceed capacity, which is an overload problem, not a tuning problem.

**A benchmark protocol.** Generate open-loop Poisson traffic from a realistic length distribution, not one prompt. Sweep the arrival rate, record at each rate time to first token, the gaps between tokens, and the share of requests meeting the objectives. Report goodput at the objectives and stop sweeping where attainment falls under your goal. Repeat for each setting under test, with the same seed.

**Admission control.** Set a queue limit and decide what the client sees: a fast rejection with retry advice is better than a long wait that ends in a timeout. Watch `vllm:admission_rejections`. `system-design/04-caches-queues-backpressure` covers the pattern.

**Code-review points.** A load test that is closed-loop or uses one prompt length. A throughput number reported without an objective. A sequence cap raised without a cache budget to match. Budget set to the engine's default without profiling. A multi-tenant service with first-come-first-served and no per-tenant limit. A change of engine version with no re-run of the sweep.

**Common mistake.** Tuning a dial that is not binding. Raising the cap from 64 to 128 changed nothing in section 9, and the metrics would have said so.

## Explain it back

<details><summary>Prompt: Explain to a colleague why continuous batching beats static batching, and how one pass can hold requests of different lengths.</summary>

A good explanation covers:

- Static batching runs a group until its longest member finishes, so slots idle: 44.7 percent useful in the example, 380 passes against 250.
- Continuous batching re-decides after every pass, so freed slots refill and a new request waits one pass, not one batch.
- Selective batching: token-wise layers run on one packed tensor of real tokens; attention runs per request against its own cache; no padding.
- When the simpler styles win: offline jobs (static) and low request rates (dynamic).

</details>

<details><summary>Prompt: Explain the token budget and chunked prefill, and how you would choose a budget for a latency target.</summary>

A good explanation covers:

- A big prefill in a pass stalls every decoder for the pass time (322 ms for a 6,000-token prompt in the model); chunking bounds the stall.
- Decodes first, then partial prefills, then new requests, within the budget (stall-free batching).
- The two bounds on the budget: the hardware's utilization plateau (benchmark) and the target divided by time per token (profile).
- Why the simulator's "nearly free" result is a model result and what real engines add.

</details>

<details><summary>Prompt: Explain how first-come-first-served, shortest-first, priority and fair-share ordering differ, and what each does to the mean, the tail and starvation.</summary>

A good explanation covers:

- First-come-first-served is simple and prevents starvation but does not protect a light tenant.
- Shortest-first cut the mean 3.5 times and doubled p99 at overload in the simulation, starving long prompts.
- Priority classes need aging to avoid starving the rest; vLLM has a priority policy.
- The virtual token counter: weighted tokens as service, serve the smallest counter, lift new tenants, the 2 times bound; the toy result for a light tenant.

</details>

<details><summary>Prompt: Explain Little's law for sizing the sequence cap, and what a scheduler can do under overload.</summary>

A good explanation covers:

- $L = \lambda W$ with the example numbers: 10 per second times 3.2 seconds is 32 in flight (29.4 running plus about 2 waiting).
- A cap below L cannot keep up; at 64 and 128 the results were identical because the cap never binds.
- The cap and the cache budget must be sized together.
- Under overload the queue grows without bound; the scheduler only decides who suffers, so use queue limits, rejection with retry advice, or shedding.

</details>

<details><summary>Prompt: Explain goodput and how to benchmark a scheduler so the numbers mean something.</summary>

A good explanation covers:

- Goodput is the highest request rate at which a set share of requests (for example 90 percent) meet the objectives, per GPU.
- Peak throughput differed by 7 percent across settings in the simulation while goodput went from 0 to 11 per second.
- Open-loop arrivals at several fixed rates, realistic length mix, record the attainment at each, stop at the knee.
- Why a closed-loop generator hides collapse.

</details>

## Interview questions

<details><summary>Question: Static, dynamic and continuous batching: why did continuous win, and when is it not the best choice?</summary>

**Model answer.** Static batching holds a group until its longest request finishes, so short requests leave idle slots: in the lecture's example 44.7 percent of slot-passes were useful and the batch took 380 passes. Dynamic batching groups requests on the fly in the server and is usually worse than static but close to optimal when responses are short or uniform. Continuous batching re-decides every pass: freed slots are refilled at once, the example needed 250 passes and the mean request finished 2.6 times sooner. It wins for shared services with a stream of users. It is not best for offline jobs, where static batching avoids overhead and can have better throughput, nor at low request rates, where dynamic batching can be better (Databricks). Orca's selective batching and paged caches are what make it practical.

**Weak answer.** "Continuous batching is always faster." It is the usual best choice for a stream of users, and Databricks names the exceptions.

**Follow-up: How can one pass batch requests of different lengths without padding?** Selective batching: token-wise layers run on a packed (total tokens, hidden size) tensor; attention splits per request and uses that request's cache, with variable-length or paged kernels.

</details>

<details><summary>Question: What is chunked prefill, and what does it cost?</summary>

**Model answer.** It splits a long prompt into pieces and runs one piece per pass next to the decodes, under a token budget, decodes first. A 6,000-token prompt with 40 users decoding goes from one 322 ms pass to 13 passes of 27 ms under a budget of 512, so the stall the 40 users feel falls by 12 times, and the prompt finishes 8 percent later (348 ms against 322 ms). Costs: the prompt's own completion is later; small chunks lower GPU efficiency and re-read the cache of earlier chunks (Sarathi-Serve measured up to about 25 percent overhead at a budget of 512 on one setup, almost none at 2,048); and a token budget treats all tokens as equal when decode tokens with long contexts cost more.

**Weak answer.** "It makes prefill faster." The prefill work is the same, or slightly more; chunking changes who waits.

**Follow-up: Which budget would you pick?** Between the hardware's utilization plateau and the largest pass the inter-token target allows: target divided by time per token, checked by profiling. 937 tokens at 50 ms in the lecture's model, rounded down.

</details>

<details><summary>Question: A 6,000-token prompt arrives while 40 users decode. How many passes does it need and how long is the stall?</summary>

**Model answer.** It depends on the budget. Whole, it is one pass of $6040 \times 0.0533 = 322$ ms and the 40 users get nothing for that time. With a budget of 2,048, each pass carries the 40 decodes and 2,008 prompt tokens: 3 passes of 109 ms. With 512, 472 prompt tokens per pass: 13 passes of 27 ms. The stall each user feels is the pass time, 322, 109 or 27 ms; the prompt finishes after 322, 326 or 348 ms. The 13 passes carry 480 more tokens of work than one pass (decodes repeated), 25.6 ms, which is the price of smaller stalls.

**Weak answer.** "Divide 6,000 by the budget." The decodes take part of the budget, so the chunk is the budget minus 40.

**Follow-up: Decodes go first. How can that hurt a new request?** Every running decode takes one token of budget before any prefill, so with many users decoding little budget is left and a new prompt needs more passes.

</details>

<details><summary>Question: Choose a token budget for a p99 inter-token target of 50 ms.</summary>

**Model answer.** The budget bounds the pass, so the pass time is about budget times per-token cost once past the knee. In the lecture's model, 50 ms over 0.0533 ms is 937 tokens, including the decodes; round down for headroom, for example 512 (27 ms). On a real engine, profile passes of different token counts and take the largest that keeps the tail inside the target (Sarathi-Serve's method), because passes grow with context and attention. Check the budget against the hardware plateau: a budget too small underuses the GPU and re-reads earlier chunks' cache. Then verify under open-loop load.

**Weak answer.** Using the engine default (8,192) or a budget from a blog post. Defaults chase throughput, and 8,192 tokens is a 437 ms pass in this model.

**Follow-up: What does a larger budget buy?** Better time to first token for long prompts and better GPU use, at the price of longer passes.

</details>

<details><summary>Question: Swap or recompute on preemption? What is thrashing and how do you see it?</summary>

**Model answer.** When blocks run out the engine preempts the newest request, evicting all its blocks, and either swaps them to CPU memory or recomputes them with a prefill over the prompt plus tokens so far. Swapping looks cheaper on bandwidth arithmetic when the link is fast, but with small blocks it becomes many small transfers; vLLM's current default is recomputation. Thrashing is a loop: returning requests need blocks, which pushes the next newest out, so the GPU recomputes prefills and makes little decoding progress. You see it as `vllm:num_preemptions` rising with `vllm:kv_cache_usage_perc` near 100 percent and inter-token latency climbing. Remedies: more cache memory, a lower sequence cap or token budget, or more GPUs.

**Weak answer.** "Always preempt the oldest" or "the newest is always cheapest to redo." The paper's policy preempts the newest, which usually wastes least, but a newest request with a long prompt can be costly.

**Follow-up: When does loading from host memory beat recomputing?** When the link bandwidth exceeds bytes per token times the GPU's FLOP/s over $2P$: about 8 GB/s for the 8B model on an H100 at peak (lecture 2).

</details>

<details><summary>Question: FCFS, shortest-first, or priority? Give premium tenants priority without starving the rest, and protect light tenants from a heavy one.</summary>

**Model answer.** First-come-first-served is simple and starvation-free. Shortest-first cut the mean wait 3.5 times at overload in the simulation but doubled p99 and starved long prompts, so it is wrong if you have a tail objective. For premium tenants use priority classes (vLLM has a priority scheduling policy) with aging, so a request's priority improves as it waits and no class starves; cap the share premium traffic may take. To protect light tenants from a heavy one use a fair-share counter such as the Virtual Token Counter: count weighted input and output tokens served per tenant, schedule the smallest counter first, lift a returning tenant to the level of the others, which gives a bounded service difference and no idling. In my toy a light tenant's mean time to first token fell from 4.2 s to 0.18 s while the heavy tenant's rose from 4.5 to 4.9 s.

**Weak answer.** "Use priority queues." Without aging and limits they starve the rest, and they do not stop one tenant from flooding a class.

**Follow-up: Why not just rate-limit requests per tenant?** The fairness paper notes that request-rate limits waste capacity when there is spare room and give poor experience; a token-weighted counter uses the spare capacity and still contains a heavy tenant.

</details>

<details><summary>Question: What is goodput, and why is peak throughput the wrong benchmark? How do you load-test so the numbers mean something?</summary>

**Model answer.** Goodput is the highest request rate at which a set share (say 90 percent) of requests meet the latency objectives, per GPU (DistServe). Peak throughput counts tokens even when users are stalled: in the simulation, output throughput at 14 requests per second differed by only 7 percent across three scheduler settings, while goodput went from zero to 11 requests per second. To test: open-loop Poisson arrivals at several fixed rates, a realistic mix of prompt and output lengths, record time to first token and every inter-token gap, compute the share of requests inside the objectives at each rate, and report the highest rate that meets the goal; stop at the knee. A closed-loop generator keeps a fixed number of requests in flight and cannot show collapse.

**Weak answer.** "Tokens per second at maximum batch size." It says nothing about whether any user was served within the objectives.

**Follow-up: How do you use Little's law to size the cap?** Arrival rate times mean time in system gives requests in flight (10 per second times 3.2 s is about 32 in the example); set the cap above it with headroom and check the cache pool holds that many requests.

</details>

## Check yourself

<details><summary>A static batch of 4 requests needs 10, 10, 10, and 500 output tokens. What fraction of slot-passes is useful?</summary>The batch runs 500 passes with 4 slots, which is 2,000 slot-passes. Useful tokens are $10 + 10 + 10 + 500 = 530$. The fraction is $530 / 2000 = 26.5$ percent. Three slots idle for 490 passes each.</details>

<details><summary>What does a continuous-batching engine do between two consecutive passes?</summary>It removes requests that have finished or hit a stop condition, frees their cache blocks, and admits waiting requests as far as the sequence cap, token budget, and free blocks allow. Then it runs the next pass. The batch can change composition after every pass.</details>

<details><summary>The token budget is 1,000 tokens and 100 users are decoding. A new 5,000-token prompt arrives. How many passes does its prefill need, and how long is each pass in the lecture 1 model?</summary>Decodes take 100 tokens, leaving 900 for the prompt. $5000 / 900 = 5.6$, so 6 passes. A full pass has 1,000 tokens, and $1000 \times 0.0533 = 53$ ms. The 100 users see about 53 ms between tokens during that time.</details>

<details><summary>Decodes go first in the token budget. How can that make a new request's time to first token worse?</summary>Every running decode takes one token of budget before any prefill is scheduled. With many users decoding, little budget is left for new prompts, so a new request's prefill takes more passes. The policy protects inter-token latency at the cost of time to first token for newcomers.</details>

<details><summary>Ten requests per second arrive and each spends 2.5 seconds in the system on average. What does Little's law say, and what happens with a sequence cap of 20?</summary>$L = 10 \times 2.5 = 25$ requests are in flight on average. A cap of 20 is below that, so the queue grows without bound and time to first token climbs for the whole run, as with caps of 8 and 16 in the simulation.</details>

## References
