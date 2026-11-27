---
format: 2
course: inference-and-serving
order: 8
slug: serving-across-gpus
title: Serving across GPUs
promise: Choose how many GPUs form one replica and how many replicas to run, route and scale them, and estimate the fleet's cost per token and its margin for a failed GPU.
visibility: public
video: false
minutes: 72
objectives:
  - Estimate what tensor parallelism sends per layer in decode, and explain why going from 4 to 8 GPUs gains less than a factor of 2.
  - Explain how the KV cache is sharded (by head, then by request), and when pipeline or expert parallelism, not tensor parallelism, is the way to add GPUs.
  - Choose between one wide replica and several narrow ones by measuring goodput per GPU under a stated latency objective.
  - Compare round-robin, least-loaded, power-of-two-choices and prefix-affinity routing, and explain herding, hot prefixes and the hit rate of a prefix cache across replicas.
  - Size a fleet from a peak load with a spare replica, an autoscaling signal and its lead time, the placement of prefill and decode, the hardware for each phase, and the cost per million tokens.
prerequisites: [prefill-and-decode, kv-cache-and-gqa, batching-and-scheduling, production-serving]
sources:
  - { id: ScalingBook, title: "How To Scale Your Model, Part 7: All About Transformer Inference (Austin et al., Google DeepMind, 4 February 2025)", url: "https://jax-ml.github.io/scaling-book/inference/", used_for: "read 26 Nov 2026: sharding in generation (move activations, not weights; shard further than arithmetic justifies until communication exceeds the HBM read; the bound Y < F/(B beta)); FSDP unviable; replicas instead of data parallelism; KV-cache sharding by head then batch with two all-to-alls; affinity routing for prefix caches; disaggregation" }
  - { id: Megatron, title: "Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism (arXiv 1909.08053)", url: "https://arxiv.org/abs/1909.08053", used_for: "section 3: column split of the first matrix, row split of the second, two all-reduces per Transformer layer in the forward pass" }
  - { id: ESTI, title: "Efficiently Scaling Transformer Inference (Pope et al., arXiv 2211.05102 v1, 9 November 2022)", url: "https://arxiv.org/abs/2211.05102", used_for: "section 3.3: multiquery attention sharded over batch with all-to-alls on the small activations; prefill sharded over heads" }
  - { id: DBBlog, title: "LLM Inference Performance Engineering: Best Practices (Databricks and MosaicML, 12 October 2023)", url: "https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices", used_for: "re-read 26 Nov 2026: Table 1 (time to first token against GPUs), MBU against tensor-parallel degree, the 12 and 33 percent figures, 4x to 8x diminishing returns, the 2x difference between two clouds' 8-GPU servers" }
  - { id: DistServe, title: "DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving (arXiv 2401.09670)", url: "https://arxiv.org/abs/2401.09670", used_for: "re-read 26 Nov 2026: section 3.2 and Figure 5 (intra-operator parallelism lowers decode latency with diminishing returns, inter-operator parallelism scales throughput almost linearly; replication), section 3.3 (KV transfer sizing, pipeline bubbles from uneven prompts), section 6.1 (25 Gbps between nodes, NVLink 600 GB/s between A100s)" }
  - { id: Splitwise, title: "Splitwise: Efficient Generative LLM Inference Using Phase Splitting (arXiv 2311.18677 v2, 20 May 2024)", url: "https://arxiv.org/abs/2311.18677", used_for: "abstract and Table I (A100 and H100 memory bandwidth and machine cost ratios), the 1.4x throughput at 20 percent lower cost result of the authors" }
  - { id: DSV3, title: "DeepSeek-V3 Technical Report (arXiv 2412.19437)", url: "https://arxiv.org/abs/2412.19437", used_for: "671B total and 37B active parameters; 61 layers, 256 routed and 1 shared expert, 8 routed per token; node-limited routing (at most 4 nodes); NVLink 160 GB/s against InfiniBand 50 GB/s; section 3.4: the prefill unit (32 GPUs: TP4 with sequence parallelism, DP8, EP32) and the decode unit (320 GPUs: TP4, DP80, EP320); redundant experts" }
  - { id: vLLM, title: "vLLM documentation (stable), read 26 November 2026", url: "https://docs.vllm.ai/en/stable/", used_for: "Parallelism and Scaling page (when to use tensor and pipeline parallelism), Data Parallel Deployment (internal load balancing on running and waiting queues, per-rank limits), Expert Parallel Deployment (EP size = TP x DP, all-to-all backends), Disaggregated Prefilling (experimental; does not improve throughput), Run:ai Model Streamer" }
  - { id: NCCLTests, title: "NCCL tests: Performance reported by NCCL tests (NVIDIA, GitHub, read 26 November 2026)", url: "https://github.com/NVIDIA/nccl-tests/blob/master/doc/PERFORMANCE.md", used_for: "all-reduce time t = (S/B) x 2(n-1)/n; algorithm and bus bandwidth" }
  - { id: NVIDIAXLA, title: "Optimizing for Low-Latency Communication in Inference Workloads with JAX and XLA (NVIDIA Technical Blog, 18 July 2025)", url: "https://developer.nvidia.com/blog/optimizing-for-low-latency-communication-in-inference-workloads-with-jax-and-xla", used_for: "measurement: all-reduce about 23 percent of decode latency for 8-way tensor-parallel Gemma 2 on 8 H100s; a one-shot kernel; no overlap because of data dependencies" }
  - { id: NVIDIAMultiShot, title: "3x Faster AllReduce with NVSwitch and TensorRT-LLM MultiShot (NVIDIA Technical Blog)", url: "https://developer.nvidia.com/blog/3x-faster-allreduce-with-nvswitch-and-tensorrt-llm-multishot", used_for: "ring all-reduce takes 2N-2 steps; MultiShot reduces this to two steps with NVSwitch multicast" }
  - { id: HopperBlog, title: "NVIDIA Hopper Architecture In-Depth (NVIDIA Technical Blog)", url: "https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/", used_for: "18 NVLink links of 25 GB/s in each direction (900 GB/s total); PCIe Gen5 64 GB/s in each direction; NVLink Switch System to 256 GPUs" }
  - { id: NvidiaGPUs, title: "NVIDIA A100, H100, H200 and DGX B200 product pages (read 26 November 2026)", url: "https://www.nvidia.com/en-us/data-center/h200/", used_for: "A100 312 TFLOPS dense 16-bit and 624 TOPS INT8; H100 and H200 1,979 TFLOPS 8-bit dense (3,958 with sparsity); H200 141 GB at 4.8 TB/s; DGX B200 1,440 GB, 64 TB/s HBM, 14.4 TB/s NVLink and 72 PFLOPS FP8 shown with sparsity for eight GPUs" }
  - { id: AWSP5, title: "Amazon EC2 P5 instances (AWS, read 26 November 2026)", url: "https://aws.amazon.com/ec2/instance-types/p5/", used_for: "up to 8 H100 GPUs and 640 GB of GPU memory per instance" }
  - { id: Llama3, title: "The Llama 3 Herd of Models (arXiv 2407.21783)", url: "https://arxiv.org/abs/2407.21783", used_for: "Table 3 (70B: 80 layers, model dimension 8,192, FFN 28,672, 64 heads, 8 key-value heads); section 3.3.4 (54 days on up to 16K H100s: 466 interruptions, 419 unexpected, GPU issues 58.7 percent)" }
  - { id: P2C, title: "The Power of Two Choices in Randomized Load Balancing (Mitzenmacher, IEEE TPDS, 2001)", url: "https://www.eecs.harvard.edu/~michaelm/postscripts/tpds2001.pdf", used_for: "d = 2 choices give an exponential improvement over d = 1; d = 3 only a constant factor over d = 2 (Poisson arrivals, exponential service, current queue lengths)" }
  - { id: OldInfo, title: "How Useful Is Old Information? (Mitzenmacher, IEEE Transactions on Parallel and Distributed Systems 11(1), January 2000)", url: "https://www.eecs.harvard.edu/~michaelm/postscripts/tpds2000.pdf", used_for: "with periodically posted loads, going to the apparently least loaded server herds and can be worse than a random choice; the less loaded of two random choices stays effective over a wide range of update intervals (abstract; Figure 3)" }
  - { id: Preble, title: "Preble: Efficient Distributed Prompt Scheduling for LLM Serving (arXiv 2407.00023)", url: "https://arxiv.org/abs/2407.00023", used_for: "the E2 (exploitation and exploration) rule: reuse the cached prefix when it is longer than the rest of the prompt, otherwise send to the least-loaded GPU" }
  - { id: RayPrefix, title: "Ray Serve LLM: Prefix-aware routing (Ray 2.60.1 documentation, read 26 November 2026)", url: "https://docs.ray.io/en/latest/serve/llm/user-guides/prefix-aware-routing.html", used_for: "PrefixCacheAffinityRouter: prefix matching only while queue lengths are balanced, else power of two choices; its thresholds" }
  - { id: RayAutoscaling, title: "Ray Serve Autoscaling and Advanced Autoscaling (Ray 2.60.1 documentation, read 26 November 2026)", url: "https://docs.ray.io/en/latest/serve/autoscaling-guide.html", used_for: "target_ongoing_requests, min and max replicas advice, upscale and downscale delays and their defaults" }
  - { id: GAIE, title: "Kubernetes Gateway API Inference Extension (documentation, read 26 November 2026)", url: "https://gateway-api-inference-extension.sigs.k8s.io/", used_for: "an endpoint picker that routes on model-server metrics such as prefix-cache state and LoRA adapter availability; serving priority" }
  - { id: LLMD, title: "llm-d architecture (documentation v1.0, read 26 November 2026)", url: "https://llm-d.ai/docs/architecture", used_for: "router with flow control (priority queues, fair share), prefix-cache-aware routing, autoscaling on queue depth and token backlog, LeaderWorkerSet with all-or-nothing restart" }
  - { id: HPA, title: "Kubernetes: Horizontal Pod Autoscaling (documentation, read 26 November 2026)", url: "https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/", used_for: "desiredReplicas = ceil(currentReplicas x currentMetricValue / desiredMetricValue); tolerance 0.1; scale-down stabilization window of 5 minutes by default" }
  - { id: VTC, title: "Fairness in Serving Large Language Models (Sheng et al., arXiv 2401.00588, OSDI 2024)", url: "https://arxiv.org/abs/2401.00588", used_for: "re-read 26 Nov 2026: the discussion of a distributed setting (a central dispatcher holds the counters; counter synchronization left as future work)" }
  - { id: AWSWarmPools, title: "Amazon EC2 Auto Scaling: warm pools (AWS documentation, read 26 November 2026)", url: "https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools.html", used_for: "what a warm pool is: pre-initialized instances to cut the latency of applications with long boot times" }
  - { id: ModalPricing, title: "Modal pricing (read 26 November 2026)", url: "https://modal.com/pricing", used_for: "per-second GPU prices: A100 80 GB 0.000694, H100 0.001097, H200 0.001261, B200 0.001736 dollars per second" }
  - { id: RunPodPricing, title: "Runpod GPU cloud pricing (page dated 12 November 2026, read 26 November 2026)", url: "https://www.runpod.io/pricing", used_for: "per-hour prices: A100 SXM 2.19, H100 SXM 4.39, H200 5.29, B200 7.99 dollars" }
  - { id: LambdaPricing, title: "Lambda GPU cloud pricing (read 26 November 2026)", url: "https://lambda.ai/pricing", used_for: "8-GPU instance prices per GPU-hour: HGX A100 80 GB 3.19, HGX H100 4.59, HGX B200 7.69 dollars" }
checked: 2026-11-26
---
## In brief

A restaurant kitchen has outgrown its one cook. There are three ways to grow. Put two or more cooks on every dish: each dish arrives sooner, but the cooks must talk to each other at every step. Build an assembly line: more dishes per hour, but each dish takes the same time from start to finish. Or open a second kitchen with its own cooks and its own copy of the recipe book: more dishes, no talking, but every kitchen needs the whole book and builds up its own notes about its own customers.

A large model faces the same choice. It may be too big for one GPU, so its weight matrices are cut across several GPUs that exchange partial results many times per token. That makes each token faster and is the only way to fit the model. To serve more people, you copy the whole arrangement and put a router in front. The router decides which copy gets each request, and a good choice matters: a copy that already holds a request's earlier conversation can skip most of the work. When load changes, you add or remove copies, but a new copy needs minutes to start. And any copy can fail, so you keep one spare.

The network between the GPUs decides most of this. Inside one server the links are fast and talking is cheap. Between servers they are slow, so the cuts that need constant talking stay inside a server.

Where the analogy breaks: the cooks do not talk about the dish. They synchronize, about 160 times for every token on a 70-billion-parameter model, and the delay of each synchronization hardly depends on how much is said. And a customer's notes (the KV cache) are only useful in the kitchen that wrote them.

## 1. Why one GPU is not enough, twice

Lecture 1 gave two reasons to use more than one GPU, and they lead to different layouts, so keep them apart. The first is **fit**. Llama 3 70B has 80 layers, a model dimension of 8,192 and 8 key-value heads [Llama3]. In 16-bit numbers its weights are 141 GB, and lecture 2's memory bill showed that they do not fit on two 80 GB GPUs once overhead is counted, while four leave a cache pool of 419,006 tokens. The second is **latency**. A decode pass must read every weight once, and one GPU's memory system needs 70.5 ms for that on the course's example hardware, so a single user cannot see more than about 14 tokens per second. Splitting the weights over $t$ GPUs lets each read its share at the same time, and the floor falls to $70.5/t$ ms.

The code below is this lecture's starting point: lecture 1's example GPU (2 TB/s, 300 TFLOP/s, 80 GB) and the 70B shapes. **Run this lecture's code blocks in one session, in order**; each uses names from the blocks before it. One word on NVLink: NVIDIA lists H100's as 900 GB/s *total*, 18 links of 25 GB/s in each direction [HopperBlog], so a one-way transfer gets at most half. Lecture 1's link table used the full figure as a best case; this lecture uses the one-way figure, and 300 GB/s each way for the example GPU, from the 600 GB/s DistServe quotes between A100s [DistServe].

```python
# Block 1: the model, the example GPU, and what has to fit (lectures 1 and 2 numbers)
GPU = dict(bw=2e12, flops=300e12, mem=80e9, link=300e9)       # lecture 1's example GPU; NVLink 600 GB/s total = 300 GB/s each way
L70 = dict(P=70.55e9, L=80, d=8192, ffn=28672, kv=327_680, kvh=8)      # Llama 3 70B (Llama 3 paper, Table 3; lecture 2)
w70 = 2 * L70["P"]                                               # 16-bit weights: 141.1 GB
print(f"weights {w70/1e9:.1f} GB; time to read them once on one GPU's memory system: {1e3*w70/GPU['bw']:.1f} ms")
for t in (1, 2, 4, 8):
    pool = t * GPU["mem"] * 0.92 - w70 - t * 4e9              # lecture 2's memory bill: 92% usable, 4 GB overhead per GPU
    kv_here = L70["kv"] / min(t, L70["kvh"])                  # bytes of cache per token on each GPU
    print(f"TP{t}: " + (f"cache pool {pool/1e9:5.0f} GB = {pool/L70['kv']:>9,.0f} tokens; read floor {1e3*w70/t/GPU['bw']:5.1f} ms per step"
          if pool > 0 else "does not fit") + f"; {kv_here/1024:.0f} KiB of cache per token per GPU")
```

```
weights 141.1 GB; time to read them once on one GPU's memory system: 70.5 ms
TP1: does not fit; 320 KiB of cache per token per GPU
TP2: does not fit; 160 KiB of cache per token per GPU
TP4: cache pool   137 GB =   419,006 tokens; read floor  17.6 ms per step; 80 KiB of cache per token per GPU
TP8: cache pool   416 GB = 1,268,616 tokens; read floor   8.8 ms per step; 40 KiB of cache per token per GPU
```

The numbers match lecture 2: 419,006 tokens at four GPUs, and three times the pool at eight. The two reasons ask for different tools. Fit and the latency floor are met by **sharding** the model over the GPUs of one **replica**, a complete copy that serves requests on its own; throughput by running more replicas. Quantization (lecture 5) changes the fit question first: a 4-bit 70B model needs about 36 GB. The rule for the rest of the lecture: use the fewest GPUs per replica that fit the weights, leave a large enough cache pool and meet the inter-token objective, then add replicas.

## 2. Tensor parallelism for generation

**Tensor parallelism** cuts each weight matrix across the GPUs of a replica. Megatron-LM's layout, which vLLM's implementation includes [vLLM], is: split the first matrix of a pair by columns, so each GPU computes its own slice of the intermediate result and applies the nonlinearity locally; split the second matrix by rows, so each GPU holds a partial sum of the output; one **all-reduce**, which adds the partial sums from all GPUs and gives every GPU the total, completes the pair [Megatron]. A Transformer layer has two such pairs, attention and the MLP, so a forward pass needs two all-reduces per layer [Megatron]. Attention heads are simply divided among the GPUs. The training course derives the ring all-reduce and counts its traffic (`training-and-fine-tuning` lecture 3); here only the cost matters.

What is sent is small in decode. Each all-reduce carries one activation tensor, tokens times model dimension times 2 bytes: 16 KB for one token, 524 KB for 32. The time has two parts. The data part follows the formula in the NCCL test documentation, $t = (S/B) \cdot 2(n-1)/n$ for a tensor of $S$ bytes over $n$ GPUs with link bandwidth $B$ [NCCLTests]. The second part is a fixed latency, which is the same for a tiny tensor and a small one. A ring algorithm has $2N-2$ steps and pays a synchronization at each [NVIDIAMultiShot]; NVIDIA describes one-shot kernels that exchange all data in a single stage to cut it [NVIDIAXLA]. I cannot measure it here, so the fixed latency $\alpha$ is **my assumption**, 8 microseconds per small all-reduce, and the next section sweeps it. The block counts the two parts against the time to read the layer's weights.

```python
# Block 2: what tensor parallelism sends per layer, against what it saves (decode, 70B, one node of the example GPUs)
def allreduce_s(nbytes, n, link, alpha):
    """One all-reduce over n GPUs: the NCCL-tests ring formula for the data, 2(n-1)/n of the tensor over one link, plus a fixed latency alpha."""
    return 0.0 if n == 1 else alpha + nbytes * 2 * (n - 1) / n / link

ALPHA = 8e-6                                                   # fixed cost of one small NVLink all-reduce: MY ASSUMPTION, swept in the next block
layer_w = w70 / L70["L"]                                       # bytes of weights in one layer (the embedding table is ignored)
print(f"layer weights {layer_w/1e9:.2f} GB; two all-reduces per layer (after attention's output projection and after the MLP's down projection)")
print(" batch  tensor   data time  latency   read time of the layer's weights per GPU")
for t in (4, 8):
    for B in (1, 32, 256):
        nbytes = B * L70["d"] * 2                              # one bf16 activation tensor: tokens x hidden size
        data = 2 * (nbytes * 2 * (t - 1) / t / GPU["link"])    # two all-reduces: the part that grows with the tensor
        read = layer_w / t / GPU["bw"]
        print(f"TP{t} B={B:3d} {nbytes/1e3:6.0f} KB {1e6*data:7.1f} us {1e6*2*ALPHA:6.0f} us   {1e6*read:6.0f} us  -> communication is {100*(data+2*ALPHA)/(read+data+2*ALPHA):.0f}% of the layer")
# Scaling Book's bound (its section on generation): sharding keeps paying until communication time exceeds the HBM read time: Y < F / (B * beta)
beta = GPU["bw"] / GPU["link"]; F = L70["ffn"]
print("bandwidth-only bound on the sharding degree for the MLP at B=32:", round(F / (32 * beta)), "ways; the fixed latency stops it far sooner")
```

```
layer weights 1.76 GB; two all-reduces per layer (after attention's output projection and after the MLP's down projection)
 batch  tensor   data time  latency   read time of the layer's weights per GPU
TP4 B=  1     16 KB     0.2 us     16 us      220 us  -> communication is 7% of the layer
TP4 B= 32    524 KB     5.2 us     16 us      220 us  -> communication is 9% of the layer
TP4 B=256   4194 KB    41.9 us     16 us      220 us  -> communication is 21% of the layer
TP8 B=  1     16 KB     0.2 us     16 us      110 us  -> communication is 13% of the layer
TP8 B= 32    524 KB     6.1 us     16 us      110 us  -> communication is 17% of the layer
TP8 B=256   4194 KB    48.9 us     16 us      110 us  -> communication is 37% of the layer
bandwidth-only bound on the sharding degree for the MLP at B=32: 134 ways; the fixed latency stops it far sooner
```

In decode the data part is a few microseconds, the fixed part is 16 microseconds per layer, and together they take 9 percent of the layer's time on 4 GPUs and 17 percent on 8 at batch 32. The fixed part, not the bandwidth, is what you pay. The Scaling Book has a rule for this. In generation a replica is bound by the HBM read, not by arithmetic, so it can be sharded further than arithmetic alone would justify, until communication time exceeds the read time: for a matrix of width $F$, batch $B$ and bandwidth ratio $\beta = W_{hbm}/W_{link}$, beyond $Y = F/(B\beta)$ ways [ScalingBook]. Here that bound is 134 ways, far above anything real. It counts only bytes. The fixed latency, which it ignores, stops the sharding first.

Two habits from training do not carry over. Sharding that moves weights between GPUs, such as FSDP, is "usually completely unviable" in generation, because weights should stay where they are read at HBM speed and only activations should travel [ScalingBook]. And plain data parallelism helps no single request; the Scaling Book advises separate server replicas at smaller batches instead [ScalingBook]. Finally, the all-reduce cannot overlap with the matrix work around it, because each needs the other's result. NVIDIA measured 8-way tensor-parallel Gemma 2 on 8 H100 GPUs and found the all-reduce on small messages took about 23 percent of decode latency [NVIDIAXLA]. That is one model and one engine, but the communication share at 8 ways is not small.

## 3. Diminishing returns

Put the pieces in one step-time model. Lecture 1's decode step is the larger of the memory time and the arithmetic time. Add the cache read of lecture 2, split by key-value head, and add the all-reduces, which do not overlap. This is my model, not a measurement of an engine.

```python
# Block 3: a decode step with communication (my model: reads, arithmetic, collectives; collectives do not overlap with compute)
def step_s(t, B, ctx=0, alpha=ALPHA, link=GPU["link"], m=L70, gpu=GPU):
    """Seconds for one pass of B tokens when `ctx` tokens are cached, on t GPUs: the larger of memory time and arithmetic time, plus 2 all-reduces per layer."""
    mem = (2 * m["P"] / t + ctx * m["kv"] / min(t, m["kvh"])) / gpu["bw"]      # weights are split t ways; cache is split by KV head, at most 8 ways
    math = 2 * m["P"] * B / (t * gpu["flops"])
    comm = 2 * m["L"] * allreduce_s(B * m["d"] * 2, t, link, alpha)
    return max(mem, math) + comm, mem, math, comm

print("decode, 32 requests with 2,000 cached tokens each (lecture 2's cache arithmetic included), alpha = 8 us")
print("   t   step ms  read ms  comm ms  comm share  speedup vs t=4  tokens/s per GPU")
base = step_s(4, 32, 64_000)[0]
for t in (4, 8):
    s, mem, math, comm = step_s(t, 32, 64_000)
    print(f"{t:4d} {1e3*s:9.1f} {1e3*mem:8.1f} {1e3*comm:8.1f} {comm/s:10.0%} {base/s:15.2f}x {32/s/t:16.0f}")
print("same step at t = 4 and 8 for three values of the fixed latency alpha (speedup of 8 over 4 GPUs):")
for a in (2e-6, 8e-6, 20e-6, 40e-6):
    print(f"  alpha {1e6*a:3.0f} us: t=4 {1e3*step_s(4,32,64_000,a)[0]:5.1f} ms, t=8 {1e3*step_s(8,32,64_000,a)[0]:5.1f} ms, speedup {step_s(4,32,64_000,a)[0]/step_s(8,32,64_000,a)[0]:.2f}x")
# Databricks' prefill measurement (Llama 2 70B, 512-token prompt, A100-40GB): 154 ms on 4 GPUs, 114 ms on 8. What does the model say about the 4 to 8 ratio?
def prefill_s(t, T, eff, alpha=ALPHA):
    return 2 * L70["P"] * T / (t * GPU["flops"] * eff) + 2 * L70["L"] * allreduce_s(T * L70["d"] * 2, t, GPU["link"], alpha)
eff = 2 * L70["P"] * 512 / (4 * GPU["flops"]) / (0.154 - 2 * L70["L"] * allreduce_s(512 * L70["d"] * 2, 4, GPU["link"], ALPHA))     # fit the 4-GPU point
print(f"fitted arithmetic efficiency at t=4: {eff:.0%}; model for t=8: {1e3*prefill_s(8, 512, eff):.0f} ms (measured 114); if arithmetic efficiency stayed fixed")
print("the model's communication at t=8 is", round(1e3 * 2 * L70['L'] * allreduce_s(512 * L70['d'] * 2, 8, GPU['link'], ALPHA), 1), "ms of those")
```

```
decode, 32 requests with 2,000 cached tokens each (lecture 2's cache arithmetic included), alpha = 8 us
   t   step ms  read ms  comm ms  comm share  speedup vs t=4  tokens/s per GPU
   4      22.0     20.3      1.7         8%            1.00x              364
   8      11.9     10.1      1.8        15%            1.85x              336
same step at t = 4 and 8 for three values of the fixed latency alpha (speedup of 8 over 4 GPUs):
  alpha   2 us: t=4  21.0 ms, t=8  10.9 ms, speedup 1.92x
  alpha   8 us: t=4  22.0 ms, t=8  11.9 ms, speedup 1.85x
  alpha  20 us: t=4  23.9 ms, t=8  13.8 ms, speedup 1.73x
  alpha  40 us: t=4  27.1 ms, t=8  17.0 ms, speedup 1.59x
fitted arithmetic efficiency at t=4: 41%; model for t=8: 82 ms (measured 114); if arithmetic efficiency stayed fixed
the model's communication at t=8 is 9.1 ms of those
```

With 8-microsecond collectives, doubling from 4 to 8 GPUs gives a 1.85 times faster step, and the communication share grows from 8 to 15 percent of the step. A slower fixed latency lowers the speedup toward 1.6. Tokens per second per GPU fall by about 8 percent: the GPUs read half as much and wait for a sync that does not shrink.

What did people measure? Databricks timed Llama 2 70B on A100-40GB GPUs for a 512-token prompt: 154 ms on four GPUs and 114 ms on eight, a factor of 0.74 for twice the GPUs; for the 7B model they saw the benefit depend on batch size, 12 percent lower token latency from 2 to 4 GPUs at batch 1 and 33 percent at batch 16, and they measured model bandwidth utilization (MBU, lecture 1) falling as the shards shrink, since peak bandwidth needs large contiguous reads [DBBlog]. The last lines of the block test my model against their prefill points. I fit one efficiency to the 4-GPU time and predict the 8-GPU time: 82 ms against the measured 114 ms. So communication of the kind modeled here explains only a small part of the shortfall. The source names two causes, lower MBU at higher parallelism and communication overhead, without a split [DBBlog]. Its own numbers point to a cost that does not shrink with GPUs: fitting $a + b/t$ leaves $a \approx 74$ ms for 70B, and MPT-7B's 46, 34 and 26 ms on 1, 2 and 4 GPUs leave about 20 ms, even on one GPU, with no communication. Fixed per-pass and per-request time and less efficient kernels on narrow shards are the likely parts; I do not know the split. Either way, more GPUs per replica cut latency by less than the ratio. Measure the step time at your own batch size and server for each degree.

![[diagram: 08-tp-step-cost | One decode step of the 70B model on 4 and on 8 example GPUs in the model of this lecture. The memory time halves; the communication time stays about the same, so 8 GPUs are 1.85 times faster, not twice.]]

![[diagram: 08-ttft-measured-vs-model | Time to first token for a 512-token prompt on Llama 2 70B, 4 and 8 A100-40GB GPUs. Measured by Databricks: 154 and 114 ms. Halving the 4-GPU time would give 77 ms, and the model of this lecture, with communication added, 82 ms.]]

## 4. Sharding the cache

The cache has to be sharded too, and not replicated, because it is the main source of attention latency. The first cut is the one lecture 2 showed: by key-value head, which works for up to as many GPUs as the model has key-value heads, 8 for Llama 3 [ScalingBook]. Each GPU then stores and reads only its own heads, with no extra communication. Beyond 8 GPUs there are two choices. Either each head is stored on several GPUs, which wastes memory and does not reduce the read, or the cache is also split by request, which needs two extra all-to-all exchanges per attention layer: one moves each request's query activations to the GPU that holds its cache, one moves the result back [ScalingBook][ESTI]. The Efficiently Scaling Transformer Inference paper explains why this pays in decode: the cache holds thousands of tokens per request while a decode step holds one token's activations, so it is "very profitable to spend the all-to-all communication time on the small tensors to save the memory time on the large tensors". In prefill it is not, because the prompt's many query tokens share one read of the keys and values, so prefill shards over heads [ESTI]. That paper's numbers are for TPU slices; the mechanism is the same on GPUs. For very long contexts the cache can also be split along the sequence, at the price of combining partial attention results as FlashAttention does [ScalingBook].

The block counts the cache read per GPU for 32 requests of 8,192 tokens on the 70B model.

```python
# Block 4: the cache on 8 and 16 GPUs, and what sharding it by request costs (70B, 32 requests of 8,192 tokens, one decode step)
B, S, kv = 32, 8192, L70["kv"]
def kv_read_ms(t, batch_shards=1):
    """Cache bytes one GPU reads per step: heads split up to 8 ways, then (optionally) the batch split across the replicated copies."""
    per_gpu = B * S * kv / min(t, 8) / batch_shards
    return 1e3 * per_gpu / GPU["bw"], per_gpu / 1e9
for t, z in ((4, 1), (8, 1), (16, 1), (16, 2)):
    ms, gb = kv_read_ms(t, z)
    print(f"TP{t:2d}, cache split over batch x{z}: each GPU reads {gb:5.1f} GB of cache per step = {ms:5.1f} ms (weights: {1e3*w70/t/GPU['bw']:5.1f} ms)")
# The price of batch sharding (Efficiently Scaling Transformer Inference; Scaling Book): two all-to-alls of small activations per attention layer
act = B * L70["d"] * 2 / 16                                  # bytes each GPU sends per all-to-all at TP16: its 1/16 of the batch's activations (a hidden vector per request)
a2a = 80 * 2 * (ALPHA + act / GPU["link"])                   # 80 layers, 2 all-to-alls, latency plus data
print(f"two all-to-alls in each of 80 layers: about {1e3*a2a:.1f} ms per step (my estimate), against {kv_read_ms(16,1)[0]-kv_read_ms(16,2)[0]:.1f} ms of cache reads saved at TP16")
```

```
TP 4, cache split over batch x1: each GPU reads  21.5 GB of cache per step =  10.7 ms (weights:  17.6 ms)
TP 8, cache split over batch x1: each GPU reads  10.7 GB of cache per step =   5.4 ms (weights:   8.8 ms)
TP16, cache split over batch x1: each GPU reads  10.7 GB of cache per step =   5.4 ms (weights:   4.4 ms)
TP16, cache split over batch x2: each GPU reads   5.4 GB of cache per step =   2.7 ms (weights:   4.4 ms)
two all-to-alls in each of 80 layers: about 1.3 ms per step (my estimate), against 2.7 ms of cache reads saved at TP16
```

At 8 GPUs the cache read is 5.4 ms beside 8.8 ms of weights: the cache read is already about 60 percent of the weight read. At 16 GPUs without a batch split, the weights shrink to 4.4 ms and the cache read does not shrink at all, so the extra 8 GPUs help only the weights. With the split, the read halves, and my estimate of the two all-to-alls is 1.3 ms against 2.7 ms saved. The gain is real and small, and it needs a 16-GPU group on fast links (the Hopper NVLink Switch System connects up to 256 GPUs, but the P5 instances have up to 8 [HopperBlog][AWSP5]). The case gets stronger as contexts grow. For the capacity side see lecture 2's diagram.

![[diagram: 02-tp-kv-sharding | Eight key-value heads over 2, 4, 8 and 16 GPUs. Up to 8 GPUs each head lives on one GPU. At 16 GPUs each head is stored twice, so the extra GPUs add no cache capacity unless the cache is also split by request.]]

## 5. Pipeline parallelism at inference

**Pipeline parallelism** cuts the model by layers: GPU group 1 holds the first half of the layers, group 2 the second half, and the activations of each token pass from one to the next. Only a small activation crosses between stages, once per stage boundary, and it is a point-to-point send, not a collective. That is why it suits slow links. But it does not shorten the path of one token: the token still goes through every stage in turn, so the latency is the sum of the stages' times plus the hops. DistServe measured both effects for a 13B model at batch 128: intra-operator (tensor) parallelism reduces latency with diminishing returns, caused by communication and reduced utilization after partitioning, while inter-operator (pipeline) parallelism scales throughput almost linearly [DistServe]. Its advice is to use tensor parallelism to reach a tight per-token objective, and pipeline parallelism beyond that to add throughput.

Pipelines have bubbles. A stage idles unless another batch is ready for it, so $p$ stages need $p$ batches in flight. With continuous batching the work per batch also varies: DistServe notes that uneven prompt lengths make stage times unequal and open bubbles in a pipelined prefill instance [DistServe]. The vLLM guidelines: a single GPU if the model fits; tensor parallelism inside one node if it does not; tensor parallelism equal to the GPUs per node and pipeline parallelism equal to the number of nodes if it does not fit one node. It also suggests pipeline parallelism when the GPU count does not divide the model evenly and when GPUs lack NVLink [vLLM]. The block compares the two ways to use 16 GPUs for Llama 3 405B (126 layers, 810 GB in 16 bits, which does not fit in one 8-GPU node of 640 GB), in my model.

```python
# Block 5: pipeline parallelism for decode (Llama 3 405B: 126 layers, d = 16,384, 810 GB in 16 bits; two nodes of 8 example GPUs; all numbers my model)
M405 = dict(P=405e9, L=126, d=16384, kv=516_096, kvh=8)
IB = 50e9                                                      # 400 Gb/s per GPU between nodes = 50 GB/s (lecture 1)
def decode_405(tp, pp, B=32, ctx=64_000, a_ib=60e-6):
    """Seconds per decode step: a token visits the pp stages in turn. tp > 8 means every all-reduce crosses the node boundary (a ring of 16 has 30 steps;
    at 2 us a step, a_ib = 60 us: MY ASSUMPTION, swept below); the pipeline hop between stages is one message over InfiniBand."""
    link, alpha = (GPU["link"], ALPHA) if tp <= 8 else (IB, a_ib)
    n = tp * pp
    stage_mem = (2 * M405["P"] / n + ctx * M405["kv"] / min(tp, 8) / pp) / GPU["bw"]      # per GPU per step: its slice of weights and of cache
    stage_comm = 2 * (M405["L"] / pp) * allreduce_s(B * M405["d"] * 2, tp, link, alpha)
    hops = (pp - 1) * (25e-6 + B * M405["d"] * 2 / IB)
    return pp * (stage_mem + stage_comm) + hops, stage_comm * pp
print("405B on 16 GPUs, 64 requests with 2,000 cached tokens each")
for a_ib in (25e-6, 60e-6, 120e-6):
    lat, comm = decode_405(16, 1, B=64, a_ib=a_ib)
    print(f"TP16 x PP1, all-reduce latency {1e6*a_ib:3.0f} us: one batch of 64, step {1e3*lat:5.1f} ms ({comm/lat:.0%} communication) -> {64/lat:5.0f} tokens/s")
lat, comm = decode_405(8, 2)
print(f"TP 8 x PP2: two batches of 32 in flight, each user waits {1e3*lat:5.1f} ms per token ({comm/lat:.0%} communication) -> {2 * 32 / lat:5.0f} tokens/s; one batch alone: {32 / lat:5.0f} tokens/s")
```

```
405B on 16 GPUs, 64 requests with 2,000 cached tokens each
TP16 x PP1, all-reduce latency  25 us: one batch of 64, step  53.5 ms (49% communication) ->  1196 tokens/s
TP16 x PP1, all-reduce latency  60 us: one batch of 64, step  62.3 ms (56% communication) ->  1027 tokens/s
TP16 x PP1, all-reduce latency 120 us: one batch of 64, step  77.4 ms (65% communication) ->   826 tokens/s
TP 8 x PP2: two batches of 32 in flight, each user waits  56.3 ms per token (6% communication) ->  1137 tokens/s; one batch alone:   568 tokens/s
```

Spanning two nodes with tensor parallelism puts every one of the 252 all-reduces on the slow link, and communication takes 49 to 65 percent of the step, depending on the unmeasured latency of that link (my assumption, swept in the block). Tensor parallelism inside each node with two pipeline stages puts only the activations on the slow link, and communication is 6 percent of the step. The pipeline reaches 1,137 tokens per second, against 1,196 to 826 for the cross-node tensor-parallel layout, but only when it always has two batches in flight: with one batch alone it gives half. The pipeline therefore needs enough concurrent requests, and its time per token for one user is longer than a single batch would give.

## 6. Replicas against sharding

For a fixed number of GPUs, is it better to have one wide replica or several narrow ones? A replica is also the unit of failure and of scaling, so more replicas mean a smaller share lost to a failure and smaller steps when adding capacity. A narrow replica also communicates less; a wide one has a faster step, so its requests finish sooner. Which wins depends on the objective, and the way to decide is to measure goodput per GPU (lectures 3 and 7) with a load test.

The simulator below is lecture 7's scheduler with two changes, so that it runs fleets in seconds. Output lengths are geometric with mean 200 (the discrete twin of the exponential used before), so a replica tracks its decoders as a list of numbers; and the pass time comes from block 3's model for $t$ GPUs. It is **my model**, not a measurement of any engine. Its prefix cache and start-up delay are used in later sections.

```python
# Block 6: one replica of tensor-parallel degree t as an event-driven engine (lecture 7's scheduler idea, with the cost model of block 3)
import random, heapq, statistics as st
from collections import deque, OrderedDict, Counter

class Replica:
    """Continuous batching on t GPUs. Decodes first, then prefill chunks up to the token budget (lectures 3 and 7). Output lengths are geometric with
    mean `mean_out` (the discrete twin of lecture 7's exponential), so decoders are a list of numbers, not objects. Pass time = step_s of block 3."""
    def __init__(self, t, rng, budget=384, max_seqs=256, mean_out=200, cache_slots=0, ready=0.0):
        self.t, self.rng, self.budget, self.max_seqs, self.p_end = t, rng, budget, max_seqs, 1 / mean_out
        self.q, self.dec, self.it, self.S = deque(), [], 0, 0         # waiting/prefilling requests; decoders' offsets; pass counter; sum of (join context - join pass)
        self.now, self.ready, self.pre_done, self.started = ready, ready, 0, 0
        self.cache, self.slots = OrderedDict(), cache_slots              # prefix id -> True, least recently used first
        self.ttft, self.gaps, self.hit_tokens, self.prompt_tokens, self.served = [], Counter(), 0, 0, 0
    @property
    def load(self): return len(self.dec) + sum(r[1] for r in self.q)    # work a new request waits behind: prefill tokens not yet computed, plus one per decoder
    def enqueue(self, arr, prompt, prefix=None, plen=0, tenant=0, at=None):
        hit = prefix is not None and prefix in self.cache
        if hit: self.cache.move_to_end(prefix)
        left = prompt - (plen if hit else 0)
        self.hit_tokens += plen if hit else 0; self.prompt_tokens += prompt
        if not self.q and not self.dec: self.now = max(self.now, arr if at is None else at)    # an idle replica wakes up at the arrival (or the dispatch)
        self.q.append([arr, left, prompt, prefix, plen, False, left, tenant])
    def busy(self): return bool(self.q or self.dec)
    def step(self):
        n = len(self.dec); tokens, work = n, []
        for r in self.q:                                                  # prefill chunks after the decodes, in arrival order
            if tokens >= self.budget: break
            if not r[5]:
                if n + self.started >= self.max_seqs: break
                r[5] = True; self.started += 1
            c = min(r[1], self.budget - tokens); work.append((r, c)); tokens += c
        ctx = self.S + n * self.it + self.pre_done
        dt = step_s(self.t, tokens, ctx)[0]; self.now += dt
        if n: self.gaps[round(dt * 1e3, 1)] += n
        self.it += 1
        for r, c in work:
            r[1] -= c; self.pre_done += c
            if r[1] == 0:                                                 # prefill done: first token now; this request joins the decoders
                self.q.remove(r); self.started -= 1; self.pre_done -= r[6]
                self.ttft.append((r[0], self.now - r[0], r[7])); self.served += 1
                if self.slots and r[3] is not None:
                    self.cache[r[3]] = True; self.cache.move_to_end(r[3])
                    if len(self.cache) > self.slots: self.cache.popitem(last=False)
                v = r[2] - self.it; self.dec.append(v); self.S += v
        for _ in range(self.rng.binomialvariate(n, self.p_end)):         # which decoders emitted their last token this pass
            i = self.rng.randrange(len(self.dec)); self.dec[i], self.dec[-1] = self.dec[-1], self.dec[i]; self.S -= self.dec.pop()

def poisson_arrivals(rate, horizon, rng, gamma=1.0):
    t, out = 0.0, []
    while True:
        t += rng.gammavariate(gamma, 1 / (rate * gamma))
        if t > horizon: return out
        out.append(t)

def run_fleet(replicas, arrivals, route, make_req, rng, stale=0.0, count_sends=False):
    """Feed arrivals (seconds) to the replicas through `route(req, replicas, view)`; advance each replica's passes up to the arrival time first.
    `view` is the router's picture of the load, refreshed every `stale` seconds. By default it is NOT updated in between (a bulletin board);
    with count_sends=True the router adds the prompt tokens of each request it sends to its own picture."""
    view, view_t = [0] * len(replicas), -1e9
    for T in arrivals:
        for r in replicas:
            while r.busy() and r.now <= T: r.step()
        if T - view_t >= stale: view, view_t = [r.load for r in replicas], T          # the router's (possibly stale) picture of the load
        req = make_req(T); k = route(req, replicas, view); replicas[k].enqueue(T, **req)
        if count_sends: view[k] += req["prompt"]
    for r in replicas:
        while r.busy(): r.step()

def goodput_stats(replicas, ttft_slo=1.0, gap_slo=0.05, warm=0.0):
    ttft = [x for r in replicas for a, x, _ in r.ttft if a >= warm]; gaps = Counter()
    for r in replicas: gaps.update(r.gaps)
    ng = sum(gaps.values()); ok_gap = sum(c for g, c in gaps.items() if g <= gap_slo * 1e3) / ng
    s = sorted(ttft)
    return dict(n=len(s), p50=s[len(s) // 2], p99=s[int(.99 * (len(s) - 1))], ttft_ok=sum(x <= ttft_slo for x in s) / len(s), gap_ok=ok_gap)

def one_replica(t, rate, budget, seed=1, horizon=120, prompt=1000, ttft_slo=1.0):
    rng = random.Random(seed); rep = Replica(t, rng, budget=budget)
    run_fleet([rep], poisson_arrivals(rate, horizon, rng), lambda *a: 0, lambda T: dict(prompt=prompt), rng)
    return goodput_stats([rep], ttft_slo=ttft_slo, warm=10)
```

First, one replica alone, with 1,000-token prompts and Poisson arrivals, and both objectives of lecture 7 (first token within 1 s and each gap within 50 ms, each for 99 percent). The token budget is tuned for each: with a full-budget pass of about 35 to 40 ms, the budgets 256 on 4 GPUs and 512 on 8 keep the gaps within 50 ms.

```python
# Block 7: goodput of one replica and of 16 GPUs cut into replicas of 4 or 8 (my model; both objectives for 99 percent, three seeds, rates on a 0.25 grid)
def attained(m): return m["ttft_ok"] >= .99 and m["gap_ok"] >= .99
def search(run, start, step=0.25, seeds=(1, 2, 3)):
    best, rate = 0.0, start
    while all(attained(run(rate, s)) for s in seeds): best, rate = rate, rate + step
    return best
print("goodput of ONE replica, requests/s per GPU, for three first-token objectives (token budget 256 on TP4, 512 on TP8)")
print("  TTFT objective   TP4 replica   TP8 replica")
GOODPUT = {}                                                     # (tensor-parallel degree, TTFT objective in s) -> requests/s one replica carries within both objectives
for slo in (1.0, 2.0, 5.0):
    g4 = GOODPUT[4, slo] = search(lambda r, s: one_replica(4, r, 256, s, 180, ttft_slo=slo), 1.0)
    g8 = GOODPUT[8, slo] = search(lambda r, s: one_replica(8, r, 512, s, 180, ttft_slo=slo), 2.0)
    print(f"  {slo:11.0f} s   {g4:5.2f} = {g4/4:.2f}/GPU   {g8:5.2f} = {g8/8:.2f}/GPU")
print("time of one full-budget pass:", {f"TP{t}, {b} tokens": f"{1e3*step_s(t, b)[0]:.0f} ms" for t, b in ((4, 256), (8, 512))})
```

```
goodput of ONE replica, requests/s per GPU, for three first-token objectives (token budget 256 on TP4, 512 on TP8)
  TTFT objective   TP4 replica   TP8 replica
            1 s    3.25 = 0.81/GPU    8.25 = 1.03/GPU
            2 s    4.50 = 1.12/GPU   10.00 = 1.25/GPU
            5 s    5.75 = 1.44/GPU   10.75 = 1.34/GPU
time of one full-budget pass: {'TP4, 256 tokens': '35 ms', 'TP8, 512 tokens': '39 ms'}
```

With a one-second first-token objective, the wide replica carries 1.03 requests per second per GPU and the narrow one 0.81 (with other seeds the two can tie: one replica's test is noisy). With 5 seconds, the order reverses: 1.34 against 1.44. The reason is queueing (lecture 1, section 11): the wait before a prefill starts grows with the length of the service time, and the wide replica has the shorter one, so for tight first-token objectives and Poisson arrivals one fast server beats two slow ones. When the objective is loose the narrow replica's lower communication cost wins.

But this is one replica with its own random queue. A fleet shares the load through a router, and the router pools the queues. The next block cuts the same 16 GPUs into 4 replicas of 4 GPUs and 2 of 8, behind round-robin and behind a router that sends each request to the replica with the least pending work.

```python
# Block 8: the same 16 GPUs as 4 replicas of TP4 or 2 replicas of TP8, behind two routers (my model; 1,000-token prompts; both objectives; TTFT <= 1 s)
def p_rr(rng): c = [-1]; return lambda q, reps, v: (c.__setitem__(0, c[0] + 1), c[0] % len(reps))[1]                  # round-robin
def p_least(rng): return lambda q, reps, v: min(range(len(reps)), key=lambda i: (v[i], rng.random()))              # least pending work (Replica.load), ties at random
def p_p2c(rng): return lambda q, reps, v: min(rng.sample(range(len(reps)), 2), key=lambda i: v[i])                  # power of two choices: sample two replicas, take the lighter

def fleet(layout, policy, rate, seed, horizon=120, ttft_slo=1.0, stale=0.0, cls=Replica, exp_prompts=False):
    rng = random.Random(seed); reps = [cls(t, rng, budget=b) for t, b in layout]
    mk = (lambda T: dict(prompt=min(8000, max(50, int(rng.expovariate(1 / 1000)))))) if exp_prompts else (lambda T: dict(prompt=1000))      # exponential prompts, mean about 1,000
    run_fleet(reps, poisson_arrivals(rate, horizon, rng), policy(random.Random(seed + 7)), mk, rng, stale)
    return goodput_stats(reps, ttft_slo=ttft_slo, warm=10)
FLEET = {}                                                      # (layout, router, TTFT objective in s) -> goodput of the whole 16-GPU fleet, requests/s
print("fleet goodput of 16 GPUs (requests/s) and per GPU; the first-token objective is 1 s unless stated")
for name, lay in (("4 x TP4", [(4, 256)] * 4), ("2 x TP8", [(8, 512)] * 2)):
    for slo, rname, pol in ((1.0, "round-robin", p_rr), (1.0, "least loaded", p_least), (5.0, "least loaded", p_least)):
        g = FLEET[name, rname, slo] = search(lambda r, s: fleet(lay, pol, r, s, ttft_slo=slo), 4.0, 0.5)
        print(f"  {name}  {rname:13s} TTFT {slo:.0f} s: {g:5.1f}/s = {g/16:.2f} per GPU")
class CountReplica(Replica):                                     # the same engine, but its "load" is the number of requests in it, whatever their size
    @property
    def load(self): return len(self.dec) + len(self.q)
g = search(lambda r, s: fleet([(4, 256)] * 4, p_least, r, s, cls=CountReplica), 4.0, 0.5)
print(f"  4 x TP4  least loaded, by request count    TTFT 1 s: {g:5.1f}/s = {g/16:.2f} per GPU   (the signal matters: pending work above, request count here)")
print("the same fleets when prompt lengths are exponential (mean about 1,000 tokens), TTFT 1 s:")
for name, lay, cls in (("4 x TP4", [(4, 256)] * 4, Replica), ("2 x TP8", [(8, 512)] * 2, Replica), ("4 x TP4, by request count", [(4, 256)] * 4, CountReplica)):
    g = search(lambda r, s: fleet(lay, p_least, r, s, cls=cls, exp_prompts=True), 2.0, 0.5)
    print(f"  {name:26s} least loaded: {g:5.1f}/s = {g/16:.2f} per GPU")
```

```
fleet goodput of 16 GPUs (requests/s) and per GPU; the first-token objective is 1 s unless stated
  4 x TP4  round-robin   TTFT 1 s:  22.0/s = 1.38 per GPU
  4 x TP4  least loaded  TTFT 1 s:  22.5/s = 1.41 per GPU
  4 x TP4  least loaded  TTFT 5 s:  25.0/s = 1.56 per GPU
  2 x TP8  round-robin   TTFT 1 s:  19.5/s = 1.22 per GPU
  2 x TP8  least loaded  TTFT 1 s:  19.5/s = 1.22 per GPU
  2 x TP8  least loaded  TTFT 5 s:  22.5/s = 1.41 per GPU
  4 x TP4  least loaded, by request count    TTFT 1 s:  19.0/s = 1.19 per GPU   (the signal matters: pending work above, request count here)
the same fleets when prompt lengths are exponential (mean about 1,000 tokens), TTFT 1 s:
  4 x TP4                    least loaded:  17.0/s = 1.06 per GPU
  2 x TP8                    least loaded:  16.0/s = 1.00 per GPU
  4 x TP4, by request count  least loaded:  10.0/s = 0.62 per GPU
```

Behind a router, the narrow replicas win at the one-second objective too: 22.5 requests per second against 19.5. Four queues fed by a load-aware router behave more like one big queue than four independent ones, so the wide replica's advantage disappears and its communication cost remains. A single-replica test therefore overstates the case for wide replicas: test the layout you will run behind the router you will run. This is my model with Poisson arrivals; real arrivals are burstier (lecture 7). Round-robin is nearly as good as least-loaded here (22.0 against 22.5) only because every prompt has 1,000 tokens. The last row reads the wrong signal: counting requests in each engine instead of pending work, the same router carries 19.0. With exponentially distributed prompt lengths the two fleets nearly tie (1.06 against 1.00 per GPU) and the request count falls to 0.62. What the router reads matters as much as the layout.

The wide layout still wins in three cases: when the inter-token objective is below what a narrow replica's step can reach (block 3's step is 22.0 ms on 4 GPUs and 11.9 ms on 8, so a 20 ms objective at that batch needs 8); when the cache pool decides (8 GPUs have three times the pool of 4); and when the model does not fit on the narrower replica. The Scaling Book and DistServe agree on the principle: when the model fits, replication is a competitive way to scale throughput and to cut queueing delay [ScalingBook][DistServe].

![[diagram: 08-replicas-vs-shards | Goodput per GPU for the same GPUs cut into replicas of 4 or of 8, from the simulation of this lecture. One replica on its own favors the wide layout under a tight first-token objective. Behind a router, 4-GPU replicas carry more per GPU.]]

## 7. Expert parallelism for mixture-of-experts models

A **mixture-of-experts** (MoE) model replaces each layer's feed-forward block with many small ones, called experts, and a router that sends each token to a few of them. Lecture 1 gave the consequence for decode: all experts must be in memory, but a token uses only $k$ of the $E$, so the batch needed to make the weights compute-bound grows by $E/k$. DeepSeek-V3 is the worked case: 671 billion parameters, 37 billion active per token, 61 layers, the first three dense and the rest MoE, each with 1 shared expert and 256 routed ones, 8 routed experts per token [DSV3]. The block counts it with lecture 1's method.

```python
# Block 10: a mixture-of-experts model, DeepSeek-V3's published shape (671B parameters, 37B active; arXiv 2412.19437), counted by the lecture-1 method
E, K, LAYERS_MOE, D, FF = 256, 8, 58, 7168, 2048               # routed experts, active per token, MoE layers (61 minus 3 dense), hidden size, expert FFN size
per_expert = 3 * D * FF                                        # gate, up and down projections of one SwiGLU expert
routed = per_expert * E * LAYERS_MOE
print(f"one expert {per_expert/1e6:.1f}M parameters; routed experts {routed/1e9:.0f}B of 671B ({routed/671e9:.0%}); read per token if only 8+1 experts ran: {LAYERS_MOE*per_expert*(K+1)/1e9:.1f}B")
print("distinct experts a decode step must read, if routing were uniform (my assumption), against tokens in the step:")
for B in (1, 8, 32, 128, 512, 2048):
    touched = E * (1 - (1 - K / E) ** B)                       # expected number of experts hit at least once by B tokens
    print(f"  {B:5d} tokens: {touched:5.0f} of {E} experts read ({touched/E:4.0%} of the expert weights); tokens per expert {B*K/E:6.1f}")
print(f"the lecture-1 knee grows by E/k = {E//K}: a weight matrix is compute-bound only above about {E//K} x 295 = {E//K*295:,} tokens per step on an H100 (all experts together)")
# DeepSeek-V3's decode unit (section 3.4.2): 320 GPUs, one routed expert each (EP320), data-parallel attention (DP80 with TP4); 'usually within 256 tokens' per expert
print("tokens per expert at 8,192 tokens in the whole step (the paper says each expert's batch is usually within 256):", round(8192 * K / E))
# All-to-all traffic per MoE layer in bf16 (my arithmetic, a rough estimate: the paper's kernels send a token once per target node, at most M = 4 nodes, and dispatch in lower precision)
per_token_layer = 4 * 2 * D * 2                                # at most 4 node-copies out and 4 back, 7,168 bf16 values each
rank_tokens = 8192 // 80                                       # tokens one of the 80 data-parallel attention ranks holds in a step
bytes_step = per_token_layer * LAYERS_MOE * rank_tokens
print(f"per token and MoE layer {per_token_layer/1e3:.0f} KB; one rank's step ({rank_tokens} tokens, {LAYERS_MOE} layers) moves about {bytes_step/1e9:.2f} GB: {1e3*bytes_step/50e9:.1f} ms at 50 GB/s of InfiniBand,")
print(f"against {1e3*LAYERS_MOE*per_expert/3.35e12:.2f} ms to read one expert per layer at one byte per weight from H100 memory (my assumption): in expert-parallel decode the all-to-all, not the weight read, sets the step")
```

```
one expert 44.0M parameters; routed experts 654B of 671B (97%); read per token if only 8+1 experts ran: 23.0B
distinct experts a decode step must read, if routing were uniform (my assumption), against tokens in the step:
      1 tokens:     8 of 256 experts read (  3% of the expert weights); tokens per expert    0.0
      8 tokens:    57 of 256 experts read ( 22% of the expert weights); tokens per expert    0.2
     32 tokens:   163 of 256 experts read ( 64% of the expert weights); tokens per expert    1.0
    128 tokens:   252 of 256 experts read ( 98% of the expert weights); tokens per expert    4.0
    512 tokens:   256 of 256 experts read (100% of the expert weights); tokens per expert   16.0
   2048 tokens:   256 of 256 experts read (100% of the expert weights); tokens per expert   64.0
the lecture-1 knee grows by E/k = 32: a weight matrix is compute-bound only above about 32 x 295 = 9,440 tokens per step on an H100 (all experts together)
tokens per expert at 8,192 tokens in the whole step (the paper says each expert's batch is usually within 256): 256
per token and MoE layer 115 KB; one rank's step (102 tokens, 58 layers) moves about 0.68 GB: 13.6 ms at 50 GB/s of InfiniBand,
against 0.76 ms to read one expert per layer at one byte per weight from H100 memory (my assumption): in expert-parallel decode the all-to-all, not the weight read, sets the step
```

The routed experts hold 97 percent of the parameters, so a step that touches them all reads nearly the whole model, though each token uses only 23 billion parameters of experts. How many a step touches depends on the batch. If routing were uniform (an assumption; real routers are not), 32 tokens touch 64 percent of the experts and 128 tokens 98 percent, and the knee is $32 \times 295$ tokens on an H100. So MoE serving wants very large batches, and so many GPUs that the weights are a small share of each one's memory.

![[diagram: 08-moe-experts-touched | The share of a layer's 256 experts that one decode step must read, against the tokens in the step, if routing were uniform. Small batches read a fraction of the weights; from about 128 tokens, nearly all of them.]]

**Expert parallelism** (EP) gives each GPU a subset of the experts. A token's activations are sent to the GPUs holding its experts (a **dispatch**) and the results come back (a **combine**): two all-to-all exchanges per MoE layer, in which every GPU sends different data to every other. Attention usually runs data-parallel, each rank holding its own requests, while the experts are sharded across all ranks. In vLLM the EP size is tensor parallel size times data parallel size, the ranks' forward passes must stay aligned, and a rank with no requests still runs empty passes so the others do not wait [vLLM]. DeepSeek's published layout, on H800 GPUs with NVLink inside a node and InfiniBand between nodes, is two separate units: a prefill unit of 32 GPUs (attention with tensor parallelism 4 and sequence parallelism, data parallelism 8, experts over 32 GPUs) and a decode unit of 320 GPUs (tensor parallelism 4, data parallelism 80, one routed expert per GPU, 64 GPUs hosting redundant and shared experts) [DSV3]. Per expert, the paper says, the batch in decode is usually within 256 tokens, and the bottleneck is memory access, not arithmetic [DSV3].

Two costs set the design. The first is traffic. NVLink gave 160 GB/s and InfiniBand 50 GB/s on their cluster, so each token is sent to at most 4 nodes (node-limited routing) [DSV3]. My rough estimate for one rank's decode step, in 16-bit numbers, one copy per node and no overlap, is 13.6 ms of all-to-all against under a millisecond of expert reading; the true figure could be several times smaller or twice as large, and is still larger than the read. The paper overlaps the two by processing two micro-batches at once [DSV3]. So in expert-parallel decode the all-to-all, not the weight read, is the cost to watch. The second is imbalance: if popular experts sit on a few GPUs, every other GPU waits at the next all-to-all. DeepSeek duplicates the heavily loaded experts on spare GPUs, 32 extra in prefill, and re-picks them from online statistics about every 10 minutes [DSV3]. A unit of 320 GPUs is one replica: a single unit of scaling and of failure.

## 8. Routing across replicas

With several replicas, a **router** decides which replica's queue each request joins. It sits above lecture 3's per-engine scheduler, and its choice decides how much work every replica does. Its inputs are what the replicas export (queue length, running requests, cache use, prefix-cache state: lecture 7's table). vLLM's built-in data-parallel balancing looks at each engine's running and waiting queues, and its page says KV-cache-aware routing could be added [vLLM]. The Kubernetes Gateway API Inference Extension defines an endpoint picker that routes on model-server metrics such as prefix-cache state [GAIE]. llm-d's router filters, scores and picks endpoints, with priority queues and fair share [LLMD].

Five policies cover most of the design space. **Round-robin** takes the replicas in turn. **Least loaded** picks the replica with the least pending work. **Power of two choices** samples two replicas at random and takes the less loaded; for random arrivals two choices give an exponential improvement over one, and a third only a constant factor more [P2C]. **Prefix affinity** sends requests with the same prefix to the same replica, so that its cache serves them. **Affinity with spill** does that unless the target is too busy. Ray Serve's `PrefixCacheAffinityRouter` is of this kind: it matches prefixes only while queue lengths are balanced and otherwise uses power of two choices [RayPrefix]. Preble's E2 rule reuses a cached prefix when it is longer than the rest of the prompt, and otherwise picks the least-loaded GPU [Preble].

The block simulates 8 replicas of 4 GPUs. Each request is a shared prefix of 1,500 tokens plus a 200-token question; prefix popularity follows a Zipf law over 600 prefixes; each replica caches up to 100 prefixes with LRU eviction, coarser than lecture 2's block-level cache. "Spill at 600" means affinity yields when the holder has more than 600 tokens of extra pending work.

```python
# Block 9: routing across 8 replicas with prefix caches (my model). Each request = a shared prefix of 1,500 tokens + a 200-token question.
NP, PLEN, QLEN, SLOTS = 600, 1500, 200, 100                    # distinct prefixes, prefix tokens, question tokens, prefixes one replica's cache can hold
ZW = [1 / (i + 1) for i in range(NP)]                          # Zipf popularity: prefix i is asked 1/(i+1) as often as prefix 0
def make_req_factory(rng, hot=0.0):
    def mk(T):
        p = 0 if rng.random() < hot else rng.choices(range(NP), ZW)[0]          # `hot`: share of all traffic that asks for the one hottest prefix
        return dict(prompt=PLEN + QLEN, prefix=p, plen=PLEN)
    return mk
def p_affinity(rng): return lambda q, reps, v: q["prefix"] % len(reps)
def p_spill(limit):                                              # prefix affinity unless the holder is busier than the idlest replica by `limit`
    def make(rng):
        fallback = p_p2c(rng)
        def route(q, reps, v):
            holders = [i for i, r in enumerate(reps) if q["prefix"] in r.cache] or [q["prefix"] % len(reps)]
            k = min(holders, key=lambda i: v[i])
            return k if v[k] - min(v) <= limit else fallback(q, reps, v)
        return route
    return make
POLICIES = {"round-robin": p_rr, "least loaded": p_least, "power of two": p_p2c, "prefix affinity": p_affinity, "affinity, spill at 600": p_spill(600)}

def routing_run(policy, n_rep, per_rep_rate, seed, hot=0.0, horizon=90, stale=0.0, count_sends=False):
    rng = random.Random(seed); reps = [Replica(4, rng, budget=256, cache_slots=SLOTS) for _ in range(n_rep)]
    run_fleet(reps, poisson_arrivals(per_rep_rate * n_rep, horizon, rng), policy(random.Random(seed + 7)), make_req_factory(rng, hot), rng, stale, count_sends)
    m = goodput_stats(reps, warm=15)
    m["hit"] = sum(r.hit_tokens for r in reps) / sum(r.prompt_tokens for r in reps); m["busiest"] = max(r.served for r in reps) / sum(r.served for r in reps)
    return m
def report(title, n_rep, rate, hot=0.0, stale=0.0, seeds=(1, 2)):
    print(title)
    for name, pol in POLICIES.items():
        ms = [routing_run(pol, n_rep, rate, s, hot, stale=stale) for s in seeds]
        print(f"  {name:24s} cache hit {st.mean(m['hit'] for m in ms):5.1%}  p99 TTFT {st.mean(m['p99'] for m in ms)*1e3:6.0f} ms  within 1 s {st.mean(m['ttft_ok'] for m in ms):6.1%}  busiest replica {st.mean(m['busiest'] for m in ms):5.1%} of requests")
report("8 replicas of TP4, 7 requests/s each, Zipf prefixes", 8, 7.0)
report("same, but 35 percent of all traffic asks for one prefix (6 requests/s each)", 8, 6.0, hot=0.35)
print("hit rate as the fleet grows at the same load per replica (one seed, 60 s):")
for n in (4, 16, 32):
    print(f"  {n:2d} replicas:", ", ".join(f"{name} {routing_run(POLICIES[name], n, 3.5, 1, horizon=60)['hit']:.1%}" for name in ("round-robin", "prefix affinity")))
print("the router sees loads that are `stale` seconds old (6.5 requests/s each, three seeds; share of requests within 1 s):")
for stale in (0.0, 1.0, 3.0):
    cols = (("least loaded", "least loaded", False), ("power of two", "power of two", False), ("round-robin", "round-robin", False), ("least loaded + counts its sends", "least loaded", True))
    print(f"  {stale:.0f} s old: " + ", ".join(f"{label} {st.mean(routing_run(POLICIES[name], 8, 6.5, s, stale=stale, count_sends=cs)['ttft_ok'] for s in (1, 2, 3)):.1%}" for label, name, cs in cols))
```

```
8 replicas of TP4, 7 requests/s each, Zipf prefixes
  round-robin              cache hit 51.4%  p99 TTFT   5080 ms  within 1 s  49.0%  busiest replica 12.5% of requests
  least loaded             cache hit 51.4%  p99 TTFT   2776 ms  within 1 s  65.3%  busiest replica 13.2% of requests
  power of two             cache hit 52.1%  p99 TTFT   2919 ms  within 1 s  71.3%  busiest replica 13.1% of requests
  prefix affinity          cache hit 78.3%  p99 TTFT   1624 ms  within 1 s  96.3%  busiest replica 22.8% of requests
  affinity, spill at 600   cache hit 73.8%  p99 TTFT    385 ms  within 1 s 100.0%  busiest replica 13.3% of requests
same, but 35 percent of all traffic asks for one prefix (6 requests/s each)
  round-robin              cache hit 63.5%  p99 TTFT    574 ms  within 1 s 100.0%  busiest replica 12.5% of requests
  least loaded             cache hit 62.9%  p99 TTFT    324 ms  within 1 s 100.0%  busiest replica 13.0% of requests
  power of two             cache hit 63.1%  p99 TTFT    452 ms  within 1 s 100.0%  busiest replica 13.2% of requests
  prefix affinity          cache hit 78.7%  p99 TTFT  37032 ms  within 1 s  49.7%  busiest replica 49.9% of requests
  affinity, spill at 600   cache hit 76.7%  p99 TTFT    312 ms  within 1 s 100.0%  busiest replica 13.6% of requests
hit rate as the fleet grows at the same load per replica (one seed, 60 s):
   4 replicas: round-robin 45.3%, prefix affinity 60.2%
  16 replicas: round-robin 45.4%, prefix affinity 75.3%
  32 replicas: round-robin 45.6%, prefix affinity 80.5%
the router sees loads that are `stale` seconds old (6.5 requests/s each, three seeds; share of requests within 1 s):
  0 s old: least loaded 89.0%, power of two 90.8%, round-robin 84.5%, least loaded + counts its sends 89.0%
  1 s old: least loaded 14.9%, power of two 79.8%, round-robin 84.5%, least loaded + counts its sends 86.9%
  3 s old: least loaded 4.8%, power of two 62.6%, round-robin 84.5%, least loaded + counts its sends 85.4%
```

At 7 requests per second per replica, a rate that stresses the fleet, round-robin gets a 51 percent hit rate and 49 percent of requests within one second. Affinity lifts them to 78 and 96 percent, because a cached request skips most of its prefill, the largest share of the work. Affinity with spill reaches 100 percent. Least-loaded and power of two come out between (65 and 71 percent within one second) and leave the hit rate alone, since they ignore where the prefix is. Three more results matter.

First, **a hot prefix breaks plain affinity.** When one prefix takes 35 percent of the traffic, plain affinity puts 49.9 percent of all requests on one replica; half the requests exceed one second and the p99 is 37 seconds. Spill sends the overflow to other replicas, which then cache the hot prefix too: the hit rate stays at 77 percent and the busiest replica at 13.6 percent of the requests. Lecture 2's toy showed the same imbalance.

Second, **the hit rate under round-robin does not improve with more replicas.** Each replica holds the same hot prefixes, so the fleet stores about 100 distinct ones however many GPUs it has. Under affinity the caches add up: at 32 replicas the hit rate is 80.5 percent against 45.6. This is lecture 2's forty-replica problem.

Third, **stale information makes the "best" choice the worst.** In the last lines the router sees loads that are 1 second old, as when it scrapes metrics, and by default does not count what it has sent since (the code says so). Least-loaded sends every request in that second to the replica that looked emptiest, and falls from 89 to 15 percent within one second; power of two choices loses less (91 to 80), and round-robin, which ignores load, holds 84.5. Mitzenmacher predicted this for loads posted periodically and found two random choices robust [OldInfo]; this is my simulation. Two cures: a router that adds the work it sends to its picture does not herd (the last column, 87 percent at 1 s and 85 at 3 s), and several routers that cannot see each other's sends should use a rule that spreads.

**Cache salt and tenants.** Lecture 2's `cache_salt` lets only requests with the same salt share blocks, so a router that wants hits should key affinity on the salt first and the prefix second (my inference from lecture 2's hashing scheme; I found no router that documents it).

### Fairness across replicas

Lecture 3's Virtual Token Counter is a per-engine algorithm. Across replicas the counters must live somewhere. The VTC paper sketches the answer: a central dispatcher keeps the counters, and synchronizing counters updated by many engines is left as future work [VTC]. That works only if requests wait in front of the replicas and are handed over late. A replica that already holds a backlog serves it first come first served, and fairness is lost before the engine sees the request. The block builds the central version with a late-binding queue, for a heavy tenant (90 percent of requests) and a light one in an overloaded fleet; each request is charged up front its prompt plus twice an expected 200 output tokens, lecture 3's weights (lecture 3 charges output as it is generated).

```python
# Block 9b: fairness across replicas. A heavy tenant (90 percent of requests) overloads 4 TP4 replicas; a light tenant (10 percent) sends the same requests. (my model)
def central(reps, arrivals, tenants, fair, limit=512):
    """One queue in front of the replicas ('late binding'): a request is handed to the least-loaded replica only when that replica has less than `limit`
    tokens of work waiting. `fair` picks the waiting request of the tenant that has received the least service (a Virtual Token Counter, lecture 3); otherwise first come first served."""
    waiting, served, i, now = [], [0.0, 0.0], 0, 0.0
    while i < len(arrivals) or waiting or any(r.busy() for r in reps):
        busy = [r for r in reps if r.busy()]
        if i < len(arrivals) and (not busy or arrivals[i] <= min(r.now for r in busy)):
            now = arrivals[i]; waiting.append((now, tenants[i])); i += 1
        elif busy:
            r = min(busy, key=lambda r: r.now); r.step(); now = r.now
        while waiting:
            k = min(range(len(reps)), key=lambda j: reps[j].load)
            if reps[k].load >= limit: break
            j = min(range(len(waiting)), key=lambda j: (served[waiting[j][1]], waiting[j][0])) if fair else 0
            arr, ten = waiting.pop(j); served[ten] += 1000 + 2 * 200            # charge prompt tokens plus twice the expected output up front (lecture 3's weights)
            reps[k].enqueue(arr, prompt=1000, tenant=ten, at=now)
def fairness(mode, seed=1, rate=30.0, horizon=120):
    rng = random.Random(seed); reps = [Replica(4, rng, budget=256) for _ in range(4)]
    arr = poisson_arrivals(rate, horizon, rng); ten = [int(rng.random() < 0.1) for _ in arr]       # tenant 1 is the light one
    if mode == "round-robin, first come first served":
        for k, (T, tn) in enumerate(zip(arr, ten)):
            for r in reps:
                while r.busy() and r.now <= T: r.step()
            reps[k % 4].enqueue(T, prompt=1000, tenant=tn)
        for r in reps:
            while r.busy(): r.step()
    else: central(reps, arr, ten, fair=(mode == "central queue, fair share"))
    out = {}
    for tn in (0, 1):
        xs = sorted(x for r in reps for a, x, t in r.ttft if t == tn and a > 10); out[tn] = (len(xs), st.mean(xs), xs[int(.99 * (len(xs) - 1))])
    return out
print("30 requests/s offered to 4 TP4 replicas (their goodput is about 13): time to first token by tenant")
for mode in ("round-robin, first come first served", "central queue, first come first served", "central queue, fair share"):
    o = fairness(mode)
    print(f"  {mode:40s} heavy: mean {o[0][1]:5.1f} s, p99 {o[0][2]:5.1f} s | light: {o[1][0]:3d} requests, mean {o[1][1]:5.2f} s, p99 {o[1][2]:5.2f} s")
```

```
30 requests/s offered to 4 TP4 replicas (their goodput is about 13): time to first token by tenant
  round-robin, first come first served     heavy: mean  12.8 s, p99  24.9 s | light: 326 requests, mean 13.07 s, p99 24.13 s
  central queue, first come first served   heavy: mean  13.0 s, p99  24.5 s | light: 326 requests, mean 13.22 s, p99 24.45 s
  central queue, fair share                heavy: mean  14.4 s, p99  24.7 s | light: 326 requests, mean  0.31 s, p99  0.39 s
```

With round-robin the light tenant waits as long as everyone, 13 seconds, because the heavy tenant's backlog is in every replica's queue. A central queue in first-come order changes nothing. With fair share the light tenant's requests are served in 0.31 seconds and the heavy tenant absorbs the queue (14.4 seconds); the total work is unchanged. This is my toy of the idea, not the paper's result.

![[diagram: 08-routing-policies | Eight replicas with prefix caches at 7 requests per second each, from the simulation of this lecture. Left: share of requests whose first token took longer than one second (waste). Right: share of prompt tokens served from a prefix cache (the KV cache).]]

## 9. Disaggregated prefill and decode as placement

Lecture 1 (section 10) gave the argument for running prefill and decode on different GPUs and when it pays; it is not repeated here. What remains is placement. A **prefill pool** and a **decode pool** are two fleets, each with its own parallelism and size, joined by a link that carries every prompt's KV cache from one to the other. DistServe's placement algorithm takes the link into account: with 25 Gb/s between nodes it kept both phases on the same node and moved the cache over NVLink [DistServe].

The block sizes the link for the 70B model, at 327,680 bytes of cache per token (lecture 2), and the ratio of the two pools.

```python
# Block 12: disaggregated placement for the 70B model: what moves, how long it takes, and how many GPUs each phase needs (my model; TP4 pools)
LINKS = {"NVLink, 450 GB/s each way": 450e9, "PCIe Gen5, 64 GB/s each way": 64e9, "InfiniBand 400 Gb/s, 50 GB/s": 50e9, "Ethernet 25 Gb/s, 3.1 GB/s": 3.125e9}
print("KV transfer of one prompt (327,680 bytes per token) against the prefill that made it (TP4, one pass, no chunking)")
for T in (1000, 8000):
    pre = step_s(4, T)[0]; nbytes = T * L70["kv"]
    print(f"  {T:5d} tokens: {nbytes/1e9:5.2f} GB, prefill {1e3*pre:5.0f} ms; transfer " + ", ".join(f"{1e3*nbytes/bw:6.1f} ms" for bw in LINKS.values()) + "  (" + " | ".join(n.split(',')[0] for n in LINKS) + ")")
print(f"link capacity needed for 20 prompts/s of 1,000 tokens: {20*1000*L70['kv']/1e9:.1f} GB/s = {20*1000*L70['kv']*8/1e9:.0f} Gb/s")

def phase_seconds(prompt, out, t=4, batch=64, pool=419_006):
    """Replica-seconds one request needs in each phase on TP4 replicas: one prefill pass, and its share of decode steps in a batch limited by the cache pool (lecture 2)."""
    pre = step_s(t, prompt)[0]
    n = max(1, min(batch, pool // (prompt + out)))                 # concurrent decoders the pool allows
    dec = out * step_s(t, n, n * (prompt + out // 2))[0] / n
    return pre, dec, n
print("prefill : decode replicas needed to keep both pools equally busy, by traffic shape (TP4 replicas)")
for name, p, o in (("chat", 1000, 200), ("summarize", 4000, 500), ("RAG over long documents", 8000, 300), ("reasoning", 500, 4000)):
    pre, dec, n = phase_seconds(p, o)
    print(f"  {name:24s} {p:5d} in, {o:5d} out: prefill {1e3*pre:6.0f} ms, decode {1e3*dec:6.0f} ms per request (batch {n:2d}) -> {pre/dec:5.2f} : 1")
```

```
KV transfer of one prompt (327,680 bytes per token) against the prefill that made it (TP4, one pass, no chunking)
   1000 tokens:  0.33 GB, prefill   132 ms; transfer    0.7 ms,    5.1 ms,    6.6 ms,  104.9 ms  (NVLink | PCIe Gen5 | InfiniBand 400 Gb/s | Ethernet 25 Gb/s)
   8000 tokens:  2.62 GB, prefill  1047 ms; transfer    5.8 ms,   41.0 ms,   52.4 ms,  838.9 ms  (NVLink | PCIe Gen5 | InfiniBand 400 Gb/s | Ethernet 25 Gb/s)
link capacity needed for 20 prompts/s of 1,000 tokens: 6.6 GB/s = 52 Gb/s
prefill : decode replicas needed to keep both pools equally busy, by traffic shape (TP4 replicas)
  chat                      1000 in,   200 out: prefill    132 ms, decode     71 ms per request (batch 64) ->  1.87 : 1
  summarize                 4000 in,   500 out: prefill    524 ms, decode    241 ms per request (batch 64) ->  2.17 : 1
  RAG over long documents   8000 in,   300 out: prefill   1047 ms, decode    218 ms per request (batch 50) ->  4.81 : 1
  reasoning                  500 in,  4000 out: prefill     67 ms, decode   1644 ms per request (batch 64) ->  0.04 : 1
```

A 1,000-token prompt makes 0.33 GB of cache. Over NVLink it moves in under a millisecond, over InfiniBand in about 7 ms, against a prefill of 132 ms. Over 25 Gb/s Ethernet it takes 105 ms, nearly the prefill itself, and 839 ms for 8,000 tokens. Twenty such prompts per second need 6.6 GB/s (52 Gb/s) of sustained link capacity. The pools' ratio follows the traffic: about 1.9 prefill replicas per decode replica for chat in this model, 4.8 for documents with short answers, 0.04 (25 decode replicas per prefill replica) for long reasoning outputs. A ratio that drifts with traffic is the operational price; in return each pool scales on its own signal, prefill on queue depth and decode on cache use. Each pool also needs its own spare (section 11).

![[diagram: 08-phase-ratio | Prefill replicas per decode replica that keep both pools equally busy, for four traffic shapes, in this lecture's model. Prefill-heavy shapes lean right (prefill work), decode-heavy ones left (decode work).]]

The vLLM documentation says it plainly: its disaggregated prefilling is experimental, it is for tuning time to first token and inter-token latency separately and for controlling the tail of inter-token latency, and it "does not improve throughput" [vLLM]. No source I opened compares disaggregation with chunked prefill on one workload with the same hardware, so choose by measuring, not by the figure in a paper.

## 10. Hardware for each phase

Prefill is limited by arithmetic and decode by memory bandwidth and capacity (lecture 1), so the phases value different specifications: bandwidth and capacity per dollar for a decode-heavy service, arithmetic per dollar for a prefill-heavy one. The block sets NVIDIA's specifications beside Modal's per-second prices converted to hours [ModalPricing][NvidiaGPUs]. The 8-bit rate is INT8 for the A100 and FP8 for the others, dense (half the sparse figures the pages headline).

```python
# Block 13: which GPU for which phase (specs: NVIDIA pages read 25 Nov 2026; prices: Modal's per-second GPU list read 26 Nov 2026 x 3600, my arithmetic)
HW = {  # HBM TB/s, HBM GB, dense 8-bit TFLOP/s (INT8 on A100, FP8 on the rest), NVLink GB/s each way, Modal $ per GPU-hour
    "A100 80GB": (2.039, 80, 624, 300, 0.000694 * 3600), "H100 SXM": (3.35, 80, 1979, 450, 0.001097 * 3600),
    "H200 SXM": (4.8, 141, 1979, 450, 0.001261 * 3600), "B200": (8.0, 180, 4500, 900, 0.001736 * 3600)}
PRICE_RANGE = {"A100 80GB": (2.19, 3.19), "H100 SXM": (3.95, 4.59), "H200 SXM": (4.54, 5.29), "B200": (6.25, 7.99)}   # cheapest and dearest of Modal, RunPod (12 Nov 2026), Lambda 8-GPU (26 Nov 2026)
print(f"{'GPU':10s} {'$/hr':>5s} {'TB/s per $/hr':>14s} {'GB per $/hr':>12s} {'8-bit TFLOP/s per $/hr':>23s}   {'$/hr, dearest list':>18s}")
for n, (bw, gb, tf, nv, price) in HW.items():
    print(f"{n:10s} {price:5.2f} {bw/price:14.2f} {gb/price:12.1f} {tf/price:23.0f}   {PRICE_RANGE[n][1]:18.2f}")
print("\n70B in 16 bits at batch 32 and 2,000 cached tokens each, decode only, fewest GPUs that fit (my model; collectives at alpha = 8 us; 16-bit rate taken as half the 8-bit rate)")
for n, (bw, gb, tf, nv, price) in HW.items():
    gpu = dict(bw=bw * 1e12, flops=tf * 1e12 / 2, mem=gb * 1e9, link=nv * 1e9)
    t = next(t for t in (1, 2, 4, 8) if t * gb * 1e9 * .92 - w70 - t * 4e9 > 0)
    pool = t * gb * 1e9 * .92 - w70 - t * 4e9; batch = min(32, int(pool / L70["kv"] // 2000))
    s = step_s(t, batch, batch * 2000, gpu=gpu)[0]
    print(f"{n:10s} TP{t}: pool {pool/L70['kv']/1e3:5.0f}K tokens, batch {batch:2d}, step {1e3*s:5.1f} ms, {batch/s:6.0f} tokens/s, ${price*t/(batch/s*3600)*1e6:5.2f} per million output tokens")
print("prefill only, at 40 percent of peak 16-bit arithmetic (my assumption): dollars per million prompt tokens")
for n, (bw, gb, tf, nv, price) in HW.items():
    print(f"{n:10s} ${price * 2 * L70['P'] * 1e6 / (tf * 1e12 / 2 * 0.4 * 3600):5.2f}", end="   ")
print()
```

```
GPU         $/hr  TB/s per $/hr  GB per $/hr  8-bit TFLOP/s per $/hr   $/hr, dearest list
A100 80GB   2.50           0.82         32.0                     250                 3.19
H100 SXM    3.95           0.85         20.3                     501                 4.59
H200 SXM    4.54           1.06         31.1                     436                 5.29
B200        6.25           1.28         28.8                     720                 7.99

70B in 16 bits at batch 32 and 2,000 cached tokens each, decode only, fewest GPUs that fit (my model; collectives at alpha = 8 us; 16-bit rate taken as half the 8-bit rate)
A100 80GB  TP4: pool   419K tokens, batch 32, step  21.6 ms,   1483 tokens/s, $ 1.87 per million output tokens
H100 SXM   TP4: pool   419K tokens, batch 32, step  13.8 ms,   2320 tokens/s, $ 1.89 per million output tokens
H200 SXM   TP2: pool   337K tokens, batch 32, step  18.4 ms,   1735 tokens/s, $ 1.45 per million output tokens
B200       TP1: pool    63K tokens, batch 31, step  20.2 ms,   1536 tokens/s, $ 1.13 per million output tokens
prefill only, at 40 percent of peak 16-bit arithmetic (my assumption): dollars per million prompt tokens
A100 80GB  $ 0.78   H100 SXM   $ 0.39   H200 SXM   $ 0.45   B200       $ 0.27
```

For bandwidth per dollar, the B200 (1.28 TB/s per dollar-hour) and H200 (1.06) lead the A100 (0.82) and the H100 (0.85). For arithmetic per dollar the order is B200 (720), H100 (501), H200 (436) and A100 (250). The H200 has the H100's arithmetic and 43 percent more bandwidth, and 141 GB, for 15 percent more per hour on this list, so it is the decode GPU of the two. The model's per-token costs agree. For decode of the 70B model at batch 32 and 2,000 cached tokens, in 16 bits, the H200 needs two GPUs and not four, so fewer collectives and a bigger cache per GPU: \$1.45 per million output tokens against \$1.89 on H100 and \$1.87 on A100. The B200 fits the whole model in one GPU (141 of 180 GB) and costs \$1.13, but its cache pool is only 63,000 tokens, so it is limited to about 31 requests of 2,000 tokens; for long contexts the memory, not the price, decides. For prefill at 40 percent of peak (my assumption), the cost per million prompt tokens is \$0.78 on A100, \$0.39 on H100, \$0.45 on H200 and \$0.27 on B200. These are model outputs, not a benchmark; the B200's 16-bit rate is taken as half its FP8 rate, as for Hopper, since its page lists none.

The Splitwise authors used this difference: prompt phase on H100 machines, token generation on A100 ones, noting that from A100 to H100 memory bandwidth grew 1.64 times while the cost of a machine grew 2.16 times (their Table I). They report 1.4 times the throughput at 20 percent lower cost, or 2.35 times at the same cost and power, in simulation on production traces [Splitwise]: one group's claim on its workload. Prices matter as much as the arithmetic: the three lists I read (Modal, Runpod on 12 November, Lambda) differ by 16 to 46 percent for the same GPU, from \$2.19 to \$3.19 an hour for an A100 80 GB [ModalPricing][RunPodPricing][LambdaPricing]. Redo the block with your own prices.

## 11. Autoscaling, warm pools and failures

**What to scale on.** Use signals that rise before the objective is missed: waiting requests, the in-flight count, the token backlog. Lecture 3's Little's law ties them to capacity: the in-flight count is the arrival rate times the time a request spends in the system, so the capacity test of block 7 gives the target. At 3 requests per second one 4-GPU replica holds 14.3 requests in flight; hold that count per replica. The Kubernetes autoscaler's rule has this form: desired replicas equal the current count times the ratio of metric to target, rounded up, with a 10 percent tolerance and, for scaling down, a 5-minute stabilization window by default [HPA]. Ray Serve holds an average of `target_ongoing_requests` per replica, with a 30-second upscale delay and a 600-second downscale delay by default [RayAutoscaling]. llm-d scales on queue depth, pool saturation and token backlog [LLMD]. Latency is a poor trigger because it moves after the damage.

The block runs three rules on a ramp from 6 to 18 requests per second in five minutes, then a plateau and a decline. All start with 3 replicas, wait out the stabilization window before scaling down, and bill a replica from launch. The "forecast" rule plans for the in-flight count expected one startup time ahead, from a least-squares slope over 150 seconds. The startup is 300 seconds (weights, compile, graph capture; lecture 7) or 60 (a warm pool).

```python
# Block 11: autoscaling a fleet of TP4 replicas through a ramp (my model; 1,000-token prompts as in lecture 7; a replica is billed from the moment it is launched)
def inflight(r): return len(r.dec) + len(r.q)                    # running + waiting requests: the L of Little's law (lecture 3)
def mean_inflight(rate, seed=1, horizon=180):
    rng = random.Random(seed); rep = Replica(4, rng, budget=256); samples = []
    for T in poisson_arrivals(rate, horizon, rng):
        while rep.busy() and rep.now <= T: rep.step()
        if T > 20: samples.append(inflight(rep))                 # Poisson arrivals see time averages
        rep.enqueue(T, prompt=1000)
    return st.mean(samples)
GOOD = 3.0                                                       # requests/s one TP4 replica carries within the objectives (block 7 found 3.25; keep a little margin)
TARGET = mean_inflight(GOOD)
print(f"at {GOOD}/s a TP4 replica holds {TARGET:.1f} requests in flight: the per-replica target for scaling on in-flight requests (Little's law: L = rate x time in system)")

def demand(t):                                                   # requests/s: calm at 6, a ramp to 18 over five minutes (2.4 per minute), a plateau, a decline
    return 6 + 12 * min(1, max(0, (t - 300) / 300)) - 10 * min(1, max(0, (t - 1000) / 300))
def ramp_arrivals(rng, horizon, top=18.0):                       # a non-homogeneous Poisson process by thinning
    t, out = 0.0, []
    while True:
        t += rng.expovariate(top)
        if t > horizon: return out
        if rng.random() < demand(t) / top: out.append(t)

def autoscaled(policy, seed=1, horizon=1600, startup=300, start=3, every=15, window=300):
    rng = random.Random(seed); new = lambda E, ready: Replica(4, rng, budget=256, ready=ready)
    everyone = [new(0, 0.0) for _ in range(start)]; live = list(everyone); launched = {id(r): 0.0 for r in live}; stopped = {}
    trace, hist, recs, nxt = [], [], [], every                              # (time, total in flight); (time, raw recommendation)
    def advance(T):
        for r in live:
            while r.busy() and r.now <= T: r.step()
    def evaluate(E):
        ready = [r for r in live if r.ready <= E]; total = sum(inflight(r) for r in ready); hist.append((E, total)); trace.append((E, len(ready), demand(E)))
        recent = [x for r in ready for a, x, _ in r.ttft if a > E - 30]
        p99 = sorted(recent)[int(.99 * (len(recent) - 1))] if len(recent) > 20 else 0.0
        raw = policy(E, total, p99, len(live), hist); recs.append((E, raw))
        want = raw if raw >= len(live) else min(len(live), max(x for t, x in recs if t > E - window))    # scale down only if every recent recommendation agrees (HPA's stabilization window)
        while want > len(live): r = new(E, E + startup); everyone.append(r); live.append(r); launched[id(r)] = E
        if want < len(live):
            idle = [r for r in live if r.ready <= E and not r.busy()]
            if idle: r = idle[0]; live.remove(r); stopped[id(r)] = E
    for T in ramp_arrivals(rng, horizon):
        while nxt <= T: advance(nxt); evaluate(nxt); nxt += every
        advance(T); ready = [r for r in live if r.ready <= T]
        ready[min(range(len(ready)), key=lambda i: ready[i].load)].enqueue(T, prompt=1000)
    for r in everyone:
        while r.busy(): r.step()
    ttft = sorted(x for r in everyone for a, x, _ in r.ttft); gpu_h = 4 * sum(stopped.get(id(r), horizon) - launched[id(r)] for r in everyone) / 3600
    return dict(ok=sum(x <= 1.0 for x in ttft) / len(ttft), p99=ttft[int(.99 * (len(ttft) - 1))], gpu_h=gpu_h, launches=len(everyone) - start, trace=trace)

LEAD = 300                                                       # seconds ahead to plan for: the replica's startup time (set per run below)
def on_latency(E, total, p99, n, hist): return n + 1 if p99 > 1.0 else n                          # add a replica while the objective is being missed
def on_inflight(E, total, p99, n, hist): return max(3, -(-int(total) // int(TARGET)))               # HPA-style: replicas = in-flight / target per replica
def on_forecast(E, total, p99, n, hist, span=150):                                    # same, for the load expected when a new replica would be ready
    pts = [(t, x) for t, x in hist if t > E - span]
    if len(pts) < 4: return max(3, -(-int(total) // int(TARGET)))
    tm, xm = st.mean(t for t, x in pts), st.mean(x for t, x in pts)
    slope = max(0.0, sum((t - tm) * (x - xm) for t, x in pts) / sum((t - tm) ** 2 for t, x in pts))   # least-squares slope of in-flight requests per second
    return max(3, -(-int(total + slope * LEAD) // int(TARGET)))
print("startup  policy                    within 1 s   p99 TTFT   GPU-hours   cost at $2.50   (2 seeds averaged)")
for startup in (300, 60):
    LEAD = startup
    for name, pol in (("scale on p99 TTFT", on_latency), ("scale on in-flight", on_inflight), ("in-flight + forecast", on_forecast)):
        rs = [autoscaled(pol, seed=s, startup=startup) for s in (1, 2)]
        print(f"{startup:5d} s  {name:22s} {st.mean(r['ok'] for r in rs):9.1%} {st.mean(r['p99'] for r in rs):9.1f} s {st.mean(r['gpu_h'] for r in rs):10.1f} {2.5*st.mean(r['gpu_h'] for r in rs):13.0f}")
```

```
at 3.0/s a TP4 replica holds 14.3 requests in flight: the per-replica target for scaling on in-flight requests (Little's law: L = rate x time in system)
startup  policy                    within 1 s   p99 TTFT   GPU-hours   cost at $2.50   (2 seeds averaged)
  300 s  scale on p99 TTFT          94.3%       1.5 s       16.9            42
  300 s  scale on in-flight         97.5%       1.3 s       15.7            39
  300 s  in-flight + forecast      100.0%       0.2 s       21.9            55
   60 s  scale on p99 TTFT          97.5%       1.3 s       10.7            27
   60 s  scale on in-flight        100.0%       0.2 s       11.8            30
   60 s  in-flight + forecast      100.0%       0.2 s       12.9            32
```

Scaling on the p99 of first-token time is worst in both cases (94 and 97.5 percent within one second), since it acts after the objective is broken. Scaling on in-flight requests nearly holds the objective but lags the ramp and then overshoots, since the backlog counts as demand; the forecast holds it fully at a cold start. The price shows: the safe cold-start fleet used 21.9 GPU-hours against 11.8 for the in-flight rule with a 60-second startup. That is lecture 7's headroom rule in numbers: the ramp adds 2.4 requests per second each minute, so five minutes of startup mean 12 requests per second, four replicas, to carry above the current load; with a 60-second start it is under one replica. With two seeds, differences of two or three points between rows are not significant; the weakness of the latency rule is. A **warm pool**, a set of pre-initialized instances kept ready to cut the delay of applications with long boot times [AWSWarmPools], trades a standing cost for a shorter lead time.

![[diagram: 08-autoscale | Demand (solid line) against the capacity of the fleet under the in-flight scaling rule, with a five-minute and a one-minute startup, in the simulation of this lecture. Capacity is the number of ready replicas times 3 requests per second. Scaling down waits for the stabilization window.]]

**Why startup is long.** The weights must reach every GPU, and lecture 7's compile and graph capture come on top. The next block counts the bytes of 141 GB over three links. The vLLM documentation lists reusing the compile cache and skipping memory profiling as ways to cut startup, and vLLM can load weights with the Run:ai Model Streamer, which reads tensors concurrently while streaming them to GPU memory [vLLM].

**What a failure takes.** With tensor parallelism one failed GPU stops the whole replica, since every all-reduce needs all of its GPUs; llm-d's orchestration uses LeaderWorkerSet, which restarts a multi-GPU group all or nothing [LLMD]. So the failure domain is the replica, and N+1 means one spare replica, which also covers a rolling deploy that takes one replica out at a time (lecture 7). For scale: Llama 3's report on 54 days of training on up to 16,384 H100 GPUs lists 419 unexpected interruptions, 58.7 percent of them GPU issues [Llama3], about 0.10 per GPU per year. That is a training cluster's figure, used here only for the order of magnitude.

```python
# Block 14: what a replica failure and a cold start cost (arithmetic; assumptions marked)
# Failures. Llama 3 405B pre-training, 54 days on up to 16,384 H100s: 419 unexpected interruptions, 58.7 percent of them GPU issues (Llama 3 paper, section 3.3.4).
per_gpu_day = 0.587 * 419 / (16_384 * 54)                       # GPU-attributed interruptions per GPU per day: a TRAINING cluster's figure, used only for the order of magnitude
q = per_gpu_day * 4 / 24                                        # share of time a GPU is out if each failure takes 4 hours to repair: MY ASSUMPTION
print(f"GPU-attributed interruptions: {per_gpu_day:.2e} per GPU-day = {365*per_gpu_day:.2f} per GPU-year; with 4 h repairs a GPU is out {q:.1e} of the time")
from math import comb
def p_short(replicas_needed, spares, t):
    """Probability that fewer than `replicas_needed` replicas are up, if each replica is down whenever any one of its t GPUs is (one GPU kills the whole replica)."""
    p, n = 1 - (1 - q) ** t, replicas_needed + spares
    return sum(comb(n, k) * p ** k * (1 - p) ** (n - k) for k in range(spares + 1, n + 1))
for t, need in ((4, 6), (8, 4)):                                # the replicas of the 30 requests/s plan in the worked example below
    print(f"  TP{t}: {need} replicas needed ({need*t} GPUs). Chance of being short with 0 spare replicas {p_short(need, 0, t):.1e}; with 1 spare {p_short(need, 1, t):.1e}; cost of the spare {100/need:.0f}% more GPUs")
# Cold start. Weights must reach every GPU: the shard of each GPU over the link its node shares (lecture 2's link speeds).
print("bytes alone, 141 GB of weights to one replica (compile and graph capture come on top):")
for name, gbs in (("25 Gb/s Ethernet", 3.125), ("NVMe-class local disk", 5.0), ("400 Gb/s InfiniBand", 50.0)):
    print(f"  {name:22s} one replica {w70/1e9/gbs:6.1f} s; ten replicas pulling from storage that delivers this in total {10*w70/1e9/gbs:7.1f} s")
```

```
GPU-attributed interruptions: 2.78e-04 per GPU-day = 0.10 per GPU-year; with 4 h repairs a GPU is out 4.6e-05 of the time
  TP4: 6 replicas needed (24 GPUs). Chance of being short with 0 spare replicas 1.1e-03; with 1 spare 7.2e-07; cost of the spare 17% more GPUs
  TP8: 4 replicas needed (32 GPUs). Chance of being short with 0 spare replicas 1.5e-03; with 1 spare 1.4e-06; cost of the spare 25% more GPUs
bytes alone, 141 GB of weights to one replica (compile and graph capture come on top):
  25 Gb/s Ethernet       one replica   45.2 s; ten replicas pulling from storage that delivers this in total   451.5 s
  NVMe-class local disk  one replica   28.2 s; ten replicas pulling from storage that delivers this in total   282.2 s
  400 Gb/s InfiniBand    one replica    2.8 s; ten replicas pulling from storage that delivers this in total    28.2 s
```

If each failure takes four hours to repair (my assumption), independent failures leave a fleet short of a replica about 0.1 percent of the time with no spare, and about one in a million with one. The spare costs 17 percent more GPUs for six 4-GPU replicas and 25 percent for four 8-GPU replicas, so the wide layout pays more for the same protection. Failures are rarely independent: a switch, a power feed, a bad deploy or a driver fault takes out several replicas at once. Size the spare for the correlated case you fear, and spread replicas over failure domains.

## Worked example

**Question.** Plan a Llama 3 70B fleet for a peak of 30 requests per second, then 100, each with 1,000 prompt tokens and 200 output tokens, on the example GPU at \$2.50 an hour. Objectives as in lecture 7: first token within 1 second (or 5) and each gap within 50 ms, for 99 percent. Lecture 7's \$2.50 is an illustrative figure, and it matches Modal's A100 80 GB price of \$0.000694 per second, which is \$2.50 an hour, on 26 November 2026 [ModalPricing].

1. **Fit.** 141 GB of weights does not fit on two GPUs. A replica has 4 GPUs (cache pool 419,006 tokens) or 8 (1.27 million), block 1.
2. **Goodput per GPU.** From the fleet test of block 8, with a least-loaded router: at the 1-second objective 1.41 requests per second per GPU for 4-GPU replicas and 1.22 for 8-GPU replicas; at 5 seconds, 1.56 and 1.41.
3. **Replicas.** Divide the peak by the goodput of a replica, round up, and add one spare.
4. **Cost.** GPUs times \$2.50 over the tokens served per hour at peak; a fleet half loaded costs twice as much per token (lecture 7).
5. **Routing.** These prompts share no prefix, so route to the least pending work (block 9 shows the cost of the other policies when work varies). With shared prefixes use affinity with spill.

```python
import math
# Block 16 (worked example): Llama 3 70B, 1,000 prompt and 200 output tokens, TTFT <= 1 s (or 5 s) and gap <= 50 ms for 99 percent; example GPU at $2.50 an hour
TOK, PRICE = 1200, 2.50
def plan(peak, slo):
    for name, t in (("4 x TP4", 4), ("2 x TP8", 8)):
        per_gpu = FLEET[name, "least loaded", slo] / 16                    # block 8: goodput per GPU of a small fleet behind a least-loaded router
        R = math.ceil(peak / per_gpu / t) + 1                              # replicas for the peak, plus one spare for a failure or a rolling deploy
        gpus = R * t
        peak_cost = gpus * PRICE * 1e6 / (3600 * peak * TOK)               # dollars per million tokens when the fleet carries the peak
        print(f"  peak {peak:3d}/s, TTFT {slo:.0f} s, TP{t}: {per_gpu:.2f}/s per GPU -> {R - 1} replicas + 1 spare = {R} replicas = {gpus:3d} GPUs; "
              f"${peak_cost:.2f} per million tokens at peak, ${2 * peak_cost:.2f} at half load; a GPU failure removes {100 / R:.0f}% of the fleet")
for peak in (30, 100):
    for slo in (1.0, 5.0): plan(peak, slo)
```

```
  peak  30/s, TTFT 1 s, TP4: 1.41/s per GPU -> 6 replicas + 1 spare = 7 replicas =  28 GPUs; $0.54 per million tokens at peak, $1.08 at half load; a GPU failure removes 14% of the fleet
  peak  30/s, TTFT 1 s, TP8: 1.22/s per GPU -> 4 replicas + 1 spare = 5 replicas =  40 GPUs; $0.77 per million tokens at peak, $1.54 at half load; a GPU failure removes 20% of the fleet
  peak  30/s, TTFT 5 s, TP4: 1.56/s per GPU -> 5 replicas + 1 spare = 6 replicas =  24 GPUs; $0.46 per million tokens at peak, $0.93 at half load; a GPU failure removes 17% of the fleet
  peak  30/s, TTFT 5 s, TP8: 1.41/s per GPU -> 3 replicas + 1 spare = 4 replicas =  32 GPUs; $0.62 per million tokens at peak, $1.23 at half load; a GPU failure removes 25% of the fleet
  peak 100/s, TTFT 1 s, TP4: 1.41/s per GPU -> 18 replicas + 1 spare = 19 replicas =  76 GPUs; $0.44 per million tokens at peak, $0.88 at half load; a GPU failure removes 5% of the fleet
  peak 100/s, TTFT 1 s, TP8: 1.22/s per GPU -> 11 replicas + 1 spare = 12 replicas =  96 GPUs; $0.56 per million tokens at peak, $1.11 at half load; a GPU failure removes 8% of the fleet
  peak 100/s, TTFT 5 s, TP4: 1.56/s per GPU -> 16 replicas + 1 spare = 17 replicas =  68 GPUs; $0.39 per million tokens at peak, $0.79 at half load; a GPU failure removes 6% of the fleet
  peak 100/s, TTFT 5 s, TP8: 1.41/s per GPU -> 9 replicas + 1 spare = 10 replicas =  80 GPUs; $0.46 per million tokens at peak, $0.93 at half load; a GPU failure removes 10% of the fleet
```

At 30 requests per second and a one-second objective, seven 4-GPU replicas (28 GPUs, \$0.54 per million tokens at peak) beat five 8-GPU replicas (40 GPUs, \$0.77): the narrow layout carries more per GPU and its spare is a smaller share of the fleet. At 100 requests per second it is 76 GPUs against 96. The wide layout is for the cases of section 6: a gap objective the narrow replica cannot meet, too small a cache pool, or a model that does not fit. Half-loaded, every figure doubles, so the estimate is only as good as the utilization forecast. The numbers are the model's; run lecture 7's load test on the real engine and GPU before ordering. To compare with a hosted API, use lecture 7's break-even formula with the hourly price of a whole replica.

## Limits and open questions

**What is established.** The mechanisms: Megatron's two all-reduces per layer, activations moving instead of weights in generation, cache sharding by head and then by request, pipelines that scale throughput and not latency, expert parallelism with an all-to-all pair per layer [Megatron][ScalingBook][ESTI][DistServe][DSV3]. The measurements that tensor-parallel returns diminish [DBBlog][NVIDIAXLA]. The routing designs of vLLM, Ray Serve, the Gateway API extension and llm-d are as their documentation describes [vLLM][RayPrefix][GAIE][LLMD].

**What is my model, not the world.** Apart from arithmetic on published shapes, the numbers of blocks 3 to 16 come from my model: a fixed collective latency of 8 microseconds, 25 to 120 microseconds across nodes, geometric output lengths, Poisson arrivals, whole-prefix caches, a pending-work router signal and a four-hour repair time. No GPU was available, so no engine was run: statements about vLLM, Ray Serve and llm-d come from their documentation, read on 26 November 2026. The model does **not** reproduce Databricks' prefill scaling (82 ms predicted, 114 measured), so treat its speedups as upper bounds. The ranking of narrow against wide replicas depends on a good router and on the request mix: with exponentially distributed prompt lengths the two fleets nearly tie; burstier traffic is worse for every layout (lecture 7). The herding result is a simulation, not a measurement of any router, and it depends on the router not counting its own sends.

**What is one group's claim.** Splitwise's 1.4 times at 20 percent lower cost and Preble's gains over other schedulers are the authors' results on their workloads [Splitwise][Preble]. DeepSeek-V3's layouts and step times are the authors' own, on their cluster [DSV3]. The Gateway API extension's statement that model-server-aware balancing "has been proven" to cut latency is the project's own claim; I saw no benchmark on its page [GAIE].

**Open.** Whether disaggregation beats a chunked single pool at equal hardware, for which I found no neutral comparison (vLLM marks its feature experimental) [vLLM]. How to keep counters in sync for fairness across many replicas, which the VTC authors leave to future work [VTC]. Which engine signal to scale on: nothing I opened evaluates in-flight against queue length or token backlog on real traffic. And how much of the tensor-parallel loss at 8 GPUs is communication, fixed per-pass time and smaller kernels: my model shows only the communication part.

## In practice

**Decisions it informs.** GPUs per replica (the fewest that fit, leave a cache pool and meet the gap objective), replicas and spares, the router and its signal, the autoscaling signal and its lead time, the GPU type, and whether to split pools.

**A concrete check.** Before ordering, run three open-loop, bursty load tests on the real hardware: one replica of each candidate size; the fleet behind your router at the planned replica count; and a ramp that matches your worst growth, with real startup time. Record goodput per GPU for both objectives.

**In a design or code review, look for:** tensor parallelism across nodes without a measured all-reduce time; a replica size chosen for fit and never re-checked against the gap objective; round-robin in front of caches; affinity without a spill rule; a router that reads load rarely and sends to the minimum; autoscaling on p99 latency; scale-to-zero with no startup budget; a spare smaller than a replica; one scaling signal for both prefill and decode pools; and one tenant's backlog in every replica's queue.

**Metrics to watch.** Per replica: waiting and running requests, cache use, preemptions, prefix hit rate (lecture 7's table). Per fleet: the busiest replica's share of requests against its fair share (a hot prefix shows here first), the spread of queue lengths, the time from scale-out decision to first request served, and on wide replicas the communication share of the step.

**Common mistakes.** Adding GPUs to a replica to raise throughput; comparing layouts with a one-replica test; testing a router with uniform prompts; scaling on a metric that moves after the objective fails; treating the spare as optional until a failed GPU removes 20 percent of capacity.

## Explain it back

<details><summary>Prompt: Explain to a colleague why a replica on 8 GPUs is not twice as fast as one on 4, and what you would measure to decide.</summary>

A good explanation covers:

- Each GPU reads half as much, so memory time halves; the two all-reduces per layer (160 per token for 70B) have a fixed latency that does not.
- In the model 1.85 times at 8 microseconds and 1.6 at 40; Databricks measured 0.74 for time to first token from 4 to 8 GPUs.
- Measure step time at your batch size and server, with the all-reduce share and MBU, for each degree.
- Choose the smallest degree that fits and meets the gap objective.
</details>

<details><summary>Prompt: Explain how the KV cache is split when a model has 8 key-value heads and you use 16 GPUs.</summary>

A good explanation covers:

- Up to 8 GPUs, one head each, no extra communication.
- Beyond that, either each head is replicated, which wastes memory and does not cut the read, or the cache is also split by request.
- The request split needs two all-to-alls per attention layer on small activations, which pays in decode because the cache is large and the activations are small, and not in prefill.
- In the model the read halves (5.4 to 2.7 ms) for about 1.3 ms of all-to-all.
</details>

<details><summary>Prompt: Explain why least-loaded routing can be the worst policy, and what to use instead.</summary>

A good explanation covers:

- The router's picture is delayed: with loads one second old, all requests in that second go to the replica that looked emptiest (89 to 15 percent within one second in the simulation).
- Power of two choices picks between two random replicas, so it spreads (91 to 80 percent); it is exponentially better than one random choice for fresh information.
- Prefix affinity adds cache hits but creates hot replicas; spill when the holder is busier by a threshold.
- The signal should be pending work, not the count of requests.
</details>

<details><summary>Prompt: Explain how you would autoscale a fleet of 70B replicas that take five minutes to start.</summary>

A good explanation covers:

- Scale on a leading signal: in-flight requests per replica against the target from the capacity test (Little's law), not on latency.
- Headroom equals growth times startup time: 2.4 requests per second per minute and five minutes is 12 per second.
- A warm pool or a faster start cuts the headroom; in the model it nearly halves the GPU-hours.
- Scale down slowly (a stabilization window), and keep one spare replica because a GPU failure takes the whole replica.
</details>

## Interview questions

<details><summary>Question: Why not just add more GPUs with tensor parallelism to cut latency? What do you get going from 4 to 8?</summary>

**Model answer.** More GPUs split the weight read, so the memory time falls in proportion. But each layer needs two all-reduces, and in decode their cost is a fixed latency, not bandwidth: for the 70B model 16 microseconds per layer against 110 to 220 microseconds of reading, so communication is 8 percent of the step on 4 GPUs and 15 percent on 8. The model gives 1.85 times at 8 microseconds, 1.6 at 40. Measurements are worse: Databricks got 154 to 114 ms for time to first token from 4 to 8 A100-40GB GPUs, a factor of 0.74, with MBU falling as shards shrink; NVIDIA found about 23 percent of 8-way decode in the all-reduce. Returns diminish and the cost per token rises. Use the smallest degree that fits and meets the gap objective, and add replicas for throughput.

**Common weak answer.** "More GPUs means more bandwidth, so it scales linearly." It ignores the fixed synchronization.

**Follow-up.** When is a higher degree still right? When the model does not fit, when the cache pool is too small, or when the gap objective is below what the narrower replica's step can reach (22 ms at 4 GPUs against 11.9 at 8 in the model).
</details>

<details><summary>Question: 40 replicas behind round-robin give a poor prefix-cache hit rate. Design the routing.</summary>

**Model answer.** Each replica holds the same hot prefixes as the others and evicts the rest, so the fleet stores few distinct prefixes. In the simulation round-robin stays near 45 percent from 4 to 32 replicas, while affinity rises from 60 to 80 percent as the caches add up. So route by prefix: hash the prefix (the cache salt first, if tenants are isolated) to a replica. Plain affinity breaks on a hot prefix: 35 percent of traffic put half the requests on one replica and a 37-second p99. So spill: send to the holder unless it is busier than the idlest replica by a threshold, then use a power-of-two choice, which also replicates hot prefixes. Route on pending work, refreshed often.

**Common weak answer.** "Use sticky sessions." That helps one conversation's follow-ups, not a shared system prompt, and ignores imbalance.

**Follow-up.** Why not always the least-loaded replica? It ignores the cache (hit rate unchanged at 51 percent), and with a stale view that ignores its own sends it herds: 15 percent within a second against 80 for power of two.
</details>

<details><summary>Question: Plan capacity for 100 requests per second on a 70B model.</summary>

**Model answer.** State the objectives and the request shape first (here 1,000 in, 200 out, first token within a second, gaps within 50 ms). Fit: 141 GB needs at least four 80 GB GPUs. Choose the layout by goodput per GPU behind the router: in the model 1.41 requests per second per GPU for 4-GPU replicas, 1.22 for 8-GPU ones. 100 divided by 1.41 and by 4, rounded up, is 18 replicas, plus a spare, 19 replicas or 76 GPUs: about \$0.44 per million tokens at peak on a \$2.50 GPU, twice that at half load. With 8-GPU replicas it is 96 GPUs. Then verify with an open-loop, bursty load test on the real hardware, and plan the autoscaling lead time.

**Common weak answer.** "100 divided by the single-GPU throughput." A 70B replica needs several GPUs, and peak throughput ignores the objectives, the spare and burstiness.

**Follow-up.** What changes with a 5-second objective? 1.56 and 1.41 per GPU: 68 and 80 GPUs.
</details>

<details><summary>Question: Which GPU would you choose for a decode-heavy service, and would you split prefill and decode?</summary>

**Model answer.** Decode reads all the weights and the cache every step, so choose by memory bandwidth and capacity per dollar, then check that the model and a useful cache pool fit. In the table the B200 (1.28 TB/s per dollar-hour) and H200 (1.06) lead the H100 (0.85) and A100 (0.82), and the H200's 141 GB lets a 70B model use 2 GPUs instead of 4: in the model \$1.45 per million output tokens against \$1.89. The B200 fits the model on one GPU but has a pool of only 63,000 tokens. Prefill wants arithmetic per dollar, where the B200 and H100 lead. Splitting the phases lets each pool have its own hardware and parallelism, at the cost of a KV link (0.7 ms on NVLink to 105 ms on 25 Gb/s Ethernet for a 1,000-token prompt) and a ratio to maintain. vLLM calls its version experimental and says it does not improve throughput, so measure.

**Common weak answer.** "The newest GPU." It skips bandwidth and memory per dollar, the cache pool and the day's price.

**Follow-up.** How many prefill and decode replicas? It follows the traffic: about 1.9 : 1 for chat, 4.8 : 1 for long documents, 0.04 : 1 for long reasoning outputs, so each pool scales on its own signal.
</details>

<details><summary>Question: How do you autoscale LLM replicas, and what is your plan for a failed GPU?</summary>

**Model answer.** Scale on the in-flight count per replica against a target from the capacity test (Little's law), with a stabilization window when scaling down; latency is a trailing signal and misses the objective (94 percent within one second against 97.5 to 100 in the simulation). A replica takes minutes to start, so keep headroom equal to the growth in load over the startup time, 12 requests per second for a ramp of 2.4 per minute and five minutes, or shorten the start with a warm pool and a compile cache. With tensor parallelism one failed GPU takes the replica down, so the failure domain is the replica. Keep one spare replica, which also covers rolling deploys; spread replicas across failure domains; size for correlated failures. For independent ones one spare cuts the chance of a shortfall from about 0.1 percent to about one in a million in my model.

**Common weak answer.** "Autoscale on GPU utilization." It says that a kernel ran, not how much work waits (lecture 7).

**Follow-up.** What does the spare cost? 17 percent more GPUs for six 4-GPU replicas, 25 percent for four 8-GPU replicas.
</details>

<details><summary>Question: A 671B mixture-of-experts model activates 37B parameters per token. Why does it still need hundreds of GPUs, and what limits decode?</summary>

**Model answer.** All experts must be resident (97 percent of DeepSeek-V3's parameters), and a decode step touches most of them once the batch is large (about 128 tokens touch 98 percent if routing is uniform). Making the weights compute-bound takes $E/k = 32$ times the usual batch. Expert parallelism spreads the experts over GPUs so each reads a small share, with attention data-parallel; DeepSeek's decode unit uses 320 GPUs, one routed expert each. The limit is communication: two all-to-alls per layer, so tokens go to at most four nodes and the all-to-all overlaps computation using two micro-batches; my rough estimate for one rank's step is 13.6 ms of all-to-all against under a millisecond of expert reads. The other limit is expert load imbalance, handled with redundant copies of popular experts.

**Common weak answer.** "It only uses 37B parameters, so it costs like a 37B model." A step reads far more, and all of it must be resident.

**Follow-up.** What is the unit of failure? The whole 320-GPU unit, so the N+1 is a whole unit.
</details>

## Check yourself

<details><summary>A 70B model has 80 layers, two all-reduces per layer, and each all-reduce has a fixed latency of 8 microseconds. How much time per decode step goes to the fixed part?</summary>$80 \times 2 \times 8\ \mu s = 1.28$ ms, whatever the number of GPUs. On 4 GPUs the weight read is 17.6 ms, so this is about 7 percent; on 8 GPUs the read is 8.8 ms and it is about 15 percent.</details>

<details><summary>A model has 8 key-value heads. What happens to the cache with 16 GPUs in one replica, and what must you add to use the extra GPUs?</summary>Each head is stored on two GPUs, so cache capacity and per-GPU read do not improve over 8 GPUs. Also split the cache by request, at the cost of two all-to-alls per attention layer.</details>

<details><summary>Why does pipeline parallelism not shorten the latency of one token?</summary>A token must pass through every stage in turn, so its time is the sum of the stage times plus the hops between them. Pipelining raises throughput because several batches can occupy different stages at once.</details>

<details><summary>At 7 requests per second per replica, why did round-robin give 51 percent cache hits and affinity 78 percent?</summary>Under round-robin each replica sees every prefix and has room for only some, so it keeps evicting what it will need again. Under affinity each replica gets a share of the prefixes, the caches add up, and a request finds its prefix on the replica it is sent to.</details>

<details><summary>Ten 4-GPU replicas carry the peak. How many GPUs does a spare replica add, and what does it protect against?</summary>Four GPUs, 10 percent more. It protects against the loss of one replica, which is what one failed GPU causes in a tensor-parallel group, and against a rolling deploy that takes one replica out at a time.</details>

## References
