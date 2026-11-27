---
format: 2
course: how-language-models-work
order: 7
slug: scaling-laws
title: Scaling laws
promise: Predict how loss falls with model size, data and compute, use C ≈ 6ND with a fitted loss formula to choose a size and a token count for a budget, and turn that budget into days and into hyperparameters.
visibility: public
video: false
minutes: 50
objectives:
  - Derive C ≈ 6ND, check it against reported figures, and turn a compute budget into training days with model FLOPs utilization.
  - Say by how much a power law lowers loss when model size is multiplied by ten, and why the answer differs with and without a loss floor.
  - Compute a compute-optimal size and token count from a fitted loss formula, and say how sensitive the answer is to the constants.
  - Explain why a model trained on far more tokens than compute-optimal can still be the cheaper choice, and what that calculation leaves out.
  - Say how learning rate and batch size carry across scale, including what is measured, what μP claims, and what the critical batch size is.
prerequisites: [next-token-prediction, one-transformer-block, pretraining-objectives-data]
sources:
  - { id: ScalingLaws, title: "Scaling Laws for Neural Language Models (Kaplan et al., arXiv 2001.08361)", url: "https://arxiv.org/abs/2001.08361", used_for: "sections 1.2, 2.1, 6.1-6.3 (power laws, C = 6NBS, N proportional to C^0.73, critical batch size equation 1.4, the contradiction at about 1e12), Appendix C (caveats), measured ranges" }
  - { id: Chinchilla, title: "Training Compute-Optimal Large Language Models (Hoffmann et al., arXiv 2203.15556)", url: "https://arxiv.org/abs/2203.15556", used_for: "sections 1-4 (three approaches, Table 2 exponents, Table 3 tokens per size, parametric fit and closed form, Gopher against Chinchilla, MMLU), Appendices D.2 and F (constants, FLOP accounting)" }
  - { id: GPT3, title: "Language Models are Few-Shot Learners (arXiv v4)", url: "https://arxiv.org/abs/2005.14165", used_for: "175B parameters, 300B tokens, Appendix D (3.14e23 FLOPs), Table 2.1 (batch size and learning rate by model size), section 2.3 (larger models use larger batches and smaller learning rates)" }
  - { id: Llama3, title: "The Llama 3 Herd of Models (arXiv 2407.21783)", url: "https://arxiv.org/abs/2407.21783", used_for: "section 1 (3.8e25 FLOPs, 405B on 15.6T tokens, smaller models trained longer than compute-optimal), section 3.2.1 (IsoFLOPs, the fit, the two-step prediction of benchmark accuracy), section 3.3 (Table 4: GPUs, TFLOPs per GPU, MFU; effective training time)" }
  - { id: PaLM, title: "PaLM: Scaling Language Modeling with Pathways (Chowdhery et al., arXiv 2204.02311)", url: "https://arxiv.org/abs/2204.02311", used_for: "section 4.1 (definition of model FLOPs utilization, Table 3) and Appendix B (6N per token: 2N forward and 4N backward; the MFU formula and its worked example)" }
  - { id: LLaMA, title: "LLaMA: Open and Efficient Foundation Language Models (Touvron et al., arXiv 2302.13971)", url: "https://arxiv.org/abs/2302.13971", used_for: "section 2.4 (380 tokens per second per GPU on 2,048 A100s, about 21 days for 1.4T tokens), Table 2 (shapes, learning rates, batch sizes)" }
  - { id: A100, title: "NVIDIA A100 Tensor Core GPU, specifications (page read 25 November 2026)", url: "https://www.nvidia.com/en-us/data-center/a100/", used_for: "BFLOAT16 Tensor Core 312 TFLOPS dense, 624 with sparsity" }
  - { id: Replication, title: "Chinchilla Scaling: A replication attempt (Besiroglu et al., arXiv 2404.10102)", url: "https://arxiv.org/abs/2404.10102", used_for: "abstract, sections 1-3 (refit constants, rounding in the paper body, TeX-source constants)" }
  - { id: Reconcile, title: "Reconciling Kaplan and Chinchilla Scaling Laws (Pearce and Song, arXiv 2406.12907)", url: "https://arxiv.org/abs/2406.12907", used_for: "abstract, introduction, section 4 and Table 1 (non-embedding parameters at small scale; tiny-run checks of the learning-rate scheme)" }
  - { id: Sardana, title: "Beyond Chinchilla-Optimal: Accounting for Inference in Language Model Scaling Laws (Sardana et al., ICML 2024, arXiv 2401.00448)", url: "https://arxiv.org/abs/2401.00448", used_for: "sections 2-3 and 6 (objective 6 N D_tr + 2 N D_inf at a fixed loss; examples; models up to 10,000 tokens per parameter; real-world cost and utilization)" }
  - { id: MuP, title: "Tensor Programs V: Tuning Large Neural Networks via Zero-Shot Hyperparameter Transfer (Yang et al., arXiv 2203.03466v2)", url: "https://arxiv.org/abs/2203.03466", used_for: "abstract, section 1, Table 1 and section 6 (which hyperparameters transfer under μP, and the caveats)" }
  - { id: BatchSize, title: "An Empirical Model of Large-Batch Training (McCandlish et al., arXiv 1812.06162v1)", url: "https://arxiv.org/abs/1812.06162", used_for: "abstract, sections 2.1-2.3 (gradient noise scale, equation 2.11, critical batch size)" }
  - { id: Muennighoff, title: "Scaling Data-Constrained Language Models (arXiv 2305.16264)", url: "https://arxiv.org/abs/2305.16264", used_for: "abstract (up to 4 epochs of repeated data are close to fresh data; then the value of compute decays)" }
  - { id: Mirage, title: "Are Emergent Abilities of Large Language Models a Mirage? (arXiv 2304.15004)", url: "https://arxiv.org/abs/2304.15004", used_for: "abstract and introduction (apparent emergence attributed to the choice of metric)" }
checked: 2026-11-25
---

## In brief

Imagine a restaurant kitchen with a fixed budget. You can spend it on a bigger kitchen, with more ovens and more cooks. Or you can spend it on more practice meals before opening night. The total effort is roughly the size of the kitchen times the number of meals cooked.

A language model has the same two dials. One is its size: how many adjustable numbers it has. The other is how much text it reads in training. The effort of training is roughly their product, and engineers call it compute. Divide that compute by what the machines can do per second and you get days on a calendar.

Researchers trained hundreds of models, turned one dial at a time, and measured how surprised each model was by new text. When both axes are drawn on a multiplying scale, the results fall on nearly straight lines. In the first and best-known fit, each time the size is multiplied by ten, the surprise falls by about 16 percent. Later fits add a floor that the surprise can never go below, and then the fixed percentage applies only to the part above the floor. Either way the returns shrink predictably, so a team can forecast an expensive run from cheap ones.

Then comes the question of how to split a fixed budget. An early answer was to spend most of it on size. A later answer was that size and reading should grow together, at about twenty tokens read for every adjustable number in that study. Newer models read far more, because a smaller model is cheaper every time somebody uses it. And the other settings, the learning rate and the batch size, do not stay the same across sizes.

The analogy breaks in two places. A kitchen is judged by tasting the food. The curves predict only one thing: the model's surprise on text like its training text. And these lines are fitted to experiments over a certain range. They are not laws of nature, and different teams' fits disagree on the numbers.

## 1. Three quantities and one equation

A **scaling law** is a measured curve: train many models, change one of three quantities, and plot the loss on held-out text. The three are the number of parameters $N$, the number of training tokens $D$, and the training compute $C$. **Compute** is the number of floating-point operations used in training, and it is about $6ND$.

Where the 6 comes from. A forward pass costs about $2N$ operations per token: each parameter takes part in one multiply and one add [ScalingLaws]. The backward pass costs twice the forward pass. For each weight matrix, the backward pass needs two matrix products of the same size as the forward one: one for the gradient with respect to the layer's input, which is passed on, and one for the gradient with respect to the weights. Two products for each one gives $4N$. PaLM's appendix states it the same way: $6N$ matmul operations per token, $2N$ forward and $4N$ backward, because the backward pass includes two matmuls for each one in the forward pass [PaLM]. So training costs about $6N$ per token and $C \approx 6ND$ in all. Check it against reported numbers:

| Model | $N$ | $D$ | $6ND$ | Reported |
|---|---|---|---|---|
| GPT-3 | 175B | 300B | 3.15e23 | 3.14e23 [GPT3] |
| Gopher | 280B | 300B | 5.04e23 | 5.76e23 [Chinchilla] |
| Chinchilla | 70B | 1.4T | 5.88e23 | same budget as Gopher [Chinchilla] |
| Llama 3 405B | 405B | 15.6T | 3.79e25 | 3.8e25 [Llama3] |

The rule is close, not exact. Chinchilla's authors counted every operation and found a ratio to $6ND$ between 0.99 and 1.10 for their models, and a more accurate count of Gopher's compute gives $6.3 \times 10^{23}$, not the $5.76 \times 10^{23}$ first reported [Chinchilla]. Big budgets are often quoted in **petaflop-days**: one petaflop per second ($10^{15}$ operations per second) for a day, $8.64 \times 10^{19}$ operations. Gopher's budget is about 6,700 of them.

![[diagram: 07-budget-line | Equal-compute splits lie on a diagonal. Gopher and Chinchilla share one budget; GPT-3 and Gopher read 300 billion tokens; Llama 3 405B sits on a far larger budget.]]

The rule drops a term. Kaplan's forward cost per token is $2N + 2\,n_{\text{layer}}\, n_{\text{ctx}}\, d_{\text{attn}}$, where the second term is the attention over the context, and $6N$ is safe when the model width is much larger than $n_{\text{ctx}}/12$ [ScalingLaws]. The code prints the table's first four lines and the size of the correction for Llama 3's published shapes, counting only the attention and feed-forward weights.

```python
for name, N, D, reported in [("GPT-3", 175e9, 300e9, 3.14e23), ("Gopher", 280e9, 300e9, 5.76e23),
                             ("Chinchilla", 70e9, 1.4e12, None), ("Llama 3 405B", 405e9, 15.6e12, 3.8e25)]:
    print(f"{name:13s} 6ND = {6*N*D:.3e}  reported {reported}  tokens per parameter {D/N:.1f}")

def forward_over_2N(layers, d, ffn, ctx, kv_heads=8, head_dim=128):
    N = layers * (2*d*d + 2*d*kv_heads*head_dim + 3*d*ffn)        # q, o, k, v and the three feed-forward matrices
    return N, (2*N + 2*layers*ctx*d) / (2*N)                      # Kaplan's per-token forward cost over 2N

for name, args in [("Llama 3 8B, 8K context", (32, 4096, 14336, 8192)), ("Llama 3 405B, 8K", (126, 16384, 53248, 8192)),
                   ("Llama 3 8B, 128K", (32, 4096, 14336, 131072))]:
    N, r = forward_over_2N(*args); print(f"{name:22s} non-embedding N = {N/1e9:.2f}B  forward cost / 2N = {r:.3f}")
```

The second part prints $N = 6.98$B and a ratio of 1.154 for the 8B model at 8K context, $N = 401.65$B and 1.042 for the 405B model, and $N = 6.98$B and 3.462 for the 8B model at 128K. So $6N$ understates the forward cost by 15 percent for the small model, 4 percent for the large one, and by a factor of 3.5 when a small model is run at 128K tokens. The rule fits large models at short context. For long contexts and small widths, count the attention term.

## 2. From FLOPs to days

A budget in FLOPs is not a schedule. Time is compute divided by the rate at which the machines deliver it, and no machine delivers its peak. **Model FLOPs utilization (MFU)** is the ratio of the observed throughput in tokens per second to the throughput of a system running at its peak FLOP rate, where the peak counts only the operations the model needs for the forward and backward passes, not recomputation. PaLM's authors introduced it because counting hardware FLOPs depends on the method used and includes work that is repeated to save memory [PaLM]. With $P$ the peak rate of all the chips together, the training time for $D$ tokens is

$$\text{time} = \frac{6ND}{P \times \text{MFU}}$$

The code checks the definition on two cases from papers. First PaLM's own example for Megatron-Turing NLG. Then LLaMA 65B: 380 tokens per second per GPU on 2,048 A100 GPUs, about 21 days for 1.4 trillion tokens [LLaMA]. The A100's peak for 16-bit matrix arithmetic is 312 TFLOP/s dense (624 with sparsity) [A100].

```python
SECONDS_PER_DAY = 86_400

def mfu(tokens_per_s, N, gpus, peak, attn_flops=0.0):
    """PaLM's definition: observed tokens/s over the tokens/s a system at peak FLOP/s could do.
    FLOPs per token = 6N (+ attention term 12*L*H*Q*T)."""
    return tokens_per_s * (6 * N + attn_flops) / (gpus * peak)

# 1. PaLM's own worked example (Megatron-Turing NLG 530B on 2,240 A100s at 312 peak TFLOP/s)
print("MT-NLG 530B:", round(mfu(65.43e3, 530e9, 2240, 312e12), 3), "(PaLM reports 29.7 percent without attention)")

# 2. LLaMA 65B: 380 tokens/s/GPU on 2,048 A100s, 1.4T tokens (LLaMA section 2.4, Table 2 shapes)
N, D, gpus, rate = 65.2e9, 1.4e12, 2048, 380
days = D / (rate * gpus) / SECONDS_PER_DAY
attn = 12 * 80 * 64 * 128 * 2048                  # 12 * layers * heads * head dim * context
print(f"LLaMA 65B: {days:.1f} days; MFU {mfu(rate, N, 1, 312e12):.3f} without attention, {mfu(rate, N, 1, 312e12, attn):.3f} with it")
print(f"           6ND = {6 * N * D:.2e} FLOPs; at 100% of 312 TFLOP/s on 2,048 GPUs it would take {6 * N * D / (gpus * 312e12) / SECONDS_PER_DAY:.1f} days")

# 3. Llama 3 405B: 3.8e25 FLOPs on 16,384 GPUs at the 400 TFLOP/s per GPU of Table 4 (my estimate: no stalls, one configuration)
C = 3.8e25
for g, t in [(8192, 430e12), (16384, 400e12), (16384, 380e12)]:
    print(f"Llama 3 405B, {g:6,} GPUs at {t/1e12:.0f} TFLOP/s each: {C / (g * t) / SECONDS_PER_DAY:5.1f} days; at 90% effective time: {C / (g * t) / 0.9 / SECONDS_PER_DAY:5.1f} days")

# 4. A planning estimate: 70B parameters, 1.4T tokens, 1,024 A100s at an assumed 45% MFU (my assumption, not a reported figure)
print(f"70B on 1.4T tokens, 1,024 A100s, 45% MFU: {6 * 70e9 * 1.4e12 / (1024 * 312e12 * 0.45) / SECONDS_PER_DAY:.0f} days")
```

The first line prints 0.298, within 0.1 point of PaLM's 29.7 percent. The LLaMA 65B case: 20.8 days, which agrees with the paper's "about 21 days". The throughput corresponds to an MFU of 0.476 counting only $6N$ and 0.496 with the attention term, so the run used about half of the A100's peak. A computation at 100 percent of peak would have taken 9.9 days. Llama 3 reports its own numbers in Table 4: 430 TFLOP/s per GPU and 43 percent MFU on 8,192 GPUs, 400 and 41 percent on 16,384, and 380 and 38 percent on 16,384 with a 131,072-token context [Llama3]. The ratio implies a peak of about 1,000 TFLOP/s per GPU. Applying my formula to its 3.8e25 FLOPs gives 125 days on 8,192 GPUs and 67 days on 16,384 at 400 TFLOP/s, or 75 days with 90 percent effective training time (the paper reports above 90 percent [Llama3]). Those last lines are my estimates for one configuration. The paper does not give a wall-clock total. The last line is a planning estimate under an assumed 45 percent: 47 days.

![[diagram: 07-mfu | Model FLOPs utilization reported for large training runs, and my arithmetic for LLaMA 65B.]]

So a back-of-envelope estimate for any run has two steps: $C = 6ND$, then time $= C / (\text{GPUs} \times \text{peak} \times \text{MFU})$. The MFU is the uncertain factor. The values the papers report, in the diagram, run from 21 to 46 percent. The estimate is for the pure compute. It leaves out failures and restarts, which Llama 3 reports as 466 job interruptions in a 54-day period, and idle waiting [Llama3].

## 3. A straight line on a log-log chart

Kaplan et al. trained models from 768 to 1.5 billion non-embedding parameters on 22 million to 23 billion tokens. They found that, with enough data and trained to convergence, the loss follows

$$L(N) = (N_c / N)^{\alpha_N}, \quad \alpha_N \approx 0.076, \quad N_c \approx 8.8 \times 10^{13}$$

where $L$ is the loss in nats per token, $N$ is the count of non-embedding parameters, and $N_c$ is a constant they fitted. The dataset exponent is about 0.095 [ScalingLaws]. Doubling $N$ multiplies the loss by $2^{-0.076} = 0.949$. Multiplying $N$ by ten multiplies it by $10^{-0.076} = 0.840$, a cut of 16 percent. Cutting the loss in half takes about $2^{1/0.076} \approx 9{,}000$ times more parameters. Note that this form has no floor: it keeps falling toward zero. Section 5 adds the floor and says what changes.

![[diagram: 07-power-law | Kaplan's fitted line on log-log axes. It is solid where models were trained and dashed where it is extrapolated.]]

Two cautions come from the same paper. Constants such as $N_c$ depend on the vocabulary size and the tokenization, "and hence do not have a fundamental meaning". And the line cannot go on forever, because natural language has non-zero entropy [ScalingLaws].

The same paper fitted a joint formula for finite data, $L(N, D) = \left[(N_c/N)^{\alpha_N/\alpha_D} + D_c/D\right]^{\alpha_D}$, and read from it how much data a model needs to avoid overfitting. The penalty depends on $N^{\alpha_N/\alpha_D}/D$, about $N^{0.74}/D$ with the joint fit's $\alpha_D = 0.103$ (the separate fit's 0.095 would give 0.80). So when the model grows 8 times, the data need grow only $8^{0.74} = 4.7$ times, which the paper rounds to 5 [ScalingLaws]. Chinchilla's equal scaling asks for 8 times the data for 8 times the model. Kaplan's own compute-efficient allocation used even less data than that rule allows: data grows as $C^{0.27}$ while the overfitting rule wants $C^{0.54}$, and the paper lists this mismatch among its own contradictions [ScalingLaws]. So the question of how much data a model needs had two answers inside one paper, and Chinchilla's is a third.

## 4. Splitting a fixed budget: IsoFLOP curves

For a fixed $C$, choosing $N$ fixes $D = C / 6N$. A model that is too small cannot use all the data it is given. A model that is too large sees too few tokens to be trained well. Plotting loss against $N$ at fixed $C$ gives a U-shape, called an **IsoFLOP** curve. Both Chinchilla and Llama 3 measured such curves and fitted their minimums [Chinchilla] [Llama3].

![[diagram: 07-isoflop-curve | Predicted loss against model size at a fixed budget, from a fitted formula. The curve is flat near its minimum.]]

The two best-known answers differ. Kaplan et al. found that the best $N$ grows like $C^{0.73}$ and the best $D$ like $C^{0.27}$ [ScalingLaws]. Hoffmann et al. trained over 400 models and found both grow like roughly $C^{0.5}$: their three methods give exponents for $N$ of 0.50, 0.49 and 0.46 [Chinchilla]. For ten times the compute, Kaplan's rule gives $5.4\times$ the parameters and $1.9\times$ the tokens. Chinchilla's gives $3.2\times$ each. Chinchilla's Table 3 lists the result: 8.0B tokens for a 400M model, 20.2B for 1B, 205B for 10B, so about 20 tokens per parameter in that study [Chinchilla]. They tested it. Gopher had 280B parameters and 300B tokens. Chinchilla used the same budget with 70B parameters and 1.4T tokens. Chinchilla scored about 67.5 percent on MMLU against Gopher's 60.0 percent. The abstract says 67.5; Table 6 and section 4.2.2 say 67.6 [Chinchilla].

**How a minimum is found.** Both Chinchilla and Llama 3 find the best size for one budget the same way: train several sizes at that budget, fit a parabola to loss against $\log N$, and take its minimum. The minima for several budgets are then fitted with a power law. A flat bottom (section 6) makes the minimum harder to see than the curve suggests, so I simulated the procedure. The "measurements" are the refit formula of section 5 plus Gaussian noise. There are seven sizes, from 1/8 to 8 times the true optimum, at the Gopher budget.

```python
import numpy as np
E, A, B, al, be = 1.8172, 482.01, 2085.43, 0.3478, 0.3658
C = 5.76e23
loss = lambda N: E + A / N**al + B / (C / (6 * N))**be
a = be / (al + be); G = (al * A / (be * B)) ** (1 / (al + be)); N0 = G * (C / 6) ** a
rng = np.random.default_rng(0)
x = np.log(N0 * 2.0 ** np.arange(-3, 4))                  # seven model sizes, 1/8x to 8x the optimum
y0 = loss(np.exp(x))
for sigma in (0.001, 0.003, 0.01):
    est = []
    for _ in range(2000):
        c2, c1, _c0 = np.polyfit(x, y0 + rng.normal(0, sigma, x.size), 2)   # a parabola in log N, as the IsoFLOP method does
        est.append(np.exp(-c1 / (2 * c2)) / N0 if c2 > 0 else np.nan)
    est = np.array(est); ok = est[~np.isnan(est)]
    print(f"noise {sigma:.3f} nats: median N_opt/true {np.median(ok):.2f}, 10-90% range {np.percentile(ok,10):.2f} to {np.percentile(ok,90):.2f}, no minimum in {100*np.isnan(est).mean():.1f}%")
```

With noise of 0.001, 0.003 and 0.01 nats, the middle 80 percent of estimates lie within 0.97 to 1.01, 0.94 to 1.04, and 0.83 to 1.17 times the true optimum, and the median is 0.99 each time. A spread of 17 percent in the size is small compared with the differences between the fits in the next section, so noise in one budget does not explain them. A real study has more error sources: schedules, learning rates, models that are not tuned for every size, and fewer budgets.

## 5. A formula with a floor, and its optimum

Hoffmann et al. also fitted one formula to all their runs:

$$L(N, D) = E + \frac{A}{N^{\alpha}} + \frac{B}{D^{\beta}}$$

The first term $E$ is the loss of a perfect model on this text, the entropy of the data. It cannot be removed. The second term is what a model of finite size loses. The third is what finite training loses. This is where the percentage of the Waterline changes meaning: in this form, a fixed percentage cut applies to the reducible part, $A/N^\alpha$, and the total loss approaches $E$ and stops. The published constants were $E = 1.69$, $A = 406.4$, $B = 410.7$, $\alpha = 0.34$, $\beta = 0.28$ [Chinchilla].

To find the best split, substitute $D = C / 6N$. Then $L(N) = E + A N^{-\alpha} + B (C/6)^{-\beta} N^{\beta}$. Setting the derivative to zero gives $N^{\alpha + \beta} = \frac{\alpha A}{\beta B} (C/6)^{\beta}$, so

$$N_{\text{opt}} = G \left(\frac{C}{6}\right)^{a}, \quad D_{\text{opt}} = G^{-1} \left(\frac{C}{6}\right)^{b}, \quad G = \left(\frac{\alpha A}{\beta B}\right)^{\frac{1}{\alpha + \beta}}, \quad a = \frac{\beta}{\alpha + \beta}, \quad b = \frac{\alpha}{\alpha + \beta}$$

These are the paper's equations [Chinchilla]. Here $a$ and $b$ are the exponents of Table 2, and they depend only on $\alpha$ and $\beta$. The code evaluates them for three versions of the constants: those printed in the paper's body, the more precise ones the Replication authors found in the paper's TeX source, and their own refit [Replication].

```python
fits = {"printed in the paper":  (1.69,   406.4, 410.7,  0.34,   0.28),
        "TeX source":            (1.6934, 406.4, 410.7,  0.3392, 0.2849),
        "Besiroglu et al. refit": (1.8172, 482.01, 2085.43, 0.3478, 0.3658)}
L = lambda f, N, D: f[0] + f[1] / N**f[3] + f[2] / D**f[4]
for name, f in fits.items():
    E, A, B, al, be = f
    a, b = be / (al + be), al / (al + be); G = (al * A / (be * B)) ** (1 / (al + be))
    n = lambda C: G * (C / 6) ** a; d = lambda C: (C / 6) ** b / G
    print(f"{name:23s} a={a:.3f} L(Chinchilla)={L(f,70e9,1.4e12):.3f} L(Gopher)={L(f,280e9,300e9):.3f}")
    for C in (5.76e23, 3.8e25):
        print(f"   C={C:.2e}: N_opt={n(C)/1e9:6.1f}B  D_opt={d(C)/1e12:5.2f}T  tokens/param={d(C)/n(C):5.1f}")
```

| Constants | $a$ | $N_{\text{opt}}$ at 5.76e23 | Tokens per parameter | At 3.8e25 | Loss, Chinchilla / Gopher |
|---|---|---|---|---|---|
| Printed in the paper | 0.452 | 32.2B | 92.6 | 213B, 139 | 1.937 / 1.993 |
| TeX source | 0.456 | 40.3B | 59.1 | 273B, 85 | 1.921 / 1.967 |
| Refit | 0.513 | 72.2B | 18.4 | 619B, 16.5 | 1.974 / 2.000 |

Three readings. First, the paper's own text says its third approach predicts about 40B parameters at Gopher's budget, which matches the TeX-source row and not the rounded constants printed in its Appendix D.2 [Chinchilla]. The Replication authors report that the rounding in the body causes a substantial bias in the predictions [Replication]. Second, the TeX-source version of the third approach gives 59 tokens per parameter at this budget. The paper's first two approaches give 67B on 1.5T tokens and 63B on 1.4T tokens at this budget, about 22 tokens per parameter, and Table 3 lists 20.2 tokens per parameter at 1B. The refit is the one that agrees with them. Third, every version agrees that Chinchilla's split beats Gopher's, by 0.026 to 0.057 nats. The sign is robust and the size is not. So "about 20 tokens per parameter" is correct only with its source and data set: the same formula gives 18 to 93 here, and Llama 3's own fit (section 8) gives about 41.

## 6. A flat bottom

The curve in the IsoFLOP diagram is flat. Under the refit, at the Gopher budget, halving or doubling $N_{\text{opt}}$ (to 36B or 144B parameters) raises the predicted loss by 0.0048 and 0.0049 nats, 0.24 and 0.25 percent (the worked example prints it). A factor of four either way costs about 1 percent. At the Llama 3 budget, halving or doubling costs 0.12 percent and a factor of four costs 0.5 percent. Llama 3's authors saw the same shape in their measurements. They write that the IsoFLOP curves become flatter near the minimum as compute grows, so the flagship's performance is "relatively robust to small changes in the trade-off between model size and training tokens", and on that basis they chose 405B rather than the 402B the fit suggested [Llama3]. The flat bottom is what makes section 9 possible: there is a lot of room to trade loss for cost. It also means that a size error from noisy fitting, 17 percent in the simulation above, costs far less than a factor of two.

## 7. Why Kaplan and Chinchilla disagreed

Both studies fitted compute-optimal scaling to transformer language models and got different exponents: $N \propto C^{0.73}$ against $C^{0.5}$ [ScalingLaws] [Chinchilla]. The Chinchilla authors offered two reasons. Kaplan used one fixed learning-rate schedule for all runs, which makes models trained on fewer tokens look worse than they are. And most of Kaplan's runs were much smaller than theirs, many under 100M parameters, while most of theirs had more than 500M and went up to 16B [Chinchilla]. A later study says much of the discrepancy comes from Kaplan counting non-embedding parameters while the other counted total parameters, at small scale. Simulating the Chinchilla study under those conditions produced a local exponent of 0.78, near Kaplan's, against 0.51 when using total parameters [Reconcile]. The authors checked this with tiny runs of 0.8M to 4.6M parameters: counting total parameters gave 0.49 and counting non-embedding parameters gave 0.74, while changing the learning-rate scheme gave 0.46 to 0.58. They read this as counter to the Chinchilla authors' explanation [Reconcile]. The checks are tiny, and the paper says "much" of the gap, not all. What is established is that the choice of how to count parameters changes the answer at small scale. It has not been measured which effect was largest in Kaplan's original runs.

## 8. Rounding, and reproducing a published fit

A scaling law is a fit, and a fit's constants matter at extremes. Llama 3 fitted the optimal number of training tokens as a power law of compute, $D^{\star}(C) = A\, C^{\alpha}$ (the paper writes $N^{\star}(C)$; this lecture keeps $D$ for tokens), and the text prints $(\alpha, A) = (0.53, 0.29)$. Its Figure 3 prints $\alpha = 0.537$ and $A = 0.299$. The text says the fit extrapolates to 3.8e25 FLOPs and suggests 402B parameters on 16.55T tokens [Llama3].

```python
for a, A in [(0.53, 0.29), (0.537, 0.299)]:
    print(a, A, "->", round(A * 3.8e25**a / 1e12, 2), "T tokens at 3.8e25")
print("6ND from 402B and 16.55T:", f"{6 * 402e9 * 16.55e12:.3e}", "; N from 6ND and 16.55T:", round(3.8e25 / (6 * 16.55e12) / 1e9), "B")
```

The text's two-digit constants give 10.46T tokens, 37 percent below the stated 16.55T. They are not the Figure's values rounded, since 0.537 rounds to 0.54. The Figure's three-digit constants give 16.29T, within 2 percent, and the rounding of their last digit alone allows 15.8T to 16.8T. So the stated optimum agrees with the paper's own Figure, and the two-digit values in its text are too coarse to reproduce it. An exponent change of 0.007, multiplied across $\ln(3.8 \times 10^{25}) = 58.9$, moves the answer by 51 percent. The parameter count is a separate question. Under $C = 6ND$, 3.8e25 FLOPs and 16.55T tokens give 383B parameters, and 402B with 16.55T gives $3.99 \times 10^{25}$, 5 percent above the budget. The paper does not say how it went from the token count to 402B, so I cannot say where the difference comes from. When you use a published fit, take the most precise constants available and check that they reproduce the paper's own numbers first.

Chinchilla's third approach has had the most scrutiny. The replication reconstructed about 240 data points from the paper's figure and fitted the same formula. Its authors report that the paper's estimates are inconsistent with its first two methods and fail at fitting the extracted data, that the stated confidence intervals are implausibly narrow (they would require over 600,000 experiments, against likely fewer than 500 run), that the optimizer stopped before convergence because of a poor choice of loss scale, and that rounding in the body biases the predictions. Their refit agrees with the first two approaches [Replication]. Two cautions: the refit used digitized data with a stated precision of about 0.01 in loss, so it is a reconstruction, and it is one more fit, not the truth. The robust conclusion is the weaker one: size and tokens should grow together, with a ratio near 20 in the Hoffmann setting. The exact exponents are not pinned down by the sources I opened.

## 9. Training past the optimum: serving cost

Compute-optimal means the least training compute for a given loss. It does not count what happens after training. Every token a model serves costs about $2N$ operations, so a smaller model is cheaper for each use. Llama 3's authors say their flagship is about compute-optimal for its budget, but that they trained the smaller models "for much longer than is compute-optimal" and that the results "perform better than compute-optimal models at the same inference budget" [Llama3]. Their 405B model read 38.5 tokens per parameter.

Suppose a model will serve $Q$ tokens in its lifetime, at about $2N$ operations each. Total compute is then $6ND + 2NQ$. Sardana et al. set up the same problem and minimize it at a fixed loss, using Chinchilla's printed constants [Sardana]. The code below is my own version with the refit constants of section 5. Fix a target loss, the one the compute-optimal model reaches at the Gopher budget. For each $N$, the formula gives the tokens $D$ needed to reach that loss. Then search for the $N$ that minimizes the total.

```python
import numpy as np
E, A, B, al, be = 1.8172, 482.01, 2085.43, 0.3478, 0.3658
C0 = 5.76e23
a = be / (al + be); G = (al * A / (be * B)) ** (1 / (al + be))
N0, D0 = G * (C0 / 6) ** a, (C0 / 6) ** (1 - a) / G
Lstar = E + A / N0**al + B / D0**be                       # loss of the compute-optimal model
Ns = np.logspace(np.log10(N0) - 1.5, np.log10(N0) + 0.3, 20000)
gap = Lstar - E - A / Ns**al; Ns = Ns[gap > 0]            # sizes that can reach Lstar at all
Ds = (B / gap[gap > 0]) ** (1 / be)                       # tokens needed at each size
for Q in (0, 1e12, 1e13, 1e14, 1e15):
    total = 6 * Ns * Ds + 2 * Ns * Q; i = total.argmin()
    base = C0 + 2 * N0 * Q
    print(f"served {Q:7.0e}: N={Ns[i]/1e9:5.1f}B D={Ds[i]/1e12:5.2f}T tokens/param={Ds[i]/Ns[i]:7.1f} total vs optimum model {total[i]/base:.2f}x")
```

![[diagram: 07-inference-cost | Cheapest model for one loss target, by how many tokens it will serve.]]

With no serving, the best model has 72.3B parameters on 1.33T tokens (18.4 per parameter). At $10^{13}$ served tokens it has 34.1B parameters on 3.73T tokens, at 0.71 of the cost. At $10^{14}$ it has 20.9B on 13.1T, at 0.39. At $10^{15}$ it has 15.4B on 57.5T, at 0.25. Using the TeX-source constants instead gives the same direction: 0.42 at $10^{14}$ and 0.24 at $10^{15}$, with 11.5B and 7.6B parameters. These are my extrapolations of the formula, far past the 16B-parameter models and 500B tokens it was fitted on. **They count FLOPs only.** At small batch, decode is memory-bound, so real serving cost does not scale as $2N$ per token, and the model also ignores the memory a model needs, the time per response, and whether 57 trillion tokens of text exist. Read the result as a direction, not a plan.

The published version of the argument agrees on the direction and adds the missing cost terms. Sardana et al. find that for an expected demand of about a billion requests one should train models smaller and longer than Chinchilla-optimal. Their examples: a 7B-quality model with $10^{11}$ inference tokens should be 6B parameters on 1.18 times the data, and a 30B-quality model with $10^{13}$ tokens should be 13.6B parameters on 2.84 times the data, 28 percent fewer total FLOPs. They trained 47 models and saw quality keep improving up to 10,000 tokens per parameter, and they note that fitting the law only on data at typical ratios overestimates the value of extra tokens at the extremes. They also warn that a real inference token costs more than a training token's FLOPs would suggest: MFU can be as low as about 1 percent for inference output, against 40 to 60 percent in training [Sardana]. That is the same caution as the bold sentence above, from the authors of the published method.

## 10. Carrying hyperparameters across scale

A scaling study answers how big and how long. It does not say which learning rate to use at the large size, and the practical half of any study is choosing the settings without retuning at full cost. The published tables show that the settings move with size. GPT-3's Table 2.1 lists a learning rate of $6.0 \times 10^{-4}$ for its smallest model and $0.6 \times 10^{-4}$ for the 175B model, and a batch of 0.5M tokens for 125M against 3.2M for 175B; its authors say larger models can typically use a larger batch but require a smaller learning rate [GPT3]. LLaMA's Table 2 has $3.0 \times 10^{-4}$ for the 6.7B and 13B models and $1.5 \times 10^{-4}$ for the 32.5B and 65.2B models, all with 4M-token batches [LLaMA].

I measured the effect on a small scale. This is my experiment on a tiny model, one seed: the byte-level Transformer of lecture 6 at four widths, the same recipe (50 warm-up steps, cosine decay, AdamW, 300 steps) and the same default initialization at every width, with a sweep of the peak learning rate.

```python
import math, pydoc_data.topics as T, torch, torch.nn as nn, torch.nn.functional as F
torch.set_num_threads(4)
data = torch.tensor(list("\n".join(T.topics.values()).encode("utf-8", "ignore")))
cut = int(len(data) * 0.8); train_all, val = data[:cut], data[cut:]
CTX, BATCH = 64, 32

class Tiny(nn.Module):
    def __init__(s, d, layers=3, heads=4):
        super().__init__()
        s.tok, s.pos = nn.Embedding(256, d), nn.Embedding(CTX, d)
        layer = nn.TransformerEncoderLayer(d, heads, 4 * d, dropout=0.0, batch_first=True, norm_first=True)
        s.blocks = nn.TransformerEncoder(layer, layers, enable_nested_tensor=False); s.head = nn.Linear(d, 256)
    def forward(s, x):
        mask = nn.Transformer.generate_square_subsequent_mask(x.shape[1])
        return s.head(s.blocks(s.tok(x) + s.pos(torch.arange(x.shape[1])), mask=mask))

def batch(d, g=None):
    i = torch.randint(0, len(d) - CTX - 1, (BATCH,), generator=g)
    return torch.stack([d[j:j+CTX] for j in i]), torch.stack([d[j+1:j+CTX+1] for j in i])

@torch.no_grad()
def held_out(m):
    g = torch.Generator().manual_seed(1); tot = 0
    for _ in range(20):
        x, y = batch(val, g); tot += F.cross_entropy(m(x).reshape(-1, 256), y.reshape(-1)).item()
    return tot / 20

def final_loss(width, lr, steps=300, seed=0):
    torch.manual_seed(seed); m = Tiny(width); opt = torch.optim.AdamW(m.parameters(), lr=lr, weight_decay=0.0)
    for step in range(steps):
        for g in opt.param_groups: g["lr"] = lr * min(1, (step + 1) / 50) * (0.1 + 0.9 * 0.5 * (1 + math.cos(math.pi * step / steps)))
        x, y = batch(train_all); loss = F.cross_entropy(m(x).reshape(-1, 256), y.reshape(-1))
        opt.zero_grad(); loss.backward(); opt.step()
    l = held_out(m); return l if math.isfinite(l) else float("inf")

LRS = [1e-3, 2e-3, 4e-3, 8e-3, 1.6e-2, 3.2e-2, 6.4e-2, 1.28e-1, 2.56e-1]
print("held-out loss after 300 steps; standard parametrization, same recipe at every width")
print("width  " + "  ".join(f"{lr:7.1e}" for lr in LRS) + "   best lr")
for width in (32, 64, 128, 256):
    row = [final_loss(width, lr) for lr in LRS]
    print(f"{width:5d}  " + "  ".join(f"{v:7.3f}" for v in row) + f"   {LRS[row.index(min(row))]:.1e}")
```

| Width | 1.0e-3 | 2.0e-3 | 4.0e-3 | 8.0e-3 | 1.6e-2 | 3.2e-2 | 6.4e-2 | 1.28e-1 | 2.56e-1 | Best peak rate |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 32 | 2.392 | 2.221 | 2.089 | 1.985 | 1.833 | 1.661 | 1.624 | 1.721 | 44.148 | 6.4e-2 |
| 64 | 2.172 | 2.053 | 1.915 | 1.674 | 1.491 | 1.441 | 1.479 | 30.832 | 762.144 | 3.2e-2 |
| 128 | 1.984 | 1.764 | 1.520 | 1.370 | 1.320 | 1.362 | 4.127 | 176.991 | 12946.067 | 1.6e-2 |
| 256 | 1.605 | 1.401 | 1.289 | 1.281 | 1.604 | 2.990 | 19.250 | 3958.893 | 190355.727 | 8.0e-3 |

Held-out loss in nats per byte after 300 steps. The best rate falls as the model widens, and with the grid extended every best rate is inside it: 6.4e-2 at width 32, 3.2e-2 at 64, 1.6e-2 at 128 and 8e-3 at 256. In this setup the best rate halved with each doubling of width. A rate that is best at width 32 gives 19.25 at width 256, far worse than the best there (1.281), and the loss at the largest rates is huge, because training diverged. So in this setup a learning rate tuned on the small model would hurt the large one. This is one seed on a grid with steps of a factor of two, and it says nothing about whether the halving would continue at larger widths.

**μP.** Yang et al. argue that the shift is a feature of the standard parametrization, and propose the Maximal Update Parametrization (μP), in which many optimal hyperparameters remain stable as width grows. Their procedure, μTransfer, parametrizes the target model in μP, tunes the hyperparameters on a small model, and copies them to the large one without tuning it. They report, for example, transferring from a 13M-parameter model to beat published BERT-large numbers at a tuning cost equal to pretraining BERT-large once, and from 40M parameters to beat the published 6.7B GPT-3 model at 7 percent of its pretraining cost. Their Table 1 lists what transfers: optimization-related hyperparameters (the learning rate), initialization and parameter multipliers. What does not transfer is regularization, such as dropout and weight decay, because its right amount depends on both model size and data size. Transfer across depth, batch size, sequence length and training time is shown with caveats, and the paper says that depth transfer generally does not work for post-layernorm Transformers [MuP]. These are one group's results; the paper's experiments are on Transformers and ResNets at the sizes it tested, and I did not implement μP.

**The critical batch size.** Batch size has its own theory. A gradient from a small batch is noisy, and a gradient from a very large batch is almost exact, so beyond some size more examples per step buy almost nothing. McCandlish et al. define a gradient noise scale and show that it predicts the largest useful batch size, and that it grows as the loss falls [BatchSize]. Their relation is $(S/S_{\min} - 1)(E/E_{\min} - 1) = 1$, where $S$ is the number of steps and $E$ the number of examples processed to reach a given performance, and the critical batch size is $B_{\text{crit}} = E_{\min}/S_{\min}$. At a batch equal to $B_{\text{crit}}$ training takes twice the minimum steps and twice the minimum examples; Kaplan et al. fit $B_{\text{crit}}(L) = B_*/L^{1/\alpha_B}$ with $B_* \approx 2 \times 10^8$ tokens and $\alpha_B \approx 0.21$ [ScalingLaws]. The code evaluates both.

```python
Bstar, alpha_B = 2e8, 0.21                          # Kaplan et al., equation 1.4: B_crit(L) = B* / L^(1/alpha_B), in tokens
for L in (3.0, 2.5, 2.0, 1.8):
    print(f"loss {L}: critical batch about {Bstar / L ** (1 / alpha_B) / 1e6:.1f}M tokens")

# McCandlish et al., equation 2.11: (S/Smin - 1)(E/Emin - 1) = 1, with B_crit = Emin/Smin.
# For a batch B this gives S/Smin = 1 + Bcrit/B (steps) and E/Emin = 1 + B/Bcrit (examples, i.e. compute).
for ratio in (0.1, 1, 10):
    print(f"B = {ratio:>4} x B_crit: {1 + 1/ratio:5.2f}x the minimum steps, {1 + ratio:5.2f}x the minimum examples")
```

The critical batch is about 1.1 million tokens at a loss of 3.0, 2.5 million at 2.5, 7.4 million at 2.0 and 12.2 million at 1.8. A batch ten times smaller than critical needs 11 times the minimum steps for 1.1 times the examples; a batch ten times larger needs 1.1 times the steps and 11 times the compute.

![[diagram: 07-batch-tradeoff | Steps and examples needed, relative to the minimum, as the batch size moves through the critical batch size.]]

This is the logic behind batch-size ramps. Llama 3 405B started at 4 million tokens per batch and doubled twice, to 16 million [Llama3]. My reading is that this is consistent with a critical batch that grows as the loss falls, since Kaplan's fit gives millions of tokens at the losses of large models. The paper's own reason is stability early and efficiency later, and I did not find that it measured the noise scale. Two cautions: the fit comes from Kaplan's models, data and tokenizer, and McCandlish et al. note that the critical batch size depends on the performance level to which you train.

## 11. From loss to scores

A scaling law predicts loss on text from the training distribution. Task scores are another matter. Llama 3's authors predicted benchmark accuracy in two steps: first a linear relation between the loss on the correct answers and the log of the compute, then a sigmoid relation between that loss and accuracy. They report that the prediction, across four orders of magnitude, "only slightly underestimates" the flagship's result on one benchmark [Llama3]. That is one lab's check on one benchmark. Smooth loss can still produce abrupt scores: one study argues that apparent emergence is an effect of all-or-nothing metrics [Mirage], and lecture 8 works that out with a toy model. All of these curves also assume the data keeps coming. Repeated data is close to fresh up to a point and then worth less and less, and lecture 6 gives the figures and their ranges [Muennighoff]. How much clean text exists is not answered by the papers I opened.

## Worked example

Spend the Gopher budget, $5.76 \times 10^{23}$ FLOPs, four ways. The loss values use the Besiroglu et al. refit of the formula: $E = 1.8172$, $A = 482.01$, $B = 2085.43$, $\alpha = 0.3478$, $\beta = 0.3658$ [Replication].

```python
import numpy as np
E, A, B, al, be = 1.8172, 482.01, 2085.43, 0.3478, 0.3658          # Besiroglu et al. refit
loss = lambda N, D: E + A / N**al + B / D**be
C = 5.76e23                                                        # Gopher's reported compute, FLOPs
PF_DAY = 1e15 * 86_400                                             # one petaflop-day in FLOPs
print(f"{C:.2e} FLOPs = {C / PF_DAY:,.0f} petaflop-days")

a = be / (al + be); G = (al * A / (be * B)) ** (1 / (al + be))
N_opt = G * (C / 6) ** a                                           # the formula's optimum (section 5)
N_kaplan = 1.3e9 * (C / PF_DAY) ** 0.73                            # Kaplan's rule, N = 1.3e9 * Cmin^0.73, Cmin in petaflop-days
rows = [("Kaplan's rule", N_kaplan, C / (6 * N_kaplan)), ("Gopher", 280e9, 300e9), ("Chinchilla", 70e9, 1.4e12), ("The formula's optimum", N_opt, C / (6 * N_opt))]
for name, N, D in rows:
    print(f"{name:22s} N = {N/1e9:6.0f}B  D = {D/1e9:7.0f}B  6ND = {6*N*D:.2e}  tokens/param {D/N:6.1f}  loss {loss(N, D):.3f}")
for k in (0.5, 2, 4):
    N = N_opt * k; print(f"N_opt x {k}: loss {loss(N, C / (6 * N)):.4f}, +{100 * (loss(N, C / (6 * N)) / loss(N_opt, C / (6 * N_opt)) - 1):.2f}%")
print(f"time at an assumed 45% MFU on 4,096 A100s: {C / (4096 * 312e12 * 0.45):.2e} s = {C / (4096 * 312e12 * 0.45) / 86_400:.1f} days")
```

| Split | $N$ | $D$ | $6ND$ | Predicted loss |
|---|---|---|---|---|
| Kaplan's rule, $N = 1.3 \times 10^9\, C_{\min}^{0.73}$ | 804B | 119B | 5.76e23 | 2.037 |
| Gopher | 280B | 300B | 5.04e23 | 2.000 |
| Chinchilla | 70B | 1.4T | 5.88e23 | 1.974 |
| The formula's optimum | 72B | 1.33T | 5.76e23 | 1.974 |

For Kaplan's row, I put the budget into his fitted rule with $C_{\min}$ in petaflop-days. 5.76e23 FLOPs is 6,667 of them, so $N = 1.3 \times 10^9 \times 6667^{0.73} = 804$B. That is an extrapolation far beyond his measured range, and his $N$ leaves out embeddings, which at this size changes little. I include it to show the contrast, not as his advice. The formula places Chinchilla at its optimum, 0.026 nats below Gopher. That gap is 1.3 percent. The formula's optimum has 18.4 tokens per parameter, close to the 20 to 22 that Chinchilla's first two methods gave. The flatness is worth noticing: halving or doubling the optimal $N$ at this budget costs only 0.24 and 0.25 percent in loss, and a factor of four costs 1.00 percent. That is why the 70B model, near but not at the formula's 72B, lands at the same predicted loss to three decimals. Now add time: at an assumed 45 percent MFU on 4,096 A100s, the last line prints $1.00 \times 10^{6}$ seconds, 11.6 days (my assumed MFU and GPU count; the method is section 2's).

## Limits and open questions

**The constants are not pinned down.** Chinchilla's third approach gives 32B, 40B or 72B parameters at the Gopher budget depending on which constants you use (section 5), and the replication that supports the refit used digitized data. The exponents and the 20-token ratio are open. What survives every version is that size and tokens grow together, and that Chinchilla's split beats Gopher's.

**Where the Kaplan gap comes from is not settled.** Parameter counting at small scale explains much of it in one later study's simulation and tiny runs, and the learning-rate schedule was the earlier explanation. Which effect was largest in the original runs has not been measured (section 7).

**Extrapolation.** Kaplan's own paper shows how far a fit can be trusted. Its equations for loss against compute and against data intersect, at roughly $10^{12}$ parameters and tokens and a loss of about 1.7 nats, and the authors conclude that the laws "must break down" before that point. They also call it highly uncertain, by an order of magnitude either way, and say they have no solid theoretical understanding of any of the laws [ScalingLaws]. Llama 3's fits used runs up to $10^{22}$ FLOPs to guide a $3.8 \times 10^{25}$ run, 3,800 times larger [Llama3]. The Chinchilla authors saw some concavity in the compute-optimal frontier at high budgets, which suggests that even smaller models may be optimal for large budgets [Chinchilla].

**What "optimal" optimizes.** A compute-optimal point minimizes training compute at a fixed loss on a fixed data distribution. The decision a team faces has other terms: serving cost, latency, memory, the cost of data, and whether more data of this quality exists. A ratio such as 20 or 41 is not a property of language models in general; it depends on the data and the tokenizer. The serving-cost result of section 9 is my extrapolation, it counts only FLOPs, and the published version shows the cost per token is not simply $2N$.

**Data supply.** Kaplan's data estimate assumes data is never reused, and the runs in Chinchilla's analysis all used less than one epoch. Chinchilla's Table 3 asks for 21.2 trillion tokens for a 1-trillion-parameter model, and 216 trillion for 10 trillion parameters, and the authors write that the multiple-epoch regime is left to future work [Chinchilla]. Muennighoff et al. studied it (lecture 6). How much clean text exists is not answered by the papers I opened.

**Utilization and time.** MFU values are reported by their authors, with their own counting of attention and their own peaks, and they move with parallelism, sequence length and cluster size (Llama 3's 43 to 38 percent). My day counts are estimates for one configuration and exclude failures. They show how to compute, not what any run took.

**Hyperparameter transfer.** The width-sweep result in section 10 is my experiment on a tiny model with one seed and a coarse learning-rate grid. μP's results are the authors' and cover the sizes they tried; μP does not transfer regularization, and the transfer across depth has caveats. The critical-batch fit is Kaplan's, for its models and tokenizer. My link between the critical batch and Llama 3's ramp is a reading, not something the Llama 3 paper says.

**Loss against ability.** The curves predict loss. Llama 3's two-step method bridges loss and accuracy for one benchmark and is reported to be slightly pessimistic, in one lab's check. How loss translates into the abilities people care about is open.

## In practice

**Estimate any run on the back of an envelope.** $C = 6ND$, then time $= C / (\text{GPUs} \times \text{peak} \times \text{MFU})$. Use a measured MFU from a short run on your own stack, not a paper's figure, and add time for restarts. The envelope tells you whether a plan is a day, a month or a year.

**Read a model card for tokens per parameter.** A ratio near 20 says training-optimal for the Hoffmann setting; a ratio of 40 to thousands says the builders paid extra training to cut serving cost. Neither says "best".

**Choose size by total cost, not training cost alone.** If a model will be served a lot, a smaller model trained longer can be cheaper overall; then check the part the FLOP formula ignores: memory, latency and real utilization at your batch size.

**Do not extrapolate a fit far past its range**, and take the most precise published constants and check that they reproduce the paper's own numbers first (section 8).

**Plan the schedule with the token budget** (lecture 6), and for your own small experiments, sweep at two or three scales before trusting a trend: one scale tells you nothing about the slope.

**Retune the learning rate when you change width.** Do not copy the small model's value to a large one in the standard parametrization; sweep, or use a parametrization built for transfer, and keep regularization out of the transfer.

**Set the batch size with the noise in mind.** Below the critical batch, more examples per step cut steps almost one for one; far above it they only cost compute. A ramp from a smaller batch is a common practice (Llama 3, GPT-3).

**Common mistake.** Hearing "compute-optimal" as "best". It means least training compute for a given loss on one data distribution.

## Explain it back

<details><summary>Prompt: Estimate how long it takes to train a 70B-parameter model on 1.4 trillion tokens on 1,024 GPUs, and explain each number.</summary>

A good explanation covers:
- Compute is about $6ND$: $2N$ forward and $4N$ backward per token, so $5.9 \times 10^{23}$ FLOPs.
- Time is compute divided by GPUs times peak times MFU; the A100's dense 16-bit peak is 312 TFLOP/s.
- MFU is observed throughput over peak throughput counting only required model operations; reported values run from 21 to 46 percent, and 45 percent gives about 47 days.
- Check the method on LLaMA 65B: 380 tokens per second per GPU on 2,048 GPUs gives 20.8 days, as reported.
- Say what the estimate leaves out: restarts and failures, and attention.
</details>

<details><summary>Prompt: Explain what Kaplan et al. and Hoffmann et al. each advised for a larger budget, and why they differ.</summary>

A good explanation covers:
- Kaplan's best size grows like $C^{0.73}$ and best tokens like $C^{0.27}$; Chinchilla's both like about $C^{0.5}$ (5.4x and 1.9x against 3.2x and 3.2x for ten times the compute).
- The test: Chinchilla, 70B on 1.4T tokens, against Gopher, 280B on 300B, at the same budget.
- Two explanations: a fixed learning-rate schedule and small runs, and parameter counting at small scale; neither is settled.
- The 20-token ratio holds for the Hoffmann setting; the same formula gives 18 to 93 depending on the constants.
</details>

<details><summary>Prompt: Explain why a team might train a small model on far more tokens than compute-optimal.</summary>

A good explanation covers:
- Compute-optimal minimizes training compute for a given loss and ignores serving.
- Every served token costs about $2N$ FLOPs, so total compute is $6ND + 2NQ$; at a fixed loss the best $N$ falls as $Q$ grows (72B, 34B, 21B, 15B in the illustration).
- The flat bottom of the IsoFLOP curve makes the trade cheap in training loss.
- Llama 3 trained its smaller models far past the optimum, and Sardana et al. give the published version.
- The caveat: counting FLOPs only; decode is memory-bound and utilization is low.
</details>

<details><summary>Prompt: Explain how you would choose the learning rate and batch size for a large run from small runs.</summary>

A good explanation covers:
- Published recipes lower the learning rate and raise the batch as models grow (GPT-3, LLaMA).
- In the standard parametrization the best learning rate shifts with width (my small sweep); μP is designed to keep it stable, and its transfer covers the learning rate and initialization but not regularization.
- The critical batch size marks where more examples per step stop helping; it grows as the loss falls.
- At the critical batch, training takes twice the minimum steps and twice the minimum examples.
- Say what is the authors' claim, and what is your own measurement.
</details>

## Interview questions

<details><summary>Question: Derive C ≈ 6ND. Where does the 6 come from, and when is it wrong?</summary>

**Model answer.** Forward: each non-embedding parameter takes part in one multiply and one add per token, so $2N$ operations. Backward: for each weight matrix there are two matrix products of the forward's size, one for the gradient with respect to the input and one with respect to the weights, so $4N$. Total $6N$ per token, $6ND$ for $D$ tokens. It matches GPT-3's 3.14e23 within 0.3 percent and Llama 3's 3.8e25 within 0.2 percent. It drops the attention term $2\,n_{\text{layer}}\,n_{\text{ctx}}\,d_{\text{attn}}$: for Llama 3 8B it understates the forward cost by 15 percent at 8K context and by a factor of 3.5 at 128K, and it is accurate for large models at short context.

**Weak answer.** "Three passes of $2N$." It gives the number but not the reason the backward pass costs twice the forward, and misses when it fails.

**Follow-up.** Does 6ND include recomputation to save memory? No: model FLOPs count only the required forward and backward operations; hardware FLOPs would include the recomputation (PaLM's reason for MFU).
</details>

<details><summary>Question: How long does it take to train 70B parameters on 1.4T tokens on 1,024 GPUs?</summary>

**Model answer.** Compute $= 6 \times 70 \times 10^9 \times 1.4 \times 10^{12} = 5.9 \times 10^{23}$ FLOPs. Time is compute over GPUs times peak times MFU. For A100s the dense 16-bit peak is 312 TFLOP/s; at an assumed 45 percent MFU that is about 47 days. I would calibrate MFU against a known case: LLaMA 65B ran at 380 tokens per second per GPU on 2,048 A100s, 20.8 days for 1.4T tokens, about 48 percent of peak. State that it excludes restarts (Llama 3 had 466 interruptions in 54 days).

**Weak answer.** "Divide the FLOPs by the GPU's FLOPs." It treats peak as achieved and gives a time about twice too short.

**Follow-up.** What is MFU, and how does it differ from hardware FLOPs utilization? Observed tokens per second over the peak throughput counting only the required operations; hardware utilization also counts recomputation, which depends on methodology (PaLM: 46.2 percent MFU against 57.8 percent).
</details>

<details><summary>Question: Kaplan against Chinchilla: what did each advise, and why do they differ?</summary>

**Model answer.** For more compute, Kaplan advised mostly more parameters ($N \propto C^{0.73}$, $D \propto C^{0.27}$); Hoffmann et al. advised growing both about equally ($C^{0.5}$), about 20 tokens per parameter in their data. Their test: 70B on 1.4T tokens beat 280B on 300B at the same budget (MMLU 67.5 against 60.0). The reasons are not settled: Chinchilla's authors point to Kaplan's fixed schedule and small models, and a later study to counting non-embedding parameters at small scale (a local exponent of 0.78 against 0.51). And the exponents themselves depend on the constants: the same formula gave 32B, 40B or 72B at Gopher's budget.

**Weak answer.** "Chinchilla corrected Kaplan, so use 20 tokens per parameter." The ratio belongs to one data set and fit, and the disagreement has more than one possible cause.

**Follow-up.** Is the answer robust anywhere? Yes: in all versions the Chinchilla split beats Gopher's, by 0.026 to 0.057 nats.
</details>

<details><summary>Question: Derive the compute-optimal $N$ and $D$ from $L = E + A/N^\alpha + B/D^\beta$. Then pick $N$ and $D$ for $5.76 \times 10^{23}$ FLOPs.</summary>

**Model answer.** Substitute $D = C/6N$, differentiate in $N$, set to zero: $N_{\text{opt}} = G (C/6)^{a}$ with $G = (\alpha A / \beta B)^{1/(\alpha+\beta)}$, $a = \beta/(\alpha+\beta)$, and $D_{\text{opt}} = G^{-1}(C/6)^{b}$, $b = \alpha/(\alpha+\beta)$. With the Besiroglu refit constants at the Gopher budget: 72B parameters and 1.33T tokens, 18.4 tokens per parameter, predicted loss 1.974. The loss is flat near the optimum: half or double the size costs 0.24 and 0.25 percent, so 70B on 1.4T is as good to three decimals. State which constants: the printed ones give 32B.

**Weak answer.** "Use 20 tokens per parameter, so $N = \sqrt{C/120}$." It reproduces the rule of thumb but skips the derivation and the dependence on constants.

**Follow-up.** Why does $E$ not appear in the optimum? It is a constant: it adds to the loss and does not depend on $N$ or $D$.
</details>

<details><summary>Question: Why would you train an 8B model on 15 trillion tokens?</summary>

**Model answer.** Compute-optimal minimizes training compute, not total cost. Serving costs about $2N$ operations per token, so a smaller model that reaches the same loss with more training is cheaper if it serves a lot. Total compute is $6ND + 2NQ$; in my illustration at $10^{14}$ served tokens the cheapest model for one loss target was 21B parameters on 13T tokens at 0.39 of the cost of the compute-optimal one. Sardana et al. give the published version: for a 30B-quality model and $10^{13}$ inference tokens, 13.6B parameters on 2.84 times the data saves 28 percent of FLOPs. Llama 3's authors say their smaller models, trained far past the optimum, beat compute-optimal ones at the same inference budget. Caveat: FLOPs only; decode is memory-bound and inference MFU can be about 1 percent.

**Weak answer.** "Because more data is always better." It ignores that the choice trades training cost for serving cost, and that returns shrink.

**Follow-up.** What makes the trade cheap in loss? The flat bottom of the IsoFLOP curve: a size error of a factor of two costs about a quarter of one percent.
</details>

<details><summary>Question: How would you fit a scaling law from small runs, and what can go wrong?</summary>

**Model answer.** Train several sizes at several budgets, fit a parabola in $\log N$ at each budget to find the minimum, and fit a power law to the minima; or fit the parametric formula to all points. Problems: noise on a flat curve (my simulation: 0.01 nats of noise gives a 17 percent spread in the estimated optimum), rounding of published constants (Llama 3's two-digit constants gave 10.5T tokens against the stated 16.55T), optimizer convergence and digitized data (the replication), schedule length, parameter counting at small scale, and extrapolating past the range (Llama 3 extrapolated 3,800 times in compute). Fit at two or three scales before trusting a slope.

**Weak answer.** "Fit a line on a log-log plot." It misses the floor, the flat optimum and the sensitivity to constants.

**Follow-up.** How far can a fit be trusted? Kaplan's own paper says its laws must break down before about $10^{12}$ parameters and tokens.
</details>

<details><summary>Question: How do you set the learning rate and batch size for the large run from the small ones?</summary>

**Model answer.** First, do not copy: published recipes use smaller learning rates and larger batches as models grow (GPT-3: $6 \times 10^{-4}$ and 0.5M tokens at 125M, $0.6 \times 10^{-4}$ and 3.2M at 175B), and in my small sweep the best learning rate moved with width. μP is a parametrization in which many optimal hyperparameters, such as the learning rate, stay stable as width grows, so you tune a small model and transfer; regularization does not transfer, and depth transfer has caveats. For batch size, use the critical batch size: below it more examples cut steps nearly one for one, above it they waste compute; it grows as loss falls (Kaplan: about 1.1M tokens at loss 3.0 and 12M at 1.8). Validate on a mid-sized run before the big one.

**Weak answer.** "Use the same learning rate and scale the batch." In the standard parametrization the optimum shifts.

**Follow-up.** What is the critical batch size at a batch equal to it? Twice the minimum steps and twice the minimum examples.
</details>

<details><summary>Question: What is irreducible loss, and why can't loss reach zero?</summary>

**Model answer.** $E$ in $L = E + A/N^\alpha + B/D^\beta$ is the loss of a perfect model on this text, the entropy of the data. Text is not fully predictable: after "the" in the lecture-6 table model four words follow equally, so the best table costs $4/13 \times \ln 4 = 0.427$ nats. In the fits, $E$ is 1.69 to 1.82, and it depends on the data and tokenizer. The two other terms vanish as size and data grow. This is also why the "16 percent per ten times" figure applies to the reducible part only.

**Weak answer.** "Because models are not big enough." That is the second term, not the floor.

**Follow-up.** Is $E$ a fixed property of English? No: it depends on the vocabulary and tokenization, and Kaplan's constants "do not have a fundamental meaning".
</details>

## Check yourself

<details><summary>A model has 70 billion parameters and trains on 1.4 trillion tokens. Estimate its training compute and its tokens per parameter.</summary>Compute is about $6 \times 70 \times 10^9 \times 1.4 \times 10^{12} = 5.9 \times 10^{23}$ FLOPs. The ratio is $1.4 \times 10^{12} / (70 \times 10^9) = 20$ tokens per parameter, the Chinchilla rule of thumb for its setting.</details>

<details><summary>If loss follows $(N_c / N)^{0.076}$, by how much does it fall when the parameter count is multiplied by ten? What changes if the formula has a floor $E$?</summary>It is multiplied by $10^{-0.076} = 0.84$, a 16 percent fall. With a floor, the fixed percentage applies only to the reducible part, and the total loss approaches $E$ instead of zero.</details>

<details><summary>A run delivers 380 tokens per second per GPU for a 65.2B-parameter model on A100s. What is its MFU, counting only 6N?</summary>$6 \times 65.2 \times 10^9 \times 380 = 1.49 \times 10^{14}$ FLOP/s, divided by the A100's 312 TFLOP/s peak gives 0.476, about 48 percent.</details>

<details><summary>In the loss formula, what do the three terms $E$, $A/N^{\alpha}$ and $B/D^{\beta}$ stand for?</summary>$E$ is the irreducible loss, the entropy of the text. $A/N^{\alpha}$ is the extra loss from a model of finite size. $B/D^{\beta}$ is the extra loss from training on a finite number of tokens.</details>

<details><summary>Why can a model trained on 38.5 tokens per parameter, or many more, still be a sensible choice, and what does the usual calculation leave out?</summary>Compute-optimal minimizes training compute for a given loss. A model that will serve a very large number of tokens pays about $2N$ per token each time, so shrinking $N$ and training longer to reach the same loss can cut total compute. The calculation counts FLOPs only: decode is memory-bound and inference utilization can be far lower than training's.</details>

## References
