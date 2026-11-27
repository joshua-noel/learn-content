---
format: 2
course: training-and-fine-tuning
order: 2
slug: the-training-loop
title: The training loop
promise: Trace one training step from batch to updated weights, finish a memory and compute bill (including activations and precision), and say what the optimizer, the schedule, the clip, the loss normalization and the checkpoint each protect against.
visibility: public
video: false
minutes: 52
objectives:
  - List the five moves in a training step and say what is stored in memory between steps
  - Compute three AdamW steps by hand for one parameter, and explain why the step size is close to the learning rate
  - Finish a memory bill for a full fine-tune, including activations, and say what mixed precision, loss scaling and fp32 master weights each do
  - Show that gradient accumulation equals a larger batch only if the loss is normalized by the total token count, and write the PyTorch loop that does it
  - Explain what a warmup, a cosine or constant-plus-cooldown schedule, gradient clipping and a checkpoint each protect against, and list what to do when the loss spikes
prerequisites: [data-curation, next-token-prediction]
sources:
  - { id: AdamW, title: "Decoupled Weight Decay Regularization (arXiv 1711.05101)", url: "https://arxiv.org/abs/1711.05101", used_for: "Algorithm 2 (Adam with L2 vs. decoupled weight decay), section 2" }
  - { id: GPT3, title: "Language Models are Few-Shot Learners (arXiv 2005.14165)", url: "https://arxiv.org/abs/2005.14165", used_for: "Table 2.1 and appendix B (optimizer, schedule, clipping, batch size ramp), appendix D (compute)" }
  - { id: CS336, title: "Stanford CS336: Language Modeling from Scratch, lecture 2 (resource accounting) notes", url: "https://cs336.stanford.edu/", used_for: "FLOP counting for forward and backward, optimizer memory, training-loop structure" }
  - { id: Llama3, title: "The Llama 3 Herd of Models (arXiv 2407.21783)", url: "https://arxiv.org/abs/2407.21783", used_for: "section 3.4.1 (schedule and batch size), section 3.3 (checkpoint size per GPU, annealing and averaging)" }
  - { id: ZeRO, title: "ZeRO: Memory Optimizations Toward Training Trillion Parameter Models (arXiv 1910.02054)", url: "https://arxiv.org/abs/1910.02054", used_for: "section 3 (bytes per parameter, activation checkpointing)" }
  - { id: T5, title: "Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer (arXiv 1910.10683)", url: "https://arxiv.org/abs/1910.10683", used_for: "section 3.1.2 (learning-rate schedule choice)" }
  - { id: MixedPrecision, title: "Mixed Precision Training (Micikevicius et al., arXiv 1710.03740, ICLR 2018)", url: "https://arxiv.org/abs/1710.03740", used_for: "sections 3.1 and 3.2 (fp32 master weights, loss scaling, the 2^-24 and 65,504 limits)" }
  - { id: PyTorchAMP, title: "Automatic Mixed Precision examples (PyTorch 2.15 documentation, last updated 7 May 2026)", url: "https://docs.pytorch.org/docs/2.15/notes/amp_examples.html", used_for: "GradScaler with unscale_ before clipping, and gradient accumulation with scaled gradients" }
  - { id: ActRecompute, title: "Reducing Activation Recomputation in Large Transformer Models (Korthikanti et al., arXiv 2205.05198)", url: "https://arxiv.org/abs/2205.05198", used_for: "section 4 (activation memory per layer), section 5 (selective recomputation), Table 2" }
  - { id: HFAccum, title: "Fixing Gradient Accumulation (Hugging Face blog, 16 October 2024)", url: "https://huggingface.co/blog/gradient_accumulation", used_for: "the loss must be divided by the total number of non-padding tokens across the accumulation step" }
  - { id: NoiseScale, title: "An Empirical Model of Large-Batch Training (McCandlish et al., arXiv 1812.06162)", url: "https://arxiv.org/abs/1812.06162", used_for: "simple noise scale (equation 2.9) and critical batch size" }
  - { id: MuP, title: "Tensor Programs V: Tuning Large Neural Networks via Zero-Shot Hyperparameter Transfer (Yang et al., arXiv 2203.03466)", url: "https://arxiv.org/abs/2203.03466", used_for: "muTransfer: optimal hyperparameters stable across model size under muP" }
  - { id: WSD, title: "Scaling Laws and Compute-Optimal Training Beyond Fixed Training Durations (Hägele et al., arXiv 2405.18392v3, NeurIPS 2024)", url: "https://arxiv.org/abs/2405.18392", used_for: "constant learning rate with cooldown (warmup-stable-decay) against cosine" }
  - { id: PaLM, title: "PaLM: Scaling Language Modeling with Pathways (arXiv 2204.02311)", url: "https://arxiv.org/abs/2204.02311", used_for: "section 4.1 and appendix B (MFU and the attention term), section 5.1 (loss spikes and the rewind-and-skip fix), z-loss" }
  - { id: OLMo2, title: "2 OLMo 2 Furious (arXiv 2501.00656)", url: "https://arxiv.org/abs/2501.00656", used_for: "section 3 (pretraining stability: repeated n-grams, QK-norm, z-loss, no decay on embeddings, AdamW epsilon)" }
  - { id: Adafactor, title: "Adafactor: Adaptive Learning Rates with Sublinear Memory Cost (arXiv 1804.04235)", url: "https://arxiv.org/abs/1804.04235", used_for: "factored second moments" }
  - { id: Adam8bit, title: "8-bit Optimizers via Block-wise Quantization (arXiv 2110.02861)", url: "https://arxiv.org/abs/2110.02861", used_for: "8-bit optimizer state" }
  - { id: RAdam, title: "On the Variance of the Adaptive Learning Rate and Beyond (arXiv 1908.03265)", url: "https://arxiv.org/abs/1908.03265", used_for: "a variance explanation for warmup" }
  - { id: PostLN, title: "On Layer Normalization in the Transformer Architecture (arXiv 2002.04745)", url: "https://arxiv.org/abs/2002.04745", used_for: "Post-LN gradients at initialization and why warmup helps" }
  - { id: AdamSGD, title: "Noise Is Not the Main Factor Behind the Gap Between SGD and Adam on Transformers (arXiv 2304.13960)", url: "https://arxiv.org/abs/2304.13960", used_for: "why Adam beats SGD on language models" }
  - { id: DeepSeekV3, title: "DeepSeek-V3 Technical Report (arXiv 2412.19437)", url: "https://arxiv.org/abs/2412.19437", used_for: "FP8 mixed-precision training framework validated on a very large model" }
  - { id: DCP, title: "Distributed Checkpoint (PyTorch 2.15 documentation, last updated 8 July 2026)", url: "https://docs.pytorch.org/docs/2.15/distributed.checkpoint.html", used_for: "per-rank shards and asynchronous saving" }
checked: 2026-11-25
---
## In brief

Picture a person learning to throw darts blindfolded, with a friend who calls out how far each throw missed. The routine is simple. Throw. Hear the miss. Work out which way to nudge your arm. Nudge it a little. Throw again.

That is the whole of training a language model, repeated a million times. "Throw" is the model guessing the next word. The friend's call is a single number saying how wrong the guess was. The nudge is a tiny change to millions of adjustable numbers, each pushed in the direction that would have made the guess less wrong.

A handful of details decide whether it works. How big each nudge is: small at the start, larger in the middle, small again at the end. A rule capping any single nudge, so a freak miss does not make you jerk your arm. The precision you keep your notes in: round too coarsely and small nudges vanish. How many throws you average before you move. And a way to pause and resume, so a power failure after three weeks costs minutes, not weeks.

Where the analogy breaks: your arm has a few joints and you feel which one to move. A model has hundreds of billions of adjustable numbers and no feeling at all. A piece of arithmetic called backpropagation works out, for each number separately, which way to push it. Nothing in the process understands the task. It just reduces the miss. This lecture takes the loop apart, computes what it costs in memory and compute, and shows the places where it silently goes wrong.

## 1. One step in five moves, and what stays in memory

Training is one small procedure repeated hundreds of thousands of times. Sample a batch of text. Run the model forward to get a **loss**, one number measuring how badly it predicted the next token. Run backward to get a **gradient** for every weight, the direction that would reduce the loss. Clip the gradient if it is huge. Let the **optimizer** turn gradients into a small update.

1. **Batch.** Draw a batch of token sequences from the training mix. GPT-3's largest model used 3.2 million tokens per batch [GPT3].
2. **Forward.** Run the model on the batch and compare each predicted next-token distribution with the token that actually came next.
3. **Backward.** Compute the gradient of the loss with respect to every weight.
4. **Clip.** If the length of the whole gradient (its global norm) exceeds a limit, scale it down. GPT-3 clipped at 1.0 [GPT3].
5. **Update.** The optimizer changes each weight by a small amount.

Then reset the gradients to zero and go back to step 1. Between steps, the weights, the gradient buffers and the optimizer's state stay in GPU memory.

![[diagram: 02-training-step | One training step: five moves, and the memory that persists between steps.]]

Everything else in training is bookkeeping around that loop: a schedule for how big the update may be, a number format for each tensor, memory for the optimizer's running averages, a way to count tokens so that averaging many small batches equals one large one, and checkpoints so that a crash costs minutes and not weeks.

## 2. The loss, and a gradient you can trust

For language models the loss is **cross-entropy**: the average of $-\ln p$ over every position, where $p$ is the probability the model gave to the token that actually followed. A model that spreads probability evenly over $V$ tokens gets a loss of $\ln V$ at every position. A perfect model gets 0. The exponential of the loss is the **perplexity**: the number of equally likely choices the model is effectively unsure among. At the start of training, perplexity is $V$. A loss far from $\ln V$ at step 0 usually means a bug.

The curve below is real. It comes from a small character-level model with 21 characters, trained with the loop in section 11. It starts at $\ln 21 = 3.04$ (perplexity 21, a uniform guess) and falls to 1.218 (perplexity 3.4). Counting how often each character follows each other character in the same text gives the best any such model can do: 1.203. The training run gets within 0.015 of it.

![[diagram: 02-loss-curve | Loss over 600 steps for a small model: from a uniform guess to near the best possible.]]

The gradient of this loss has a simple form. For one position with logits $z$, probabilities $p = \text{softmax}(z)$ and a one-hot target $y$, the loss is $-\ln p_y = -z_y + \ln\sum_j e^{z_j}$. Differentiate each term: the first gives $-y$, the second gives $e^{z_i}/\sum_j e^{z_j} = p_i$. So

$$\frac{\partial L}{\partial z} = p - y,$$

the probabilities minus the one-hot target, divided by the batch size when the loss is averaged. The model is pushed to raise the logit of the right token by exactly as much as it was short of probability 1, and to lower the others in proportion to their probability. Everything upstream of the logits is the chain rule applied to this vector.

You should never trust a hand-written backward pass without a numerical check. For the small model, the gradient with respect to the logit table is `(softmax − one_hot) / batch`. Comparing it with a central finite difference, $(L(w + \varepsilon) - L(w - \varepsilon))/2\varepsilon$ with $\varepsilon = 10^{-6}$, over every entry of the table gave a maximum absolute difference of $4.6 \times 10^{-10}$. This was one run at one point: logits drawn with NumPy's `default_rng(5)` at scale 0.1 and a 64-character batch from the same generator; another random point gave $5.7 \times 10^{-10}$. That is the standard test and it takes ten lines.

## 3. What a step costs: 6NT, the attention term and MFU

A forward pass uses each parameter in one multiply and one add per token, about $2N$ operations; the backward pass costs about twice that. Training compute is therefore about

$$\text{FLOPs} \approx 6\,N\,T,$$

where $N$ is the number of parameters and $T$ is the number of training tokens. The derivation, and what the formula is used for in scaling laws, belong to lecture 7 of How Language Models Work (scaling laws); here it is a tool. It tells you the bill before you start. The CS336 notes derive it for simple multilayer networks and call it a good approximation for Transformers at short context lengths [CS336].

"Short context lengths" matters. The formula counts only the matrix products that use parameters. Attention also multiplies queries by keys and weights by values, which use no parameters and grow with the context. The PaLM paper's appendix gives the count per token as $6N + 12\,L\,H\,Q\,T$, where $L$ is layers, $H$ heads, $Q$ the head dimension and $T$ the sequence length [PaLM]. For a 7B-shaped model that second term is 15% of the first at a 4K context and about five times the first at 128K (the code in the worked example computes both). At long context, 6NT undercounts.

**Model FLOPs utilization (MFU)** is how well a run uses its hardware: the model FLOPs per token times the observed tokens per second, divided by the peak FLOPs of all the chips. PaLM defines it to count only the operations that the forward and backward pass require and not any recomputation, which lets runs be compared across systems; the same paper's hardware FLOPs utilization includes recomputation and is higher (57.8% against 46.2% for PaLM 540B) [PaLM]. MFU is the number to read off a log line: tokens per second, times FLOPs per token, over peak. A low MFU says your GPUs wait: for data, for the network or for memory.

## 4. AdamW and what it keeps

Plain gradient descent subtracts a fraction of the gradient. Large models use **Adam** and its variant **AdamW**, which keep two running averages for every weight: $m$, the average of recent gradients (a direction with momentum), and $v$, the average of recent squared gradients (a measure of how large that weight's gradients usually are). The update divides one by the square root of the other [AdamW]:

$$\theta \leftarrow \theta - \eta_t\left(\alpha \, \frac{\hat m_t}{\sqrt{\hat v_t} + \epsilon} + \lambda\,\theta\right)$$

Here $\theta$ is one weight, $\alpha$ is the learning rate, $\eta_t$ is the schedule multiplier at step $t$, $\hat m_t$ and $\hat v_t$ are the two averages with a start-up correction, $\epsilon$ is a tiny constant that prevents division by zero, and $\lambda$ is the **weight decay**, a small pull of every weight toward zero. AdamW applies that pull separately from the gradient part, rather than adding it to the gradient. GPT-3's recipe used $\beta_1 = 0.9$, $\beta_2 = 0.95$ and $\epsilon = 10^{-8}$, with weight decay 0.1 [GPT3]. These are the decay rates of the two running averages.

The consequence is easy to miss. Dividing by $\sqrt{\hat v_t}$ means the step size is set by $\alpha$, not by the gradient's scale. When a weight's gradients are steady, it moves by about $\alpha$ per step; when they are noisy, it moves less. The worked example shows the steady case with numbers.

**The cold-start step.** The running averages start at zero. After one step, $m_1 = (1 - \beta_1) g_1 = 0.1\, g_1$, ten times too small, and $v_1 = 0.001\, g_1^2$, a thousand times too small. Dividing by $1 - \beta_1^t$ and $1 - \beta_2^t$ undoes that exactly at $t = 1$, and at step 1 the update becomes $\alpha\, g/(|g| + \epsilon)$, which is $\pm\alpha$: every weight with a nonzero gradient moves by exactly the learning rate. This has a practical consequence for resuming. I ran the NumPy loop of section 11 to step 300, then took step 301 two ways on the same batch: with the saved moments, and with weights only (moments zero, step counter reset to 1, the schedule still at step 301). The mean update over the touched weights was 0.00274 with the saved state and 0.02859 without it, which is the learning rate at step 301. That is 10.4 times larger. This is one run with seed 0. In this tiny model the loss did not spike, because an optimizer that takes bigger steps down a smooth loss is harmless. Nothing guarantees a large model is as forgiving, which is why checkpoints store optimizer state (section 10 repeats the test in PyTorch).

**L2 versus decoupled decay.** Before AdamW, "weight decay" in Adam was implemented as L2 regularization: add $\lambda'\theta$ to the gradient, then run Adam. For SGD that is equivalent to shrinking the weights directly. For adaptive methods it is not [AdamW]. With L2, the decay term enters $\hat m$ and gets divided by $\sqrt{\hat v}$ along with the loss gradient, so for a constant weight the decay's share of each step is $\alpha\lambda'\theta/(\sqrt{\hat v} + \epsilon)$. Take $\alpha = 0.01$, $\lambda' = 0.1$, $\theta = 1$. A weight whose gradients are about 10 is shrunk by $10^{-4}$ per step; one whose gradients are about 0.1 by $10^{-2}$, a hundred times faster. With decoupled decay the shrink is $\eta_t\lambda\theta$, the same for both weights. (PyTorch's AdamW multiplies the decay by the learning rate, `param.mul_(1 - lr * weight_decay)`, as the 2.15 source shows, with a default decay of 0.01. Either way it does not depend on the gradient.) So L2 inside Adam regularizes weights with large gradients less than weights with small gradients: the inequivalence the paper names [AdamW]. Llama 3's scaling-law runs set "the weight decay at each step to 0.1 times the learning rate at that step" [Llama3].

**Which parameters get decay.** Decay is a pull toward zero, and a pull toward zero on a LayerNorm gain or a bias has no regularizing meaning. Common recipes put only the weight matrices in the decay group; the PyTorch loop of section 11 does that with two parameter groups. OLMo 2 goes further and turns decay off for embeddings: with decay at 0.1 times the learning rate its token embeddings shrank to very small norms, which can produce large gradients in the early layers, and with decay off the embedding norms settled in a healthy range [OLMo2].

**Why Adam and not SGD.** On language models Adam beats SGD by a wide margin. A popular explanation was heavy-tailed gradient noise, which Adam's normalization handles better. Kunstner et al. test it by raising the batch size to the entire dataset to remove the noise and find the gap persists: Adam improves with larger batches, SGD benefits less, and Adam's large-batch behavior resembles sign descent with momentum [AdamSGD]. So the cause is not the noise; the paper leaves the full explanation open.

**When the state does not fit.** Adam's $m$ and $v$ are 8 of the 16 bytes per parameter in the accounting of section 6. Adafactor keeps only per-row and per-column sums of the second-moment average for each weight matrix and estimates the per-parameter values from them, which shrinks that part of the state to a small fraction of its size [Adafactor]. 8-bit Adam stores $m$ and $v$ in 8 bits with block-wise dynamic quantization and reports 32-bit performance on tasks including 1.5B-parameter language modeling [Adam8bit]. Lecture 6 returns to optimizer memory with QLoRA's paged optimizers.

## 5. Number formats: mixed precision, loss scaling and master weights

A float has a sign, an exponent and a mantissa. The exponent sets the range; the mantissa sets the spacing between neighbors. Training uses three formats, drawn below. All numbers come from `torch.finfo`.

![[diagram: 02-precision-formats | fp16 spends its bits on spacing and has a small range; bf16 keeps fp32's range and has coarse spacing.]]

**Mixed precision** means keeping different tensors in different formats: fast 16-bit arithmetic for the matrix products, and 32-bit where precision matters. Micikevicius et al. describe the original recipe: weights, activations and gradients are stored in fp16, and "an FP32 master copy of weights is maintained and updated with the weight gradient during the optimizer step", with an fp16 copy used for each forward and backward pass [MixedPrecision]. Two fixes make fp16 work.

**Loss scaling fixes range.** Gradients are mostly tiny. In fp16 anything below $2^{-24}$ becomes zero; the paper found about 5% of one network's weight gradients below that, and a detector network that diverged without scaling matched fp32 once its gradients were scaled by 8 [MixedPrecision]. The fix is to multiply the loss by a scale factor $S$ before the backward pass, so that every gradient is $S$ times larger and fits in range, and to divide by $S$ again before the update. The factor must keep the largest gradient times $S$ below 65,504, fp16's maximum; an overflow makes infinities and NaNs "which will irreversibly damage the weights after an update", so a step with overflow is skipped [MixedPrecision]. PyTorch's `GradScaler` automates this: in PyTorch 2.15 it starts at a scale of 65,536 by default, skips any step whose gradients contain an infinity or NaN and halves the scale when that happens, and doubles it after 2,000 clean steps. The order matters when you clip. Clipping works on the true gradient norm, so you unscale first: `scaler.scale(loss).backward()`, then `scaler.unscale_(optimizer)`, then `clip_grad_norm_`, then `scaler.step(optimizer)` and `scaler.update()` [PyTorchAMP]. Under gradient accumulation, the gradients stay scaled and the scale stays fixed while an effective batch accumulates; unscale once, just before the step [PyTorchAMP].

**Master weights fix resolution.** The second problem is that a small update added to a large weight can vanish. In fp16, with 10 mantissa bits, an update is lost when the weight is at least 2,048 times larger than it, and training the speech model with fp16 weights instead of an fp32 master copy lost 80% of relative accuracy [MixedPrecision]. bf16 has only 7 mantissa bits, so its spacing near 1.0 is 0.0078, and the problem arrives sooner.

**bf16 trades resolution for range.** bf16 has fp32's 8 exponent bits, so it covers fp32's range and gradients do not underflow where fp16's would. That is why bf16 training usually does without a loss scaler; PyTorch's documentation ties gradient scaling to float16 gradients [PyTorchAMP]. The cost is coarse spacing, so bf16 training still keeps fp32 master weights and fp32 optimizer state. DeepSeek-V3 goes a step further, with an FP8 mixed-precision framework that it validates on a very large model [DeepSeekV3].

The code below shows all three effects with real PyTorch 2.15 on a CPU: the format limits, the underflow and its repair, and the lost updates.

```python
import torch
print("torch", torch.__version__)

for dt in (torch.float32, torch.float16, torch.bfloat16):
    i = torch.finfo(dt)
    print(f"{str(dt):15s} largest {i.max:.3g}  smallest normal {i.tiny:.3g}  spacing near 1.0 {i.eps:.3g}")

# 1. Range: a small gradient underflows in fp16 but not in bf16, and loss scaling rescues it.
g = torch.tensor(1e-8)
print("gradient 1e-8   fp16:", g.half().item(), " bf16:", g.bfloat16().item())
scale = 2.0 ** 16
print("scaled by 2^16  fp16:", (g * scale).half().item(), " unscaled in fp32:", ((g * scale).half().float() / scale).item())

# 2. Resolution: an update smaller than the spacing vanishes when added to a bf16 weight.
w16 = torch.tensor(1.0, dtype=torch.bfloat16)
w32 = torch.tensor(1.0)                                    # fp32 master copy
for _ in range(1000):
    w16 = w16 + torch.tensor(1e-4, dtype=torch.bfloat16)  # 1000 updates of 1e-4
    w32 = w32 + 1e-4
print("1000 updates of 1e-4  bf16 weight:", w16.item(), " fp32 master:", round(w32.item(), 4), "-> as bf16:", w32.bfloat16().item())
```

It prints the three format lines (fp16: largest 6.55e+04, spacing 0.000977; bf16: largest 3.39e+38, spacing 0.00781), then `fp16: 0.0` against `bf16: 1.0011717677116394e-08` for the gradient $10^{-8}$. Scaled by $2^{16}$ it becomes 0.000655 in fp16 and unscales in fp32 to $9.997 \times 10^{-9}$, within 0.03% of the original. Last, a thousand updates of $10^{-4}$ leave the bf16 weight at exactly 1.0, while the fp32 master copy reaches 1.1 and rounds to 1.1015625 when converted back. The second block runs a real `GradScaler` on the CPU with fp16 autocast: three steps, one of which is made to overflow.

```python
import torch, torch.nn as nn
torch.manual_seed(0)
model = nn.Linear(4, 1); opt = torch.optim.AdamW(model.parameters(), lr=1e-2)
scaler = torch.amp.GradScaler("cpu", init_scale=2.0 ** 10)
x = torch.randn(8, 4); y = torch.randn(8, 1)
for step in range(3):
    opt.zero_grad()
    with torch.autocast("cpu", dtype=torch.float16):
        loss = ((model(x) - y) ** 2).mean() * (1e6 if step == 1 else 1.0)   # step 1: make the scaled loss overflow fp16
    scaler.scale(loss).backward()
    scaler.unscale_(opt)                                   # gradients back to true size, in fp32
    gn = torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
    before = model.weight.detach().clone()
    scaler.step(opt); scaler.update()
    print(step, "scale", scaler.get_scale(), "grad norm", float(gn), "weights changed:", not torch.equal(before, model.weight))
```

It prints `0 scale 1024.0 grad norm 2.54... weights changed: True`, then `1 scale 512.0 grad norm nan weights changed: False` (the overflow was detected, the step skipped and the scale halved), then `2 scale 512.0 grad norm 2.45... weights changed: True`.

## 6. Memory: bytes per parameter, and activations

The ZeRO paper's accounting for mixed-precision Adam is 2 bytes (16-bit weights) + 2 (16-bit gradients) + 12 (32-bit master weights, $m$ and $v$) = 16 bytes per parameter, so a 1.5B-parameter model needs at least 24 GB before activations [ZeRO]. The CS336 notes count 2 + 2 + 4 + 4 = 12 bytes, with no separate master copy, and note that optimizer state is conventionally kept in 32-bit "for stability (accumulating averages over powers over many steps)" [CS336]. Both are real recipes, and they are not equally safe: the 12-byte one has no fp32 copy of the weights, so it gives up the protection that section 5's lost-update demonstration shows is needed. Check which one your framework uses.

![[diagram: 02-bytes-per-param | Optimizer state is the largest part of training memory per parameter.]]

**Activations** are the other large cost, and the only one that scales with the batch and the sequence. An activation here is any tensor created in the forward pass and needed by the backward pass. Korthikanti et al. count them for one Transformer layer, assuming 16-bit values (and one-byte dropout masks):

$$\text{activation bytes per layer} \approx s\,b\,h\left(34 + 5\,\frac{a\,s}{h}\right),$$

where $s$ is the sequence length, $b$ the micro-batch size, $h$ the hidden size and $a$ the number of attention heads [ActRecompute]. The 34 comes from the layer's linear projections, MLP, normalizations and masks. The second term comes from the attention scores: the $s \times s$ matrix per head per sequence is stored, with its softmax output and dropout mask. It grows with the square of the sequence length, and it dominates for long sequences: at $s = 4{,}096$, $h = 4{,}096$, $a = 32$ it is 160 against 34.

I checked the formula on a real layer. The code builds a GPT-style layer in PyTorch 2.15, asks autograd for every tensor it keeps for the backward pass (with `saved_tensors_hooks`, skipping the parameters), and divides the total by $sbh$. Without dropout, the paper's count is $32 + 2as/h$ (no masks, and the softmax output doubles as the input to the value product); with dropout, it is $34 + 5as/h$.

```python
import torch, torch.nn as nn, torch.nn.functional as F
torch.manual_seed(0)
s, b, h, a = 128, 2, 256, 8                  # sequence length, micro-batch, hidden size, attention heads

class Block(nn.Module):                      # a GPT-style layer: LayerNorm, attention, LayerNorm, 4h MLP
    def __init__(self, p):
        super().__init__()
        self.ln1, self.ln2 = nn.LayerNorm(h), nn.LayerNorm(h)
        self.qkv, self.proj = nn.Linear(h, 3 * h), nn.Linear(h, h)
        self.fc1, self.fc2 = nn.Linear(h, 4 * h), nn.Linear(4 * h, h)
        self.drop = nn.Dropout(p)
    def forward(self, x):
        q, k, v = self.qkv(self.ln1(x)).view(b, s, 3, a, h // a).permute(2, 0, 3, 1, 4)
        att = self.drop(((q @ k.transpose(-1, -2)) / (h // a) ** 0.5).softmax(-1))
        x = x + self.drop(self.proj((att @ v).transpose(1, 2).reshape(b, s, h)))
        return x + self.drop(self.fc2(F.gelu(self.fc1(self.ln2(x)))))

def saved_bytes(p):
    blk = Block(p).to(torch.bfloat16).train(p > 0)
    params = {q.untyped_storage().data_ptr() for q in blk.parameters()}
    seen = {}
    def pack(t):                             # called for every tensor autograd keeps for the backward pass
        ptr = t.untyped_storage().data_ptr()
        if ptr not in params: seen[ptr] = t.untyped_storage().nbytes()
        return t
    with torch.autograd.graph.saved_tensors_hooks(pack, lambda t: t):
        blk(torch.randn(b, s, h, dtype=torch.bfloat16, requires_grad=True))
    return sum(seen.values()) / (s * b * h)  # in units of s*b*h bytes

print("no dropout :", round(saved_bytes(0.0), 1), "x sbh   (formula 32 + 2as/h =", 32 + 2 * a * s / h, ")")
print("dropout 0.1:", round(saved_bytes(0.1), 1), "x sbh   (paper's 34 + 5as/h  =", 34 + 5 * a * s / h, ")")
```

It prints 40.0 against the formula's 40.0 without dropout. With dropout 0.1 it prints 60.0 against 54.0: on this CPU run PyTorch computes dropout as a multiplication by a mask stored in the layer's dtype, 2 bytes per element, while the formula counts a 1-byte mask, and 6 more units is exactly the three masks' extra byte. PyTorch's fused dropout kernel, `native_dropout`, returns a 1-byte boolean mask, which is what the formula assumes; I did not measure which path a GPU run takes. The agreement is my own check on one layer size; real models differ in details (grouped-query attention, a gated MLP with a different width, fused kernels that never store the score matrix), so treat 34 as the order of magnitude and measure your own model.

Now you can finish a bill. The activations of all $L$ layers add up to about $L\,sbh(34 + 5as/h)$. The paper's two ways to cut it are **full recomputation**, which stores only each layer's input (about $2sbhL$) and runs the forward pass again during backward, at a cost it measured as 30 to 40% more execution time, and **selective recomputation**, which recomputes only the attention scores, the part that is cheap to compute and large to store, for a few percent of extra FLOPs (2.7% and 1.6% for GPT-3 and a 530B model) while saving 70% and 65% of activation memory for those models [ActRecompute]. ZeRO's own example is the same trade at older scale: 60 GB of activations for a 1.5B model at sequence 1,024 and batch 32 fall to about 8 GB at 33% more compute [ZeRO]. Here is the bill for a 7B model, micro-batch 4 at 4,096 tokens:

```python
# Memory bill for fully fine-tuning a 7B model, one GPU's share if nothing is sharded.
N, L, h, a, s, b = 7e9, 32, 4096, 32, 4096, 4         # parameters, layers, hidden, heads, sequence, micro-batch
GB = 1e9
states = 16 * N / GB                                   # 2 (bf16 weights) + 2 (bf16 grads) + 12 (fp32 master, m, v)
sbh = s * b * h
no_ckpt   = L * sbh * (34 + 5 * a * s / h) / GB        # Korthikanti et al., equation 1, all layers
selective = L * sbh * 34 / GB                          # attention scores not stored (recomputed or fused)
full      = L * sbh * 2 / GB                           # only each layer's input is kept
print(f"weights, gradients, optimizer: {states:.0f} GB")
print(f"activations, nothing saved away : {no_ckpt:.0f} GB")
print(f"activations, selective          : {selective:.0f} GB")
print(f"activations, full recompute     : {full:.1f} GB")

# What does the formula say about the 5as/h term as the sequence grows? (per layer, in units of sbh)
for seq in (1024, 4096, 32768):
    print(f"s={seq:6d}: 34 + 5as/h = {34 + 5 * a * seq / h:7.0f}")
```

![[diagram: 02-memory-bill | A 7B full fine-tune needs 112 GB of states and, depending on recomputation, between 4 GB and 417 GB of activations.]]

It prints 112 GB for the states and 417, 73 and 4.3 GB of activations; the per-layer factor is 74, 194 and 1,314 at 1K, 4K and 32K tokens. No single GPU has 529 GB, so a real run combines these choices with sharding (lecture 3). The states are the part you can shard; the activations are the part you can recompute; the batch and sequence length are the part you can change.

## 7. Batch size, accumulation and learning rate

The batch size sets how noisy each gradient is. McCandlish et al. define the **simple noise scale** $B_{\text{simple}} = \operatorname{tr}(\Sigma)/\lVert G\rVert^2$: the sum of the variances of the individual gradient components divided by the squared length of the true gradient (equation 2.9). It measures how large the gradient is compared with its noise, and it roughly predicts the **critical batch size**, the point at which more examples per step stop saving steps. Below it, doubling the batch nearly halves the steps needed; above it, you spend compute for little gain. They also report that the noise scale grows as the loss falls over a run [NoiseScale]. That is a reason batch sizes are ramped: Llama 3 started at 4 million tokens per batch, doubled to 8 million after 252 million tokens, and doubled again to 16 million after 2.87 trillion, and its authors give their own reason, that a smaller early batch improves stability; GPT-3 ramped from 32 thousand tokens to the full size over the first 4 to 12 billion [Llama3, GPT3].

The toy below computes the simple noise scale for the bigram model of section 11, at the start of training and at three points on the way to the optimum. It is my own computation on a tiny dataset.

```python
import numpy as np

text = ("the cat sat on the mat. the dog sat on the log. the cat saw the dog and the dog saw the cat. "
        "a bird sat on the wall and sang. the cat sat still and the bird sang on. the dog ran to the mat and sat. "
        "the sun was warm and the mat was soft. the cat and the dog slept on the warm mat until the sun went down. ") * 3
chars = sorted(set(text)); V = len(chars)
ids = np.array([chars.index(c) for c in text]); X, Y = ids[:-1], ids[1:]

def noise_scale(W):
    """B_simple = tr(Sigma) / |G|^2 for the bigram model (McCandlish et al. 2018, equation 2.9)."""
    z = W[X] - W[X].max(1, keepdims=True)
    p = np.exp(z); p /= p.sum(1, keepdims=True)
    d = p.copy(); d[np.arange(len(X)), Y] -= 1                # per-example gradient wrt its logits row
    G = np.zeros_like(W); np.add.at(G, X, d / len(X))         # the full-data gradient
    mean_sq = (d ** 2).sum(1).mean()                          # E |g_i|^2  (the input one-hot has norm 1)
    tr_sigma = mean_sq - (G ** 2).sum()                       # sum of per-example gradient variances
    loss = -np.log(p[np.arange(len(X)), Y]).mean()
    return loss, tr_sigma / (G ** 2).sum()

W = np.zeros((V, V))                                          # at initialization
loss, bs = noise_scale(W); print(f"untrained     : loss {loss:.3f}  B_simple {bs:.1f}")
# a trained model: the exact optimum of the bigram table is the empirical conditional frequencies
counts = np.ones((V, V)) * 1e-3
np.add.at(counts, (X, Y), 1.0)
for frac in (0.5, 0.9, 0.99):                                 # part of the way from the uniform guess to the optimum
    W = frac * np.log(counts / counts.sum(1, keepdims=True))
    loss, bs = noise_scale(W); print(f"{frac:.0%} of the way: loss {loss:.3f}  B_simple {bs:.1f}")
```

It prints a noise scale of 34.8 at loss 3.045, 211 at loss 1.314, 6,404 at 1.206 and 634,540 at 1.203. The trend is the paper's: the noise scale rises as the loss falls, so a batch that is large at the start is small by the end. The last number is a toy artifact: this model can reach the exact optimum of a 960-character corpus, where the true gradient is zero and the ratio diverges. A real model never gets there.

**How to choose the learning rate and batch size for a new size.** There is no formula, and the sources say so. GPT-3's table shows the pattern: the 125M model used a 0.5M-token batch and a learning rate of $6 \times 10^{-4}$; the 175B model used a 3.2M-token batch (6.4 times larger) and $0.6 \times 10^{-4}$ (10 times lower), and the authors say larger models "can typically use a larger batch size, but require a smaller learning rate", with the measured gradient noise scale guiding the batch size [GPT3]. Yang et al.'s $\mu$P (maximal update parametrization) changes how weights are initialized and scaled with width so that many optimal hyperparameters stay put as the model grows: tune on a small model and transfer. They report that hyperparameters tuned on a 40M-parameter model, transferred to 6.7B, outperformed the published 6.7B GPT-3, with a tuning cost of 7% of the total pretraining cost [MuP]. In practice: start from a published setting for a similar size, sweep the peak learning rate on a log grid at small scale, keep the batch below the measured critical size, and re-check when you change width.

**Gradient accumulation is a way to reach a large batch without the activation memory.** Run several micro-batches, add their gradients, step once. It is exactly equal to one big batch only if the loss is normalized correctly, and the default often is not. Suppose a micro-batch has $n_i$ real target tokens (the rest are padding or masked prompt, as in lecture 4), with token-mean loss $\bar L_i$. The big-batch loss is $\sum_i n_i \bar L_i / \sum_i n_i$. Dividing each micro-batch loss by the number of micro-batches gives $\tfrac{1}{k}\sum_i \bar L_i$ instead, which weights a token in a short micro-batch more than a token in a long one. Hugging Face reported exactly this bug in the Transformers trainer in October 2024 and fixed it by dividing the summed loss by the total number of non-padding tokens across the accumulation step [HFAccum]. Here it is with PyTorch, on a bigram model with unequal target counts:

```python
import torch, torch.nn.functional as F
torch.manual_seed(0)
V, S = 21, 16
emb = torch.nn.Embedding(V, V)                                   # a bigram model: row x holds the logits for the next token
x = torch.randint(0, V, (32, S)); y = torch.randint(0, V, (32, S))
lengths = torch.tensor([2] * 8 + [4] * 8 + [8] * 8 + [16] * 8)   # unequal numbers of real targets per sequence
y = y.masked_fill(torch.arange(S)[None, :] >= lengths[:, None], -100)   # -100 means "no loss here" (padding, a prompt)

def loss(xb, yb, reduction):
    return F.cross_entropy(emb(xb).view(-1, V), yb.view(-1), ignore_index=-100, reduction=reduction)

emb.zero_grad(); loss(x, y, "mean").backward()                   # one batch of 32: the target gradient
full = emb.weight.grad.clone()
total = (y != -100).sum()

def accumulate(kind):
    emb.zero_grad()
    for xb, yb in zip(x.chunk(4), y.chunk(4)):                   # four micro-batches of 8
        if kind == "mean of means": (loss(xb, yb, "mean") / 4).backward()
        else: (loss(xb, yb, "sum") / total).backward()           # divide by the tokens of the whole batch
    return emb.weight.grad.clone()

print("real targets per micro-batch:", [(yb != -100).sum().item() for yb in y.chunk(4)])
for kind in ("mean of means", "sum / total tokens"):
    g = accumulate(kind)
    print(f"{kind:18s} relative error against one big batch: {((g - full).norm() / full.norm()).item():.2e}")
```

The micro-batches hold 16, 32, 64 and 128 real targets. The mean of means has a relative gradient error of 0.62 against the one-batch gradient; sum over total tokens has $1.3 \times 10^{-7}$, float rounding. The same issue arises across GPUs: each rank averages its own tokens, and averaging those averages is the same mistake (lecture 3 covers where this limits the claim that data parallelism is exact, and lecture 4 shows why SFT data makes it matter). The token-count rule is the fix in both places.

## 8. Schedules and warmup

The learning rate is not constant. Llama 3 405B used a linear **warmup** from zero to a peak of $8 \times 10^{-5}$ over 8,000 steps, then a cosine decay to $8 \times 10^{-7}$ at 1.2 million steps [Llama3]. GPT-3 warmed up over the first 375 million tokens and decayed to 10% of its peak [GPT3].

![[diagram: 02-lr-schedule | Llama 3 405B learning-rate schedule: a short warmup, then a long cosine decay.]]

**Why warm up.** My own reading of the cold-start fact from section 4 gives warmup a concrete meaning. In the small run, the peak learning rate is 0.05 and the warmup lasts 20 steps, so the first step uses $0.05 \times 1/20 = 0.0025$. By the cold-start result every weight touched by the first batch moves by exactly that amount. With no warmup the first step would move each touched weight by 0.05, twenty times more, while the optimizer knows nothing about the typical size of any weight's gradient. Warmup lets $m$ and $v$ collect a few dozen samples before the steps become large. That is a mechanism, not a proof that every model needs it. Two published explanations point the same way. Liu et al. argue that the adaptive learning rate's variance is "problematically large in the early stage" and that warmup works as variance reduction, and propose a rectified Adam that corrects that variance [RAdam]. Xiong et al. prove that in the original Post-LN Transformer the expected gradients near the output layer are large at initialization, so a large learning rate is unstable, and that in Pre-LN Transformers the gradients are well behaved, which motivates removing the warmup [PostLN]. The papers cited for GPT-3 and Llama 3 report that they use warmup, not why.

**Cosine needs the total number of steps.** T5 used an inverse-square-root schedule and found a triangular one slightly better, but triangular needs the total steps in advance [T5]; cosine does too, which is why Llama 3's schedule is written for 1.2 million steps. That is a problem when you do not know when to stop. Hägele et al. revisit it: constant learning rate followed by a short cooldown (the **warmup-stable-decay**, or WSD, shape) matches cosine, and because it needs no total, a run can be extended or a cooldown branched from an earlier checkpoint to get a finished model at any point; they also find that averaging checkpoints gives gains along the way [WSD]. The picture shows the shapes; they are drawn from formulas, not from a run.

![[diagram: 02-wsd-schedule | Cosine fixes the end of training in advance; constant-then-cooldown can branch a finished model from any checkpoint.]]

**A real run is several runs.** Llama 3 405B had three stages: initial pre-training with the schedule above; long-context pre-training, in which the context grew in six increments from 8K to 128K tokens over about 800 billion tokens; and a final annealing stage in which the learning rate fell linearly to zero over the last 40 million tokens while the data mix shifted toward very high-quality sources. The final model is an average of checkpoints taken during that annealing [Llama3]. T5 switched settings between phases too: an inverse-square-root schedule with a peak of 0.01 for pre-training, then a constant 0.001 for fine-tuning [T5]. So a "learning-rate schedule" is often several schedules joined, and the papers describe, but in the sections I read do not ablate, how much checkpoint averaging contributes.

## 9. Clipping and loss spikes

**Clipping** rescales the whole gradient vector $g$ by $\min(1, c/\lVert g \rVert)$, where $\lVert g \rVert$ is the global norm over all parameters and $c$ is the limit. It keeps the direction and shrinks the length. The norm is global on purpose: scaling each tensor separately would change the direction of the update. Because Adam divides by the running size of the gradient, you might think it makes clipping redundant. It does not, because Adam's averages react at different speeds: $m$ has a memory of about 10 steps ($\beta_1 = 0.9$) and $v$ about 1,000 ($\beta_2 = 0.999$).

```python
import numpy as np

def steps(grads, b1=0.9, b2=0.999):
    """Adam step size in units of the learning rate, m_hat / sqrt(v_hat), for a stream of gradients of one weight."""
    m = v = 0.0; out = []
    for t, g in enumerate(grads, 1):
        m = b1 * m + (1 - b1) * g; v = b2 * v + (1 - b2) * g * g
        out.append((m / (1 - b1 ** t)) / (np.sqrt(v / (1 - b2 ** t)) + 1e-8))
    return np.array(out)

stream = [1.0] * 3000 + [100.0] + [1.0] * 5
print("beta2=0.999, no clip :", steps(stream)[3000:3006].round(2))
print("beta2=0.999, clip 3  :", steps([min(g, 3.0) for g in stream])[3000:3006].round(2))
print("beta2=0.95,  no clip :", steps(stream, b2=0.95)[3000:3006].round(2))
```

The gradient of one weight is steady at 1 for 3,000 steps, then one step has gradient 100, then it returns to 1. With $\beta_2 = 0.999$ the update on the spike step is 3.21 times the usual step $\alpha$, and the next five steps are 2.92, 2.66, 2.42, 2.21 and 2.02 times $\alpha$: the fast average $\hat m$ jumps from 1 to 10.9, while the slow average only raises $\sqrt{\hat v}$ to 3.4. If the spike is clipped to 3 first, the spike step is about 1.2 times $\alpha$. With $\beta_2 = 0.95$ and no clipping, the spike step is 0.49 times $\alpha$: a damped response. The toy is one weight with a perfectly steady gradient, so it shows the direction of the effects, not their size in a real model. GPT-3 does not say why it chose $\beta_2 = 0.95$ rather than the AdamW paper's default of 0.999, and the Llama 3 paper does not report its $\beta$ values; the toy is a plausible mechanism, not evidence for their choice.

**When the clip fires.** Do not assume it is rare. In the PyTorch run of section 11 it fired on one step of 200, but that is a toy. Log the pre-clip gradient norm (`clip_grad_norm_` returns it) and the fraction of steps that clip: a clip that fires on most steps is acting as a learning-rate cap, and a norm that creeps up over many thousands of steps is a warning. OLMo 2's earlier run showed exactly that: gradient-norm spikes that grew more frequent as the norm slowly rose, preceding loss spikes and, in the end, divergence [OLMo2].

**What to do when the loss spikes.** The papers give mitigations more than causes. Here is the order I would work in, with the source for each step.

1. **Look before acting.** Plot the pre-clip gradient norm, the loss and the learning rate around the spike. OLMo 2 found that larger spikes in the gradient norm often came before loss spikes [OLMo2]. Pull the batches at the spike: OLMo 2 found a high prevalence of long repeated n-gram sequences in them, though the same sequence spiked for a larger model but not a smaller, and for one data order but not another [OLMo2].
2. **Rewind and skip.** PaLM saw about 20 spikes in its largest run despite clipping. It restarted from a checkpoint about 100 steps before the spike and skipped roughly 200 to 500 batches; the loss did not spike again at the same point. The same batches fed from an earlier checkpoint did not spike, so the authors conclude that spikes need a combination of specific batches and a particular parameter state, not bad data alone [PaLM]. This is why you keep checkpoints and a record of the data order.
3. **Lower the pressure.** A smaller peak learning rate, a shorter $\beta_2$ memory (the toy above) or a clip threshold all damp the response. These are knobs, not explanations.
4. **Change the model, if it is yours.** PaLM added an auxiliary z-loss, $10^{-4}\log^2 Z$ with $Z$ the softmax normalizer, which keeps the normalizer near 1 and which it found improved stability [PaLM]. OLMo 2 adopted z-loss, QK-norm (normalizing queries and keys before attention), a reordered normalization, a plain initialization, no decay on embeddings and a smaller AdamW $\epsilon$ (from $10^{-5}$ to $10^{-8}$), and filtered repeated n-grams from the data [OLMo2]. Their curves before and after are in the paper; the lecture does not claim which change mattered most.

Lecture 1's n-gram filter is the data-side half of this advice.

## 10. Checkpoints and exact resume

A **checkpoint** is a saved copy of everything needed to resume. The list is longer than most first loops save:

- the weights (the master copy, if you keep one) and the optimizer state, $m$ and $v$ with the step counters;
- the learning-rate scheduler's position;
- the loss scaler's scale, for fp16;
- the position in the data (the sampler's state or the order and offset) and the random-number generators;
- the step count and any running statistics you log.

Miss one and the resume is a different run. The cold-start experiment of section 4 is the optimizer-state case. The PyTorch loop of section 11 tests all of it: it trains 200 steps straight through, then trains 100, saves, rebuilds everything from scratch with a different initialization, loads and trains 100 more, and compares. With the full checkpoint the final weights are identical (difference 0.0); with weights only, the difference is 0.129, and the optimizer, scheduler and data position all restarted. The weights-only run happened to end with a lower loss on the training text, because it replayed a warmup and a second stretch of higher learning rate. That is not a recipe; it is the reason to test a resume by comparing weights, not by looking at whether the loss seems fine.

At scale the checkpoint is a sharded object. Each rank writes only its local shards; PyTorch's Distributed Checkpoint produces at least one file per rank, handles resharding at load time so a job can resume on a different number of GPUs, and offers an asynchronous save that first copies the state to CPU memory and then writes in a separate thread, so the GPUs are not paused for the whole write [DCP]. Llama 3 reports each GPU's saved state between 1 MB and 4 GB [Llama3]. Lecture 3 gives the reliability numbers that make this matter.

Checkpointing has a cost of its own. The Llama 3 team says checkpoint writes are "highly bursty" and saturate the storage fabric for short periods, so the aim is to minimize GPU pause time while raising checkpoint frequency [Llama3]. A quick bound: if every one of 16,384 GPUs wrote the 4 GB maximum, the total would be 65.5 TB; the storage system sustains 2 TB/s and peaks at 7 TB/s, so a worst-case write takes 9 to 33 seconds. This is my arithmetic from published numbers, not a figure the paper gives. More frequent saves cost pause time; less frequent ones cost more lost work after each failure.

## 11. The whole loop, runnable

First, from scratch. This NumPy loop is behind the loss curve in section 2. It has the five moves, a warmup and cosine schedule, and clipping, and it prints the loss at five steps.

```python
import math
import numpy as np

text = ("the cat sat on the mat. the dog sat on the log. the cat saw the dog and the dog saw the cat. "
        "a bird sat on the wall and sang. the cat sat still and the bird sang on. the dog ran to the mat and sat. "
        "the sun was warm and the mat was soft. the cat and the dog slept on the warm mat until the sun went down. ") * 3
chars = sorted(set(text))
V = len(chars)
ids = np.array([chars.index(c) for c in text])
X, Y = ids[:-1], ids[1:]          # input character, next character
N = len(X)

def full_loss(W):                  # average cross-entropy over the whole corpus
    z = W[X] - W[X].max(1, keepdims=True)
    return -(z - np.log(np.exp(z).sum(1, keepdims=True)))[np.arange(N), Y].mean()

def lr_at(t, peak=0.05, warmup=20, steps=600, floor=0.1):
    if t <= warmup:
        return peak * t / warmup
    cosine = 0.5 * (1 + math.cos(math.pi * (t - warmup) / (steps - warmup)))
    return peak * (floor + (1 - floor) * cosine)

rng = np.random.default_rng(0)
W = np.zeros((V, V))               # logits for "next char given this char"
m, v = np.zeros_like(W), np.zeros_like(W)
b1, b2, eps, wd, clip = 0.9, 0.999, 1e-8, 0.0, 1.0

for t in range(1, 601):
    idx = rng.integers(0, N, 64)                      # 1. batch
    x, y = X[idx], Y[idx]
    p = np.exp(W[x] - W[x].max(1, keepdims=True))     # 2. forward
    p /= p.sum(1, keepdims=True)
    dz = p.copy()
    dz[np.arange(64), y] -= 1                         # 3. backward: softmax + cross-entropy
    dz /= 64
    G = np.zeros_like(W)
    np.add.at(G, x, dz)
    norm = np.sqrt((G ** 2).sum())                    # 4. clip the global norm
    if norm > clip:
        G *= clip / norm
    m = b1 * m + (1 - b1) * G                         # 5. AdamW update
    v = b2 * v + (1 - b2) * G * G
    m_hat, v_hat = m / (1 - b1 ** t), v / (1 - b2 ** t)
    W -= lr_at(t) * (m_hat / (np.sqrt(v_hat) + eps) + wd * W)
    if t in (1, 20, 100, 300, 600):
        print(t, round(full_loss(W), 4))

print("uniform guess ln V =", round(math.log(V), 4), "  V =", V)
```

It prints 3.0417, 2.4437, 1.2951, 1.2315 and 1.218 at the five steps. The gradient norm never exceeded 1.0 in this run (its maximum was 0.22), so the clip never fired. That is true of this bigram table, whose gradient is small by construction; do not carry it over to a Transformer.

Now the version you would actually write, in PyTorch 2.15 on a CPU: a one-block Transformer on the same text, two parameter groups (decay on weight matrices only), warmup then cosine through `LambdaLR`, bf16 autocast, gradient accumulation normalized by the batch's token count, global-norm clipping that logs the pre-clip norm, a full checkpoint, and the resume test of section 10.

```python
import io, math, torch, torch.nn as nn, torch.nn.functional as F
print("torch", torch.__version__)

text = ("the cat sat on the mat. the dog sat on the log. the cat saw the dog and the dog saw the cat. "
        "a bird sat on the wall and sang. the cat sat still and the bird sang on. the dog ran to the mat and sat. "
        "the sun was warm and the mat was soft. the cat and the dog slept on the warm mat until the sun went down. ") * 3
chars = sorted(set(text)); V = len(chars); T = 32
data = torch.tensor([chars.index(c) for c in text])

class TinyLM(nn.Module):                                      # one pre-norm Transformer block
    def __init__(self, d=48, heads=4):
        super().__init__()
        self.tok, self.pos = nn.Embedding(V, d), nn.Embedding(T, d)
        self.ln1, self.ln2, self.lnf = nn.LayerNorm(d), nn.LayerNorm(d), nn.LayerNorm(d)
        self.attn = nn.MultiheadAttention(d, heads, batch_first=True)
        self.mlp = nn.Sequential(nn.Linear(d, 4 * d), nn.GELU(), nn.Linear(4 * d, d))
        self.head = nn.Linear(d, V, bias=False)
    def forward(self, x):
        h = self.tok(x) + self.pos(torch.arange(x.shape[1]))
        a = self.ln1(h)
        h = h + self.attn(a, a, a, attn_mask=torch.triu(torch.ones(T, T, dtype=torch.bool), 1), need_weights=False)[0]
        return self.head(self.lnf(h + self.mlp(self.ln2(h))))

STEPS, WARMUP = 200, 20
def lr_mult(t):                                               # warmup, then cosine down to 10% of the peak
    if t < WARMUP: return (t + 1) / WARMUP
    return 0.1 + 0.9 * 0.5 * (1 + math.cos(math.pi * (t - WARMUP) / (STEPS - WARMUP)))

def build(seed):
    torch.manual_seed(seed)
    model = TinyLM()
    no_decay = [p for n, p in model.named_parameters() if p.ndim < 2 or n.startswith(("tok", "pos"))]   # biases, norms, embeddings
    decay = [p for n, p in model.named_parameters() if not (p.ndim < 2 or n.startswith(("tok", "pos")))]
    opt = torch.optim.AdamW([{"params": decay, "weight_decay": 0.1}, {"params": no_decay, "weight_decay": 0.0}],
                            lr=3e-3, betas=(0.9, 0.95))
    return model, opt, torch.optim.lr_scheduler.LambdaLR(opt, lr_mult), torch.Generator().manual_seed(0)

def batch(gen, n):
    i = torch.randint(0, len(data) - T - 1, (n,), generator=gen)
    return torch.stack([data[j:j + T] for j in i]), torch.stack([data[j + 1:j + T + 1] for j in i])

def train(state, start, stop, accum=4, micro=8, log=()):
    model, opt, sched, gen = state; clipped = 0
    for step in range(start, stop):
        micro_batches = [batch(gen, micro) for _ in range(accum)]
        n_tokens = sum(y.numel() for _, y in micro_batches)   # count targets over the WHOLE batch, not per micro-batch
        opt.zero_grad(set_to_none=True)
        total = 0.0
        for x, y in micro_batches:
            with torch.autocast("cpu", dtype=torch.bfloat16):
                logits = model(x)
            loss = F.cross_entropy(logits.float().view(-1, V), y.view(-1), reduction="sum") / n_tokens
            loss.backward(); total += loss.item()
        gnorm = torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)   # returns the norm BEFORE clipping
        opt.step(); sched.step(); clipped += int(gnorm > 1.0)
        if step + 1 in log:
            print(f"step {step + 1:3d}  lr {sched.get_last_lr()[0]:.5f}  loss {total:.4f}  grad norm {gnorm:.3f}")
    return clipped

def checkpoint(state, step):
    buf = io.BytesIO(); model, opt, sched, gen = state
    torch.save({"model": model.state_dict(), "opt": opt.state_dict(), "sched": sched.state_dict(), "gen": gen.get_state(), "step": step}, buf)
    return buf.getvalue()

def restore(blob, state, optimizer_state=True):
    ck = torch.load(io.BytesIO(blob), weights_only=True); model, opt, sched, gen = state
    model.load_state_dict(ck["model"]); gen.set_state(ck["gen"])
    if optimizer_state: opt.load_state_dict(ck["opt"]); sched.load_state_dict(ck["sched"])
    return ck["step"]

def eval_loss(model):
    x, y = batch(torch.Generator().manual_seed(123), 64)
    with torch.no_grad(): return F.cross_entropy(model(x).view(-1, V), y.view(-1)).item()

straight = build(0); fired = train(straight, 0, STEPS, log=(1, 20, 100, 200))
print("steps where the clip fired:", fired, "of", STEPS)
print("uninterrupted eval loss:", round(eval_loss(straight[0]), 6))

first = build(0); train(first, 0, 100); blob = checkpoint(first, 100)
for name, keep in (("full checkpoint     ", True), ("weights only        ", False)):
    resumed = build(99)                                       # a different init: everything must come from the checkpoint
    train(resumed, restore(blob, resumed, keep), STEPS)
    gap = max((a - b).abs().max().item() for a, b in zip(straight[0].parameters(), resumed[0].parameters()))
    print(name, "eval loss:", round(eval_loss(resumed[0]), 6), " largest weight difference from the uninterrupted run:", f"{gap:.2e}")
```

It prints `torch 2.15.0+cpu`, then the loss falling from 3.30 at step 1 to 2.12 at step 20 (when the learning rate reaches its peak), 0.92 at step 100 and 0.77 at step 200, with pre-clip gradient norms of 0.985, 0.586, 0.319 and 0.373. The clip fired on 1 of the 200 steps. The uninterrupted eval loss is 0.746711; the full checkpoint reproduces it exactly, with a largest weight difference of 0.0, and the weights-only resume ends at 0.552784 with a difference of 0.129. The loss is measured on text the model trained on, so the numbers show the mechanics, not a model's quality. For fp16 on a GPU the same loop gains a `GradScaler` in the order of section 5.

## Worked example

**Three AdamW steps by hand.** One weight, $\theta_0 = 0$, loss $L = (\theta - 3)^2$, so the gradient is $g = 2(\theta - 3)$. Use $\alpha = 0.1$, $\beta_1 = 0.9$, $\beta_2 = 0.999$ (the defaults of the AdamW paper's Algorithm 2 except for $\alpha$), no weight decay, and $\epsilon$ negligible.

| step | $\theta$ before | $g$ | $m$ | $v$ | $\hat m$ | $\hat v$ | update | $\theta$ after |
|---|---|---|---|---|---|---|---|---|
| 1 | 0.0000 | −6.0000 | −0.6000 | 0.0360 | −6.0000 | 36.000 | 0.1000 | 0.1000 |
| 2 | 0.1000 | −5.8000 | −1.1200 | 0.0696 | −5.8947 | 34.819 | 0.0999 | 0.1999 |
| 3 | 0.1999 | −5.6002 | −1.5680 | 0.1009 | −5.7861 | 33.666 | 0.0997 | 0.2996 |

Check step 1 by hand. $m = 0.9 \cdot 0 + 0.1 \cdot (-6) = -0.6$. $v = 0.999 \cdot 0 + 0.001 \cdot 36 = 0.036$. The corrections divide by $1 - 0.9^1 = 0.1$ and $1 - 0.999^1 = 0.001$, giving $\hat m = -6$ and $\hat v = 36$. The step is $0.1 \cdot (-6)/\sqrt{36} = -0.1$, so $\theta$ rises to 0.1. I checked all three rows against a second, vectorized implementation; both end at $\theta_3 = 0.2996$.

Compare plain gradient descent with learning rate 0.1: it moves to 0.6, then 1.08, then 1.464. Its step is proportional to the gradient (0.6, then 0.48, then 0.384), so it moves faster at first and slows as it approaches the target. AdamW moves 0.1 every time. That is the point: the step size is set by $\alpha$, not by the gradient's scale. Try gradients of $10^{-3}$ or $10^{3}$ and the first update stays within a hair of $\alpha$.

**Check the bill.** GPT-3 175B trained on 300 billion tokens [GPT3]. The paper reports 3,640 petaflop/s-days. $6 \times 175 \times 10^9 \times 300 \times 10^9 = 3.15 \times 10^{23}$ FLOPs, which is 3,646 petaflop/s-days at $8.64 \times 10^{19}$ FLOPs each: within 0.2% of the report. That is not an independent test: the paper's appendix D computes its figure with the same 6 FLOPs per parameter per token, so the match confirms the arithmetic, not the formula. For Llama 3 405B on 15.6 trillion tokens the same formula gives $3.79 \times 10^{25}$; the paper says $3.8 \times 10^{25}$ [Llama3]. Now the two things 6NT leaves out, with the code that produced the numbers quoted in section 3:

```python
# FLOPs per token for a 7B-shaped model: 6N plus the attention term 12*L*H*Q*T (PaLM paper, appendix B).
N, L, H, Q = 7e9, 32, 32, 128                          # parameters, layers, heads, head dimension
for name, T in (("4K context  ", 4096), ("128K context", 131072)):
    dense, attn = 6 * N, 12 * L * H * Q * T
    print(f"{name}: 6N = {dense:.2e}  attention = {attn:.2e}  ({attn / dense:.0%} of 6N)")

# MFU from a log line: tokens per second x FLOPs per token / peak FLOPs of all chips (PaLM's own example).
mfu = 238.3e3 * 6 * 540e9 / (275e12 * 6144)
print(f"PaLM 540B: 238.3K tokens/s on 6,144 chips of 275 TFLOP/s -> MFU {mfu:.1%} (without the attention term)")
# And for GPT-3 as a check of the bill itself: 6 N T, then days at a given sustained rate.
bill = 6 * 175e9 * 300e9
print(f"GPT-3 175B on 300B tokens: {bill:.3g} FLOPs = {bill / 8.64e19:,.0f} petaflop/s-days")
```

It prints attention at 15% of $6N$ at 4K context and 491% at 128K, the PaLM MFU of 45.7% (the paper's own figure, recomputed), and 3,646 petaflop/s-days.

**Finish a memory bill.** A 7B model, full fine-tune, micro-batch 4, 4,096 tokens: 112 GB of weights, gradients and optimizer state, plus 417 GB of activations if nothing is recomputed, 73 GB with selective recomputation or 4.3 GB with full recomputation (section 6). The sum with full recomputation, 116 GB, is the number a sharding plan (lecture 3) has to divide.

## Limits and open questions

**Runs are not bit-for-bit repeatable.** Floating-point addition is not associative. I summed one million float32 numbers (standard normal values from NumPy's `default_rng(1)`, cast to float32) three ways and got −209.00291 front to back, −209.00473 back to front and −208.99817 with NumPy's blocked summation; a float64 reference gives −208.99815 (the code is in the course's diagram code folder, `02_float_sum.py`). One run; other seeds differ. Parallel training sums gradients across devices in an order that depends on the hardware layout and the collective algorithm, so two runs with identical seeds can drift apart. That this makes large runs unrepeatable bit for bit is an inference from this arithmetic, not something the papers here test. "Reproduce the run" usually means "reproduce the recipe and the statistics". The exact-resume test of section 10 works because it is single-process on a CPU.

**What AdamW's evidence is.** The AdamW paper's evidence is image classification with small networks (CIFAR-10 and downsampled ImageNet); it reports that decoupling made the best weight-decay value much less dependent on the learning rate and improved generalization [AdamW]. GPT-3 cites it for its weight-decay setting and Llama 3 trains with AdamW, so the method is established in practice for large language models. The specific claim that decoupling improves language-model training is not tested in the papers I opened.

**The loss is not the goal.** A lower loss usually, but not always, means a better model. The loss depends on the tokenizer: the 1.218 nats per character of the toy model cannot be compared with a token-level loss. And the same loss can come from different behavior. The loop minimizes average next-token surprise on the training mix; whether that yields a model that follows instructions, avoids repeating its training data or does arithmetic is a separate question, taken up in later lectures. T5's repeated-data experiment shows loss and score parting ways: the smaller the repeated slice, the lower the training loss and the worse the downstream score, which the authors read as memorization [T5].

**Contested or unexplained.**
- Why warmup helps has competing explanations (the cold start in section 4, Adam's early variance, Post-LN gradients); none is shown to be the whole story.
- How to choose peak learning rate for a new size is done by search and by small-scale transfer ($\mu$P), which is verified in the paper on specific model families; GPT-3 notes the rule of thumb (bigger model, smaller learning rate) without a formula.
- Whether loss spikes have a single cause is open. PaLM could not find a principled strategy and OLMo 2 found a combination of changes; the fixes reduce spikes without explaining them.
- The weights-only resume in the toy was harmless, and the cold-start experiment too. Do not read that as "optimizer state is optional": large models have no such guarantee, and I did not test one.

## In practice

**Check the loop before the long run.** The step-0 loss is $\ln V$ (a different number means a bug). Overfit one batch to near zero loss. Finite-difference check any custom backward. Run the resume test of section 10 on a toy and compare weights.

**Log these every step or every few steps:** loss, pre-clip gradient norm, learning rate, tokens per second and MFU, the loss scale if you use fp16, the fraction of clipped steps, and the ratio of update norm to weight norm (it should be small and steady). Put them on one dashboard; the spike checklist of section 9 starts from them.

**Set up parameter groups.** Decay on weight matrices only; no decay on biases, norm gains or, in OLMo 2's recipe, embeddings. This is a one-time review item in any training script you inherit.

**Count tokens, not micro-batches.** Divide the summed loss by the total non-padding tokens in the effective batch, across accumulation steps and across GPUs. A trainer that divides by the number of micro-batches is wrong whenever targets are unequal, and fine-tuning data (masked prompts, padding) always has unequal targets.

**Compute the bill before you rent the GPUs.** 16 bytes per parameter for states; add activations from the formula, then pick recomputation, micro-batch and sharding to fit. Confirm with `torch.cuda.max_memory_allocated` on one step, not on belief.

**Configuration to copy (a starting point, not a rule):** AdamW with $\beta_2$ around 0.95, weight decay 0.1 on matrices, global-norm clip 1.0, bf16 autocast with fp32 master weights, warmup of a few thousand steps at scale, cosine or constant-plus-cooldown, checkpoints every few thousand steps with the full state, and a rewind plan.

**What to look for in a review.** A resume path that loads weights but not the scheduler. A loss divided by `accum_steps`. `clip_grad_norm_` called before `unscale_`. Decay applied to every parameter. Memory estimates that omit activations. An MFU quoted without saying whether recomputation is counted.

> **Common mistake.** Reading "the loss resumed fine" as proof that a resume is correct. Compare weights or a held-out loss with an uninterrupted run, step for step.

## Explain it back

<details><summary>Prompt: Explain AdamW to a colleague who knows SGD. Why is the step about the learning rate whatever the gradient's size?</summary>

A good explanation covers:
- Two running averages per weight: $m$ (direction) and $v$ (typical squared size), and the update $\alpha\,\hat m/\sqrt{\hat v}$.
- The ratio is near 1 in magnitude when gradients are steady, so the step is about $\alpha$ (the worked example: 0.1 each time); noisy gradients move it less.
- Bias correction: why step 1 moves every weight by exactly the learning rate, and why that matters for warmup and for resuming without optimizer state.
- Decoupled decay: shrink $\eta_t\lambda\theta$ separately, not through the gradient, so it does not depend on gradient size; exclude norms, biases and sometimes embeddings.
- The cost: 8 bytes per parameter for $m$ and $v$, and what Adafactor and 8-bit Adam do about it.
</details>

<details><summary>Prompt: Explain mixed precision. Why does fp16 need loss scaling and master weights, and what changes with bf16?</summary>

A good explanation covers:
- Exponent bits set range, mantissa bits set spacing: fp16 has a small range (65,504; underflow below $2^{-24}$), bf16 has fp32's range and coarse spacing.
- Loss scaling multiplies the loss by $S$ so small gradients land in range, unscales before clipping and the update, skips steps with infinities or NaNs, and adjusts $S$.
- Master weights: small updates vanish when added to a low-precision weight (the 1000 updates of $10^{-4}$ demonstration).
- bf16 usually needs no scaler; it still keeps fp32 master weights and optimizer state; FP8 is the current frontier.
- The clip order: unscale, then clip, then step.
</details>

<details><summary>Prompt: Walk through the memory bill for a full fine-tune of a 7B model and say which parts you can change.</summary>

A good explanation covers:
- States: 16 bytes per parameter (2 + 2 + 12), 112 GB, and the 12-byte variant's missing master copy.
- Activations: $sbh(34 + 5as/h)$ per layer, the attention term growing with the square of the sequence, and the 417, 73 and 4.3 GB figures.
- Selective versus full recomputation and what each costs in extra compute.
- The levers: shard states (lecture 3), recompute, shrink micro-batch or sequence, offload.
- That the formula is an order-of-magnitude guide, to confirm by measuring one step.
</details>

## Interview questions

<details><summary>Question: Write one training step in PyTorch from memory, with mixed precision, accumulation and clipping. Where does `unscale_` go?</summary>

Model answer. Per step: `zero_grad`; for each micro-batch, run the forward under `autocast`, compute the summed cross-entropy divided by the total target tokens of the whole effective batch, and call `backward` (on `scaler.scale(loss)` for fp16). After all micro-batches: `scaler.unscale_(optimizer)` so the gradients are true size, then `clip_grad_norm_` (which returns the pre-clip norm to log), then `scaler.step(optimizer)` and `scaler.update()`, then the scheduler step. For bf16 there is no scaler. `unscale_` goes after the last accumulation and before the clip, because the clip threshold is for unscaled gradients.

Weak answer: "loss.backward(), clip, optimizer.step()." It leaves out the order with a scaler, and normalizes by micro-batches, not tokens.

Follow-up: What happens if you clip before unscaling? The norm is $S$ times too large, so the clip fires on every step and shrinks the real gradient to a tiny fraction of the limit.
</details>

<details><summary>Question: bf16 versus fp16: why does fp16 need loss scaling, and why keep fp32 master weights?</summary>

Model answer. fp16 has 5 exponent bits: largest 65,504 and values below about $2^{-24}$ flush to zero, so tiny gradients vanish. Multiplying the loss by a scale $S$ lifts them into range; you unscale in fp32 before the update, skip steps that overflow, and adapt $S$. bf16 has fp32's 8 exponent bits, so no underflow of that kind and usually no scaler. But both have coarse spacing (fp16 0.001, bf16 0.008 near 1.0), so a small update added to a 16-bit weight can round to nothing: the lecture's demonstration, 1,000 updates of $10^{-4}$ leave a bf16 weight at 1.0. A 32-bit master copy accumulates them.

Weak answer: "fp16 is less accurate than bf16." Both are coarse; the distinction is range versus resolution, and each fix addresses one of them.

Follow-up: What does the 12-byte-per-parameter recipe give up? The fp32 master copy of the weights, and with it the protection against lost updates.
</details>

<details><summary>Question: How much memory to fully fine-tune a 7B model with AdamW in mixed precision, at sequence 4,096, micro-batch 4?</summary>

Model answer. States: 16 bytes per parameter, 112 GB (bf16 weights and gradients, fp32 master weights, $m$ and $v$). Activations from Korthikanti et al.: $L\,sbh(34 + 5as/h)$, about 417 GB for $L = 32$, $h = 4096$, $a = 32$; selective recomputation drops the attention term for 73 GB; full recomputation keeps about $2sbhL$, 4.3 GB. So between about 116 GB and 529 GB for one replica, far more than one GPU, which is why you shard the states and recompute. I would confirm with one measured step.

Weak answer: "7B times 2 bytes is 14 GB." That is the inference memory; training needs gradients, optimizer state and activations.

Follow-up: Which term grows fastest with a longer context? The attention-score term, $5as/h$ per layer in units of $sbh$: with $s$ times 8, it is 8 times larger per layer on top of the $s$ factor already in $sbh$.
</details>

<details><summary>Question: Is gradient accumulation exactly equal to a larger batch?</summary>

Model answer. Only if the loss is normalized by the total number of target tokens across the micro-batches. Summing each micro-batch's token-mean and dividing by the number of micro-batches gives every micro-batch equal weight regardless of its token count, so tokens in short micro-batches count more. On the lecture's toy with 16, 32, 64 and 128 targets per micro-batch it gives a 0.62 relative gradient error; dividing the summed loss by the total token count gives $10^{-7}$. Hugging Face fixed the same bug in the Transformers trainer in October 2024. Data parallelism across ranks has the same issue.

Weak answer: "Yes, it is mathematically equivalent." It is, with equal token counts, and that is the case people test.

Follow-up: Does the fix matter when all sequences are full length? No; counts are equal, so both rules agree. It matters with padding, masked prompts and variable-length data.
</details>

<details><summary>Question: Your loss spikes at step 40,000. What do you do in the next hour?</summary>

Model answer. Do not just restart. Look at the pre-clip gradient norm, loss, learning rate and (if logged) update norm around the spike; OLMo 2 found gradient-norm spikes often came first. Pull the batches seen at the spike and look for repeated n-grams or other oddities. If the run is healthy otherwise, do what PaLM did: restart from a checkpoint before the spike (they used about 100 steps before) and skip a few hundred batches; they report the loss did not spike again at the same point and that the same batches from an earlier checkpoint did not spike, so it is the combination of data and parameter state. If spikes recur, lower the learning rate, shorten $\beta_2$ memory or tighten the clip, and for the next run consider z-loss, QK-norm and the data filter.

Weak answer: "Lower the learning rate and resume." It treats a symptom without looking, and it cannot say whether the data, the state or the optimizer caused it.

Follow-up: Why keep an earlier checkpoint and the data order? Rewind-and-skip needs both: PaLM's fix depended on restarting before the spike and skipping a specific range of batches.
</details>

<details><summary>Question: How do you choose the learning rate and batch size for a new model size?</summary>

Model answer. There is no formula; start from published settings (GPT-3: bigger model, bigger batch, lower rate; Llama 3 405B peaked at $8 \times 10^{-5}$). Sweep the peak learning rate on a log grid at small scale; with $\mu$P, the optimum transfers across widths (the paper's example: tuned on 40M parameters, outperformed the published 6.7B GPT-3, with tuning costing 7% of the pretraining). Choose the batch by the gradient noise scale: below the critical batch size, doubling the batch nearly halves the steps; above it, compute is wasted; the noise scale grows during training, so ramp the batch. Then warmup and decay.

Weak answer: "Use 3e-4 for everything and a batch that fits." The right rate shrinks with size, and the batch that fits may be far from the critical size.

Follow-up: Why does the noise scale argue for a batch ramp? It rises as loss falls, so a small batch is efficient early and a large one late; Llama 3 doubled its batch twice.
</details>

<details><summary>Question: What must a checkpoint contain so that a resume is exact, and how would you test it?</summary>

Model answer. Weights (and the fp32 master copy), optimizer state ($m$, $v$, step counters), scheduler position, loss-scaler state, random-number generator states and the data position, plus the step count. At scale, each rank saves its shards, ideally asynchronously. Test: train $2k$ steps straight, train $k$, save, rebuild from scratch, load, train $k$ more, and compare weights. In the lecture's PyTorch run the full checkpoint gave a difference of exactly 0, and weights-only gave 0.129. Without the optimizer state the first update after the resume is about ten times larger in the NumPy experiment, because bias correction at step 1 makes every touched weight move by the learning rate.

Weak answer: "Weights and the step number." Missing the optimizer moments and data position gives a different run, and in a large model a possible spike.

Follow-up: Why test with weights rather than the loss curve? A run can look fine and still differ; in the toy the weights-only resume ended with a lower training loss because it replayed the warmup.
</details>

## Check yourself

<details><summary>Why is the loss at the very start of training about $\ln V$?</summary>An untrained model gives every token about equal probability, $1/V$. The cross-entropy of that guess is $-\ln(1/V) = \ln V$ at every position. A loss far from $\ln V$ at step 0 usually means a bug.</details>

<details><summary>In the worked example the gradient shrank from −6.0 to −5.6, yet AdamW's step stayed near 0.1. Why?</summary>The update divides the averaged gradient $\hat m$ by $\sqrt{\hat v}$, the typical gradient size. When gradients are steady, that ratio is close to 1 in magnitude, so the step is close to $\alpha$ whatever the gradient's scale.</details>

<details><summary>A model has 7 billion parameters and trains on 2 trillion tokens. Roughly how much compute, and what term does the formula ignore at a 128K context?</summary>$6 \times 7 \times 10^9 \times 2 \times 10^{12} = 8.4 \times 10^{22}$ FLOPs, about a quarter of GPT-3's $3.15 \times 10^{23}$. It ignores the attention matrix products, $12LHQT$ per token, which for a 7B-shaped model at 128K context is about five times $6N$.</details>

<details><summary>Why does fp16 training need a loss scale and bf16 usually not, and what does a 32-bit master copy of the weights add?</summary>fp16's small range makes small gradients underflow to zero (below about $2^{-24}$), so the loss is scaled up and the gradients unscaled in fp32 before the update; bf16 has fp32's exponent range, so such gradients survive. Both have coarse spacing, so a small update added to a 16-bit weight can round to nothing; the 32-bit master copy accumulates those updates.</details>

<details><summary>Four micro-batches have 16, 32, 64 and 128 real target tokens. You divide each micro-batch's mean loss by 4 and sum. Which micro-batch is over-weighted, and what is the fix?</summary>Tokens in the shortest micro-batch (16 targets) are over-weighted: each micro-batch contributes a quarter of the loss, so a token there counts eight times as much as a token in the micro-batch with 128. The fix is to sum token losses across all micro-batches and divide once by the total token count (240).</details>

## References
