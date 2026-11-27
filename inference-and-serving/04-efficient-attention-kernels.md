---
format: 2
course: inference-and-serving
order: 4
slug: efficient-attention-kernels
title: Efficient attention kernels
promise: Explain why attention is limited by memory movement, how tiling with an online softmax computes the exact result without the big matrix, how one GPU kernel is organized, and how prefill and decode kernels differ in serving.
visibility: public
video: false
minutes: 52
objectives:
  - Explain why standard attention is memory-bound and what the N by N score matrix costs in memory and traffic.
  - Merge two partial softmax results using a running maximum and a running sum, prove the merge exact, and use it across tiles and across splits of the cache.
  - Estimate HBM traffic and operations per byte for tiled attention from sequence length, head dimension, tile shape and on-chip memory, and compare the two loop orders.
  - Describe how a kernel maps onto streaming multiprocessors, thread blocks and warps, and what FlashAttention-2 and FlashAttention-3 changed.
  - Explain why decode needs a split-KV kernel, and how to check which attention backend an engine uses and whether a switch changed the numbers.
prerequisites: [prefill-and-decode, kv-cache-and-gqa]
sources:
  - { id: FlashAttention, title: "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness", url: "https://arxiv.org/abs/2205.14135", used_for: "sections 2 to 5 (memory hierarchy, standard attention, Algorithm 1, IO complexity, Figure 1, Figure 2, benchmarks, limitations, head dimension 128 in the appendix)" }
  - { id: FlashAttention2, title: "FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning", url: "https://arxiv.org/abs/2307.08691", used_for: "abstract; sections 1 and 3 (non-matmul FLOPs 16 times costlier on an A100, loop order, parallelism over sequence length, work partitioning between warps, split-K)" }
  - { id: FlashAttention3, title: "FlashAttention-3: Fast and Accurate Attention with Asynchrony and Low-precision (arXiv 2407.08608)", url: "https://arxiv.org/abs/2407.08608", used_for: "abstract (Hopper asynchrony, warp specialization, FP8; 35 percent utilization of FlashAttention-2 on H100; 740 TFLOP/s with FP16)" }
  - { id: FlashDecoding, title: "Flash-Decoding for long-context inference (Dao, Haziza, Massa, Sizov; Stanford CRFM blog, 12 October 2023)", url: "https://crfm.stanford.edu/2023/10/12/flashdecoding.html", used_for: "splitting the keys and values, log-sum-exp reduction across splits, occupancy at batch 1, up to 8 times faster decoding on very long sequences (the authors' benchmark)" }
  - { id: FlashInfer, title: "FlashInfer: Efficient and Customizable Attention Engine for LLM Inference Serving (arXiv 2501.01005)", url: "https://arxiv.org/abs/2501.01005", used_for: "abstract (block-sparse KV formats, load-balanced scheduling compatible with CUDA graphs, integration in vLLM and SGLang)" }
  - { id: OnlineSoftmax, title: "Online normalizer calculation for softmax (Milakov and Gimelshein, arXiv 1805.02867)", url: "https://arxiv.org/abs/1805.02867", used_for: "abstract (softmax with fewer memory accesses; up to 1.3 times)" }
  - { id: RabeStaats, title: "Self-attention Does Not Need O(n^2) Memory (Rabe and Staats, arXiv 2112.05682)", url: "https://arxiv.org/abs/2112.05682", used_for: "abstract (O(1) memory in sequence length for attention, time still O(n^2))" }
  - { id: CUDAGuide, title: "CUDA Programming Guide, Programming Model (NVIDIA, read 25 November 2026)", url: "https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html", used_for: "streaming multiprocessors, thread blocks and grids, warps and SIMT, register file and shared memory" }
  - { id: ScalingBook, title: "How To Scale Your Model, Part 7: All About Transformer Inference (Austin et al., Google DeepMind, 4 February 2025)", url: "https://jax-ml.github.io/scaling-book/inference/", used_for: "arithmetic intensity of attention, ST/(S+T): about T/2 in prefill and about 1 in decode" }
  - { id: PagedAttention, title: "Efficient Memory Management for Large Language Model Serving with PagedAttention", url: "https://arxiv.org/abs/2309.06180", used_for: "section 5.1 (fused block read and attention kernel, one warp per block), section 7.1 (kernel overhead), section 7.2 (block size and GPU parallelism)" }
  - { id: vLLMBackends, title: "vLLM design document: Attention Backend Feature Support (stable, vLLM 0.34.0, read 25 November 2026)", url: "https://docs.vllm.ai/en/stable/design/attention_backends/", used_for: "--attention-backend, priority order of backends, the first compatible backend is chosen, an explicit but invalid choice raises an error, the support table (dtypes, KV dtypes, block sizes, head sizes), FlashAttention version by GPU generation" }
  - { id: vLLM, title: "vLLM documentation (stable; vLLM 0.34.0, released 16 November 2026, read 25 November 2026)", url: "https://docs.vllm.ai/en/stable/", used_for: "home page (list of attention kernels the engine uses)" }
  - { id: PyTorchSDPA, title: "torch.nn.attention.sdpa_kernel and scaled_dot_product_attention (PyTorch 2.15.0, installed docstring)", url: "https://docs.pytorch.org/docs/stable/generated/torch.nn.attention.sdpa_kernel.html", used_for: "a context manager that selects the attention backend (MATH, FLASH_ATTENTION, EFFICIENT_ATTENTION, CUDNN_ATTENTION); used in the CPU experiment of section 5" }
  - { id: CS336, title: "Stanford CS336: Language Modeling from Scratch (Spring 2026)", url: "https://cs336.stanford.edu/", used_for: "schedule (lecture 6 on kernels and Triton, assignment 2 implementing FlashAttention2 in Triton); scope comparison only, not technical proof" }
  - { id: Llama3, title: "The Llama 3 Herd of Models", url: "https://arxiv.org/abs/2407.21783", used_for: "Table 3 (8B model: model dimension 4,096, 32 attention heads, 32 layers)" }
checked: 2026-11-25
---

## In brief

A chef works at a small counter. The pantry is across the street. The counter is fast, because everything on it is within arm's reach. The pantry is huge, but every trip across the street is slow.

One way to cook a big banquet: carry ingredients over, prepare one giant intermediate dish that fills the pantry, carry it back to the counter to season it, put it away again, carry it back once more to plate it. Most of the evening is spent on the street, not at the stove.

A smarter chef works in small batches. She brings a few ingredients to the counter, finishes that batch completely, and moves on, never making the giant intermediate dish. She keeps a short note of what she has done so far, so the batches combine into exactly the same banquet. Far fewer trips. Same food.

This is the idea behind the fast attention programs used in modern language models. Attention is the step where each word looks at all the earlier words. Done the plain way, it builds a table with one entry for every pair of words. For a long text that table is enormous, and shuttling it between the big slow memory and the small fast memory is where the time goes. The fast programs work in small blocks that fit in the fast memory, and they get exactly the same answer.

The lesson goes beyond attention. On modern chips, arithmetic is cheap and moving data is expensive, so a program that does more arithmetic but makes fewer trips can be much faster. In decode the table is only one row long, and the problem becomes keeping the many cooks busy.

Here is where the analogy breaks. The chef's batches really are different dishes that must be combined, and her trick has to be carefully designed to avoid changing the food. In attention, the combining step is a piece of algebra that is exact, not approximate. Also, a GPU has thousands of cooks, each with a tiny counter, and the hard part is keeping all of them busy.

## 1. Memory has levels, and a kernel has a shape

A GPU has several kinds of memory. The FlashAttention paper describes an A100: 40 to 80 GB of main memory, called **HBM**, at 1.5 to 2.0 TB/s, and 192 KB of on-chip **SRAM** in each of 108 multiprocessors, at roughly 19 TB/s. The on-chip memory is an order of magnitude faster than HBM and many orders of magnitude smaller [FlashAttention]. These are the figures of one GPU, the A100; newer parts differ, and this lecture keeps the A100's figures wherever it counts.

![[diagram: 04-memory-hierarchy | The memory levels of an A100-class system. Each step down is larger and much slower.]]

Every GPU program, called a **kernel**, has the same shape: load inputs from HBM, compute, write outputs back to HBM. An operation is **memory-bound** when the time to move its data exceeds the time to compute on it. The paper lists the common memory-bound operations: element-wise ones such as activations and dropout, and reductions such as softmax and layer norm [FlashAttention]. Lecture 1 met the same idea in the weights. Here it is applied to attention.

### How a kernel is laid out

The words used in kernel papers have precise meanings. A GPU is a collection of **streaming multiprocessors** (SMs); each SM has its own register file and a unified data cache that provides **shared memory** and L1 cache [CUDAGuide]. When a kernel launches, it runs many threads, grouped into **thread blocks**, and the thread blocks form a **grid**. All the threads of a thread block run on a single SM and can share its shared memory. A grid may hold millions of blocks while the GPU has tens or hundreds of SMs, there is no guarantee about the order in which blocks are scheduled, and a block cannot rely on results from another block [CUDAGuide]. Inside a block, threads are grouped into **warps** of 32 threads that execute the same instruction together [CUDAGuide]. Registers are per thread; shared memory is allocated per block [CUDAGuide].

So "the on-chip memory" of the last paragraph is, concretely, the registers and shared memory of an SM, and a tile of attention is the working set of one thread block. Two more facts matter for attention kernels. First, matrix multiplication runs on special units, the tensor cores. FlashAttention-2's authors put numbers on the gap: an A100 has a peak of 312 TFLOP/s for 16-bit matrix multiplication but only 19.5 TFLOP/s for other 32-bit arithmetic, so each non-matmul operation is 16 times as expensive as a matmul operation [FlashAttention2]. Second, the number of thread blocks decides whether the SMs are all busy. With 108 SMs on an A100, a kernel with 8 thread blocks leaves most of the chip idle. Both facts return in sections 6 and 8.

## 2. Standard attention writes a matrix it never needed

For one head, with $N$ tokens and head dimension $d$, attention computes:

$$S = QK^\top, \quad P = \text{softmax}(S), \quad O = PV$$

Here $Q$, $K$, $V$ are $N \times d$ matrices of queries, keys, and values. $S$ holds one score for each pair of tokens, so it is $N \times N$, and so is $P$. A standard implementation runs this as three steps. It writes $S$ to HBM, reads it back to compute $P$ and writes $P$, then reads $P$ again to multiply by $V$ [FlashAttention]. The matrices are needed only as stepping stones to $O$. (`how-language-models-work/03` builds attention and its causal mask; here only the cost matters.)

![[diagram: 04-standard-vs-flash | Standard attention sends two N by N matrices through HBM. FlashAttention keeps everything in on-chip memory and writes only the output.]]

Since $N$ is usually much larger than $d$ (for GPT-2, $N = 1024$ and $d = 64$), the $N \times N$ traffic dominates. A softmax over those entries does little arithmetic per byte, so the middle step is slow however fast the chip is. The matrix is also large in its own right: for one head with $N = 4096$ in 16-bit numbers, $S$ has 16.8 million entries, 33.6 MB; with 32 heads that is 1.07 GB per layer, per sequence. At $N = 32{,}768$ it is 2.15 GB per head and 68.7 GB for 32 heads, more than most GPUs hold. The Worked example computes these.

## 3. Tile the computation

The fix starts with the observation that output row $i$ depends only on query row $i$ and on all of $K$ and $V$. So the kernel can split $Q$ into blocks of rows and $K$ and $V$ into blocks of columns, and visit the score matrix one tile at a time.

![[diagram: 04-tile-grid | The score matrix as a grid of tiles. Only the current tile lives on chip, and per-row running statistics carry the result forward.]]

For each block of keys and values, the kernel loops over blocks of queries. It loads a query block, computes one small tile of scores, uses it, and discards it. The full matrix never exists. The kernel is fused, so one kernel does the matrix multiply, the softmax, and the second matrix multiply [FlashAttention]. A tile is the working set of one thread block, so it must fit in the on-chip memory together with everything else the block keeps there. Algorithm 1 of the paper sets the key block to $B_c = \lceil M / 4d \rceil$ columns and the query block to $B_r = \min(\lceil M/4d \rceil, d)$ rows, where $M$ is the on-chip memory in numbers. The paper does not say where the 4 comes from. My reading: four blocks of width $d$ must be on chip at once, the current $Q_i$, $K_j$, $V_j$ and $O_i$, so $4 B d \le M$. For one example, a 128-row query block, 64-column key block and $d = 64$ in 16 bits: the query block takes 16 KiB, the key and value blocks 8 KiB each, the output block 16 KiB and the score tile 16 KiB, 64 KiB in all, or 96 KiB if the output and the scores are kept in 32-bit numbers. Both fit in the 192 KB of an A100 SM. Doubling $d$ doubles the query, key, value and output blocks, so the head dimension limits the tile, and the tile limits the traffic saving (section 6): the paper notes that at head dimension 128 "each block requires more memory, so we need to use smaller block sizes to fit into SRAM" [FlashAttention].

## 4. The trick: an online softmax, and why it is exact

Softmax of a row divides each exponential by the sum over the whole row. A tile holds only part of the row, so how can it produce final weights? It does not need to. Each tile computes a **partial result** with its own maximum $m$, its own sum of exponentials $\ell$, and the unnormalized weighted sum of values $o$, and these combine exactly. To keep the exponentials from overflowing, softmax subtracts the row maximum. When a later tile has a larger maximum, the earlier partial results are multiplied by $e^{m_{\text{old}} - m_{\text{new}}}$, which re-expresses them relative to the new maximum. The kernel keeps $m$, $\ell$, and the unnormalized output for each row, and updates them tile by tile. At the end, one division gives the output. The paper calls this decomposing the softmax with scaling and bookkeeping of statistics [FlashAttention]. Nothing is dropped, so there is no approximation: the output equals $\text{softmax}(QK^\top)V$, up to floating-point rounding.

The proof is short. Let a row of scores be split into blocks. For block $b$ define $m_b = \max s$, $\ell_b = \sum e^{s - m_b}$, and $o_b = \sum e^{s - m_b} v$. For two blocks, with $m = \max(m_1, m_2)$:

$$\ell = e^{m_1 - m}\ell_1 + e^{m_2 - m}\ell_2, \qquad o = e^{m_1 - m}o_1 + e^{m_2 - m}o_2$$

Here $e^{m_b - m}$ converts a sum computed relative to $m_b$ into one relative to $m$, since $e^{s - m_b} \cdot e^{m_b - m} = e^{s - m}$. So $\ell$ and $o$ equal what a single pass over the whole row would produce, and $o / \ell$ is the softmax-weighted average. The operation is associative, which is why tiles can be visited in any order, in parallel, and combined in a tree. Subtracting the maximum also keeps $e^{s - m}$ at most 1, which avoids overflow for large scores. The Worked example runs this by hand for a row of four scores.

![[diagram: 04-online-softmax-merge | The merge from the Worked example: block statistics are combined with a rescale factor, and the result equals the direct softmax.]]

The trick is older than the kernels. Milakov and Gimelshein showed in 2018 that a softmax can be computed in a single pass over the data with a running normalizer, with fewer memory accesses, and measured up to 1.3 times faster softmax [OnlineSoftmax]. Rabe and Staats showed in 2021 that attention itself needs only $O(1)$ memory with respect to sequence length (with a practical version at $O(\sqrt{n})$) while its time stays $O(n^2)$ [RabeStaats]. FlashAttention's contribution was to make it fast on a GPU by counting traffic between HBM and SRAM and fusing everything into one kernel.

## 5. The algorithm in code, and what it buys

This is a complete tiled attention forward pass, following the paper's Algorithm 1, with a counter for the elements it reads from and writes to HBM. A standard implementation serves as the reference.

```python
import numpy as np

def naive_attention(Q, K, V):
    S = Q @ K.T / np.sqrt(Q.shape[1])                  # N x N scores, all of them
    P = np.exp(S - S.max(1, keepdims=True)); P /= P.sum(1, keepdims=True)
    return P @ V

def tiled_attention(Q, K, V, Br, Bc):
    N, d = Q.shape
    O, l, m = np.zeros((N, d)), np.zeros(N), np.full(N, -np.inf)
    hbm = 0
    for j in range(0, N, Bc):                           # outer loop: blocks of K and V
        Kj, Vj = K[j:j+Bc], V[j:j+Bc]; hbm += Kj.size + Vj.size
        for i in range(0, N, Br):                       # inner loop: blocks of Q
            Qi, Oi, li, mi = Q[i:i+Br], O[i:i+Br], l[i:i+Br], m[i:i+Br]
            hbm += Qi.size + Oi.size + 2 * Qi.shape[0]  # read Q, O, l, m
            S = Qi @ Kj.T / np.sqrt(d)                  # one small tile, lives in SRAM
            m_t = S.max(1)
            P = np.exp(S - m_t[:, None])
            l_t = P.sum(1)
            m_new = np.maximum(mi, m_t)
            a, b = np.exp(mi - m_new), np.exp(m_t - m_new)   # rescale old and new partials
            l_new = a * li + b * l_t
            O[i:i+Br] = ((a * li)[:, None] * Oi + b[:, None] * (P @ Vj)) / l_new[:, None]
            l[i:i+Br], m[i:i+Br] = l_new, m_new
            hbm += Oi.size + 2 * Qi.shape[0]            # write O, l, m
    return O, hbm

rng = np.random.default_rng(0)
N, d = 512, 64
Q, K, V = (rng.normal(size=(N, d)) for _ in range(3))
ref = naive_attention(Q, K, V)
for Br, Bc in ((64, 64), (32, 128), (512, 512)):
    out, hbm = tiled_attention(Q, K, V, Br, Bc)
    print(Br, Bc, "max abs diff", float(np.abs(out - ref).max()), "HBM elements", hbm)
print("standard", 4 * N * N + 4 * N * d)
```

```
64 64 max abs diff 6.106226635438361e-16 HBM elements 868352
32 128 max abs diff 5.551115123125783e-16 HBM elements 466944
512 512 max abs diff 8.049116928532385e-16 HBM elements 165888
standard 1179648
```

The outputs agree to rounding error in all three. The standard method moves $4N^2 + 4Nd = 1{,}179{,}648$ elements here. Tile shape alone changes the saving from 1.4 times (64 × 64) to 2.5 times (32 × 128). The single 512 × 512 tile reaches 7.1 times, but a tile that large would not fit in on-chip memory. It shows the limit: fewer passes over the queries move less data, so large key blocks win. This loop moves $O$ in and out on every pass, which section 6 revisits.

The paper proves two things. The extra memory beyond inputs and outputs is linear in $N$, instead of quadratic. And the number of HBM accesses falls from $\Theta(Nd + N^2)$ to $\Theta(N^2 d^2 / M)$, where $M$ is the on-chip memory size. A lower bound shows that no exact algorithm can do asymptotically better across the full range of $M$ [FlashAttention]. So the saving factor is about $M/d^2$, and it does not depend on $N$.

Speed follows from traffic and not from arithmetic. In the paper's measurement of the attention layer of GPT-2 medium on an A100 (sequence length 1,024, head dimension 64, 16 heads, batch 64, forward and backward), FlashAttention does more arithmetic than standard attention, 75.2 GFLOPs against 66.6, because it recomputes in the backward pass. It moves 4.4 GB against 40.3 GB, and runs in 7.3 ms against 41.7 ms [FlashAttention]. FLOPs rose 13 percent and time fell by a factor of 5.7. Runtime tracked bytes. The authors also vary the key block size and show that as blocks grow, HBM accesses and runtime fall, up to a point, after which other bottlenecks take over and larger blocks no longer fit in on-chip memory [FlashAttention]. They report up to 20 times better memory efficiency than exact baselines at long sequences, and end-to-end training speedups such as up to 3 times on GPT-2 against the Hugging Face implementation, and 1.7 times against Megatron-LM. When someone proposes an approximate attention that cuts FLOPs, the paper's warning applies: many such methods reduce FLOPs but do not give wall-clock speedups, because they ignore memory access [FlashAttention].

### Real library code, on a CPU

PyTorch exposes the same choice. The function `scaled_dot_product_attention` can run a `MATH` backend, which builds the score matrix, or a `FLASH_ATTENTION` backend, which tiles; the context manager `sdpa_kernel` selects one [PyTorchSDPA]. This is my measurement, with PyTorch 2.15.0 on the CPU of one PC (8 heads of dimension 64, causal, 32-bit numbers), so it is a CPU implementation and not a GPU kernel, but the idea is the same:

```python
import time, torch
import torch.nn.functional as F
from torch.nn.attention import sdpa_kernel, SDPBackend
from torch.profiler import profile, ProfilerActivity

torch.manual_seed(0)
heads, d = 8, 64
for N in (1024, 4096):
    q, k, v = (torch.randn(1, heads, N, d) for _ in range(3))
    res = {}
    for name, be in (("math", SDPBackend.MATH), ("flash", SDPBackend.FLASH_ATTENTION)):
        with sdpa_kernel(be):
            F.scaled_dot_product_attention(q, k, v, is_causal=True)                    # warm up
            t0 = time.perf_counter()
            for _ in range(3): out = F.scaled_dot_product_attention(q, k, v, is_causal=True)
            res[name] = (out, (time.perf_counter() - t0) / 3)
    print(N, {k: round(1e3 * t, 1) for k, (o, t) in res.items()}, "ms; max difference", f"{float((res['math'][0] - res['flash'][0]).abs().max()):.1e}")

N = 4096
q, k, v = (torch.randn(1, heads, N, d) for _ in range(3))
for name, be in (("math", SDPBackend.MATH), ("flash", SDPBackend.FLASH_ATTENTION)):
    with sdpa_kernel(be), profile(activities=[ProfilerActivity.CPU], profile_memory=True) as prof:
        F.scaled_dot_product_attention(q, k, v, is_causal=True)
    big = max(abs(e.self_cpu_memory_usage) for e in prof.key_averages())
    print(f"{name}: largest single allocation {big / 1e6:.1f} MB (the score matrices alone: {N * N * heads * 4 / 1e6:.0f} MB)")
```

```
1024 {'math': 77.4, 'flash': 9.3} ms; max difference 7.2e-07
4096 {'math': 532.8, 'flash': 120.0} ms; max difference 7.2e-07
math: largest single allocation 654.3 MB (the score matrices alone: 537 MB)
flash: largest single allocation 8.4 MB (the score matrices alone: 537 MB)
```

*One machine's run; the timings vary with load (an earlier run gave 814 and 144 ms at 4,096 tokens).* The two backends agree to 7e-7, so the tiled one is exact in the sense of this lecture. At 4,096 tokens the tiled backend was about 4 to 6 times faster in my two runs (a reviewer's run on a busier machine gave 3.6) and never allocated more than 8.4 MB at once, while the plain one allocated 654 MB. That is the prediction of the traffic model: same arithmetic, far fewer bytes through the slow memory.

## 6. Head dimension, loop order, and FlashAttention-2 and -3

The traffic of Algorithm 1 depends on the head dimension through the tile size. Counting with the algorithm's own tile rule, the ratio to standard attention is near $M/(3d^2)$. The next code counts HBM traffic exactly for the loop order of Algorithm 1 and for the order in which the loops are swapped, with query blocks outside, as FlashAttention-2 does [FlashAttention2]. In the swapped order each query block is read once and its output is written once, but the keys and values are streamed once per query block. The last column is operations per byte, using the $4N^2 d$ operations of the two matrix products; compare it with the balance point of the GPU (153 for the A100, lecture 1):

```python
def hbm_fa1(N, d, Br, Bc):                       # Algorithm 1: outer loop over key blocks, inner over query blocks
    Tc = -(-N // Bc)
    return 2 * N * d + Tc * (3 * N * d + 4 * N)  # K and V once; per key block: read Q, O, (l, m) and write O, (l, m)

def hbm_fa2(N, d, Br, Bc):                       # loops swapped: outer over query blocks, output stays on chip
    Tr = -(-N // Br)
    return N * d + Tr * 2 * N * d + N * d + N    # Q once; K and V streamed once per query block; write O and the log-sum-exp once

N, M, bytes_ = 4096, 98_304, 2                   # M: 16-bit elements in 192 KB of on-chip memory
print(f"{'':28} {'d':>4} {'Br':>4} {'Bc':>4} {'HBM MB':>8} {'vs standard':>12} {'FLOP/byte':>10}")
for d in (64, 128):
    Bc, Br = -(-M // (4 * d)), min(-(-M // (4 * d)), d)
    std = 4 * N * N + 4 * N * d
    flops = 4 * N * N * d
    for name, f, br in (("standard", None, None), ("Algorithm 1 order", hbm_fa1, Br), ("loops swapped, Br = 128", hbm_fa2, 128)):
        e = std if f is None else f(N, d, br, Bc)
        print(f"{name:28} {d:4d} {br or '-':>4} {Bc if f else '-':>4} {e*bytes_/1e6:8.1f} {std/e:11.1f}x {flops/(e*bytes_):10.0f}")
print("A100 balance point, FLOP/byte:", round(312e12 / 2.039e12))
```

```
                                d   Br   Bc   HBM MB  vs standard  FLOP/byte
standard                       64    -    -    136.3         1.0x         32
Algorithm 1 order               64   64  384     18.7         7.3x        230
loops swapped, Br = 128         64  128  384     34.6         3.9x        124
standard                      128    -    -    138.4         1.0x         62
Algorithm 1 order              128  128  192     72.0         1.9x        119
loops swapped, Br = 128        128  128  192     69.2         2.0x        124
A100 balance point, FLOP/byte: 153
```

Three readings. First, the saving falls from 7.3 to 1.9 times when $d$ doubles from 64 to 128, because the blocks must hold $d$-wide rows and fewer fit. Second, at $d = 128$ both loop orders do about 120 operations per byte, below the A100's 153, so by this count the kernel is memory-limited, but only slightly: it could still reach about 120/153 = 78 percent of peak arithmetic. The count ignores two things that help real kernels, reads that hit the L2 cache (the FlashAttention-2 authors say L2 is not directly controllable by the programmer [FlashAttention2]) and overlap of loads with arithmetic. So a measured 50 to 73 percent of peak for FlashAttention-2 on an A100 [FlashAttention2] is consistent with this traffic model, not in conflict with it: memory movement is close to balanced with arithmetic, and other costs take the rest. Third, swapping the loops does not by itself reduce traffic: at $d = 64$ the swapped order moves more bytes than Algorithm 1 with its larger key block. What the swap buys is elsewhere.

**What FlashAttention-2 changed.** Its abstract and section 3 say the first FlashAttention reached only 25 to 40 percent of the theoretical maximum FLOP/s, and FlashAttention-2 reached 50 to 73 percent on an A100, by three changes [FlashAttention2].

1. *Fewer non-matmul operations.* Non-matmul FLOPs are a small share of the total but, as section 1 said, each costs 16 times a matmul FLOP on an A100. FlashAttention-2 keeps the output unscaled during the loop and divides by $\ell$ only once at the end, and stores one log-sum-exp $L = m + \log \ell$ for the backward pass instead of $m$ and $\ell$ [FlashAttention2].
2. *Parallelism over sequence length.* The first version used one thread block per head, so a kernel for a batch of 2 and 16 heads had 32 blocks for 108 SMs. With the query block as the outer loop, each query block is independent work that needs no communication with the others, so it gets its own thread block, and long sequences with small batches fill the chip [FlashAttention2]. This is the reason the loop order matters: not traffic, but independence.
3. *Work partitioning between warps.* Inside a thread block, the first version split $K$ and $V$ across 4 warps and made every warp write intermediate results to shared memory and add them up (the "split-K" scheme). FlashAttention-2 splits $Q$ across warps instead and avoids that exchange [FlashAttention2].

**FlashAttention-3** targets the H100. Its authors report that FlashAttention-2 reached only 35 percent utilization there, and that using the asynchrony of the tensor cores and the tensor memory accelerator (overlapping data movement with arithmetic through specialized warps, and interleaving the block-wise matmul and softmax) gives 1.5 to 2.0 times the speed, up to 740 TFLOP/s in 16-bit numbers (75 percent utilization), and close to 1.2 PFLOP/s with FP8 [FlashAttention3]. These are the authors' measurements.

![[diagram: 04-loop-order | Two loop orders for the same score grid. In the first, the outer loop runs over key blocks, so every pass rereads and rewrites the output blocks. In the second, each query block is one thread block's work: independent, with its output kept on chip, while keys and values stream past.]]

**What the model predicts for a prefill.** For the 8B model of lecture 1, 32 layers and 32 heads of $d = 128$ [Llama3], with the assumed 2 TB/s and 300 TFLOP/s, this code, run in the same session as the previous block, sums the traffic over layers and heads:

```python
L, H, d, P = 32, 32, 128, 8e9                      # Llama 3 8B: 32 layers, 32 query heads of 128 (lecture 1)
BW, F, M = 2e12, 300e12, 98_304
Bc, Br = -(-M // (4 * d)), min(-(-M // (4 * d)), d)
print(f"{'prompt':>7} {'standard':>9} {'Alg.1':>7} {'swapped':>8} | {'attn math':>9} {'weight math':>11}")
for N in (4096, 16384, 32768):
    ms = lambda elems: 1e3 * L * H * elems * 2 / BW
    std, a1, a2 = ms(4 * N * N + 4 * N * d), ms(hbm_fa1(N, d, Br, Bc)), ms(hbm_fa2(N, d, 128, Bc))
    attn = 1e3 * L * 4 * N * N * (H * d) / F
    wts = 1e3 * 2 * P * N / F
    print(f"{N:7d} {std:7.0f}ms {a1:5.0f}ms {a2:6.0f}ms | {attn:7.0f}ms {wts:9.0f}ms")
```

```
 prompt  standard   Alg.1  swapped | attn math weight math
   4096      71ms    37ms     35ms |      29ms       218ms
  16384    1108ms   564ms    554ms |     469ms       874ms
  32768    4415ms  2235ms   2208ms |    1876ms      1748ms
```

Read it as a model of the algorithm, not a measurement of any kernel. The $N^2$ terms overtake the weight arithmetic at long prompts, matching lecture 1. The tiled traffic is about half of the standard traffic at $d = 128$, and the same size as the attention arithmetic, so the two terms are close; whether a kernel is limited by one or by the other depends on how well loads overlap with arithmetic. If traffic and arithmetic are added one after the other, which is a pessimistic bound, a 4,096-token prefill takes $218 + 71 = 289$ ms with standard attention and $218 + 37 = 255$ ms with tiled attention, 12 percent less; at 16,384 tokens the saving is 27 percent and at 32,768 tokens 35 percent. If they overlap perfectly, the saving is smaller at short prompts and the same order at long ones. The paper's own measurement at head dimension 128 on an A100 (batch 16, 12 heads) reports less speedup than at 64 but "up to 3" with a causal mask [FlashAttention]. These model outputs are not benchmarks.

## 7. Causal masking lets whole tiles be skipped

A language model's attention is causal: token $i$ may look only at tokens up to $i$. In the score matrix, every entry above the diagonal is masked out. A tiled kernel can skip any tile that lies entirely above the diagonal, with no arithmetic and no memory traffic. Here is the toy with a causal mask. It skips whole tiles and masks inside tiles that straddle the diagonal. It assumes the query block size divides the key block size, so no row of a computed tile is masked in every column:

```python
import numpy as np

def naive_causal(Q, K, V):
    N, d = Q.shape
    S = Q @ K.T / np.sqrt(d)
    S[np.triu_indices(N, 1)] = -np.inf                 # mask everything above the diagonal
    P = np.exp(S - S.max(1, keepdims=True)); P /= P.sum(1, keepdims=True)
    return P @ V

def tiled_causal(Q, K, V, Br, Bc):
    N, d = Q.shape
    O, l, m = np.zeros((N, d)), np.zeros(N), np.full(N, -np.inf)
    done = skipped = 0
    for j in range(0, N, Bc):
        Kj, Vj = K[j:j+Bc], V[j:j+Bc]
        for i in range(0, N, Br):
            if j > i + Br - 1:                          # whole tile is above the diagonal
                skipped += 1; continue
            done += 1
            Qi, Oi, li, mi = Q[i:i+Br], O[i:i+Br], l[i:i+Br], m[i:i+Br]
            S = Qi @ Kj.T / np.sqrt(d)
            rows = np.arange(i, i + Qi.shape[0])[:, None]    # global query positions in this tile
            cols = np.arange(j, j + Kj.shape[0])[None, :]    # global key positions in this tile
            S = np.where(cols > rows, -np.inf, S)            # mask entries above the diagonal
            m_t = S.max(1)
            P = np.exp(S - m_t[:, None])
            l_t = P.sum(1)
            m_new = np.maximum(mi, m_t)
            a, b = np.exp(mi - m_new), np.exp(m_t - m_new)
            l_new = a * li + b * l_t
            O[i:i+Br] = ((a * li)[:, None] * Oi + b[:, None] * (P @ Vj)) / l_new[:, None]
            l[i:i+Br], m[i:i+Br] = l_new, m_new
    return O, done, skipped

rng = np.random.default_rng(0)
N, d = 512, 64
Q, K, V = (rng.normal(size=(N, d)) for _ in range(3))
ref = naive_causal(Q, K, V)
for Br, Bc in ((64, 64), (32, 128), (64, 128)):
    out, done, skipped = tiled_causal(Q, K, V, Br, Bc)
    print(Br, Bc, "computed", done, "skipped", skipped, "max abs diff", float(np.abs(out - ref).max()))
```

```
64 64 computed 36 skipped 28 max abs diff 7.771561172376096e-16
32 128 computed 40 skipped 24 max abs diff 6.661338147750939e-16
64 128 computed 20 skipped 12 max abs diff 6.661338147750939e-16
```

With $N = 512$ and 64 × 64 tiles, the grid has 64 tiles. The causal version computes 36 and skips 28, and its output matches a reference with an explicit mask to $7.8 \times 10^{-16}$. The other two shapes give 40 computed and 24 skipped, and 20 computed and 12 skipped, with errors near $7 \times 10^{-16}$. In general, about half the tiles are skipped when $N$ is large, so causal prefill does about half the attention work of the unmasked count. A naive implementation that builds the full matrix and then masks it computes all of it. This is my derivation and my toy result; the paper reports "up to 3" at head dimension 128 with a causal mask, where half the blocks are masked out [FlashAttention].

## 8. Attention in serving: prefill and decode

The FlashAttention paper measures training. For serving, the two phases of lecture 1 differ, and the difference is a number. For $T$ query tokens attending to $S$ cached keys, one attention head reads the queries and the cached keys and values and does $4BSTD$ operations over $4BSD + 4BTD$ bytes, an arithmetic intensity of $ST/(S+T)$ [ScalingBook]. In prefill, $S = T$, so it is $T/2$, which is large: attention in prefill is compute-bound for any reasonable length, and tiling keeps it there by avoiding the $N \times N$ traffic. In decode, $T = 1$, so it is about 1 whatever the context length: decode attention is memory-bound and no kernel can change that, because every cached key and value is read once and used once. GQA (lecture 2) raises it by the group size, since each key and value is used by every query head in its group.

So tiling's saving, the matrix that need not exist, is a prefill saving. But decode kernels still use tiling and the online softmax, for a different reason: parallelism.

### Decode with one query row

In decode, a query block has one row. A kernel that gives one thread block to each head, and one such block per request, launches only (batch) × (heads) thread blocks, and each walks the whole cache of one head one tile at a time. At batch 1 with 8 key-value heads that is 8 blocks for the 108 SMs of an A100. The Flash-Decoding authors state it plainly: during inference the query length is typically 1, so if the batch is smaller than the number of SMs the operation uses only a small part of the GPU, and with a batch of 1 the original FlashAttention uses less than 1 percent of it [FlashDecoding]. Long contexts make it worse, since they force small batches to fit in memory. Their fix, **Flash-Decoding**, adds a new parallel dimension: the length of the keys and values. Split the cache into chunks; compute attention of the query with each chunk in parallel, writing one extra number per row and split, the log-sum-exp; then a second small kernel reduces over the splits, using the log-sum-exp to scale each split's contribution [FlashDecoding]. This is exactly the merge rule of section 4, applied across splits instead of across tiles: because the merge is associative, any split and any order give the same answer. The authors report up to 8 times faster decoding for very long sequences on a CodeLlama-34B benchmark, with attention itself up to 50 times faster than FlashAttention at batch 1 [FlashDecoding]; those are their numbers.

```python
import numpy as np
rng = np.random.default_rng(0)
N, d, heads, kv_heads = 100_000, 128, 32, 8
q = rng.normal(size=d); K = rng.normal(size=(N, d)); V = rng.normal(size=(N, d))

def partial(q, Kc, Vc):                           # what one thread block computes for its chunk: (max, sum of exps, unnormalized output)
    s = Kc @ q / np.sqrt(d); m = s.max(); p = np.exp(s - m)
    return m, p.sum(), p @ Vc

def merge(a, b):                                  # the same rule as the online softmax: associative, so any tree works
    (m1, l1, o1), (m2, l2, o2) = a, b
    m = max(m1, m2); w1, w2 = np.exp(m1 - m), np.exp(m2 - m)
    return m, w1 * l1 + w2 * l2, w1 * o1 + w2 * o2

s = K @ q / np.sqrt(d); w = np.exp(s - s.max()); ref = (w / w.sum()) @ V
for splits in (1, 8, 64):
    parts = [partial(q, K[i:i + N // splits], V[i:i + N // splits]) for i in range(0, N, N // splits)]
    acc = parts[0]
    for p in parts[1:]: acc = merge(acc, p)                       # left to right
    while len(parts) > 1: parts = [merge(parts[i], parts[i + 1]) if i + 1 < len(parts) else parts[i] for i in range(0, len(parts), 2)]   # as a tree
    print(f"{splits:3d} splits: max |difference| from the reference {np.abs(acc[2] / acc[1] - ref).max():.1e} (sequential), {np.abs(parts[0][2] / parts[0][1] - ref).max():.1e} (tree)")

SMS = 108                                          # A100 streaming multiprocessors
for splits in (1, 4, 16):
    blocks = 1 * kv_heads * splits                 # batch 1, one thread block per key-value head and split (my model of a GQA kernel)
    print(f"batch 1, {kv_heads} KV heads, {splits:2d} splits: {blocks:3d} thread blocks for {SMS} SMs ({min(blocks, SMS) / SMS:.0%} of SMs busy)")
```

```
  1 splits: max |difference| from the reference 2.0e-16 (sequential), 2.0e-16 (tree)
  8 splits: max |difference| from the reference 1.2e-16 (sequential), 1.1e-16 (tree)
 64 splits: max |difference| from the reference 1.2e-16 (sequential), 1.2e-16 (tree)
batch 1, 8 KV heads,  1 splits:   8 thread blocks for 108 SMs (7% of SMs busy)
batch 1, 8 KV heads,  4 splits:  32 thread blocks for 108 SMs (30% of SMs busy)
batch 1, 8 KV heads, 16 splits: 128 thread blocks for 108 SMs (100% of SMs busy)
```

![[diagram: 04-split-kv | Decode at batch 1: one query row, a cache of 100,000 keys. With no split, 8 thread blocks keep 7 percent of an A100's 108 multiprocessors busy. With 16 splits, 128 blocks fill the chip, and a small reduction merges the partial results with the same rule as the online softmax.]]

The merge is exact in 64-bit arithmetic to $10^{-16}$ for any split count and either merge order. The occupancy count is my model of a kernel that assigns one thread block to each key-value head and split; real kernels choose the number of splits from the batch, the head count and the context length. The point is the structure: split the cache, compute partial $(m, \ell, o)$ per split, merge with the associative rule.

### Paged caches, grouped heads, and engines

The cache in a serving engine is not one contiguous array. The PagedAttention kernel reads it through the block table, fuses the block read with the attention arithmetic, and gives each block to one warp so that memory reads are coalesced (neighboring threads read neighboring addresses, so the hardware serves them together); it found that blocks that are too small leave the GPU underused [PagedAttention]. A kernel for a GQA model can load a cache block once and use it for every query head in the group, which cuts reads from HBM by the group size; this is my derivation, consistent with lecture 2. FlashInfer is a library built for this setting: it stores the cache in a block-sparse format, offers customizable templates, and uses load-balanced scheduling that stays compatible with CUDA graphs (lecture 1); its authors report 29 to 69 percent lower inter-token latency than compiler backends in a serving benchmark, and it is integrated in vLLM and SGLang [FlashInfer].

An engine therefore ships several attention backends. The vLLM documentation lists FlashAttention, FlashInfer, TRTLLM-GEN, FlashMLA and Triton among the kernels it uses [vLLM]. When no backend is named, vLLM tries them in a priority order that depends on the GPU generation and takes the first one compatible with the configuration; when you name one with `--attention-backend` that is not valid for the model, it raises an error instead of falling back [vLLMBackends]. The support table lists, per backend, the data types, the cache data types, the block sizes and the head sizes it handles, and the GPU generations (the FlashAttention backend uses version 4 on Blackwell, 3 on Hopper and 2 otherwise by default) [vLLMBackends]. Those limits decide whether a model gets the fast path at all: a head size or cache dtype the preferred kernel does not support sends you to another backend. An engine that ships this many backends has not found one best kernel; the best choice varies with hardware, head layout and mode, and the sources I opened do not rank them.

## 9. Exact in what sense: rounding, tiles and kernel switches

"Exact" means the same as the standard algorithm in real-number arithmetic. In floating point, the order of additions differs between kernels, and the rescaling factors add their own rounding. Our toy matched to about $10^{-16}$ in 64-bit arithmetic. The next experiment is mine, in PyTorch on a CPU, with the tiled algorithm written in 32-bit and 16-bit numbers; it compares each run with a 64-bit reference and compares two tile shapes with each other:

```python
import torch
torch.manual_seed(0)
N, d = 1024, 64
q, k, v = (torch.randn(N, d) for _ in range(3))
def tiled(q, k, v, Br, Bc, dtype):
    q, k, v = q.to(dtype), k.to(dtype), v.to(dtype)
    O = torch.zeros(N, d, dtype=torch.float32)
    for i in range(0, N, Br):
        Qi = q[i:i+Br]; Oi = torch.zeros(len(Qi), d); li = torch.zeros(len(Qi)); mi = torch.full((len(Qi),), -float("inf"))
        for j in range(0, N, Bc):
            S = (Qi @ k[j:j+Bc].T).float() / d ** 0.5
            mt = S.max(1).values; P = torch.exp(S - mt[:, None])
            mn = torch.maximum(mi, mt); a, b = torch.exp(mi - mn), torch.exp(mt - mn)
            Oi = a[:, None] * Oi + b[:, None] * (P.to(dtype) @ v[j:j+Bc]).float(); li = a * li + b * P.sum(1); mi = mn
        O[i:i+Br] = Oi / li[:, None]
    return O
ref = torch.softmax(q.double() @ k.double().T / d ** 0.5, -1) @ v.double()
for dtype in (torch.float32, torch.bfloat16, torch.float16):
    a, b = tiled(q, k, v, 64, 64, dtype), tiled(q, k, v, 128, 32, dtype)
    print(f"{str(dtype):15} error against float64 reference {float((a.double() - ref).abs().max()):.1e}; tile 64x64 against 128x32: {float((a - b).abs().max()):.1e}")
x = torch.randn(100_000)
print("sum of 100,000 float32 numbers, two orders:", float(x.sum()), float(x.flip(0).sum()), "difference", float(x.sum() - x.flip(0).sum()))
```

```
torch.float32   error against float64 reference 7.3e-07; tile 64x64 against 128x32: 2.1e-07
torch.bfloat16  error against float64 reference 2.6e-03; tile 64x64 against 128x32: 1.3e-03
torch.float16   error against float64 reference 3.8e-04; tile 64x64 against 128x32: 1.2e-04
sum of 100,000 float32 numbers, two orders: -405.800537109375 -405.80059814453125 difference 6.103515625e-05
```

Two lessons. The same algorithm with a different tile shape gives a different answer in 16-bit numbers (1.3e-3 in bfloat16), as large as a good fraction of the error against the exact value, because floating-point addition is not associative: adding the same 100,000 numbers in the opposite order changes the sum in the fifth significant digit. So a model trained with one kernel and served with another, or served with the same kernel under a different batch shape or split count, will not produce bit-identical logits. Lecture 1's check with GPT-2 shows what that does to greedy text in a small model: one flipped token in 60 steps in bfloat16, none in 32-bit. I know of no source that measures how often a kernel change flips a generated token in a production engine, so I cannot say how often it matters.

**A test for switching kernels.** Do not ask for identical text. Run fixed prompts through both backends and compare the logits within a tolerance that you set from the error of the lower-precision kernel against a 32-bit reference (here about $10^{-3}$ in bfloat16 for attention output), and compare a quality metric on your own tasks. Pin the backend explicitly in the configuration so that an upgrade cannot change it silently.

## 10. Writing one yourself

The CS336 course schedule places kernels and Triton in lecture 6, and its second assignment includes implementing FlashAttention-2 in Triton [CS336]. If you want to go from understanding to building, that is a bounded exercise. Start from the toy of section 5, swap the loops so query blocks are outside as FlashAttention-2 does, then move them into a Triton kernel with explicit tile loads. Once you have it, add the split-KV decode of section 8 as a second kernel and check both against the 64-bit reference of this lecture.

## Worked example

**Part A: merging two blocks by hand.** One row of scores is $2.0, 1.0, 0.1, 3.0$ with values $1, 2, 3, 4$. **Part B: the size of the matrix.** One head with $N = 4096$ in 16-bit numbers. **Part C: memory traffic.** $N = 4096$, $d = 64$ for one head, counting elements moved to and from HBM with Algorithm 1 and an A100's 192 KB of SRAM, $M = 98{,}304$ sixteen-bit elements. Every number comes from this code:

```python
import numpy as np
s, v = np.array([2.0, 1.0, 0.1, 3.0]), np.array([1.0, 2.0, 3.0, 4.0])
e = np.exp(s); w = e / e.sum()
print("A1 exponentials", e.round(3), "sum", round(e.sum(), 3), "weights", w.round(4), "output", round(w @ v, 4))
def part(s, v): m = s.max(); p = np.exp(s - m); return m, p.sum(), p @ v
(m1, l1, o1), (m2, l2, o2) = part(s[:2], v[:2]), part(s[2:], v[2:])
print("A2 block 1: m", m1, "l", round(l1, 4), "o", round(o1, 4), "| A3 block 2: m", m2, "l", round(l2, 4), "o", round(o2, 4))
m = max(m1, m2); r = np.exp(m1 - m); l = r * l1 + np.exp(m2 - m) * l2; o = r * o1 + np.exp(m2 - m) * o2
print("A4 rescale", round(r, 4), "l", round(l, 4), "o", round(o, 4), "| A5 o / l =", round(o / l, 4))
N = 4096
print("B  S entries", N * N, "bytes", N * N * 2 / 1e6, "MB; 32 heads", round(32 * N * N * 2 / 1e9, 2), "GB; at N=32768 one head", round(32768**2 * 2 / 1e9, 2), "GB, 32 heads", round(32 * 32768**2 * 2 / 1e9, 1), "GB")
d, M = 64, 98_304
Bc, Br = -(-M // (4 * d)), min(-(-M // (4 * d)), d); Tc = -(-N // Bc)
std = 4 * N * N + 4 * N * d; tiled = 2 * N * d + Tc * (3 * N * d + 4 * N)
print("C  standard", std, "elements =", round(std * 2 / 1e6, 1), "MB; Bc", Bc, "Br", Br, "passes", Tc, "tiled", tiled, "=", round(tiled * 2 / 1e6, 1), "MB; ratio", round(std / tiled, 2),
      "; floors at 2 TB/s:", round(std * 2 / 2e12 * 1e6), "us and", round(tiled * 2 / 2e12 * 1e6, 1), "us")
```

```
A1 exponentials [ 7.389  2.718  1.105 20.086] sum 31.298 weights [0.2361 0.0869 0.0353 0.6418] output 3.0827
A2 block 1: m 2.0 l 1.3679 o 1.7358 | A3 block 2: m 3.0 l 1.055 o 4.1651
A4 rescale 0.3679 l 1.5582 o 4.8036 | A5 o / l = 3.0827
B  S entries 16777216 bytes 33.554432 MB; 32 heads 1.07 GB; at N=32768 one head 2.15 GB, 32 heads 68.7 GB
C  standard 68157440 elements = 136.3 MB; Bc 384 Br 64 passes 11 tiled 9355264 = 18.7 MB; ratio 7.29 ; floors at 2 TB/s: 68 us and 9.4 us
```

1. **Direct softmax.** The exponentials are $7.389, 2.718, 1.105, 20.086$, which sum to $31.298$. The weights are $0.2361, 0.0869, 0.0353, 0.6418$. The output is $0.2361 \times 1 + 0.0869 \times 2 + 0.0353 \times 3 + 0.6418 \times 4 = 3.0827$.
2. **Block 1** has scores $2.0, 1.0$. Maximum $m_1 = 2.0$. Sum $\ell_1 = e^0 + e^{-1} = 1.3679$. Weighted values $o_1 = 1 \times 1 + 0.3679 \times 2 = 1.7358$.
3. **Block 2** has scores $0.1, 3.0$. Maximum $m_2 = 3.0$. Sum $\ell_2 = e^{-2.9} + e^0 = 1.0550$. Weighted values $o_2 = 0.0550 \times 3 + 1 \times 4 = 4.1651$.
4. **Merge.** The new maximum is $3.0$. Block 1 is rescaled by $e^{2.0 - 3.0} = 0.3679$. So $\ell = 0.3679 \times 1.3679 + 1.0550 = 1.5582$ and $o = 0.3679 \times 1.7358 + 4.1651 = 4.8036$.
5. **Output.** $o / \ell = 4.8036 / 1.5582 = 3.0827$. It matches step 1.
6. **Part B.** The score matrix of one head at 4,096 tokens has $4096^2 = 16.8$ million entries, 33.6 MB. With 32 heads that is 1.07 GB per layer, per sequence. At 32,768 tokens it is 2.15 GB per head and 68.7 GB for 32 heads.
7. **Part C, standard.** Steps read $Q$ and $K$ and write $S$; read $S$ and write $P$; read $P$ and $V$ and write $O$. Total: $4N^2 + 4Nd = 68{,}157{,}440$ elements, 136.3 MB in 16-bit numbers.
8. **Part C, tile size.** The paper's Algorithm 1 sets the key block to $\lceil M / 4d \rceil = 384$ columns and the query block to $\min(384, d) = 64$ rows. That makes 11 passes over the keys.
9. **Part C, tiled.** Each pass reads and writes the query-side blocks, $3Nd + 4N$ elements, and the kernel reads $K$ and $V$ once. Total: 9,355,264 elements, 18.7 MB.
10. **Part C, ratio.** $68{,}157{,}440 / 9{,}355{,}264 = 7.3$ times fewer. The time floor at 2 TB/s is 68 microseconds for standard and 9.4 microseconds for tiled, per head, per layer.

The 7.3 is a calculation on the paper's algorithm with ideal tile sizes and $d = 64$. Real kernels differ, and section 6 shows how much this depends on $d$ and on the loop order.

## Limits and open questions

**What is established.** The tiled algorithm is exact: the paper proves that Algorithm 1 returns $\text{softmax}(QK^\top)V$ with $O(N^2 d)$ arithmetic and linear extra memory, proves the traffic bound and a lower bound over a range of on-chip sizes, and reports training curves identical to the baselines, which exactness predicts [FlashAttention]. Online softmax and the memory-free attention of Rabe and Staats are older, independent results [OnlineSoftmax][RabeStaats].

**What the paper does not establish: serving.** The paper is about training. Its benchmarks are BERT, GPT-2 and long-range classification, with forward and backward passes together [FlashAttention]. It does not measure autoregressive serving. Claims that tiling speeds up serving are an extrapolation, reasonable for prefill, and wrong for decode in the way section 8 explains: decode has no large matrix to avoid. The decode result comes from a different source, Flash-Decoding, whose 8 times is the authors' benchmark on one model [FlashDecoding]. I know of no source among those I opened that measures serving throughput with and without tiled attention in an engine. Treat serving gains as something to measure.

**My traffic model has the right shape and the wrong constants.** It counts every element as one unit and leaves out the 32-bit statistics, the L2 cache, overlap of loads with arithmetic, and the non-matmul operations that FlashAttention-2 shows cost 16 times as much per operation as matmul on an A100. Use it to see which term dominates, not to predict milliseconds. I also recomputed a conclusion of the first version of this lecture: at $d = 128$ the Algorithm 1 count gives about 1.9 times less traffic than standard attention and about 120 operations per byte against an A100 balance point of 153, which it called memory-bound. That is arithmetically right and nearly balanced; it caps the kernel at about 78 percent of peak, which does not conflict with the 50 to 73 percent FlashAttention-2 reports. Whether the swapped loop order is better is not a traffic question, as section 6 shows.

**The figures are for an A100.** The memory sizes (192 KB per multiprocessor, 108 multiprocessors) and the balance point are for that GPU. Newer GPUs have different on-chip sizes and balances, and FlashAttention-3 exists because FlashAttention-2 reached only 35 percent of an H100's peak [FlashAttention3]. I did not open on-chip size data for other chips.

**The kernel is a moving target.** The paper lists its own limits: each new attention variant needs a new kernel written at a low level, and implementations may not carry over to other GPU architectures [FlashAttention]. The backend priority lists and the supported head sizes in vLLM change between versions; the facts here are those of vLLM 0.34.0 [vLLMBackends].

**Quadratic arithmetic stays.** Tiling removes the quadratic memory and the quadratic traffic through HBM. It does not remove the quadratic arithmetic: runtime still grows quadratically with sequence length [FlashAttention], which is why attention arithmetic in the section 6 table grows from 29 ms to 1,876 ms when the prompt grows eightfold ($8^2 = 64$ times). Long prompts stay expensive, which is why engines chunk prefill (lecture 3) and why some research changes the attention pattern; the paper's block-sparse extension does that and is approximate, with its own quality trade-offs [FlashAttention].

**Reading a kernel benchmark.** Ask six questions. Forward only, or forward and backward? What sequence length, head dimension, batch size and number precision? Was masking causal (skipping half the tiles is a different baseline)? Which GPU, at what clock and bandwidth? What was the baseline, a tuned library or a plain implementation? Is the result reported as time or as a fraction of peak? FlashAttention-2 reports fractions of the theoretical maximum, 25 to 40 percent and 50 to 73 percent [FlashAttention2], which lets you compare across hardware.

**What serving keeps from the paper.** A server never runs a backward pass, so it keeps only the forward kernel and does not need the training-memory saving; it keeps the traffic saving in prefill. The paper also hopes for IO-aware implementations of other layers and of multiple-GPU transfers [FlashAttention]; lecture 5 takes one such step, since quantization shrinks the bytes of the weights themselves.

**Open.** How much of a serving gain comes from the kernel when engines change kernels, scheduling and memory management together; which decode kernel suits which cache layout, since block size affects both fragmentation and GPU use [PagedAttention]; how often a kernel change flips a generated token; whether approximate or lower-precision attention is acceptable, which depends on the application.

## In practice

**Know which backend runs.** Set `--attention-backend` explicitly in production configurations and record it with the engine version, because the default is "the first compatible backend" in a priority order that changes between releases, and an unsupported explicit choice fails loudly [vLLMBackends]. Check the support table for your model's head size, cache dtype and block size before you choose a cache dtype or a quantization: a combination the fast kernel does not support silently costs speed, or fails.

**Profile before you act.** Kernel work only pays where attention is a large share of the time. For short prompts and chat it is not; for long-prompt workloads (document question answering, retrieval-augmented prompts with many chunks, code with large context) the quadratic term of section 6 becomes a large share of prefill. Measure the share of prefill time spent in attention on your workload before changing anything, with the engine's profiler or PyTorch's.

**When you switch kernels, test numerics, not text.** Keep a set of fixed prompts, run both backends, and compare logits within a tolerance, plus a quality metric on your tasks, as in section 9. Expect last-digit differences, and do not use bit-exact text as the pass criterion.

**Long-context decode.** If batch-1 decode at long context is slow and the GPU shows low utilization, check that the engine's decode kernel splits the cache (Flash-Decoding style) and that a configuration option has not disabled it; a number of thread blocks far below the number of multiprocessors is the symptom. Count: batch × key-value heads × splits against the SM count of your GPU.

**A real example.** A team serves a 32-head model with 8 key-value heads at batch 1 with a 100,000-token document. With one block per key-value head the kernel keeps 8 of 108 multiprocessors busy (7 percent). With 16 splits it keeps all of them, and the reduction costs a small second kernel. The attention time at long context becomes nearly flat, which is the behavior Flash-Decoding's authors report.

**Code-review points.** A custom attention implemented as three separate operations that materializes the score matrix. A benchmark of a kernel that reports FLOPs but not time or fraction of peak. A configuration that pins an old backend or an unsupported cache dtype. An approximate attention proposal justified only by FLOP counts. A test that compares generated text instead of logits within a tolerance.

**Common mistake.** Saying that FlashAttention does not matter for decode because "there is no big matrix". True of the matrix; the decode kernels of every major engine use the same tiled, online softmax so that long caches can be split across the whole GPU.

## Explain it back

<details><summary>Prompt: Explain why standard attention is memory-bound and how tiling with an online softmax fixes it without approximating.</summary>

A good explanation covers:

- Standard attention writes and reads two $N \times N$ matrices through HBM; the softmax does few operations per byte, so the time is traffic, not arithmetic.
- Tiles hold part of a row, so each tile keeps a running maximum, a running sum and an unnormalized output, and rescales earlier work by $e^{m_{\text{old}} - m_{\text{new}}}$ when the maximum grows.
- Why the merge is exact and associative: it re-expresses sums relative to a new maximum; tiles can be visited in any order or in a tree.
- The numbers: 33.6 MB per head at 4,096 tokens, 7.3 times less traffic in the example, 4.4 GB against 40.3 GB in the paper's measurement, with more FLOPs and less time.

</details>

<details><summary>Prompt: Explain how a GPU kernel is organized, and why the number of thread blocks matters for attention.</summary>

A good explanation covers:

- Streaming multiprocessors with registers and shared memory; thread blocks run on one SM and cannot rely on each other; warps of 32 threads execute together.
- A tile is a thread block's working set and must fit on chip; the head dimension limits the tile.
- Tensor cores make matmul up to 16 times cheaper per operation than other arithmetic on an A100, so non-matmul work matters.
- With fewer thread blocks than SMs the chip idles: batch times heads at long sequence is small, which is why FlashAttention-2 parallelizes over sequence length and Flash-Decoding over the cache length.

</details>

<details><summary>Prompt: Explain what FlashAttention-2 changed and what the loop order does and does not do.</summary>

A good explanation covers:

- Three changes: fewer non-matmul operations (unscaled output, one log-sum-exp), parallelism over sequence length, and splitting queries instead of keys across warps.
- Swapping the loops keeps the output on chip but streams keys and values once per query block; traffic is not simply lower (the count shows it can be higher at $d = 64$).
- The real benefit is independent query blocks as thread blocks, and less shared-memory traffic between warps.
- The measured 25 to 40 percent to 50 to 73 percent of peak on an A100, and FlashAttention-3's work on the H100.

</details>

<details><summary>Prompt: Explain why decode attention needs a split-KV kernel and how the splits are combined.</summary>

A good explanation covers:

- Decode has one query row; the intensity of attention is about 1, so it is memory-bound whatever the kernel does, but the grid is batch × heads thread blocks, which at batch 1 can be 8 of 108 SMs.
- Split the cache into chunks, each thread block computes a partial maximum, sum and output, and a small reduction merges them with the same associative rule.
- The exactness check (differences of order $10^{-16}$ in 64-bit for any split count and order).
- How GQA, paged caches and engine backends fit in.

</details>

## Interview questions

<details><summary>Question: What does FlashAttention do, and how is it different from PagedAttention?</summary>

**Model answer.** FlashAttention is a way of computing attention, an exact fused kernel that tiles the computation so the $N \times N$ score matrix is never written to HBM; it keeps a running maximum and sum per row (online softmax) and writes only the output. It cuts memory traffic from $\Theta(Nd + N^2)$ to $\Theta(N^2 d^2/M)$ and extra memory to linear. PagedAttention is a way of storing the KV cache: fixed-size blocks mapped by a block table, so memory is not wasted. One changes how attention is computed, the other changes where keys and values live, and a serving kernel typically does both: it reads paged blocks and uses an online softmax. FlashAttention does not shrink the cache, and PagedAttention does not change the arithmetic.

**Weak answer.** "FlashAttention is an approximation that makes attention faster" or "both are memory optimizations for the same thing." The first is wrong (it is exact); the second blurs compute-side traffic with cache storage.

**Follow-up: Does FlashAttention shrink the KV cache?** No. The cache still holds every key and value, and decode still reads all of it.

</details>

<details><summary>Question: Derive the online-softmax merge of two blocks.</summary>

**Model answer.** For each block keep $m_b = \max s$, $\ell_b = \sum e^{s - m_b}$ and $o_b = \sum e^{s - m_b} v$. For two blocks let $m = \max(m_1, m_2)$. Because $e^{s - m_b} e^{m_b - m} = e^{s - m}$, rescaling each block's sums by $e^{m_b - m}$ gives $\ell = e^{m_1 - m}\ell_1 + e^{m_2 - m}\ell_2$ and $o = e^{m_1 - m}o_1 + e^{m_2 - m}o_2$, which are what one pass over the whole row would give, and the output is $o/\ell$. The operation is associative, so tiles combine in any order or in a tree. Example from the lecture: scores 2, 1, 0.1, 3 with values 1 to 4 give 3.0827 directly and 4.8036/1.5582 = 3.0827 by merging two blocks with rescale factor 0.3679.

**Weak answer.** "Subtract the max for stability." That is part of it, but it does not say how partial results from different maxima combine.

**Follow-up: Why does the maximum matter at all?** It keeps $e^{s - m}$ at most 1, avoiding overflow, and it is the reference point that makes the merge a single rescale.

</details>

<details><summary>Question: Why is standard attention memory-bound even though it contains matrix multiplications? Is FlashAttention approximate?</summary>

**Model answer.** The matrix multiplications are fine; the problem is the middle step. The softmax touches all $N^2$ scores with a few operations each, and the score and weight matrices make round trips through HBM, so the time goes to bytes, not arithmetic. In the paper's measurement, FlashAttention does 13 percent more FLOPs than standard attention and runs 5.7 times faster, because it moves 4.4 GB instead of 40.3 GB. It is not approximate: the merge is exact algebra, and the outputs agree to rounding error (about $10^{-16}$ in 64-bit in the toy; 7e-7 between PyTorch's math and tiled backends on a CPU). The approximate variant in the paper is a separate block-sparse extension.

**Weak answer.** "Because softmax is slow." The cost is the bytes moved, and a faster softmax kernel alone would not remove the matrix.

**Follow-up: Why do many FLOP-reducing approximate attentions give no wall-clock speedup?** Because they ignore memory access; runtime tracks bytes moved, as Figure 2 of the paper shows.

</details>

<details><summary>Question: How does HBM traffic scale with N, d and on-chip memory M?</summary>

**Model answer.** Standard attention moves $\Theta(Nd + N^2)$ elements. Tiled attention moves $\Theta(N^2 d^2 / M)$: the number of passes over the data is about $Nd/M$ per block row, each moving $O(Nd)$. The saving factor is about $M/d^2$, independent of $N$. The paper proves a lower bound, so no exact algorithm does asymptotically better over a range of $M$. In practice the head dimension matters a lot because the tile must hold $d$-wide rows: with $M$ = 98,304 elements the saving is 7.3 times at $d = 64$ and 1.9 times at $d = 128$ at $N = 4096$.

**Weak answer.** "Linear in N." The extra memory is linear; the traffic through HBM is still quadratic in N, only with a much smaller constant.

**Follow-up: Does tiling remove the quadratic cost?** Only memory and traffic. The arithmetic stays quadratic: attention math grew 64-fold when the prompt grew eightfold in the model.

</details>

<details><summary>Question: What did FlashAttention-2 change, and why is it about twice as fast?</summary>

**Model answer.** The first version reached 25 to 40 percent of peak; FlashAttention-2 reaches 50 to 73 percent on an A100, by three changes. It reduces non-matmul operations (output kept unscaled until the end, one log-sum-exp stored), which matters because non-matmul FLOPs cost about 16 times a matmul FLOP on an A100. It parallelizes over the sequence length with query blocks as the outer loop, so each query block is an independent thread block and long sequences with small batches fill the GPU. And inside a block it splits the query across warps instead of the keys, avoiding the shared-memory exchange of the "split-K" scheme. The loop swap does not by itself reduce HBM traffic: my count shows it streams keys and values once per query block and can move more bytes. The benefit is independence and less on-chip traffic.

**Weak answer.** "It swaps the loops so there is less memory traffic." The count shows that is not the reason.

**Follow-up: What does FlashAttention-3 add?** It targets the H100: asynchrony of tensor cores and the tensor memory accelerator through warp specialization, interleaved matmul and softmax, and FP8. The authors report up to 740 TFLOP/s in 16-bit (75 percent utilization) against 35 percent for FlashAttention-2.

</details>

<details><summary>Question: Batch 1, 128K context, decode: one query row per head. How do you keep a whole GPU busy?</summary>

**Model answer.** A kernel with one thread block per head and request launches batch × heads blocks, which at batch 1 is a handful for 108 SMs on an A100, so most of the chip idles. Split the cache along its length: each thread block computes attention of the query over one chunk of keys and values and writes its partial maximum, sum of exponentials and unnormalized output; a second small kernel merges the partials with the associative online-softmax rule. This is Flash-Decoding. With 8 key-value heads and 16 splits there are 128 thread blocks, enough for the whole chip. The work is still memory-bound, since decode attention reads every cached byte once, so the goal is to use the full memory system, and GQA helps because one loaded block serves all queries of its group.

**Weak answer.** "Tiling does not apply to decode because there is no big matrix." The matrix is absent but the tiled kernel with partial merges is how decode kernels are built.

**Follow-up: Does the split change the answer?** Only by rounding: the lecture's 100,000-key example differs from the reference by about $10^{-16}$ in 64-bit for 1, 8 or 64 splits and either merge order.

</details>

<details><summary>Question: An engine ships several attention backends. How do you choose, and how do you check a switch?</summary>

**Model answer.** I would not choose by name; I would read what the engine selects and pin it. In vLLM the default is the first compatible backend in a priority order that depends on the GPU generation, and an explicit `--attention-backend` that is invalid for the model raises an error. The support table lists data types, cache data types, block sizes and head sizes per backend, so a model whose head size or cache dtype the preferred kernel does not support lands on another. To check a switch, compare logits on fixed prompts within a tolerance taken from the error of the lower-precision kernel against a 32-bit reference, and a quality metric on my tasks; not identical text, because different tiles, split counts and batch shapes change floating-point sums (a different tile shape changed bfloat16 results by 1.3e-3 in my test). Then benchmark at my prompt and output lengths, since the sources do not rank backends.

**Weak answer.** "Use the newest one" or "compare the generated text." Defaults change, and identical text is the wrong criterion.

**Follow-up: When does any of this matter at work?** Long-prompt workloads, where attention is a large share of prefill; profile the share first.

</details>

## Check yourself

<details><summary>Why is standard attention memory-bound even though it contains big matrix multiplications?</summary>The softmax step touches every one of the $N^2$ scores with only a few operations each, so its arithmetic per byte moved is low. The matrices $S$ and $P$ also make round trips through HBM. The time goes to those trips, not to the multiplications.</details>

<details><summary>Two blocks of one row have maximum scores 2 and 5. By what factor must the first block's partial sum and output be scaled when merging?</summary>The factor is $e^{2 - 5} = e^{-3} = 0.0498$. The new maximum is 5, and the first block's exponentials were computed relative to 2, so they are re-expressed relative to 5. The second block needs no scaling.</details>

<details><summary>Does FlashAttention approximate attention? Does it shrink the KV cache?</summary>No to both. It computes the same result as standard attention, apart from floating-point rounding, because the partial results are merged by exact algebra. It changes how attention is computed from keys and values, not what is stored, so the cache still holds every key and value and decode still reads all of it.</details>

<details><summary>A decode kernel launches one thread block per key-value head at batch 1, with 8 key-value heads, on a GPU with 108 multiprocessors. How many splits of the cache fill the GPU?</summary>$8 \times s \ge 108$ gives $s \ge 13.5$, so 14 splits or more; 16 splits give 128 blocks. Each split computes a partial maximum, sum and output, and a small kernel merges them with the online-softmax rule.</details>

<details><summary>In decode, what is the arithmetic intensity of attention, and what does GQA do to it?</summary>About 1 operation per byte, since $ST/(S+T) \approx 1$ when $T = 1$, whatever the context length, so decode attention is memory-bound. GQA multiplies it by the group size, because each loaded key and value serves all the query heads of its group.</details>

## References
