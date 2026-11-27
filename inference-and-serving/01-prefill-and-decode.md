---
format: 2
course: inference-and-serving
order: 1
slug: prefill-and-decode
title: Prefill and decode
promise: Estimate how long one generation takes from the prompt length and the output length on a stated GPU, and explain why serving many users at once is cheap per user only until the arithmetic or the cache catches up.
visibility: public
video: false
minutes: 48
objectives:
  - Explain why a prompt is processed in one parallel pass while output tokens are produced one pass at a time, and what the saved keys and values do and do not save.
  - Compute the time of a decode pass and of a prefill pass from model size, memory bandwidth and arithmetic rate, and find the knee for a real GPU and a given weight precision.
  - Estimate time to first token and total latency for a prompt length and an output length, and say how far above the estimate a measurement can sit (MBU and MFU).
  - Explain why one large prefill hurts other users, the two remedies (chunked prefill and disaggregation), and what decides which one pays.
  - Explain why more GPUs shorten latency less than in proportion, and read the two phases off an engine's metrics.
prerequisites: []
sources:
  - { id: GPT3, title: "Language Models are Few-Shot Learners", url: "https://arxiv.org/abs/2005.14165", used_for: "autoregressive decoder-only model; GPT-3 size (Table 2.1: 175B parameters, 96 layers, model dimension 12,288)" }
  - { id: PagedAttention, title: "Efficient Memory Management for Large Language Model Serving with PagedAttention", url: "https://arxiv.org/abs/2309.06180", used_for: "section 2.2 (prompt phase and autoregressive generation phase; memory-bound), section 2.3 (batching amortizes weight movement)" }
  - { id: vLLM, title: "vLLM documentation (stable; vLLM 0.34.0, released 16 November 2026, read 25 November 2026)", url: "https://docs.vllm.ai/en/stable/", used_for: "optimization page (chunked prefill on by default and decodes scheduled first, --enforce-eager), production metrics page (TTFT, inter-token latency, prefill and decode time metrics)" }
  - { id: vLLMGraphs, title: "vLLM design document: CUDA Graphs (stable, read 25 November 2026)", url: "https://docs.vllm.ai/en/stable/design/cuda_graphs/", used_for: "cudagraph_mode values; piecewise and full CUDA graphs; NONE for debugging" }
  - { id: HFGen, title: "Hugging Face Transformers: Generation strategies", url: "https://huggingface.co/docs/transformers/generation_strategies", used_for: "definitions of greedy search and sampling; the note that greedy search repeats itself on long outputs" }
  - { id: FlashAttention, title: "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness", url: "https://arxiv.org/abs/2205.14135", used_for: "section 2.1 (A100 memory bandwidth 1.5 to 2.0 TB/s; arithmetic intensity; compute-bound versus memory-bound)" }
  - { id: Sarathi, title: "SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked Prefills", url: "https://arxiv.org/abs/2308.16369", used_for: "abstract (prefill saturates compute at small batch sizes; decode has low utilization; chunked prefill)" }
  - { id: SarathiServe, title: "Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve (arXiv 2403.02310)", url: "https://arxiv.org/abs/2403.02310", used_for: "abstract (stall-free scheduling with chunked prefills; the authors' capacity gains over vLLM)" }
  - { id: DistServe, title: "DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving (arXiv 2401.09670)", url: "https://arxiv.org/abs/2401.09670", used_for: "abstract; definition of per-GPU goodput; chunked-prefill cost argument (section 2.3); KV transfer and node placement (sections 2 and 4); evaluation baselines (section 6); discussion of when disaggregation does not pay" }
  - { id: TensorRT, title: "NVIDIA TensorRT LLM documentation", url: "https://nvidia.github.io/TensorRT-LLM/", used_for: "Disaggregated Serving page, Motivation section (context and generation phases on the same or different GPUs)" }
  - { id: GPTQ, title: "GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers", url: "https://arxiv.org/abs/2210.17323", used_for: "section 5 and Table 6 (measured per-token latency of OPT-175B in FP16; matrix-vector products limited by memory bandwidth); Appendix A.2.2 (timing setup, layers split across GPUs, communication under 5 percent)" }
  - { id: Llama3, title: "The Llama 3 Herd of Models", url: "https://arxiv.org/abs/2407.21783", used_for: "Table 3 (the 8B model has 32 layers, model dimension 4,096, 32 attention heads, 8 key/value heads; the 70B model has 80 layers)" }
  - { id: ScalingBook, title: "How To Scale Your Model, Part 7: All About Transformer Inference (Austin et al., Google DeepMind, 4 February 2025)", url: "https://jax-ml.github.io/scaling-book/inference/", used_for: "critical batch size with the bits ratio (240 on TPU v5e, about 280 on H100); attention intensity ST/(S+T); the step-time lower bound; model sharding in generation; disaggregation and the specialization argument; the cost of an O(n) versus O(n^2) cache" }
  - { id: DBBlog, title: "LLM Inference Performance Engineering: Best Practices (Databricks and MosaicML, 12 October 2023)", url: "https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices", used_for: "TTFT, TPOT and the latency formula; Model Bandwidth Utilization; Table 1 (time to first token against tensor-parallel degree); Figures 2 to 5 (MBU and latency against GPU count)" }
  - { id: PaLM, title: "PaLM: Scaling Language Modeling with Pathways (arXiv 2204.02311)", url: "https://arxiv.org/abs/2204.02311", used_for: "section 4.1 and Appendix B (definition of model FLOPs utilization)" }
  - { id: NvidiaA100, title: "NVIDIA A100 Tensor Core GPU product page (read 25 November 2026)", url: "https://www.nvidia.com/en-us/data-center/a100/", used_for: "A100 80GB SXM: 2,039 GB/s HBM2e; BF16 312 TFLOPS dense (624 with sparsity); INT8 624 TOPS dense" }
  - { id: NvidiaH100, title: "NVIDIA H100 GPU product page (read 25 November 2026)", url: "https://www.nvidia.com/en-us/data-center/h100/", used_for: "H100 SXM: 80 GB, 3.35 TB/s; BF16 1,979 TFLOPS with sparsity; FP8 3,958 TFLOPS with sparsity; NVLink 900 GB/s; PCIe Gen5 128 GB/s" }
  - { id: NvidiaH100WP, title: "NVIDIA H100 Tensor Core GPU Architecture whitepaper (V1.04)", url: "https://resources.nvidia.com/en-us-hopper-architecture/nvidia-h100-tensor-c", used_for: "Table 1 and compute summary: H100 SXM5 BF16 Tensor Core 989.4 TFLOPS dense and 1,978.9 with sparsity; A100 312 and 624" }
  - { id: NvidiaH200, title: "NVIDIA H200 GPU product page (read 25 November 2026)", url: "https://www.nvidia.com/en-us/data-center/h200/", used_for: "H200 SXM: 141 GB HBM3e at 4.8 TB/s; same Tensor Core rates as H100" }
  - { id: NvidiaDGXB200, title: "NVIDIA DGX B200 page (read 25 November 2026)", url: "https://www.nvidia.com/en-us/data-center/dgx-b200/", used_for: "eight GPUs, 1,440 GB and 64 TB/s HBM3e in total; FP8 72 PFLOPS shown in sparse, dense half; 400 Gb/s networking" }
  - { id: PyTorchGraphs, title: "Accelerating PyTorch with CUDA Graphs (PyTorch blog)", url: "https://pytorch.org/blog/accelerating-pytorch-with-cuda-graphs/", used_for: "what a CUDA graph is; launch overhead and why graphs remove it; fixed shapes" }
  - { id: PK, title: "Pollaczek-Khinchine formula (Wikipedia)", url: "https://en.wikipedia.org/wiki/Pollaczek%E2%80%93Khinchine_formula", used_for: "the name and statement of the mean-waiting-time result for a single queue with Poisson arrivals and general service times" }
checked: 2026-11-25
---

## In brief

You type a question. The first word of the answer takes a moment to appear, and then words stream at a steady pace. Why does it behave like this?

Think of a librarian who answers every question from one enormous reference book. The book is so heavy that fetching it from the far shelf takes much longer than reading the line she needs.

First she reads your whole question. Every word is already on the page, so she takes it all in at once. That part is quick. Then she writes the answer, one word at a time, because each word depends on the one before it. For every word she walks to the far shelf and brings the whole book back. The walk takes far longer than the thinking.

Now the useful part. If ten people ask questions at the same moment, she fetches the book once and answers all ten while it sits open on her desk. Nobody waits much longer, and she serves ten times as many people. This is why one machine can serve many users at once.

The analogy explains three things you may have noticed. The first word comes after a pause, and then words arrive at a steady pace. A lone answer word costs far more time than a question word. And a busy server is not always slower than a quiet one.

It breaks in two places. A librarian opens the book to the page she needs. A language model has no index: to produce one word it uses every number it has learned, so the whole book travels every time. And her desk is not unlimited. Each conversation adds notes she must keep on it, which is the next lecture, and each extra reader also adds arithmetic. Past some number of readers the free ride ends. This lecture finds that number for real GPUs, and shows how far a real measurement sits from the tidy estimate.

## 1. Two phases of one request

A decoder-only model such as GPT-3 is **autoregressive**: it predicts each token given all the tokens before it [GPT3]. Output generation cannot be parallel across positions, because token 101 does not exist until token 100 has been chosen. The prompt is different. Every prompt token is already known, so the model can process all of them together.

The serving literature names the two phases the prompt phase and the autoregressive generation phase [PagedAttention]. This course uses the common short names. In **prefill**, the model reads the whole prompt in one parallel pass and produces the first output token. In **decode**, it produces each later token in its own pass.

![[diagram: 01-prefill-decode-timeline | One request drawn to scale: a single short prefill pass, then 199 decode passes that take about 30 times longer in total.]]

Prefill ends when the model has a probability distribution for the first output token. Along the way it also saves two vectors for every prompt token, called the key and the value. The next lecture covers that store, and `how-language-models-work/03` explains why attention needs those two vectors. Decode then repeats one loop: feed in the latest token, compute its key and value, look at all the saved ones, and pick the next token. The loop stops at an end-of-sequence token or a length limit.

Two latencies fall out of this. **Time to first token** (TTFT) is the wait before output starts: queueing plus the prefill. **Time per output token** (TPOT, also called inter-token latency) is the length of one decode pass. Together they give the whole latency: roughly TTFT plus TPOT times the number of tokens that follow [DBBlog]. Picking the token is a separate rule: greedy search takes the most likely token, and sampling draws from the distribution [HFGen].

### The first token belongs to prefill

The prefill pass samples the first output token from the last prompt position. So an output of $n$ tokens needs one prefill and $n - 1$ decode passes. Implementations differ on whether a "time per output token" statistic includes that first token or starts after it. vLLM reports two different quantities: a per-request time per output token, and a histogram of inter-token gaps [vLLM]. Under stalls they diverge. A request that streams ten tokens quickly, freezes for two seconds, and then finishes will have an average that looks fine and a gap histogram that does not. When you compare numbers between engines or vendors, check what they measure.

Caches add a second source of confusion. With prefix caching on, part of the prompt does not need computing. The vLLM metrics separate the tokens computed in prefill from cached tokens [vLLM]. A prefill time measured on a cache hit is not the cost of prefill for that prompt length.

## 2. The generation loop in code, and what the cache saves

Here is a complete toy language model: one layer, one attention head, 16-dimensional vectors, random weights. It has no training, so its text is meaningless, but its control flow is exactly the loop of a real server. The first function recomputes everything for every new token. The second does one prefill and then appends one row per step. Both count two kinds of work: how many key and value projections they compute, and how many scores they compute (one score per saved key, for the newest query).

```python
import numpy as np

rng = np.random.default_rng(0)
V, D = 50, 16                       # vocabulary size, model width
E  = rng.normal(0, 0.5, (V, D))     # token embeddings
Wq, Wk, Wv = (rng.normal(0, 0.5, (D, D)) for _ in range(3))
Wo = rng.normal(0, 0.5, (D, V))     # projection to logits

def attend(q, K, V_):
    s = K @ q / np.sqrt(D)          # one score per saved position
    w = np.exp(s - s.max()); w /= w.sum()
    return w @ V_

def generate_no_cache(prompt, n_new):
    toks, projections, score_reads = list(prompt), 0, 0
    for _ in range(n_new):
        X = E[toks]
        K, V_ = X @ Wk, X @ Wv                  # re-project every token, every step
        projections += len(toks)
        score_reads += len(toks)                # one score per key, for the last query
        q = X[-1] @ Wq
        toks.append(int(np.argmax(attend(q, K, V_) @ Wo)))
    return toks, projections, score_reads

def generate_cached(prompt, n_new):
    X = E[prompt]
    K, V_ = X @ Wk, X @ Wv                      # PREFILL: all prompt tokens at once
    projections, score_reads, toks = len(prompt), len(prompt), list(prompt)
    toks.append(int(np.argmax(attend(X[-1] @ Wq, K, V_) @ Wo)))
    for _ in range(n_new - 1):                  # DECODE: one token per pass
        x = E[toks[-1]]
        K = np.vstack([K, x @ Wk]); V_ = np.vstack([V_, x @ Wv])
        projections += 1
        score_reads += len(K)                   # the new query still reads every saved key
        toks.append(int(np.argmax(attend(x @ Wq, K, V_) @ Wo)))
    return toks, projections, score_reads

prompt = [3, 14, 15, 9, 2, 6, 5, 35]
a, pa, sa = generate_no_cache(prompt, 12)
b, pb, sb = generate_cached(prompt, 12)
print(a == b, pa, pb, sa, sb)    # True 162 19 162 162
```

The outputs match exactly. The no-cache version projected 162 token vectors into keys and values. The cached version projected 19: the 8 prompt tokens once in prefill, then 11 single tokens. The no-cache count is $8 + 9 + \dots + 19$, which grows with the square of the length. The cached count grows linearly. That is the saving, and the price is memory.

Look at the last two numbers, though. Both versions computed 162 scores. The cache saved the projections but not the reads: each decode pass still looks at every earlier key and value, so the total attention work over a generation still grows with the square of the length. The statement "the cache turns quadratic work into linear work" is true of the projections only. [ScalingBook] states the precise version: with the cache, generating $n$ tokens costs $O(n)$ in the feed-forward layers and $O(n^2)$ in attention, against $O(n^2)$ and $O(n^3)$ without it.

The toy hides one part of that. It has a single layer and needs only token embeddings, so the work it repeats without a cache is just the projections. A real network has many layers, and layer 2 needs layer 1's output at every earlier position. Without a cache, each new token would push the whole prefix through every layer again. With it, each layer keeps the keys and values of every earlier position, and a new token only computes its own row.

![[diagram: 01-decode-loop | One prefill pass fills the cache, then the decode loop runs once per output token until a stop condition.]]

The loop also shows why generation is not inference over a fixed input: the sequence is both the output and the next input.

### Sampling lives inside the loop, and greedy repeats

The line `np.argmax(...)` is greedy search. The Hugging Face documentation defines greedy search as selecting the most likely token at each step, and notes that it "breaks down when generating longer sequences because it begins to repeat itself" [HFGen]. The toy model shows the effect. Its 12 generated tokens are:

```
20, 20, 20, 34, 34, 34, 34, 34, 34, 34, 46, 34
```

Sampling replaces `argmax` with a draw from the distribution. For the serving cost this changes nothing: the pass is the same and only the last step differs. Sampling does change one thing for servers. Requests that ask for several samples, or for beam search, share their prompt, which is why the paged cache of the next lecture supports sharing.

## 3. Why decode is slow: the weights travel

One decode pass sends one token through every layer. In each layer, a weight matrix multiplies a vector. That operation uses each weight exactly once: one multiply and one add. To use a weight, the GPU must first move it from its main memory, called HBM, to the math units. An 8-billion-parameter model stored in 16-bit numbers occupies 16 GB. Every decode pass moves 16 GB.

![[diagram: 01-decode-step-memory | One decode step reads all 16 GB of weights from memory to do about 16 GFLOP of math, so the memory read sets the time.]]

The FlashAttention paper gives an A100 40 to 80 GB of HBM at 1.5 to 2.0 TB/s [FlashAttention]. NVIDIA lists 2,039 GB/s for the 80 GB SXM version [NvidiaA100]. This lecture uses 2 TB/s, a round number. Then:

$$t_{\text{read}} = \frac{16\ \text{GB}}{2\ \text{TB/s}} = 8\ \text{ms}$$

That is a floor. One request, alone on this GPU, cannot decode faster than about 125 tokens per second, however powerful the arithmetic units are. The serving paper says the same: the generation phase "severely underutilizes GPU computation and becomes memory-bound" [PagedAttention].

## 4. Arithmetic intensity and the knee

**Arithmetic intensity** is the number of arithmetic operations done per byte moved from memory [FlashAttention]. An operation is **memory-bound** when the time to move data dominates, and **compute-bound** when the time to do arithmetic dominates. The hardware has its own balance point: peak arithmetic rate divided by memory bandwidth. This lecture assumes 300 TFLOP/s, which gives $300 \times 10^{12} / 2 \times 10^{12} = 150$ operations per byte.

Now count what a pass does. Let $T$ be the number of tokens in the pass. Each weight is 2 bytes. Each token uses that weight for 2 operations, one multiply and one add. So the pass does $2T$ operations per 2 bytes of weight: an intensity of $T$ operations per byte. Break-even is at $T = 150$ tokens. This is the **knee** of the curve.

- Below 150 tokens, the pass takes about 8 ms, no matter how few tokens it has.
- Above 150 tokens, it takes $2 \cdot P \cdot T / F$, where $P$ is the parameter count and $F$ the arithmetic rate. It grows in proportion to $T$.

![[diagram: 01-step-time-vs-batch | Time for one forward pass is flat at 8 ms up to about 150 tokens, then grows in a straight line.]]

This is the whole difference between the two phases. A 1,000-token prompt is a pass with $T = 1000$, far to the right of the knee: compute-bound, 53 ms. A decode pass has $T = 1$, far to the left: memory-bound, 8 ms. Per token, that is 53 microseconds for a prompt token and 8 milliseconds for a lone output token. A lone output token takes 150 times as long as a prompt token. That ratio is for a decode pass that carries one token. Section 7 shows how fast it falls when other requests share the pass.

In code, with the same assumptions:

```python
def step_ms(tokens, params=8e9, bw=2e12, flops=300e12):
    t_read = 2 * params / bw                 # all weights, 16-bit
    t_math = 2 * params * tokens / flops
    return 1e3 * max(t_read, t_math)

print(step_ms(1), step_ms(64), step_ms(150), step_ms(1000))
# 8.0 8.0 8.0 53.33...
```

## 5. Real GPUs: where the knee really is

The knee of 150 belongs to the assumed hardware, not to physics. Here is the general rule. A weight matrix of $D \times F$ numbers, stored in $b_w$ bits each, moves $b_w DF / 8$ bytes and does $2BDF$ operations for $B$ tokens. It is compute-bound when

$$B \;\ge\; B_{\text{crit}} = \frac{C}{W} \cdot \frac{b_w}{16}$$

where $C$ is the peak rate of the arithmetic actually used and $W$ is the memory bandwidth. With 16-bit weights, $B_{\text{crit}} = C / W$, the hardware balance point of the last section. This is the form in [ScalingBook], which writes the factor as a ratio of bits per parameter to bits per activation. Its own numbers check the formula: on a TPU v5e, $C / W = 1.97 \times 10^{14} / 8.2 \times 10^{11} = 240$ tokens; with 8-bit weights and 16-bit math the knee halves to 120; with 8-bit weights and 8-bit math, which doubles the math rate to 400 TOPS/s, it returns to about 240. That last case matters. Quantizing only the weights lowers the knee, so the GPU saturates at smaller batches. Quantizing the math as well undoes the gain.

NVIDIA's product pages list the Tensor Core rates "with sparsity". Dense rates are half of those figures, and the A100 and H100 whitepaper numbers confirm it (312 against 624 TFLOPS for A100 BF16; 989.4 against 1,978.9 for H100) [NvidiaH100WP]. This code uses the dense numbers:

```python
GPUS = {  # HBM TB/s, dense 16-bit TFLOP/s, dense 8-bit TFLOP/s (NVIDIA pages, read 25 Nov 2026)
    "A100 80GB SXM": (2.039, 312, 624),
    "H100 SXM":      (3.35,  989, 1979),
    "H200 SXM":      (4.8,   989, 1979),
}
def knee(bw_tbs, tflops, weight_bits=16):
    return tflops / bw_tbs * weight_bits / 16     # tokens per pass at which a weight matmul turns compute-bound

print(f"{'GPU':14} {'C/W':>5} {'W16 A16':>8} {'W8 A16':>7} {'W8 A8':>6}")
for name, (bw, bf16, int8) in GPUS.items():
    print(f"{name:14} {bf16/bw:5.0f} {knee(bw, bf16):8.0f} {knee(bw, bf16, 8):7.0f} {knee(bw, int8, 8):6.0f}")
```

```
GPU              C/W  W16 A16  W8 A16  W8 A8
A100 80GB SXM    153      153      77    153
H100 SXM         295      295     148    295
H200 SXM         206      206     103    206
```

![[diagram: 01-gpu-knees | The knee for three GPUs and three precisions, from the vendor's dense rates. The dashed line is the 150 tokens this lecture assumes.]]

Three things follow. First, the lecture's assumed GPU (2 TB/s, 300 TFLOP/s) has the balance of an A100; an H100 sits near 295. [ScalingBook] says "about 280" for the H100. The two agree to within 5 percent, and this lecture uses the datasheet figures it computed itself. Second, faster memory lowers the knee: the H200 has the same arithmetic as the H100 and 43 percent more bandwidth, so its knee is lower. Third, the knee is a number of tokens in one pass, and in decode that means concurrent requests. [ScalingBook] points out how large that is: a batch of 240 means 240 requests generating at once and 240 separate caches. For a newer part, DGX B200 lists 64 TB/s of HBM bandwidth for eight GPUs (8 TB/s each) and 72 PFLOPS of FP8 "shown in sparse", so 4.5 PFLOP/s dense per GPU [NvidiaDGXB200]. For 8-bit weights and 8-bit math that gives a knee of $4500 / 8 \times 8/16 = 281$. The page does not list a 16-bit rate, so I give only that case.

Two caveats keep the formula honest. It counts only the weight matrix; attention over the saved keys and values never reaches the knee, because every request brings its own cache. [ScalingBook] derives that, and lecture 4 repeats it. And it drops the activation bytes. The exact intensity of a $B \times D$ by $D \times F$ product is $2BDF / (2BD + 2DF + 2BF)$, and the dropped terms matter once $B$ is no longer small next to $D$ and $F$:

```python
def exact_intensity(B, D, F):                 # FLOPs per byte moved, 16-bit, one D x F weight matrix
    return 2 * B * D * F / (2 * B * D + 2 * D * F + 2 * B * F)

D, F, alpha = 4096, 14336, 295                # Llama 3 8B shapes; H100 C/W
for B in (1, 64, 295, 1024, 4096):
    print(B, round(exact_intensity(B, D, F), 1), "against the approximation", B)
print("exact knee:", round(alpha / (1 - alpha * (1 / D + 1 / F))))
```

```
1 1.0 against the approximation 1
64 62.7 against the approximation 64
295 270.0 against the approximation 295
1024 774.9 against the approximation 1024
4096 1792.0 against the approximation 4096
exact knee: 325
```

At small batches the approximation is excellent. Near the knee it is about 10 percent off, and the exact knee for these shapes on an H100 is 325 tokens, not 295. Read the knee as a region, not a line.

## 6. How far from the floor: the step model and MBU

The model of section 4 says $t = \max(t_{\text{read}}, t_{\text{math}})$. It has three known gaps.

- **Attention over the cache is missing.** Each decode pass also reads every saved key and value of every request in the batch. That traffic grows with batch size times context length: minor at small batches, and above the weight traffic at large batches and long contexts. [ScalingBook] writes the general bound as the cache traffic plus the larger of the weight read and the weight arithmetic. Lecture 2 gives the break-even point.
- **Reads and math overlap only partly.** The `max` assumes perfect overlap. A real kernel lands between the `max` and the sum, so near the knee, where both are 8 ms, the true time can be up to 16 ms.
- **Fixed costs exist.** A pass is thousands of small GPU operations, and the CPU must launch each one.

### What a CUDA graph is

A CPU-side framework submits each GPU operation separately. When the operations are tiny, as in a decode pass at small batch, each takes a few microseconds and the submission latency becomes the limit: the GPU finishes one kernel before the CPU has launched the next, and gaps appear [PyTorchGraphs]. A **CUDA graph** records a sequence of kernels once and replays it with one launch call. Replay "sacrifices the dynamic flexibility of typical eager execution in exchange for greatly reduced CPU overhead": shapes and memory addresses are fixed, so you refill the input memory and replay [PyTorchGraphs]. vLLM captures graphs by default; `--enforce-eager` skips them "at the cost of steady-state decode performance", with no number given [vLLM]. Its design document lists the modes (`NONE` "good for debugging", `PIECEWISE`, `FULL`, and combinations) and captures separate graphs for uniform decode batches and mixed batches [vLLMGraphs]. If you see `--enforce-eager` in a production configuration, ask why.

### MBU and MFU

The practical use of the step model is as a yardstick: compute the floor for your model and hardware, then compare a measured pass with it. Databricks named that ratio **Model Bandwidth Utilization** (MBU): the achieved memory bandwidth (model size plus cache bytes read per step, over the time per output token) as a fraction of peak bandwidth [DBBlog]. Their example: a 7B model in 16-bit numbers at 14 ms per token moves 14 GB in 14 ms, 1 TB/s, which on a 2 TB/s machine is an MBU of 50 percent. Its twin for the compute-bound regime is **Model FLOPs Utilization** (MFU), the observed throughput as a fraction of the throughput at peak FLOP/s, introduced in the PaLM paper [PaLM].

```python
def mbu(weight_bytes, kv_bytes, tpot_s, peak_bw):
    return (weight_bytes + kv_bytes) / tpot_s / peak_bw

print(f"{mbu(16.06e9, 0.13e9, 0.009, 3.35e12):.0%}")   # 54%: a made-up 9 ms/token for an 8B model on an H100
```

Real measurements show the size of the gap:

- **A 175B model across five A100s.** The GPTQ paper measured 230 ms per token in FP16 at batch size 1 [GPTQ]. The weights are 350 GB. Its setup puts chunks of consecutive layers on different GPUs, run one after another, and it reports communication under 5 percent of the runtime. The floor at 2 TB/s is $350 / 2000 = 175$ ms, so the measurement is 1.31 times the floor. The paper does not break the rest down.
- **Databricks' own figures.** At batch size 1 they report an MBU of about 55 percent on four A100-40GB and 60 percent on two H100-80GB [DBBlog].
- **A prefill.** Their Table 1 gives 154 ms time to first token for a 512-token prompt on Llama 2 70B across four A100-40GB. The arithmetic floor at peak is $2 \times 69 \times 10^9 \times 512 / (4 \times 312 \times 10^{12}) = 57$ ms, so by my calculation 37 percent of peak; the source does not break the difference down.
- **Real code on a CPU.** This is my measurement: GPT-2 small (124.4 million parameters) in PyTorch and `transformers`, in 32-bit numbers. It measures this machine's bandwidth and matrix-multiply speed, then times passes of $T$ tokens, best of seven runs, because other programs only ever slow a run down.

```python
import time, torch
from transformers import GPT2LMHeadModel

torch.manual_seed(0)
model = GPT2LMHeadModel.from_pretrained("gpt2").eval()          # 124.4M parameters in 32-bit floats
weight_bytes = sum(p.numel() * p.element_size() for p in model.parameters())

def best_s(fn, reps=7):
    fn(); fn()                                                  # two warm-up calls
    times = []
    for _ in range(reps):
        t0 = time.perf_counter(); fn(); times.append(time.perf_counter() - t0)
    return min(times)

big = torch.empty(128 * 1024 * 1024).normal_()                  # 512 MB
bandwidth = big.numel() * 4 / best_s(big.sum)                   # bytes per second, read only
a, b = torch.randn(2048, 2048), torch.randn(2048, 2048)
peak = 2 * 2048 ** 3 / best_s(lambda: a @ b)                    # FLOP/s of one large matmul
print(f"weights {weight_bytes/1e6:.0f} MB, bandwidth {bandwidth/1e9:.0f} GB/s, matmul {peak/1e9:.0f} GFLOP/s")
print(f"bandwidth floor for one pass {1e3*weight_bytes/bandwidth:.1f} ms; knee (2 x C/W, 4-byte weights) {2*peak/bandwidth:.0f} tokens")

with torch.inference_mode():
    for T in (1, 4, 16, 64, 256, 1024):
        ids = torch.randint(0, 50257, (1, T))
        ms = 1e3 * best_s(lambda: model(ids, use_cache=False, logits_to_keep=1))
        print(f"{T:5d} tokens in one pass: {ms:7.1f} ms   {ms/T:6.2f} ms per token")
```

```
weights 498 MB, bandwidth 49 GB/s, matmul 334 GFLOP/s
bandwidth floor for one pass 10.2 ms; knee (2 x C/W, 4-byte weights) 14 tokens
    1 tokens in one pass:    31.5 ms    31.48 ms per token
    4 tokens in one pass:    50.2 ms    12.54 ms per token
   16 tokens in one pass:    64.3 ms     4.02 ms per token
   64 tokens in one pass:   122.2 ms     1.91 ms per token
  256 tokens in one pass:   256.1 ms     1.00 ms per token
 1024 tokens in one pass:  1008.0 ms     0.98 ms per token
```

*One machine's run, 6 threads, on a PC that was also running other jobs. A second run gave 41 ms for one token, and earlier runs on a busier machine were two to six times slower, so look at the shape, not the digits.* The pass for one token takes 3 times the bandwidth floor (an MBU near a third). The cause here is the framework's many small operations on a small model. Four tokens cost 1.6 times one token, not four times. The cost per token then falls until about 256 tokens and levels off near 1 ms, close to the matrix-multiply rate. The formula predicted a knee near 14 tokens. The curve is the one in section 4 with different units: weights are read once per pass, so extra tokens are nearly free until the arithmetic catches up.

My rule of thumb, not a sourced threshold: a decode pass within about 1.3 times the floor, as in the GPTQ measurement, is unsurprising; a ratio of 3 or more is the point to start an investigation. The model cannot say which cause. The likely ones, in the order I would check: the engine running without CUDA graphs; a small model, or a tensor-parallel degree so wide that each GPU reads small chunks (Databricks saw MBU fall as shards shrank); a batch whose cache traffic dominates; and hardware differences, since Databricks saw a 2-times latency gap between two clouds' 8-GPU A100 servers [DBBlog].

## 7. Batching decode, and where it stops being free

Decode is serial inside one request. But two different requests do not depend on each other. If a server decodes 64 requests together, one pass carries 64 tokens, one from each request, and the weights are read once for all of them. The serving paper states the principle: because requests share the same weights, the cost of moving weights is amortized over the batch [PagedAttention].

A pass with 64 tokens still takes about 8 ms on the assumed GPU. Every user sees the same speed, and the GPU delivers 64 times as many tokens per second: 125 tokens per second for one user, 8,000 in total. This is the librarian opening the book once for ten readers.

Four things end the free ride.

- **The arithmetic.** At the knee of the real GPU (about 150 to 300 concurrent tokens, section 5) the pass starts to grow with the batch. Beyond it, the per-token cost stops falling. On the assumed GPU a decode token costs $8 / 150 = 53$ microseconds at the knee, the same as a prompt token.
- **The cache.** Each request brings its own keys and values, which must be read in every pass. That traffic grows with batch size, so it limits batch size in practice. Lecture 2 puts numbers on it: at a batch of 32 and 8,192 tokens it can triple the step time.
- **Small models.** When the weights are small, the fixed costs of section 6 become a large share, and the bandwidth model no longer explains the time.
- **Models that use only some of their weights per token.** The weight traffic of a pass depends on which parts the batch touches. [ScalingBook] works one case: with $E$ experts of which $k$ run per token, the knee grows by $E/k$, because there are $E/k$ times more weights per FLOP. For $E = 16$ and $k = 2$ on a TPU v5e that is $240 \times 8 = 1920$ tokens. The course covers these models in `new-architectures-test-time-reasoning`; this lecture's arithmetic does not apply to them unchanged.

Now the ratio from section 4 can be stated properly. A lone decode token costs 150 times a prompt token on the assumed GPU. At a batch of 64 it costs $8 / 64 = 0.125$ ms against 0.053 ms for a prompt token, about 2.3 times. At the knee it is 1 times. So "output tokens cost far more than input tokens" has a physical range of 1 to 150 times, set by how full the decode batches are, and the cache traffic pushes it up again. A learner who quotes 150 as the cost ratio will be corrected. Prices are a commercial decision on top of this physics; `agent-systems/04` covers them.

## 8. What prefill really costs

The Worked example charges prefill $2 \cdot P \cdot T$ operations for a prompt of $T$ tokens, counting only the weights. Attention adds more. Each query token is scored against every earlier token, which costs about $4 \cdot T^2 \cdot d$ operations per layer for the scores and the weighted sum, ignoring the saving from the causal mask. Take the shape of Llama 3 8B: 32 layers and model dimension 4,096 [Llama3]. Then attention costs $32 \times 4 \times T^2 \times 4096$ operations, against $16 \times 10^9 \times T$ for the weights:

```python
L, d, P = 32, 4096, 8e9
for T in (1_000, 8_000, 32_000):
    weights, attention = 2 * P * T, L * 4 * T * T * d
    print(T, weights / 1e12, round(attention / 1e12, 2), round(100 * attention / weights, 1))
# 1000   16.0   0.52   3.3
# 8000   128.0  33.55  26.2
# 32000  512.0  536.87 104.9
```

At 1,000 tokens attention is 3 percent of the work, and the linear model is fine. At 8,000 it is 26 percent. The two are equal at $T = 2P / (4Ld) \approx 30{,}500$ tokens. So prefill time is linear for short prompts and turns quadratic for long ones. This is the cost that the attention kernels of lecture 4 attack. [ScalingBook] adds why prefill attention is easy to keep busy: for $T$ query tokens attending to $S$ cached keys, the intensity of attention is $ST/(S+T)$. For prefill ($S = T$) that is $T/2$, and for decode ($T = 1$) it is about 1. Prefill attention is compute-bound for any reasonable length, and decode attention is memory-bound whatever you do.

Short prompts have a mirror-image caveat. A prompt under the knee is also memory-bound: a 20-token prompt takes about as long as a 150-token one on the assumed GPU. "Prefill is compute-bound" is true for long prompts only.

## 9. Predicting one request's latency

For a single request, a first-order estimate is:

$$t_{\text{total}} \approx t_{\text{prefill}}(\text{prompt}) + (\text{output} - 1) \times t_{\text{decode}}$$

The first output token comes from the prefill pass, so decode runs for one fewer pass than the output length. Three consequences follow.

1. **Output length dominates.** A response of a few hundred tokens spends most of its life in decode. Databricks gives the same rule from measurement: adding 512 input tokens costs less latency than producing 8 more output tokens in their MPT models [DBBlog].
2. **Prompt length is cheap per token but not free.** A 4,000-token prompt is about 213 ms of prefill before any output appears, and long prompts also need memory for their cache.
3. **The phases fight each other.** Section 10.

The Worked example below runs the estimate with real numbers. The estimate is a best case. It leaves out queueing (section 11), fixed costs and the cache traffic (section 6), and it uses a peak arithmetic rate that no real kernel reaches.

## 10. When the phases interfere: chunked prefill and disaggregation

Suppose one pass contains a 4,000-token prompt plus 40 single-token decodes from other users. The pass has 4,040 tokens, so it is compute-bound:

$$\frac{4040 \times 16\ \text{GFLOP}}{300\ \text{TFLOP/s}} = 215.5\ \text{ms}$$

Those 40 users normally wait 8 ms between tokens. This pass makes them wait 215 ms, 27 times longer, and the stall shows as a stutter in their streams. Sarathi describes the two phases as prefill saturating the GPU's compute at small batch sizes and decode using it poorly [Sarathi]. TensorRT LLM's documentation notes the same interference [TensorRT]. There are two remedies.

![[diagram: 01-prefill-interference | The same 4,000-token prompt arriving while 40 users decode, under three policies. One big pass stalls every stream. Chunked prefill spreads the prompt over nine passes. Separate GPUs keep the decode rhythm but must move the keys and values.]]

### Chunked prefill

**Chunked prefill** splits the prompt into pieces and puts one piece in each pass, alongside the decodes. The vLLM documentation says chunked prefill is on by default in its current engine whenever possible, and that the scheduler batches all pending decodes before it schedules prefill work [vLLM]. Sarathi-Serve, the 2024 follow-up of the idea, adds "stall-free" scheduling, which adds new requests to a batch without pausing ongoing decodes, and reports, on its own benchmarks, 2.6 times higher serving capacity than vLLM for Mistral-7B on one A100 and up to 3.7 times for Yi-34B on two [SarathiServe]. Lecture 3 works through the token-budget arithmetic.

Chunking has a cost. DistServe's authors argue that the chunk size cannot be tuned away: a chunk much smaller than the size that saturates the GPU makes the prefill itself slower, and a chunk large enough to saturate it leaves little room in the batch for decodes to ride along. They also point out that each later chunk must reload the keys and values of all earlier chunks, so a prompt split into $N$ chunks reads $O(N^2)$ chunks of cache against $O(N)$ without chunking [DistServe].

### Disaggregation

The other remedy is **disaggregated serving**: run prefill on some GPUs and decode on others. TensorRT LLM's documentation gives the motivation. When both phases share a GPU, context processing delays token generation and raises token-to-token latency, and one hardware and parallelism configuration must serve both phases even though their needs differ [TensorRT]. [ScalingBook] adds the specialization point: decode wants more model sharding than prefill, and a prefill server holds no keys and values except the one prompt it is processing, which leaves its memory free for caching. DistServe defines the target as **goodput**: "the maximum request rate that can be served adhering to the SLO attainment goal (say, 90%) for each GPU provisioned", and reports, on its own tests, serving 7.4 times more requests or meeting a 12.6 times tighter latency objective than the baselines it compared with [DistServe]. Those baselines were vLLM and DeepSpeed-MII, which uses chunked prefill [DistServe].

The price is moving the keys and values from the prefill GPU to the decode GPU after every prompt. How long that takes depends on the link:

```python
kv = 131_072 * 4000       # Llama 3 8B: 131,072 bytes of keys and values per token (lecture 2), 4,000-token prompt
for link, gb_s in (("NVLink, as listed for H100 (900 GB/s)", 900), ("PCIe Gen5 (128 GB/s)", 128),
                   ("400 Gb/s InfiniBand (50 GB/s)", 50), ("25 Gb/s Ethernet (3.1 GB/s)", 25 / 8)):
    print(f"{link:40} {1e3 * kv / (gb_s * 1e9):7.1f} ms")
print(f"prefill of that prompt at peak on an H100: {1e3 * 2 * 8.03e9 * 4000 / 989e12:.0f} ms; keys and values: {kv / 1e6:.0f} MB")
```

```
NVLink, as listed for H100 (900 GB/s)       0.6 ms
PCIe Gen5 (128 GB/s)                        4.1 ms
400 Gb/s InfiniBand (50 GB/s)              10.5 ms
25 Gb/s Ethernet (3.1 GB/s)               167.8 ms
prefill of that prompt at peak on an H100: 65 ms; keys and values: 524 MB
```

These are best-case link times for 524 MB. Over a fast interconnect the transfer is small against the prefill. Over a slow cross-node link it costs as much as the prefill itself. DistServe's testbed had 25 Gb/s between nodes, so it placed the two phases on the same node and moved the keys and values over NVLink; it reports that over 95 percent of requests saw a transfer delay under 30 ms [DistServe]. The link is part of the design.

### What decides

DistServe's own discussion lists when disaggregation pays less: offline jobs that only need throughput, where chunked prefill can keep every batch at the compute-bound size; and setups with one or a few GPUs, where there is little room to choose a different configuration for each phase. It says that longer contexts make it more attractive, because the transfer grows linearly with the prompt and the prefill compute grows faster [DistServe]. So: chunked prefill when GPUs are few or the job is throughput-first; disaggregation when latency objectives are tight on both TTFT and TPOT, the model is large enough for each phase to want its own sharding, and the link between the phases is fast. These are the authors' arguments, and the limits section says what I could not check.

## 11. Time to first token is a queueing problem

Prefill time is only part of the wait. Requests arrive at random, and a request that arrives while the GPU is busy waits. Model the GPU as serving prefills one at a time, 53.3 ms each, with Poisson arrivals: arrivals at random, independent of each other, at a fixed average rate. This ignores decode work, so it gives a lower bound. Queueing theory gives the mean wait for a fixed service time $S$ and utilization $\rho$ (the Pollaczek-Khinchine formula for a single queue with Poisson arrivals, here with no variance in the service time [PK]):

$$W_q = \frac{\rho \, S}{2(1 - \rho)}$$

Here $\rho$ is arrival rate times $S$. This simulation runs 400,000 Poisson arrivals per rate with random seed 1, and its mean wait agrees with the formula:

```python
import random

S = 16 / 300                                   # prefill service time in seconds (53.33 ms)

def mean_wait(rate, n=400_000, seed=1):
    rng, t, free, total = random.Random(seed), 0.0, 0.0, 0.0
    for _ in range(n):
        t += rng.expovariate(rate)            # next Poisson arrival
        start = max(t, free)                  # wait if the GPU is still busy
        total += start - t
        free = start + S
    return total / n

for rate in (5, 10, 15, 17.5):
    rho = rate * S
    print(rate, round(rho, 2), round(1e3 * rho * S / (2 * (1 - rho)), 1), round(1e3 * mean_wait(rate), 1))
```

| Arrivals per second | Utilization | Formula | Simulated |
|---:|---:|---:|---:|
| 5 | 0.27 | 9.7 ms | 9.7 ms |
| 10 | 0.53 | 30.5 ms | 30.5 ms |
| 15 | 0.80 | 106.7 ms | 105.7 ms |
| 17.5 | 0.93 | 373.3 ms | 367.4 ms |

![[diagram: 01-ttft-queue | Mean wait before a 53 ms prefill starts. The wait is nearly flat at low load and rises steeply near full utilization. The dots are the simulation.]]

From 10 to 17.5 requests per second, load rises by 75 percent and the wait grows twelvefold. TTFT is not a property of the model alone. It is a property of the model and the load, which is why the latency targets of lecture 7 are measured under a stated load. The model is a best case: fixed prompts, random but not bursty arrivals, and a GPU that does nothing else. Real arrival streams are burstier and prompt lengths vary, which both make waits longer.

## 12. Reading the phases off your metrics

A production server should report the phases separately. vLLM exposes these histograms, among others [vLLM]:

| Metric | What it measures |
|---|---|
| `vllm:request_queue_time_seconds` | Time spent waiting before the request is scheduled |
| `vllm:request_prefill_time_seconds` | Time in the prefill phase |
| `vllm:request_decode_time_seconds` | Time in the decode phase |
| `vllm:time_to_first_token_seconds` | Wait until the first output token |
| `vllm:inter_token_latency_seconds` | Gaps between output tokens |

Time to first token should be roughly queue time plus prefill time. If it is high, the metrics tell you which part. A long queue time means too little capacity. A long prefill time means long prompts or interference. A long decode time or large inter-token gaps means the batch is too heavy or prefill chunks are stealing passes. Lecture 7 holds the course's full metric table.

Metrics also give the hypotheses for a classic question: the 99th-percentile TTFT doubled while the median did not. A tail moves when something affects only some requests. The candidates are a burst that fills the queue (queue time rises at the tail only), a change in the prompt-length mix (a few very long prompts, since prefill grows with length and, past about 30,000 tokens, faster than length), a long prefill landing in a batch with decodes (interference), and a cache that stopped hitting for some prompts (the prefill time rises only for them). Splitting TTFT into queue time and prefill time, and splitting both by prompt length, separates these.

MBU can be computed from the same metrics. Take the weight bytes plus the cache bytes read per step (the number of tokens in the running batches times the bytes per token, from lecture 2), divide by the inter-token latency, and divide by the GPU's peak bandwidth.

## 13. More than one GPU

A 70B model in 16-bit numbers has 141 GB of weights and does not fit in one 80 GB GPU. A second reason to use several GPUs is latency: each GPU reads its own share of the weights from its own HBM at the same time, so the read time of section 3 falls. **Tensor parallelism** splits each weight matrix across the GPUs. In generation, the aim is to move small activations between GPUs rather than weights or caches, which are larger [ScalingBook]. The GPUs must then combine their partial results after each layer's matrix products, over the interconnect.

The gains are less than in proportion, and the source shows it. Databricks measured time to first token for a 512-token prompt on Llama 2 70B: 154 ms on four A100-40GB GPUs and 114 ms on eight, a factor of 0.74 for twice the GPUs. For a 7B model they report 46, 34 and 26 ms on one, two and four GPUs [DBBlog]. They give two reasons: communication across the node, and lower MBU as each GPU's share of the weights shrinks, because peak memory bandwidth is reached when moving large contiguous chunks [DBBlog]. At larger batches the gain is bigger: for the 7B model, going from two to four GPUs cut token latency about 12 percent at batch size 1 and 33 percent at batch size 16 [DBBlog]. Their servers were not all alike: some 8-GPU machines connect every pair at full speed and some pair the GPUs, and they observed a 2-times latency difference between two clouds' 8-GPU A100 servers.

[ScalingBook] adds a rule for generation: because decode is bound by the HBM read and not by arithmetic, you can shard further than the arithmetic alone would justify, until the communication time exceeds the read time. It also rules out some training habits: sharding that moves weights (FSDP) is "usually completely unviable" for generation, and plain data parallelism, which copies the model, is better replaced by separate server replicas. This lecture stops here. Splitting the cache over GPUs, how many GPUs per replica, replicas and routing are the subject of lecture 8, Serving across GPUs.

## Worked example

**Setup.** An 8-billion-parameter model in 16-bit numbers. A GPU with 2 TB/s of memory bandwidth and 300 TFLOP/s of arithmetic. These two hardware numbers are assumptions, chosen to be round and in the range of a current data-center GPU; section 5 gives real ones. A request has a 1,000-token prompt and asks for 200 output tokens. We ignore attention over the saved keys and values, which lecture 2 adds. Every number below comes from this code.

```python
P, BW, F = 8e9, 2e12, 300e12                  # parameters, bytes/s, FLOP/s: the lecture's assumed hardware
def step(tokens):                             # seconds for one pass of `tokens` tokens (weights only)
    return max(2 * P / BW, 2 * P * tokens / F)

weights_gb = 2 * P / 1e9
t_read, t_math = 2 * P / BW, 2 * P / F
print(f"1 weights {weights_gb:.0f} GB   2 read {1e3*t_read:.1f} ms, math {1e3*t_math:.3f} ms, ratio {t_read/t_math:.0f}   3 knee {F/BW:.0f} tokens")
prefill = step(1000)
decode = 199 * step(1)
print(f"4 prefill {1e3*prefill:.1f} ms   5 decode {1e3*decode:,.0f} ms   6 total {1e3*(prefill+decode):,.0f} ms, decode share {decode/(prefill+decode):.1%}")
swap = step(200) + 999 * step(1)
print(f"7 prompt 200 / output 1000: prefill {1e3*step(200):.1f} ms, total {1e3*swap:,.0f} ms, {swap/(prefill+decode):.1f} times slower")
print(f"8 batch of 64: pass {1e3*step(64):.0f} ms, per user {1/step(64):.0f} tok/s, GPU total {64/step(64):,.0f} tok/s")
print(f"9 cost per token: prompt {1e6*step(1000)/1000:.0f} us, lone decode {1e3*step(1):.0f} ms ({step(1)/(step(1000)/1000):.0f}x), decode at batch 64 {1e3*step(64)/64:.3f} ms ({step(64)/64/(step(1000)/1000):.1f}x), at batch 150 {1e3*step(150)/150:.3f} ms")
mixed = step(4000 + 40)
print(f"10 one 4,000-token prompt plus 40 decodes in one pass: {1e3*mixed:.1f} ms against {1e3*step(40):.0f} ms ({mixed/step(40):.0f}x)")
```

```
1 weights 16 GB   2 read 8.0 ms, math 0.053 ms, ratio 150   3 knee 150 tokens
4 prefill 53.3 ms   5 decode 1,592 ms   6 total 1,645 ms, decode share 96.8%
7 prompt 200 / output 1000: prefill 10.7 ms, total 8,003 ms, 4.9 times slower
8 batch of 64: pass 8 ms, per user 125 tok/s, GPU total 8,000 tok/s
9 cost per token: prompt 53 us, lone decode 8 ms (150x), decode at batch 64 0.125 ms (2.3x), at batch 150 0.053 ms
10 one 4,000-token prompt plus 40 decodes in one pass: 215.5 ms against 8 ms (27x)
```

1. **Weight bytes.** $8 \times 10^9 \times 2 = 16 \times 10^9$ bytes, or 16 GB.
2. **Decode pass.** Memory time: $16 \times 10^9 / 2 \times 10^{12} = 8$ ms. Arithmetic: $2 \times 8 \times 10^9 = 16$ GFLOP, which takes 0.053 ms at 300 TFLOP/s. Memory is 150 times larger, so the pass takes 8 ms.
3. **Break-even.** $300 \times 10^{12} / 2 \times 10^{12} = 150$ tokens.
4. **Prefill.** Arithmetic: $1000 \times 16$ GFLOP $= 16$ TFLOP, which takes 53.3 ms. The weight read is still only 8 ms. The pass takes 53.3 ms, so this is the time to first token.
5. **Decode for 200 tokens.** The first token came from prefill. The other 199 each take a pass: $199 \times 8 = 1{,}592$ ms.
6. **Total.** $53.3 + 1{,}592 = 1{,}645$ ms. Decode is 96.8 percent of it.
7. **Swap the lengths.** Prompt 200 and output 1,000 is the same 1,200 tokens in total. Prefill takes 10.7 ms, which is more than the 8 ms read. Decode: $999 \times 8 = 7{,}992$ ms. Total: 8,003 ms, about 4.9 times slower.
8. **Batch of 64 decoding requests.** One pass still takes 8 ms (64 is below 150). One request gets 125 tokens per second. The GPU as a whole produces $64 / 0.008 = 8{,}000$ tokens per second.
9. **What a token costs.** A prompt token costs 53 microseconds. A lone decode token costs 8 ms, 150 times as much. At a batch of 64 a decode token costs 0.125 ms, 2.3 times a prompt token, and at the knee it costs the same.
10. **One big prefill among decodes.** A 4,000-token prompt plus 40 decodes in one pass takes 215.5 ms, 27 times the 8 ms the 40 users normally wait.

These are best-case times on assumed hardware. Real systems add overhead, and real arithmetic never reaches peak. The shape of the result survives: output length dominates, and batching decode is cheap per user until the knee.

## Limits and open questions

**What is established, and what is idealized.** Several independent sources agree that generation has a parallel prompt phase and a serial output phase [PagedAttention], that the serial phase is limited by memory bandwidth [PagedAttention][GPTQ][DBBlog], and that the two phases interfere when they share a GPU [Sarathi][TensorRT][DistServe]. Idealized: every number in the Worked example. The 2 TB/s and 300 TFLOP/s figures are assumptions with the balance of an A100, and the step times are floors. Real arithmetic never reaches peak. Section 6 shows three measured gaps: 1.31 times the floor for GPTQ's 175B model, 37 percent of peak for one Databricks prefill (my calculation), and about 3 times the floor for GPT-2 on my CPU. Lecture 4 reports measured fractions of peak for attention kernels.

**The knee is a property of the hardware and the precision.** It is 153, 295 or 206 tokens for three NVIDIA parts, halves with 8-bit weights, and returns with 8-bit math. The exact intensity puts the H100 knee about 10 percent higher than the formula. Treat any single number as a region.

**Chunked prefill against disaggregation is not settled by sources I opened.** Sarathi-Serve's authors report their gains against vLLM [SarathiServe]. DistServe's authors report theirs against vLLM and a chunked-prefill system on their own test beds, and list when disaggregation pays less [DistServe]. Different groups, different baselines, different hardware. I found no same-workload, same-hardware comparison by a third party. The answer depends on the workload, the model size, the link between GPUs and the latency objectives, and a flat answer is an extrapolation. vLLM lists both features [vLLM].

**The measurements across GPUs are older and from one stack.** The Databricks tables use A100 and H100 GPUs with the software of 2023 [DBBlog]. The percentages (0.74 for 4 to 8 GPUs; 12 and 33 percent for 7B) are theirs. Newer interconnects and engines may differ.

**Numerical equality.** In the toy model the cached and uncached loops produced identical tokens, because both ran in 64-bit floating point. A production system computes prefill and decode with different kernels, in 16-bit arithmetic, and floating-point addition is not associative, so last-digit differences between the two paths are expected. My own check, with real GPT-2 small, feeds the same tokens to a full recomputation and to the cached path and compares the logits at every step:

```python
import torch
from transformers import GPT2LMHeadModel, GPT2TokenizerFast

tok = GPT2TokenizerFast.from_pretrained("gpt2")
ids = tok("The quick brown fox jumps over the lazy dog. Serving a language model means", return_tensors="pt").input_ids

def compare(dtype, steps=60):
    """Feed both paths the SAME tokens. Path A re-runs the whole sequence each step; path B uses the cache. Compare their logits."""
    m = GPT2LMHeadModel.from_pretrained("gpt2", dtype=dtype).eval()
    with torch.inference_mode():
        seq = ids.clone()
        out = m(seq, use_cache=True)
        past, gaps, flips = out.cache, [], 0
        for _ in range(steps):
            a = m(seq, use_cache=False).logits[0, -1].float()            # A: no cache
            b = out.logits[0, -1].float()                                # B: cached logits for the same position
            gaps.append((a - b).abs().max().item())
            flips += int(a.argmax() != b.argmax())
            nxt = a.argmax().view(1, 1)                                  # both paths continue with A's token
            seq = torch.cat([seq, nxt], 1)
            out = m(nxt, cache=past, use_cache=True); past = out.cache
    return max(gaps), flips

for dtype in (torch.float32, torch.bfloat16):
    gap, flips = compare(dtype)
    print(f"{str(dtype):15} largest logit gap {gap:.2e}   steps where the greedy token differs: {flips} of 60")
```

```
torch.float32   largest logit gap 1.14e-03   steps where the greedy token differs: 0 of 60
torch.bfloat16  largest logit gap 6.50e+00   steps where the greedy token differs: 1 of 60
```

This is one prompt and one tiny model on a CPU, so it shows that the effect exists, not how large it is in a production engine. In 32-bit numbers the two paths agreed on every greedy token. In 16-bit bfloat they disagreed on one step of 60 and the largest logit gap was several units. That is why a test that switches engine or kernel should compare logits within a tolerance, not demand identical text.

**The queueing model is a best case.** It uses fixed prompts, Poisson arrivals and no decode work. Lecture 7 treats real arrival streams.

**Reasoning models.** This lecture treats output length as an input. Models that produce long intermediate text before answering make decode an even larger share of the bill. The sources I opened do not measure this.

**Open.** The size of interference on current engines, and how much a prefill-heavy workload gains from separate GPUs, are measured by the engines' authors and not by neutral parties.

## In practice

**Estimate before you measure.** Keep a ten-line calculator of the floor decode time, the knee and the prefill time for your model and GPU, and run it before any capacity discussion. It turns "the engine is slow" into a ratio. Edit the specs for your hardware.

```python
def estimate(params, layers, kv_heads, head_dim, bw_tbs, tflops, prompt=1000, context=1000, batch=1, weight_bytes=2):
    kv_per_token = 2 * layers * kv_heads * head_dim * 2                  # K and V, 16-bit
    step_bytes = params * weight_bytes + batch * context * kv_per_token
    floor_ms = 1e3 * step_bytes / (bw_tbs * 1e12)                        # one decode step
    knee_tokens = tflops / bw_tbs * weight_bytes / 2
    prefill_ms = 1e3 * 2 * params * prompt / (tflops * 1e12)             # weights only, at peak
    return floor_ms, knee_tokens, prefill_ms

for name, args in {"Llama 3 8B on 1 H100": (8.03e9, 32, 8, 128, 3.35, 989),
                   "Llama 3 70B on 8 H100 (bandwidth and FLOP/s summed, no communication)": (70.55e9, 80, 8, 128, 8 * 3.35, 8 * 989)}.items():
    f, k, p = estimate(*args)
    print(f"{name}: floor {f:.2f} ms/token = {1e3/f:.0f} tok/s, knee {k:.0f}, prefill of 1,000 tokens >= {p:.1f} ms")
```

```
Llama 3 8B on 1 H100: floor 4.83 ms/token = 207 tok/s, knee 295, prefill of 1,000 tokens >= 16.2 ms
Llama 3 70B on 8 H100 (bandwidth and FLOP/s summed, no communication): floor 5.28 ms/token = 189 tok/s, knee 295, prefill of 1,000 tokens >= 17.8 ms
```

The batch-1 ceiling for a 70B model in 16-bit on one GPU's 3.35 TB/s is $141 / 3350 = 42$ ms per token, about 24 tokens per second, and it does not fit anyway. Across eight GPUs the sum of bandwidths gives 5.3 ms, which the communication in section 13 will lengthen.

**Decisions this informs.** Size hardware for the decode phase's memory traffic first and for the prefill phase's arithmetic second; they have different bottlenecks, so one spec-sheet number cannot cover both. Cap `max_tokens` per feature: output length dominates latency and cost, and a cap is the cheapest control you have. Pick chunked prefill by default; consider separate prefill and decode pools only when objectives are tight on both TTFT and TPOT and the link is fast.

**Metrics to watch.** Report prefill and decode separately, as in section 12. One combined latency number hides which phase is failing. Compute MBU from the engine's metrics and track it per deployment. My starting threshold, not a sourced one: below about a third of peak bandwidth at small batch, find out why.

**When a measured step is 3 times the floor.** In order: is the engine running without CUDA graphs (`--enforce-eager`, `cudagraph_mode` of `NONE`)? Is the model small, so fixed costs are a large share? Is the tensor-parallel degree wider than the model needs? Is cache traffic a large part of the bytes (long contexts, big batches)? Is the interconnect what you assumed? A profiler timeline with gaps between kernels points to launch overhead; kernels back to back but slow point to the memory system or the kernel.

**Code-review points.** A production configuration that disables CUDA graphs or sets a huge `max_tokens` without a reason. A benchmark that reports tokens per second without the batch size, the prompt length, and whether the number is per user or total: the same GPU gives 125 or 8,000 in the Worked example, and both are honest. A TTFT claim measured with no queueing, or on a prefix-cache hit.

**A common mistake.** Quoting "150 times" or "nearly free" without the batch size, or assuming the cache removes all quadratic work.

## Explain it back

<details><summary>Prompt: Explain to a colleague why generation has two phases and why only one of them can be parallel.</summary>

A good explanation covers:

- Autoregression: each token is chosen from a distribution that depends on the previous token, so output positions cannot be computed in parallel; prompt tokens are all known, so prefill can be one pass.
- What each phase produces: prefill ends with the first output token and fills the cache; decode runs one pass per remaining token.
- TTFT as queueing plus prefill, and TPOT as one decode pass; the first token belongs to prefill, so $n$ tokens need $n - 1$ decode passes.
- The cache saves recomputing projections and earlier layers' work, but each decode step still reads every earlier key and value, so attention work over a generation is still quadratic.

</details>

<details><summary>Prompt: Derive why decode is memory-bound and prefill compute-bound, and where the crossover is.</summary>

A good explanation covers:

- A weight matrix times a vector uses each weight once; moving 16-bit weights costs 2 bytes per weight, and a token gives 2 operations per weight, so intensity is $T$ operations per byte for $T$ tokens.
- Hardware balance is peak FLOP/s over bandwidth; the knee is where the two are equal, and the general form is $C/W \times b_w/16$.
- The numbers: 16 GB, 8 ms and about 53 ms for 1,000 tokens on the assumed GPU, and 153, 295 and 206 for A100, H100, H200 in 16-bit.
- What moves the knee: weight precision, math precision, bandwidth, and the exact intensity near the knee.

</details>

<details><summary>Prompt: Explain how to estimate a request's latency and how far a real measurement can be from it.</summary>

A good explanation covers:

- $t_{\text{prefill}} + (n - 1)\, t_{\text{decode}}$, with the first token from prefill and output length dominating.
- The step model as a floor, its three gaps (cache traffic, imperfect overlap, fixed costs such as CUDA graphs) and the queue in front.
- MBU as the yardstick for decode and MFU for prefill, with real examples: 1.31 for GPTQ, 37 percent of peak for a Databricks prefill.
- A first order of checks when the measurement is 3 times the floor.

</details>

<details><summary>Prompt: Explain why one large prefill hurts other users and compare the two remedies.</summary>

A good explanation covers:

- The arithmetic: a 4,040-token pass takes 215 ms against 8 ms for a decode, so 40 streams stall.
- Chunked prefill: pieces under a token budget, decodes first, the cost of re-reading earlier chunks, the authors' capacity claims.
- Disaggregation: separate pools, separate sharding, goodput as the target, and the cost of moving the keys and values over a link (0.6 ms to 168 ms in the example).
- When each pays, and that no source settles it for every workload.

</details>

<details><summary>Prompt: Explain why batching decode is almost free and where that stops, in terms a product manager would follow.</summary>

A good explanation covers:

- One read of the weights serves all requests in the pass, so up to the knee the pass takes the same time and throughput scales with the batch.
- The knee is hundreds of concurrent requests on current GPUs, so it is hard to reach.
- Where it stops: the arithmetic, each request's cache traffic, small models, and mixture-of-experts models.
- The cost ratio of output to input tokens is 150 for a lone token, 2.3 at a batch of 64, and 1 at the knee.

</details>

## Interview questions

<details><summary>Question: Why is prefill compute-bound and decode memory-bound? Derive it.</summary>

**Model answer.** A weight matrix times a vector uses every weight once, so a decode pass for one token reads all the weights from HBM and does 2 operations per weight. For 16-bit weights that is 2 bytes per 2 operations, an intensity of 1 operation per byte, far below a GPU's balance point (peak FLOP/s over bandwidth: 153 on an A100, 295 on an H100). With $T$ tokens in the pass, the same read serves $2T$ operations per weight, so the intensity is $T$. A 1,000-token prefill is far past the knee and compute-bound; one-token decode is far below it and memory-bound. On the lecture's 8B model and assumed 2 TB/s, 300 TFLOP/s GPU: the read takes 8 ms, one token's math 0.053 ms, the 1,000-token prefill 53 ms.

**Weak answer.** "Prefill has a lot of matrix multiplications and decode has few." Both have the same ones; what differs is how many tokens share each read of the weights.

**Follow-up: When is prefill memory-bound?** When the prompt has fewer tokens than the knee: a 20-token prompt takes about as long as a 150-token one on the assumed GPU (section 8).

</details>

<details><summary>Question: What is the batch-1 decode ceiling for a 70B model in 16-bit on a GPU with 3.35 TB/s of bandwidth?</summary>

**Model answer.** The weights are $70 \times 10^9 \times 2 = 140$ GB and each token must read them all, so the floor is $140 / 3350 = 42$ ms per token, about 24 tokens per second. The weights do not fit in one 80 GB GPU, so you need at least two, and the time is the weight bytes over the total bandwidth plus communication: about 5 ms at best on eight H100s. Databricks reports an MBU of 55 to 60 percent at batch 1 on its stack, so a real engine sits above the floor, and the cache bytes add to the read.

**Weak answer.** Dividing FLOP/s by FLOPs per token. That gives the compute ceiling, and at batch 1 the memory read is 150 to 300 times larger.

**Follow-up: A new GPU has twice the FLOP/s and the same bandwidth. What gets faster?** Prefill, up to twice; batch-1 decode not at all, since bytes over bandwidth sets it. The knee doubles, so more concurrent requests are needed to use the arithmetic.

</details>

<details><summary>Question: At what batch size does decode become compute-bound, and how does quantizing the weights change it?</summary>

**Model answer.** For a weight matmul, at $B_{\text{crit}} = (C / W) \times (b_w / 16)$, with $C$ the peak rate of the arithmetic used, $W$ the bandwidth and $b_w$ the bits per weight. For an H100 in 16-bit that is $989 / 3.35 = 295$ tokens, about 325 with the activation bytes counted. With 8-bit weights and 16-bit math it halves to 148. With 8-bit weights and 8-bit math the math rate doubles and the knee returns to 295. The knee counts concurrent requests in decode, which is why real decode batches are usually below it. Attention over the cache never reaches it.

**Weak answer.** "150", from the lecture's example. That is the assumed hardware's number, not a constant.

**Follow-up: How does the knee change for a mixture-of-experts model?** It grows by total over active experts, $E/k$: 8 times for 16 experts with 2 active.

</details>

<details><summary>Question: A 1,000-token prompt and 200 output tokens: estimate the latency and say which length dominates.</summary>

**Model answer.** Prefill is one pass, then $n - 1$ decode passes. On the assumed 8B model: 53 ms prefill, $199 \times 8 = 1{,}592$ ms decode, 1,645 ms in all, 97 percent decode. Swapping the lengths (200 in, 1,000 out) gives 8,003 ms, 4.9 times slower, because each output token takes a pass. The result is a best case: it omits queueing, fixed costs, cache reads and the gap to peak rates. Databricks reports the same pattern: 512 extra input tokens cost less than 8 extra output tokens.

**Weak answer.** Multiplying total tokens by one per-token time. That treats prompt and output tokens as equal, and they differ by up to 150 times.

**Follow-up: The product team wants to cut latency. What do you cap?** The output length (`max_tokens`) per feature, since decode dominates.

</details>

<details><summary>Question: The measured time per output token is 3 times the bandwidth floor. What do you check?</summary>

**Model answer.** First compute MBU: weight bytes plus cache bytes read per step, over the measured TPOT, over peak bandwidth; at 3 times the floor it is about a third. Then, in order: whether CUDA graphs are off (`--enforce-eager`), so launch overhead leaves gaps between kernels; whether the model is small, so fixed costs dominate; whether the tensor-parallel degree is too wide, since MBU falls as each GPU's share shrinks; whether cache traffic is a large share of the bytes; and whether the interconnect is what you assumed. A profiler timeline tells launch gaps from slow kernels. My rule of thumb is that about 1.3 is healthy: GPTQ measured 1.31 for a 175B model.

**Weak answer.** "The GPU is slow" or "add more GPUs." More GPUs can lower MBU and add communication.

**Follow-up: The 99th-percentile TTFT doubled and the median did not. Hypotheses?** A burst (queue time at the tail), a shift in prompt lengths, interference from a long prefill in the same batch, or lost prefix-cache hits for some prompts. Split TTFT into queue and prefill time by prompt length.

</details>

<details><summary>Question: Why not add GPUs with tensor parallelism to cut latency? What do you get going from 4 to 8?</summary>

**Model answer.** Each GPU reads a share of the weights at the same time, so the read time falls, and decode is bound by that read. But the GPUs must combine partial results after every layer, the shares get small so MBU falls, and fixed costs do not shrink. Databricks measured Llama 2 70B time to first token of 154 ms on four A100-40GB and 114 ms on eight, a factor of 0.74 for twice the GPUs. For a 7B model, going from two to four GPUs cut token latency 12 percent at batch 1 and 33 percent at batch 16. Use more GPUs to fit the model and larger batches, and to cut latency when objectives require it, knowing the return diminishes; for throughput, replicas are usually better.

**Weak answer.** "Latency scales linearly with the number of GPUs." The measurements show it does not.

**Follow-up: How do the interconnects matter?** Databricks saw a 2-times difference between two clouds' 8-GPU A100 servers, because some connect all GPUs fully and some pair them.

</details>

<details><summary>Question: Why do output tokens cost more than input tokens to serve?</summary>

**Model answer.** A prompt token shares one read of the weights with the rest of its prompt: 53 microseconds on the assumed GPU. An output token needs its own pass. A lone one costs 8 ms, 150 times as much, but a pass can carry one token from each of many requests: at a batch of 64 it is 0.125 ms, 2.3 times the prompt token, and at the knee it equals it. So the physical ratio runs from 1 to 150, set by how full the decode batches are, and cache traffic pushes it up with context length. Provider prices are a commercial decision, and I would not infer the physics from them.

**Weak answer.** "Output tokens are 150 times more expensive." That is the batch-1 ratio; at realistic batches it is a few times.

**Follow-up: How would you check a vendor's tokens-per-second claim?** Ask whether it is per user or total, at what batch size and prompt length: 125 and 8,000 are both honest in the example.

</details>

<details><summary>Question: Chunked prefill or disaggregated prefill and decode: which, and when?</summary>

**Model answer.** Chunked prefill splits a prompt into pieces under a token budget and puts one in each pass with the decodes, decodes first. It bounds the stall (a 4,000-token prompt among 40 decodes goes from one 215 ms pass to nine passes of 27 ms) but re-reads earlier chunks' cache. Disaggregation runs the phases on separate GPUs, removing the interference and letting each use its own sharding, at the price of moving the keys and values (524 MB here: 0.6 ms on NVLink, 168 ms on slow Ethernet). Prefer chunked prefill when GPUs are few or the job is throughput-first; consider disaggregation when objectives are tight on TTFT and TPOT, the model is large and the link is fast. Each paper's gains are against baselines its authors chose, so I would measure on my own workload.

**Weak answer.** "Disaggregation is always better" or "chunked prefill makes it unnecessary." No source I opened settles it.

**Follow-up: What is goodput?** The maximum request rate served while meeting the latency objectives for a set fraction of requests (for example 90 percent), per GPU. Peak throughput ignores whether users were served within the objectives.

</details>

## Check yourself

<details><summary>Why can one request not decode its output tokens in parallel?</summary>Each output token is sampled from a distribution that depends on all earlier tokens, including the one just chosen. Token 101 cannot be computed until token 100 exists. The prompt tokens are all known in advance, which is why prefill can be parallel.</details>

<details><summary>A model has 4 billion parameters in 16-bit numbers, on a GPU with 1 TB/s of bandwidth. What is the lowest possible time for one decode pass at batch size 1?</summary>The weights are 8 GB. Reading them takes 8 GB divided by 1 TB/s, which is 8 ms. No amount of arithmetic speed can lower this, because every weight must be read for every token.</details>

<details><summary>A GPU has 600 TFLOP/s of arithmetic and 3 TB/s of bandwidth. At how many tokens per pass does a pass switch from memory-bound to compute-bound, and what is it if the weights are 8-bit and the math stays 16-bit?</summary>The break-even is the ratio of arithmetic to bandwidth: 600 divided by 3 gives 200 with 16-bit weights. With 8-bit weights the bytes per weight halve, so the knee halves to 100.</details>

<details><summary>Request A has a 1,000-token prompt and 200 output tokens. Request B has a 200-token prompt and 1,000 output tokens. Which is slower, and roughly by how much?</summary>B is slower, by about 4.9 times in the worked example (8.0 seconds against 1.6 seconds). Both have 1,200 tokens, but B has 800 more output tokens, and each output token costs a full pass.</details>

<details><summary>With a cache, is generating $n$ tokens linear work?</summary>Only the projections and feed-forward work are: they grow linearly because each token is processed once. Attention is still quadratic in total, because each decode pass reads every earlier key and value (162 scores against 162 in the toy, though projections fall from 162 to 19).</details>

## References
