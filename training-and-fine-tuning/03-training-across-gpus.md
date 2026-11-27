---
format: 2
course: training-and-fine-tuning
order: 3
slug: training-across-gpus
title: Training across GPUs
promise: Choose between data, sharded, tensor, pipeline, sequence and expert parallelism for a given model and cluster, and compute the memory, traffic and idle time of each choice, including a worked layout for 64 GPUs.
visibility: public
video: false
minutes: 50
objectives:
  - Explain why one GPU is not enough for training, in memory terms and in time terms
  - Derive the traffic of a ring all-reduce and say when latency, not bandwidth, sets its cost
  - Compute per-GPU memory for plain data parallelism and for each ZeRO stage, and say when data parallelism is exactly equal to one big batch
  - Compute the idle fraction and the activation memory of a pipeline schedule (GPipe, 1F1B, interleaved) from the number of stages and micro-batches
  - Choose a layout for a stated job and cluster by comparing memory, network time and compute
prerequisites: [the-training-loop]
sources:
  - { id: Megatron, title: "Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism (arXiv 1909.08053)", url: "https://arxiv.org/abs/1909.08053", used_for: "section 3 (column and row splits of MLP and attention, communication per layer), section 5 (scaling results)" }
  - { id: ZeRO, title: "ZeRO: Memory Optimizations Toward Training Trillion Parameter Models (arXiv 1910.02054)", url: "https://arxiv.org/abs/1910.02054", used_for: "sections 3 and 5 to 7 (memory per parameter, partitioning stages, Table 1, communication volume)" }
  - { id: CS336, title: "Stanford CS336: Language Modeling from Scratch, lectures 2 and 7 (parallelism) notes, lecture_07.py", url: "https://cs336.stanford.edu/", used_for: "collective operations, hardware hierarchy and bandwidths, what each strategy needs from the network, compute estimate for a 70B model" }
  - { id: Llama3, title: "The Llama 3 Herd of Models (arXiv 2407.21783)", url: "https://arxiv.org/abs/2407.21783", used_for: "section 3.3 (cluster, 4D parallelism, Table 4, pipeline changes, reliability), Table 3 (model shapes)" }
  - { id: ActRecompute, title: "Reducing Activation Recomputation in Large Transformer Models (Korthikanti et al., arXiv 2205.05198)", url: "https://arxiv.org/abs/2205.05198", used_for: "section 4.2 (sequence parallelism), Table 2 (activation memory per layer)" }
  - { id: PipeMegatron, title: "Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM (Narayanan et al., arXiv 2104.04473)", url: "https://arxiv.org/abs/2104.04473", used_for: "GPipe bubble, the 1F1B (PipeDream-Flush) schedule and its in-flight bound, the interleaved schedule" }
  - { id: ZeroBubble, title: "Zero Bubble Pipeline Parallelism (Qi et al., arXiv 2401.10241)", url: "https://arxiv.org/abs/2401.10241", used_for: "splitting the backward pass; zero bubble under synchronous semantics" }
  - { id: ZeROOffload, title: "ZeRO-Offload: Democratizing Billion-Scale Model Training (arXiv 2101.06840)", url: "https://arxiv.org/abs/2101.06840", used_for: "offloading optimizer state and gradients to CPU memory" }
  - { id: RingAttention, title: "Ring Attention with Blockwise Transformers for Near-Infinite Context (arXiv 2310.01889)", url: "https://arxiv.org/abs/2310.01889", used_for: "sequence length scaling with device count; overlapping key-value communication" }
  - { id: DeepSeekV3, title: "DeepSeek-V3 Technical Report (arXiv 2412.19437)", url: "https://arxiv.org/abs/2412.19437", used_for: "64-way expert parallelism over 8 nodes, node-limited routing, 16-way pipeline, ZeRO-1" }
  - { id: FSDP2, title: "fully_shard (FSDP2), PyTorch 2.15 documentation", url: "https://docs.pytorch.org/docs/2.15/distributed.fsdp.fully_shard.html", used_for: "per-parameter sharding, reshard_after_forward, mixed-precision and offload policies, prefetching" }
  - { id: DeepSpeedZeRO, title: "ZeRO (DeepSpeed documentation, read 25 November 2026) and deepspeed/runtime/zero/stage_1_and_2.py (master, read 25 November 2026)", url: "https://deepspeed.readthedocs.io/en/latest/zero3.html", used_for: "ZeRO-Offload and ZeRO-Infinity, offload configuration; reduce_ready_partitions_and_remove_grads reduces on every backward pass when gradients are partitioned (stage 2) and only at the accumulation boundary otherwise" }
  - { id: H100, title: "NVIDIA H100 Tensor Core GPU (NVIDIA product page, read 25 November 2026)", url: "https://www.nvidia.com/en-us/data-center/h100/", used_for: "900 GB/s NVLink, 80 GB memory, 1,979 teraFLOPS bf16 with sparsity" }
checked: 2026-11-25
---
## In brief

Imagine a restaurant kitchen that has been given a banquet order far too big for one cook. There are three ways to share the work.

First, hire many cooks and give each the whole recipe. Each cook makes the dish for their own tables. At the end of the night they compare notes on what to change in the recipe and agree on one new version. That is easy to organize, but every cook needs space for the whole recipe and every ingredient.

Second, the dish is so big that it will not fit on one cook's counter. So several cooks stand around one giant pot, and each stirs a part. This works, but they must pass the pot's contents back and forth many times during a single dish, so they have to stand very close together.

Third, set up an assembly line. One cook peels, the next chops, the next cooks, the next plates. Each cook needs space only for their own stage. The trouble is the start and the end of the night: when the first plate begins, the plater has nothing to do, and when the last plate is made, the peeler has nothing to do. That idle time is a real cost.

Big training runs mix all three, and add refinements: cooks who keep only a slice of the recipe and borrow the rest when needed, and a plan for what to do when one of them drops a pan. They put the pot-sharing cooks in the same small room, the assembly line across rooms, and the many copies of the kitchen across the building.

Where the analogy breaks: cooks can shout across a room. GPUs cannot. Wires inside one server are dozens of times faster than wires between servers, and that gap decides which of the tricks can be used where. The numbers matter more than the names, and this lecture computes them.

## 1. Why one GPU is not enough

A single GPU fails to train a large model for two separate reasons. The training state does not fit in its memory, and one GPU would take years to do the arithmetic. **Parallelism** splits the job across many GPUs.

Memory first. From the previous lecture, training with Adam in mixed precision holds about 16 bytes per parameter [ZeRO]. A 7.5-billion-parameter model needs $16 \times 7.5 \times 10^9 = 120$ GB for weights, gradients and optimizer state. An 80 GB GPU cannot hold it, before counting activations (lecture 2 computed those). Llama 3 405B runs on GPUs with 80 GB of memory each [Llama3].

Now time. The compute for a run is about $6NT$ FLOPs. The CS336 notes work an example: a 70-billion-parameter model on 15 trillion tokens needs $6.3 \times 10^{24}$ FLOPs. On 1,024 H100 GPUs at 50% utilization, using the notes' figure of 989.5 teraFLOP/s per GPU, that is about 144 days [CS336]. (NVIDIA's page lists 1,979 teraFLOPS of bf16 for the H100; its footnote says "with sparsity", and the notes use half of it as the dense figure [H100].) On one GPU it would be 1,024 times longer, about 400 years. So parallelism is needed for speed too.

There are three basic cuts: split the batch (**data parallelism**), split each layer's matrices (**tensor parallelism**), or split the stack of layers (**pipeline parallelism**). Each moves a different amount of data between GPUs, at a different moment, so each fits a different kind of wire. Later sections add sharding of the copies (ZeRO and FSDP), splitting the sequence (sequence and context parallelism) and splitting experts.

![[diagram: 03-three-cuts | Three ways to divide a training job: by batch, by layer slice, and by layer block.]]

## 2. Collectives and what they cost

Three collectives do almost all the work [CS336]. **Reduce-scatter** sums a tensor across GPUs and leaves each GPU with one slice of the sum. **All-gather** takes slices from every GPU and gives every GPU the whole tensor. **All-reduce** sums a tensor across GPUs and leaves the whole sum on every one; it is a reduce-scatter followed by an all-gather. All-to-all, in which every GPU sends a different piece to every other, is the one mixture-of-experts models use (section 9).

**How a ring all-reduce works, and why its traffic is about $2S$.** Arrange $N$ GPUs in a ring and cut each GPU's tensor of size $S$ into $N$ chunks. In the reduce-scatter phase there are $N - 1$ steps. In each step every GPU sends one chunk ($S/N$ elements) to its right neighbor and adds the chunk it receives from its left to its own copy of that chunk; after $N - 1$ steps each GPU holds one chunk summed over all GPUs. The all-gather phase takes another $N - 1$ steps in which the finished chunks travel around the ring. Every GPU sends $2(N-1)$ chunks of size $S/N$, so

$$\text{traffic per GPU} = 2\,\frac{N-1}{N}\,S \;<\; 2S,$$

whatever $N$ is, and every GPU's link is busy in every step, which is why the ring uses the bandwidth well. The code below simulates the ring on random tensors, checks that every GPU ends with the exact sum and counts what each GPU sent.

![[diagram: 03-ring-allreduce | A ring all-reduce sends 2(N-1)/N of the tensor from each GPU, in 2(N-1) steps.]]

**Latency enters through the number of steps.** A simple cost model (called alpha-beta) says a message of $x$ bytes takes $\alpha + x/\beta$, with $\alpha$ the fixed latency and $\beta$ the bandwidth. A ring has $2(N-1)$ steps, so

$$T \approx 2(N-1)\,\alpha + 2\,\frac{N-1}{N}\,\frac{S}{\beta}.$$

For a huge tensor the second term wins and $T$ barely depends on $N$. For a small tensor the first term wins and grows with $N$: a ring over 1,024 GPUs pays 2,046 latencies however little it sends. The value of $\alpha$ below (5 microseconds) is my assumption, not a measurement; the bandwidth is the 400 Gbps per GPU of Llama 3's network [Llama3].

```python
import numpy as np

def ring_all_reduce(chunks_per_rank):
    """chunks_per_rank[r] is rank r's tensor split into N chunks. Returns the result and elements sent per rank."""
    n = len(chunks_per_rank)
    data = [[c.copy() for c in rank] for rank in chunks_per_rank]
    sent = [0] * n
    for step in range(n - 1):                         # phase 1, reduce-scatter: pass a chunk to the right neighbor and add
        msgs = [(r, (r - step) % n, data[r][(r - step) % n].copy()) for r in range(n)]
        for r, c, payload in msgs:
            data[(r + 1) % n][c] += payload; sent[r] += payload.size
    for step in range(n - 1):                         # phase 2, all-gather: pass the finished chunks around the ring
        msgs = [(r, (r + 1 - step) % n, data[r][(r + 1 - step) % n].copy()) for r in range(n)]
        for r, c, payload in msgs:
            data[(r + 1) % n][c] = payload; sent[r] += payload.size
    return data, sent

rng = np.random.default_rng(0)
for n in (2, 4, 8):
    size = 8 * 600                                     # elements per rank, divisible into n chunks
    x = [rng.normal(size=size) for _ in range(n)]
    out, sent = ring_all_reduce([np.split(v, n) for v in x])
    ok = all(np.allclose(np.concatenate(out[r]), sum(x)) for r in range(n))
    print(f"N={n}: every rank holds the sum: {ok};  sent per rank = {sent[0] / size:.3f} x tensor size;  2(N-1)/N = {2 * (n - 1) / n:.3f}")

# Cost model (alpha-beta): time = 2(N-1) * alpha + 2(N-1)/N * S / bandwidth.  alpha = 5 microseconds is my assumption.
alpha, bw = 5e-6, 50e9                                 # per-message latency (assumed), 400 Gbps = 50 GB/s per GPU (Llama 3)
for label, size in (("140 GB of bf16 gradients (70B)", 140e9), ("1 MB of gradients", 1e6)):
    for n in (8, 1024):
        lat, xfer = 2 * (n - 1) * alpha, 2 * (n - 1) / n * size / bw
        print(f"{label:30s} N={n:5d}: latency {lat * 1e3:8.3f} ms + transfer {xfer * 1e3:10.3f} ms")
```

It prints 1.000, 1.500 and 1.750 times the tensor size for $N = 2, 4, 8$, matching $2(N-1)/N$, with the sum correct on every rank. For the 140 GB gradient of a 70B model (bf16) the transfer is 5.6 seconds at $N = 1{,}024$ and the latency 10 ms; for a 1 MB tensor the transfer is 0.04 ms and the latency still 10 ms, 250 times larger. That is why small collectives (a tensor-parallel layer, a small bucket) are latency-bound, and why systems group gradients into large buckets. Real libraries do not have to use a ring; it is the clearest way to see where $2S$ comes from.

## 3. Data parallelism, and when it is exact

Give every GPU a full copy of the model. Split each batch into equal slices, one per GPU. Each GPU runs forward and backward on its slice and gets its own gradient. Then all GPUs all-reduce their gradients, divide by the number of GPUs, and every copy takes the same optimizer step, so the copies stay identical [CS336]. The cost is communication of one gradient-sized tensor per step (about $2\Psi$ elements per GPU by the ring formula), and memory: every GPU holds everything.

A napkin check. A 70B-parameter model with bf16 gradients: each GPU moves about 280 GB per step, which is 5.6 seconds at the 50 GB/s of Llama 3's per-GPU network [Llama3]. A step of this model on 16 million tokens takes about 16 seconds on 1,024 H100s at 40% utilization (my arithmetic from $6NT$ and the CS336 GPU figure). So the communication is a large fraction unless it is overlapped with the backward pass, which real systems do, bucket by bucket [ZeRO]: as soon as the gradients of the last layers are ready, their all-reduce starts while earlier layers are still computing.

**Exact, with a condition.** If the loss is a mean over examples and the slices are equal, the average of the local gradients equals the gradient of the whole batch: data parallelism is then exact up to floating-point rounding. The condition fails when the loss is a mean over **tokens** and the slices hold different numbers of real tokens, which is normal for variable-length or masked fine-tuning data (lecture 4). Each rank divides by its own token count, and averaging those means is not the full-batch gradient. The fix is the one from lecture 2's accumulation section: all-reduce the sums and the token counts, and divide once by the global count. The code checks both cases, and also Megatron's tensor split from section 5.

```python
import numpy as np

rng = np.random.default_rng(0)

def gelu(x):
    return 0.5 * x * (1 + np.tanh(np.sqrt(2 / np.pi) * (x + 0.044715 * x ** 3)))

# ---- Data parallel, equal shards: the average of local mean gradients equals the whole-batch gradient
B, D = 8, 6
X = rng.normal(size=(B, D)); y = rng.normal(size=(B, 1)); W = rng.normal(size=(D, 1))

def grad(Xb, yb, W):                      # gradient of mean squared error
    return 2 * Xb.T @ (Xb @ W - yb) / len(Xb)

full = grad(X, y, W)
shards = [grad(X[i:i + 2], y[i:i + 2], W) for i in range(0, B, 2)]   # 4 "GPUs", 2 examples each
print("data parallel, equal shards    :", np.abs(np.mean(shards, axis=0) - full).max())

# ---- Data parallel, unequal token counts: a token-mean loss per rank (as in SFT with masked prompts)
T = 10                                       # positions per example; example i has n_i real (unmasked) positions
n_tok = np.array([2, 2, 3, 10, 10, 10, 10, 10])
mask = (np.arange(T)[None, :] < n_tok[:, None]).astype(float)
Xt = rng.normal(size=(B, T, D)); yt = rng.normal(size=(B, T)); w = rng.normal(size=D)

def token_grad_sum(sl):                      # gradient of the SUM of squared errors over the real tokens of some examples
    r = (Xt[sl] @ w - yt[sl]) * mask[sl]
    return 2 * np.einsum("bt,btd->d", r, Xt[sl])

total_tokens = mask.sum()
target = token_grad_sum(slice(0, B)) / total_tokens                    # the single-GPU token-mean gradient
ranks = [slice(0, 2), slice(2, 4), slice(4, 6), slice(6, 8)]
mean_of_means = np.mean([token_grad_sum(s) / mask[s].sum() for s in ranks], axis=0)   # each rank divides by its own tokens
fixed = sum(token_grad_sum(s) for s in ranks) / total_tokens                           # all-reduce the sum and the token count
print("tokens per rank:", [int(mask[s].sum()) for s in ranks])
print("average of per-rank means      :", np.abs(mean_of_means - target).max())
print("sum of grads / total tokens    :", np.abs(fixed - target).max())

# ---- Tensor parallel: split the MLP the way Megatron does
Xin = rng.normal(size=(4, 8)); A = rng.normal(size=(8, 16)); Bm = rng.normal(size=(16, 8))
whole = gelu(Xin @ A) @ Bm
A1, A2 = A[:, :8], A[:, 8:]               # split A by columns
B1, B2 = Bm[:8, :], Bm[8:, :]             # split B by rows
partial = gelu(Xin @ A1) @ B1 + gelu(Xin @ A2) @ B2      # the "+" is the all-reduce
print("column/row split               :", np.abs(partial - whole).max())

X1, X2 = Xin[:, :4], Xin[:, 4:]           # the wrong split: A by rows, X by columns
A_r1, A_r2 = A[:4, :], A[4:, :]
wrong = gelu(X1 @ A_r1) @ Bm + gelu(X2 @ A_r2) @ Bm    # applies GeLU before the sum
print("row split without a sync       :", np.abs(wrong - whole).max())
```

It prints $2.2 \times 10^{-16}$ for equal shards (rounding). With 4, 13, 20 and 20 real tokens on the four ranks, the average of per-rank means is off by 0.78 (the gradient entries are of order 1) while the sum divided by the total tokens is exact to $9 \times 10^{-16}$. The column-then-row split gives $3.6 \times 10^{-15}$ and the wrong split 7.3: the nonlinearity forces the layout.

## 4. Sharding the copies: ZeRO and FSDP

Plain data parallelism wastes memory. If 64 GPUs each keep the same 12 bytes per parameter of optimizer state, 63 of those copies are redundant. The ZeRO paper removes the redundancy in three stages by dividing the three kinds of state among the $N_d$ data-parallel GPUs [ZeRO]:

1. **Shard the optimizer state.** Each GPU stores and updates only $1/N_d$ of it.
2. **Also shard the gradients.** Each GPU keeps only the gradients for its share.
3. **Also shard the parameters.** Each GPU holds $1/N_d$ of the weights and fetches the rest when a layer needs them.

![[diagram: 03-zero-memory | Per-GPU memory for a 7.5B-parameter model falls from 120 GB to under 2 GB as more state is sharded across 64 GPUs.]]

**Volumes.** Counted in units of the parameter count $\Psi$, a plain all-reduce of gradients is a reduce-scatter ($\Psi$) plus an all-gather ($\Psi$): $2\Psi$ per GPU per step [ZeRO]. Stages 1 and 2 keep the volume at $2\Psi$: the gradients are reduce-scattered, each GPU updates its shard, and the updated parameters are all-gathered. Stage 3 replaces the post-update all-gather with two all-gathers of parameters, one spread over the forward pass and one over the backward pass; with the reduce-scatter of gradients that makes $3\Psi$, a 1.5-fold increase [ZeRO]. Llama 3 uses FSDP for its data-parallel dimension but does not reshard parameters after the forward pass, to avoid the extra all-gather in backward [Llama3].

**A caveat on accumulation, for stage 2.** Stage 2's saving comes from freeing gradients early: "as each gradient of each layer becomes available during the backward propagation, we only reduce them on the data parallel process responsible for updating the corresponding parameters. After the reduction we no longer need the gradients and their memory can be released" [ZeRO]. It follows that with gradient accumulation each micro-batch's backward pass triggers a reduce-scatter, and DeepSpeed's implementation does exactly that: its stage-1-and-2 optimizer reduces gradients on every backward pass when gradients are partitioned (stage 2), and only at the accumulation boundary otherwise (stage 1) [DeepSpeedZeRO]. So for stage 2 the $2\Psi$ holds per micro-batch, not per optimizer step: with $k$ micro-batches a step moves about $k\Psi$ in reduce-scatters plus $\Psi$ in the all-gather. Weigh that against the weights-gathering cost in section 10. FSDP2 exposes a switch for this, `set_requires_gradient_sync`, and a `reshard_after_forward` option that trades memory for the second all-gather [FSDP2].

**FSDP in practice.** PyTorch's FSDP2 (`fully_shard`) is ZeRO-3 as an API: it shards each parameter on its first dimension as a `DTensor` across a device mesh, all-gathers a module's parameters in the pre-forward and pre-backward hooks, and frees them afterwards [FSDP2]. The knobs that matter for an ordinary fine-tune: the **wrap unit** (apply `fully_shard` to each Transformer block and then the root, so one block is gathered at a time and the next block's all-gather overlaps with compute); `reshard_after_forward` (true saves memory; false saves a gather); `mp_policy` (`param_dtype` for compute and `reduce_dtype` for the gradient reduction, which keeps the reduction in fp32 if you want it); the `offload_policy` for CPU offload; and explicit prefetch settings [FSDP2]. DeepSpeed's ZeRO-3 is the same idea under a configuration file [DeepSpeedZeRO].

**Offload.** When the states do not fit even when sharded, move them to CPU memory. ZeRO-Offload keeps the optimizer state and gradients in CPU memory and runs the optimizer step on the CPU; the authors report training models with over 13 billion parameters on one GPU, and 40 TFLOPs per GPU for a 10B model on one V100 where PyTorch alone reached 30 TFLOPs on a 1.4B model, the largest that fit [ZeROOffload]. ZeRO-Infinity extends this to CPU and NVMe memory [DeepSpeedZeRO]. It is the realistic answer for one node and a big model, bought with slower steps.

## 5. Tensor parallelism: split each layer

Sometimes a single layer is too big, or you want several GPUs on one batch without copying everything. **Tensor parallelism** splits the weight matrices inside each layer across GPUs. Megatron-LM showed a clean way to do it for a Transformer [Megatron]. The MLP block computes $Y = \mathrm{GeLU}(XA)$ and then multiplies by a second matrix $B$. Split $A$ by columns, so each GPU gets a slice $A_i$. Each GPU computes $\mathrm{GeLU}(XA_i)$ alone, because GeLU acts on each output column independently. Then split $B$ by rows to match. Each GPU multiplies its slice and the partial results are summed with one all-reduce. The attention heads are split the same way: each GPU takes some heads. The wrong layout needs a sync before the nonlinearity: $\mathrm{GeLU}(X_1A_1 + X_2A_2) \ne \mathrm{GeLU}(X_1A_1) + \mathrm{GeLU}(X_2A_2)$ (the code in section 3 shows the error, 7.3).

![[diagram: 03-megatron-mlp | Megatron's MLP split: a column slice, a local GeLU, a row slice, and one all-reduce.]]

**What it costs on the wire.** The all-reduce happens inside every layer, on the critical path, in both forward and backward: two in the forward pass and two in the backward pass per Transformer layer [Megatron]. Each carries a tensor of size (micro-batch) × (sequence) × (hidden). For Llama 3 405B, with hidden size 16,384 and 126 layers [Llama3], one sequence of 8,192 tokens in bf16 gives a tensor of $16{,}384 \times 8{,}192 \times 2 = 268$ MB, and $4 \times 126 = 504$ transfers per sequence. The earlier version of this lecture used a B200's 1.8 TB/s NVLink, from the CS336 notes; Llama 3 ran on H100s, whose NVLink NVIDIA lists at 900 GB/s [H100]. Both, and the network:

```python
# Tensor-parallel all-reduce traffic for Llama 3 405B (hidden 16,384; 126 layers; 4 all-reduces per layer), one 8,192-token sequence.
size = 16384 * 8192 * 2                          # bytes in one bf16 activation tensor
transfers = 4 * 126
links = {"H100 NVLink, 900 GB/s (NVIDIA datasheet)": 900e9, "B200 NVLink, 1.8 TB/s (CS336 notes)": 1.8e12, "InfiniBand, 400 Gbps = 50 GB/s (Llama 3 network)": 50e9}
print(f"one tensor: {size / 1e6:.0f} MB; transfers per forward+backward pass of a layer stack: {transfers}")
for name, bw in links.items():
    print(f"{name:52s}: {size / bw * 1e3:6.3f} ms each, {size / bw * transfers:6.3f} s per sequence")
```

It prints 0.298 ms per transfer and 0.150 s per sequence on H100 NVLink, 0.149 ms and 0.075 s at the B200 figure, and 5.369 ms and 2.706 s over a 50 GB/s network. These divide the size by the bandwidth and ignore the all-reduce's $2(N-1)/N$ factor and its latency, so they are lower bounds. The ratio is the argument: about 18 times slower on the network than on H100 NVLink (36 times against B200), on the critical path of every layer. That is why tensor parallelism stays inside a server.

Megatron measured the result. A single V100 trained a 1.2B-parameter model at 39 TFLOPs, 30% of that chip's peak. Scaling to 8.3B parameters on 512 GPUs, with 8-way model parallelism and 64-way data parallelism, sustained 15.1 PFLOPs: $15.1\times 10^{15}/(512 \times 39\times 10^{12}) = 76\%$ scaling efficiency [Megatron].

## 6. Activation memory: replicated by tensor parallelism, fixed by sequence parallelism

Splitting weights does not automatically split activations. The ZeRO paper points out that model parallelism "partitions the model states but often requires replication of the activation memory": if a linear layer is split across two GPUs, each GPU still needs the entire input activation [ZeRO]. Lecture 2 gave the per-layer count for one GPU, $sbh(34 + 5as/h)$ bytes. With tensor parallelism of degree $t$, Korthikanti et al.'s Table 2 gives $sbh(10 + 24/t + 5as/(ht))$: the $10\,sbh$ part is the layer norms, the dropouts after attention and MLP, and the tensors at the boundaries of the parallel regions, which are replicated across the tensor-parallel group and not divided by $t$ [ActRecompute]. At $t = 8$ and $s = 4{,}096$, $h = 4{,}096$, $a = 32$ that is $10 + 3 + 20 = 33$ against 194 on one GPU: not a factor of 8.

**Sequence parallelism** fixes the replicated part. In the layer-norm and dropout regions the operations are independent along the sequence dimension, so each tensor-parallel rank can hold a slice of the sequence there. At the boundaries the collectives change: a tensor-parallel layer's all-reduce is replaced by an all-gather before the parallel region and a reduce-scatter after it (and the reverse in the backward pass). Because a ring all-reduce is itself a reduce-scatter followed by an all-gather, the bytes moved are the same: "sequence parallelism does not introduce any communication overhead" [ActRecompute]. The per-layer activation memory becomes $sbh(34/t + 5as/(ht))$, everything divided by $t$ [ActRecompute]. This is the version of tensor parallelism in modern stacks, and it is what lets layout C of section 10 shard its activations.

ZeRO's own answer, ZeRO-R, partitions the activation checkpoints across the model-parallel GPUs, rebuilds one with an all-gather just before the backward pass needs it, and can move partitions to CPU memory; the paper argues that the ratio of computation to checkpoint data (at least about 10,000 for GPT-2-sized models and larger, growing with hidden size) makes the transfer hideable. That is the authors' analysis; I did not re-derive it [ZeRO]. Llama 3 took a different route: it balanced pipeline stages and freed tensors early so that 8K-token training fit without activation checkpointing, and used context parallelism for longer sequences (section 8) [Llama3].

## 7. Pipeline parallelism and its schedules

**Pipeline parallelism** assigns consecutive layers to different GPUs, called stages. A batch is cut into **micro-batches** that flow through the stages like parts on an assembly line. The GPUs communicate only at stage boundaries, and only the activations (forward) or their gradients (backward) cross them. That is little traffic, so pipelines tolerate slower links [CS336].

The price is the **bubble**. At the start of a step the later stages wait for the first micro-batch to arrive. At the end the early stages wait for the last gradients. Take the simplest schedule, GPipe: all forwards, then all backwards. With $p$ stages and $m$ micro-batches the step lasts $m + p - 1$ micro-batch slots and each stage works $m$ of them, so the idle fraction is $(p-1)/(m+p-1)$; Narayanan et al. state it relative to the ideal time as $(p-1)/m$ [PipeMegatron]. More micro-batches shrink the bubble, and the formula assumes every stage takes equal time.

![[diagram: 03-pipeline-bubble | A pipeline with 4 stages and 4 micro-batches: 43% of each stage's time is idle.]]

**Memory decides between schedules.** GPipe has to keep every micro-batch's activations until its backward pass, which starts only after all forwards: $m$ micro-batches per stage, and to make the bubble small you need $m \gg p$. The **1F1B** schedule (PipeDream-Flush) starts backward passes early: after a warm-up of forwards, each stage alternates one forward and one backward. The bubble is the same, but the number of micro-batches whose activations a stage holds is at most $p$, not $m$ [PipeMegatron]. I simulated both schedules event by event, with the forward costing 1 unit and the backward 2.

```python
def simulate(p, m, schedule, tf=1, tb=2):
    """Event-driven pipeline: p stages, m micro-batches, forward cost tf, backward cost tb. Returns (makespan, peak in-flight per stage)."""
    order = []
    for s in range(p):
        if schedule == "gpipe":                          # all forwards, then all backwards
            ops = [("F", i) for i in range(m)] + [("B", i) for i in range(m)]
        else:                                            # 1F1B: warm up, alternate forward and backward, then drain
            warm = min(p - s - 1, m); ops = [("F", i) for i in range(warm)]
            for i in range(m - warm): ops += [("F", warm + i), ("B", i)]
            ops += [("B", i) for i in range(m - warm, m)]
        order.append(ops)
    done, free, pos = {}, [0.0] * p, [0] * p
    peak, live = [0] * p, [0] * p
    remaining = p * 2 * m
    while remaining:
        progressed = False
        for s in range(p):
            if pos[s] == len(order[s]): continue
            kind, i = order[s][pos[s]]
            dep = ("F", i, s - 1) if kind == "F" and s > 0 else ("B", i, s + 1) if kind == "B" and s < p - 1 else None
            if kind == "B" and ("F", i, s) not in done: continue
            if dep is not None and dep not in done: continue
            start = max(free[s], done.get(dep, 0.0)) if dep else free[s]
            end = start + (tf if kind == "F" else tb)
            done[(kind, i, s)] = end; free[s] = end; pos[s] += 1; remaining -= 1; progressed = True
            live[s] += 1 if kind == "F" else -1; peak[s] = max(peak[s], live[s])
        assert progressed
    return max(free), peak

for p, m in ((4, 4), (4, 16), (8, 64)):
    for sched in ("gpipe", "1f1b"):
        t, peak = simulate(p, m, sched)
        busy = m * 3
        print(f"p={p} m={m:2d} {sched:5s}: step time {t:5.0f}, idle {1 - busy / t:5.1%} (formula {(p - 1) / (m + p - 1):5.1%}), peak micro-batches held per stage {peak}")
p, m, v = 16, 64, 4
print(f"interleaved bubble, p={p} m={m}: v=1 {(p - 1) / m:.3f}  v={v} {(p - 1) / (v * m):.3f}  (bubble time / ideal time, Narayanan et al.)")
```

![[diagram: 03-schedule-memory | The idle fraction is the same for GPipe and 1F1B; the activations held at the first stage fall from 16 to 4 micro-batches.]]

It prints 42.9% idle for 4 stages and 4 micro-batches, 15.8% for 16, and 9.9% for 8 stages and 64, each equal to the formula for both schedules. GPipe holds 4, 16 and 64 micro-batches on every stage; 1F1B holds $[4,3,2,1]$, $[4,3,2,1]$ and $[8,7,\dots,1]$: at most $p$, fewer toward the end. The simulation is my own and uses equal stage times.

**Interleaving shrinks the bubble.** In the interleaved schedule each GPU hosts $v$ non-adjacent chunks of layers instead of one block, so each micro-batch's forward and backward on a chunk takes $1/v$ as long, the pipeline fills $v$ times sooner and the bubble becomes $(p-1)/(v\,m)$ of the ideal time. The cost is $v$ times as much communication, since each micro-batch crosses more stage boundaries [PipeMegatron]. Llama 3 uses it, stating the ratio as $(PP-1)/(V \cdot M)$ [Llama3]. For $p = 16$ and $m = 64$ the bubble falls from 0.234 to 0.059 of the ideal time at $v = 4$.

**Zero bubble.** Qi et al. split the backward pass in two, one part computing the gradient with respect to the input (which the previous stage is waiting for) and one computing the gradient with respect to the parameters (which nobody waits for), and schedule the second to fill the bubble. They report the first schedules with zero bubbles under synchronous semantics and up to 23% higher throughput than 1F1B under a similar memory limit, 31% with a looser one [ZeroBubble]. DeepSeek-V3 uses its own DualPipe algorithm, which has fewer bubbles and overlaps computation with communication across forward and backward passes [DeepSeekV3].

**Practical problems.** The Llama 3 team reports three problems with off-the-shelf pipelines [Llama3]. A batch-size constraint: some schedules need the micro-batch count to be a multiple of the number of stages. A memory imbalance: the first stage holds the embedding and the extra warm-up micro-batches. A compute imbalance: the last stage computes the output projection and loss and is the slowest. Their fixes: a schedule that allows any number of micro-batches; removing one Transformer layer each from the first and last stages; asynchronous point-to-point communication; and freeing tensors early. With these they trained on 8K-token sequences without activation checkpointing [Llama3]. An unbalanced stage sets the pace, so the true idle fraction is larger than the formula says.

## 8. Long sequences: context parallelism

When the sequence itself is long, activations grow with it (and the attention term grows with its square, lecture 2). **Context parallelism** splits the sequence across GPUs. Llama 3 uses it for 128K-token training: the third row of its Table 4 (section 10) has a context-parallel degree of 16. Its implementation all-gathers the key and value tensors and computes attention for the local queries; the authors chose this over a ring scheme because it is more flexible with attention masks, even though the all-gather latency sits on the critical path [Llama3].

**Ring attention** avoids the all-gather. Each device keeps its block of queries and passes key-value blocks around a ring while computing attention blockwise, overlapping the communication with the computation; the authors report that it allows sequences up to the device count times longer than prior memory-efficient Transformers, without approximation [RingAttention]. The scheme has a catch under a causal mask: a query block attends only to earlier key blocks, so a contiguous split gives later ranks much more work. The code counts (query block, key block) pairs per rank for 4 ranks and 8 blocks, and compares a contiguous split with one in which each rank holds one early and one late block (my illustration of the imbalance and of one remedy):

```python
# Causal attention under context parallelism: how many (query block, key block) pairs does each rank compute?
n = 4                                            # ranks; the sequence is cut into 2n blocks
blocks = 2 * n
pairs = lambda q: q + 1                          # query block q attends to key blocks 0..q (causal mask)
contiguous = [sum(pairs(q) for q in (2 * r, 2 * r + 1)) for r in range(n)]                 # rank r holds blocks 2r, 2r+1
zigzag = [sum(pairs(q) for q in (r, blocks - 1 - r)) for r in range(n)]                    # rank r holds one early, one late block
print("contiguous split:", contiguous, " slowest / fastest =", max(contiguous) / min(contiguous))
print("zig-zag split   :", zigzag, " slowest / fastest =", max(zigzag) / min(zigzag))
```

It prints $[3, 7, 11, 15]$ (the slowest rank does five times the work of the fastest) against $[9, 9, 9, 9]$ for the early-plus-late split.

## 9. Mixture-of-experts: expert parallelism

In a mixture-of-experts model each layer has many expert MLPs and a router sends each token to a few of them. **Expert parallelism** places different experts on different GPUs, so every layer needs an all-to-all to send tokens to their experts and another to bring the results back; the load on the experts must also be balanced. DeepSeek-V3 is a public example: 16-way pipeline parallelism, 64-way expert parallelism spanning 8 nodes, and ZeRO-1 data parallelism. To limit the cross-node traffic it uses node-limited routing: each token goes to at most $M$ nodes, chosen by the sum of the highest expert-affinity scores on each node [DeepSeekV3]. Expert parallelism is the one cut whose traffic depends on the data (which tokens go where), so its cost is measured, not computed from shapes; this lecture does not go further.

## 10. Putting it together

Real runs use several cuts at once, placed to match the wires. The CS336 hardware hierarchy runs from fast to slow [CS336]: memory on the GPU (about 8 TB/s on a B200), then NVLink between GPUs in one server (1.8 TB/s on a B200, 900 GB/s on an H100), then InfiniBand between servers (about 0.05 TB/s). A way to remember the placement: ask how often each strategy talks. Tensor parallelism talks inside every layer, so it gets the shortest wires. Pipeline parallelism talks once per stage boundary per micro-batch, so it can cross servers. Data parallelism talks once per step, so it can span the whole cluster. The more often a strategy synchronizes, the closer its GPUs must sit.

Llama 3 405B is the worked case. Table 4 of the paper lists three configurations [Llama3]:

| GPUs | TP | CP | PP | DP | Sequence | Tokens per batch | TFLOPs/GPU | MFU |
|---|---|---|---|---|---|---|---|---|
| 8,192 | 8 | 1 | 16 | 64 | 8,192 | 16M | 430 | 43% |
| 16,384 | 8 | 1 | 16 | 128 | 8,192 | 16M | 400 | 41% |
| 16,384 | 8 | 16 | 16 | 8 | 131,072 | 16M | 380 | 38% |

![[diagram: 03-four-d-layout | Llama 3 405B at 8,192 GPUs: eight GPUs per tensor group, 16 pipeline stages, 64 data-parallel copies.]]

Check the first row: $8 \times 1 \times 16 \times 64 = 8{,}192$ GPUs, and $64 \times 32 \text{ sequences} \times 8{,}192 \text{ tokens} = 16.8$M tokens, matching "16M". Going to 16,384 GPUs doubled data parallelism and halved the batch per data-parallel group (32 to 16 sequences) to keep 16M tokens per step; the authors attribute the MFU drop from 43% to 41% to that smaller per-group batch. The third row adds context parallelism, which makes 131,072-token sequences possible and costs 3 more points of MFU [Llama3]. The order of the GPU groups, from innermost to outermost, is tensor, context, pipeline, then data [Llama3].

**A layout for a small cluster.** Most readers will run 8 to 64 GPUs. Here is a procedure, applied to a job: a full fine-tune of a Llama-3-70B-shaped model (80 layers, hidden size 8,192 [Llama3]) on 64 H100s (8 nodes of 8), 8,192-token sequences, 128 sequences (1,048,576 tokens) per optimizer step.

1. **Fix the global batch first.** It is set by the optimization (lecture 2, section 7), not by the cluster. The layout must deliver 128 sequences per step; if you change the GPU count, keep this number and the learning rate with it.
2. **Compute the states.** $16\Psi = 1{,}120$ GB, which only fits sharded: over 64 GPUs it is 17.5 GB each.
3. **Compute the activations** (lecture 2) at the micro-batch you want. With 1 sequence per GPU and no recomputation they are 1.9 TB; selective recomputation 183 GB; full recomputation about 10.7 GB. Full recomputation, then.
4. **Compute compute time.** $6NT/(64 \times 989.5 \text{ TFLOP/s} \times \text{MFU})$ with an assumed MFU of 40% is 17.4 seconds per step.
5. **Compute communication per candidate layout** and compare with step 4. FSDP gathers each layer's weights in the forward and backward passes and reduce-scatters the gradients, about $3\Psi$ elements per micro-batch (section 4).

The code does steps 2 to 5 for three layouts; every number in it is my model under the stated assumptions (all FSDP traffic is charged at the 50 GB/s network rate, which makes the times upper bounds on the network, and the NVLink time at 900 GB/s is a lower bound).

```python
# Layout for a full fine-tune of a Llama-3-70B-shaped model on 64 H100s (8 nodes x 8 GPUs), 8,192-token sequences.
# Everything below is my model with the stated assumptions; it is a plan to check against a profile, not a measurement.
N, L, h, vocab = 70e9, 80, 8192, 128_000                 # Llama 3 70B: Table 3 (80 layers, dimension 8,192), 128K vocabulary
s, gpus, seqs_per_step = 8192, 64, 128                   # one optimizer step = 128 sequences = 1,048,576 tokens
peak, mfu = 989.5e12, 0.40                               # dense bf16 peak per H100 (CS336 notes); MFU 40% is an assumption
nic, nvlink = 50e9, 900e9                                # bytes/s per GPU: 400 Gbps network (Llama 3), 900 GB/s NVLink (NVIDIA datasheet)
tokens = seqs_per_step * s
compute = 6 * N * tokens / (gpus * peak * mfu)           # seconds per step at the assumed MFU
GB = 1e9
print(f"tokens per step {tokens:,}   compute at MFU {mfu:.0%}: {compute:.1f} s per step")

def plan(name, tp, mb):
    """tp = tensor-parallel degree (with sequence parallelism, inside a node); mb = sequences per data-parallel rank per micro-batch."""
    dp = gpus // tp                                      # FSDP / data-parallel degree
    micro = seqs_per_step // (dp * mb)                   # micro-batches per optimizer step
    states = 16 * N / gpus                               # fully sharded over all 64 GPUs
    work = 2 * (N / L / tp) * 2                          # two layers' bf16 weights gathered at once (current + prefetch)
    act = 2 * (s * mb * h) * L / tp                      # full recomputation: one bf16 input per layer, sharded by sequence parallelism
    logits = 2 * vocab * s * mb * 4 / tp                 # fp32 logits and their gradient (vocabulary-parallel when tp > 1)
    mem = (states + work + act + logits) / GB
    fsdp = 3 * (dp - 1) / dp * (N / tp) * 2              # per micro-batch: all-gather forward, all-gather backward, reduce-scatter
    t_net = micro * fsdp / nic
    t_tp = 0.0 if tp == 1 else micro * 6 * L * (2 * (tp - 1) / tp * (s * mb * h * 2)) / nvlink   # 4 all-reduces per layer, plus 2 for the forward pass that full recomputation runs again
    print(f"{name:34s} memory {mem:5.1f} GB | micro-batches {micro:3d} | network {t_net:5.1f} s + NVLink {t_tp:4.1f} s vs compute {compute:4.1f} s")

plan("A: FSDP 64, 1 sequence per GPU", 1, 1)
plan("B: FSDP 64, 2 sequences per GPU", 1, 2)
plan("C: tensor 8 in node x FSDP 8", 8, 8)
```

![[diagram: 03-layout-plans | If nothing overlapped, plain FSDP over 64 GPUs would spend about as long on the network as on compute; tensor parallelism inside the node cuts it to a few seconds.]]

It prints a compute time of 17.4 s and these rows: **A** (FSDP over 64, one sequence per GPU) 40 GB per GPU, 2 micro-batches, 16.5 s of network, about equal to the compute, so any imperfect overlap shows up as lost MFU; **B** (two sequences per GPU) 59 GB, 1 micro-batch, 8.3 s, half the gathers per token at the cost of memory; **C** (tensor parallelism 8 inside each node with sequence parallelism, FSDP over 8 nodes, eight sequences per data-parallel rank) 37 GB, 2 micro-batches, 1.8 s of network plus 2.0 s of NVLink. The NVLink term counts 6 tensor-parallel all-reduces per layer: the 4 of a forward and backward pass, plus 2 more because full recomputation runs the forward pass again. The plan: start with B (the simplest to run, and it fits), profile it, and move to C if the profile shows exposed communication. The model does not say the network time will be hidden; it says how much has to be.

## 11. Failure at scale

Llama 3 405B pre-training on up to 16,000 GPUs saw 466 job interruptions in a 54-day window. Of the 419 unexpected ones, about 78% were attributed to confirmed or suspected hardware problems, and GPUs alone accounted for 58.7% [Llama3]. Training is synchronous, so a single failure can require restarting the whole job. The team reports above 90% effective training time, with automated cluster maintenance causing at least one planned interruption daily, and only three interruptions needed manual intervention [Llama3]. 466 interruptions in 54 days is one about every 2.8 hours. That is what the source supports: failures were frequent at that scale and mostly hardware, and the answer was automation and checkpoints (lecture 2 covers what a checkpoint must hold and what it costs), not an absence of failures. The source does not report how often checkpoints were written, so "save often" is a design response, not a reported number.

Stragglers are subtler. A GPU that is slow but not dead makes every collective wait. The paper says even a single straggler "can slow down thousands of other GPUs", often looking like slow communication, and that they built tools to rank suspicious communicators [Llama3]. They also saw a 1 to 2% throughput swing by time of day, which they trace to mid-day heat affecting GPU clock behavior, and note that all GPUs stalling at once, for example during a checkpoint, causes power swings "on the order of tens of megawatts" [Llama3]. These are reported observations. They explain why a plan that looks fine on a spreadsheet can lose double-digit percentages in practice.

## Worked example

**Per-GPU memory, step by step.** Take $\Psi = 7.5 \times 10^9$ parameters and $N_d = 64$ GPUs. Use 2 bytes of weights, 2 of gradients, and 12 of optimizer state per parameter.

- Plain data parallel: $16\Psi = 120$ GB.
- Shard optimizer state: $2\Psi + 2\Psi + 12\Psi/64 = 15 + 15 + 1.41 = 31.4$ GB.
- Also shard gradients: $2\Psi + 14\Psi/64 = 15 + 1.64 = 16.6$ GB.
- Also shard parameters: $16\Psi/64 = 1.88$ GB.

These match Table 1 of the ZeRO paper (120, 31.4, 16.6 and 1.88 GB) [ZeRO]. The last three all fit in 80 GB with room left for activations, which these figures omit.

**Pipeline idle time, step by step.** Four stages, forward pass costing 1 unit and backward 2 units per micro-batch, GPipe schedule (all forwards, then all backwards).

- With $m = 1$: total time is $3 \times (1 + 3) = 12$ units, work per stage is 3. Idle $= 9/12 = 75\%$.
- With $m = 4$: total time is $3 \times (4 + 3) = 21$, work is 12. Idle $= 9/21 = 43\%$.
- With $m = 16$: total time is $3 \times 19 = 57$, work is 48. Idle $= 9/57 = 16\%$.

The event simulation of section 7 matches $(p-1)/(m+p-1)$ in every case, and so does 1F1B, whose bubble is the same. With 16 stages and 64 micro-batches, idle is 19%; the interleaved schedule with $v = 4$ divides the bubble by 4.

**The ring, by hand.** Four GPUs, a tensor of 4 chunks each. Reduce-scatter takes 3 steps, each GPU sending one chunk per step: 3 chunks. All-gather takes another 3: 6 chunks in all, $6/4 = 1.5$ tensors, equal to $2(4-1)/4$.

**Does the Llama 3 table hang together?** With 8,192 GPUs at 430 TFLOPs each, the cluster does $3.5 \times 10^{18}$ FLOPs per second. The run needs $6 \times 405 \times 10^9 \times 15.6 \times 10^{12} = 3.8 \times 10^{25}$ FLOPs. That is 125 days on 8,192 GPUs, or about 67 days at 16,384 GPUs and 400 TFLOPs each. The paper does not report the run's length. Its 54-day reliability window [Llama3] is a stretch of the run, not the whole of it, so it cannot confirm this estimate. I recomputed the first row's GPU count and token count; they agree with the paper to the precision it gives. That checks consistency, not that the numbers are right.

**A layout, end to end.** Section 10's three layouts for the 64-GPU job: compute 17.4 s per step; network time 16.5, 8.3 and 1.8 s (plus 2.0 s of NVLink for C); memory 40, 59 and 37 GB per GPU.

## Limits and open questions

**What is established.** The ZeRO memory formulas and Table 1; Megatron's communication structure per layer; the pipeline bubble formulas and 1F1B's in-flight bound (I verified both by simulation, with equal stage times); the Llama 3 configurations, MFU and interruption counts.

**What is a model of mine.** The ring simulation and cost model (latency of 5 microseconds assumed), the 64-GPU layout (MFU 40% assumed, network and NVLink at spec rates, no overlap), and the context-parallel balance count. Treat them as estimates to check with a profile.

**What the sources do not give.**
- **Overlap.** Real systems hide communication behind computation; the CS336 notes list overlap as missing from their bare-bones implementations [CS336]. The communication times here are upper bounds on exposed communication, not predictions.
- **Optimal layouts.** None of the papers gives a procedure that produces the best $(TP, PP, DP)$ for a new model and cluster. Llama 3 reports the layout it used and why individual choices were made, not a search over alternatives. The procedure in section 10 narrows the options; it does not prove one best.
- **Unequal stages.** The bubble formula assumes equal stage times; Llama 3's slow last stage shows real stages are not equal [Llama3].
- **Expert parallelism.** Its cost depends on routing and is measured, not derived here.
- **Numerics.** Summing gradients in a different order changes the low bits (lecture 2 showed this on a million numbers); how much it matters for large runs is not measured in these sources.

**Utilization numbers are not comparable across papers.** Megatron's "76% scaling efficiency" compares 512 GPUs with a single-GPU baseline that itself ran at 30% of peak [Megatron]. Llama 3's "43% MFU" compares model FLOPs with hardware peak [Llama3]. Different quantities on different chips (V100 and H100) in different years. When a paper gives only one, ask what it divides by. The $6NT$ formula also ignores attention, which at 131,072 tokens (the third row of the table) is a much larger share of the work (lecture 2 computes it); I did not find which accounting the paper uses for that row.

**The network shapes the plan.** Llama 3's cluster is a three-level network: 16 GPUs per rack, 3,072 GPUs per pod with full bisection bandwidth, and eight pods joined with an oversubscription ratio of 1:7 at the top, and a topology-aware scheduler [Llama3]. The team tuned a RoCE cluster and an InfiniBand cluster to give equivalent performance for these workloads [Llama3]. Treat any published layout as an answer to a specific network. The CS336 notes state the rule of thumb (tensor parallelism needs very fast interconnects; pipeline parallelism can work over slow ones) [CS336]; it is a design heuristic, and section 5's numbers are its quantitative form.

**Reading a parallelism claim.** Ask: which quantity is reported (scaling efficiency against one GPU, or utilization against peak)? What batch per GPU did it use (Llama 3's own table shows utilization falling a few points when the per-group batch halved)? Was the network the same as yours? How long was the measurement (an hour will not show the interruptions a 54-day run does)? The strongest evidence is a table of configurations with batch, sequence length and achieved FLOPs per GPU, because you can recompute it.

## In practice

**Choose by a memory calculation.** Compute the bill (lecture 2): states at 16 bytes per parameter, activations at your micro-batch and sequence. If states plus activations fit one GPU, use DDP. If only the states do not, use FSDP (ZeRO-3) and full or selective recomputation. If FSDP's gathers are not hidden (profile: exposed all-gather time), add tensor parallelism inside nodes or raise the micro-batch. Add pipeline stages only when the model does not fit a node's worth of GPUs even so. Offload last.

**Keep the global batch fixed when the GPU count changes.** Data-parallel degree times micro-batch times accumulation steps equals the global batch; compute the new accumulation steps, and keep the learning rate. A job that changes its batch when it changes its GPU count is a different experiment.

**Per-rank data and loss.** Shard data across ranks with a sampler that is reseeded each epoch, so ranks see different data and the order changes. Normalize the loss by the global token count (all-reduce the count), not per rank.

**The FSDP2 settings to review:** wrap each Transformer block and then the root; `mp_policy` with `param_dtype=torch.bfloat16` and `reduce_dtype=torch.float32`; `reshard_after_forward` (true unless memory allows false); `set_requires_gradient_sync(False)` on all but the last micro-batch if you accumulate and have the memory for unsharded gradients; activation checkpointing per block [FSDP2].

**Measure.** Log tokens per second per GPU and MFU (lecture 2). Read a profiler trace for exposed all-gather, reduce-scatter and all-reduce time. Check intra-node bandwidth (an NCCL all-reduce benchmark such as the one linked from the CS336 notes) before blaming the code. For a job that hangs or runs 20% slow, compare per-rank step times to find a straggler (one slow rank shows as every other rank waiting in a collective), set collective timeouts so a hang becomes an error with a stack trace, and check GPU health and clocks on the slow node.

**What to look for in a review.** A layout with no memory or traffic calculation. Tensor parallelism across nodes. A micro-batch count below the pipeline depth. Loss averaged per rank. A claim of "linear scaling" with no MFU.

> **Common mistake.** Reading "stages 1 and 2 keep the volume at $2\Psi$" as "free". For stage 2 it holds per optimizer step only without accumulation; with accumulation, and in small-batch regimes where the per-layer all-gathers are latency-bound, sharding can cost real time.

## Explain it back

<details><summary>Prompt: Explain to a colleague why a ring all-reduce sends about twice the tensor size per GPU whatever the number of GPUs, and where latency comes in.</summary>

A good explanation covers:
- The tensor is cut into $N$ chunks; reduce-scatter takes $N-1$ steps of one chunk each, and all-gather another $N-1$.
- Total sent per GPU: $2(N-1)/N \cdot S$, below $2S$ (1.5 S at $N = 4$, 1.75 S at $N = 8$ in the simulation).
- Every link is busy every step, so the bandwidth term barely depends on $N$.
- The latency term grows as $2(N-1)\alpha$, so small messages over many GPUs are latency-bound (the 1 MB example: 10 ms of latency against 0.04 ms of transfer).
- Consequences: bucket gradients; tensor-parallel collectives stay small and inside a node.
</details>

<details><summary>Prompt: Explain ZeRO stages 1, 2 and 3 and FSDP: what each shards, what it costs in communication, and what you configure.</summary>

A good explanation covers:
- Optimizer state, then gradients, then parameters, divided among the data-parallel GPUs; the 120, 31.4, 16.6 and 1.88 GB figures.
- Volumes: $2\Psi$ for stage 1 (and for stage 2 without accumulation); $3\Psi$ for stage 3 (two parameter all-gathers plus the reduce-scatter).
- The accumulation caveat: stage 2 frees gradients after reducing them, so each micro-batch triggers a reduce-scatter.
- FSDP2 knobs: wrap unit, reshard after forward, mixed-precision policy, offload, prefetch.
- Offload as the last resort, and what it costs.
</details>

<details><summary>Prompt: Compare GPipe, 1F1B and interleaved pipeline schedules.</summary>

A good explanation covers:
- Bubble $(p-1)/(m+p-1)$ of the step (or $(p-1)/m$ of ideal time) for GPipe and 1F1B alike; the simulated 42.9%, 15.8%, 9.9%.
- Memory: GPipe holds $m$ micro-batches per stage, 1F1B at most $p$ (4, 3, 2, 1 for 4 stages).
- Interleaving: $v$ chunks per GPU divide the bubble by $v$ and multiply communication by $v$.
- Zero-bubble schedules split the backward pass and fill the bubble.
- Real stages are unequal (embedding, loss), which makes the formula optimistic.
</details>

<details><summary>Prompt: Walk through choosing a layout for a 70B full fine-tune on 64 GPUs.</summary>

A good explanation covers:
- Fix the global batch first; compute states (17.5 GB sharded) and activations (full recomputation).
- Compute time at an assumed MFU (17.4 s) and communication per layout (16.5, 8.3, 1.8 + 2.0 s).
- Why plain FSDP is borderline here, and how a bigger micro-batch or tensor parallelism inside the node changes the ratio.
- That every number is a model to check against a profile.
- Where pipeline, context and expert parallelism would enter, and when they would not.
</details>

## Interview questions

<details><summary>Question: DDP versus ZeRO-1, 2 and 3 (FSDP): memory per GPU and communication per step.</summary>

Model answer. DDP keeps all 16 bytes per parameter on every GPU and all-reduces the gradients: $2\Psi$ elements per GPU per step. ZeRO-1 shards the optimizer state (31.4 GB for a 7.5B model on 64 GPUs against 120), ZeRO-2 also the gradients (16.6 GB), ZeRO-3 also the parameters (1.88 GB). Stages 1 and 2 keep the volume at $2\Psi$ (reduce-scatter gradients, update the shard, all-gather parameters); stage 3 is $3\Psi$, since parameters are gathered in the forward and again in the backward pass. With gradient accumulation stage 2 reduce-scatters on every micro-batch. FSDP is the PyTorch implementation of stage 3.

Weak answer: "ZeRO splits the model across GPUs." That is model parallelism; ZeRO splits the redundant copies of the states and still runs data parallelism on the compute.

Follow-up: Why not ZeRO-3 everywhere? Per-layer all-gathers become latency-bound when the per-GPU batch is small, and the data-parallel degree times the micro-batch cannot exceed the useful global batch; tensor parallelism inside a node can be cheaper (layout C against A).
</details>

<details><summary>Question: Why is ring all-reduce traffic per GPU about 2x the tensor size whatever the GPU count? Where does latency come in?</summary>

Model answer. Cut the tensor into $N$ chunks. Reduce-scatter: $N-1$ steps, each GPU sending one chunk and adding what it receives. All-gather: $N-1$ more steps. Each GPU sends $2(N-1)$ chunks of $S/N$, so $2(N-1)S/N < 2S$. The time is $2(N-1)\alpha + 2(N-1)S/(N\beta)$: for a big tensor the second term dominates and barely changes with $N$; for a small one the $2(N-1)$ latencies dominate and grow with $N$.

Weak answer: "All-reduce sends the gradient to everyone, so $N$ times the size." That is a naive all-to-all broadcast; the ring sends each chunk's worth only twice.

Follow-up: What does that imply for tensor parallelism? Its collectives are small and frequent, so they are latency-bound and must run on the lowest-latency links, inside a node.
</details>

<details><summary>Question: Tensor parallelism did not reduce activation memory. Why, and what fixes it?</summary>

Model answer. Splitting the weights does not split the activations that sit outside the parallel regions: layer norms, dropouts and the boundary tensors are replicated across the tensor-parallel group, which is the $10\,sbh$ term in $sbh(10 + 24/t + 5as/(ht))$. Sequence parallelism splits those regions along the sequence dimension, turning each all-reduce into an all-gather plus a reduce-scatter. The bytes moved are the same, and the per-layer memory becomes $sbh(34/t + 5as/(ht))$. Recomputation and ZeRO-R's partitioned checkpoints are the other tools.

Weak answer: "Use more GPUs." More tensor-parallel GPUs only shrink the term that was already divided.

Follow-up: Does sequence parallelism add communication? No: a ring all-reduce is a reduce-scatter plus an all-gather, so the same bytes move.
</details>

<details><summary>Question: Compare pipeline schedules: bubble, in-flight micro-batches and memory.</summary>

Model answer. With $p$ stages and $m$ micro-batches, GPipe and 1F1B both have bubble $(p-1)/(m+p-1)$ of the step. GPipe holds every micro-batch's activations until the backward pass: $m$ per stage. 1F1B alternates forward and backward after a warm-up, so a stage holds at most $p$ (4, 3, 2, 1 for four stages), a large saving when $m \gg p$. Interleaving with $v$ chunks per GPU divides the bubble by $v$ and multiplies communication by $v$. Zero-bubble schedules split the backward into input-gradient and weight-gradient parts and use the second to fill idle time. All of this assumes equal stage times.

Weak answer: "1F1B has less bubble." It has the same bubble; its advantage is memory.

Follow-up: How many micro-batches for 8 stages and under 10% idle? $7/(m+7) < 0.1$ gives $m > 63$, about 64, and with GPipe that means 64 micro-batches of activations per stage.
</details>

<details><summary>Question: You have 64 H100s and a 70B full fine-tune at 8K context. Propose a layout and estimate memory and step time.</summary>

Model answer. Fix the global batch (say 128 sequences). States: $16 \times 70$ GB $= 1{,}120$ GB, so shard them: 17.5 GB per GPU over 64. Activations at 8K tokens need full recomputation, about 11 GB at one sequence per GPU. Compute at an assumed 40% MFU is about 17 s per step. Plain FSDP over 64 gathers about $3\Psi$ per micro-batch: roughly 16 s of network at 50 GB/s per GPU with a micro-batch of 1, 8 s with 2; tensor parallelism of 8 inside nodes with FSDP over 8 nodes cuts the network time to about 2 s plus about 2 s of NVLink. I would start with FSDP and a bigger micro-batch, profile for exposed communication, and move to tensor parallelism if needed. All numbers are estimates until profiled.

Weak answer: "Use the same layout as Llama 3 405B." That layout (TP 8, PP 16, DP 64) answers a 16,000-GPU job on a particular network; at 64 GPUs pipeline stages would add bubble for no memory need.

Follow-up: What changes if the GPU count doubles? Keep the global batch and learning rate, so the accumulation steps or micro-batch fall; the per-GPU share of states halves and the communication per token rises.
</details>

<details><summary>Question: How do you train on 128K-token sequences?</summary>

Model answer. Activations and attention grow with the sequence (the attention term quadratically), so split the sequence: context parallelism. Llama 3 uses a degree of 16, all-gathering keys and values so each rank computes attention for its own queries, which is more flexible with attention masks though the all-gather sits on the critical path. Ring attention instead passes key-value blocks around a ring and overlaps the transfer with blockwise attention, allowing sequences up to the device count times longer. Under a causal mask a contiguous split is unbalanced (in my count 5:1 between the slowest and fastest of 4 ranks), so ranks should hold both early and late blocks.

Weak answer: "Use gradient checkpointing." It cuts activation memory per layer but not the quadratic attention work or the single-GPU sequence limit.

Follow-up: What does it cost? In Llama 3's Table 4, the third row ran at 38% MFU against 41 to 43% for the 8K rows.
</details>

<details><summary>Question: A 512-GPU job hangs at step 3,000, or runs 20% slow. How do you find the cause?</summary>

Model answer. Start from what the sources say about scale: failures are frequent (Llama 3 had an interruption about every 2.8 hours, 78% of the unexpected ones hardware) and a single straggler slows every collective. For a hang: collective timeouts to surface which rank did not arrive, then the logs and health of that rank's node. For a slowdown: per-rank step times (one slow rank means all the others wait inside a collective), a profiler trace for exposed communication, GPU clocks and temperatures on the slow node, and a bandwidth benchmark inside and between nodes. Then compare MFU with the expected value for the layout.

Weak answer: "Restart the job." It may work, but it destroys the evidence and the same node will slow the next run.

Follow-up: Why look at the slowest rank rather than the average? Synchronous training moves at the pace of the slowest participant at every collective.
</details>

## Check yourself

<details><summary>Why is a data-parallel step exactly equal to a single-GPU step only under a condition, and what is it?</summary>With a mean-over-examples loss and equal slices, the gradient of the whole batch is the mean of the slices' gradients, so all-reduce gives the same step up to rounding. With a token-mean loss and unequal real-token counts per rank, averaging per-rank means is not the full-batch gradient (off by 0.78 in the lecture's example); sum the gradients and token counts across ranks and divide once.</details>

<details><summary>A 70B-parameter model has 16 bytes of state per parameter. How much memory does plain data parallelism need on each GPU, and what does ZeRO stage 3 need with 64 GPUs?</summary>Plain: $16 \times 70 = 1{,}120$ GB per GPU, which fits nowhere. Stage 3: $1{,}120/64 = 17.5$ GB for the state, plus activations and temporary buffers.</details>

<details><summary>Why does Megatron split the first MLP matrix by columns and not by rows?</summary>$\mathrm{GeLU}(X_1A_1 + X_2A_2)$ is not equal to $\mathrm{GeLU}(X_1A_1) + \mathrm{GeLU}(X_2A_2)$, so a row split would need a sync before the GeLU. A column split lets each GPU apply GeLU to its own output columns with no communication.</details>

<details><summary>You have 8 pipeline stages. About how many micro-batches keep the idle fraction under 10%, and how many micro-batches' activations does a stage hold under 1F1B?</summary>You need $7/(m+7) < 0.1$, so $m + 7 > 70$ and $m > 63$: about 64 micro-batches (9.9% idle in the simulation at $m = 64$). This uses equal stage times and the idealized formula, so treat 64 as a minimum, not a rule. Under 1F1B the first stage holds at most 8 micro-batches (the number of stages), not 64.</details>

<details><summary>Which parallelism would you put across servers, and which inside a server?</summary>Tensor parallelism (with sequence parallelism) inside a server, over NVLink, because it synchronizes inside every layer: the lecture's numbers put it at about 18 times slower on a 50 GB/s network than on H100 NVLink. Data parallelism, which communicates once per step, across servers, with pipeline stages in between.</details>

## References
