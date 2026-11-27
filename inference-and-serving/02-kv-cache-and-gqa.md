---
format: 2
course: inference-and-serving
order: 2
slug: kv-cache-and-gqa
title: KV cache and GQA
promise: Size the KV cache of any model from its configuration, bill the whole GPU memory for it, and explain how grouped-query attention, latent attention, quantization, paging and prefix sharing shrink or reuse that memory.
visibility: public
video: false
minutes: 55
objectives:
  - Compute the KV cache size per token and per request from a model's layer count, key/value head count, head dimension and precision, reading the inputs from its config.json.
  - Write the memory bill of a GPU deployment (weights, overhead, cache pool) and turn the pool into tokens, blocks and concurrent requests.
  - Compare multi-head, grouped-query, multi-query and latent attention, sliding windows, cross-layer sharing and cache quantization by bytes per token and by what is known about quality.
  - Explain how a block table avoids fragmentation, how copy-on-write and hashed prefix blocks let requests share, and why routing decides whether a prefix cache works across replicas.
  - Decide between loading a cached prefix and recomputing it, and say what happens when the pool fills.
prerequisites: [prefill-and-decode]
sources:
  - { id: PagedAttention, title: "Efficient Memory Management for Large Language Model Serving with PagedAttention", url: "https://arxiv.org/abs/2309.06180", used_for: "sections 1 to 4 (cache size example, fragmentation, block table, copy-on-write, preemption), 6.1 (baselines), 7.1 to 7.3 (kernel overhead, block size, recompute versus swap), Table 1" }
  - { id: GQA, title: "GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints", url: "https://arxiv.org/abs/2305.13245", used_for: "sections 2 and 3 (method, Table 1, Figures 3 and 6), the remark on sharding, Limitations, Appendix A (training stability)" }
  - { id: FlashAttention, title: "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness", url: "https://arxiv.org/abs/2205.14135", used_for: "section 2.2 (standard attention materializes the N by N score matrix)" }
  - { id: GPT3, title: "Language Models are Few-Shot Learners", url: "https://arxiv.org/abs/2005.14165", used_for: "Table 2.1 (GPT-3 175B: 96 layers, model dimension 12,288, 96 heads, head dimension 128; context window 2,048)" }
  - { id: Llama3, title: "The Llama 3 Herd of Models", url: "https://arxiv.org/abs/2407.21783", used_for: "Table 3 (layers, model dimension, attention heads and 8 key/value heads for the 8B, 70B and 405B models); the statement that GQA with 8 key/value heads is used to speed up inference and shrink the KV cache" }
  - { id: GPTQ, title: "GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers", url: "https://arxiv.org/abs/2210.17323", used_for: "section 5, Practical Speedups (9 GB of keys and values for 2,048 tokens of OPT-175B)" }
  - { id: vLLM, title: "vLLM documentation (stable; vLLM 0.34.0, released 16 November 2026, read 25 November 2026)", url: "https://docs.vllm.ai/en/stable/", used_for: "home page (PagedAttention, prefix caching), optimization page (preemption), production metrics page (KV cache usage, preemptions, prefix cache hits), Speculative Decoding page (medium-to-low QPS, memory-bound workloads)" }
  - { id: vLLMArgs, title: "vLLM engine arguments (stable, read 25 November 2026)", url: "https://docs.vllm.ai/en/stable/configuration/engine_args/", used_for: "--max-model-len, --gpu-memory-utilization (defaults and the extensible KV cache), --kv-cache-memory-bytes, --kv-offloading-size and --kv-offloading-backend" }
  - { id: vLLMPrefix, title: "vLLM design document: Automatic Prefix Caching (stable, page dated 23 June 2026, read 25 November 2026)", url: "https://docs.vllm.ai/en/stable/design/prefix_caching/", used_for: "block hashing (parent hash, block tokens, extra hashes), full blocks only, free queue and LRU eviction, cache salt" }
  - { id: vLLMKVQuant, title: "vLLM documentation: Quantized KV Cache (stable, page dated 2 November 2026, read 25 November 2026)", url: "https://docs.vllm.ai/en/stable/features/quantization/quantized_kvcache/", used_for: "FP8 KV cache, default scales of 1.0 against calibration, per-tensor and per-head schemes, skipping sliding-window layers" }
  - { id: OPT, title: "OPT: Open Pre-trained Transformer Language Models", url: "https://arxiv.org/abs/2205.01068", used_for: "Table 1 (OPT-66B has 64 layers and width 9,216; OPT-175B has 96 layers and width 12,288, the shape of GPT-3)" }
  - { id: TensorRT, title: "NVIDIA TensorRT LLM documentation", url: "https://nvidia.github.io/TensorRT-LLM/", used_for: "Paged Attention, IFB, and Request Scheduling page (contiguous versus paged KV cache); Quantization page (FP8 KV cache)" }
  - { id: ScalingBook, title: "How To Scale Your Model, Part 7: All About Transformer Inference (Austin et al., Google DeepMind, 4 February 2025)", url: "https://jax-ml.github.io/scaling-book/inference/", used_for: "KV size formula and the LLaMA 2-13B example (6.7 GB at 8,192 tokens); the step-time bound with cache traffic; GQA, local attention and cross-layer sharing; sharding the KV cache; prefix caching with LRU trie and affinity routing; host memory as a cache tier" }
  - { id: DBBlog, title: "LLM Inference Performance Engineering: Best Practices (Databricks and MosaicML, 12 October 2023)", url: "https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices", used_for: "the KV cache size formula and Table 3 (Llama-2-70B at 1,024 tokens: 0.312 GiB per sequence in FP16)" }
  - { id: DeepSeekV2, title: "DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model (arXiv 2405.04434)", url: "https://arxiv.org/abs/2405.04434", used_for: "section 2.1 (multi-head latent attention, decoupled RoPE, Table 1: cache elements per token, the 93.3 percent claim in the abstract)" }
  - { id: Mistral7B, title: "Mistral 7B (arXiv 2310.06825)", url: "https://arxiv.org/abs/2310.06825", used_for: "section 2 (sliding window attention, window 4,096, rolling buffer cache, 8 times less cache on 32k tokens, Table 1)" }
  - { id: CLA, title: "Reducing Transformer Key-Value Cache Size with Cross-Layer Attention (arXiv 2405.12981)", url: "https://arxiv.org/abs/2405.12981", used_for: "abstract (sharing keys and values between adjacent layers, another 2 times, 1B and 3B models trained from scratch)" }
  - { id: KIVI, title: "KIVI: A Tuning-Free Asymmetric 2bit Quantization for KV Cache (arXiv 2402.02750)", url: "https://arxiv.org/abs/2402.02750", used_for: "abstract (keys per channel, values per token; 2.6 times less peak memory, up to 4 times larger batch, 2.35 to 3.47 times throughput)" }
  - { id: SGLang, title: "SGLang: Efficient Execution of Structured Language Model Programs (arXiv 2312.07104)", url: "https://arxiv.org/abs/2312.07104", used_for: "RadixAttention (radix tree, LRU eviction), cache-aware scheduling by longest shared prefix, starvation caveat, router with prefix affinity (appendix)" }
  - { id: HubConfigs, title: "config.json files on the Hugging Face Hub: NousResearch/Meta-Llama-3-8B, NousResearch/Meta-Llama-3-70B, NousResearch/Llama-2-13b-hf (public mirrors of Meta's repositories), mistralai/Mistral-7B-v0.1, deepseek-ai/DeepSeek-V2", url: "https://huggingface.co/mistralai/Mistral-7B-v0.1/blob/main/config.json", used_for: "the layer count, hidden size, head counts, sliding_window, kv_lora_rank and qk_rope_head_dim used in sections 2 and 5 (read 25 November 2026; no model weights downloaded)" }
checked: 2026-11-25
---

## In brief

Imagine a court stenographer who must answer questions about a long hearing. Rereading the whole transcript for every question would be painfully slow. So as the hearing goes on, she writes one index card per sentence, noting what that sentence can contribute to later answers. When a question comes, she works from the cards. A new sentence means one new card. Old cards are never rewritten.

That card cabinet is what a language model keeps for each conversation. It is the reason the model can add one word without rereading everything from scratch.

The cabinet has a cost. Cards pile up with the length of the conversation, and every conversation needs its own drawer. The size of the cabinet near her desk decides how many hearings she can follow at once, and she must flip through the cards at every question, so a thick cabinet also slows her down. Many of the limits you meet with these systems, such as the maximum length of a chat or the number of users one machine can serve, come from the size of that cabinet and not from the thinking.

Several tricks shrink it. Readers can share cards in small groups. The cards can be written on smaller slips, or squeezed into a short summary. Drawers can be handed out in small, fixed-size trays as a conversation grows, instead of reserving a huge drawer up front. And two hearings that begin with the same pages can share those first cards.

Here is where the analogy breaks. A stenographer's cards are written by judgment and can be edited. The model's cards are computed numbers, fixed once written. And every trick above changes what the model can look up, so each one has to be built in or trained for, and each has a measured cost in quality, large or small.

## 1. Why keys and values are saved

Attention works like a lookup. The new token produces a query. The query is compared against the key of every earlier token, and the result weights the earlier tokens' values. So producing token $t$ needs the keys and values of tokens $1$ to $t$. `how-language-models-work/03` builds the mechanism, including the causal mask that stops a token from reading ahead.

Do those earlier vectors change when a new token arrives? No. In a decoder-only model, a token's key and value depend only on that token and the tokens before it. The serving paper states it directly: at each step only the new key and value are computed, and the ones at earlier positions "are cached at previous iterations" [PagedAttention]. The paper adds a subtle point: the entry depends on all of the token's predecessors, so the same word after a different prefix has a different entry. Section 7 uses it.

![[diagram: 02-kv-cache-growth | After prefill the cache holds one row per prompt token. Each decode step computes one new row and reuses all the older rows.]]

The saving is big. In lecture 1's toy model, generating 12 tokens from an 8-token prompt needed 162 key-and-value projections without the cache and 19 with it. But the cache saves recomputation, not reading. In the same toy, both versions computed 162 attention scores, because every decode step still looks at every earlier key. Each step's reads grow with the context, so the attention work over a whole generation is still quadratic, and the cache's size is what that reading costs. Section 3 turns that into time.

## 2. How big one entry is

Each token stores one key and one value, in every layer. For one token:

$$\text{bytes per token} = 2 \times \text{layers} \times (\text{K/V heads} \times \text{head dimension}) \times \text{bytes per number}$$

The 2 is for key and value. With 16-bit numbers, each number is 2 bytes. The serving paper works one example: for the 13-billion-parameter OPT model, $2 \times 5{,}120 \times 40 \times 2$ bytes per token, which it rounds to 800 KB, and 1.6 GB for a 2,048-token request [PagedAttention]. Exactly, that is 819,200 bytes (800 KiB) per token. Databricks gives the same formula with the head count made explicit [DBBlog].

### Reading the inputs from a config file

Most errors in practice come from the inputs, not the formula. A model's `config.json` holds them: `num_hidden_layers` is the layer count, `num_key_value_heads` is the number of cached heads (when the field is missing, the model has as many as query heads: multi-head attention), and the head width is `head_dim` when present and hidden size over attention heads when not. In `transformers` 5.24.0, loading the Llama 3 8B file with `LlamaConfig` gives a `head_dim` of 128 by exactly that division. This code takes the fields as they appear in the files [HubConfigs] and prints the cache for each model:

```python
CONFIGS = {   # fields copied from each model's config.json on the Hugging Face Hub (read 25 Nov 2026)
    "Llama 2 13B":   dict(num_hidden_layers=40, hidden_size=5120, num_attention_heads=40, num_key_value_heads=40),
    "Llama 3 8B":    dict(num_hidden_layers=32, hidden_size=4096, num_attention_heads=32, num_key_value_heads=8),
    "Llama 3 70B":   dict(num_hidden_layers=80, hidden_size=8192, num_attention_heads=64, num_key_value_heads=8),
    "Mistral 7B v0.1": dict(num_hidden_layers=32, hidden_size=4096, num_attention_heads=32, num_key_value_heads=8, sliding_window=4096),
}
def kv_bytes_per_token(cfg, bytes_per_number=2):
    head_dim = cfg.get("head_dim", cfg["hidden_size"] // cfg["num_attention_heads"])    # most configs omit head_dim
    kv_heads = cfg.get("num_key_value_heads", cfg["num_attention_heads"])               # missing means multi-head attention
    return 2 * cfg["num_hidden_layers"] * kv_heads * head_dim * bytes_per_number

def kv_bytes(cfg, tokens):                                                              # a sliding window caps the cached tokens
    return kv_bytes_per_token(cfg) * min(tokens, cfg.get("sliding_window", tokens))

print(f"{'model':16} {'per token':>10} {'8,192 tokens':>13} {'131,072 tokens':>15}")
for name, cfg in CONFIGS.items():
    print(f"{name:16} {kv_bytes_per_token(cfg)/1024:7.0f} KiB {kv_bytes(cfg, 8192)/2**30:9.2f} GiB {kv_bytes(cfg, 131072)/2**30:11.1f} GiB")
```

```
model             per token  8,192 tokens  131,072 tokens
Llama 2 13B          800 KiB      6.25 GiB       100.0 GiB
Llama 3 8B           128 KiB      1.00 GiB        16.0 GiB
Llama 3 70B          320 KiB      2.50 GiB        40.0 GiB
Mistral 7B v0.1      128 KiB      0.50 GiB         0.5 GiB
```

The Mistral row assumes the engine keeps only the window, as the rolling buffer of section 5 does; an engine that keeps every token would show 1.00 and 16.0 GiB. The other rows have no window.

Three sources reproduce these numbers. The Llama 2 13B row matches the paper's 800 KB, and [ScalingBook] works the same model: 6.7 GB for one 8,192-token sequence, which is 6.25 GiB. Databricks' Table 3 lists 0.312 GiB for one Llama-2-70B sequence of 1,024 tokens, and the Llama 3 70B shape gives $327{,}680 \times 1{,}024 / 2^{30} = 0.3125$ GiB. The Llama 3 shapes [Llama3] of 8B, 70B and 405B (126 layers) give 128, 320 and 504 KiB per token. With the OPT and GPT-3 shapes [OPT][GPT3]:

| Model | Layers | K/V width (heads × head dim) | Per token | At 2,048 tokens |
|---|---:|---:|---:|---:|
| OPT-13B | 40 | 5,120 | 800 KiB | 1.56 GiB |
| GPT-3 175B | 96 | 12,288 | 4.5 MiB | 9.0 GiB |
| Llama 3 8B | 32 | 1,024 | 128 KiB | 0.25 GiB |
| Llama 3 70B | 80 | 1,024 | 320 KiB | 0.63 GiB |
| Llama 3 405B | 126 | 1,024 | 504 KiB | 0.98 GiB |

The GPT-3 row agrees with the GPTQ paper, which reports about 9 GB of keys and values for 2,048 tokens of a model of that shape [GPTQ]. The Llama 3 rows are small because those models share keys and values among heads, as section 4 explains.

The formula also reproduces the PagedAttention paper's Table 1, which lists the memory left for the cache and the token slots it holds. For the 13B setup it lists 12 GB and 15.7K slots: $12 \times 2^{30} / 819{,}200 = 15{,}729$. For OPT-175B, the shape of GPT-3 [OPT], it lists 264 GB and 60.1K slots: $264 \times 2^{30} / 4{,}718{,}592 = 60{,}075$ [PagedAttention]. The third row, OPT-66B (64 layers, width 9,216), gives $21 \times 2^{30} / 2{,}359{,}296 = 9{,}557$ against the listed 9.7K, a 1.5 percent gap probably from rounding "21 GB". Four numbers match exactly and one within 2 percent, so the formula is safe for sizing.

### Units

Check units when you compare sources. The serving paper says 800 KB per token and 1.6 GB per request; the exact figures are 819,200 bytes and 1,677,721,600 bytes, 800 KiB and 1.56 GiB. The rounding costs 2 to 5 percent, and mixing decimal and binary giga prefixes alone costs 7 percent; these errors compound when you chain estimates. The Table 1 numbers reproduce only with binary GiB: decimal GB gives 14.6K and 55.9K.

Context length multiplies everything. At 131,072 tokens, the Llama 3 caches are 16, 40 and 63 GiB per request. One long conversation on the largest model needs more memory than a whole 40 GB GPU.

## 3. The cache sets both capacity and speed

The cache does two jobs against you.

**It sets capacity.** GPU memory holds the weights first, and what is left holds caches. In the serving paper's picture of a 13B model on a 40 GB GPU, about 65 percent of memory is weights and about 30 percent is cache [PagedAttention]. The number of requests that fit at once is the cache budget divided by the per-request cache.

**It adds speed cost.** Every decode pass must read every cached row of every request in the batch, as well as the weights. Lecture 1 said the pass time is about the bytes read divided by bandwidth. Now the bytes are the weights plus batch × context × bytes per token:

$$t \approx \frac{W + B \cdot C \cdot b}{\text{bandwidth}}$$

Here $W$ is the weight bytes, $B$ the batch size, $C$ the context length, and $b$ the cache bytes per token. [ScalingBook] writes the same bound, with the weight term replaced by the larger of the weight read and the arithmetic once the batch is big. The cache read equals the weight read when $B \cdot C = W / b$, so the break-even is $W / b$ tokens in total across the batch. For the 8B model, $W = 16$ GB and $b = 131{,}072$ bytes, so the break-even is 122,070 tokens, only about 15 requests of 8,192 tokens. Past it, the cache, not the weights, dominates decode. Take the 8B model at 8,192 tokens of context and 2 TB/s, and compare the two head layouts:

```python
BW = 2e12
def table(W, b, ctx=8192, batches=(1, 8, 16, 32)):
    return [(B, B * ctx * b / 1e9, 1e3 * (W + B * ctx * b) / BW) for B in batches]
for name, W, b in (("GQA-8 (Llama 3 8B shape)", 16e9, 131_072), ("MHA-32 (same model, 32 KV heads)", 16e9, 524_288)):
    print(name, "break-even tokens W/b =", round(W / b))
    for B, gb, ms in table(W, b):
        print(f"  batch {B:2d}: cache read {gb:6.1f} GB, pass {ms:5.1f} ms, per-user speed {1e3/ms:5.1f} tok/s")
W70, b70 = 140e9, 327_680
print("70B: break-even", round(W70 / b70), "tokens =", round(W70 / b70 / 8192), "requests of 8,192; cache read at batch 8:", round(8 * 8192 * b70 / 1e9, 1), "GB, share", round(8*8192*b70/(W70+8*8192*b70)*100, 1), "%")
```

```
GQA-8 (Llama 3 8B shape) break-even tokens W/b = 122070
  batch  1: cache read    1.1 GB, pass   8.5 ms, per-user speed 117.1 tok/s
  batch  8: cache read    8.6 GB, pass  12.3 ms, per-user speed  81.3 tok/s
  batch 16: cache read   17.2 GB, pass  16.6 ms, per-user speed  60.3 tok/s
  batch 32: cache read   34.4 GB, pass  25.2 ms, per-user speed  39.7 tok/s
MHA-32 (same model, 32 KV heads) break-even tokens W/b = 30518
  batch  1: cache read    4.3 GB, pass  10.1 ms, per-user speed 98.5 tok/s
  batch  8: cache read   34.4 GB, pass  25.2 ms, per-user speed  39.7 tok/s
  batch 16: cache read   68.7 GB, pass  42.4 ms, per-user speed  23.6 tok/s
  batch 32: cache read  137.4 GB, pass  76.7 ms, per-user speed  13.0 tok/s
70B: break-even 427246 tokens = 52 requests of 8,192; cache read at batch 8: 21.5 GB, share 13.3 %
```

At batch 1 the cache is a minor cost for both. The weights are the bottleneck, as lecture 1 said. Growth is what matters: per-user speed at batch 32 falls to 40 tokens per second with GQA and would fall to 13 with MHA. The MHA batch-32 row would also need 137 GB of cache, which does not fit in a 50 GB budget. The table shows the time, not what can be run.

The point moves with model size. For the 70B model, the weights are 140 GB in 16 bits and the cache is 320 KiB per token, so the break-even is about 427,000 cached tokens, 52 requests of 8,192 tokens. At batch 8 and 8,192 tokens the cache read is only 21.5 GB against 140 GB of weights, 13 percent of the traffic. Large models stay weight-bound longer, which is why the cache matters most for small and medium models serving long contexts. [GQA] makes the same point: larger models suffer relatively less from attention's bandwidth because the cache grows with the model dimension while parameters grow with its square. Lecture 6 returns to this, because the vLLM documentation recommends speculative decoding to reduce inter-token latency under medium-to-low request rates on memory-bound workloads [vLLM].

## 4. Grouped-query attention

A transformer's attention layer has many **heads**, each with its own query, key and value vectors. In **multi-head attention** (MHA), every query head has its own key-value head. In **multi-query attention** (MQA), all query heads share one key-value head. **Grouped-query attention** (GQA) sits between: query heads are split into $G$ groups, and each group shares one key-value head [GQA]. GQA with one group is MQA. GQA with as many groups as heads is MHA.

![[diagram: 02-mha-gqa-mqa | Query heads are always separate. The cache stores only the key-value heads, so sharing them cuts the cache by the sharing factor.]]

Only key-value heads are cached, so the cache shrinks by the sharing factor. For a model with 32 query heads, MQA cuts the cache 32 times and GQA with 8 groups cuts it 4 times. The attention for one decoding step with $H$ query heads and $H_{kv}$ key-value heads fits in a short function. Each query head $h$ reads the cached head $\lfloor h / (H / H_{kv}) \rfloor$. The test copies each cached head to every query head in its group and runs ordinary multi-head attention. The two must agree.

```python
import numpy as np
rng = np.random.default_rng(0)
H, Hkv, T, d = 8, 2, 5, 4            # query heads, key/value heads, cached tokens, head dim
q = rng.normal(size=(H, d))          # the new token's query, one per query head
K = rng.normal(size=(Hkv, T, d))     # the cache stores only Hkv heads
V = rng.normal(size=(Hkv, T, d))

def softmax(x): e = np.exp(x - x.max(-1, keepdims=True)); return e / e.sum(-1, keepdims=True)

def gqa(q, K, V):
    group = q.shape[0] // K.shape[0]              # query heads per key/value head
    out = np.empty_like(q)
    for h in range(q.shape[0]):
        kv = h // group                           # which cached head this query head reads
        out[h] = softmax(K[kv] @ q[h] / np.sqrt(q.shape[1])) @ V[kv]
    return out

Kfull, Vfull = np.repeat(K, H // Hkv, axis=0), np.repeat(V, H // Hkv, axis=0)
mha = np.stack([softmax(Kfull[h] @ q[h] / np.sqrt(d)) @ Vfull[h] for h in range(H)])
print(np.allclose(gqa(q, K, V), mha), 2 * Hkv * d, "vs", 2 * H * d)   # True 16 vs 64
flops, cache_bytes = 4 * H * T * d, 2 * Hkv * T * d * 2               # scores and weighted sum; K and V in 16 bits
print("FLOPs per cached byte:", flops / cache_bytes, "(equals the group size", H // Hkv, ")")   # 4.0
```

The outputs match, and the cache holds 16 numbers per token per layer instead of 64. Set `Hkv = H` and you have MHA. Set `Hkv = 1` and you have MQA. Nothing about the math changes. Only the number of distinct key-value heads changes, which is why a trained MHA model can be converted by averaging the weights within each group and training a little more [GQA].

### What GQA changes besides the cache

Two follow-up questions are asked often. First, the weights. Only $W_K$ and $W_V$ shrink, because the query and output matrices keep all $H$ heads. For the Llama 3 8B shape, attention has $4 \times 4096^2 = 67.1$ million weights per layer with MHA and $2 \times 4096^2 + 2 \times 4096 \times 1024 = 41.9$ million with 8 key-value heads. Over 32 layers that is 0.81 billion weights fewer, 10 percent of the model, so GQA is mainly a cache saving and only secondarily a weight saving.

Second, the arithmetic intensity of decode attention. In the last line of the code, each cached key and value is read once and used by every query head in its group, so the operations per cached byte rise by the group size. With MHA that ratio is about 1, as in [ScalingBook]'s formula for attention intensity; with 8 key-value heads under 32 query heads it is 4. This is my own derivation, and it agrees with the book's remark that GQA "effectively increases the arithmetic intensity of the attention computation". It does not make decode attention compute-bound at these group sizes.

### What was measured

The GQA paper measured the effect on a T5-XXL model [GQA]:

| Variant | Inference time per sample (paper's units) | Average quality score |
|---|---:|---:|
| MHA-XXL | 1.51 | 47.2 |
| MQA-XXL (uptrained) | 0.24 | 46.6 |
| GQA-8-XXL (uptrained) | 0.28 | 47.1 |

The paper's Table 1 gives the time in seconds and its Figure 3 in milliseconds, so compare the ratios, not the absolute values. Read the table with its caveats: the paper's Limitations section says quality was measured with ROUGE on summarization, which the authors call a flawed evaluation; that an uptrained model was not compared with one trained from scratch with GQA; and that all experiments used an encoder-decoder model, T5, while "decoder-only models are extremely popular". The authors expect the advantage over MQA to be stronger there but did not test it [GQA]. With those limits, GQA kept nearly all the quality of MHA and nearly all the speed of MQA.

An existing MHA checkpoint can be converted: average the key and value projections within each group, then train for a further 5 percent of the original pre-training compute. Adoption is better evidence than that one experiment: the Llama 3 report uses GQA with 8 key-value heads at all three sizes "to improve inference speed and to reduce the size of key-value caches during decoding" [Llama3]. It gives this motivation and no ablation, so a large lab chose GQA, but its cost was not published.

Two more findings matter. Multi-query attention was unstable to train: in Appendix A, T5-Large models trained from scratch with MQA had frequent loss spikes and diverged when fine-tuned on long inputs; GQA models appeared stable, and the cause was not investigated. And MQA wastes memory under tensor parallelism, because standard sharding replicates the single key-value head on every partition, which GQA avoids [GQA]. Section 8 shows how.

## 5. Other ways to shrink the entry

Bytes per token is a product of layers, key-value heads, head width and bytes per number. Grouped-query attention takes one factor. Four other levers take the others or change the formula.

### Latent attention (MLA)

DeepSeek-V2 replaces per-head keys and values with one compressed vector per token [DeepSeekV2]. **Multi-head latent attention** (MLA) projects the layer input $h_t$ down to a latent $c_t = W_{DKV} h_t$ of width $d_c$, much smaller than $n_h d_h$, and recovers keys and values by up-projection, $k_t = W_{UK} c_t$ and $v_t = W_{UV} c_t$. Only $c_t$ is cached. The up-projection of the keys can be absorbed into the query matrix and that of the values into the output matrix, so the full keys and values are never built. Rotary position embeddings break that absorption, so MLA carries position in a separate small key of width $d_h^R$, shared by all heads and cached too. The cache per token is $(d_c + d_h^R) \times$ layers elements. In DeepSeek-V2, $d_c = 4 d_h$ and $d_h^R = d_h/2$, which the paper says equals a GQA with 2.25 groups. Its `config.json` gives the widths: `kv_lora_rank` 512, `qk_rope_head_dim` 64, 60 layers, 128 heads [HubConfigs].

### Windows and local layers

If a layer attends only to the last $W$ tokens, it needs only $W$ entries. Mistral 7B v0.1 uses a window of 4,096 in every layer with a **rolling buffer**: position $i$ is stored at slot $i \bmod W$, so older values are overwritten and the cache stops growing. The authors report an 8 times smaller cache on a 32,000-token sequence "without impacting the model quality" [Mistral7B]. Information still travels past the window, because each layer reads the previous layer's outputs: after $k$ layers a token can be influenced by tokens $W \times k$ back, about 131,000 here. [ScalingBook] describes a mix of local and global layers, which bounds the cache of the local ones at any context length.

### Sharing across layers

Cross-layer attention lets adjacent layers use the same keys and values. The authors report another 2 times reduction beyond multi-query attention with nearly the same accuracy, in 1-billion and 3-billion-parameter models trained from scratch [CLA]. Note [ScalingBook]'s caution: shared caches save memory, batch size and storage, but may be read from memory several times, so they do not necessarily cut the step time.

### Smaller numbers

Bytes per number is the last factor. TensorRT LLM lists an FP8 KV cache option that can be enabled manually even for checkpoints that do not use it by default [TensorRT]. vLLM documents `kv_cache_dtype="fp8"` with scales either all 1.0 (no calibration) or, recommended, calibrated against a dataset with `llm-compressor`, and notes that sliding-window layers are more sensitive and can be left at full precision [vLLMKVQuant]. At 8 bits the 8B model's entry drops from 128 KiB to 64 KiB per token.

KIVI's authors studied the distribution of cached values and found that keys should be quantized **per channel** (each channel gets its own scale) and values **per token**. With that they report that Llama, Falcon and Mistral models keep almost the same quality at 2 bits with 2.6 times less peak memory (weights included), up to 4 times larger batches and 2.35 to 3.47 times more throughput [KIVI]. These are the authors' numbers on their benchmarks.

My check of the claim uses real keys and values from GPT-2 small, a tiny old model, on one 172-token text. It is my experiment, not a result about Llama-sized models. It captures every layer's queries, keys and values, quantizes the keys or the values per token or per channel with a min-max uniform quantizer, and measures the relative error of the attention output at the last 32 positions, averaged over layers and heads:

```python
import torch
from transformers import GPT2LMHeadModel, GPT2TokenizerFast

torch.manual_seed(0)
tok = GPT2TokenizerFast.from_pretrained("gpt2")
model = GPT2LMHeadModel.from_pretrained("gpt2").eval()
text = ("A trained model is only useful if it can answer quickly and cheaply for many people at once. A serving engine follows one request: "
        "the prompt pass, then the token by token loop, with a memory of keys and values that grows with every conversation. "
        "When the memory is full, the scheduler must pause some requests, and when it has room, it admits more. Engineers measure the time to first token, "
        "the gap between tokens and the share of requests that meet their targets. The same arithmetic that sizes the cache also sizes the bill, because every cached "
        "token occupies bytes that could have held another conversation. Smaller entries mean more conversations per GPU, at the price of some error in every score. "
        "How much error a model tolerates depends on where the error lands, in the keys that decide where to look, or in the values that are copied out.")
ids = tok(text, return_tensors="pt").input_ids[:, :256]
qkv = {}                                                   # q, k, v of every layer, captured with hooks
def hook(i):
    return lambda mod, inp, out: qkv.__setitem__(i, out.detach()[0])
hs = [blk.attn.c_attn.register_forward_hook(hook(i)) for i, blk in enumerate(model.transformer.h)]
with torch.inference_mode():
    model(ids)
for h in hs: h.remove()
T = ids.shape[1]; H, d = 12, 64

def split(i):
    q, k, v = qkv[i].split(768, dim=-1)
    return [x.view(T, H, d).transpose(0, 1) for x in (q, k, v)]       # each (heads, tokens, 64)

def quant(x, bits, dim):
    """Asymmetric min-max uniform quantization with the scale taken over `dim`; returns the dequantized tensor."""
    lo, hi = x.amin(dim, keepdim=True), x.amax(dim, keepdim=True)
    scale = (hi - lo).clamp_min(1e-8) / (2 ** bits - 1)
    return ((x - lo) / scale).round() * scale + lo

def attn(q, k, v, rows):
    s = q[:, rows] @ k.transpose(1, 2) / d ** 0.5
    s = s.masked_fill((torch.arange(T)[None, :] > torch.tensor(rows)[:, None])[None], float("-inf"))
    return torch.softmax(s, -1) @ v

rows = list(range(T - 32, T))
def rel_err(bits, which, dim):
    errs = []
    for i in range(12):
        q, k, v = split(i)
        ref = attn(q, k, v, rows)
        out = attn(q, quant(k, bits, dim), v, rows) if which == "K" else attn(q, k, quant(v, bits, dim), rows)
        errs.append(((out - ref).norm() / ref.norm()).item())
    return sum(errs) / len(errs)

def outlier(which):                                        # largest channel abs-max over the median channel abs-max
    r = []
    for i in range(12):
        cm = split(i)[1 if which == "K" else 2].abs().amax(1)         # (heads, 64)
        r.append((cm.amax(-1) / cm.median(-1).values).mean().item())
    return sum(r) / len(r)
print(f"channel outlier ratio: keys {outlier('K'):.1f}, values {outlier('V'):.1f}")
print(f"{'bits':>4} {'K per-token':>12} {'K per-channel':>14} {'V per-token':>12} {'V per-channel':>14}")
for bits in (8, 4, 2):
    print(f"{bits:4d} {rel_err(bits,'K',-1):12.4f} {rel_err(bits,'K',1):14.4f} {rel_err(bits,'V',-1):12.4f} {rel_err(bits,'V',1):14.4f}")
```

```
channel outlier ratio: keys 2.7, values 2.1
bits  K per-token  K per-channel  V per-token  V per-channel
   8       0.0092         0.0066       0.0039         0.0078
   4       0.1599         0.1093       0.0689         0.1310
   2       0.6924         0.5019       0.3440         0.7385
```

The direction agrees with KIVI. Keys quantized per channel have a lower error than per token (0.109 against 0.160 at 4 bits), and values per token have a lower error than per channel (0.069 against 0.131). The effect is modest here, as the key outlier ratio of 2.7 suggests; larger models may differ. My per-channel scale uses all 172 tokens, which a streaming server cannot do, so KIVI keeps the newest tokens in full precision until a group fills. At 2 bits the error is large for every scheme in this tiny model, so 2-bit results need a quality check on your own model.

### What each lever gives

The next diagram applies each layout to one fixed shape: the Llama 3 8B shape, and DeepSeek-V2's own shape with MHA, GQA and MLA.

![[diagram: 02-kv-shrinkers | Cache bytes per token. Top: the Llama 3 8B shape under multi-head, grouped-query and multi-query attention and with an 8-bit cache. Bottom: DeepSeek-V2's shape with its latent attention against what multi-head and grouped-query attention would cost.]]

The table gives cached elements per token (multiply by the bytes per number).

| Layout | Cached elements per token | Notes |
|---|---|---|
| MHA | $2 n_h d_h l$ | every query head has its own entry |
| GQA | $2 n_g d_h l$ | $n_g$ groups; the near-universal choice |
| MQA | $2 d_h l$ | one entry; training was less stable in [GQA] |
| MLA | $(d_c + d_h^R)\, l$ | DeepSeek-V2: 576 per layer, 34,560 for 60 layers [DeepSeekV2] |
| Sliding window | as GQA, capped at $W$ tokens | per layer; Mistral 7B v0.1 caps at 4,096 [Mistral7B] |
| Cross-layer sharing | one entry per group of layers | halves the cache for pairs; may not cut the step time |
| Quantization | same, at fewer bits per number | FP8 halves; lower needs a quality check |

For DeepSeek-V2, 576 elements per layer over 60 layers in 16 bits is 69,120 bytes, 67.5 KiB per token. Full multi-head keys and values by the paper's formula would be $2 \times 128 \times 128 \times 60 = 1{,}966{,}080$ elements, so the MLA cache is 1.8 percent of that. The abstract reports a 93.3 percent cache reduction against DeepSeek 67B, a different model and the authors' own comparison; I did not recompute it [DeepSeekV2]. These layouts are architecture changes, so a deployed model has whichever its authors trained. Quantization and paging are the levers an operator can pull.

## 6. Paging the cache

The cache grows by one row per token, and nobody knows in advance how long a response will be. Early serving systems reserved one contiguous block of memory per request, sized for the maximum length. A request that ends at 499 tokens of a possible 2,048 holds the rest idle for its whole life. The serving paper measured that only 20.4 to 38.2 percent of cache memory in those systems held real token data, the rest lost to reservation, over-provisioning, and gaps between blocks [PagedAttention].

![[diagram: 02-reserve-vs-paged | The same request in the same model: a maximum-length reservation uses 24 percent of what it holds, while 16-token blocks use 97.5 percent.]]

**PagedAttention** borrows an idea from operating systems. Cut each request's cache into fixed-size **blocks** of 16 tokens. Keep a small **block table** that maps the request's logical blocks, in order, to whichever physical blocks are free. Allocate a new block only when the last one fills. Waste per request is at most one partly filled block: with blocks of 16, at most 15 slots. The paper chose a block size of 16 as large enough to use the GPU well and small enough to avoid fragmentation [PagedAttention]. Here is a working block allocator with reference counts and copy-on-write (section 7 explains the last two). Blocks hold 4 tokens to keep the example small. The test appends 7 prompt tokens, forks the sequence into two samples, grows each to 10 tokens, and checks that attention over the scattered blocks equals attention over a contiguous copy.

```python
import numpy as np

class PagedKV:
    def __init__(self, n_blocks, block_size, d):
        self.B = block_size
        self.K = np.zeros((n_blocks, block_size, d)); self.V = np.zeros_like(self.K)
        self.free, self.ref = list(range(n_blocks)), [0] * n_blocks
        self.table, self.length = {}, {}          # per-sequence block table and length

    def _alloc(self):
        b = self.free.pop(0); self.ref[b] = 1; return b

    def add(self, sid): self.table[sid], self.length[sid] = [], 0

    def append(self, sid, k, v):
        n, blocks = self.length[sid], self.table[sid]
        if n % self.B == 0:                       # last block full, or none yet
            blocks.append(self._alloc())
        elif self.ref[blocks[-1]] > 1:            # shared block: copy on write
            old, new = blocks[-1], self._alloc()
            self.K[new], self.V[new] = self.K[old], self.V[old]
            self.ref[old] -= 1; blocks[-1] = new
        b = blocks[-1]
        self.K[b, n % self.B], self.V[b, n % self.B] = k, v
        self.length[sid] += 1

    def fork(self, src, dst):                     # share all blocks, bump reference counts
        self.table[dst], self.length[dst] = list(self.table[src]), self.length[src]
        for b in self.table[dst]: self.ref[b] += 1

    def gather(self, sid):                        # what the attention kernel does
        n = self.length[sid]
        K = np.concatenate([self.K[b] for b in self.table[sid]])[:n]
        V = np.concatenate([self.V[b] for b in self.table[sid]])[:n]
        return K, V

rng = np.random.default_rng(1)
D = 8
kv = PagedKV(n_blocks=16, block_size=4, d=D)
hist = {"A1": [], "A2": []}                     # contiguous reference copy of each sequence

def push(sid):
    k, v = rng.normal(size=D), rng.normal(size=D)
    kv.append(sid, k, v); hist[sid].append((k, v))

kv.add("A1")
for _ in range(7): push("A1")                   # 7-token prompt
print("prompt blocks:", kv.table["A1"], "refs:", [kv.ref[b] for b in kv.table["A1"]])
kv.fork("A1", "A2"); hist["A2"] = list(hist["A1"])   # two samples share the prompt
print("after fork   :", kv.table["A2"], "refs:", [kv.ref[b] for b in kv.table["A2"]])
push("A1")                                      # A1 writes first: copy on write
print("A1 appended  :", kv.table["A1"], "A2:", kv.table["A2"])
push("A2")                                      # A2's block now has one owner: write in place
for _ in range(2): push("A1"); push("A2")       # grow both to 10 tokens
used = set(kv.table["A1"] + kv.table["A2"])
print("lengths", kv.length, "physical blocks in use:", len(used), "vs", 2 * 3, "without sharing")

def attend(q, K, V):
    s = K @ q / np.sqrt(D); w = np.exp(s - s.max()); w /= w.sum(); return w @ V
q = rng.normal(size=D)
for sid in ("A1", "A2"):
    Kc = np.array([k for k, _ in hist[sid]]); Vc = np.array([v for _, v in hist[sid]])
    Kp, Vp = kv.gather(sid)
    print(sid, "paged == contiguous:", np.allclose(attend(q, Kp, Vp), attend(q, Kc, Vc)))
```

Running the scenario prints:

```
prompt blocks: [0, 1] refs: [1, 1]
after fork   : [0, 1] refs: [2, 2]
A1 appended  : [0, 2] A2: [0, 1]
lengths {'A1': 10, 'A2': 10} physical blocks in use: 5 vs 6 without sharing
A1 paged == contiguous: True
A2 paged == contiguous: True
```

When A1 first writes, block 1 is still shared, so it is copied to block 2. When A2 writes, block 1's count has already fallen to 1, so A2 writes in place. Only the block being written is ever copied.

![[diagram: 02-block-table-cow | Two samples share block 0. A1 wrote first, so it got a private copy of block 1 as block 2, and A2 kept block 1.]]

The paper's real version is the same idea at GPU scale. Each block holds keys and values for a fixed number of tokens, and the engine keeps block tables on the host. Its custom kernel fuses the block read with the attention arithmetic, and assigns one GPU warp to read each block [PagedAttention].

### What paging costs, and the block-size choice

Paging is not free. The authors measured that their paged attention kernel has 20 to 26 percent higher latency than a highly optimized contiguous one, because of the block-table lookups and extra branches. They argue it is worth it because it affects only the attention operator, and the end-to-end gain from larger batches outweighs it [PagedAttention]. For short contexts and small batches the benefit is smaller, so the net gain is too. The abstract says the improvement "is more pronounced with longer sequences, larger models, and more complex decoding algorithms"; I did not find a measurement of the crossover point. TensorRT LLM offers both layouts: its contiguous cache is one tensor sized for the maximum batch and sequence length, and the page says it "uses much more memory than needed when sequences are shorter than the maximum" [TensorRT].

Block size is a trade-off. Small blocks waste less memory but use the GPU less well when reading the cache. Large blocks do the opposite, and also reduce the chance that two requests share a block. The paper found that 16 to 128 worked well on long conversations and that 16 or 32 worked on short ones, and set the default at 16 [PagedAttention]. That is the paper's and its kernel's choice, not a universal rule; the engines expose it as an argument [vLLMArgs].

## 7. Sharing: copy-on-write and prefix caching

A block table also allows sharing. Two samples of the same prompt can point at the same physical blocks. Each block keeps a reference count. When one sample must write into a shared block, the system first copies the block, a step called **copy-on-write**, as in the code above. The paper reports that parallel sampling shares a prompt that is 12 percent of cache memory in its experiment, and beam search saves up to 55 percent [PagedAttention].

The same mechanism supports **prefix caching**, where a new request that starts with text an earlier request had reuses its blocks and skips that part of the prefill. vLLM finds those blocks with a hash. It hashes each full block from three things: the hash of the block before it, the block's own tokens, and extra values such as a LoRA adapter id or a cache salt [vLLMPrefix]. Because every hash includes its parent's hash, a block is identified by the entire prefix up to and including it, which is exactly the rule from section 1 that an entry depends on all its predecessors. Only full blocks are cached. Blocks of finished requests go to a free queue in reverse order, and when memory is needed the least recently used blocks are evicted [vLLMPrefix].

SGLang organizes the same idea as a **radix tree**: a tree whose edges are labeled with runs of tokens, so many prompts that share a prefix share the path to it, with an LRU eviction policy and a cache-aware scheduler that runs the requests with the longest shared prefix first [SGLang]. [ScalingBook] describes the same structure as a trie with LRU eviction, and notes that host memory, much larger than HBM and fast enough for a cache read, can serve as a second tier. The next code is a toy of the hash scheme. It chains hashes over full blocks of 16 tokens and keeps an LRU table; a hit must be a prefix, so the lookup stops at the first miss:

```python
import hashlib
from collections import OrderedDict

BLOCK = 16
def block_hashes(tokens, salt=""):
    """One hash per FULL block, chained with the hash of everything before it (the scheme vLLM documents)."""
    hashes, parent = [], salt
    for i in range(0, len(tokens) - len(tokens) % BLOCK, BLOCK):
        parent = hashlib.sha256(f"{parent}|{tokens[i:i + BLOCK]}".encode()).hexdigest()[:8]
        hashes.append(parent)
    return hashes

class PrefixCache:
    def __init__(self, capacity_blocks):
        self.cap, self.blocks = capacity_blocks, OrderedDict()          # hash -> present; order = least recently used first
        self.hit_blocks = self.total_blocks = 0
    def lookup_and_insert(self, tokens):
        hs, hit = block_hashes(tokens), 0
        for h in hs:                                                    # a hit must be a PREFIX: stop at the first miss
            if h in self.blocks: hit += 1; self.blocks.move_to_end(h)
            else: break
        for h in hs[hit:]:                                              # compute and store the rest
            self.blocks[h] = True
            if len(self.blocks) > self.cap: self.blocks.popitem(last=False)   # evict the least recently used block
        self.hit_blocks += hit; self.total_blocks += len(hs)
        return hit

system = list(range(100, 164))                    # a 64-token system prompt = 4 blocks
q1, q2 = list(range(500, 520)), list(range(600, 620))
cache = PrefixCache(capacity_blocks=64)
print("first request, blocks hit:", cache.lookup_and_insert(system + q1))
print("same system prompt, other question:", cache.lookup_and_insert(system + q2))
print("timestamp first, new value each request:", [cache.lookup_and_insert([1000 + i] + system + q1) for i in range(3)])
print("timestamp last:", [cache.lookup_and_insert(system + q1 + [1000 + i]) for i in range(3)])
print("one token changed at position 0 changes every hash:", sum(a != b for a, b in zip(block_hashes(system), block_hashes([7] + system[1:]))), "of", len(block_hashes(system)))
print("a 79-token prompt has", len(block_hashes(list(range(79)))), "cacheable blocks of", BLOCK, "(the last 15 tokens are never cached)")
```

```
first request, blocks hit: 0
same system prompt, other question: 4
timestamp first, new value each request: [0, 0, 0]
timestamp last: [5, 5, 5]
one token changed at position 0 changes every hash: 4 of 4
a 79-token prompt has 4 cacheable blocks of 16 (the last 15 tokens are never cached)
```

![[diagram: 02-prefix-hash-chain | Each block's hash includes the hash before it. A change in the first block invalidates every block after it, while a change in the last block costs only that block.]]

Three rules follow, and the first is my derivation from the hash chain, which the vLLM page implies but does not state as a rule. A tiny difference at the start of a prompt, such as a timestamp in a system message, invalidates every block after it, so put anything that changes per request at the end. Reuse needs an identical prefix: the sentence "The capital of France is Paris" in the middle of two different prompts has different entries. And the partial last block is never reused, so a prompt hits at block granularity.

In a shared environment, a cache hit is faster than a miss, and the difference is visible to anyone who can send requests. vLLM supports an optional per-request `cache_salt` that goes into the first block's hash, so only requests with the same salt can reuse blocks and others cannot probe the timing [vLLMPrefix].

### Routing decides the hit rate

A prefix cache lives on one replica's GPUs. [ScalingBook] notes that you therefore need some form of affinity routing so a follow-up lands where its prefix is, and that this can cause load-balancing issues. The next simulation (mine, with toy sizes, reusing the cache class above; run the blocks in one session) shows both effects. Four replicas, each caching 20 blocks of 16 tokens; 8 system prompts of 8 blocks; each request is one system prompt plus a unique 20-token question; 4,000 requests. Round-robin sends request $i$ to replica $i \bmod 4$. Affinity sends each system prompt to one fixed replica.

```python
import random

def simulate(policy, weights, n_requests=4000, replicas=4, prompts=8, capacity=20, seed=0):
    rng = random.Random(seed)
    caches = [PrefixCache(capacity) for _ in range(replicas)]
    load = [0] * replicas
    for i in range(n_requests):
        p = rng.choices(range(prompts), weights)[0]                    # which system prompt (8 blocks of 16 tokens)
        tokens = [10_000 * (p + 1) + t for t in range(128)] + [rng.randrange(10**6) for _ in range(20)]
        r = i % replicas if policy == "round-robin" else p % replicas  # affinity: same prompt, same replica
        caches[r].lookup_and_insert(tokens); load[r] += 1
    hit = sum(c.hit_blocks for c in caches); total = sum(c.total_blocks for c in caches)
    return hit / total, max(load) / n_requests

uniform = [1] * 8
skewed = [8, 4, 2, 1, 1, 1, 1, 1]                                     # one prompt gets 8/19 of the traffic
for label, w in (("8 equally popular prompts", uniform), ("one prompt takes 42% of traffic", skewed)):
    for policy in ("round-robin", "affinity"):
        hit, busiest = simulate(policy, w)
        print(f"{label:34} {policy:12} block hit rate {hit:5.1%}  busiest replica gets {busiest:5.1%} of requests")
```

```
8 equally popular prompts          round-robin  block hit rate 22.7%  busiest replica gets 25.0% of requests
8 equally popular prompts          affinity     block hit rate 83.2%  busiest replica gets 25.4% of requests
one prompt takes 42% of traffic    round-robin  block hit rate 40.0%  busiest replica gets 25.0% of requests
one prompt takes 42% of traffic    affinity     block hit rate 82.5%  busiest replica gets 48.1% of requests
```

Under round-robin every replica sees all 8 prompts but has room for 2 or 3, so LRU keeps evicting what it is about to need. Affinity partitions the prompts, so each replica holds its share: the hit rate goes from 23 to 83 percent (the most that this workload allows is 89 percent, since each request's unique question block is a miss). The price is balance: with one dominant prompt, the busiest replica gets 48 percent of the requests instead of 25. Production routers trade these off; SGLang's appendix describes a router that tracks each worker's tree and dispatches by shared-prefix length [SGLang]. The cache-aware scheduler's greedy order can also starve requests with short matches, as its authors note [SGLang]. Forty replicas behind round-robin is the same effect at a larger scale: each replica sees a small slice of traffic, so each prefix is computed up to 40 times and evicted before it is reused. Lecture 8, Serving across GPUs, treats routing (section 8).

## 8. The cache on several GPUs

A model too big for one GPU is split by **tensor parallelism**: each layer's matrices are cut across the GPUs, and each GPU runs some of the attention heads. Each GPU should then store the cache of its own heads. [ScalingBook] says exactly this: shard the keys and values along the head dimension first, which is limited to as many ways as there are key-value heads. With 8 key-value heads, 8 GPUs can hold one head each, and 2 GPUs hold 4 each. What if the model has fewer key-value heads than GPUs? Then either each head is replicated on several GPUs, which wastes the memory, or the cache is also sharded along the batch dimension. The second option removes the waste but costs two all-to-all exchanges of the activations in every attention layer [ScalingBook]. The GQA paper makes the same point for MQA: standard sharding copies the single key-value head onto every partition [GQA]. The code counts what a pool of 30 GB per GPU holds under plain head sharding with replication:

```python
L, d, kv_heads = 32, 128, 8                           # Llama 3 8B
pool_per_gpu = 30e9
for tp in (1, 2, 4, 8, 16):
    heads_here = max(1, kv_heads // tp)               # KV heads stored on each GPU (replicated once tp > kv_heads)
    per_token_here = 2 * L * heads_here * d * 2       # bytes one GPU holds per token
    print(f"tp={tp:2d}: {heads_here} KV head(s) per GPU, {per_token_here//1024:3d} KiB per token per GPU, pool holds {pool_per_gpu/per_token_here/1e3:7.0f}K tokens", "(copies of each head:", max(1, tp // kv_heads), ")")
```

```
tp= 1: 8 KV head(s) per GPU, 128 KiB per token per GPU, pool holds     229K tokens (copies of each head: 1 )
tp= 2: 4 KV head(s) per GPU,  64 KiB per token per GPU, pool holds     458K tokens (copies of each head: 1 )
tp= 4: 2 KV head(s) per GPU,  32 KiB per token per GPU, pool holds     916K tokens (copies of each head: 1 )
tp= 8: 1 KV head(s) per GPU,  16 KiB per token per GPU, pool holds    1831K tokens (copies of each head: 1 )
tp=16: 1 KV head(s) per GPU,  16 KiB per token per GPU, pool holds    1831K tokens (copies of each head: 2 )
```

![[diagram: 02-tp-kv-sharding | Eight key-value heads over 2, 4, 8 and 16 GPUs. Up to 8 GPUs each head lives on one GPU. At 16 GPUs each head is stored twice, so the extra GPUs add no cache capacity unless the cache is also split by request.]]

Each doubling of GPUs doubles the cache capacity until the head count is reached, then stops. This is part of why GQA's 8 heads and 8-GPU nodes fit together, as the GQA paper's remark about partitions suggests. The rest of multi-GPU serving belongs to a later lecture.

## 9. Running out: preemption, offload, and load or recompute

The cache grows as responses grow, so memory can run out mid-flight. The scheduler must then pause some requests. The paper's policy is first-come first-served, with the most recent request preempted first, and all-or-nothing eviction: a request loses all its blocks or none, because attention needs them all [PagedAttention]. Two recoveries exist. **Recomputation** drops the blocks and, when the request resumes, appends the tokens already generated to the prompt and refills everything in one prefill pass. **Swapping** copies the blocks to CPU memory and back. In the paper's experiments swapping was slow for small blocks, because it sent many small transfers, while recomputation cost did not depend on block size. In the current vLLM engine, recomputation is the default preemption mode [vLLM]. The vLLM documentation says that frequent preemption hurts latency and lists remedies: more memory for the cache, a smaller batch, or more GPUs. It exposes `vllm:kv_cache_usage_perc` and `vllm:num_preemptions` so you can watch the pressure [vLLM]. Lecture 3 builds the scheduler that uses them, and owns the policy.

The same choice appears whenever a cached prefix is not on the GPU: load it from somewhere slower, or recompute it. vLLM can offload the cache to CPU memory with `--kv-offloading-size` and a backend (`native` or `lmcache`); offloading is only active when the size is set [vLLMArgs]. The rule is a comparison of two times. Recomputing costs about $2P$ operations per token (the weights, as in lecture 1) at the GPU's FLOP/s, and loading costs the bytes per token over the link:

$$\text{load wins when}\quad \frac{b}{\text{link bandwidth}} < \frac{2P}{C \cdot \text{efficiency}} \iff \text{link bandwidth} > \frac{b \cdot C \cdot \text{efficiency}}{2P}$$

Notice that the number of tokens cancels: the rule is about speed, not length. For the 8B model ($b = 131{,}072$, $P = 8.03 \times 10^9$) on an H100 at 989 TFLOP/s:

```python
P, KV, C = 8.03e9, 131_072, 989e12                     # parameters, KV bytes per token, dense 16-bit FLOP/s
recompute_per_token = 2 * P / C                        # weights only: attention would make recompute slower
print(f"recompute {1e6*recompute_per_token:.1f} us per token at peak; {1e6*recompute_per_token/0.4:.1f} us at 40% of peak")
for link, bw in (("PCIe Gen5, 128 GB/s listed", 128e9), ("PCIe Gen4-class, 25 GB/s", 25e9), ("NVMe-class, 5 GB/s", 5e9), ("25 Gb/s network, 3.1 GB/s", 3.1e9)):
    load = KV / bw
    print(f"{link:28} load {1e6*load:6.1f} us per token -> {'load' if load < recompute_per_token else 'recompute'} wins at peak, {'load' if load < recompute_per_token/0.4 else 'recompute'} at 40%")
print(f"break-even link speed: {KV * C / (2 * P) / 1e9:.1f} GB/s at peak, {KV * C * 0.4 / (2 * P) / 1e9:.1f} GB/s at 40% of peak")
print(f"70B on H100s: {327_680 * C / (2 * 70.55e9) / 1e9:.1f} GB/s at peak")
```

```
recompute 16.2 us per token at peak; 40.6 us at 40% of peak
PCIe Gen5, 128 GB/s listed   load    1.0 us per token -> load wins at peak, load at 40%
PCIe Gen4-class, 25 GB/s     load    5.2 us per token -> load wins at peak, load at 40%
NVMe-class, 5 GB/s           load   26.2 us per token -> recompute wins at peak, load at 40%
25 Gb/s network, 3.1 GB/s    load   42.3 us per token -> recompute wins at peak, recompute at 40%
break-even link speed: 8.1 GB/s at peak, 3.2 GB/s at 40% of peak
70B on H100s: 2.3 GB/s at peak
```

Because grouped-query models have small entries, a link of 3 to 8 GB/s already beats recomputation here; the PCIe-class links of a host beat it by a wide margin. The rule is my arithmetic. It ignores the attention FLOPs that make recomputation slower for long prefixes, the time to find and stage the blocks, and the host memory that must hold them. A slow shared network, as in the last row, can lose. The prefix-cache metrics of section 10 tell you whether the offloaded tier is hit often enough to matter.

## 10. Sizing the pool in tokens

The cache is allocated in blocks, so its capacity is best stated in tokens. Start from the memory left after weights and overhead. The engine decides how much memory to use. vLLM's `--gpu-memory-utilization` is a per-instance fraction; its default is 1.0 with the engine's extensible cache, which is sized from measured memory, and 0.92 otherwise, and the documentation advises leaving it unset unless something else uses the GPU [vLLMArgs]. `--max-model-len` sets the longest sequence, and `auto` picks the largest that fits. `--kv-cache-memory-bytes` sets the pool size directly. The engine measures the transient memory it needs and keeps the rest for blocks, so you rarely compute this by hand [vLLMArgs]. The calculation is still worth doing, because it tells you what to expect when you change the model, the precision, the head layout or the number of GPUs. Here is the whole bill, with assumptions marked: 92 percent of 80 GB usable, 4 GB per GPU for activations and graphs (my assumption; the engine measures it):

```python
def memory_bill(name, params, kv_bytes, gpus, gpu_bytes=80e9, util=0.92, overhead_per_gpu=4e9, context=8192):
    total = gpus * gpu_bytes * util
    weights = 2 * params                                  # 16-bit weights, summed over the GPUs
    pool = total - weights - gpus * overhead_per_gpu
    if pool <= 0:
        print(f"{name}: {gpus} x {gpu_bytes/1e9:.0f} GB, weights {weights/1e9:.0f} GB: does not fit"); return
    tokens = pool / kv_bytes
    print(f"{name}: {gpus} x {gpu_bytes/1e9:.0f} GB x {util} = {total/1e9:.0f} GB; weights {weights/1e9:.0f}, other {gpus*overhead_per_gpu/1e9:.0f}, "
          f"cache pool {pool/1e9:.0f} GB = {tokens:,.0f} tokens = {tokens/16:,.0f} blocks; {tokens//context:,.0f} requests of {context:,} tokens")

memory_bill("Llama 3 8B ", 8.03e9, 131_072, gpus=1)
memory_bill("Llama 3 70B", 70.55e9, 327_680, gpus=2)
memory_bill("Llama 3 70B", 70.55e9, 327_680, gpus=4)
memory_bill("Llama 3 70B", 70.55e9, 327_680, gpus=4, context=131_072)
print("one 131,072-token request of the 70B model:", round(131_072 * 327_680 / 2**30, 1), "GiB")
```

```
Llama 3 8B : 1 x 80 GB x 0.92 = 74 GB; weights 16, other 4, cache pool 54 GB = 408,478 tokens = 25,530 blocks; 49 requests of 8,192 tokens
Llama 3 70B: 2 x 80 GB, weights 141 GB: does not fit
Llama 3 70B: 4 x 80 GB x 0.92 = 294 GB; weights 141, other 16, cache pool 137 GB = 419,006 tokens = 26,188 blocks; 51 requests of 8,192 tokens
Llama 3 70B: 4 x 80 GB x 0.92 = 294 GB; weights 141, other 16, cache pool 137 GB = 419,006 tokens = 26,188 blocks; 3 requests of 131,072 tokens
one 131,072-token request of the 70B model: 40.0 GiB
```

The 70B model in 16 bits does not fit on two 80 GB GPUs once overhead is counted. On four it fits, with room for about 51 requests of 8,192 tokens but only 3 of 131,072 tokens, because each takes 40 GiB. So for "128K context on a self-hosted 70B", the first thing that breaks is the number of concurrent long conversations, not the weights. In order of effort the levers are cache quantization, more GPUs, a model with a smaller cache, prefix reuse and offload.

The same pool serves any mix of lengths. Eight 8,192-token conversations use 65,536 tokens. A thousand chat turns of 1,200 tokens each would need 1.2 million, so only about 340 fit in a 408,478-token pool, because 1,200 tokens is exactly 75 blocks and $25{,}530 / 75 = 340$. Capacity depends on the product of how many requests are live and how long each has grown. A server that sizes by "requests" breaks when the length mix drifts. A server that watches pool usage notices at once.

Waste has two parts. The paper's "near-zero waste" is internal waste, one partly filled block per request. It does not count memory held back on purpose: the engine keeps the transient memory it measured plus a margin, and you may lower the memory fraction for things it cannot measure, such as other processes on the GPU. The documentation also warns that preemption and recomputation "can adversely affect end-to-end latency" [vLLM]. Usable is not the same as used well.

## Worked example

**Setup.** An 8-billion-parameter model with the shape of Llama 3 8B: 32 layers, 8 key-value heads of dimension 128 [Llama3]. 16-bit numbers. Weights take 16 GB. Memory bandwidth is 2 TB/s, an assumption as in lecture 1. Assume 50 GB is left for the cache. Compare with a hypothetical version of the same model that uses MHA, with 32 key-value heads. Requests have 8,192 tokens of context. Every number below comes from this code.

```python
W, BW, POOL, CTX = 16e9, 2e12, 50e9, 8192
def per_token(kv_heads): return 2 * 32 * kv_heads * 128 * 2           # layers 32, head dim 128, 16-bit
gqa, mha = per_token(8), per_token(32)
print(f"1 per token: GQA {gqa:,} B = {gqa/1024:.0f} KiB, MHA {mha:,} B = {mha/1024:.0f} KiB, factor {mha/gqa:.0f}")
print(f"2 per request at {CTX:,}: GQA {gqa*CTX/2**30:.0f} GiB, MHA {mha*CTX/2**30:.0f} GiB")
fit = lambda b: int(POOL // (b * CTX))
print(f"3 requests in 50 GB: GQA {fit(gqa)}, MHA {fit(mha)}")
step = lambda B, b: (W + B * CTX * b) / BW
print(f"4 pass at batch 8: GQA reads {(W + 8*CTX*gqa)/1e9:.1f} GB = {1e3*step(8, gqa):.1f} ms, MHA reads {(W + 8*CTX*mha)/1e9:.1f} GB = {1e3*step(8, mha):.1f} ms")
print(f"5 tokens/s at batch 8: GQA {8/step(8, gqa):.0f}, MHA {8/step(8, mha):.0f}")
tg, tm = fit(gqa) / step(fit(gqa), gqa), fit(mha) / step(fit(mha), mha)
print(f"6 at the largest batch: GQA batch {fit(gqa)}: {1e3*step(fit(gqa), gqa):.1f} ms, {tg:,.0f} tok/s; MHA batch {fit(mha)}: {1e3*step(fit(mha), mha):.1f} ms, {tm:,.0f} tok/s; ratio {tg/tm:.2f}")
used, reserved = 161 + 338, 2048                                         # ShareGPT mean prompt and output tokens (PagedAttention Figure 11)
opt = 800 * 1024
print(f"7 paging: {used} tokens; reserving {reserved} holds {reserved*opt/1e9:.2f} GB and uses {used/reserved:.1%}; 16-token blocks: {-(-used//16)} blocks = {-(-used//16)*16} slots, uses {used/(-(-used//16)*16):.1%}")
```

```
1 per token: GQA 131,072 B = 128 KiB, MHA 524,288 B = 512 KiB, factor 4
2 per request at 8,192: GQA 1 GiB, MHA 4 GiB
3 requests in 50 GB: GQA 46, MHA 11
4 pass at batch 8: GQA reads 24.6 GB = 12.3 ms, MHA reads 50.4 GB = 25.2 ms
5 tokens/s at batch 8: GQA 651, MHA 318
6 at the largest batch: GQA batch 46: 32.7 ms, 1,407 tok/s; MHA batch 11: 31.6 ms, 348 tok/s; ratio 4.04
7 paging: 499 tokens; reserving 2048 holds 1.68 GB and uses 24.4%; 16-token blocks: 32 blocks = 512 slots, uses 97.5%
```

1. **Per token.** GQA: $2 \times 32 \times 8 \times 128 \times 2 = 131{,}072$ bytes = 128 KiB. MHA: $2 \times 32 \times 32 \times 128 \times 2 = 524{,}288$ bytes = 512 KiB. A factor of 4.
2. **Per request at 8,192 tokens.** GQA: 1 GiB. MHA: 4 GiB.
3. **Requests that fit in 50 GB.** GQA: $50 \times 10^9 / 1.074 \times 10^9 = 46$. MHA: 11.
4. **One decode pass at batch 8.** GQA reads $16 \times 10^9 + 8 \times 8192 \times 131{,}072 = 24.6 \times 10^9$ bytes, which takes 12.3 ms. MHA reads $16 \times 10^9 + 8 \times 8192 \times 524{,}288 = 50.4 \times 10^9$ bytes, which takes 25.2 ms.
5. **Tokens per second at batch 8.** GQA: $8 / 0.01229 = 651$. MHA: $8 / 0.02518 = 318$.
6. **At each model's largest batch.** GQA, batch 46: 32.7 ms per pass, 1,407 tokens per second. MHA, batch 11: 31.6 ms per pass, 348 tokens per second. GQA delivers 4.0 times the throughput. That equals the cache ratio here because the cache dominates both capacity and traffic at these batch sizes, as the next paragraph says; with a small batch or short contexts the weights would matter and the ratio would be smaller.
7. **Paging.** A request in the paper's ShareGPT trace averages 161 prompt tokens and 338 output tokens, so 499 tokens. For OPT-13B at 800 KiB per token, reserving 2,048 slots holds 1.68 GB and uses 24.4 percent of it. With 16-token blocks it takes 32 blocks, 512 slots, and uses 97.5 percent. At most 15 slots are ever wasted.

The ratio in step 6 is not luck, but it needs its condition. When the cache dominates both capacity and traffic, throughput scales inversely with the cache bytes per token.

## Limits and open questions

**Read the baselines.** The serving paper's headline is a 2 to 4 times throughput gain over FasterTransformer and Orca [PagedAttention]. In its section 6.1, FasterTransformer has no scheduler, so the authors wrote one with dynamic batching, and Orca was not public, so they built three variants of their own by how much output space it over-reserves: the maximum, a power of two above the true length, and an oracle that knows it, which the paper calls infeasible in practice. The comparison is against reimplementations, on two datasets (ShareGPT and Alpaca). The result is not wrong, but the multiplier is a measurement and not a law. The paper says the gain is larger for longer sequences, larger models and more complex decoding; I found no measurement of the crossover.

**GQA: strong adoption, narrow experiments.** The one controlled experiment is a T5 on summarization, scored with ROUGE, with no from-scratch comparison (section 4). The Llama 3 report gives no ablation. MQA's training instability is one paper's observation on T5-Large. Treat "GQA costs almost nothing" as a widely accepted default, not as a measured law for every model.

**Other layouts: authors' claims.** MLA's 93.3 percent is against a different model; its quality claim ("stronger than MHA") is the DeepSeek authors' ablation in an appendix I did not read. Mistral's "8 times without impacting the model quality" and the CLA result (2 times, 1B and 3B models trained from scratch) are the authors' own. The CLA authors did not test large models, and shared caches may not cut the step time [ScalingBook]. These are architecture decisions made at training time; none can be switched on in a deployed model.

**Quantization.** KIVI's numbers are the authors'. My GPT-2 check shows the direction (keys per channel, values per token) on a tiny model and one text, with modest effect sizes; it is not evidence for 2-bit caches in a 70B model. I opened no measurement of FP8 cache quality on long-context tasks, so I cannot rank the levers. vLLM's default scale of 1.0 means an uncalibrated FP8 cache is a guess, and its own page recommends calibration.

**Prefix caching has limits.** Reuse works at block granularity and needs an identical prefix. The vLLM page says earlier versions did not guarantee collision-free hashes, that the default is now `sha256`, and that a faster non-cryptographic hash raises the theoretical risk of collisions, which in a multi-tenant system could leak private information [vLLMPrefix]. Timing side channels are why the salt exists. My routing simulation uses toy sizes and one skew; real traffic differs.

**Load or recompute is my arithmetic.** It is a first-order comparison without attention FLOPs, staging costs or contention. Measure on your hardware before relying on offload.

**Open.** How small can entries get without losing long-context quality: fewer heads, fewer bits and dropping old entries all shrink the cache, and I opened no measurement that ranks them. Where the cache should live (HBM, host memory, remote storage) depends on link bandwidths that change with hardware. Whether the per-token formula survives new architectures: it assumes every layer stores keys and values for every token, and models with windows, latents or recurrent state need a different formula. `new-architectures-test-time-reasoning` covers some of them.

## In practice

**Read the config, then compute.** Before any capacity talk, open the model's `config.json` and compute bytes per token with the function in section 2. The field that trips people is the head count: `num_key_value_heads`, not `num_attention_heads`. If the field is missing the model is multi-head. Check units (GiB or GB) and the cache dtype, and redo the arithmetic when the model, the precision or the head layout changes.

**Settings this arithmetic sets.** `max_model_len` bounds the longest request: a pool that holds 3 requests at 128K holds about 50 at 8K, so do not set the limit above what the product needs. `gpu_memory_utilization` leaves room for things the engine cannot measure; leave it alone unless the GPU is shared. `kv_cache_memory_bytes` fixes the pool when you want a repeatable size. State the pool in tokens, not requests.

**Metrics to watch.** `vllm:kv_cache_usage_perc` against 100 percent, `vllm:num_preemptions` rising, and the prefix-cache hit counters, measured in tokens. Alert when the hit rate drops after a deploy: that usually means a prompt template change put something volatile near the front.

**Prompt template rule.** Static content first (system prompt, tools, examples), per-request content last. Review any template change for a timestamp, a user id, a request id or a random example order near the top. Add a test that the first $N$ tokens of two requests from the same feature are identical.

**Quantizing the cache.** Turn on an FP8 cache only behind a long-context quality check on your own tasks, with calibrated scales where the engine supports them, and consider leaving sliding-window layers at full precision [vLLMKVQuant].

**A real example.** A team wants 128K context on a self-hosted 70B model. Section 10 shows 40 GiB per request and 3 concurrent requests on four 80 GB GPUs. The options: an FP8 cache (about twice as many), a cheaper model layout, offload of idle sessions to host memory (if the link beats the break-even of section 9), or a product limit on long sessions.

**Code-review points.** A capacity estimate that uses `num_attention_heads` for the cache. A decimal GB mixed with a binary GiB. A load test with one prompt length. A sampling or beam-search feature that copies the prompt instead of sharing it. A cache salt missing in a multi-tenant system.

**Common mistake.** Sizing by requests. The pool is in tokens, and the mix of lengths drifts.

## Explain it back

<details><summary>Prompt: Explain to a colleague what the KV cache is, why it is saved, and how to compute its size for a model.</summary>

A good explanation covers:

- Keys and values of earlier tokens depend only on those tokens and their predecessors, so they never change and are stored instead of recomputed.
- The cache saves recomputation, not reading: every decode step still reads every earlier entry, so attention work is quadratic overall.
- The formula $2 \times \text{layers} \times \text{KV heads} \times \text{head dim} \times \text{bytes}$ and where to find each input in `config.json`, with the Llama 3 8B example (128 KiB per token) and the multi-head trap.
- A check against a source, and the decimal-versus-binary caveat.

</details>

<details><summary>Prompt: Explain why the cache limits both how many requests fit and how fast each pass runs, and where the break-even is.</summary>

A good explanation covers:

- Capacity: memory after weights and overhead, divided by per-request cache; for 8B at 8,192 tokens, 1 GiB per request and 46 requests in 50 GB.
- Speed: each pass reads the weights plus batch × context × bytes per token; break-even at $W/b$ tokens (122,070 for 8B).
- Why large models stay weight-bound longer and small models serving long contexts hit the cache wall first.
- The consequence of a 4 times smaller entry: about 4 times more requests and, when the cache dominates, about 4 times the throughput.

</details>

<details><summary>Prompt: Compare MHA, GQA, MQA and MLA, and say what each costs and what is known about quality.</summary>

A good explanation covers:

- The formulas: $2 n_h d_h l$, $2 n_g d_h l$, $2 d_h l$ and $(d_c + d_h^R) l$, with the DeepSeek-V2 numbers (576 elements per layer; equal to GQA with 2.25 groups).
- GQA's weights barely change (only $W_K$ and $W_V$ shrink, 10 percent of the 8B model) while the cache falls by the group factor and the decode attention's operations per byte rise by it.
- The evidence: a T5 summarization experiment with ROUGE for GQA, MQA's training instability, no ablation in the Llama 3 report, and the MLA claims being the authors' own.
- How windows, cross-layer sharing and quantization fit in, and that the architectural ones are fixed at training time.

</details>

<details><summary>Prompt: Explain how a prefix cache finds its hits, what breaks it, and why routing matters across replicas.</summary>

A good explanation covers:

- Block hashes that chain the parent hash, the block's tokens and extras such as a salt; only full blocks; LRU eviction of freed blocks.
- Why one changed token near the front invalidates every later block, and the rule: volatile content last.
- Why a hit must be a prefix, and the radix tree as the same idea in another structure.
- Round-robin across replicas spreads a prompt over all caches so each evicts it before reuse; affinity routing fixes that but can unbalance load.

</details>

## Interview questions

<details><summary>Question: Derive the per-token KV cache size, and compute it for Llama 3 70B at 128K tokens.</summary>

**Model answer.** Each token stores one key and one value in every layer, so bytes per token are $2 \times \text{layers} \times \text{KV heads} \times \text{head dim} \times \text{bytes per number}$. Llama 3 70B has 80 layers, 8 key-value heads (the config's `num_key_value_heads`, not the 64 query heads) and a head dimension of 128 (8,192 over 64): $2 \times 80 \times 8 \times 128 \times 2 = 327{,}680$ bytes, 320 KiB per token in 16 bits. At 131,072 tokens that is 40 GiB for one request. Check: Databricks lists 0.312 GiB for the 70B model at 1,024 tokens, the same per-token figure.

**Weak answer.** Using the 64 attention heads, which gives 8 times too much, or forgetting the factor 2 for keys and values, or the layers.

**Follow-up: Product wants 128K context on a self-hosted 70B. What breaks first?** The number of concurrent long requests: on four 80 GB GPUs in 16 bits the pool holds 3 such requests after the 141 GB of weights and overhead. The levers are an FP8 cache, more GPUs, a cheaper layout, prefix reuse, offload, or a product cap on long sessions.

</details>

<details><summary>Question: How many concurrent 8K-token requests fit on one 80 GB GPU for an 8B model?</summary>

**Model answer.** Subtract weights and overhead from usable memory to get the pool, then divide by one request's cache. With 16 GB of weights and 50 GB left for the cache (the lecture's budget), the 128 KiB per token of Llama 3 8B makes an 8,192-token request 1 GiB, so 46 fit. With the section 10 bill (92 percent of 80 GB, 4 GB overhead) the pool is 54 GB, 408,478 tokens, and 49 requests. Say it in tokens, about 25,530 blocks of 16: the pool serves any mix of lengths, so a thousand 1,200-token chat turns would fit only about 340. The engine measures the real pool at start-up.

**Weak answer.** Dividing total memory by the weights, or by a per-request number measured at one length. Capacity depends on the product of live requests and their lengths.

**Follow-up: What if the model used multi-head attention?** The entry is 512 KiB, the request is 4 GiB, and only 11 fit in 50 GB.

</details>

<details><summary>Question: Why does GQA shrink the cache but barely change the weights? What does it do to the arithmetic intensity of decode attention?</summary>

**Model answer.** Only keys and values are cached, and GQA reduces the number of key-value heads; 8 groups under 32 query heads make the cache 4 times smaller. The weights barely change because only $W_K$ and $W_V$ shrink: 41.9 million attention weights per layer instead of 67.1 million in the 8B shape, 10 percent of the model in total. For intensity: each cached key and value is read once and used by every query head in its group, so operations per cached byte rise by the group size, 4 here, against about 1 for multi-head attention. That helps but does not make decode attention compute-bound.

**Weak answer.** "GQA makes the model smaller." It makes the cache smaller; the model's weights drop only 10 percent.

**Follow-up: With 8-way tensor parallelism, how is the cache split, and what if the model has fewer key-value heads than GPUs?** Shard along the key-value heads: with 8 heads each GPU holds one. With fewer heads than GPUs, either replicate the heads, which wastes memory, or also shard along the batch, which costs two all-to-alls per attention layer.

</details>

<details><summary>Question: Compare MHA, GQA, MQA and MLA.</summary>

**Model answer.** They differ in what is cached per token and layer. MHA: a key and a value per query head, $2 n_h d_h$. GQA: one key-value head per group of query heads, $2 n_g d_h$. MQA: one head, $2 d_h$, the largest saving but, in the GQA paper's experiments, worse quality and unstable training. MLA: a low-rank latent per token plus a small decoupled positional key, $(d_c + d_h^R)$, 576 per layer for DeepSeek-V2, equal to a GQA with 2.25 groups; the up-projections are absorbed into the query and output matrices, so full keys and values are never built. Evidence: GQA has a T5 summarization experiment plus broad adoption; MLA's quality claim is the authors' own. All are fixed at training time.

**Weak answer.** Listing the names without the cache formulas, or saying MLA "compresses the cache" without saying what is cached and why RoPE needs a separate key.

**Follow-up: Which of these can you turn on in a deployed model?** None of the layouts. Cache quantization and paging are the operator's levers.

</details>

<details><summary>Question: What does PagedAttention solve, and what does it cost?</summary>

**Model answer.** It solves memory waste from contiguous maximum-length reservations: the paper measured only 20.4 to 38.2 percent of cache memory holding token data in earlier systems. It cuts each request's cache into fixed-size blocks mapped by a block table and allocated as the response grows, so waste is at most one partial block (97.5 percent used in the 499-token example against 24.4 percent). The costs: an attention kernel 20 to 26 percent slower in the paper because of block-table lookups, a block size that trades waste against GPU efficiency (16 in the paper), and a block manager with preemption and eviction logic. The gain is net because bigger batches outweigh the kernel cost, mostly for long sequences and larger models.

**Weak answer.** "It pages memory to the CPU." That is swapping, one of the recovery options, not what paging does.

**Follow-up: The pool fills mid-generation. What happens, and when does loading from CPU beat recomputing?** The scheduler preempts requests, most recent first and all blocks at once; vLLM recomputes by default. Loading beats recomputing when the link bandwidth exceeds $b \cdot C / 2P$ times efficiency: about 8 GB/s for the 8B model on an H100 at peak, far less for large models.

</details>

<details><summary>Question: How is a prefix-cache hit detected? Why does a timestamp at the top of the system prompt kill it? You run 40 replicas behind round-robin: what happens to the hit rate?</summary>

**Model answer.** Each full block of tokens is hashed together with the hash of the block before it (and extras such as a LoRA id or salt), so a hash identifies the whole prefix up to that block. A new request hashes its prompt block by block; the hit is the longest run of matches from the start. Only full blocks count, and unused blocks are evicted least recently used first. A timestamp at the top changes the first block's hash and so every later hash: nothing hits, so put volatile content last. With round-robin over 40 replicas each cache sees a small slice of traffic, so a prefix is computed on many replicas and evicted before it is reused: in my toy simulation 4 replicas gave 23 percent against 83 percent with prefix-affinity routing. Affinity costs balance (the busiest replica got 48 percent of requests when one prompt dominated).

**Weak answer.** "Prefix caching stores the whole prompt and matches it exactly." It matches block prefixes, so a shared start is enough, and one early change breaks everything after.

**Follow-up: Is a cache hit visible to other tenants?** It can be, through timing; vLLM offers a per-request cache salt so only requests with the same salt can share blocks.

</details>

<details><summary>Question: When is KV-cache quantization the right lever, and what can go wrong?</summary>

**Model answer.** When the cache dominates memory (long contexts, big batches) and you need more concurrent requests or longer contexts without more GPUs. FP8 halves the bytes and is supported in vLLM and TensorRT LLM. What can go wrong: uncalibrated scales (vLLM's default is 1.0 and it recommends calibration), sliding-window layers being more sensitive, and quality loss that shows only on long-context tasks. Keys have per-channel outliers and values do not, which is why KIVI quantizes keys per channel and values per token to reach 2 bits; my GPT-2 check agrees on the direction. Turn it on behind a long-context quality evaluation on your own tasks, comparing task scores or logits, not only latency.

**Weak answer.** "Always quantize, it is free." The quality cost is workload dependent, and the sources report it only for their benchmarks.

**Follow-up: What else shrinks the entry, and which of those can an operator choose?** Fewer key-value heads, latent attention, local layers and cross-layer sharing are architectural and fixed at training; quantization and paging are operator choices.

</details>

## Check yourself

<details><summary>A model has 24 layers, 16 key-value heads of dimension 64, and 16-bit numbers. How many bytes does one token add to the cache?</summary>Two (key and value) times 24 layers times 16 heads times 64 dimensions times 2 bytes: $2 \times 24 \times 16 \times 64 \times 2 = 98{,}304$ bytes, or 96 KiB.</details>

<details><summary>Two prompts both contain the sentence "The capital of France is Paris." in the middle. Can the server reuse the cache entries for that sentence?</summary>No. A token's key and value depend on all the tokens before it, and a block's hash includes the hash of everything before it. The sentence has different predecessors in the two prompts, so its entries differ. Reuse works for identical prefixes, such as a shared system prompt at the start.</details>

<details><summary>A model with 32 query heads switches from multi-head attention to grouped-query attention with 8 groups. What happens to the cache per token, and to the number of requests that fit?</summary>The cache per token falls by a factor of 4, since only 8 of the 32 key-value heads remain. The number of requests that fit in a fixed cache budget rises by about 4, because each request needs a quarter of the memory.</details>

<details><summary>A request ends at 499 tokens. What fraction of a 2,048-slot reservation holds data, and how many slots can paging with 16-token blocks waste?</summary>$499 / 2048 = 24.4$ percent holds data. With 16-token blocks, only the last block can be partly empty, so at most 15 slots are wasted per request.</details>

<details><summary>You double the context length of every request while keeping the same memory. What happens to the number of concurrent requests and to the time of a decode pass?</summary>Each request's cache doubles, so about half as many requests fit. The cache traffic per request in a pass also doubles, so each pass reads more bytes and takes longer, unless the batch shrinks to compensate.</details>

## References
