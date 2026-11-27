---
format: 2
course: inference-and-serving
order: 6
slug: speculative-decoding
title: Speculative decoding
promise: Explain why a cheap model's guesses can be checked by the large model at almost the cost of one step without changing the output distribution, compute the speedup, and decide when drafting, tree verification and batch size make it pay.
visibility: public
video: false
minutes: 55
objectives:
  - Compute the acceptance probability and the correction distribution for a draft token, and show that the output distribution equals the target's.
  - Compute the expected tokens per round and the wall-time speedup from the acceptance rate, the number of proposals and the draft cost, and choose the number of proposals.
  - Explain how a separate draft model, a prompt-lookup table, Medusa heads, EAGLE and multi-token prediction differ, and how a tree of candidates is verified in one pass.
  - Explain why verifying several tokens costs about the same as one only while the pass is memory-bound, and how batch size and context length move that limit.
  - Say what a draft costs in memory and what an engine must do with rejected tokens, and evaluate the method on your own traffic.
prerequisites: [prefill-and-decode, batching-and-scheduling]
sources:
  - { id: SpeculativeDecoding, title: "Fast Inference from Transformers via Speculative Decoding (arXiv 2211.17192 v2, 18 May 2023, ICML 2023)", url: "https://arxiv.org/abs/2211.17192", used_for: "sections 2 to 4 (algorithm, speculative sampling, Theorems 3.5 to 3.11, Table 1, Table 2), the appendix check of the formula (A.3, Table 4), experiments on T5-XXL, lenience" }
  - { id: SpecSampling, title: "Accelerating Large Language Model Decoding with Speculative Sampling (arXiv 2302.01318 v1, 2 Feb 2023)", url: "https://arxiv.org/abs/2302.01318", used_for: "abstract and evaluation (independent proposal; Chinchilla 70B, 2 to 2.5 times in a distributed setup; distribution preserved within hardware numerics; greedy outputs need not be identical)" }
  - { id: Medusa, title: "Medusa: Simple LLM Inference Acceleration Framework with Multiple Decoding Heads (arXiv 2401.10774 v3, 14 Jun 2024, ICML 2024)", url: "https://arxiv.org/abs/2401.10774", used_for: "decoding heads, tree attention, typical acceptance, the authors' speedups at batch size 1" }
  - { id: EAGLE, title: "EAGLE: Speculative Sampling Requires Rethinking Feature Uncertainty (arXiv 2401.15077 v3, 4 Mar 2025)", url: "https://arxiv.org/abs/2401.15077", used_for: "draft from target features and a token sequence advanced by one step, tree drafting, training cost, Table 7 (speedup against batch size, throughput)" }
  - { id: DeepSeekV3, title: "DeepSeek-V3 Technical Report (arXiv 2412.19437 v2, 18 Feb 2025)", url: "https://arxiv.org/abs/2412.19437", used_for: "section 2.2 (multi-token prediction modules) and section 5.4.3 (acceptance of the second token)" }
  - { id: DistillSpec, title: "DistillSpec: Improving Speculative Decoding via Knowledge Distillation (arXiv 2310.08461 v2, 31 Mar 2024)", url: "https://arxiv.org/abs/2310.08461", used_for: "abstract: aligning a draft with the target by distillation; on-policy data; the authors' 10 to 45 percent gain" }
  - { id: MagicDec, title: "MagicDec: Breaking the Latency-Throughput Tradeoff for Long Context Generation with Speculative Decoding (arXiv 2408.11049 v5, 2 Apr 2025, ICLR 2025)", url: "https://arxiv.org/abs/2408.11049", used_for: "sections 1 and 3: why speculation can help at large batch with long context, critical sequence length, sparse-cache drafts" }
  - { id: ScalingBook, title: "How To Scale Your Model, Part 7: All About Transformer Inference (Google DeepMind, 4 Feb 2025), Appendix D", url: "https://jax-ml.github.io/scaling-book/inference/", used_for: "speculative sampling: shared cache loads, a throughput win for long context, why a small matching draft often does not exist, embedded draft heads" }
  - { id: vLLM, title: "vLLM documentation (stable): Speculative Decoding and Production Metrics", url: "https://docs.vllm.ai/en/stable/features/speculative_decoding/", used_for: "Speculative Decoding page dated 11 Nov 2026, read 25 Nov 2026: methods, selection table, speculative-config keys and examples, custom speculators, lossless guarantees, lossy verification; metrics page: accepted tokens per draft position" }
  - { id: HFAssist, title: "Hugging Face Transformers documentation: Speculative decoding (assisted decoding), read 25 Nov 2026", url: "https://huggingface.co/docs/transformers/en/assisted_decoding", used_for: "the assistant model should share the tokenizer; no batched inputs; prompt lookup decoding; early-exit assistants" }
checked: 2026-11-25
---
## In brief

Suppose you are a senior editor with a long article to write, and you have a fast assistant who types a plausible next few words each time. Writing every word yourself is slow. So you let the assistant draft the next four words. Then you read the draft and, in a single glance, check it from the start. You accept every word you agree with, up to the first word you would not have written. At that word you write your own and throw away the rest of the draft.

If the assistant is good, you accept three or four words per glance. If the assistant is poor, you accept none, and you still write one word per glance, just as before. Your final article is exactly what you would have written yourself. The assistant only saves your time.

The key is that reading a draft is far cheaper than writing from scratch. In a language model, writing the next word means pushing the whole large model through its memory once. Checking four proposed words costs almost the same single push, because the model can examine all four positions at once. So a small, fast model guesses, and the large model confirms: the large model's own text, in less time. That is **speculative decoding**.

Where the analogy breaks: your editor's glance is free, and the model's check is not. Checking four words uses four times the arithmetic, and it is only cheap because the machine would otherwise sit idle waiting for memory. On a busy machine that has no idle arithmetic to spare, guess-and-check can lose time. Also, a human decides by taste, while the model uses an exact probability rule, and that rule is what guarantees the text is unchanged.

## 1. Decode leaves arithmetic idle

Decoding with a large model is slow because each output token needs a full pass, and a pass with one token is limited by reading the weights from memory. Lecture 1 showed it: reading 16 GB of weights takes 8 ms, and the arithmetic takes 0.05 ms. A pass with 5 tokens still takes about 8 ms, because the weights are read once however many tokens ride along, up to about 150. The original paper makes the same observation: inference from large models is often bottlenecked on memory bandwidth and communication, not arithmetic, so extra compute may be available [SpeculativeDecoding].

The obstacle to using it is the dependency. Token 101 cannot be computed until token 100 is known. Speculation breaks the dependency with a guess: assume the next few tokens, then check the assumption in parallel.

## 2. Draft, then verify

A **draft model** is a small, cheap model that proposes tokens, and the **target model** is the large one whose output we want. Each round has three steps.

1. **Draft.** The draft model generates $\gamma$ tokens one after another. It is cheap, so these steps are short.
2. **Verify.** The target runs once over the prefix plus all $\gamma$ proposed tokens. Because the proposals are already in place, one pass produces the target's probability distribution at every proposed position, plus one more after the last.
3. **Accept.** Go through the proposals in order. Accept each with a probability based on the two models' distributions. At the first rejection, discard the rest and sample a replacement for that position. If all are accepted, sample one bonus token from the final distribution.

![[diagram: 06-draft-verify | The draft proposes four tokens, the target checks all four in one pass, and the first rejected token is replaced by the target's own choice.]]

Why can the target check all positions at once? Because attention is causal: the distribution at position $i$ depends only on the tokens before $i$. Those are the prefix plus the proposals, and all are known when the verify pass starts. The pass computes the same distributions that $\gamma + 1$ separate decode steps would have computed if the proposals had been the real tokens. If a proposal is rejected, the distributions after it are discarded, because they were computed under a wrong assumption.

Every round yields at least one token, so the number of target passes can never exceed that of ordinary decoding, and it can yield up to $\gamma + 1$ [SpeculativeDecoding]. Passes are not time. A round also pays for the draft steps, and when the verify pass is compute-bound it costs more than one decode pass, so wall time can be worse than ordinary decoding even though the pass count is not. Section 8 shows when.

The verify pass has a familiar shape: each request contributes $\gamma + 1$ tokens that attend to the cache and to each other. That is a short prefill chunk (Lecture 1), and an engine can run it with the same machinery.

## 3. The accept rule keeps the distribution exact

Let $p(x)$ be the target's probability for a token $x$ and $q(x)$ the draft's. The draft proposes $x$ sampled from $q$. Accept it with probability $\min(1, p(x)/q(x))$. If $x$ is rejected, sample a replacement from the **residual distribution**, the part of $p$ that $q$ under-covers:

$$p'(x) = \frac{\max(0,\; p(x) - q(x))}{\sum_{y} \max(0,\; p(y) - q(y))}.$$

The paper shows that a token produced this way has distribution exactly $p$, for any draft model [SpeculativeDecoding]. A concurrent paper from another group reached the same algorithm and states that it preserves the target distribution within hardware numerics [SpecSampling]. A bad draft only lowers the acceptance rate. It never changes the text.

![[diagram: 06-accept-reject | The accepted mass is the overlap of the two distributions. The draft's surplus is rejected, and the target's shortfall is filled by resampling.]]

The **acceptance rate** $\alpha$ is the probability that a proposed token is accepted. It equals the overlap of the two distributions, $\alpha = \sum_x \min(p(x), q(x))$, because the draft proposes $x$ with probability $q(x)$ and it is accepted with probability $\min(1, p(x)/q(x))$, so token $x$ is proposed and accepted with probability $\min(p(x), q(x))$. Here is why the rule is exact. The probability that the final token is $x$ has two parts. The draft proposes $x$ and it is accepted: $\min(p(x), q(x))$. Or something is rejected, with probability $1 - \alpha$, and $x$ is drawn from the residual:

$$(1 - \alpha) \cdot \frac{p(x) - \min(p(x), q(x))}{1 - \alpha} = p(x) - \min(p(x), q(x)).$$

The normalizer of the residual is $\sum_y (p(y) - q(y))^+ = 1 - \alpha$, which is why the factors cancel. Adding the two parts gives $p(x)$. The argument holds at each position given the same prefix, and the chain rule extends it to the whole sequence.

A sampler makes it concrete. The "models" below are tables of next-token probabilities given the last token, over a vocabulary of 5, so exact sequence probabilities can be computed and compared. The draft is a blend of the target and a different table. The code generates 100,000 three-token sequences with $\gamma = 4$ and compares the 125 sequence frequencies with the exact target probabilities, built by the chain rule. Run this lecture's code blocks in one session, in order.

```python
import numpy as np
rng = np.random.default_rng(0)
V = 5
def rows(seed, temp):
    r = np.random.default_rng(seed); L = r.normal(size=(V, V)) * temp
    P = np.exp(L); return P / P.sum(1, keepdims=True)
Pt = rows(1, 1.5)                                   # target: next-token table given the last token
Pd = 0.6 * Pt + 0.4 * rows(2, 1.5)                  # draft: similar, but not equal

def spec_step(last, gamma):
    xs, qs, prev = [], [], last
    for _ in range(gamma):                          # the draft proposes gamma tokens in turn
        q = Pd[prev]; x = rng.choice(V, p=q); xs.append(x); qs.append(q); prev = x
    ps = [Pt[last]] + [Pt[x] for x in xs]           # the target scores every position in ONE pass
    out = []
    for i, x in enumerate(xs):
        if rng.random() < min(1.0, ps[i][x] / qs[i][x]): out.append(x)            # accept
        else:
            resid = np.maximum(ps[i] - qs[i], 0); resid /= resid.sum()             # reject: resample
            out.append(rng.choice(V, p=resid)); return out, len(out) - 1
    out.append(rng.choice(V, p=ps[gamma])); return out, gamma                     # bonus token

N, counts = 100_000, np.zeros((V, V, V))
for _ in range(N):                                  # 3-token sequences after token 0
    seq, last = [], 0
    while len(seq) < 3:
        out, _ = spec_step(last, 4); seq += out; last = seq[-1]
    counts[tuple(seq[:3])] += 1
for name, P in (("target", Pt), ("draft", Pd)):
    exp = np.einsum("a,ab,bc->abc", P[0], P, P) * N   # chain rule
    print(name, ((counts - exp) ** 2 / exp).sum())
print("mean row overlap", np.mean([np.minimum(Pt[i], Pd[i]).sum() for i in range(V)]))
```

```
target 123.01687466896107
draft 51836.61901262749
mean row overlap 0.828177146894005
```

A chi-square statistic near its degrees of freedom (124) means the data fit. Against the target the statistic is 123.0: the output is statistically indistinguishable from the target, although most tokens came from the draft. Against the draft's distribution it is 51,837, a hopeless fit. The mean acceptance rate over the table rows was 0.83.

## 4. Tokens per round, and the speedup

If each token is accepted independently with probability $\alpha$, the number of tokens produced per round is a capped geometric variable. A round always yields one token. The first proposal adds a token if it is accepted, with probability $\alpha$. The second adds one if the first and second are both accepted, with probability $\alpha^2$, and so on, so the expected count is $1 + \alpha + \dots + \alpha^\gamma$ [SpeculativeDecoding]:

$$\mathbb{E}[\text{tokens per round}] = \frac{1 - \alpha^{\gamma + 1}}{1 - \alpha}.$$

With $\alpha = 0.8$ and $\gamma = 5$ that is $1 + 0.8 + 0.64 + 0.512 + 0.410 + 0.328 = 3.69$ tokens per target pass. With $\alpha = 0.6$ and $\gamma = 2$ it is 1.96. The gain saturates: more proposals help only when the early ones keep being accepted.

The draft is not free. Let $c$ be the **cost coefficient**: the time of one draft step divided by the time of one target step. One round costs $\gamma c + 1$ target steps (the drafts, then one verify), so the expected speedup in time is

$$\text{speedup} = \frac{1 - \alpha^{\gamma + 1}}{(1 - \alpha)(\gamma c + 1)}.$$

If $\alpha > c$, some $\gamma$ gives a speedup, but only in the paper's setting, where the verify pass costs one ordinary step because the target is memory-bound. At large batch the verify pass is not free and the condition no longer holds (section 8). The paper's drafts were around two orders of magnitude smaller than the target, with $c$ below 0.05. The paper also gives the extra arithmetic: with $\hat c$ the ratio of arithmetic per token of the draft to the target, the arithmetic increases by the factor $(1 - \alpha)(\gamma \hat c + \gamma + 1)/(1 - \alpha^{\gamma + 1})$ [SpeculativeDecoding]. The code reproduces the paper's Table 1 (with $c = \hat c = 0$), and its appendix check of the formula against measurements on T5-XXL. The paper estimated $c$ from profiler traces: 0.02 for T5-small, 0.04 for T5-base and 0.11 for T5-large [SpeculativeDecoding].

```python
def tokens_per_round(a, g): return (1 - a ** (g + 1)) / (1 - a)                     # expected tokens, capped geometric
def speedup(a, g, c=0.0, c_hat=0.0): return tokens_per_round(a, g) / (g * c + 1)    # wall-time speedup, Leviathan et al. Theorem 3.8
def extra_work(a, g, c_hat=0.0): return (1 - a) * (g * c_hat + g + 1) / (1 - a ** (g + 1))   # arithmetic factor, Theorem 3.11

print("paper Table 1 (free draft):  alpha gamma  work  speedup")
for a, g in ((0.6, 2), (0.7, 3), (0.8, 2), (0.8, 5), (0.9, 2), (0.9, 10)):
    print(f"                             {a:5.1f} {g:5d} {extra_work(a, g):5.2f} {speedup(a, g):7.2f}")
print("8B target, 0.5B draft: c = 0.0625, alpha = 0.8")
for g in (1, 2, 3, 4, 5, 7, 8, 10):
    print(f"  gamma {g:2d}: {tokens_per_round(0.8, g):.2f} tokens per round, speedup {speedup(0.8, g, 0.0625):.2f}")
print("best gamma:", max(range(1, 21), key=lambda g: speedup(0.8, g, 0.0625)))
print("weak draft, alpha 0.3, best gamma", max(range(1, 21), key=lambda g: speedup(0.3, g, 0.0625)), "speedup", round(speedup(0.3, 2, 0.0625), 2))

print("the paper's appendix check on T5-XXL (c estimated by the paper from profiler traces):")
for name, a, g, c, measured in (("EnDe, T5-small, T=0", 0.75, 7, 0.02, 3.4), ("CNNDM, T5-small, T=0", 0.65, 5, 0.02, 3.1), ("EnDe, T5-large, T=0", 0.82, 7, 0.11, 1.7)):
    print(f"  {name:22s} formula {speedup(a, g, c):.2f}, paper measured {measured}")
```

```
paper Table 1 (free draft):  alpha gamma  work  speedup
                               0.6     2  1.53    1.96
                               0.7     3  1.58    2.53
                               0.8     2  1.23    2.44
                               0.8     5  1.63    3.69
                               0.9     2  1.11    2.71
                               0.9    10  1.60    6.86
8B target, 0.5B draft: c = 0.0625, alpha = 0.8
  gamma  1: 1.80 tokens per round, speedup 1.69
  gamma  2: 2.44 tokens per round, speedup 2.17
  gamma  3: 2.95 tokens per round, speedup 2.49
  gamma  4: 3.36 tokens per round, speedup 2.69
  gamma  5: 3.69 tokens per round, speedup 2.81
  gamma  7: 4.16 tokens per round, speedup 2.89
  gamma  8: 4.33 tokens per round, speedup 2.89
  gamma 10: 4.57 tokens per round, speedup 2.81
best gamma: 7
weak draft, alpha 0.3, best gamma 2 speedup 1.24
the paper's appendix check on T5-XXL (c estimated by the paper from profiler traces):
  EnDe, T5-small, T=0    formula 3.16, paper measured 3.4
  CNNDM, T5-small, T=0   formula 2.40, paper measured 3.1
  EnDe, T5-large, T=0    formula 2.50, paper measured 1.7
```

All six rows match the paper's Table 1. The table shows the trade: the 6.86 times speedup at $\alpha = 0.9$ and $\gamma = 10$ costs 1.6 times the arithmetic. The paper also notes that the memory traffic for weights and cache falls by the factor of the expected tokens per round, because the target is read once per round: time is saved by trading arithmetic for bandwidth [SpeculativeDecoding].

Against the paper's own measurements the formula is right to within about a third in both directions: for English-to-German with T5-small it gives 3.16 against 3.4 measured; for summarization 2.40 against 3.1; and with T5-large the error goes the other way, 2.50 against 1.7. The paper gives two causes for the larger gaps: optimization differences between its implementation and the baseline, and the independence assumption for the acceptance rate being only an approximation [SpeculativeDecoding]. That is good for choosing $\gamma$ and for judging whether speculation is worth trying. It is not a forecast. Real acceptance varies with content: boilerplate and repeated text are easy to predict, novel reasoning is not, so any quoted speedup is an average over a workload whose mix you may not share.

## 5. Choosing the number of proposals

For the 8B target with the 0.5B draft, $c = 0.0625$ and $\alpha = 0.8$. The table above gives the speedup for each $\gamma$:

![[diagram: 06-speedup-vs-gamma | With a fixed acceptance rate and draft cost, the speedup peaks at seven proposals and then declines.]]

The best $\gamma$ is 7 (2.8947 against 2.8861 at 8), and the curve is flat near it, so a choice of 4 to 8 loses little. The paper observed the same shape and noted that if the acceptance rate could be predicted per step, varying $\gamma$ during generation could add up to 60 percent more improvement in its idealized analysis [SpeculativeDecoding]. At high batch sizes the best $\gamma$ falls: the verify pass has $B(\gamma + 1)$ tokens, so each extra proposal moves the pass toward the compute-bound regime.

The condition $\alpha > c$ is easy to meet at small batch. With $c = 0.0625$, a draft that agrees with the target only 30 percent of the time still helps: for $\alpha = 0.3$ the best choice is $\gamma = 2$, giving $(1 - 0.3^3)/0.7 = 1.39$ tokens per round at a cost of $2 \times 0.0625 + 1 = 1.125$ steps, a speedup of 1.24. That is why a lookup that costs almost nothing can pay even when it is right rarely. The paper's bigram table gave $\alpha = 0.2$ and a 1.25 times speedup at $\gamma = 3$ on one translation task [SpeculativeDecoding].

## 6. Where drafts come from

**What a draft must satisfy.** The accept rule compares $p(x)$ and $q(x)$ for the same token $x$, so the draft must produce distributions over the same vocabulary: in practice the same tokenizer. The Hugging Face documentation says the method works best when the assistant is significantly smaller than the main model and uses the same tokenizer [HFAssist]. Beyond that, speed depends on alignment: acceptance is the overlap of the two distributions. A small model from the same family is the usual choice, but the Scaling Book notes that a suitable small sibling often does not exist, and that even when it does, it can be too expensive if the acceptance rate is low [ScalingBook]. DistillSpec trains the draft to match the target by knowledge distillation, with data generated by the draft itself and a divergence chosen for the task, and reports 10 to 45 percent more speedup than standard speculation on its benchmarks [DistillSpec].

**Drafts without a draft model.** The paper's negligible-cost drafts are n-gram tables and copying from the context; for summarization or chat it suggests copying tokens from the context, because such outputs often repeat the input, and did not test this [SpeculativeDecoding]. Hugging Face's prompt lookup decoding does that: it finds overlapping n-grams in the prompt to propose candidates, and suits input-grounded tasks such as summarization [HFAssist]. vLLM lists draft models, EAGLE, multi-token prediction, n-gram lookup and suffix decoding, which matches against prior responses [vLLM]. Its qualitative table gives draft models, EAGLE and MTP the largest latency gains and n-gram and suffix methods low to medium gains with no extra model to host [vLLM].

**Heads on the target: Medusa.** Medusa adds $K$ extra decoding heads on the target's last hidden state; head $k$ predicts the token $k + 1$ positions ahead. Each head is one layer, initialized from the model's own output head, and trained with the backbone frozen (Medusa-1) or together with it (Medusa-2) [Medusa]. No separate model is served, and the heads' distribution is aligned with the target by construction. But one head's guess is not a sequence: the top few guesses of each head are combined into a tree of candidates.

**Tree verification.** A tree of candidates is checked in one pass by changing the attention mask. Each candidate token may attend to the whole prompt, to itself and to its ancestors in the tree, and to nothing else, and its position index is its depth. Medusa's authors describe this tree attention and note that the number of new tokens is the sum over levels of the product of the branching factors [Medusa]. The block below builds the mask for the six candidates in the diagram, and checks the claim on real GPT-2 small (`transformers` 5.24, CPU): one pass over 13 tokens gives the same logits as six ordinary passes, one per root-to-candidate path. The words are arbitrary plausible continuations; the point is the mask.

![[diagram: 06-tree-verify | Six candidate tokens in two levels, and the mask that lets each see only its own path. One pass checks them all.]]

```python
import torch, math, copy
from transformers import AutoTokenizer, AutoModelForCausalLM

tok = AutoTokenizer.from_pretrained("gpt2")
target = AutoModelForCausalLM.from_pretrained("gpt2").eval()                       # GPT-2 small (transformers 5.24, torch 2.15 CPU)
prompt = tok("The quick brown fox jumps over the", return_tensors="pt").input_ids[0]
words = [" lazy", " sleeping", " dog", " cat", " fence", " dog"]                  # six candidate tokens in two levels: two first tokens, two children each
parent = [-1, -1, 0, 0, 1, 1]                                                      # index of each candidate's parent (-1: the prompt)
cand = torch.tensor([tok(w).input_ids[0] for w in words])
P, T = len(prompt), len(cand)
depth = [0 if p < 0 else 1 for p in parent]
pos = torch.cat([torch.arange(P), torch.tensor([P + d for d in depth])])[None]    # a candidate sits at its depth below the prompt
mask = torch.zeros(P + T, P + T, dtype=torch.bool)
mask[:P, :P] = torch.tril(torch.ones(P, P, dtype=torch.bool))                      # the prompt is ordinary causal attention
mask[P:, :P] = True                                                                # every candidate sees the whole prompt
for i in range(T):
    j = i
    while j >= 0: mask[P + i, P + j] = True; j = parent[j]                        # ... and itself and its ancestors, nothing else
print(mask[P:, P:].int())

with torch.no_grad():
    tree = target(input_ids=torch.cat([prompt, cand])[None], position_ids=pos, attention_mask=mask[None, None]).logits[0]
    worst = 0.0
    for i in range(T):                                                             # one ordinary pass per root-to-candidate path
        path, j = [], i
        while j >= 0: path.append(j); j = parent[j]
        ref = target(torch.cat([prompt, cand[path[::-1]]])[None]).logits[0, -1]
        worst = max(worst, (ref - tree[P + i]).abs().max().item())
print(f"one tree pass of {P + T} tokens against {T} ordinary passes: largest logit difference {worst:.1e}")
```

```
tensor([[1, 0, 0, 0, 0, 0],
        [0, 1, 0, 0, 0, 0],
        [1, 0, 1, 0, 0, 0],
        [1, 0, 0, 1, 0, 0],
        [0, 1, 0, 0, 1, 0],
        [0, 1, 0, 0, 0, 1]], dtype=torch.int32)
one tree pass of 13 tokens against 6 ordinary passes: largest logit difference 1.4e-04
```

The difference of $10^{-4}$ in logits is float32 rounding from a differently shaped computation (section 10). A tree buys acceptance, since several candidates per level raise the chance that one matches, and costs arithmetic, since the verify pass now carries every node. EAGLE's authors found that at their largest tested batch size, the computing budget was tight enough that not using tree attention was more advantageous [EAGLE].

**Features, not tokens: EAGLE.** EAGLE drafts from the target's own second-to-top-layer features instead of from tokens. Its authors observe that autoregression at the feature level is easier than at the token level, but that the uncertainty of sampling hurts it, which they fix by feeding the draft the token sequence advanced by one step along with the features. The draft reuses the target's embedding layer and output head and adds one fully connected layer and one decoder layer, so for the 70B model it trains fewer than 1B parameters, in 1 to 2 days on four A100 GPUs. It drafts a tree: a 10-token tree takes 3 forward passes [EAGLE]. These are the authors' figures; they report 2.7 to 3.5 times latency speedup for LLaMA2-Chat 70B with the output distribution unchanged.

**Multi-token prediction.** DeepSeek-V3 is trained with extra modules that each predict one further token, using the shared embedding and output head and one transformer block per depth; the report says the principle of keeping the causal chain is similar to EAGLE's, but the objective is to improve training. At inference the modules can be dropped, or reused for speculative decoding; the report states that the acceptance rate of the second predicted token is between 85 and 90 percent across topics, giving 1.8 times the tokens per second [DeepSeekV3]. That is the model authors' own figure on their own model.

**Early exit.** A draft can also be part of the target: the Hugging Face documentation shows an `assistant_early_exit` option that drafts with the first few layers of the same model, for models trained for it [HFAssist]. The next section builds a weak version of that idea.

## 7. On a real model

Here is speculative decoding with two real GPT-2 models. The target is GPT-2 small. The draft is built from it: its first 4 or 8 of 12 layers, with the same embeddings and output head. **This draft is my own construction.** It was not trained to be a draft, so I expect a poor match. The loop is greedy (proposals are accepted when they equal the target's most likely token), has no KV cache (clear, not fast), and records for each draft position how often it was accepted given that the positions before it were. It compares the result with plain greedy decoding of the target on eight 32-token prompts from the same docstring text as before, generating 32 tokens each.

```python
import inspect
def truncated(model, n_layers):                      # a weak draft built from the target itself: its first n layers, same embeddings and head
    cfg = copy.deepcopy(model.config); cfg.n_layer = n_layers
    d = AutoModelForCausalLM.from_config(cfg).eval()
    keep = {k: v for k, v in model.state_dict().items() if not k.startswith("transformer.h.") or int(k.split(".")[2]) < n_layers}
    d.load_state_dict(keep, strict=False); return d

@torch.no_grad()
def greedy_spec(target, draft, ids, new_tokens, gamma):
    """Greedy speculative decoding without a KV cache (clear, not fast). Returns the tokens, per-position accept counts, rounds."""
    seq, accepted, tested, rounds = ids.clone(), [0] * gamma, [0] * gamma, 0
    while len(seq) - len(ids) < new_tokens:
        d = seq.clone()
        for _ in range(gamma): d = torch.cat([d, draft(d[None]).logits[0, -1].argmax()[None]])        # the draft proposes gamma tokens
        t = target(d[None]).logits[0, len(seq) - 1:].argmax(-1)                                       # ONE target pass scores all positions
        n = 0
        while n < gamma and d[len(seq) + n] == t[n]: accepted[n] += 1; n += 1                         # accept the matching prefix
        for k in range(min(n + 1, gamma)): tested[k] += 1                                             # positions that were actually tested
        seq = torch.cat([seq, t[: n + 1]]); rounds += 1                                               # the target's own token replaces the first miss
    return seq[: len(ids) + new_tokens], accepted, tested, rounds

def greedy_plain(target, ids, new_tokens):          # ordinary greedy decoding of the target alone, with its KV cache
    return target.generate(ids[None], max_new_tokens=new_tokens, do_sample=False, pad_token_id=50256)[0]

text = "\n\n".join(inspect.cleandoc(getattr(t, n).__doc__) for t in (str, list, dict, set, bytes) for n in sorted(dir(t)) if not n.startswith("_") and getattr(t, n).__doc__)
tokens = tok(text, return_tensors="pt").input_ids[0]
prompts = [tokens[i * 40: i * 40 + 32] for i in range(8)]            # eight 32-token prompts from the docstrings
gamma, new = 4, 32
count = lambda m: sum(p.numel() for p in m.transformer.h.parameters()) + m.transformer.wte.weight.numel()   # parameters read per token: blocks + output head
for n_layers in (4, 8):
    draft = truncated(target, n_layers)
    acc, tst, rounds, same = [0] * gamma, [0] * gamma, 0, True
    for p in prompts:
        out, a, t_, r = greedy_spec(target, draft, p, new, gamma)
        acc = [x + y for x, y in zip(acc, a)]; tst = [x + y for x, y in zip(tst, t_)]; rounds += r
        same &= torch.equal(out, greedy_plain(target, p, new))
    per_pos = [a / t if t else float("nan") for a, t in zip(acc, tst)]       # nan: that position was never reached
    tpp = len(prompts) * new / rounds; c = count(draft) / count(target)
    print(f"draft = first {n_layers:2d} layers: identical to plain greedy: {same}; tokens per target pass {tpp:.2f}; "
          f"acceptance at positions 1..{gamma} (given the earlier ones passed): {[round(x, 2) for x in per_pos]}")
    print(f"    cost coefficient c = {c:.2f} (parameters read per token against the target); formula speedup with this c and the measured tokens per pass: {tpp / (gamma * c + 1):.2f}")
```

```
draft = first  4 layers: identical to plain greedy: True; tokens per target pass 1.07; acceptance at positions 1..4 (given the earlier ones passed): [0.08, 0.0, nan, nan]
    cost coefficient c = 0.54 (parameters read per token against the target); formula speedup with this c and the measured tokens per pass: 0.34
draft = first  8 layers: identical to plain greedy: True; tokens per target pass 1.97; acceptance at positions 1..4 (given the earlier ones passed): [0.48, 0.6, 0.7, 0.54]
    cost coefficient c = 0.77 (parameters read per token against the target); formula speedup with this c and the measured tokens per pass: 0.48
```

The result is what the formula predicts for a poor draft. The 4-layer draft is accepted 8 percent of the time at the first position and never at the second: 1.07 tokens per target pass, barely more than the 1 of plain decoding. The 8-layer draft does better: acceptance 0.48, 0.60, 0.70 and 0.54 at the four positions, and 1.97 tokens per target pass. The per-position acceptances give $1 + 0.48 + 0.48 \cdot 0.6 + 0.48 \cdot 0.6 \cdot 0.7 + 0.48 \cdot 0.6 \cdot 0.7 \cdot 0.54 = 2.08$ tokens per round, close to the measured 1.97; part of the gap is that the last round of each prompt is cut at 32 tokens (my reading). Both outputs are identical to plain greedy decoding, as the proof says.

But the draft is not cheap. It reads 54 percent (4 layers) and 77 percent (8 layers) of the parameters that the target reads per token, because the output head, shared with the target, is about a third of GPT-2 small's parameters. With $c = 0.77$ one round costs $4 \times 0.77 + 1 = 4.1$ target steps and yields 1.97 tokens, so the formula gives a speedup of 0.48: a slowdown. The mean acceptance, about 0.58, is below $c$, so the condition $\alpha > c$ of section 4 is not met. This block takes about five minutes on a CPU, because it recomputes the whole sequence at every step.

Hugging Face's `generate` does the same with its own code. The block counts the target's forward passes for 48 new tokens with the 8-layer draft as `assistant_model`, with prompt lookup, and with neither. Timings are **one machine's run**; the machine may have been busy, and a CPU run of a 124M model says little about a GPU.

```python
calls = {"n": 0}
target.transformer.register_forward_hook(lambda m, i, o: calls.__setitem__("n", calls["n"] + 1))   # count target forward passes
def run(**kw):
    calls["n"] = 0; t0 = time.perf_counter()
    out = target.generate(prompts[0][None], max_new_tokens=48, do_sample=False, pad_token_id=50256, **kw)
    return out, calls["n"], time.perf_counter() - t0

import time
plain, n0, t0 = run()
print(f"plain greedy:            {n0:3d} target passes for 48 tokens, {t0:5.1f} s")
for name, kw in (("assistant, 8-layer draft", dict(assistant_model=truncated(target, 8))), ("prompt lookup, 5 tokens", dict(prompt_lookup_num_tokens=5))):
    out, n, t = run(**kw)
    print(f"{name:24s} {n:3d} target passes, {t:5.1f} s, identical output: {torch.equal(out, plain)}")
```

```
plain greedy:             48 target passes for 48 tokens,   2.5 s
assistant, 8-layer draft  12 target passes,   3.9 s, identical output: True
prompt lookup, 5 tokens    8 target passes,   2.9 s, identical output: True
```

Pass counts are exact; seconds are not. Across four runs of this block, plain greedy took 2.7, 3.9, 2.5 and 3.7 s, the 8-layer assistant 6.1, 4.6, 3.9 and 4.4 s, and prompt lookup 0.6, 1.4, 2.9 and 1.0 s, on a machine that was sometimes busy. Read the pass counts. The 8-layer assistant cuts the target passes from 48 to 12 and the output is identical, yet it is no faster in wall time, because its draft steps cost about as much as the target's. Prompt lookup drafts for free, and on this text, which repeats itself, it needs 8 passes. A draft that satisfies $\alpha > c$ is both well matched and much cheaper than the target, which GPT-2 small, with an output head that is a third of its cost, cannot give.

## 8. Batch size: when it stops paying

The verify pass does $\gamma + 1$ tokens of arithmetic per request instead of one, and some of that is wasted when proposals are rejected. This is acceptable only while the GPU has arithmetic to spare. The paper states it: the technique assumes enough compute resources for the increased concurrency, and its experiments used batch size 1 on a single TPU-v4 with T5 models [SpeculativeDecoding]. Medusa's authors also focus on batch size 1 [Medusa]. EAGLE's authors measured small batches: for Vicuna 7B the speedup is 2.90, 2.87, 2.65 and 2.76 times at batch sizes 1 to 4, and 3.01, 2.81, 2.50 and 2.40 for LLaMA2-Chat 70B, falling as the batch grows because the available compute shrinks; at the largest batch their memory allowed (7 against 8 for ordinary decoding, on a 24 GB GPU) the throughput gain was 1.97 times [EAGLE]. The vLLM documentation draws the same line: speculative decoding reduces inter-token latency under medium-to-low request rates on memory-bound workloads, and simple methods such as n-gram lookup give modest speedups without adding work during peak traffic [vLLM].

**My cost model.** The model below is mine, not a measurement. It uses Lecture 1's numbers for both models: each pass takes the larger of the weight-read time (8 ms for the target, 0.5 ms for the draft) and the arithmetic time (0.0533 ms per token for the target, a sixteenth of that for the draft). All requests share each pass, every request has the same acceptance rate of 0.8 whatever the batch, $\gamma$ stays at 4, and cache reads are left out. Draft steps take $\gamma \cdot \max(0.5\ \text{ms}, B \cdot 0.0033\ \text{ms})$ and the verify pass takes $\max(8\ \text{ms}, B(\gamma + 1) \cdot 0.0533\ \text{ms})$.

```python
MS_TOK = 16 / 300                                                   # ms of arithmetic per token for the 8B target
alpha, gamma = 0.8, 4
tokens_per_round_ = (1 - alpha ** (gamma + 1)) / (1 - alpha)        # expected tokens per request per round

def plain(B):                                                       # tokens per second, no speculation
    return B / max(8.0, B * MS_TOK) * 1e3

def spec(B):                                                        # tokens per second with speculation
    draft = gamma * max(0.5, B * MS_TOK / 16)                       # draft: 0.5 ms read, a sixteenth of the arithmetic
    verify = max(8.0, B * (gamma + 1) * MS_TOK)                     # target scores gamma + 1 tokens per request
    return B * tokens_per_round_ / (draft + verify) * 1e3

for B in (1, 32, 64, 100, 150):
    print(B, round(plain(B)), round(spec(B)), round(spec(B) / plain(B), 2))
print("first batch size where speculation loses:", next(B for B in range(1, 400) if spec(B) < plain(B)))
```

```
1 125 336 2.69
32 4000 10212 2.55
64 8000 11284 1.41
100 12500 11727 0.94
150 18750 12006 0.64
first batch size where speculation loses: 94
```

![[diagram: 06-speedup-vs-batch | In the author's cost model (acceptance 0.8, four proposals, no cache reads), speculation helps most at small batches. From batch 94 it is slower than plain decoding, and from batch 150 it delivers 0.64 of the plain throughput.]]

The columns are total tokens per second without and with speculation, and the ratio. Up to batch 30 the ratio is flat at 2.69: the verify pass has not yet reached the break-even. At batch 100 the verify pass carries $100 \times 5 = 500$ tokens, well past the break-even of 150, and the arithmetic spent on rejected tokens is no longer free. In this model, without cache traffic, the crossover is at batch 94, and with an acceptance rate of 0.6 the ratio is already 0.97 at batch 64. The plain throughput flattens at 18,750 tokens per second once compute-bound, while the speculative throughput flattens at 12,006, because each accepted token carries the arithmetic of 1.5 verified tokens on average.

**What the model leaves out, and the sources add.** Real decode passes read the KV cache (Lecture 2), and the cache traffic grows with the batch and the context. The Scaling Book says that speculative decoding shares the cache load across several tokens, so it can also be a throughput win for long context [ScalingBook]. MagicDec's authors analyze this: for short contexts the verification cost grows with the batch and speedup falls, as in my model, but beyond a critical sequence length (about 4,000 tokens for LLaMA-3.1-8B in their analysis) the target is dominated by cache loading, the verify pass costs about the same as a plain step, and the speedup can grow with batch size if the draft's own cache grows more slowly, for example a draft with a sparse cache. They report up to 2.51 times speedup for LLaMA-3.1-8B at batch sizes 32 to 256 on 8 H100 GPUs [MagicDec].

I added cache traffic to the model above to see the same direction. Each cached token costs the target 128 KiB to read (Lecture 2). The draft has 12 KiB per token, which is my assumption for a 24-layer draft with 2 key-value heads of 64 dimensions. The verify pass reads the cache once for all $\gamma + 1$ tokens. This is my model with my assumptions; it is not MagicDec's analysis.

```python
# The same model with the cache traffic of lecture 02 added (author's model, not a measurement).
# Each request has L cached tokens. Reading them costs bytes: the target caches 128 KiB per token, the draft is the 0.5B model.
BW = 2e12                                            # bytes per second
KV_T = 131072                                        # target cache bytes per token (lecture 02)
def plain_L(B, L):
    return B / max((16e9 + B * L * KV_T) / BW * 1e3, B * MS_TOK) * 1e3
def spec_L(B, L, draft_kv=0.0, draft_cap=None, g=gamma, a=alpha):
    """draft_kv: draft cache bytes per token; draft_cap: tokens of cache the draft reads (None = the whole context)."""
    Ld = L if draft_cap is None else min(L, draft_cap)
    draft = g * max((1e9 + B * Ld * draft_kv) / BW * 1e3, B * MS_TOK / 16)
    verify = max((16e9 + B * L * KV_T) / BW * 1e3, B * (g + 1) * MS_TOK)         # verify reads the cache once for all g+1 tokens
    return B * (1 - a ** (g + 1)) / (1 - a) / (draft + verify) * 1e3

DKV = 12288                                          # draft cache bytes per token: 12 KiB, assumed (24 layers, 2 KV heads of 64)
print("ratio of speculative to plain throughput (acceptance 0.8, four proposals)")
print(f"{'batch':>5} | {'L=0':>5} | {'L=4k full':>9} {'L=4k cap 512':>12} | {'L=32k full':>10} {'L=32k cap 512':>13}")
for B in (1, 16, 32, 64, 128, 256):
    r = lambda L, cap=None: spec_L(B, L, DKV, cap) / plain_L(B, L)
    print(f"{B:>5} | {r(0):5.2f} | {r(4096):9.2f} {r(4096, 512):12.2f} | {r(32768):10.2f} {r(32768, 512):13.2f}")
print("first batch size where speculation loses, by context length L (the draft reads the whole context):")
for L in (0, 128, 256, 512, 1024, 4096):
    print(f"  L = {L:5d}: batch", next((B for B in range(1, 3000) if spec_L(B, L, DKV) < plain_L(B, L)), "never (within 3,000)"))
```

```
ratio of speculative to plain throughput (acceptance 0.8, four proposals)
batch |   L=0 | L=4k full L=4k cap 512 | L=32k full L=32k cap 512
    1 |  2.69 |      2.68         2.70 |       2.63          2.81
   16 |  2.69 |      2.60         2.85 |       2.49          3.20
   32 |  2.55 |      2.56         2.94 |       2.47          3.26
   64 |  1.41 |      2.52         3.02 |       2.46          3.30
  128 |  0.74 |      2.49         3.10 |       2.45          3.32
  256 |  0.64 |      2.47         3.15 |       2.45          3.33
first batch size where speculation loses, by context length L (the draft reads the whole context):
  L =     0: batch 94
  L =   128: batch 104
  L =   256: batch 115
  L =   512: batch 150
  L =  1024: batch 376
  L =  4096: batch never (within 3,000)
```

![[diagram: 06-long-context | In the author's cost model with cache reads, the batch size at which speculation stops paying moves from 94 to 376 as the context grows from 0 to 1,024 tokens, and with a 4,096-token context and a draft that reads only 512 cached tokens, speculation keeps paying at every batch size.]]

The direction agrees with MagicDec and the Scaling Book: with cache traffic the plain pass stays memory-bound for much larger batches, the verify pass costs about the same as a plain step, and the crossover moves out, from batch 94 with no cache to 376 at a context of 1,024 tokens. A draft that reads the whole cache pays that traffic $\gamma$ times per round, which is why a capped draft cache does better at long context in the model. The numbers are mine and depend on my assumptions; in particular the real crossover is workload-specific. The model locates the effect without fixing the number, and the vLLM table, which lists a draft model as "medium gain" at high request rates and EAGLE and MTP as "medium to high" [vLLM], is consistent with it. The model does not prove why that table says so; I have not tested the explanation.

## 9. Inside an engine

**Memory.** A draft costs weights and its own KV cache, and both come out of the pool sized in Lecture 2. vLLM's custom-speculator documentation says that a draft-model speculator is one for which the model runner loads the draft and allocates draft KV cache [vLLM]. With the draft of this lecture:

```python
GB, KiB = 1e9, 1024
usable, headroom = 0.9 * 80 * GB, 6 * GB                   # 80 GB GPU, 90 percent usable, 6 GB headroom (lecture 02)
target_w, target_kv = 16 * GB, 128 * KiB                    # 8B target: 16 GB of weights, 128 KiB of cache per token
draft_w, draft_kv = 1 * GB, 12 * KiB                        # 0.5B draft: 1 GB; 12 KiB per token is my assumption (24 layers, 2 KV heads of 64)
pool_plain = usable - headroom - target_w
pool_spec = usable - headroom - target_w - draft_w
per_tok = target_kv + draft_kv                              # every cached token now costs target + draft cache
print(f"cache pool: {pool_plain / GB:.1f} GB without a draft, {pool_spec / GB:.1f} GB with it")
print(f"cached tokens: {pool_plain / target_kv:,.0f} without, {pool_spec / per_tok:,.0f} with ({pool_spec / per_tok / (pool_plain / target_kv):.1%} of the original)")
print(f"conversations of 8,192 tokens: {pool_plain / target_kv / 8192:.1f} without, {pool_spec / per_tok / 8192:.1f} with")
```

```
cache pool: 50.0 GB without a draft, 49.0 GB with it
cached tokens: 381,470 without, 341,797 with (89.6% of the original)
conversations of 8,192 tokens: 46.6 without, 41.7 with
```

Recompute the concurrency number whenever a draft is added: here about 10 percent of the cache capacity goes to the draft's weights and cache. EAGLE's authors report the same kind of effect on their GPU: the maximum batch is 7 with EAGLE against 8 without [EAGLE].

**Rollback.** The proposals' keys and values are written into the cache provisionally. After acceptance, the cache of a request must be cut back to the accepted length. This is my reading of the algorithm, and the sources I opened do not describe the bookkeeping. It ties speculation to the paged cache of Lecture 2, where discarding the tail of a sequence means freeing or reusing blocks.

**The token budget.** A request can add up to $\gamma + 1$ tokens to one pass, so the scheduler of Lecture 3 must count them against its budget (my reading; the sources I opened do not describe it either). A larger $\gamma$ moves the pass toward the compute-bound side.

**Configuration.** In vLLM a method and the number of speculative tokens go in one JSON object, passed as `--speculative-config` on the command line or as `speculative_config` in Python. The documentation gives these examples, which I did not run (they need a GPU):

```python
# vllm serve <target-model> --speculative-config '{"method": "draft_model", "model": "<draft-model>", "num_speculative_tokens": 5}'
# vllm serve <target-model> --speculative-config '{"method": "ngram", "num_speculative_tokens": 4, "prompt_lookup_min": 2, "prompt_lookup_max": 5}'
```

To watch it, vLLM exposes a counter of accepted tokens per draft position, `vllm:spec_decode_num_accepted_tokens_per_pos` [vLLM]. The curve it gives, how acceptance falls with position, is the empirical version of the geometric model. If acceptance at position 3 is near zero, then $\gamma = 7$ is wasted work.

## 10. Greedy decoding, numerics, and lossy variants

With greedy decoding the target's distribution is a point mass, and the rule reduces to: accept a proposal if it equals the target's most likely token, which is what the loop of section 7 does. The paper's experiments show the acceptance rate and speedup are higher at temperature 0 than at temperature 1: for English-to-German with T5-small as the draft, $\alpha = 0.75$ and 3.4 times speedup at $T = 0$, against $\alpha = 0.62$ and 2.6 times at $T = 1$ [SpeculativeDecoding].

"Identical" has a footnote. The abstract of the first paper says outputs are identical, and the second says the distribution is preserved "within hardware numerics" [SpeculativeDecoding][SpecSampling]. The proof is in exact arithmetic over probabilities. A real system computes the target's probabilities with a verify pass shaped differently from a single-token pass, and floating-point results can differ in the last bits between shapes (the $10^{-4}$ of section 6). That can flip an accept decision when the ratio is near 1, or a greedy argmax when two tokens are nearly tied. The second paper says this directly: because the two computation graphs give different numerics, even greedy outputs need not be identical, and it checks only that benchmark scores match [SpecSampling]. The vLLM documentation warns that floating-point precision and batch size can change output probabilities with and without speculation [vLLM]. Neither source measures how often visible text changes; treat that rate as unmeasured. Lecture 4 treats floating-point order in detail.

Some variants are lossy on purpose. Medusa's typical acceptance accepts a candidate when its probability under the original model exceeds a threshold that depends on the entropy of the distribution, and its authors report it achieves better speedup at similar quality [Medusa]; it is not the exact rule. vLLM states that its FLy verification relaxes verification on purpose and is not distribution preserving, and describes Adaptive Verification as sizing verification per request from the drafter's confidence [vLLM]. The first paper's appendix describes a lenience parameter: for T5-small as the draft it reports improvement factors of 2.5, 3.1, 3.6 and 5 for lenience values 1, 0.5, 0.3 and 0.1, where a token can be sampled with at most 1, 2, 3 or 10 times its true probability [SpeculativeDecoding]. For these, the guarantee of this lecture does not apply, and the quality gate of Lecture 5 does.

## Worked example

**Part A: the accept rule on four tokens.** The target gives tokens A, B, C, D the probabilities $p = 0.5, 0.3, 0.15, 0.05$. The draft gives $q = 0.3, 0.4, 0.2, 0.1$.

1. **Acceptance rate.** $\sum \min(p, q) = 0.3 + 0.3 + 0.15 + 0.05 = 0.8$. So $\alpha = 0.8$.
2. **Residual.** $\max(0, p - q) = 0.2, 0, 0, 0$. Normalized, $p' = (1, 0, 0, 0)$: any rejection is replaced by A.
3. **Check token A.** The draft proposes A with probability 0.3 and it is always accepted ($p/q > 1$): 0.3. Rejection happens with total probability $1 - 0.8 = 0.2$ and yields A: another 0.2. Total: $0.5 = p(A)$.
4. **Check token B.** The draft proposes B with probability 0.4 and it is accepted with probability $0.3/0.4 = 0.75$: 0.3. The residual never gives B. Total: $0.3 = p(B)$.
5. **Tokens C and D** work the same way: $0.2 \times 0.75 = 0.15$ and $0.1 \times 0.5 = 0.05$. The output has distribution $p$ exactly.

**Part B: tokens and time.** Take $\alpha = 0.8$, $\gamma = 5$, $c = 0.05$. Tokens per round: $(1 - 0.8^6)/0.2 = 3.69$. Cost per round: $5 \times 0.05 + 1 = 1.25$ target steps. Speedup: $3.69/1.25 = 2.95$. With a free draft it would be 3.69, which matches the paper's Table 1.

**Part C: an 8B target with a 0.5B draft.** The target step is 8 ms (Lecture 1). The draft reads 1 GB, so a draft step is 0.5 ms and $c = 0.0625$. With $\alpha = 0.8$ and $\gamma = 4$, one round takes $4 \times 0.5 + 8 = 10$ ms and yields 3.36 tokens, which is 2.98 ms per token, 2.7 times faster than 8 ms. For one user. Section 8 shows what happens when users share the pass.

## Limits and open questions

**What is established.** The exactness of speculative sampling is proven, in two papers written independently within a few months of each other [SpeculativeDecoding][SpecSampling]. The first reports a 2 to 3 times speedup on T5-XXL with identical outputs, and the second 2 to 2.5 times on a 70-billion-parameter Chinchilla in a distributed setup. The speedup formula is a theorem under an assumption, and it matches the paper's own measurements to within about a third. My GPT-2 runs confirm exactness for greedy decoding and the tree mask to float rounding.

**What the measurements cover.** The first paper's wall-time results are batch size 1 on one TPU-v4 with T5 models; Medusa's are batch size 1; EAGLE's cover batch sizes up to 4 and a maximum-batch throughput of 1.97 times; MagicDec covers long contexts at large batches. Each paper reports results from its own implementation on specific models [SpeculativeDecoding][SpecSampling][Medusa][EAGLE][MagicDec]. A serving engine adds its own scheduling, cache management and kernels. The batch-size dependence in this lecture comes from my cost models, the papers' measurements above, and the vLLM documentation's qualitative advice. My cost model without cache reads says plain draft models stop paying at batch 94; the vLLM table is more generous for high request rates. The model with cache traffic points the same way as the table, and I have not tested that this is the reason.

**Contested and unknown.** Which drafting method wins is not settled by any head-to-head I opened except authors' comparisons of their own method with others; EAGLE's paper compares itself with Medusa and others at batch size 1 on its models, and I did not reproduce it. How close a practical predictor of acceptance gets to the paper's oracle for choosing $\gamma$ per step is unverified. How often speculation changes visible text through numerics is unmeasured. The independence assumption of the geometric model is only an approximation; the vLLM per-position counter exists because $\alpha$ is a summary of a distribution. And my own results: the GPT-2 draft is a weak construction (a truncated target), the numbers are for greedy decoding on 256 tokens of text, and the cache-aware model's 12 KiB draft cache is an assumption.

## In practice

**An operating rule.** Treat speculation as a low-load latency tool until measured otherwise. Check goodput (Lecture 7) at peak load with it on and off before leaving it on: at high batch the extra verify work can lower throughput, and at long context it can raise it.

**A configuration to start from** (not run here): `{"method": "ngram", "num_speculative_tokens": 4, "prompt_lookup_min": 2, "prompt_lookup_max": 5}` for traffic that repeats its input, such as summaries and edits; an EAGLE or MTP head if the model has one; a separate draft only if it shares the tokenizer and you can afford its memory [vLLM].

**Evaluate on your traffic.** Record real prompts. Measure acceptance per draft position on them. Feed those rates into the speedup formula to see the best $\gamma$. Then run the engine at your real batch sizes and compare tail latency, not only the mean. The formula predicts, and the engine decides. A speedup quoted for one workload may not carry over: the paper's acceptance rates were 0.75 on translation and 0.65 on summarization with the same draft [SpeculativeDecoding].

**In a design review, look for:** a speedup number with no batch size or context length; the draft's memory missing from the cache budget (recompute the concurrency); a draft with a different tokenizer; a lossy verification rule with no quality gate; and a latency claim that quotes mean inter-token gap when a round streams several tokens at once (the gaps become bimodal, so read the histogram, not its mean: my derivation, not found measured).

**Metrics to watch.** Accepted tokens per draft position; tokens per target pass; p50 and p99 inter-token latency and time to first token with and without speculation; cache usage after the draft's memory is taken.

**Common mistakes.** Quoting 2 to 3 times without the batch size; reading "never more target passes" as "never slower"; picking $\gamma$ from a paper instead of measured acceptance; forgetting the draft's KV cache; assuming lossy and exact methods have the same guarantee.

## Explain it back

<details><summary>Prompt: Explain to a colleague why checking five proposed tokens costs about the same as generating one, and when that stops being true.</summary>

A good explanation covers:

- A decode pass is limited by reading the weights, and that read happens once however many tokens ride along; the arithmetic for five tokens is far below the memory time until about 150 tokens per pass on the course GPU.
- Attention is causal, so one pass yields the distribution at every proposed position.
- At large batch the verify pass carries $B(\gamma + 1)$ tokens and becomes compute-bound; rejected tokens then cost real time. In my model that happens at batch 94 without cache traffic.
- Long contexts keep the pass memory-bound for longer, which moves the limit out.
</details>

<details><summary>Prompt: Explain, with the four-token example, why the accept-or-resample rule leaves the target's distribution unchanged.</summary>

A good explanation covers:

- Accept a proposal with probability $\min(1, p/q)$; the accepted mass at each token is $\min(p, q)$, summing to $\alpha = 0.8$.
- A rejected token is replaced from the normalized $\max(0, p - q)$, whose normalizer is $1 - \alpha$.
- Token A: $0.3 + 0.2 = 0.5 = p(A)$; token B: $0.4 \times 0.75 = 0.3$.
- A worse draft only lowers $\alpha$; the chi-square test (123 against 51,837) agrees.
</details>

<details><summary>Prompt: Explain how a tree of candidates is checked in one pass, and why EAGLE and Medusa use one.</summary>

A good explanation covers:

- Several candidates per level raise the chance that one matches the target.
- Each node attends to the prompt, itself and its ancestors, with position equal to its depth; the mask makes one pass equal to one ordinary pass per path (difference $10^{-4}$).
- It costs arithmetic: the verify pass carries every node, so at large batch a tree can be worse than a chain.
- Medusa uses extra heads, EAGLE drafts from features, MTP uses a trained module.
</details>

<details><summary>Prompt: Explain how you would decide whether to turn speculation on for a service.</summary>

A good explanation covers:

- Measure acceptance per position on real prompts, pick $\gamma$ from the formula, and check memory for the draft.
- Test at the real batch and context, comparing goodput and tail latency on and off.
- Know which verification rules are lossy and gate them with a quality evaluation.
- Re-measure after engine or model changes.
</details>

## Interview questions

<details><summary>Question: Explain speculative decoding and why the output is unchanged.</summary>

**Model answer.** A small draft model proposes $\gamma$ tokens. The large target scores the prefix plus all proposals in one pass, which costs about one decode step because decode is memory-bound and attention is causal. Going through the proposals, accept token $x$ with probability $\min(1, p(x)/q(x))$; at the first rejection, resample from the normalized $\max(0, p - q)$ and stop; if all pass, sample a bonus token. The probability of producing $x$ is $\min(p, q) + (1 - \alpha)\,(p - \min(p, q))/(1 - \alpha) = p(x)$, so each token has the target's distribution, whatever the draft. A bad draft only lowers acceptance.

**Common weak answer.** "The large model checks the small model's work, so it is probably the same." The guarantee is exact and comes from the resampling rule, not from checking.

**Follow-up.** What does a round yield at minimum? One token (the replacement or bonus), so the number of target passes never exceeds ordinary decoding. Wall time can still be worse.
</details>

<details><summary>Question: Compute the expected tokens per round and the speedup for $\alpha = 0.8$, $\gamma = 5$, $c = 0.05$. What is the best $\gamma$ for $c = 0.0625$?</summary>

**Model answer.** Tokens per round are $1 + \alpha + \dots + \alpha^\gamma = (1 - 0.8^6)/0.2 = 3.69$. A round costs $\gamma c + 1 = 1.25$ target steps, so the speedup is $3.69/1.25 = 2.95$. For $c = 0.0625$ and $\alpha = 0.8$ the best $\gamma$ is 7 (2.89 against 2.89 at 8 and 2.81 at 5), flat from 4 to 8. The formula assumes independent acceptances and a free verify pass; in the paper's T5 measurements it was right to within about a third.

**Common weak answer.** "More proposals is always better." The gain saturates, and each proposal costs a draft step and, at high batch, verify arithmetic.

**Follow-up.** When does a weak draft still pay? With $c = 0.0625$ and $\alpha = 0.3$, $\gamma = 2$ gives 1.24 times.
</details>

<details><summary>Question: When does speculation not help, or hurt? Can it be a throughput win at large batch?</summary>

**Model answer.** It trades arithmetic for bandwidth, so it helps only while the pass has spare arithmetic. In my cost model without cache reads, the verify pass of $B(\gamma + 1)$ tokens becomes compute-bound and throughput falls below plain decoding at batch 94; EAGLE's own batch-1-to-4 speedups fall from 2.90 to 2.76 and the vLLM documentation recommends it at medium to low request rates. At long context the cache traffic keeps the plain pass memory-bound, the verify pass costs about the same as a plain step, and speculation can win at large batch, especially with a draft whose cache is small; the Scaling Book and MagicDec say this, and my model with cache reads shows the crossover moving from 94 to 376 at 1,024 cached tokens.

**Common weak answer.** "It never makes things slower, because the output is the same." The output is the same; the time is not guaranteed.

**Follow-up.** What does it do to memory? Draft weights and draft KV cache come out of the cache pool: about 10 percent of the cache capacity in the 8B example.
</details>

<details><summary>Question: What must be true of a draft model, and how would you get a good one?</summary>

**Model answer.** It must share the target's tokenizer and vocabulary, because the accept rule compares $p(x)$ and $q(x)$ per token. It must be cheap, with $c$ well below $\alpha$. And its distribution should overlap the target's: acceptance is the overlap. Use a small sibling of the target, or distill one from it with on-policy data (DistillSpec reports 10 to 45 percent more speedup). If no suitable model exists, use heads on the target (Medusa, EAGLE, MTP) or a lookup such as prompt lookup, which costs almost nothing.

**Common weak answer.** "Any small model works." It works correctly, since the output stays exact, but with a poor match acceptance is low and speedup disappears.

**Follow-up.** Why do built-in heads match better? They are trained on the target's own hidden states, so their distribution is aligned by construction (Medusa), or they take its features directly (EAGLE).
</details>

<details><summary>Question: How do EAGLE, Medusa and multi-token prediction differ from a separate draft model, and what is tree verification?</summary>

**Model answer.** Medusa adds several decoding heads on the target's last hidden state, each predicting a token further ahead. EAGLE drafts from the target's own features, given the token sequence advanced by one step, with a small decoder layer sharing the target's embedding and output head. Multi-token prediction trains the model with extra modules for further tokens (DeepSeek-V3 reports 85 to 90 percent acceptance of the second token). None needs a separately served model. They draft a tree of candidates, and the target verifies the whole tree in one pass with an attention mask in which each node sees the prompt, itself and its ancestors, with position equal to depth. My GPT-2 check gave logits equal to six ordinary passes to $10^{-4}$.

**Common weak answer.** "They are just smaller draft models." They share the target's computation, which is why they are cheaper and better aligned.

**Follow-up.** What does the tree cost? Arithmetic for every node in the verify pass; EAGLE's authors note not using the tree can be better at their largest batch.
</details>

<details><summary>Question: How would you evaluate speculative decoding on your own traffic, and why are outputs not bit-identical even with greedy decoding?</summary>

**Model answer.** Record real prompts, measure acceptance per draft position (vLLM exposes a per-position counter), put the rates into the speedup formula to choose $\gamma$, then run the engine at your real batch sizes and context lengths and compare goodput and tail latency with it on and off. Not bit-identical because the verify pass has a different shape from a single-token pass, so floating-point results can differ in the last bits; that can flip an accept decision near a ratio of 1 or a greedy argmax between nearly tied tokens. Both Chen et al. and the vLLM documentation say this.

**Common weak answer.** "The paper says 2 to 3 times, so expect that." That was batch 1 on T5 models, and acceptance varied from 0.65 to 0.75 between two tasks with the same draft.

**Follow-up.** Which verification policies are lossy? Typical acceptance in Medusa, the lenience parameter, and vLLM's FLy; use a quality gate.
</details>

## Check yourself

<details><summary>With acceptance rate 0.7, three proposals per round and a free draft, how many tokens does a round produce on average?</summary>$(1 - 0.7^4) / (1 - 0.7) = (1 - 0.2401) / 0.3 = 2.53$ tokens. This matches the paper's Table 1 speed of 2.53 for these values.</details>

<details><summary>The target has $p = (0.6, 0.4)$ and the draft has $q = (0.9, 0.1)$. What is the acceptance rate, and what does a rejected token become?</summary>$\alpha = \min(0.6, 0.9) + \min(0.4, 0.1) = 0.6 + 0.1 = 0.7$. The residual is $\max(0, p - q) = (0, 0.3)$, which normalizes to $(0, 1)$. Any rejection is replaced by the second token.</details>

<details><summary>Why does the quality of the draft model not change the distribution of the output?</summary>The accept-or-resample rule corrects for the draft's probabilities exactly: the accepted mass plus the resampled mass always add up to $p$. A worse draft only makes rejection more frequent, which lowers speed.</details>

<details><summary>In a tree of six candidates in two levels (two first tokens, two children each), which positions may candidate 5 attend to?</summary>The whole prompt, itself, and its parent (candidate 2), and nothing else. Its position index is one step below the prompt's last token plus its depth.</details>

<details><summary>Why can speculation make a busy server slower, and what can reverse that at long context?</summary>With many requests in the batch, each verify pass carries many tokens per request and becomes compute-bound, so the arithmetic on rejected tokens is real cost: in the author's cost model without cache reads, throughput falls below the plain rate at batch 94. At long context the cache reads keep the plain pass memory-bound, so the verify pass costs about the same as a plain step and speculation keeps paying, as in that model with cache reads.</details>

## References
