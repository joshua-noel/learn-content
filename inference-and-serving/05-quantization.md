---
format: 2
course: inference-and-serving
order: 5
slug: quantization
title: Quantization
promise: Compute what lower-precision weights, activations and caches save in memory and time, explain how outliers, GPTQ and AWQ shape the quality loss, choose a format for a workload, and test a quantized model before it ships.
visibility: public
video: false
minutes: 58
objectives:
  - Quantize a set of weights to a given bit width with a scale and zero point, and compute the rounding error, the bits per weight and the model size.
  - Explain why weight-only quantization speeds up small-batch decode but not large-batch or prefill work, and why W8A8 or FP8 arithmetic can speed those up.
  - Explain activation outliers, and how per-token scaling, LLM.int8 and SmoothQuant deal with them.
  - Derive the GPTQ update for two columns, and explain what AWQ's scaling does.
  - Choose a format for a hardware and workload, and design an evaluation gate with a sample size.
prerequisites: [prefill-and-decode, kv-cache-and-gqa]
sources:
  - { id: GPTQ, title: "GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers (arXiv v2)", url: "https://arxiv.org/abs/2210.17323", used_for: "sections 3, 5 and 8 (layer-wise problem, Algorithm 1, three engineering changes, Tables 3 and 6, group-size overhead, ethics statement)" }
  - { id: OBQ, title: "Optimal Brain Compression: A Framework for Accurate Post-Training Quantization and Pruning (Frantar and Alistarh, arXiv 2208.11580 v2; the OBQ method)", url: "https://arxiv.org/abs/2208.11580", used_for: "the Optimal Brain Surgeon update that GPTQ builds on" }
  - { id: AWQ, title: "AWQ: Activation-aware Weight Quantization for On-Device LLM Compression and Acceleration", url: "https://arxiv.org/abs/2306.00978v6", used_for: "arXiv v6 (25 Apr 2026): sections 1 to 3 (salient weights, scaling, search over alpha, Tables 1 to 4), Table 8 (MBPP and GSM8K), TinyChat speedups" }
  - { id: LLMint8, title: "LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale (arXiv 2208.07339 v2, 10 Nov 2022)", url: "https://arxiv.org/abs/2208.07339", used_for: "abstract, sections 1 to 4 (vector-wise quantization, mixed-precision decomposition, outlier statistics, threshold 6.0, runtime remarks)" }
  - { id: SmoothQuant, title: "SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models (arXiv 2211.10438 v7, 29 Mar 2024)", url: "https://arxiv.org/abs/2211.10438", used_for: "abstract and sections 3 to 4 (outlier patterns, Table 1, smoothing equation, migration strength, the authors' speedups)" }
  - { id: FP8, title: "FP8 Formats for Deep Learning (arXiv 2209.05433 v2, 29 Sep 2022)", url: "https://arxiv.org/abs/2209.05433", used_for: "Table 1 (E4M3 and E5M2), Table 5 (post-training quantization against int8), section 4.3 (per-tensor scaling)" }
  - { id: OCPMX, title: "OCP Microscaling Formats (MX) Specification, Version 1.0 (Sep 2023)", url: "https://www.opencompute.org/documents/ocp-microscaling-formats-mx-v1-0-spec-final-pdf", used_for: "sections 5.1 to 5.3: block size 32, shared scale, MXFP8, MXFP6, MXFP4, E2M1 values (a version 1.1 dated 9 Oct 2026 exists and was not read)" }
  - { id: NVFP4, title: "Introducing NVFP4 for Efficient and Accurate Low-Precision Inference (NVIDIA Technical Blog, 24 Jun 2025, modified Jan 2026)", url: "https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference/", used_for: "NVFP4 layout (16-value blocks, E4M3 scale, FP32 per-tensor scale, 4.5 bits per value) and the vendor's accuracy claim" }
  - { id: Nagel, title: "A White Paper on Neural Network Quantization (Nagel et al., arXiv 2106.08295 v1)", url: "https://arxiv.org/abs/2106.08295", used_for: "symmetric against asymmetric, per-tensor against per-channel, post-training quantization against quantization-aware training" }
  - { id: LLaMA3Q, title: "An Empirical Study of LLaMA3 Quantization: From LLMs to MLLMs (arXiv 2404.14047 v3, 13 Jan 2025)", url: "https://arxiv.org/abs/2404.14047", used_for: "Table 1: LLaMA3-8B perplexity for RTN, GPTQ, AWQ and SmoothQuant at several bit widths" }
  - { id: KIVI, title: "KIVI: A Tuning-Free Asymmetric 2bit Quantization for KV Cache (arXiv 2402.02750 v2, ICML 2024)", url: "https://arxiv.org/abs/2402.02750", used_for: "abstract: keys per channel, values per token, the authors' memory and throughput figures" }
  - { id: ScalingBook, title: "How To Scale Your Model, Part 7: All About Transformer Inference (Google DeepMind, 4 Feb 2025)", url: "https://jax-ml.github.io/scaling-book/inference/", used_for: "critical batch size with quantized weights and activations" }
  - { id: H100, title: "NVIDIA H100 Tensor Core GPU product page (read 25 Nov 2026)", url: "https://www.nvidia.com/en-us/data-center/h100/", used_for: "H100 SXM memory bandwidth and peak arithmetic (listed with sparsity; dense is half)" }
  - { id: LlamaCpp, title: "llama.cpp, tools/quantize README (commit 30ec35a, 23 Nov 2026)", url: "https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md", used_for: "bits per weight, prompt-processing and generation speeds for Llama-3.1-8B in F16 and quantized forms" }
  - { id: Miller, title: "Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations (Miller, arXiv 2411.00640, Nov 2024)", url: "https://arxiv.org/abs/2411.00640", used_for: "standard errors, paired differences, and the sample-size formula" }
  - { id: DeepSeekV3, title: "DeepSeek-V3 Technical Report (arXiv 2412.19437 v2)", url: "https://arxiv.org/abs/2412.19437", used_for: "tile-wise and block-wise FP8 scaling in its training framework" }
  - { id: TensorRT, title: "NVIDIA TensorRT LLM documentation, Quantization page", url: "https://nvidia.github.io/TensorRT-LLM/features/quantization.html", used_for: "docs read 25 Nov 2026 (version shown on 23 Nov was 1.4.0rc4): recipes FP4, FP8 variants, W4A16 and W4A8 with GPTQ and AWQ, FP8 and NVFP4 KV cache; default backend support on Blackwell and Hopper" }
  - { id: vLLM, title: "vLLM documentation (stable), quantization pages", url: "https://docs.vllm.ai/en/stable/features/quantization/", used_for: "read 25 Nov 2026: supported formats; FP8 W8A8 page (https://docs.vllm.ai/en/stable/features/quantization/llm_compressor/fp8/, updated 24 Sep 2026: FP8_DYNAMIC recipe, accuracy example, hardware); quantized KV cache page (.../features/quantization/quantized_kvcache/)" }
checked: 2026-11-25
---
## In brief

Imagine measuring a room with a ruler marked in millimeters. Now imagine a ruler marked only every ten centimeters. You can still measure the room. Each reading is off by a few centimeters, but the ruler is far smaller and cheaper, and you can carry many more of them.

A language model is mostly a huge table of numbers called weights. Each is normally stored with high precision, like the millimeter ruler. **Quantization** stores each one with fewer bits, like the coarse ruler. At 4 bits the table is about four times smaller. A generating model spends most of its time fetching that table from memory, so a smaller table means faster answers from the same machine, and room on it for more users.

The craft is keeping the small errors from adding up to a worse model. Three ideas matter. First, choose the marks to fit the numbers: give each small bunch of weights its own ruler, so one giant number does not stretch the scale for its neighbors. Second, protect what matters: a few weights act on signals that are always large, so their errors are amplified, and methods that look at sample data decide where the rounding error may land. Third, decide what to shrink. The weights are the easy part. The values flowing between layers, called activations, have a few huge channels that break a coarse ruler, and the cache of keys and values grows with every conversation. Shrinking the activations is harder, but it lets the arithmetic itself run in a smaller format.

Where the analogy breaks: a ruler's errors are independent and visible. A model's errors interact, and the loss often hides in tasks that a simple test does not cover. Also, the speed gain is not a fixed fraction of the size gain. Shrinking only the stored weights speeds up a pass that waits on memory and does almost nothing for one that waits on arithmetic. Shrinking the arithmetic as well can help in that second case, if the hardware has a faster low-precision path.

## 1. Fewer bytes, faster passes

Lecture 1 gave the decode time as the bytes read divided by the memory bandwidth: 16 GB at 2 TB/s is 8 ms. If the same weights take 4.16 GB, the read takes 2.08 ms. That is a ceiling of 3.85 times faster, and real systems fall short of it because of other work. Quantization also frees memory. The GPTQ paper notes that GPT-3's 175 billion parameters occupy 326 GiB in 16-bit form, more than any single GPU holds. For OPT-175B, a model of the same size, it reports that 3-bit weights bring the model to about 63 GB, with the embeddings and output layer still in 16 bits. With about 9 GB of cached keys and values for 2,048 tokens, that fits on one 80 GB GPU [GPTQ].

![[diagram: 05-bytes-and-knee | With 4-bit weights the flat part of the time curve is lower and ends sooner. Beyond 150 tokens per pass, the 16-bit and 4-bit lines are the same.]]

The figure shows the ideal speedup for weight-only quantization: large while the pass waits on memory, gone once arithmetic is the limit. Section 7 shows that this is a statement about weights, not about quantization in general.

Two scope notes. This lecture owns inference-time quantization: formats, calibration and what to measure before shipping. QLoRA's 4-bit storage of frozen weights during fine-tuning is taught in `training-and-fine-tuning` lecture 6. And every method here is **post-training quantization** (PTQ): round a trained model using at most a small calibration set. The alternative, **quantization-aware training**, simulates the rounding during training; the white paper on quantization says it costs more training time, labeled data and hyperparameter search than PTQ, which needs no retraining or labeled data [Nagel].

## 2. Quantizing one number

Take a set of weights. Find the smallest and the largest. Divide that range into $2^b - 1$ equal steps, where $b$ is the bit width. The step size is the **scale**. The **zero point** is the integer that stands for the value 0. Each weight becomes an integer: divide by the scale, round to the nearest integer, add the zero point, and clip to the range. To use it, subtract the zero point and multiply by the scale, a step called **dequantization**.

![[diagram: 05-quantization-grid | Sixteen grid levels set by the range of the weights. Each weight moves to the nearest level, and no weight moves more than half a step.]]

The error of any one weight is at most half a step. The step depends on the range. That is the trouble: one large weight widens the range and coarsens the grid for everyone. Here is the whole procedure on eight weights, in code that you can run:

```python
import numpy as np

w = np.array([0.12, -0.35, 0.08, 0.91, -0.05, 0.22, -0.60, 0.31])

def quantize(w, bits):                       # asymmetric min-max grid, one scale and one zero point
    scale = (w.max() - w.min()) / (2**bits - 1)
    zero = round(-w.min() / scale)
    q = np.clip(np.round(w / scale) + zero, 0, 2**bits - 1).astype(int)
    return q, scale, zero, (q - zero) * scale

q, scale, zero, deq = quantize(w, 4)
print("scale", round(scale, 4), "zero point", zero, "integers", q)
print("dequantized", deq.round(3), "errors", (deq - w).round(3))
print("largest error", abs(deq - w).max().round(4), "half a step", round(scale / 2, 4), "rmse", np.sqrt(np.mean((deq - w) ** 2)).round(4))

halves = [quantize(w[:4], 4), quantize(w[4:], 4)]       # two groups of four, each with its own grid
deq2 = np.concatenate([h[3] for h in halves])
print("group scales", [round(float(h[1]), 4) for h in halves], "rmse", np.sqrt(np.mean((deq2 - w) ** 2)).round(4))
```

```
scale 0.1007 zero point 6 integers [ 7  3  7 15  6  8  0  9]
dequantized [ 0.101 -0.302  0.101  0.906  0.     0.201 -0.604  0.302] errors [-0.019  0.048  0.021 -0.004  0.05  -0.019 -0.004 -0.008]
largest error 0.05 half a step 0.0503 rmse 0.0275
group scales [0.084, 0.0607] rmse 0.0174
```

The range is $0.91 - (-0.60) = 1.51$, so the scale is $1.51/15 = 0.1007$ and the zero point is $\text{round}(0.60/0.1007) = 6$. The largest error is 0.050, just under half a step (0.0503). Splitting the eight weights into two groups of four, each with its own grid, lowers the root-mean-square error from 0.0275 to 0.0174, a 37 percent reduction.

A grid can be **asymmetric**, with a zero point and a range from the minimum to the maximum, as above. Or it can be **symmetric**: the range is $\pm$ the largest absolute value, the zero point is 0, and no zero point needs to be stored. The white paper explains why symmetric is cheaper in hardware: when both operands of a multiplication are asymmetric, expanding the product gives four terms, and one of them depends on the input data and must be computed for every batch. The common practice it describes is symmetric weights and asymmetric activations, which avoids that term [Nagel]. Section 3 measures what each choice costs in accuracy.

## 3. Granularity: tensor, channel, group

A scale can be shared by a whole matrix (**per tensor**), by each output channel (**per channel**), or by each run of consecutive weights (**per group**). Finer sharing limits the damage from an outlier, because it only coarsens its own group. The paper on GPTQ shows that finer groups help, and that they cost bits, since the scales must be stored too. For group size 128 the overhead is about 0.15 extra bits per weight, and for 1,024 about 0.02 [GPTQ].

![[diagram: 05-group-scales | The same eight weights quantized with one scale, and with one scale per group of four. The groups track their own ranges, so the error falls.]]

If each group of 128 stores a 16-bit scale and a 4-bit zero point, that is 20 extra bits per 128 weights, so a "4-bit" model costs $4 + 20/128 = 4.16$ bits per weight in practice. For 8 billion weights that is 4.16 GB, not 4.0. This is one layout. Symmetric schemes store no zero point, and other formats use nested scales (section 6). A second small experiment shows the cost of one outlier. Take a row of 128 weights with standard deviation 0.02, set one weight to 0.5, quantize to 4 bits with one grid per group:

```python
def grid(w, bits):                                   # one asymmetric min-max grid for the whole segment
    lo, hi = w.min(), w.max()
    scale = (hi - lo) / (2**bits - 1); return scale, np.round(-lo / scale)

def group_rmse(row, g, bits=4):
    out = np.empty_like(row)
    for i in range(0, len(row), g):
        seg = row[i:i+g]; s, z = grid(seg, bits)
        out[i:i+g] = (np.clip(np.round(seg / s) + z, 0, 2**bits - 1) - z) * s
    return np.sqrt(np.mean((row - out) ** 2))

rng = np.random.default_rng(0)
row = rng.normal(0, 0.02, 128); row[5] = 0.5         # one outlier weight
for g in (128, 32, 8):
    print(g, round(group_rmse(row, g), 4), "bits per weight with a 16-bit scale and 4-bit zero point:", 4 + 20 / g)
```

```
128 0.0105 bits per weight with a 16-bit scale and 4-bit zero point: 4.15625
32 0.0056 bits per weight with a 16-bit scale and 4-bit zero point: 4.625
8 0.0025 bits per weight with a 16-bit scale and 4-bit zero point: 6.5
```

Smaller groups cut the error fourfold from 128 to 8, but at group size 8 the overhead is $20/8 = 2.5$ extra bits per weight, which turns a 4-bit model into 6.5 bits. The GPTQ paper's choices of 128 or 1,024, and its 3-bit result with group size 1,024 at 0.02 extra bits, sit at different points on this curve [GPTQ].

Now the same questions on a real model. The next block loads GPT-2 small (124 million parameters, `transformers` 5.24, from the local Hugging Face cache). **These GPT-2 experiments are my own.** They use fake quantization: values are rounded to the grid and multiplied back in float32, so the error is the grid's error, but nothing runs faster. The text is the docstrings of the Python standard library, so any Python install has the same words; it is not WikiText2, and its perplexities do not compare with any paper's. Even windows of 256 tokens calibrate, odd windows evaluate. Run this lecture's code blocks in one session, in order.

```python
import math, torch
from transformers import AutoTokenizer, AutoModelForCausalLM

tok = AutoTokenizer.from_pretrained("gpt2")                      # GPT-2 small, 124M parameters, from the local Hugging Face cache
model = AutoModelForCausalLM.from_pretrained("gpt2").eval()

import importlib, inspect                                       # text any Python install has: standard-library docstrings
MODULES = ["argparse", "bisect", "collections", "csv", "datetime", "decimal", "difflib", "fractions", "functools", "heapq",
           "itertools", "json", "logging", "math", "operator", "os", "pathlib", "random", "re", "shutil", "statistics",
           "string", "subprocess", "textwrap", "threading", "time", "unittest", "urllib.request", "zipfile"]
parts = []
for typ in (str, bytes, list, dict, set, tuple, int, float, bytearray, frozenset):
    for name, f in sorted(vars(typ).items()):
        d = getattr(f, "__doc__", None)
        if d and not name.startswith("__"): parts.append(inspect.cleandoc(d))
parts += [inspect.cleandoc(importlib.import_module(m).__doc__) for m in MODULES if importlib.import_module(m).__doc__]
ids = tok("\n\n".join(parts), return_tensors="pt").input_ids[0]
win = ids[: len(ids) // 256 * 256].view(-1, 256)                 # windows of 256 tokens
cal, ev = win[0::2], win[1::2]                                   # even windows calibrate, odd windows evaluate

@torch.no_grad()
def token_nll(batch):                                            # per-token negative log likelihood, (windows, 255)
    logits = model(batch).logits[:, :-1]
    return torch.nn.functional.cross_entropy(logits.transpose(1, 2), batch[:, 1:], reduction="none")

base = token_nll(ev)
print("tokens", len(ids), "calibration windows", len(cal), "evaluation windows", len(ev), "baseline perplexity", round(math.exp(base.mean().item()), 2))

# granularity and symmetry on one real weight matrix (layer 5, first MLP matrix, stored as (in, out)) and its real inputs
store = {}
h1 = model.transformer.h[5].mlp.c_fc.register_forward_pre_hook(lambda m, a: store.__setitem__("x", a[0].detach()))
h2 = model.transformer.h[5].mlp.c_proj.register_forward_pre_hook(lambda m, a: store.__setitem__("gelu", a[0].detach()))
with torch.no_grad(): model(cal[:8])
h1.remove(); h2.remove()

def asym(x, bits, dims):
    lo, hi = x.amin(dims, keepdim=True), x.amax(dims, keepdim=True)
    s = (hi - lo).clamp_min(1e-9) / (2**bits - 1); z = torch.round(-lo / s)
    return (torch.clamp(torch.round(x / s) + z, 0, 2**bits - 1) - z) * s
def sym(x, bits, dims):
    q = 2 ** (bits - 1) - 1; s = x.abs().amax(dims, keepdim=True).clamp_min(1e-9) / q
    return torch.round(x / s).clamp(-q, q) * s
def grouped(fn, w, bits, g):                                     # one grid per g input channels of one output column
    din, dout = w.shape
    return fn(w.t().reshape(dout, din // g, g), bits, (-1,)).reshape(dout, din).t()

Wg, Xg = model.transformer.h[5].mlp.c_fc.weight.data, store["x"].reshape(-1, 768)
print("4-bit weights: relative error of the layer output")
for name, Q in (("per tensor, asymmetric", asym(Wg, 4, (0, 1))), ("per tensor, symmetric", sym(Wg, 4, (0, 1))),
                ("per output channel, asymmetric", asym(Wg, 4, (0,))), ("per output channel, symmetric", sym(Wg, 4, (0,))),
                ("groups of 128, asymmetric", grouped(asym, Wg, 4, 128)), ("groups of 128, symmetric", grouped(sym, Wg, 4, 128)),
                ("groups of 32, asymmetric", grouped(asym, Wg, 4, 32))):
    print(f"  {name:32s} {((Xg @ Wg - Xg @ Q).norm() / (Xg @ Wg).norm()).item():.4f}")
A = store["gelu"].reshape(-1, 3072)
print(f"input of the second MLP matrix (after GELU), one-sided: min {A.min():.3f}, max {A.max():.1f}")
for bits in (8, 4):
    print(f"  {bits}-bit per tensor: asymmetric error {((A - asym(A, bits, (0, 1))).norm() / A.norm()).item():.4f}, symmetric {((A - sym(A, bits, (0, 1))).norm() / A.norm()).item():.4f}")
```

```
tokens 21425 calibration windows 42 evaluation windows 41 baseline perplexity 20.1
4-bit weights: relative error of the layer output
  per tensor, asymmetric           0.3636
  per tensor, symmetric            0.4210
  per output channel, asymmetric   0.0743
  per output channel, symmetric    0.0846
  groups of 128, asymmetric        0.0611
  groups of 128, symmetric         0.0708
  groups of 32, asymmetric         0.0486
input of the second MLP matrix (after GELU), one-sided: min -0.170, max 4.5
  8-bit per tensor: asymmetric error 0.0293, symmetric 0.0614
  4-bit per tensor: asymmetric error 0.6072, symmetric 0.6974
```

On this one matrix, one grid per tensor at 4 bits gives a 36 percent error in the layer's output. One grid per output channel brings it to 7.4 percent, groups of 128 to 6.1 percent, and groups of 32 to 4.9 percent. Asymmetric beats symmetric in every row, by 12 to 16 percent of the error. For the activations after the GELU function, which are almost all positive, a symmetric 8-bit grid doubles the error (0.0614 against 0.0293), because half of its levels cover negative values that barely occur.

## 4. What gets quantized

The weights are not the only numbers. There are also the activations, the values flowing between layers, and the KV cache. The notation **W8A8** means weights and activations are both 8-bit; **W4A16** means 4-bit weights and 16-bit activations [AWQ]. A weight-only scheme keeps the arithmetic in 16 bits and dequantizes each weight on the fly. TensorRT LLM lists FP8 and FP4 formats, W4A16 and W4A8 recipes built on GPTQ and AWQ, and FP8 and NVFP4 KV caches [TensorRT]; vLLM lists FP8, INT8, INT4, GPTQ, AWQ and GGUF [vLLM].

The three kinds of number behave differently. **Weights** are fixed and read once per pass, and rounding them is the easiest case [SmoothQuant]. **Activations** change on every token, so their scales are measured on calibration data (static) or computed on the fly (dynamic), and they contain outliers (section 5). **The KV cache** grows with batch and context, and weight-only quantization does not touch it (section 11).

## 5. Activation outliers

The SmoothQuant paper lists three observations about a layer that quantizes badly. The scale of the outliers in the activations is about 100 times larger than most values. With one scale for the whole tensor, the largest value sets the step, and the effective number of levels of a channel whose largest value is $m_i$, in a tensor whose largest value is $m$, is $2^8 \cdot m_i / m$. For ordinary channels that is only 2 or 3 levels. And the outliers persist in fixed channels: if a channel has an outlier, it appears in all tokens [SmoothQuant].

LLM.int8() measured this on OPT models. Large features, up to 20 times larger than others, first appear in about 25 percent of layers, and at around 6.7 billion parameters a phase shift occurs: all layers and 75 percent of sequence positions are affected. At that scale the outliers are concentrated in 6 feature dimensions, about 0.1 percent of the input features, and setting them to zero degrades perplexity by 600 to 1,000 percent. Removing the same number of random features changes perplexity by about 0.1 percent [LLMint8]. So the outliers cannot be clipped. They must be represented.

LLM.int8() does two things. It uses **vector-wise** quantization: one scale per row of activations and one per column of weights, so each inner product has its own normalization. And it uses **mixed-precision decomposition**: feature dimensions with any value above a threshold of 6.0 are multiplied in 16 bits, and the rest in 8 bits. For models up to 13 billion parameters no more than 7 dimensions were outliers, so more than 99.9 percent of values are multiplied in 8 bits [LLMint8]. The authors report that the quantization overhead can slow inference for models below 6.7 billion parameters, and that the method runs about twice as fast for matrix multiplications of the size found in 175-billion-parameter models [LLMint8].

**SmoothQuant** moves the difficulty instead of isolating it. For a linear layer $Y = XW$, divide each input channel $j$ of the activations by a factor $s_j$ and multiply the matching row of the weights by it. The product is unchanged:

$$Y = (X\,\text{diag}(s)^{-1})\,(\text{diag}(s)\,W), \qquad s_j = \frac{\max|X_j|^{\alpha}}{\max|W_j|^{1-\alpha}}.$$

Here $X_j$ is channel $j$ of the activations, $W_j$ is row $j$ of the weights, and $\alpha$ is the **migration strength**, the share of the difficulty moved to the weights: 0.5 for OPT and BLOOM, 0.75 for GLM-130B. The factors are computed offline from calibration samples and folded into the preceding LayerNorm, so nothing extra runs at inference [SmoothQuant]. Their Table 1 shows the stakes: for OPT-6.7B the 16-bit average accuracy on four tasks is 64.9 percent; with INT8 per-tensor activations it is 39.9 percent, per-token 42.5 percent, and per-channel 64.8 percent. Per-channel scaling works but has no efficient integer kernel, which is why the smoothing factor is applied to the weights instead. The authors report up to 1.56 times speedup and 2 times memory reduction with negligible accuracy loss; those are their figures.

A synthetic layer shows the mechanism. It has 256 input channels, and three channels are 20 times larger than the rest. The error is the relative error of the layer output:

```python
rng = np.random.default_rng(0)
W = rng.normal(size=(64, 256)) * 0.02                                                        # 64 outputs, 256 input channels
X = (np.eye(256) + rng.normal(size=(256, 256)) / 16) @ rng.normal(size=(256, 1024))          # 256 channels x 1,024 tokens
X[rng.choice(256, 3, replace=False)] *= 20                                                   # three outlier channels
Y = W @ X
rel = lambda Yh: np.linalg.norm(Y - Yh) / np.linalg.norm(Y)

def sym_np(a, axis):                                   # symmetric int8, one scale per slice along `axis` (None: one for all)
    s = np.abs(a).max(axis=axis, keepdims=True) / 127
    return np.round(a / s).clip(-127, 127) * s

Wq = sym_np(W, 1)                                      # int8 weights, one scale per output row
print("weights only (W8A16):                     ", round(rel(Wq @ X), 4))
print("per-tensor activations:                   ", round(rel(Wq @ sym_np(X, None)), 4))
print("per-token activations:                    ", round(rel(Wq @ sym_np(X, 0)), 4))
print("per-channel activations (no int8 kernel): ", round(rel(Wq @ sym_np(X, 1)), 4))
s = (np.abs(X).max(1) ** 0.5) / (np.abs(W).max(0) ** 0.5)          # SmoothQuant, a = 0.5: s_j = max|X_j|^a / max|W_j|^(1-a)
print("SmoothQuant a=0.5, per-tensor activations:", round(rel(sym_np(W * s, 1) @ sym_np(X / s[:, None], None)), 4))
out = np.abs(X).max(1) > 6.0                           # LLM.int8 style: channels with any |x| > 6 stay in 16 bits
y = Wq[:, ~out] @ sym_np(X[~out], 0) + W[:, out] @ X[out]
print("LLM.int8-style decomposition:             ", round(rel(y), 4), f"({out.sum()} of 256 channels in 16 bits)")
print("levels left to the median channel under one per-tensor scale:", round(float(np.median(2**8 * np.abs(X).max(1) / np.abs(X).max())), 1), "of 256")
```

```
weights only (W8A16):                      0.007
per-tensor activations:                    0.0694
per-token activations:                     0.0276
per-channel activations (no int8 kernel):  0.0106
SmoothQuant a=0.5, per-tensor activations: 0.0179
LLM.int8-style decomposition:              0.004 (9 of 256 channels in 16 bits)
levels left to the median channel under one per-tensor scale: 11.9 of 256
```

![[diagram: 05-outlier-channels | Largest input value per channel in the synthetic layer, before and after smoothing. Three outlier channels (accent color) set the scale for all 256 channels until the smoothing factor divides them down.]]

Quantizing the weights alone costs an error of 0.007. One scale for the activations raises it tenfold, to 0.069, because the median channel gets only 12 of 256 levels. Per-token scales help (0.028) but cannot see that the problem is in channels. Smoothing brings the per-tensor error to 0.018, and the mixed-precision split to 0.004, at the price of a more complex kernel. This is a toy with the outliers put there on purpose.

Does a real model look like this? GPT-2 small is far below the 6.7 billion parameters where LLM.int8() saw channel outliers emerge, so I expected little. The next block measures the input ranges, then runs fake W8A8 on all 48 matrices of GPT-2 in several variants. It also applies per-tensor quantization to one kind of matrix at a time.

```python
blocks = model.transformer.h
layers = {f"h{i}.{n}": m for i, b in enumerate(blocks)                      # the 48 matrices of GPT-2's 12 blocks (weights stored as (in, out))
          for n, m in (("attn.c_attn", b.attn.c_attn), ("attn.c_proj", b.attn.c_proj), ("mlp.c_fc", b.mlp.c_fc), ("mlp.c_proj", b.mlp.c_proj))}

chan_max, tok_max, keep = {}, {}, {}                                         # largest |input| per channel, and per token, on the calibration windows
def watch(name):
    def hook(m, a):
        x = a[0].abs(); chan_max[name] = torch.maximum(chan_max.get(name, x.amax((0, 1))), x.amax((0, 1)))
        tok_max.setdefault(name, []).append(x.amax(-1))
        if name == "h2.mlp.c_proj": keep[name] = x                          # keep one matrix's whole input to see where its outliers sit
    return hook
hs = [m.register_forward_pre_hook(watch(k)) for k, m in layers.items()]
with torch.no_grad(): model(cal)
for h in hs: h.remove()
r = [(chan_max[k].max() / chan_max[k].median()).item() for k in layers if k.endswith(("c_attn", "c_fc"))]
print(f"input channels after a LayerNorm: largest channel / median channel from {min(r):.1f} to {max(r):.1f} over 24 matrices")
for i in (2, 5, 11):
    t = torch.cat(tok_max[f"h{i}.mlp.c_proj"])                             # (windows, 256): largest |value| of each token
    print(f"layer {i:2d}, input of the second MLP matrix: tensor max {t.max():5.1f}; median token max: first position {t[:, 0].median():5.1f}, other positions {t[:, 1:].median():4.2f}")
x = keep["h2.mlp.c_proj"]                                                   # (windows, 256, 3072)
ch = x.amax((0, 1)); top = ch.topk(3)
print(f"layer 2: the three largest channels are {top.indices.tolist()} with maxima {[round(v, 1) for v in top.values.tolist()]}, median channel maximum {ch.median():.2f}; "
      f"at the first position they reach {[round(x[:, 0].amax(0)[i].item(), 1) for i in top.indices]}; later positions with any value above 10: {int((x[:, 1:].amax(-1) > 10).sum())} of {x[:, 1:].shape[0] * x[:, 1:].shape[1]}")

class Q(torch.nn.Module):                                                   # a GPT-2 Conv1D with fake-quantized weights and input
    def __init__(self, conv, name, wmode, amode, smooth=None):
        super().__init__(); self.nf, self.bias, w, self.s = conv.nf, conv.bias, conv.weight.data, None
        if smooth is not None:                                              # SmoothQuant: s_j = max|X_j|^a / max|W_j|^(1-a)
            self.s = (chan_max[name] ** smooth / w.abs().amax(1).clamp_min(1e-9) ** (1 - smooth)).clamp_min(1e-5)
            w = w * self.s[:, None]                                         # x / s and w * s give the same product
        self.w = {"fp": lambda: w, "w8": lambda: sym(w, 8, (0,)), "w4": lambda: grouped(asym, w, 4, 128)}[wmode]()
        self.amode = amode; self.top = (chan_max[name] / (1 if self.s is None else self.s)).max()
    def forward(self, x):
        if self.s is not None: x = x / self.s
        step = self.top / 127
        x = {"fp": lambda: x, "tensor": lambda: torch.round(x / step).clamp(-127, 127) * step,      # one fixed scale from calibration
             "token": lambda: sym(x, 8, (2,)), "channel": lambda: sym(x, 8, (0, 1))}[self.amode]()   # one scale per token / per channel
        return torch.addmm(self.bias, x.reshape(-1, x.size(-1)), self.w).view(*x.shape[:-1], self.nf)

def qnll(wmode, amode, smooth=None, only=None, smooth_only=("c_attn", "c_fc")):
    saved = []
    for k, conv in layers.items():
        if only and not k.endswith(only): continue
        blk, rest = k.split(".", 1); sub, attr = rest.split("."); mod = getattr(blocks[int(blk[1:])], sub)
        saved.append((mod, attr, getattr(mod, attr)))
        setattr(mod, attr, Q(conv, k, wmode, amode, smooth if attr in smooth_only else None))
    out = token_nll(ev)
    for mod, attr, orig in saved: setattr(mod, attr, orig)
    return out

ppl = lambda t: math.exp(t.mean().item())
print("\nperplexity on the 41 evaluation windows (fake quantization of all 48 matrices; lower is better)")
print(f"  {'16-bit baseline (float32 here)':46s} {ppl(base):6.2f}")
for label, args in [("W8A16, int8 weights per output channel", ("w8", "fp")), ("W4A16, groups of 128", ("w4", "fp")),
                    ("W8A8, per-tensor activations", ("w8", "tensor")), ("W8A8, per-token activations", ("w8", "token")),
                    ("W8A8, per-channel activations (no kernel)", ("w8", "channel")), ("W8A8, per-tensor + SmoothQuant a=0.5", ("w8", "tensor", 0.5))]:
    print(f"  {label:46s} {ppl(qnll(*args)):6.2f}")
print("per-tensor W8A8 on one kind of matrix at a time:")
for kind in ("attn.c_attn", "attn.c_proj", "mlp.c_fc", "mlp.c_proj"):
    print(f"  {kind:12s} {ppl(qnll('w8', 'tensor', only=kind)):6.2f}")
```

```
input channels after a LayerNorm: largest channel / median channel from 1.9 to 30.3 over 24 matrices
layer  2, input of the second MLP matrix: tensor max  62.9; median token max: first position  62.7, other positions 2.02
layer  5, input of the second MLP matrix: tensor max   5.0; median token max: first position   2.4, other positions 2.30
layer 11, input of the second MLP matrix: tensor max  53.8; median token max: first position   2.4, other positions 3.70
layer 2: the three largest channels are [666, 1825, 3034] with maxima [62.9, 58.9, 19.9], median channel maximum 1.19; at the first position they reach [62.9, 58.9, 19.9]; later positions with any value above 10: 0 of 10710

perplexity on the 41 evaluation windows (fake quantization of all 48 matrices; lower is better)
  16-bit baseline (float32 here)                  20.10
  W8A16, int8 weights per output channel          20.03
  W4A16, groups of 128                            20.60
  W8A8, per-tensor activations                    29.26
  W8A8, per-token activations                     20.11
  W8A8, per-channel activations (no kernel)       20.03
  W8A8, per-tensor + SmoothQuant a=0.5            27.78
per-tensor W8A8 on one kind of matrix at a time:
  attn.c_attn   20.00
  attn.c_proj   20.13
  mlp.c_fc      20.62
  mlp.c_proj    27.35
```

The result differs from the story in the papers, and that is the lesson. The channels after a LayerNorm do vary (the largest is 1.9 to 30 times the median), but quantizing those matrices per tensor costs almost nothing (20.00 and 20.62 against 20.10). The damage, from 20.10 to 29.26, comes from the input of the second MLP matrix, and the printed lines show where it sits. In layer 2 the three largest channels (666, 1825 and 3034) reach 62.9, 58.9 and 19.9, against a median channel maximum of 1.19, and only at the first position of each window; no later position has a value above 10. The large values are a few channels of one token, and they set the scale for the whole tensor. This test cannot separate channel from token: per-token and per-channel scales both fix it (20.11 and 20.03). SmoothQuant barely helps (27.78): that input comes out of a GELU, not a LayerNorm, so there is nothing to fold a smoothing factor into and my run did not smooth it. Where the outliers sit, and which matrices can be smoothed, depend on the model and the layer, and decide which scheme works. Look at the ranges first.

## 6. Number formats: INT8, FP8, FP4 and microscaling

An integer grid has evenly spaced levels. A floating-point grid has a sign, an exponent and a mantissa, so its spacing grows with the value and its relative precision is constant. For outliers, that is friendlier: the range is wide and small values keep their precision. The FP8 paper defines two 8-bit encodings: **E4M3** (4 exponent bits, 3 mantissa bits, bias 7) with a largest value of 448, no infinities and a single NaN pattern, and **E5M2** with a largest value of 57,344, which follows IEEE conventions. It recommends E4M3 for weight and activation tensors and E5M2 for gradients [FP8]. In its post-training experiments, quantizing FP16-trained models to int8 and to E4M3 with the same scaling conventions, BERT-base on SQuAD scored an F1 of 88.19 in FP16, 76.89 in int8 and 88.09 in E4M3. A GPT-3-style 6.7B model scored perplexity 8.51, 10.29 and 8.41 on WikiText103 [FP8]. These are the paper authors' results on their models. The paper also found that when more tensors go to FP8, a single exponent bias stops being enough and per-tensor scaling factors are needed [FP8].

```python
print("FP8 maxima from torch:", torch.finfo(torch.float8_e4m3fn).max, torch.finfo(torch.float8_e5m2).max)
for name, dt in (("E4M3", torch.float8_e4m3fn), ("E5M2", torch.float8_e5m2)):
    vals = torch.arange(256, dtype=torch.uint8).view(dt).float()
    pos = vals[torch.isfinite(vals) & (vals > 0)].unique()
    gap = lambda x: (pos[pos > x].min() - pos[pos <= x].max()).item()      # spacing between neighbors: floating point is relative
    print(f"{name}: {int(torch.isfinite(vals).sum())} of 256 codes are finite, smallest positive {pos.min():.3g}, largest {pos.max():g}, "
          f"gap just above 1.0 is {gap(1.0):g}, just above 100 is {gap(100.0):g}")

def e2m1(e, m): return m * 0.5 if e == 0 else 2.0 ** (e - 1) * (1 + 0.5 * m)      # 1 sign bit, 2 exponent bits (bias 1), 1 mantissa bit
grid_fp4 = sorted({e2m1(e, m) for e in range(4) for m in range(2)})
print("E2M1 magnitudes:", grid_fp4)
for name, elem, block, scale_bits in (("MXFP4", 4, 32, 8), ("NVFP4", 4, 16, 8), ("MXFP8", 8, 32, 8), ("INT4 g128, 16-bit scale + 4-bit zero", 4, 128, 20)):
    print(f"{name:38s} {elem} + {scale_bits}/{block} = {elem + scale_bits / block:.3f} bits per value")

levels = torch.tensor([-v for v in grid_fp4[:0:-1]] + grid_fp4)             # signed E2M1 levels
def block_quant(w, lv, block, top):                                           # one scale per block, nearest level
    w = w.view(-1, block); s = w.abs().amax(1, keepdim=True) / top
    return (lv[((w / s)[..., None] - lv).abs().argmin(-1)] * s).view(-1)
torch.manual_seed(0); z = torch.randn(1 << 16)
for block in (32, 128):
    for name, lv, top in (("INT4", torch.arange(-7, 8).float(), 7.0), ("E2M1", levels, 6.0)):
        print(f"normal data, block {block:3d}, {name}: mean squared error {((z - block_quant(z, lv, block, top)) ** 2).mean():.5f}")
```

```
FP8 maxima from torch: 448.0 57344.0
E4M3: 254 of 256 codes are finite, smallest positive 0.00195, largest 448, gap just above 1.0 is 0.125, just above 100 is 8
E5M2: 248 of 256 codes are finite, smallest positive 1.53e-05, largest 57344, gap just above 1.0 is 0.25, just above 100 is 16
E2M1 magnitudes: [0.0, 0.5, 1.0, 1.5, 2.0, 3.0, 4.0, 6.0]
MXFP4                                  4 + 8/32 = 4.250 bits per value
NVFP4                                  4 + 8/16 = 4.500 bits per value
MXFP8                                  8 + 8/32 = 8.250 bits per value
INT4 g128, 16-bit scale + 4-bit zero   4 + 20/128 = 4.156 bits per value
normal data, block  32, INT4: mean squared error 0.00933
normal data, block 128, INT4: mean squared error 0.01378
normal data, block  32, E2M1: mean squared error 0.01032
normal data, block 128, E2M1: mean squared error 0.01197
```

The values match the paper's Table 1 (448 and 57,344). Floating point spaces neighbors by value: 0.125 apart around 1.0 in E4M3, 8 apart around 100.

Four bits are too few for a floating-point number to have a range, so 4-bit floating-point formats pair each small **block** of values with a shared scale. The Open Compute Project's Microscaling (MX) specification, version 1.0, defines blocks of 32 elements with one shared 8-bit power-of-two scale (E8M0). MXFP8 uses FP8 elements, MXFP6 uses 6-bit elements, and MXFP4 uses the 4-bit **E2M1** element, with the magnitudes 0, 0.5, 1, 1.5, 2, 3, 4 and 6 [OCPMX]. The scale costs $8/32 = 0.25$ bits, so MXFP4 is 4.25 bits per value. NVIDIA's **NVFP4** uses the same element with blocks of 16 values, an E4M3 scale and a second FP32 scale per tensor: 4.5 bits per value [NVFP4]. NVIDIA reports a degradation of 1 percent or less on key language-modeling tasks for DeepSeek-R1-0528 quantized to NVFP4 after training, a vendor's claim on one model [NVFP4]. Block scaling also appears in training: DeepSeek-V3's FP8 framework scales activations per token per 128 channels and weights per 128×128 block [DeepSeekV3].

![[diagram: 05-fp-grids | The 4-bit integer grid is evenly spaced; the E2M1 grid crowds toward zero. Both are drawn for a block whose largest value is 6.]]

On normal data with a full-precision scale, neither grid always wins: integers have the lower error with blocks of 32 (0.00933 against 0.01032), E2M1 with blocks of 128 (0.01197 against 0.01378). The block size and scale format matter more than the grid shape. Which hardware runs which format natively is a separate question (section 12).

## 7. Where it helps: the knee moves in both directions

Lecture 1's break-even is the number of tokens per pass at which arithmetic time equals the weight-read time. For $B$ tokens in a pass, arithmetic is $2BP$ operations for $P$ parameters, and the read is $P \cdot b_w / 8$ bytes for $b_w$-bit weights. If the hardware does $C$ operations per second and moves $W$ bytes per second, the two are equal at

$$B_{\text{crit}} = \frac{C}{W} \cdot \frac{b_w}{16}.$$

Here $C$ is the arithmetic rate of the format the multiplication runs in. The Scaling Book states the same rule as $B_{\text{crit}} = \beta\,\alpha_{\text{hbm}}$, with $\beta$ the bits per parameter over the bits per activation: quantizing weights to int8 or fp8 halves it, doing the arithmetic in int8 or fp8 doubles it, and on its TPU example int8 weights with bf16 arithmetic give 120, while int8 arithmetic with int8 weights return to 240 [ScalingBook].

```python
def knee(flops, bw, w_bits):                      # tokens per pass at which arithmetic time equals weight-read time
    return flops / bw * w_bits / 16               # 2 FLOPs per weight per token against w_bits/8 bytes per weight

print("course GPU: 300 TFLOP/s of 16-bit arithmetic, 2 TB/s; 8-bit arithmetic assumed to run at twice that")
for name, bits, ar in (("W16A16", 16, 1), ("W8A16", 8, 1), ("W4A16 (4.16 bits)", 4.156, 1), ("W8A8", 8, 2)):
    print(f"  {name:18s} weight read {8e9 * bits / 8 / 2e12 * 1e3:5.2f} ms   knee {knee(300e12 * ar, 2e12, bits):6.1f} tokens")
bf16, fp8, bw = 1979e12 / 2, 3958e12 / 2, 3.35e12          # H100 SXM: the product page's figures are WITH sparsity; dense is half
print("H100 SXM: 989.5 TFLOP/s dense BF16, 1,979 TFLOP/s dense FP8, 3.35 TB/s")
for name, bits, fl in (("W16A16", 16, bf16), ("W8A16", 8, bf16), ("W4A16 (4.16 bits)", 4.156, bf16), ("W8A8 (FP8)", 8, fp8)):
    print(f"  {name:18s} knee {knee(fl, bw, bits):6.1f} tokens")
print("llama.cpp README, Llama-3.1-8B, F16 against Q4_K_M: text generation", round(71.93 / 29.17, 2), "x faster, prompt processing", round(821.81 / 923.49, 2), "x, size", round(14.96 / 4.58, 2), "x smaller")
```

```
course GPU: 300 TFLOP/s of 16-bit arithmetic, 2 TB/s; 8-bit arithmetic assumed to run at twice that
  W16A16             weight read  8.00 ms   knee  150.0 tokens
  W8A16              weight read  4.00 ms   knee   75.0 tokens
  W4A16 (4.16 bits)  weight read  2.08 ms   knee   39.0 tokens
  W8A8               weight read  4.00 ms   knee  150.0 tokens
H100 SXM: 989.5 TFLOP/s dense BF16, 1,979 TFLOP/s dense FP8, 3.35 TB/s
  W16A16             knee  295.4 tokens
  W8A16              knee  147.7 tokens
  W4A16 (4.16 bits)  knee   76.7 tokens
  W8A8 (FP8)         knee  295.4 tokens
llama.cpp README, Llama-3.1-8B, F16 against Q4_K_M: text generation 2.47 x faster, prompt processing 0.89 x, size 3.27 x smaller
```

![[diagram: 05-knee-moves | Time of one pass for three formats. Weight-only 4-bit lowers the flat part and the knee but merges with the 16-bit line beyond 150 tokens. W8A8 has a flat part of 4 ms, a knee at 150 tokens, and a line half as steep, if the 8-bit arithmetic runs twice as fast.]]

The H100 row uses the product page's numbers with the sparsity factor removed: the page lists 1,979 TFLOPS for BF16 and 3,958 for FP8 and marks them as with sparsity, so dense is half, which agrees with NVIDIA's own dense-and-sparse pairs [H100][NVFP4]. The Scaling Book gives about 280 tokens for an H100; with these datasheet figures I get 295, and the difference is in the specification values used. Real systems see lower effective numbers than a datasheet.

Read the table in two halves. **Weight-only quantization** lowers the knee: a W4A16 pass is faster only while the batch is below 39 tokens on the course GPU, or about 77 on an H100. For large batches or prefill it saves little time, though it still frees memory for the KV cache and for more requests. The GPTQ authors say this directly: their method gets speedups from reduced memory movement and not from computational reductions [GPTQ]. **W8A8 and FP8** keep the knee where it was and raise the ceiling: the same passes run faster once they are compute-bound, which includes prefill and large batches. So "quantization saves time only when the work waits on memory" is true of weight-only schemes and false of low-precision arithmetic.

A real table shows both halves. The llama.cpp README lists, for Llama-3.1-8B, generation at 29.17 tokens per second in F16 and 71.93 in Q4_K_M, a 2.47 times speedup for a 3.27 times smaller file, and prompt processing at 923 tokens per second in F16 against 822 in Q4_K_M, 0.89 times [LlamaCpp]. It does not state the hardware. Generation gains, prompt processing loses a little: the byte count helps the memory-bound pass and the unpacking work hurts the compute-bound one. For FP8 W8A8 the vLLM documentation states a 2 times memory reduction and up to 1.6 times throughput improvement with minimal accuracy impact, with no workload attached; treat it as the project's own claim [vLLM].

## 8. GPTQ

GPTQ quantizes a layer so that its output stays close to the original, not so that each weight stays close to its own value. For one row $w$ of a weight matrix, and calibration inputs $X$ (one column per token), it solves the layer-wise problem $\arg\min_{\hat w} \|wX - \hat w X\|_2^2$ [GPTQ]. The calibration set in the paper is 128 random 2,048-token segments of the C4 text dataset.

**The Hessian, for an engineer.** The error $E(\hat w) = \|(\hat w - w)X\|^2$ is a bowl-shaped function of the weight changes $\delta = \hat w - w$. Its **Hessian** is the matrix of its second derivatives, the curvature of the bowl: $H = 2XX^\top$, one row and column per input channel. An entry $H_{ij}$ says how much the output error responds when weights $i$ and $j$ change together. If two input channels are correlated, an error in one can be partly cancelled by an opposite error in the other. GPTQ exploits that.

**The update.** Suppose weight $q$ is rounded, so it changes by $\varepsilon = \text{quant}(w_q) - w_q$. What is the best change of the other weights? Minimize $\tfrac12 \delta^\top H \delta$ subject to $\delta_q = \varepsilon$. With a Lagrange multiplier, the minimum is

$$\delta = \varepsilon\,\frac{H^{-1}_{:,q}}{[H^{-1}]_{qq}}, \qquad \text{added error } \tfrac12\,\frac{\varepsilon^2}{[H^{-1}]_{qq}}.$$

This is the Optimal Brain Surgeon rule that GPTQ's predecessor, Optimal Brain Quantization, applies one weight at a time [OBQ][GPTQ]. Round one column, measure its error, and add a correction to all the columns not yet rounded, in proportion to the matching column of the inverse Hessian. Here it is on two columns with a toy grid of multiples of 0.25. Both weights are 0.34, and the two input channels are correlated (0.8):

```python
np.set_printoptions(precision=4, suppress=True)
step = 0.25; rnd = lambda v: np.round(v / step) * step         # a toy grid: multiples of 0.25
w = np.array([0.34, 0.34])                                     # one row of weights, two input channels
XXt = np.array([[1.0, 0.8], [0.8, 1.0]])                       # X X^T: the two channels are correlated (0.8)
err = lambda q: (q - w) @ XXt @ (q - w)                        # ||(q - w) X||^2, the output error GPTQ minimizes

q_rtn = rnd(w); print("RTN :", q_rtn, "output error", round(err(q_rtn), 4))
Hinv = np.linalg.inv(2 * XXt)                                  # H = 2 X X^T is the Hessian of the error; GPTQ needs its inverse
w1 = w.copy(); q1 = rnd(w1[0]); eps = w1[0] - q1               # round column 1, measure what rounding did to it
w1[1] -= eps * Hinv[1, 0] / Hinv[0, 0]                         # the update: push that error onto column 2
q_gptq = np.array([q1, rnd(w1[1])])
print("GPTQ:", q_gptq, "output error", round(err(q_gptq), 4), "(column 2 was moved from 0.34 to", round(w1[1], 3), "before rounding)")
print("Hinv[1,0] / Hinv[0,0] =", round(Hinv[1, 0] / Hinv[0, 0], 2), "= -XXt[0,1] / XXt[1,1]  (for two columns)")

# The update is the exact minimum: fix weight 0 at its rounded value and solve for the other weights, on a bigger random problem
rg = np.random.default_rng(0); n = 6
Xr = rg.normal(size=(n, 40)) + 0.7 * rg.normal(size=(1, 40)); wr = rg.normal(size=n) * 0.3
H = 2 * Xr @ Xr.T; Hi = np.linalg.inv(H); e0 = rnd(wr[0]) - wr[0]
rule = e0 * Hi[:, 0] / Hi[0, 0]                                # the OBS / GPTQ update for every weight
exact = np.linalg.solve(H[1:, 1:], -H[1:, 0] * e0)             # minimize 0.5 d^T H d with d[0] fixed at e0
print("max difference between the rule and the exact solution:", f"{np.abs(rule[1:] - exact).max():.1e}",
      "| error added by fixing one weight:", round(0.5 * e0**2 / Hi[0, 0], 4))
```

```
RTN : [0.25 0.25] output error 0.0292
GPTQ: [0.25 0.5 ] output error 0.0107 (column 2 was moved from 0.34 to 0.412 before rounding)
Hinv[1,0] / Hinv[0,0] = -0.8 = -XXt[0,1] / XXt[1,1]  (for two columns)
max difference between the rule and the exact solution: 1.4e-17 | error added by fixing one weight: 0.423
```

Round to nearest moves both weights down to 0.25. Because the channels are positively correlated, the two errors add up, and the output error is 0.0292. GPTQ rounds column 1 to 0.25, notes that it lost 0.09, and shifts column 2 up by $0.09 \times 0.8 = 0.072$, to 0.412, which now rounds to 0.5. The final weights are $(0.25, 0.5)$, and the output error is 0.0107, 63 percent lower. The second part of the block checks the rule against the exact constrained minimum on a random six-channel problem: they agree to $10^{-17}$.

![[diagram: 05-gptq-columns | GPTQ rounds one column at a time and spreads that column's error over the columns still to come.]]

Plain **round-to-nearest** (RTN) rounds each weight independently. It works at 8 bits, and at 3 and 4 bits on large models it breaks down. GPTQ was reported to repair it. Perplexity on WikiText2, lower is better [GPTQ]:

| Model | 16-bit | RTN 4-bit | GPTQ 4-bit | RTN 3-bit | GPTQ 3-bit |
|---|---:|---:|---:|---:|---:|
| OPT-13B | 10.13 | 11.32 | 10.31 | 3,400 | 11.61 |
| OPT-175B | 8.34 | 10.54 | 8.37 | 7,300 | 8.68 |

**Why it scales.** Optimal Brain Quantization picks the cheapest weight next and updates the rest, at a cost cubic in the column count. The GPTQ paper made three changes. First, quantize all rows in the same column order. Greedy order barely helped on large layers, and a fixed order lets all rows share one inverse-Hessian update, cutting the cost by a factor of the smaller matrix dimension. Second, batch the updates, 128 columns at a time, because the unbatched version spends its time on memory traffic, not on arithmetic. Third, use a Cholesky factorization of the inverse Hessian, with a small damping term of 1 percent of the average diagonal, because repeated updates produced numerically indefinite matrices on large models, which the authors say almost certainly happens on models above a few billion parameters. All 175 billion parameters took about four hours on a single A100 [GPTQ]. The code in section 9 includes GPTQ's Algorithm 1 without the lazy batching: correct but slow.

## 9. AWQ

**AWQ** starts from an observation: a small fraction of weights, 0.1 to 1 percent, matter far more than the rest. They are found by looking at the activations, not at the weights: channels fed by large activations are the salient ones. Instead of keeping them in higher precision, which is awkward for hardware, AWQ scales them up before rounding and scales the activations down to compensate. It needs no backpropagation [AWQ]. Choosing the salient weights by weight size does about as well as choosing at random.

For a weight $w$ and input $x$, the contribution is $wx$. Quantization replaces $w$ by $Q(w) = \Delta \cdot \text{round}(w/\Delta)$, with error up to $\Delta/2$, where $\Delta$ is the step. The paper writes the scaled version as $Q(w \cdot s) \cdot (x/s)$. If the step does not change much when $w$ is multiplied by $s > 1$, the rounding error stays about the same, but it is divided by $s$ when the activation is scaled back, so the relative error shrinks by roughly $1/s$ [AWQ].

The catch is the phrase "does not change much". Scaling a channel up can raise the maximum of its group and make the step grow. The paper measured it on OPT-6.7B at 3 bits with groups of 128: the share of groups whose step changed was 2.8 percent at $s = 1.25$, 8.2 percent at $s = 2$, and 21.2 percent at $s = 4$. Perplexity improved from 23.54 for plain rounding to 11.92 at $s = 2$, and the best result came at a moderate $s$, because larger values start to hurt the other channels [AWQ]. Keeping the top 1 percent of channels in 16 bits gave 11.39, a reference that scaling nearly matches without a mixed-precision format. AWQ therefore searches one number per layer: $s = s_X^\alpha$, where $s_X$ is the average activation size of each channel, and $\alpha$ is tried over a grid from 0 to 1 [AWQ].

My reading, not the papers' wording: this is the SmoothQuant identity of section 5 with a different aim. Both multiply the weights of high-activation channels by a factor computed from activation statistics. SmoothQuant does it to make the activations quantizable and quantizes both sides to 8 bits. AWQ leaves the activations in 16 bits and does it to protect the weights' rounding.

Here are RTN, GPTQ and AWQ-style scaling on the synthetic layer of section 5 (64 by 256 weights, 1,024 inputs, three channels 20 times larger), measured as the relative change of the layer output:

```python
def grid_rows(Wm, bits):                    # per-row asymmetric min-max grid
    lo, hi = Wm.min(1, keepdims=True), Wm.max(1, keepdims=True)
    scale = (hi - lo) / (2**bits - 1); zero = np.round(-lo / scale)
    return scale, zero

def qdq(w, scale, zero, bits):              # quantize, then dequantize
    return (np.clip(np.round(w / scale) + zero, 0, 2**bits - 1) - zero) * scale

def rtn(Wm, bits):
    s, z = grid_rows(Wm, bits); return qdq(Wm, s, z, bits)

def gptq(Wm, Xm, bits, damp=0.01):         # Algorithm 1 of the paper, without lazy batching
    Wm = Wm.copy(); n = Wm.shape[1]
    s, z = grid_rows(Wm, bits)              # the grid is fixed before the process starts
    H = 2 * Xm @ Xm.T; H += damp * np.mean(np.diag(H)) * np.eye(n)
    Hinv = np.linalg.cholesky(np.linalg.inv(H)).T       # upper Cholesky factor of H^-1
    Qm = np.zeros_like(Wm)
    for j in range(n):
        Qm[:, j] = qdq(Wm[:, j:j+1], s, z, bits)[:, 0]
        e = (Wm[:, j] - Qm[:, j]) / Hinv[j, j]
        Wm[:, j+1:] -= np.outer(e, Hinv[j, j+1:])       # push the error onto later columns
    return Qm

def awq_scale(Wm, Xm, bits, alphas=np.linspace(0, 1, 21)):
    sx = np.abs(Xm).mean(1)                              # average activation size per input channel
    best = None
    for a in alphas:
        s = sx**a; s = s / np.sqrt(s.max() * s.min())
        Wq_ = rtn(Wm * s, bits) / s                      # scale up, quantize, fold the scale back
        e = np.linalg.norm(Wm @ Xm - Wq_ @ Xm)
        if best is None or e < best[0]: best = (e, a, Wq_)
    return best[2], best[1]

rng = np.random.default_rng(0)
W = rng.normal(size=(64, 256)) * 0.02                      # 64 output rows, 256 input channels
X = (np.eye(256) + rng.normal(size=(256, 256)) / 16) @ rng.normal(size=(256, 1024))   # correlated inputs
X[rng.choice(256, 3, replace=False)] *= 20                 # three salient channels, about 1 percent
rel = lambda Wh: np.linalg.norm(W @ X - Wh @ X) / np.linalg.norm(W @ X)
for b in (4, 3):
    Wa, a = awq_scale(W, X, b)
    print(b, round(rel(rtn(W, b)), 3), round(rel(gptq(W, X, b)), 3), round(rel(Wa), 3), round(a, 2))
```

```
4 0.105 0.088 0.073 0.2
3 0.223 0.186 0.151 0.3
```

| Bits | RTN | GPTQ | AWQ-style scaling (best $\alpha$) |
|---:|---:|---:|---:|
| 4 | 0.105 | 0.088 | 0.073 (0.20) |
| 3 | 0.223 | 0.186 | 0.151 (0.30) |

Both methods beat plain rounding, and the activation-aware scaling beats GPTQ on this layer. **Treat that ranking as a property of my synthetic data**, built with obvious salient channels, and not as a finding about the methods: with seeds 1 and 2 the order is the same but the gap shrinks (at 4 bits GPTQ gets 0.078 and 0.069 against 0.072 and 0.068). The published comparisons are on real models: AWQ reports lower perplexity than both plain rounding and GPTQ on LLaMA and Llama-2 models from 7B to 70B, at 3 and 4 bits with groups of 128 [AWQ]. The toy shows the mechanism: each method moves the rounding error to where the activations are small.

## 10. Where the speed comes from, and what it costs

A 4-bit weight cannot be multiplied directly by a 16-bit activation on most hardware, so kernels read the packed weights and dequantize them in registers just before use. The GPTQ paper wrote such kernels, and reports about 3.25 times lower per-token latency on A100 GPUs and 4.5 times on A6000 GPUs at batch size 1, with 128-token outputs. Read the caveat in its Table 6: those ratios compare a 3-bit model on one A100 (71 ms per token) with a 16-bit model on five (230 ms), and on two A6000 GPUs (130 ms) against eight (589 ms). The authors say almost all of the speedup comes from their kernels, because communication costs are negligible in their setup [GPTQ], but the two sides still run on different numbers of GPUs. A speedup quoted with no batch size may be correct and useless for your traffic. AWQ's TinyChat reports more than 3 times over the Hugging Face 16-bit implementation, using kernel fusion and weight packing [AWQ].

Dequantization is not free. The GPTQ paper says its kernel's dequantization consumes extra compute, and that the kernel wins because it reads far less memory [GPTQ]. Each weight needs a few extra operations (unpack, convert, scale) once per pass, however many tokens share it, while the useful arithmetic per weight grows with the batch. That moves the break-even point below the ideal 39 tokens, so 39 is a bound, not a prediction; I found no measurement of by how much for GPU kernels.

What the kernel does can be the whole story. This block multiplies an 8192 by 8192 matrix by a batch of tokens on this machine's CPU, three ways: float32; int8 weights dequantized to float32 before the multiply, the naive way; and PyTorch's own CPU kernel that reads int8 directly. **This is one machine's run**; the machine may have been busy, so read the ratios and not the milliseconds.

```python
import time
K = N = 8192
Wf = torch.randn(N, K) * 0.02                                  # float32 weights, 256 MiB
sc = Wf.abs().amax(1) / 127                                    # symmetric int8, one scale per output channel
Wi = torch.round(Wf / sc[:, None]).to(torch.int8)              # 64 MiB

fp32  = lambda x: x @ Wf.t()
naive = lambda x: x @ (Wi.to(torch.float32) * sc[:, None]).t()  # dequantize the whole matrix, then multiply
fused = lambda x: torch._weight_int8pack_mm(x, Wi, sc)          # PyTorch's own CPU kernel: reads int8 directly

def bench(f, x, reps):
    f(x); ts = []
    for _ in range(reps):
        t = time.perf_counter(); f(x); ts.append(time.perf_counter() - t)
    return sorted(ts)[len(ts) // 2] * 1e3                      # median, ms

print(f"{'batch':>5} {'fp32 ms':>9} {'naive int8':>11} {'fused int8':>11} {'naive/fp32':>11} {'fused/fp32':>11}")
for B in (1, 8, 64, 256):
    x = torch.randn(B, K); reps = 15 if B < 256 else 8
    a, b, c_ = bench(fp32, x, reps), bench(naive, x, reps), bench(fused, x, reps)
    print(f"{B:>5} {a:9.2f} {b:11.2f} {c_:11.2f} {b / a:11.2f} {c_ / a:11.2f}")
```

```
batch   fp32 ms  naive int8  fused int8  naive/fp32  fused/fp32
    1     13.12       59.91       16.98        4.57        1.29
    8     25.61       83.68      115.64        3.27        4.52
   64     45.63      125.05      945.63        2.74       20.72
  256    129.26      273.26     4110.11        2.11       31.80
```

No int8 path beat float32 at any batch size here. Naive dequantization is 4.6 times slower at batch 1 (4.0 in a repeat run), because it builds a full float32 copy of the weights and so moves more bytes than the float32 version. The shipped fused kernel is close at batch 1 (1.3 times slower, 1.2 in the repeat) and much worse at larger batches, where it is not tuned. This says nothing about GPU kernels built for the job. It shows that storing fewer bytes is not the same as moving fewer bytes, and that once a pass is compute-bound, an unpacking kernel only adds arithmetic.

Weight quantization also makes the KV cache a larger share of the bytes per pass (Lecture 2); the next section shrinks that too.

## 11. Quantizing the KV cache

The cache grows with the batch and the context, and at long context it is the larger part of the memory traffic. KIVI's authors studied the element distribution of the cache in popular models and report that **keys** should be quantized per channel (a group runs down one channel over a run of tokens), because a few key channels have large magnitudes, and **values** per token (a group runs across the channels of one token). From this they built a 2-bit scheme that keeps a window of the newest tokens in full precision. They report that Llama, Falcon and Mistral models keep almost the same quality with 2.6 times less peak memory including the weights, up to 4 times larger batch sizes, and 2.35 to 3.47 times more throughput on their workloads [KIVI]. Those are the authors' own figures.

![[diagram: 05-kv-axes | Keys get one scale per channel over a run of tokens; values get one scale per token over a run of channels.]]

I checked the claim about layouts on GPT-2 small (my own experiment, groups of 32 values, fake quantization of every layer's keys or values). In this simplification a per-channel group spans 32 consecutive tokens of the window, so its scale also sees a few later tokens; KIVI keeps the newest tokens in 16 bits.

```python
G = 32                                           # values per group
def fq(x, bits, along):                          # x: (windows, tokens, channels); asymmetric min-max grid per group of G values
    b, t, ch = x.shape
    y = x.reshape(b, t // G, G, ch) if along == "channel" else x.reshape(b, t, ch // G, G)     # a group runs down tokens, or across channels
    d = 2 if along == "channel" else 3
    lo, hi = y.amin(d, keepdim=True), y.amax(d, keepdim=True)
    s = (hi - lo).clamp_min(1e-9) / (2**bits - 1); z = torch.round(-lo / s)
    return ((torch.clamp(torch.round(y / s) + z, 0, 2**bits - 1) - z) * s).reshape(b, t, ch)

kv = {}
hs = [b.attn.c_attn.register_forward_hook(lambda m, i, o, n=n: kv.__setitem__(n, o.detach())) for n, b in enumerate(model.transformer.h)]
with torch.no_grad(): model(cal[:8])
for h in hs: h.remove()
for n in (0, 5, 11):
    _, k, v = kv[n].split(768, dim=-1)
    km, vm = k.abs().amax((0, 1)), v.abs().amax((0, 1))
    print(f"layer {n:2d}: largest key channel / median key channel {km.max() / km.median():.1f}; for values {vm.max() / vm.median():.1f}")

def kv_ppl(bits, k_along=None, v_along=None):    # fake-quantize the keys and/or values of every layer, as a cache would hold them
    def hook(m, i, o):
        q, k, v = o.split(768, dim=-1)
        return torch.cat([q, fq(k, bits, k_along) if k_along else k, fq(v, bits, v_along) if v_along else v], -1)
    hs = [b.attn.c_attn.register_forward_hook(hook) for b in model.transformer.h]
    out = ppl(token_nll(ev)); [h.remove() for h in hs]; return out

print(f"perplexity, baseline {ppl(base):.2f}; groups of {G}")
print(f"{'bits':>4} {'keys/token':>11} {'keys/channel':>13} {'values/token':>13} {'values/channel':>15}")
for bits in (4, 3, 2):
    print(f"{bits:>4} {kv_ppl(bits, 'token'):11.2f} {kv_ppl(bits, 'channel'):13.2f} {kv_ppl(bits, None, 'token'):13.2f} {kv_ppl(bits, None, 'channel'):15.2f}")
```

```
layer  0: largest key channel / median key channel 3.0; for values 5.5
layer  5: largest key channel / median key channel 4.0; for values 2.5
layer 11: largest key channel / median key channel 3.4; for values 3.2
perplexity, baseline 20.10; groups of 32
bits  keys/token  keys/channel  values/token  values/channel
   4       20.74         20.22         20.14           20.45
   3       22.81         20.36         20.40           20.46
   2       40.25         22.30         21.40           21.09
```

For keys the layout matters, as KIVI says: at 2 bits, per-token keys take the perplexity from 20.10 to 40.25 and per-channel keys to 22.30. For values, GPT-2 shows no clear winner (21.40 per token, 21.09 per channel), so I cannot confirm the per-token rule for values on this model. Engines expose the cache setting directly. vLLM's `kv_cache_dtype="fp8"` runs with all scales set to 1.0 unless you calibrate; the documentation recommends calibrating on a dataset with the `llm-compressor` library, supports per-attention-head scales with the FlashAttention backend, and notes that sliding-window layers are more sensitive, with a flag to leave chosen layers unquantized [vLLM]. TensorRT LLM lists FP8 and NVFP4 KV-cache recipes [TensorRT]. I opened no engine-side quality measurement for FP8 caches, so measure yours.

## 12. Choosing a format, and proving it is safe to ship

**Formats follow hardware.** TensorRT LLM's page says its default backend supports FP4 and FP8 quantization on the latest Blackwell and Hopper GPUs [TensorRT]. The vLLM documentation says FP8 W8A8 needs GPUs with compute capability 8.9 or higher (Ada Lovelace, Hopper, Blackwell), and that FP8 models run on Turing and Ampere only as weight-only W8A16 through Marlin kernels [vLLM]. A format the hardware multiplies natively avoids the dequantization step, so a recipe that is best on one generation may not be best on the next. Start from this table and measure:

| Workload and hardware | First format to try | Why, and what to check |
|---|---|---|
| Small batch, latency first, any recent GPU | W4A16 (GPTQ or AWQ) or W8A16 | Weight-read bound; knee 39 to 77 tokens. Check task quality and the speedup at your batch |
| Large batch or long prefill on Hopper or Blackwell | FP8 W8A8 (dynamic scaling needs no calibration data), NVFP4 on Blackwell | Raises the compute ceiling. Check outliers per layer and prefill time |
| Fit a big model on fewer GPUs | W4A16 | Weights shrink 3.85 times; the cache gets the room. Check long-context quality |
| Long context, big batches | Add a quantized KV cache | Cache traffic dominates. Calibrate scales and check retrieval tasks |
| Laptop or CPU | GGUF k-quants such as Q4_K_M | llama.cpp lists 4.89 bits per weight for Q4_K_M, since it mixes types [LlamaCpp] |

**The cost lever.** Take a 70-billion-parameter model on 80 GB GPUs, with 90 percent of memory usable and 6 GB of headroom per GPU. The next block does the arithmetic for the 8B model of the course and for the 70B model:

```python
GB = 1e9
def bits_per_weight(bits=4, group=128, scale=16, zero=4): return bits + (scale + zero) / group

# 8B model, 80 GB GPU with 90 percent usable and 6 GB headroom; 128 KiB of cache per token (lecture 02)
usable, headroom, kv_tok = 0.9 * 80, 6, 128 * 1024
for name, bits in (("16-bit", 16), ("8-bit", 8), ("4-bit g128", bits_per_weight())):
    size = 8e9 * bits / 8 / GB; cache = usable - headroom - size
    print(f"8B {name:11s} weights {size:5.2f} GB  read {size * GB / 2e12 * 1e3:5.2f} ms  knee {150 * bits / 16:5.1f}  cache room {cache:5.1f} GB = {cache * GB / kv_tok:9,.0f} tokens"
          f" = {cache * GB / kv_tok / 8192:5.1f} conversations of 8,192")

# 70B model: how many 80 GB GPUs, and what is left for cache (320 KiB of cache per token)
kv70 = 320 * 1024
for name, bits, gpus in (("16-bit on 4 GPUs", 16, 4), ("16-bit on 2 GPUs", 16, 2), ("4-bit g128 on 1 GPU", bits_per_weight(), 1)):
    size = 70e9 * bits / 8 / GB; cache = gpus * (usable - headroom) - size
    print(f"70B {name:20s} weights {size:6.1f} GB  cache {cache:6.1f} GB = {max(cache, 0) * GB / kv70:8,.0f} tokens  ({max(cache, 0) / gpus:5.1f} GB per GPU)")
print("weight read per pass: 16-bit on 4 GPUs", round(70e9 * 2 / 4 / 2e12 * 1e3, 1), "ms, 4-bit on 1 GPU", round(70e9 * bits_per_weight() / 8 / 2e12 * 1e3, 1), "ms (the 4-GPU figure leaves out communication)")
```

```
8B 16-bit      weights 16.00 GB  read  8.00 ms  knee 150.0  cache room  50.0 GB =   381,470 tokens =  46.6 conversations of 8,192
8B 8-bit       weights  8.00 GB  read  4.00 ms  knee  75.0  cache room  58.0 GB =   442,505 tokens =  54.0 conversations of 8,192
8B 4-bit g128  weights  4.16 GB  read  2.08 ms  knee  39.0  cache room  61.8 GB =   471,830 tokens =  57.6 conversations of 8,192
70B 16-bit on 4 GPUs     weights 140.0 GB  cache  124.0 GB =  378,418 tokens  ( 31.0 GB per GPU)
70B 16-bit on 2 GPUs     weights 140.0 GB  cache   -8.0 GB =        0 tokens  (  0.0 GB per GPU)
70B 4-bit g128 on 1 GPU  weights   36.4 GB  cache   29.6 GB =   90,432 tokens  ( 29.6 GB per GPU)
weight read per pass: 16-bit on 4 GPUs 17.5 ms, 4-bit on 1 GPU 18.2 ms (the 4-GPU figure leaves out communication)
```

In 16 bits the weights are 140 GB, so two GPUs leave nothing for a cache and four are the practical minimum, with 124 GB of cache. In 4-bit with groups of 128, the weights are 36.4 GB and one GPU suffices, with 29.6 GB of cache: 90,000 tokens on one GPU against 378,000 on four, which is 95,000 per GPU. The cache per GPU is about the same, and the 4-bit deployment uses a quarter of the hardware. In the ideal model the latency is also similar: 18.2 ms for one GPU against 17.5 ms for four, before the communication between GPUs that the model leaves out. This ignores dequantization cost and any quality loss. Do this arithmetic before choosing a format, and then spend the freed memory: raise the cache budget and re-run the capacity test of Lecture 7.

**Prove it before it ships.** Perplexity is a thin measure; the Limits section shows a case where it hides a loss. A gate has these parts. Run a fixed suite of tasks you care about, plus long-context and structured-output or tool-use checks if the product uses them. Run the baseline and the quantized model on the same items and compare them item by item, because the two are strongly correlated and a **paired** difference has far less noise than two independent scores [Miller]. Report the difference with a confidence interval, and block the release on a regression you can detect. The next block does this on GPT-2: it compares three variants with the 16-bit baseline on the same 41 windows, treating each window as one independent unit, and then computes how many pass-or-fail questions a gate needs, using the sample-size formula of Miller's paper, $n = (z_{\alpha/2} + z_\beta)^2\,\text{Var}(\text{paired difference})/\delta^2$ [Miller].

```python
from statistics import NormalDist
z = NormalDist().inv_cdf
cases = {"W4A16 g128": qnll("w4", "fp"), "W8A8 per-token": qnll("w8", "token"), "W8A8 per-tensor": qnll("w8", "tensor")}
n = len(ev)
print(f"{n} windows of 255 tokens; each row compares one variant with the 16-bit baseline on the same windows")
print(f"{'variant':18s} {'mean nll diff':>13} {'paired 95% CI':>20} {'unpaired 95% CI':>20} {'sd of paired diff':>18}")
for name, t in cases.items():
    a, b = base.mean(1), t.mean(1); d = b - a                           # per-window means: the units we resample are windows, not tokens
    se_p = d.std(unbiased=True).item() / n**0.5
    se_u = (a.var(unbiased=True).item() / n + b.var(unbiased=True).item() / n) ** 0.5
    m = d.mean().item()
    print(f"{name:18s} {m:+13.4f} {f'[{m - 1.96 * se_p:+.4f}, {m + 1.96 * se_p:+.4f}]':>20} {f'[{m - 1.96 * se_u:+.4f}, {m + 1.96 * se_u:+.4f}]':>20} {d.std().item():18.4f}")

# How many questions are needed? Miller's sample-size formula: n = (z_{alpha/2} + z_beta)^2 * variance of the paired difference / delta^2
alpha, power = 0.05, 0.80
k = (z(1 - alpha / 2) + z(power)) ** 2
print(f"\n(z_a/2 + z_b)^2 = {k:.2f}")
p, delta = 0.77, 0.01                                                   # a pass/fail task at 77 percent, and a drop of 1 point we must not miss
print(f"standard error of one accuracy of 77 percent on 250 questions: {(p * (1 - p) / 250) ** 0.5:.4f}")
for label, var in (("unpaired (independent runs)", 2 * p * (1 - p)), ("paired, 6 percent of questions flip either way", 0.06)):
    print(f"questions to detect a {delta:.0%} drop, {label}: {k * var / delta**2:,.0f}")
```

```
41 windows of 255 tokens; each row compares one variant with the 16-bit baseline on the same windows
variant            mean nll diff        paired 95% CI      unpaired 95% CI  sd of paired diff
W4A16 g128               +0.0244   [+0.0023, +0.0465]   [-0.1892, +0.2380]             0.0721
W8A8 per-token           +0.0006   [-0.0058, +0.0070]   [-0.2166, +0.2178]             0.0208
W8A8 per-tensor          +0.3754   [+0.3442, +0.4067]   [+0.1553, +0.5955]             0.1020

(z_a/2 + z_b)^2 = 7.85
standard error of one accuracy of 77 percent on 250 questions: 0.0266
questions to detect a 1% drop, unpaired (independent runs): 27,801
questions to detect a 1% drop, paired, 6 percent of questions flip either way: 4,709
```

The W4A16 variant is 0.0244 nats worse per token, about 2.5 percent in perplexity. The paired interval excludes zero; the unpaired interval, which ignores that both models read the same text, spans $-0.19$ to $+0.24$ and sees nothing. The per-token W8A8 variant is indistinguishable from baseline, and the per-tensor one is clearly worse. Small suites are weak for the same reason: the vLLM documentation's own FP8 example evaluates 250 GSM8K samples and reports 0.768 with a standard error of 0.0268, so a drop of one or two points is invisible [vLLM]. For a pass-or-fail suite at 77 percent, detecting a 1-point drop at 5 percent significance and 80 percent power needs about 27,800 independent questions if you compare two separate scores, and about 4,700 if the paired difference has 6 percent of questions flipping either way. The 6 percent is an assumption; measure your own flip rate. Repeat the gate after any kernel or engine upgrade.

## Worked example

**Question.** A team serves an 8B model on one 80 GB GPU for chat with prompts of about 1,000 tokens. Should it ship W4A16, or FP8 W8A8 on a Hopper GPU, instead of 16 bits?

1. **Size and cache.** The bill in section 12 gives 16.0, 8.0 and 4.16 GB of weights, and room for 381,000, 443,000 and 472,000 cached tokens. Going from 16 to 4 bits frees 11.8 GB, room for 90,000 more cached tokens at 128 KiB per token. The cache was already generous here; the saving matters mostly at long context.
2. **Speed at the real batch.** Weight-only 4-bit has a knee at 39 tokens on the course GPU and 77 on an H100. A chat server batching 64 requests plus prefill chunks is above it most of the time, so W4A16 will not give 3.85 times faster steps. At batch 1 it can.
3. **Arithmetic format.** FP8 W8A8 keeps the knee at 150 tokens (295 on an H100) and doubles the ceiling if the FP8 rate is twice the 16-bit rate. With 1,000-token prompts, prefill is 83 percent of the arithmetic (Lecture 7), so try FP8 first, and W4A16 if low-load latency is the goal.
4. **Quality gate.** 4,700 paired questions detect a 1-point drop at an assumed 6 percent flip rate; 250 questions detect nothing under about 5 points.

The answer is a recommendation with its checks: FP8 first for throughput, W4A16 for latency or memory, a measured gate for both.

## Limits and open questions

**What is established.** Weight-only quantization to 4 bits, with groups and a careful method, loses little perplexity on models of billions of parameters, and larger models are generally easier to quantize [GPTQ][AWQ]. Bytes read set the floor on decode time at small batch, and the floor does not apply once the pass is compute-bound. The OBS update is exact for the layer-wise problem, as the check in section 8 shows.

**Perplexity is thin, and the tables are old.** Both papers lean on perplexity; the GPTQ authors call it a very stringent accuracy metric and also test zero-shot tasks [GPTQ]. But it averages next-token prediction. AWQ reports coding results for a quantized CodeLlama model and math results for quantized Llama-2 models, all with 4-bit weights in groups of 128. On GSM8K for Llama-2-7B, the 16-bit score is 13.87, plain rounding gets 11.07, GPTQ gets 12.13 and AWQ gets 13.57, while the same paper's perplexities for that model are 5.47 for 16 bits and 5.73, 5.69 and 5.60 for the three methods [AWQ]. Put these next to the OPT table of section 8, which makes 4-bit look nearly free. Newer models may be less forgiving. For LLaMA3-8B, an independent study reports WikiText2 perplexity 6.1 in 16 bits and, at 4 bits with groups of 128, 8.5 for RTN, 6.5 for GPTQ and 6.6 for AWQ; at 3 bits, 27.9, 8.2 and 8.2; and SmoothQuant W8A8 at 6.3 but W4A4 at about 4,300 [LLaMA3Q]. Compare the gaps, not the levels: the harnesses differ. For Llama-2-7B, RTN at 4 bits added 0.26 perplexity; for LLaMA3-8B it added 2.4. The GPTQ ethics statement also says that effects on bias and other secondary measures deserve a thorough study [GPTQ].

**A contested claim: calibration overfitting.** AWQ argues that GPTQ's reconstruction step can overfit its calibration set and distort what the model learned on out-of-distribution domains [AWQ]. The GPTQ paper uses generic web text as calibration data and states that the method sees no task-specific data [GPTQ]. I did not rerun either claim; each group presents its own method favorably.

**Models differ.** The GPTQ paper observes that larger models are generally easier to quantize, with one exception, OPT-66B, which it ties to dead units in early layers, a hypothesis in a footnote [GPTQ]. LLM.int8 found outliers in channels at one scale [LLMint8]; my GPT-2 test found them in a few channels of the first token. A recipe validated on one model is a hypothesis about another.

**What my experiments are.** The GPT-2 results are one 124-million-parameter model, on 10,000 tokens of docstring text, with fake quantization on a CPU: they show mechanisms, not speeds or the behavior of a 70B model. The toy ranking of AWQ over GPTQ is a property of synthetic data, and the CPU timing is one machine's run. Vendor and author speedups (KIVI's 2.6 times, SmoothQuant's 1.56 times, vLLM's 1.6 times, TinyChat's 3 times) come from the party that built the thing.

**The edge of the range.** The GPTQ paper reports about 2.2 to 2.6 bits per weight with small groups on the largest models, and ternary weights with groups of 8 at perplexity 9.20 on OPT-175B against 8.34 in 16 bits, an encouraging first step in the authors' words [GPTQ]. Nothing I opened shows these settings hold beyond perplexity.

**Open.** How quality loss varies by task across bit widths; whether W8A8 or weight-only is better for a given workload (the sources I opened do not rank them); how much domain-specific calibration data helps; and what quantization does to long-context and tool-use behavior, which no source I opened measures.

## In practice

**Loading a quantized checkpoint.** In vLLM, a pre-quantized checkpoint loads by name, and the engine reads its quantization config. For FP8 the documentation shows a flow with `llm-compressor` (apply `FP8_DYNAMIC` to all linear layers except `lm_head`, save), then `LLM("./Meta-Llama-3-8B-Instruct-FP8-Dynamic")`, and an evaluation with `lm_eval` that must pass `add_bos_token=True`, because quantized models can be sensitive to a missing start token. Online FP8 without calibration is `quantization="fp8_per_tensor"`, which the page says gives limited latency improvements [vLLM]. I did not run these (they need a GPU and downloaded models).

```text
from vllm import LLM
llm = LLM("./Meta-Llama-3-8B-Instruct-FP8-Dynamic")            # a pre-quantized checkpoint, not run here
llm_kv = LLM("meta-llama/Llama-3.1-8B-Instruct", kv_cache_dtype="fp8")   # quantized cache; scales default to 1.0 without calibration
```

**In a code review or design review, look for:** a quality claim based on perplexity alone; a speedup quoted with no batch size, GPU count or kernel; "4-bit" sizes that leave out scales and the unquantized embeddings; a calibration set unlike production traffic; a quantized checkpoint swapped in without re-running the evaluation gate; an engine or kernel upgrade with no re-measurement; and a freed memory budget that nobody re-spent.

**Metrics to watch.** Task scores with confidence intervals against the 16-bit baseline; the flip rate between baseline and quantized answers; tokens per second and p99 latencies at your serving batch, not batch 1; cache usage and preemptions after the change.

**Common mistakes.** Benchmarking at batch 1 and shipping at batch 64; reading "weight-only does not help prefill" as "quantization does not help prefill"; trusting a 250-question test for a one-point difference; comparing speedups across different GPU counts.

## Explain it back

<details><summary>Prompt: Explain to a colleague why a 4-bit model is about four times smaller but not four times faster, and when it is not faster at all.</summary>

A good explanation covers:

- Size is 4.16 bits per weight with scales and zero points, so 3.85 times smaller than 16 bits, not 4.
- Decode at small batch is a weight-read problem, so fewer bytes means a faster pass, up to the byte ratio.
- The knee falls to 39 tokens on the course GPU: above it the pass is arithmetic-bound and weight-only quantization saves little time.
- Unpacking costs arithmetic, so a poor kernel can make it slower; the memory saving still pays for more cache and more users.
</details>

<details><summary>Prompt: Explain activation outliers and three ways to handle them.</summary>

A good explanation covers:

- A few channels, or a few channels of one token, are tens of times larger than the rest, so one scale for the whole tensor leaves ordinary channels only a few levels.
- Per-token scales fix outliers confined to a few tokens; per-channel scales fix outliers that persist in channels but have no integer kernel. In the GPT-2 test both fixed it.
- LLM.int8 keeps outlier dimensions (threshold 6.0, about 0.1 percent) in 16 bits and the rest in 8.
- SmoothQuant divides activation channels and multiplies the weights by the same factor, moving the difficulty to the weights.
- Which one fits depends on the model; look at the ranges first.
</details>

<details><summary>Prompt: Explain what GPTQ does to the weights that are not yet rounded, and why.</summary>

A good explanation covers:

- The goal is a layer output close to the original, so errors in correlated input channels can cancel.
- The Hessian $2XX^\top$ is the curvature of the output error; its inverse tells how to compensate.
- Round a column, measure its error, add a correction to later columns in proportion to the inverse-Hessian column, then round those.
- The two-column example: round to nearest gave an error of 0.0292, GPTQ 0.0107.
</details>

## Interview questions

<details><summary>Question: Quantize the weights 0.12, -0.35, 0.08, 0.91, -0.05, 0.22, -0.60, 0.31 to 4 bits: give the scale, zero point and worst error. Then: what is the real size of a "4-bit" 70B model with groups of 128?</summary>

**Model answer.** The range is $0.91 - (-0.60) = 1.51$, so the scale is $1.51/15 = 0.1007$ and the zero point is $\text{round}(0.60/0.1007) = 6$. The integers are 7, 3, 7, 15, 6, 8, 0, 9, and the worst error is 0.050, just under half a step (0.0503). For the model: with a 16-bit scale and a 4-bit zero point per group of 128, it is $4 + 20/128 = 4.16$ bits per weight, so $70 \times 10^9 \times 4.16/8 = 36.4$ GB, against 140 GB in 16 bits. It fits on one 80 GB GPU with room for a cache.

**Common weak answer.** "4 bits times 70 billion is 35 GB." It omits the scales and zero points, and that is one layout: symmetric schemes store no zero point and MX formats use a shared 8-bit scale.

**Follow-up.** What happens to the group overhead at group size 8? It is $20/8 = 2.5$ extra bits per weight, so a "4-bit" model costs 6.5 bits.
</details>

<details><summary>Question: Compare weight-only (W4A16) with weights-and-activations (W8A8 or FP8): which bottleneck does each attack? Why does W4A16 barely help a high-batch deployment, and how can a 4-bit model be slower than 16-bit at batch 256?</summary>

**Model answer.** The knee is where arithmetic time equals weight-read time: $B_{\text{crit}} = (C/W)(b_w/16)$. W4A16 cuts the bytes read, so it lowers the knee to 39 tokens on the course GPU: below it passes are faster, above it the pass is compute-bound and the time is unchanged, though memory is still freed for cache. W8A8 or FP8 also runs the arithmetic in 8 bits, which raises the compute ceiling on hardware with a faster 8-bit path, so prefill and large batches speed up. At batch 256 the 4-bit pass is compute-bound, and unpacking weights adds arithmetic, so it can be slower than 16-bit: in llama.cpp's table prompt processing is 0.89 times while generation is 2.47 times faster, and my CPU test showed no int8 path beating float32.

**Common weak answer.** "Quantization saves time only when the work waits on memory." True for weight-only, false for low-precision arithmetic.

**Follow-up.** What changes the answer on an H100? The dense BF16 knee is about 295 tokens, so W4A16 stays useful up to about 77 and W8A8 doubles the compute ceiling.
</details>

<details><summary>Question: What are activation outliers, why do they make W8A8 hard, and how do LLM.int8 and SmoothQuant deal with them?</summary>

**Model answer.** A few channels, in some models about 0.1 percent of dimensions, are tens of times larger than the rest and persist across tokens. A per-tensor scale is set by the largest value, so ordinary channels get a few levels ($2^8 m_i/m$); in OPT-6.7B per-tensor INT8 drops average accuracy from 64.9 to 39.9 percent. LLM.int8 uses per-row and per-column scales and keeps dimensions above a threshold of 6.0 in 16 bits. SmoothQuant divides each activation channel by $s_j = \max|X_j|^\alpha/\max|W_j|^{1-\alpha}$ and multiplies the weights by it, moving the difficulty to the easy weights; the factor folds into the LayerNorm. In my GPT-2 test they sat in a few channels of the first token, and per-token or per-channel scales fixed it.

**Common weak answer.** "Clip the outliers." Zeroing the outlier dimensions degraded perplexity by 600 to 1,000 percent.

**Follow-up.** Why not per-channel activation scales? They cannot be factored out of an integer matrix product, so there is no efficient kernel.
</details>

<details><summary>Question: Explain GPTQ: what is minimized, why the Hessian, and what the update is.</summary>

**Model answer.** For each row it minimizes the layer's output error $\|wX - \hat wX\|^2$ on calibration data. The Hessian of that error, $H = 2XX^\top$, describes how errors in different weights interact. After rounding weight $q$ with error $\varepsilon$, the best change for the others is $\varepsilon H^{-1}_{:,q}/[H^{-1}]_{qq}$, from a Lagrange multiplier problem. GPTQ rounds columns in a fixed order, applies the update to the later columns, works 128 columns at a time, and uses a Cholesky factor of the inverse Hessian with 1 percent damping. In the two-column example the error fell from 0.0292 to 0.0107.

**Common weak answer.** "It rounds the important weights more carefully." It does not choose important weights; it compensates rounding errors through correlations.

**Follow-up.** Why is a fixed column order acceptable? The paper found greedy order barely helped on large layers, and a fixed order lets all rows share one inverse-Hessian update.
</details>

<details><summary>Question: Explain AWQ: why activation-aware, and why scaling instead of mixed precision?</summary>

**Model answer.** A weight's effect on the output is its value times the activation, so channels fed by large activations are the salient 0.1 to 1 percent. Keeping them in 16 bits is awkward for hardware, so AWQ multiplies the channel's weights by $s>1$ and divides the activation by $s$: the product is unchanged and the relative rounding error falls by about $1/s$. Too large an $s$ stretches the group's range, so it searches $s = s_X^\alpha$ over a grid of $\alpha$. On OPT-6.7B at 3 bits, perplexity went from 23.54 to 11.92 at $s=2$, against 11.39 for keeping 1 percent in 16 bits. No backpropagation is needed.

**Common weak answer.** "It protects the largest weights." The paper reports that choosing by weight size does about as well as random.

**Follow-up.** How does it relate to SmoothQuant? The same identity with a different aim: protect weights while activations stay 16-bit, against making activations quantizable (my reading).
</details>

<details><summary>Question: Choose a format for (a) an H100 API at high throughput, (b) a 70B model on one GPU, (c) a laptop.</summary>

**Model answer.** (a) FP8 W8A8: Hopper has the hardware, the compute ceiling rises, and the dynamic recipe needs no calibration data; check outliers and quality. (b) W4A16 with GPTQ or AWQ: 36.4 GB of weights leave 29.6 GB for cache on one 80 GB GPU, about 90,000 tokens, where 16 bits need four GPUs. (c) GGUF k-quants such as Q4_K_M, about 4.9 bits per weight in llama.cpp's table. In each case run the quality gate and benchmark at the serving batch.

**Common weak answer.** "Always the smallest, 4-bit." For a high-throughput service, the speed is set by arithmetic, and 4-bit weight-only gives little, while quality risk rises on newer models.

**Follow-up.** Which hardware runs FP8 W8A8 natively? Compute capability 8.9 or higher; older GPUs run FP8 weight-only through Marlin.
</details>

<details><summary>Question: How do you prove a quantized model is safe to ship?</summary>

**Model answer.** Perplexity is a smoke test, not a gate: for Llama-2-7B the three methods differ by under 0.15 perplexity but by up to 2.5 points on GSM8K. Build a fixed suite of your own tasks, including long context and format checks. Run baseline and quantized on the same items and compare paired, with a confidence interval. Size it with $n = (z_{\alpha/2}+z_\beta)^2\,\text{Var}(\text{paired difference})/\delta^2$: a 1-point drop at 77 percent accuracy needs about 27,800 questions unpaired but 4,700 at a 6 percent flip rate, and 250 questions give a standard error of 2.7 points. Block on regression and repeat after any kernel or engine change.

**Common weak answer.** "Perplexity went up by 0.1, so it is fine." Perplexity averages next-token loss and can hide failures on tasks that need exact steps.

**Follow-up.** Why is the paired interval narrower? Both models answer the same items, so item difficulty cancels: in my GPT-2 test the paired interval excluded zero for W4A16 while the unpaired one spanned $\pm 0.2$.
</details>

<details><summary>Question: Quantizing the KV cache against quantizing weights: what differs? And why is post-training quantization the default?</summary>

**Model answer.** The cache grows with batch and context and is read for every token, so at long context it dominates memory traffic, and weight-only quantization leaves it untouched. KIVI reports keys want per-channel groups and values per-token; in my GPT-2 test keys at 2 bits gave 22.30 perplexity per channel against 40.25 per token. PTQ is the default because it needs no retraining or labeled data, while quantization-aware training needs a training pipeline and hyperparameter search [Nagel].

**Common weak answer.** "It is the same as weights." The cache is written at run time, so its scales are dynamic or calibrated.

**Follow-up.** What did GPT-2 say about values? No clear winner between layouts (21.40 against 21.09 at 2 bits), so I could not confirm KIVI's rule for values.
</details>

## Check yourself

<details><summary>Quantize to 3 bits (8 levels) a group whose weights range from -0.6 to 0.9. What is the scale?</summary>The scale is the range divided by the number of steps, $2^3 - 1 = 7$. The range is 1.5, so the scale is $1.5 / 7 = 0.214$. The largest rounding error is half of that, 0.107.</details>

<details><summary>Why does one very large weight in a group hurt the accuracy of the others?</summary>The scale is set by the range of the group, so the large weight widens the range and makes every step coarser. The small weights are then rounded to a coarse grid and lose more precision. A smaller group confines this damage to its own members.</details>

<details><summary>How big is a 70-billion-parameter model with 4-bit weights and groups of 128, using a 16-bit scale and a 4-bit zero point per group?</summary>The cost is $4 + 20/128 = 4.16$ bits per weight. $70 \times 10^9 \times 4.16 / 8 = 36.4$ GB, against 140 GB in 16-bit form. It fits on one 80 GB GPU, with room for a cache.</details>

<details><summary>On an H100 with 989.5 dense BF16 TFLOP/s, 1,979 dense FP8 TFLOP/s and 3.35 TB/s, where is the knee for FP8 weights and FP8 arithmetic?</summary>$B_{\text{crit}} = (1{,}979 \times 10^{12} / 3.35 \times 10^{12}) \times 8/16 = 295$ tokens, the same as 16-bit weights with BF16 arithmetic, but the compute ceiling above it is twice as high.</details>

<details><summary>An activation tensor has three channels 20 times larger than the others. Why does one per-tensor 8-bit scale hurt, and what is one remedy?</summary>The largest value sets the step, so the ordinary channels use only a few of the 256 levels (the median channel of the toy got about 12). Remedies: smooth the channels with $s_j$ folded into the previous LayerNorm, or keep the outlier channels in 16 bits as LLM.int8 does.</details>

## References
