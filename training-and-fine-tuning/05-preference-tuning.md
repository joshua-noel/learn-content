---
format: 2
course: training-and-fine-tuning
order: 5
slug: preference-tuning
title: Preference tuning
promise: Derive the policy gradient, the PPO clip and the DPO loss from one KL-regularized objective, run each on a small example, and read a DPO training log well enough to tell a healthy run from a broken one.
visibility: public
video: false
minutes: 62
objectives:
  - Derive the policy gradient, show why subtracting a baseline does not bias it, and explain what the PPO ratio and clip do
  - Derive the closed-form solution of the KL-regularized objective and the DPO loss from it
  - Compute a reward-model ranking loss and a DPO loss, margin and gradient weight by hand
  - Read the metrics of a DPO run and say what a falling chosen log-probability means and what to do about it
  - Choose between offline and online preference learning, say which problem IPO, KTO, ORPO and SimPO each address, and explain how reward over-optimization and length bias show up and how to check for them
prerequisites: [supervised-fine-tuning]
sources:
  - { id: InstructGPT, title: "Training language models to follow instructions with human feedback (arXiv v1)", url: "https://arxiv.org/abs/2203.02155", used_for: "sections 3.4 to 3.5 (rankings, reward model loss, PPO objective with KL penalty), appendix C (training details), results" }
  - { id: DPO, title: "Direct Preference Optimization: Your Language Model is Secretly a Reward Model (arXiv v3, 29 Jul 2024)", url: "https://arxiv.org/abs/2305.18290", used_for: "sections 3 to 5 (Bradley-Terry, objective, loss, gradient), section 6 (results, Preferred-FT baseline), section 7 (limitations)" }
  - { id: DeepSeekR1, title: "DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning (arXiv v2, 4 Jan 2026)", url: "https://arxiv.org/abs/2501.12948", used_for: "section 3 (reward models for helpfulness and safety, when they are used), appendix B.5 (reward hacking)" }
  - { id: Llama3, title: "The Llama 3 Herd of Models (arXiv v3)", url: "https://arxiv.org/abs/2407.21783", used_for: "sections 4.1.2, 4.1.4 and 4.2.1 (reward model and DPO training, choices against PPO, preference levels and filtering)" }
  - { id: Overopt, title: "Scaling Laws for Reward Model Overoptimization (arXiv v1)", url: "https://arxiv.org/abs/2210.10760", used_for: "abstract and introduction: proxy versus gold reward; the KL-penalty result" }
  - { id: PPO, title: "Proximal Policy Optimization Algorithms (Schulman et al., arXiv 1707.06347)", url: "https://arxiv.org/abs/1707.06347", used_for: "the surrogate objective, the clipped objective (equation 7), the algorithm, the clipping ablation" }
  - { id: GAE, title: "High-Dimensional Continuous Control Using Generalized Advantage Estimation (Schulman et al., arXiv 1506.02438v6)", url: "https://arxiv.org/abs/1506.02438", used_for: "the family of policy-gradient estimators (equation 1), the variance of the estimator, the bias-variance role of lambda" }
  - { id: NPlus, title: "The N+ Implementation Details of RLHF with PPO: A Case Study on TL;DR Summarization (Huang et al., arXiv 2403.17031)", url: "https://arxiv.org/abs/2403.17031", used_for: "details 7, 12, 22, 23, 25 and the RLHF pipeline description (reward at the EOS token, per-token KL in the reward, value network from the reward model, advantage whitening, dropout off)" }
  - { id: XuDPOPPO, title: "Is DPO Superior to PPO for LLM Alignment? A Comprehensive Study (Xu et al., arXiv 2404.10719v3)", url: "https://arxiv.org/abs/2404.10719", used_for: "abstract, introduction, section on distribution shift and iterative DPO" }
  - { id: Tajwar, title: "Preference Fine-Tuning of LLMs Should Leverage Suboptimal, On-Policy Data (Tajwar et al., arXiv 2404.14367v3)", url: "https://arxiv.org/abs/2404.14367", used_for: "abstract and figure 1: when on-policy sampling and a negative gradient help" }
  - { id: Razin, title: "Unintentional Unalignment: Likelihood Displacement in Direct Preference Optimization (Razin et al., arXiv 2410.08847, ICLR 2025)", url: "https://arxiv.org/abs/2410.08847", used_for: "abstract and introduction: likelihood displacement, the No-over-Never example, the refusal-rate result, the CHES score" }
  - { id: IPO, title: "A General Theoretical Paradigm to Understand Learning from Human Preferences (Azar et al., arXiv 2310.12036)", url: "https://arxiv.org/abs/2310.12036", used_for: "section 4 (overfitting when preferences are deterministic), equation 17 (the IPO loss)" }
  - { id: KTO, title: "KTO: Model Alignment as Prospect Theoretic Optimization (Ethayarajh et al., arXiv 2402.01306)", url: "https://arxiv.org/abs/2402.01306", used_for: "abstract, equation 8 (the loss; binary desirable or undesirable labels)" }
  - { id: ORPO, title: "ORPO: Monolithic Preference Optimization without Reference Model (Hong et al., arXiv 2403.07691)", url: "https://arxiv.org/abs/2403.07691", used_for: "abstract, equations 5 to 7 (SFT loss plus odds-ratio term)" }
  - { id: SimPO, title: "SimPO: Simple Preference Optimization with a Reference-Free Reward (Meng et al., arXiv 2405.14734)", url: "https://arxiv.org/abs/2405.14734", used_for: "section 2 (length-normalized reward, target margin), the loss in section 2.3" }
  - { id: RewardBench, title: "RewardBench: Evaluating Reward Models for Language Modeling (Lambert et al., arXiv 2403.13787)", url: "https://arxiv.org/abs/2403.13787", used_for: "abstract, sections 3 and 4 (how a reward model is scored; the sections of the dataset)" }
  - { id: CAI, title: "Constitutional AI: Harmlessness from AI Feedback (Bai et al., arXiv 2212.08073v1)", url: "https://arxiv.org/abs/2212.08073", used_for: "abstract: supervised critique and revision phase, RL from AI preferences" }
  - { id: RLAIF, title: "RLAIF vs. RLHF: Scaling Reinforcement Learning from Human Feedback with AI Feedback (Lee et al., arXiv 2309.00267)", url: "https://arxiv.org/abs/2309.00267", used_for: "abstract and introduction: win rates against an SFT baseline, position bias and the two-order mitigation" }
  - { id: Singhal, title: "A Long Way to Go: Investigating Length Correlations in RLHF (Singhal et al., arXiv 2310.03716, COLM 2024)", url: "https://arxiv.org/abs/2310.03716", used_for: "abstract: reward gains driven by length; a purely length-based reward" }
  - { id: DAAOveropt, title: "Scaling Laws for Reward Model Overoptimization in Direct Alignment Algorithms (Rafailov et al., arXiv 2406.02900)", url: "https://arxiv.org/abs/2406.02900", used_for: "abstract and section 3: over-optimization in DPO, IPO and SLiC" }
  - { id: TRLDPO, title: "TRL documentation, DPO Trainer (v1.19.0, 25 Nov 2026)", url: "https://huggingface.co/docs/trl/v1.19.0/en/dpo_trainer", used_for: "logged metrics, loss types, defaults (beta 0.1, learning rate 1e-6), the note on how DPO works in practice, PEFT constraints" }
checked: 2026-11-25
---
## In brief

Imagine teaching someone to cook without ever writing a recipe. After each meal you taste two versions and say which is better. Not why. Not by how much. Just "this one."

That sounds like very little information, but it is enough. Ask a few hundred thousand times and a pattern emerges: less salt here, crisper there. And it is much easier for people than writing the perfect dish. Most of us cannot write a great answer to a hard question, but we can usually tell which of two answers is better.

Training a language model from such comparisons has two routes. In the first, you hire a food critic. You train the critic to predict your choices, then let the cook practice all day, with the critic scoring every dish. In the second, you skip the critic. You show the cook your pairs directly and adjust the cook so that the preferred dish becomes more likely and the rejected one less likely.

Both routes come with a leash. Without one, a cook who learns that the critic likes lots of butter will serve a stick of butter. So the cook is tied to their old style and may only drift as far as the leash allows. One dial sets the leash length.

The two routes differ in one more way. The first cook keeps cooking new dishes and hears the critic's verdict on each. The second cook studies a fixed pile of tasting notes written earlier, about dishes this cook may never make. The first is expensive and adapts to what the cook does now. The second is cheap and only knows what was in the pile.

Where the analogy breaks: a critic is easy to fool in ways a person is not. A cook trained against an imperfect critic can find odd dishes that score high but taste bad, and the harder the cook practices, the worse it gets. The second route has no separate critic, but it still has an implicit one inside the cook, and it can be fooled in the same way.

## 1. Why rank instead of write

Demonstrations (lecture 4) teach a model what a good answer looks like. But people find it far easier to rank answers than to write them. **Preference tuning** is training on rankings.

InstructGPT's labelers saw between 4 and 9 answers for each prompt and ranked them. Ranking $K$ answers gives $\binom{K}{2}$ pairwise comparisons, so nine answers give 36 [InstructGPT]. Labelers do not agree perfectly. Training labelers agreed with each other 72.6% of the time, and held-out labelers 77.3% [InstructGPT]. That is the noise level of the target. Any model trained on these rankings is trying to fit a mixture of tastes, and the authors say plainly whose: the stated preferences of a specific group, mostly their labelers and researchers, "rather than any broader notion of 'human values'" [InstructGPT].

Pair construction is a design choice, not a detail. The Llama 3 team asked annotators to grade the strength of each preference in four levels, from "marginally better" to "significantly better", and kept only pairs in the top two levels; pairs with similar answers were discarded [Llama3]. A pair whose two answers differ little carries little signal, and as section 8 shows, it can do damage. Some pairs also had a third, edited answer, ranked edited > chosen > rejected [Llama3].

### Preferences produced by a model

Human ranking is slow and costly, so many pipelines use a model as the judge. In Constitutional AI the only human oversight is a list of written principles: a model critiques and revises its own answers against them, the revised answers are used for supervised fine-tuning, and in a second phase a model judges which of two samples is better and a preference model is trained on those judgments [CAI]. The RLAIF study compared reward models trained on human labels with ones trained on an off-the-shelf model's labels. Human evaluators preferred each over a supervised baseline 71% (AI labels) and 73% (human labels) of the time on summarization, and 63% and 64% on helpful dialogue; the authors report the two were not statistically significantly different, and that the judge showed position bias, so they asked it twice per pair with the order swapped [RLAIF].

DeepSeek-R1's helpfulness data shows the same care: it prompted another model four times per pair with randomized order, kept only pairs whose score gap exceeded 1, and made chosen and rejected answers comparable in length to reduce length bias [DeepSeekR1]. The DPO authors checked their own judge: GPT-4's judgments agreed with humans about as often as humans agree with each other, though one of their prompts made GPT-4 prefer longer, more repetitive summaries than humans did [DPO].

Model judges are cheap and probably adequate for coarse quality, while subtle or safety-related preferences still need human review; that boundary is my judgment, not a finding. The model trained on a judge inherits its blind spots, and how far preference quality survives several generations of model-judged data is not measured here.

## 2. Reward models

A **reward model** takes a prompt and an answer and outputs one number, the reward. It is trained so that preferred answers get higher numbers. With $r_\theta(x, y)$ the reward for prompt $x$ and answer $y$, and $y_w$ and $y_l$ the winning and losing answers in a pair, the loss is

$$\mathcal{L}_{\text{RM}} = -\ln \sigma\big(r_\theta(x, y_w) - r_\theta(x, y_l)\big),$$

where $\sigma$ is the logistic function. This says the probability that $y_w$ beats $y_l$ is a logistic function of the difference in reward: the **Bradley-Terry model** [InstructGPT, DPO]. The worked example computes this loss for a ranking of four answers.

### Architecture and batching

InstructGPT's reward model is the SFT model with its final unembedding layer removed and a scalar output; the final 6B model was in fact initialized from a GPT-3 fine-tuned on public NLP datasets (appendix C.2), and one 6B model served all PPO runs [InstructGPT]. In open reproductions the scalar is read at the end-of-sequence token [NPlus].

InstructGPT put all $\binom{K}{2}$ pairs from one prompt into a single batch element. Shuffling pairs from different prompts into one dataset made the model overfit after one pass, because each answer appears in $K-1$ pairs [InstructGPT].

One quirk of the loss: adding the same constant to every reward leaves it unchanged, because only differences matter, so the absolute scale means nothing by itself. InstructGPT fixed an anchor with a bias so that the labelers' own demonstrations scored 0 on average before RL began [InstructGPT]. A reward of 3.1 tells you nothing until you know the anchor and the spread.

### How you know a reward model is good

Everything downstream trusts the reward model, so it needs its own evaluation before it is used for anything. Three checks, in order.

**Held-out pairwise accuracy.** On pairs the model never trained on, how often does the chosen answer score higher? RewardBench scores reward models this way: each item is a prompt with a verified chosen and rejected completion, a win is a higher score for the chosen one, and the report is the percentage of wins per subset. Its subsets are built so that there is a checkable reason to prefer one answer: chat, harder chat prompts with subtly different answers, safety, and reasoning and code with bugs or incorrect facts [RewardBench]. The level to expect is bounded by label noise. If trained labelers agree with each other 72.6% of the time [InstructGPT], a model that agrees with held-out labels far above that should make you suspect leakage. That ceiling is my reasoning from the agreement figure, not a result from the paper.

**A length baseline.** Compute how often the longer answer is the chosen one in your held-out pairs, and compare it with the reward model's accuracy. If "always pick the longer" is nearly as accurate as the model, the model may have learned length. Singhal and colleagues found that reward gains in RLHF were largely driven by increases in response length, that a purely length-based reward reproduced most downstream improvements over supervised baselines, and that the main source of the bias was the reward models, which were non-robust and easily influenced by length biases in the preference data [Singhal].

**Slice analysis.** Report accuracy per slice (topic, length bucket, safety versus helpfulness) and the correlation between the score gap and the length gap. The toy below is my own synthetic data, not a measurement of any real model: three imagined reward models score pairs in which the chosen answer is also longer on average.

```python
import numpy as np

rng = np.random.default_rng(0)
n = 2000
# Synthetic held-out preference pairs (my own toy, not a measurement): each answer has a hidden "quality"
# and a length. Labelers prefer higher quality, but also lean toward longer answers (a length bias in the data).
q_w, q_l = rng.normal(0.3, 1, n), rng.normal(0.0, 1, n)
len_w, len_l = rng.normal(250, 60, n), rng.normal(210, 60, n)       # chosen answers are longer on average

def rm_score(q, length, w_len):                                      # a reward model that has absorbed some length bias
    return q + w_len * (length - 230) / 60 + rng.normal(0, 0.5, q.shape)

print("model             pairwise accuracy   mean |score gap|  corr(score gap, length gap)")
for name, w_len in (("no length bias", 0.0), ("some length bias", 0.5), ("mostly length", 1.5)):
    s_w, s_l = rm_score(q_w, len_w, w_len), rm_score(q_l, len_l, w_len)
    gap = s_w - s_l
    print(f"{name:17s} {np.mean(gap > 0):17.3f}   {np.mean(np.abs(gap)):15.2f}   {np.corrcoef(gap, len_w - len_l)[0, 1]:+.2f}")
print("baseline 'always pick the longer answer':", round(float(np.mean(len_w > len_l)), 3))
```

It prints:

```
model             pairwise accuracy   mean |score gap|  corr(score gap, length gap)
no length bias                0.581              1.29   +0.01
some length bias              0.642              1.47   +0.43
mostly length                 0.693              2.38   +0.80
baseline 'always pick the longer answer': 0.69
```

The "mostly length" model has the best accuracy and is the worst reward model: it matches the length baseline (0.693 against 0.69) and its score gap tracks the length gap at +0.80. Accuracy rose because the held-out labels carry the same bias, so read accuracy next to the length baseline and the correlation, and also test on pairs where the shorter answer is the better one.

## 3. The KL-regularized objective

Given a reward model, the policy (the language model being trained) is trained to maximize its expected reward. Left alone it would drift to whatever the reward model happens to like. So the objective subtracts a penalty for moving away from the starting policy $\pi_{\text{ref}}$, usually the SFT model. In the form used by the DPO paper:

$$\max_{\pi}\; \mathbb{E}_{y \sim \pi}\big[r(x, y)\big] \;-\; \beta\, D_{\mathrm{KL}}\big(\pi \,\|\, \pi_{\text{ref}}\big).$$

Here $D_{\mathrm{KL}}(\pi\|\pi_{\text{ref}}) = \sum_y \pi(y\mid x)\ln\frac{\pi(y\mid x)}{\pi_{\text{ref}}(y\mid x)}$ is the Kullback-Leibler divergence, a measure of how different two probability distributions are, and $\beta$ sets the leash length. A large $\beta$ keeps the policy near the start. A small one lets it chase reward [DPO].

**Per token or per sequence?** The KL of a whole answer is the sum over its tokens of $\ln\pi(y_t\mid x,y_{<t}) - \ln\pi_{\text{ref}}(y_t\mid x,y_{<t})$, because a sequence's log-probability is the sum of its token log-probabilities. So a penalty applied token by token, with the sampled log-ratio as the per-token estimate, is the same objective in a form RL can use. InstructGPT applied it per token with $\beta = 0.02$, over 256,000 episodes from about 31,000 prompts, and its PPO-ptx variant added a term $\gamma\,\mathbb{E}[\ln\pi(x)]$ over pre-training text to limit regressions on public benchmarks [InstructGPT].

### The best policy for a given reward, in three lines

For one prompt, write $J(\pi) = \sum_y \pi(y)r(y) - \beta\sum_y \pi(y)\ln\frac{\pi(y)}{\pi_{\text{ref}}(y)}$. Define the target

$$\pi^*(y) = \frac{1}{Z}\,\pi_{\text{ref}}(y)\,e^{r(y)/\beta}, \qquad Z = \sum_y \pi_{\text{ref}}(y)\,e^{r(y)/\beta}.$$

1. Taking logs, $\ln\pi_{\text{ref}}(y) + r(y)/\beta = \ln\pi^*(y) + \ln Z$.
2. Substitute that into $J$: $J(\pi) = -\beta\sum_y \pi(y)\big[\ln\pi(y) - \ln\pi_{\text{ref}}(y) - r(y)/\beta\big] = -\beta\sum_y\pi(y)\big[\ln\pi(y) - \ln\pi^*(y) - \ln Z\big]$.
3. That is $J(\pi) = -\beta\,D_{\mathrm{KL}}(\pi\|\pi^*) + \beta\ln Z$. The KL is never negative and is zero only when $\pi = \pi^*$, so $J$ is largest exactly at $\pi^*$.

The best policy is the starting policy reweighted by exponentiated reward [DPO]. Everything in this lecture about the two routes comes from this one fact. RLHF searches for $\pi^*$ by sampling. DPO inverts the formula.

![[diagram: 05-two-paths | Two routes from ranked answers to a tuned policy: RLHF through a reward model, DPO directly.]]

## 4. The policy gradient, from scratch

RLHF has a difficulty: the reward is computed on sampled text, and sampling is not differentiable. You cannot backpropagate from the reward model's score through the choice of tokens. The **policy gradient** gets around this. Here it is, for the simplest case: one prompt, one answer $y$ drawn from the policy $\pi_\theta$, a reward $r(y)$.

$$\nabla_\theta\,\mathbb{E}_{y\sim\pi_\theta}[r(y)] = \sum_y r(y)\,\nabla_\theta\pi_\theta(y) = \sum_y \pi_\theta(y)\,r(y)\,\nabla_\theta\ln\pi_\theta(y) = \mathbb{E}_{y\sim\pi_\theta}\big[r(y)\,\nabla_\theta\ln\pi_\theta(y)\big].$$

The middle step is the identity $\nabla\pi = \pi\,\nabla\ln\pi$. The result is an expectation under the policy itself, so you can estimate it by sampling: draw $y$, compute the gradient of its log-probability (which is differentiable), and scale it by the reward. "Make the sampled answer more likely, in proportion to how well it scored" is not a metaphor. It is this formula, and it is what every algorithm in this lecture and the next one does.

For softmax logits the gradient of $\ln\pi(y)$ with respect to the logits is the one-hot vector of $y$ minus the probability vector. So a positive reward pushes the logit of the sampled answer up and pulls the others down in proportion to their probability.

### A baseline does not bias it

The estimate above is noisy. If every reward is large and positive, every sampled answer is pushed up and the useful signal is the small difference between them. Subtract any number $b$ that does not depend on the sampled answer:

$$\mathbb{E}_{y\sim\pi}\big[(r(y)-b)\,\nabla\ln\pi(y)\big] = \nabla\mathbb{E}[r] - b\sum_y \pi(y)\nabla\ln\pi(y) = \nabla\mathbb{E}[r] - b\,\nabla\sum_y\pi(y) = \nabla\mathbb{E}[r] - b\,\nabla 1 = \nabla\mathbb{E}[r].$$

The extra term is $b$ times the gradient of a constant, which is zero. The baseline can depend on the prompt and on anything before the sampled choice, but not on the choice. A good baseline cuts variance and leaves the expected gradient alone. The code below checks both claims on four answers: the exact gradient, then sampled estimates with and without a baseline, then the same with every reward shifted up by 10.

```python
import torch

torch.manual_seed(0)
r = torch.tensor([2.0, 1.0, 0.0, -1.0])                           # reward of 4 candidate answers
theta = torch.tensor([0.5, -0.2, 0.1, 0.0], requires_grad=True)   # policy logits
pi = torch.softmax(theta, 0)

exact, = torch.autograd.grad((pi * r).sum(), theta)               # exact gradient of E[r]

# grad of log pi(y) w.r.t. the logits is one_hot(y) - pi; autograd agrees for y = 2:
g2, = torch.autograd.grad(torch.log_softmax(theta, 0)[2], theta)
assert torch.allclose(g2, torch.nn.functional.one_hot(torch.tensor(2), 4) - pi.detach())

def reinforce(reward, baseline, n=100_000):
    y = torch.multinomial(pi.detach(), n, replacement=True)
    score = torch.nn.functional.one_hot(y, 4) - pi.detach()        # grad log pi(y), one row per sample
    return (reward[y] - baseline)[:, None] * score                 # (r - b) * grad log pi(y)

print("exact gradient of E[r]:", exact.numpy().round(3))
for shift in (0.0, 10.0):
    reward = r + shift
    for name, b in (("no baseline", 0.0), ("baseline = E[r]", (pi * reward).sum().item())):
        g = reinforce(reward, b)
        print(f"reward shift {shift:4.1f}  {name:16s} mean {g.mean(0).numpy().round(3)}  total variance {g.var(0).sum():.2f}")
```

Output (PyTorch 2.15.0, CPU):

```
exact gradient of E[r]: [ 0.475  0.057 -0.165 -0.368]
reward shift  0.0  no baseline      mean [ 0.477  0.056 -0.165 -0.368]  total variance 0.74
reward shift  0.0  baseline = E[r]  mean [ 0.474  0.058 -0.164 -0.368]  total variance 0.57
reward shift 10.0  no baseline      mean [ 0.484  0.054 -0.156 -0.382]  total variance 81.42
reward shift 10.0  baseline = E[r]  mean [ 0.475  0.056 -0.166 -0.364]  total variance 0.57
```

All four means match the exact gradient, so the baseline does not bias it. The variance is another matter: at a shift of 10, the estimate without a baseline is 143 times noisier. And a baseline that equals the mean reward makes the estimate independent of the shift, which is exactly what a group baseline does in lecture 7.

### From one answer to many tokens

A real answer is a sequence, and $\ln\pi(y\mid x) = \sum_t\ln\pi(y_t\mid x,y_{<t})$. The gradient becomes a sum over tokens of $\Psi_t\,\nabla\ln\pi(y_t\mid x,y_{<t})$, where $\Psi_t$ says how good it was to take that token. The GAE paper lists the valid choices: the total reward, the reward following the action, that minus a baseline, the state-action value, the **advantage** (how much better this token was than the policy's average token in that state), and a one-step estimate built from a value function [GAE]. They share one expected gradient, apart from the bias an inaccurate value function adds, and differ in variance. The authors note that the variance "scales unfavorably with the time horizon" because the effect of an action is confounded with the effects of past and future actions [GAE]. Thousands of tokens make that horizon long, which is why RLHF learns a value function. Lecture 7's group baseline can replace it because the reward there arrives once per answer (my reading).

## 5. PPO for language models

The policy gradient is on-policy: the gradient is valid for samples drawn from the current policy. Generating answers is the expensive part, so you want several optimizer steps from each batch. After the first step the policy has changed and the batch is slightly stale. **Importance sampling** repairs this: weight each token by the **ratio** $\rho_t(\theta) = \pi_\theta(y_t\mid\cdot)/\pi_{\theta_{\text{old}}}(y_t\mid\cdot)$, where $\pi_{\theta_{\text{old}}}$ is the policy that generated the batch. The surrogate objective $\mathbb{E}[\rho_t A_t]$ has the same gradient as the policy gradient at $\rho = 1$ [PPO].

Maximized without limit, the surrogate pushes the ratio far from 1, where the importance weights are unreliable. The PPO paper reports that taking several optimization steps on the same trajectories with the plain policy-gradient loss "often leads to destructively large policy updates" [PPO]. **PPO** (proximal policy optimization) clips the ratio:

$$L^{\text{CLIP}}(\theta) = \hat{\mathbb{E}}_t\Big[\min\big(\rho_t(\theta)\,\hat A_t,\ \mathrm{clip}(\rho_t(\theta),\,1-\varepsilon,\,1+\varepsilon)\,\hat A_t\big)\Big],$$

with $\varepsilon = 0.2$ in the paper's example [PPO]. Read the two cases. If $\hat A_t > 0$, the token was good: the objective rises with the ratio until $\rho = 1+\varepsilon$, then goes flat, so there is no gradient to push it further. If $\hat A_t < 0$, the token was bad: the objective rises as the ratio falls, until $\rho = 1-\varepsilon$, then goes flat. The "min" keeps the pessimistic term: the paper says the change in ratio is ignored only when it would improve the objective and included when it makes the objective worse [PPO]. The table is computed by autograd:

```python
import torch
eps = 0.2
print("advantage  ratio  objective term  gradient wrt ratio")
for A in (1.0, -1.0):
    for r in (0.6, 0.9, 1.0, 1.1, 1.3):
        ratio = torch.tensor(r, requires_grad=True)
        term = torch.min(ratio * A, ratio.clamp(1 - eps, 1 + eps) * A)   # one term of the clipped objective (to be maximized)
        term.backward()
        print(f"{A:+.0f}         {r:.1f}    {term.item():+.2f}            {ratio.grad.item():+.0f}")
```

```
advantage  ratio  objective term  gradient wrt ratio
+1         0.6    +0.60            +1
+1         0.9    +0.90            +1
+1         1.0    +1.00            +1
+1         1.1    +1.10            +1
+1         1.3    +1.20            +0
-1         0.6    -0.80            +0
-1         0.9    -0.90            -1
-1         1.0    -1.00            -1
-1         1.1    -1.10            -1
-1         1.3    -1.30            -1
```

Two rows deserve a look. With $A=+1$ and $\rho = 1.3$ the gradient is zero: the token already became 30% more likely, which is enough. With $A=-1$ and $\rho = 1.3$ the gradient is still active, and it pushes the ratio down: the update moved a bad token the wrong way, and the clip does not protect it.

![[diagram: 05-ppo-clip | One term of the PPO objective against the probability ratio: the gradient stops where the ratio has moved far enough in the useful direction, and never stops when it has moved the wrong way.]]

### What is specific to language models

The recipe has a few parts that the general RL papers do not describe.

- **The environment is a bandit with a sequence inside.** A random prompt arrives, the policy writes one answer, the reward model scores it and the episode ends [InstructGPT]. The score is read at the end-of-sequence token, so it lands on the last token [NPlus].
- **The KL penalty goes into the reward, token by token.** Each token's reward is $-\beta(\ln\pi_\theta - \ln\pi_{\text{ref}})$ for that token, and the last token also gets the reward-model score. In the TL;DR reproduction the rewards of one logged completion are small KL penalties and one large score, 4.50, at the end [NPlus].
- **A value function estimates the advantage.** It is a network (a scalar head on a transformer) that predicts the total reward still to come at each token. InstructGPT initialized it from the reward model [InstructGPT]; the reproduction notes that this warm start can greatly improve the initial gradients, and that the trained value network effectively acts as a per-token reward model [NPlus].
- **GAE turns values into advantages.** The one-step residual is $\delta_t = r_t + \gamma V(s_{t+1}) - V(s_t)$ and the advantage is the discounted sum $\hat A_t = \sum_{l\ge0}(\gamma\lambda)^l\,\delta_{t+l}$. The parameter $\lambda$ trades bias for variance: at $\lambda=1$ the estimate does not depend on the accuracy of $V$ but has high variance, and at $\lambda=0$ the variance is low but an inaccurate $V$ adds bias [GAE].
- **Advantages are whitened** (mean zero, unit variance over the batch), and **dropout is turned off**: with dropout on, token log-probabilities are not reproducible, the KL penalty becomes unreliable and the ratio is not 1 on the first epoch [NPlus].
- **$\pi_{\text{old}}$ is not $\pi_{\text{ref}}$.** $\pi_{\text{old}}$ produced this batch and changes every iteration, so the ratio measures how far one batch of updates moved. $\pi_{\text{ref}}$ is frozen for the whole run, so the KL measures total drift. The clip controls the first, $\beta$ the second.

### A complete tiny RLHF loop

The program below does the whole thing on a model small enough to check against the closed form. The "language model" is a table: three tokens, two-token answers, so nine possible answers. A fixed reward model scores each answer. The loop is the one above: sample a batch from $\pi_{\text{old}}$, build per-token rewards with the KL penalty, estimate advantages with GAE, then take four clipped PPO epochs.

```python
import itertools, torch

V, T = 3, 2                                   # vocabulary of 3 tokens, answers of 2 tokens: 9 possible answers
seqs = list(itertools.product(range(V), repeat=T))
t1_all, t2_all = torch.tensor([s[0] for s in seqs]), torch.tensor([s[1] for s in seqs])
rm = torch.tensor([[1.0, 0.2, -0.5], [0.0, 2.0, -1.0], [-0.3, 0.5, 0.8]])   # reward-model score of answer (t1, t2)
beta, eps, lam, gamma = 1.0, 0.2, 0.95, 1.0

class Policy(torch.nn.Module):                # tabular "language model": logits for token 1, and for token 2 given token 1
    def __init__(self, l1, l2):
        super().__init__()
        self.l1, self.l2 = torch.nn.Parameter(l1.clone()), torch.nn.Parameter(l2.clone())
    def logp(self, t1, t2):                   # per-token log-probs, shape (N, 2)
        return torch.stack([torch.log_softmax(self.l1, 0)[t1],
                            torch.log_softmax(self.l2[t1], -1).gather(1, t2[:, None])[:, 0]], 1)
    def joint(self):                          # exact distribution over the 9 answers
        return self.logp(t1_all, t2_all).sum(1).exp().detach()

torch.manual_seed(0)
ref = Policy(torch.randn(V) * 0.7, torch.randn(V, V) * 0.7)        # a fixed, non-uniform "SFT model"
target = ref.joint() * torch.exp(rm.flatten() / beta); target /= target.sum()   # closed form: pi_ref * exp(r / beta) / Z
print("closed-form optimum:", target.numpy().round(3))
print("start (reference)  :", ref.joint().numpy().round(3))

def run(lr, iters=400, N=4096, epochs=4):
    torch.manual_seed(1)
    pol = Policy(ref.l1.data, ref.l2.data)                          # the policy starts as a copy of the reference
    value = torch.nn.Parameter(torch.zeros(1 + V))                  # value table: state 0 = prompt, states 1..3 = after token 1
    opt = torch.optim.Adam([*pol.parameters(), value], lr=lr)
    clipped = [0.0] * epochs                                        # fraction of tokens whose ratio left [1-eps, 1+eps]
    for it in range(iters):
        with torch.no_grad():                                       # 1) sample a batch from the current policy (pi_old)
            t1 = torch.multinomial(torch.softmax(pol.l1, 0), N, replacement=True)
            t2 = torch.multinomial(torch.softmax(pol.l2[t1], -1), 1)[:, 0]
            old = pol.logp(t1, t2)
            rew = -beta * (old - ref.logp(t1, t2))                  # 2) per-token KL penalty is part of the reward ...
            rew[:, 1] += rm[t1, t2]                                 #    ... and the reward-model score lands on the last token
            states = torch.stack([torch.zeros_like(t1), 1 + t1], 1)
            v = value[states]
            delta = rew + gamma * torch.cat([v[:, 1:], torch.zeros(N, 1)], 1) - v   # 3) GAE: TD residuals ...
            adv, last = torch.zeros(N, 2), 0
            for k in (1, 0):                                        #    ... discounted and summed backwards
                last = delta[:, k] + gamma * lam * last
                adv[:, k] = last
            ret = adv + v                                           # regression target for the value function
            adv = (adv - adv.mean()) / (adv.std() + 1e-8)           # advantage whitening
        for epoch in range(epochs):                                 # 4) several PPO epochs on the same batch
            ratio = torch.exp(pol.logp(t1, t2) - old)
            loss_pi = -torch.min(ratio * adv, ratio.clamp(1 - eps, 1 + eps) * adv).mean()
            loss_v = 0.5 * ((value[states] - ret) ** 2).mean()
            opt.zero_grad(); (loss_pi + loss_v).backward(); opt.step()
            clipped[epoch] += ((ratio - 1).abs() > eps).float().mean().item() / iters
    p = pol.joint()
    print(f"\nlearning rate {lr}: clipped fraction by PPO epoch {[round(c, 3) for c in clipped]}")
    print("PPO policy         :", p.numpy().round(3))
    print("total variation distance to the closed form: %.3f" % (0.5 * (p - target).abs().sum()))
    print("KL(policy || ref) %.3f (target %.3f); expected reward %.3f (target %.3f, start %.3f)" % (
        (p * (p.log() - ref.joint().log())).sum(), (target * (target.log() - ref.joint().log())).sum(),
        (p * rm.flatten()).sum(), (target * rm.flatten()).sum(), (ref.joint() * rm.flatten()).sum()))

run(0.05)
run(0.2)
```

Output (PyTorch 2.15.0, CPU, about 6 seconds):

```
closed-form optimum: [0.526 0.074 0.03  0.03  0.299 0.005 0.005 0.01  0.022]
start (reference)  : [0.472 0.149 0.119 0.073 0.099 0.033 0.016 0.014 0.024]

learning rate 0.05: clipped fraction by PPO epoch [0.0, 0.0, 0.0, 0.001]
PPO policy         : [0.552 0.063 0.025 0.028 0.291 0.005 0.005 0.007 0.024]
total variation distance to the closed form: 0.027
KL(policy || ref) 0.260 (target 0.246); expected reward 1.151 (target 1.140, start 0.629)

learning rate 0.2: clipped fraction by PPO epoch [0.0, 0.001, 0.046, 0.189]
PPO policy         : [0.624 0.095 0.026 0.012 0.215 0.004 0.003 0.007 0.012]
total variation distance to the closed form: 0.120
KL(policy || ref) 0.211 (target 0.246); expected reward 1.070 (target 1.140, start 0.629)
```

Reading it. The loop never sees the closed form, yet at the smaller learning rate it ends within a total variation distance of 0.027 of $\pi^*$, with expected reward 1.151 against the target's 1.140 and KL 0.260 against 0.246. At the larger learning rate the clip is active: by the fourth epoch on a batch, 18.9% of tokens have left $[0.8, 1.2]$, and the final policy is farther from the target (0.120). This is a table, not a transformer, and every number here is my own experiment on it. What carries over to real models is the structure: sample, penalize, estimate advantages, clip.

PPO-based RLHF holds four models at once: the trainable policy, a frozen reference for the KL penalty, the reward model, and a value function [InstructGPT]. DPO holds two. InstructGPT's reward and value models were 6B against a 175B policy, so its PPO bill was only 3.4% above DPO's; with helper models as large as the policy it would be about twice as large (my arithmetic with the 16-bytes-per-parameter accounting of lecture 2).

## 6. DPO: the loss and its gradient

The DPO authors observed that the closed form in section 3 can be turned around. Take logs of $\pi^*$ and solve for the reward:

$$r(x,y) = \beta\ln\frac{\pi^*(y\mid x)}{\pi_{\text{ref}}(y\mid x)} + \beta\ln Z(x).$$

The second term depends only on the prompt. The Bradley-Terry probability depends only on the difference of two rewards for the same prompt, so that term cancels. Replace $\pi^*$ with the model $\pi_\theta$ you are training and maximize the likelihood of the observed rankings:

$$\mathcal{L}_{\text{DPO}} = -\ln \sigma\!\Big(\beta \ln\frac{\pi_\theta(y_w \mid x)}{\pi_{\text{ref}}(y_w \mid x)} - \beta \ln\frac{\pi_\theta(y_l \mid x)}{\pi_{\text{ref}}(y_l \mid x)}\Big).$$

Here $\pi_\theta$ is the model being trained and $\pi_{\text{ref}}$ is a frozen copy of the starting model. Read it as: make the chosen answer more likely than the reference does, and the rejected one less likely, with the amount measured in log-probability ratios [DPO]. It is a classification loss. There is no sampling during training and no separate reward model. The authors show that, under mild assumptions, this loses no generality: any reward function in the same equivalence class gives the same preference probabilities, and the reparametrization can represent every class [DPO].

The gradient is

$$\nabla_\theta \mathcal{L} = -\beta\,\mathbb{E}\Big[\sigma\big(\hat r_\theta(y_l) - \hat r_\theta(y_w)\big)\big(\nabla_\theta \ln\pi_\theta(y_w \mid x) - \nabla_\theta \ln\pi_\theta(y_l \mid x)\big)\Big],$$

where $\hat r_\theta(y) = \beta\ln(\pi_\theta/\pi_{\text{ref}})$ is the **implicit reward**. It raises the chosen answer's likelihood and lowers the rejected one's, weighted by how wrongly the implicit reward currently orders them. The authors report that a version without that weight "can cause the language model to degenerate" [DPO]. The worked example computes this weight for three pairs.

![[diagram: 05-dpo-weight | The DPO gradient weights each pair by how wrongly the model currently ranks it.]]

### Why not just fine-tune on the chosen answers?

Because the gradient has two terms. Supervised fine-tuning on the chosen answers would use only the first, $\nabla\ln\pi_\theta(y_w)$. DPO also pushes the rejected answer down, relative to the reference. The DPO paper includes the supervised baseline, which it calls Preferred-FT, in its summarization and dialogue comparisons [DPO]. A separate study found that methods that use on-policy samples or a "negative gradient" (an explicit push down on some responses) outperform offline maximum-likelihood objectives, and explained it by how fast such methods move probability mass between answers [Tajwar]. TRL's documentation says DPO in practice "is typically achieved by suppressing the likelihood of dispreferred completions rather than by increasing the likelihood of preferred ones" [TRLDPO]. Section 8 shows what that looks like in a log.

## 7. Do the two routes meet? And what beta does

If DPO is built from the same objective, then in the best case both routes should land on the same policy. The worked example checks it numerically, in a setting where it can be checked exactly: one prompt, four candidate answers, a policy that can represent any distribution, and preference data that covers every pair. In that setting both reach the closed form, and the trained DPO policy's implicit reward equals the true reward up to the prompt-only constant, as the derivation says.

That is the best case, and it is narrower than the claim "DPO equals RLHF". With a finite set of pairs from some older model, DPO can move probability mass to responses that no pair covered, because the loss only constrains the gap between answers it has seen. This is the central practical difference between the routes, and section 10 shows what the evidence says about it.

The KL weight $\beta$ then decides where on the reward-versus-drift trade-off the policy sits. The sweep in the worked example prints it. The diagram shows the same thing for the four answers: a large $\beta$ barely moves the policy, a small one piles mass onto the top answer.

![[diagram: 05-kl-leash | With a small beta the tuned policy piles onto the top-reward answer; with a large beta it stays near the start.]]

Two cautions about the number. In the derivation, the $\beta$ in the DPO loss and the $\beta$ in the PPO objective are the same quantity, because DPO's target is the optimum of that objective, provided the reward stays on the Bradley-Terry scale the reward model learned. Multiply the reward by $c$ (as reward normalization or whitening in a PPO pipeline does) and the optimum becomes $\pi_{\text{ref}}e^{r/(\beta/c)}/Z$: the effective $\beta$ is $\beta/c$. A shift, such as InstructGPT's bias that makes demonstrations score 0, changes nothing. And a configured value does not transfer between the methods: InstructGPT used 0.02 on a per-token penalty inside a sampling loop [InstructGPT], Llama 3 used 0.1 in DPO [Llama3], and TRL's DPO default is 0.1 [TRLDPO]. How far a run actually drifts also depends on the learning rate, the steps and the pairs. So treat $\beta$ from a paper as a starting point, and log the KL you actually reach. (The over-optimization paper's $\beta$ is a fitted constant, not the KL weight.)

## 8. DPO in practice: what to log and what it means

A DPO run is short and cheap, so it is run often and wrongly. These are the metrics TRL logs (v1.19.0 documentation), and what each tells you [TRLDPO].

| Metric | Meaning | What to look for |
|---|---|---|
| `loss` | The DPO loss | Starts near $\ln 2 = 0.693$ because the policy equals the reference. |
| `rewards/chosen` | $\beta\ln(\pi_\theta/\pi_{\text{ref}})$ for chosen answers | Rises early. If it turns negative, see below. |
| `rewards/rejected` | The same for rejected answers | Usually falls fastest. |
| `rewards/margins` | Chosen minus rejected | Should grow. Growing very fast is a warning. |
| `rewards/accuracies` | Share of pairs with a positive margin | Rises toward 1. Near 1 after a few steps means the pairs are easy or the run is overfitting. |
| `logps/chosen`, `logps/rejected` | Log-probability of each answer under the policy | The direct view of what the model now does. |
| `logits/chosen`, `logits/rejected` | Average logits | Large swings are worth a look. |
| `entropy`, `grad_norm`, `mean_token_accuracy` | Entropy of predictions, gradient norm before clipping, agreement with the chosen tokens | Collapsing entropy means the model is becoming deterministic. |

On top of these, log two that TRL does not: the mean generated length on a held-out prompt set, and the KL from the reference, because both are what changes without the loss telling you.

### Reading a falling chosen log-probability

The surprising reading is `rewards/chosen` falling while `rewards/margins` rises. The loss only measures the gap, so it can be reduced by lowering both answers, as long as the rejected falls faster. Here is what that looks like in a real model. I trained GPT-2 small (124M parameters, full fine-tuning on CPU, PyTorch 2.15.0, Transformers 5.24.0) on four pairs, with $\beta = 0.1$ and learning rate $10^{-5}$. In variant A the chosen and rejected answers differ in several words ("Yes, the capital of France is Paris." against "No, the capital of France is not Paris."). In variant B they differ only in the last token ("." against "!"). I wrote the loop myself and named the metrics as TRL does; the log-probabilities are sums over the answer's tokens. This is my experiment on a toy, not a benchmark.

```python
import copy, torch
from transformers import AutoTokenizer, GPT2LMHeadModel

tok = AutoTokenizer.from_pretrained("gpt2")
facts = [("France", "Paris"), ("Italy", "Rome"), ("Spain", "Madrid"), ("Japan", "Tokyo")]
variants = {   # (prompt, chosen, rejected)
    "A: answers differ in several words": [(f"Is the capital of {c} {k}?\nAnswer:", f" Yes, the capital of {c} is {k}.",
                                            f" No, the capital of {c} is not {k}.") for c, k in facts],
    "B: answers differ only in the last token": [(f"Is the capital of {c} {k}?\nAnswer:", f" Yes, the capital of {c} is {k}.",
                                                  f" Yes, the capital of {c} is {k}!") for c, k in facts],
}

def logp(m, prompt, completion):
    """Sum of the log-probabilities of the completion tokens given the prompt."""
    p_ids = tok(prompt, return_tensors="pt").input_ids
    c_ids = tok(completion, return_tensors="pt").input_ids
    logits = m(torch.cat([p_ids, c_ids], 1)).logits[0, p_ids.shape[1] - 1 : -1]   # positions that predict the completion
    return torch.log_softmax(logits.float(), -1).gather(1, c_ids[0][:, None])[:, 0].sum()

beta, steps = 0.1, 20
for name, pairs in variants.items():
    torch.manual_seed(0)
    policy = GPT2LMHeadModel.from_pretrained("gpt2")
    ref = copy.deepcopy(policy).eval()                      # frozen reference = the starting model
    for p in ref.parameters():
        p.requires_grad_(False)
    with torch.no_grad():
        ref_lp = [(logp(ref, p, c), logp(ref, p, r)) for p, c, r in pairs]
    opt = torch.optim.AdamW(policy.parameters(), lr=1e-5, weight_decay=0.0)
    print(f"\nvariant {name}")
    print("step  loss  rewards/chosen  rewards/rejected  rewards/margins  rewards/accuracies  logps/chosen  logps/rejected")
    for step in range(steps + 1):
        opt.zero_grad()
        stats = []
        for (p, c, r), (rc, rr) in zip(pairs, ref_lp):
            lc, lr_ = logp(policy, p, c), logp(policy, p, r)
            margin = beta * ((lc - rc) - (lr_ - rr))
            loss = -torch.nn.functional.logsigmoid(margin) / len(pairs)
            if step < steps:
                loss.backward()
            stats.append([loss.item() * len(pairs), beta * (lc - rc).item(), beta * (lr_ - rr).item(), margin.item(), float(margin.item() > 0), lc.item(), lr_.item()])
        if step % 4 == 0:
            m = torch.tensor(stats).mean(0)
            print(f"{step:4d}  {m[0]:.3f}  {m[1]:+14.3f}  {m[2]:+16.3f}  {m[3]:+15.3f}  {m[4]:18.2f}  {m[5]:12.2f}  {m[6]:14.2f}")
        if step < steps:
            opt.step()
```

```
variant A: answers differ in several words
step  loss  rewards/chosen  rewards/rejected  rewards/margins  rewards/accuracies  logps/chosen  logps/rejected
   0  0.693          +0.000            +0.000           +0.000                0.00         -9.53          -13.36
   4  0.323          +0.193            -0.771           +0.964                1.00         -7.60          -21.07
   8  0.143          +0.162            -1.718           +1.881                1.00         -7.90          -30.54
  12  0.046          +0.040            -3.036           +3.076                1.00         -9.13          -43.72
  16  0.013          -0.085            -4.459           +4.374                1.00         -10.38          -57.95
  20  0.005          -0.160            -5.593           +5.432                1.00         -11.13          -69.29

variant B: answers differ only in the last token
step  loss  rewards/chosen  rewards/rejected  rewards/margins  rewards/accuracies  logps/chosen  logps/rejected
   0  0.693          +0.000            +0.000           +0.000                0.00         -9.53          -13.19
   4  0.442          +0.070            -0.516           +0.587                1.00         -8.82          -18.35
   8  0.274          +0.106            -1.051           +1.156                1.00         -8.47          -23.70
  12  0.146          +0.090            -1.763           +1.853                1.00         -8.63          -30.82
  16  0.053          +0.013            -2.943           +2.957                1.00         -9.39          -42.62
  20  0.024          -0.029            -3.777           +3.748                1.00         -9.82          -50.96
```

Both runs show the same shape. The loss falls and accuracy hits 1.00 by step 4. The chosen answer first becomes more likely (log-probability from $-9.53$ to $-7.60$ in A), then drifts back and ends below where it started ($-11.13$ in A, $-9.82$ in B), while the rejected answer's log-probability falls by 56 and 38 nats. The margin keeps growing, and almost all of it comes from the rejected side. The healthy-looking metrics (loss, accuracy, margin) hide the fact that after step 8 the model is making the chosen answer less likely.

![[diagram: 05-dpo-metrics | In a DPO run on GPT-2 small, the margin keeps growing while the implicit reward of the chosen answer peaks and turns negative. The rejected answer carries the whole margin.]]

Is that a problem? It depends on where the probability goes: when the chosen answer's probability falls, other responses gain it. The paper that named this effect, **likelihood displacement**, shows it can be severe: training a model to prefer "No" over "Never" can sharply raise the probability of "Yes", and aligning a model to refuse unsafe prompts reduced the refusal rate of Llama-3-8B-Instruct from 74.4% to 33.4% in their experiments. They link it to preferences whose answers have similar embeddings, measure that with a score they call CHES, and show that removing the pairs with the highest scores mitigated it [Razin].

### The same experiment in TRL

The same setup runs through TRL's own `DPOTrainer` (trl 1.19.0, GPT-2 small, the four variant-A pairs, 12 steps at learning rate $10^{-5}$ and $\beta = 0.1$, CPU, about a minute). This is my run, and the values are TRL's own log:

```python
from datasets import Dataset
from transformers import AutoTokenizer
from transformers.trainer_callback import PrinterCallback
from trl import DPOConfig, DPOTrainer

facts = [("France", "Paris"), ("Italy", "Rome"), ("Spain", "Madrid"), ("Japan", "Tokyo")]
train = Dataset.from_list([{"prompt": f"Is the capital of {c} {k}?\nAnswer:",
                            "chosen": f" Yes, the capital of {c} is {k}.",
                            "rejected": f" No, the capital of {c} is not {k}."} for c, k in facts])

tok = AutoTokenizer.from_pretrained("gpt2")
tok.pad_token = tok.eos_token                                      # GPT-2 has no pad token
args = DPOConfig(output_dir="dpo-trl-run", per_device_train_batch_size=4, max_steps=12, learning_rate=1e-5, beta=0.1,
                 logging_steps=4, report_to="none", save_strategy="no", bf16=False, use_cpu=True,
                 gradient_checkpointing=False, seed=0, disable_tqdm=True)
trainer = DPOTrainer(model="gpt2", args=args, train_dataset=train, processing_class=tok)
trainer.remove_callback(PrinterCallback)                           # do not echo every log dict; we print the ones we want below
trainer.train()
keep = ("step", "loss", "rewards/chosen", "rewards/rejected", "rewards/margins", "rewards/accuracies", "logps/chosen", "logps/rejected")
for row in trainer.state.log_history:
    if "loss" in row and "rewards/chosen" in row:
        print({k: round(v, 3) for k, v in row.items() if k in keep})
print("all logged keys:", sorted(k for k in trainer.state.log_history[0]))
```

```
{'loss': 0.524, 'rewards/chosen': 0.107, 'rewards/rejected': -0.29, 'rewards/accuracies': 0.75, 'rewards/margins': 0.397, 'logps/chosen': -13.374, 'logps/rejected': -21.678, 'step': 4}
{'loss': 0.266, 'rewards/chosen': 0.221, 'rewards/rejected': -0.98, 'rewards/accuracies': 1.0, 'rewards/margins': 1.2, 'logps/chosen': -12.241, 'logps/rejected': -28.578, 'step': 8}
{'loss': 0.168, 'rewards/chosen': 0.247, 'rewards/rejected': -1.456, 'rewards/accuracies': 1.0, 'rewards/margins': 1.703, 'logps/chosen': -11.981, 'logps/rejected': -33.345, 'step': 12}
all logged keys: ['entropy', 'epoch', 'grad_norm', 'learning_rate', 'logits/chosen', 'logits/rejected', 'logps/chosen', 'logps/rejected', 'loss', 'mean_token_accuracy', 'num_tokens', 'rewards/accuracies', 'rewards/chosen', 'rewards/margins', 'rewards/rejected', 'step']
```

The trend is the same: the rejected answer carries the margin (−1.46 against +0.25 at step 12). The numbers differ from the hand loop for three reasons visible in TRL's source and log: TRL appends an end-of-sequence token to each completion ("Adding EOS to train dataset"), so its log-probabilities are lower; it logs the average over each logging interval of four steps; and 12 steps is shorter than my 20, so the chosen reward has not yet turned negative here.

### What to do about it

- **Add a supervised term on the chosen answer.** Llama 3 added a negative log-likelihood term weighted 0.2 on the chosen sequence to keep formatting stable and prevent the chosen answer's log-probability from falling [Llama3]. TRL lets you combine loss types with weights, for example `loss_type=["sigmoid", "sft"]` with `loss_weights=[...]` [TRLDPO].
- **Mask tokens that both answers share.** Llama 3 masked out the special header and termination tokens, because including them led to tail repetition and abrupt termination; the authors hypothesize that tokens shared by the chosen and rejected answers produce conflicting gradients under a contrastive loss [Llama3]. It is a hypothesis in the paper, not a measured cause.
- **Filter near-duplicate pairs** (Razin's CHES, or a simple edit-distance or embedding-similarity cut) and keep only pairs with a clear preference [Razin, Llama3].
- **Lower the learning rate, stop earlier, or raise $\beta$.** TRL's DPO default learning rate is $10^{-6}$ with $\beta = 0.1$; Llama 3 used $10^{-5}$ with $\beta = 0.1$ at large scale [TRLDPO, Llama3]. My toy ran 20 steps on four pairs, so each pair was seen 20 times.
- **Evaluate generations, not only the log.** Sample from the model and judge, with length controlled (next section). A DPO model can look healthy in the log and be worse to talk to.

## 9. Length and other biases

The DPO margin uses $\ln\pi_\theta(y\mid x)$ for a whole answer, which is the sum of per-token log-probabilities. The ratio inside the loss is therefore a sum over tokens, and its size grows with answer length. A long answer can produce a larger margin from the same small per-token change as a short one. This follows from the formula. It is plausible that it interacts with length bias in the data, and R1's team controlled for length in its own preference pairs [DeepSeekR1].

The evidence that length bias is real in RLHF is strong. Singhal and colleagues studied three settings and found that reward improvements were largely driven by longer responses, and that "even a purely length-based reward reproduces most downstream RLHF improvements over supervised fine-tuned models" [Singhal]. In DPO's own paper, GPT-4 preferred longer, more repetitive summaries than humans did under one prompt [DPO]. A win rate measured by a model judge is a measurement through a judge with its own taste.

Three levels of defense, from cheapest.

1. **Check the data.** Before training, compute the average token length of the chosen and the rejected answers in your pairs. If chosen answers are systematically longer, DPO can learn "longer is better" without learning anything else. A length-matched subset is a useful control, and so is the baseline from section 2.
2. **Change the loss.** SimPO replaces the implicit reward with the length-normalized average log-probability, $r(x,y) = \frac{\beta}{|y|}\ln\pi_\theta(y\mid x)$, drops the reference model, and subtracts a target margin $\gamma$ inside the sigmoid [SimPO]. The authors argue that when the chosen answer is longer, a summed log-probability reward forces the model to inflate the probabilities of long sequences to make the chosen answer win, and report that removing the length normalization biases the model toward longer but lower-quality outputs [SimPO]. TRL exposes the normalization alone as `loss_type="sigmoid_norm"` [TRLDPO]. SimPO's reported gains are the authors' results on their benchmarks (for example a 72.4% length-controlled win rate on AlpacaEval 2 with Gemma-2-9B-it), and I did not reproduce them.
3. **Change the measurement.** Report a length-controlled win rate, or compare answers of matched length, and watch the mean generated length in training. Judge in both orders (the RLAIF authors found position bias and asked twice per pair [RLAIF]).

## 10. Offline, online, and the variants

DPO trains on a fixed set of pairs. If those pairs were sampled from an older model, or from a different model altogether, the policy being trained may be asked to rank answers it would never produce. That is **offline** preference learning. **Online** (on-policy) learning samples answers from the current policy, labels them with a reward model, a judge or a person, and trains on those. PPO is online by construction. DPO is offline unless you rebuild the pairs between rounds.

Three results bear on the choice, and they are partial.

- **Distribution shift hurts DPO.** Xu and colleagues argue theoretically that DPO can find solutions that exploit out-of-distribution responses, show that its performance depends on the shift between the model's outputs and the preference data, and report that PPO beat DPO and other methods across their dialogue and code testbeds. They suggest iterative DPO (annotate fresh model samples each round), and report that DPO stays weak on hard code tasks even with a near-perfect annotator [XuDPOPPO].
- **On-policy samples and a negative gradient help most when the target is away from the start.** Tajwar and colleagues find that methods using on-policy sampling, or pushing down the likelihood of some responses, outperform offline maximum-likelihood objectives. When the reward peak lies in less likely regions of the reference, on-policy sampling helps, and a negative gradient helps when the preference data is skewed away from the reference; when the best answers are already likely under the reference, offline supervised methods can work well [Tajwar].
- **Llama 3 chose DPO, and says why.** The team also tried on-policy PPO but "found that DPO required less compute for large-scale models and performed better, especially on instruction following benchmarks like IFEval", and used mostly the latest batches of preference data so that the data stays close to the current policy's distribution [Llama3].

These are different setups, so they do not contradict each other. A decision rule that follows from them (my synthesis, not a result): use offline DPO when the pairs come from near your starting model and the answers you want are already plausible under it; refresh the pairs from the current model when the data is stale or the target is far from the start; use an online method with a reward model or verifier when the policy must discover answers no pair contains, or when a checkable reward exists (lecture 7).

### The variant zoo, by the problem each fixes

TRL's loss-type table lists a dozen formulations of the DPO objective [TRLDPO]. Four are worth knowing by name, each tied to a specific complaint.

| Method | Problem it addresses | What changes | Source's claim |
|---|---|---|---|
| **IPO** | The logistic loss overfits when preferences are deterministic: if every pair says "y beats y'", Bradley-Terry wants an infinite reward gap, so the KL leash gets weaker the more certain the labels are | Replace the sigmoid with a squared error that regresses the log-ratio gap $h$ to the constant $1/(2\tau)$: $(h - 1/(2\tau))^2$ | Keeps the policy close to the reference even with $\{0,1\}$ preferences [IPO] |
| **KTO** | Needs pairs | Uses unpaired binary labels (this output is desirable or undesirable) with a loss modeled on prospect theory | Matches or exceeds preference-based methods from 1B to 30B on the authors' evaluations [KTO] |
| **ORPO** | Needs an SFT stage and a reference model | One stage: the SFT loss plus a log-odds-ratio penalty on the rejected answer, no reference model | Authors' results on UltraFeedback with 2.7B to 7B models [ORPO] |
| **SimPO** | Length bias and the reference model | Length-normalized reward, target margin, no reference | Gains over DPO on AlpacaEval 2 and Arena-Hard in the authors' setups [SimPO] |

Each row is the authors' claim on their benchmarks. The KTO authors' own conclusion is that there is no single loss that is universally best: the right one depends on the inductive biases suited to the setting [KTO]. Others in TRL's list address noisy labels (`robust`), a hinge margin (`hinge`), or set explicitly whether the winners are pushed up or both answers are pushed down (`apo_zero` boosts the winners and downweights the losers, `apo_down` downweights both) [TRLDPO]. The sensible workflow is to start with plain `sigmoid` plus an SFT term, look at the log (section 8), and change the loss only for a problem you can name.

## 11. Over-optimization and reward hacking

An imperfect reward model is a proxy. Push a policy hard against it and the true quality eventually falls even as the proxy score rises. The OpenAI paper on reward-model over-optimization measured this with a synthetic "gold" reward model standing in for people: optimizing too far against the proxy "can hinder ground truth performance, in accordance with Goodhart's law" [Overopt]. For best-of-$n$ sampling they fit gold score as $d(\alpha - \beta d)$ and for RL as $d(\alpha - \beta \ln d)$, where $d$ is the square root of the KL divergence from the start and $\alpha$, $\beta$ are fitted constants (this $\beta$ is not the KL weight). The coefficients vary smoothly, roughly logarithmically, with reward-model size [Overopt].

DeepSeek-R1 saw it in practice. With a model-based reward for helpfulness, the reward went up while the model's score on a coding test went down, so they used that reward only for the final 400 of 1,700 steps of the second RL stage, because "more training steps with the model based preference reward signal may lead to reward hacking" [DeepSeekR1]. (Section 1 shows how carefully that reward model was built; the safety reward model was trained pointwise on 106,000 prompts labeled safe or unsafe.)

DPO has no explicit reward model to over-optimize, but that does not make it immune. The DPO authors list how over-optimization shows up under DPO as an open question and tested only up to 6B parameters [DPO]. A later study trained DPO, IPO and SLiC on Pythia 1B, 2.8B and 6.9B for TL;DR summarization, with GPT-4 win rate as the stand-in for gold reward. All three showed a hump-shaped curve: more KL budget lowered win rate, and wide-budget runs peaked after about 25% of an epoch. IPO was less prone to it, and larger models less so [DAAOveropt]. The implicit reward can be exploited like an explicit one.

Mitigations the sources support: bound the drift (a larger $\beta$, early stopping), refresh the reward model's data from the policy, limit how long a model-based reward is used (R1), evaluate on something the policy was not trained on, and control for length.

## Worked example

**Reward-model loss for a ranking.** Four answers are ranked A > B > C > D and the reward model gives them 1.2, 0.4, 0.1 and −0.5. A ranking of four answers has $\binom{4}{2} = 6$ pairs. The loss for each pair is $-\ln\sigma(\text{difference})$:

- A over B: difference 0.8, loss 0.3711
- A over C: 1.1, 0.2873
- A over D: 1.7, 0.1678
- B over C: 0.3, 0.5544
- B over D: 0.9, 0.3412
- C over D: 0.6, 0.4375

The average is 0.360. If the model scored all four answers equally, every pair would cost $\ln 2 = 0.693$.

**A DPO pair.** Take $\beta = 0.1$. The reference log-probabilities are $-13.0$ for the chosen answer and $-14.0$ for the rejected one. At the start the policy equals the reference, so the margin $\beta[(\ln\pi_\theta - \ln\pi_{\text{ref}})_w - (\ln\pi_\theta - \ln\pi_{\text{ref}})_l]$ is 0, the loss is $\ln 2 = 0.693$, and the pair's gradient weight $\sigma(-\text{margin})$ is 0.5. After some training the policy gives $-12.0$ and $-15.0$. The margin is $0.1\times(1-(-1)) = 0.2$, the loss is 0.598, and the weight drops to 0.450. If instead the policy had moved the wrong way, to $-14.0$ and $-12.0$, the margin would be $-0.3$, the loss 0.854 and the weight 0.574. Pairs the model ranks wrongly get more weight. (Notice what the second case did: it raised the rejected answer by 2 and lowered the chosen one by 1.)

**Do both routes reach the same policy?** One prompt, four candidate answers with true rewards $2, 1, 0, -1$, a starting policy $(0.1, 0.2, 0.3, 0.4)$, and $\beta = 0.5$. The closed form $\pi^*\propto\pi_{\text{ref}}\,e^{r/\beta}$ gives $(0.7488, 0.2027, 0.0411, 0.0074)$. The program runs RLHF as gradient ascent on reward minus $\beta\,$KL, and DPO as gradient descent on its loss over all pairs, with each pair's winner drawn from the Bradley-Terry probability:

```python
import numpy as np

r = np.array([2.0, 1.0, 0.0, -1.0])          # hidden "true" reward of 4 candidate answers
pi_ref = np.array([0.1, 0.2, 0.3, 0.4])      # the starting (SFT) policy
beta = 0.5
sigma = lambda x: 1 / (1 + np.exp(-x))
softmax = lambda z: np.exp(z - z.max()) / np.exp(z - z.max()).sum()

# Closed form of "maximize E[r] - beta * KL(pi || pi_ref)"
target = pi_ref * np.exp(r / beta)
target /= target.sum()
print("closed-form optimum:", target.round(4))

# Path 1, RLHF: gradient ascent on E[r] - beta*KL, with policy logits theta
theta = np.log(pi_ref).copy()
for _ in range(20000):
    pi = softmax(theta)
    f = r - beta * (np.log(pi) - np.log(pi_ref))       # reward minus KL penalty, per answer
    grad = pi * (f - (pi * f).sum())                   # gradient of the expectation w.r.t. logits
    theta += 0.1 * grad
print("RLHF result        :", softmax(theta).round(4))

# Path 2, DPO: gradient descent on the expected DPO loss over all ordered pairs,
# where answer i beats answer j with Bradley-Terry probability sigma(r_i - r_j)
theta = np.log(pi_ref).copy()
for _ in range(20000):
    g = np.zeros(4)
    for i in range(4):
        for j in range(4):
            if i == j:
                continue
            p_win = sigma(r[i] - r[j])
            margin = beta * ((theta[i] - np.log(pi_ref[i])) - (theta[j] - np.log(pi_ref[j])))
            w = p_win * sigma(-margin)                 # weight: bigger when the model ranks them wrongly
            g[i] -= beta * w                           # d loss / d theta_i  (loss = -log sigma(margin))
            g[j] += beta * w
    theta -= 0.05 * g / 12
print("DPO result         :", softmax(theta).round(4))

# The implicit reward beta*ln(pi_theta/pi_ref) should equal r minus a prompt-only constant, beta*ln Z
implicit = beta * (theta - np.log(pi_ref) - np.log(np.exp(theta).sum()))
Z = (pi_ref * np.exp(r / beta)).sum()
print("Z = %.3f, beta ln Z = %.3f" % (Z, beta * np.log(Z)))
print("implicit rewards   :", implicit.round(3), " r - beta ln Z:", (r - beta * np.log(Z)).round(3))

# Sweep beta in the closed form: reward bought and drift paid
print("beta   expected reward   KL(pi* || pi_ref)")
for b in (10, 2, 0.5, 0.1):
    t = pi_ref * np.exp(r / b)
    t /= t.sum()
    print(f"{b:4}   {(t * r).sum():14.3f}   {(t * np.log(t / pi_ref)).sum():.3f}")
```

```
closed-form optimum: [0.7488 0.2027 0.0411 0.0074]
RLHF result        : [0.7488 0.2027 0.0411 0.0074]
DPO result         : [0.7486 0.2028 0.0412 0.0074]
Z = 7.292, beta ln Z = 0.993
implicit rewards   : [ 1.007  0.007 -0.993 -1.993] r - beta ln Z: [ 1.007  0.007 -0.993 -1.993]
beta   expected reward   KL(pi* || pi_ref)
  10             0.103   0.005
   2             0.551   0.141
 0.5             1.693   1.399
 0.1             2.000   2.302
```

Both routes match the closed form. The DPO loop never evaluates the reward; it only sees preference probabilities. The implicit rewards are the true rewards shifted by $\beta\ln Z = 0.993$, and their differences recover the true differences exactly. A smaller leash buys more reward and costs more drift: at $\beta = 10$ the policy hardly moves, and at $\beta = 0.1$ the whole mass sits on answer 1. The tabular setting is the best case for DPO's theory, since the policy can represent any distribution and the preference data covers every pair exactly. Real language-model policies are neither.

## Limits and open questions

**What is established.** The Bradley-Terry loss, the KL-regularized objective and its closed form, the DPO derivation, the policy-gradient and clip formulas, InstructGPT's preference results, and the existence and shape of reward over-optimization in synthetic setups. I verified the closed form and the equivalence in a tabular case and the PPO loop on a nine-answer toy.

**DPO versus PPO has no settled answer at scale.** The DPO paper compares the two on the same SFT model and preference data: on a small sentiment task with a known true reward DPO reached a better reward-versus-KL frontier, and on 6B summarization it won more often under a GPT-4 judge, about 61% against 57% for PPO at its best temperature, and it was more robust to sampling temperature [DPO]. It does not match compute, and it stops at 6B. Llama 3 reports DPO ahead of PPO for its setup [Llama3]. Xu and colleagues report the opposite across their testbeds [XuDPOPPO]. No source I opened compares the methods at scale with the same data, base model and compute.

**The KL penalty may not do what the story says.** In the over-optimization paper's RL setup, a KL penalty raised the proxy score reachable at a given KL but did not measurably improve the gold-score-against-KL frontier, and the authors add that this "could be particularly sensitive to hyperparameters" [Overopt]. RL was also slower than best-of-$n$ at the same KL, which they read as a sign that KL is a poor common yardstick across methods. That sits oddly with the usual story that the leash is what prevents over-optimization. It is one setup's result.

**"DPO has no reward model to over-optimize" is easy to over-hear.** The evidence in section 11 says the implicit reward can be over-optimized too [DAAOveropt]. How over-optimization shows up in DPO, how to pick $\beta$ without a sweep, and how much staleness of offline pairs matters are not quantified in the sources I opened.

**Capability or style?** InstructGPT reports improved truthfulness (on TruthfulQA the 175B model produced truthful and informative answers about twice as often as GPT-3), no reduction in bias relative to GPT-3, and regressions on some public NLP tasks that the pre-training mix reduced but did not remove [InstructGPT]. Preference tuning improved the targeted behavior, left some behaviors unchanged and cost something elsewhere; a benchmark chosen to show the first would not show the other two. The headline, that the 1.3B model's outputs were preferred to the 175B GPT-3's, is a human preference on the authors' API prompts, not a capability measurement. The 175B InstructGPT was preferred to 175B GPT-3 85% ± 3% of the time [InstructGPT].

**Version note.** The TRL numbers are from the v1.19.0 documentation (25 November 2026); `main` read the same day differed only in links.

## In practice

**Order of operations.** SFT first (lecture 4), then preference tuning with the SFT model as the reference. Without an SFT stage, the DPO paper initializes the reference by maximizing the likelihood of the preferred answers, to reduce the mismatch with the data [DPO].

**Before you train.**

- Compute chosen and rejected length statistics. A length-matched control subset costs minutes.
- Drop pairs with a small preference margin or near-identical answers (Llama 3 kept only the top two of four strength levels [Llama3]; Razin's filter targets near-duplicate embeddings [Razin]).
- Score a held-out set with your reward model or judge, and report accuracy next to the "pick the longer one" baseline.
- Decide offline or online from the rule in section 10 before you decide the loss.

**A configuration to start from** (TRL v1.19.0 argument names; the values are the defaults or the values quoted above, not a recommendation for your data). I checked that it constructs under trl 1.19.0; the small `DPOTrainer` run above used a different configuration:

```python
from trl import DPOConfig

args = DPOConfig(
    output_dir="dpo-run",
    beta=0.1,                      # TRL default; Llama 3 also used 0.1
    learning_rate=1e-6,            # TRL default for full fine-tuning; Llama 3 used 1e-5 at large scale
    loss_type=["sigmoid", "sft"],  # DPO plus a likelihood term on the chosen answer ...
    loss_weights=[1.0, 0.2],       # ... weighted 0.2, as in Llama 3's NLL term
    max_length=1024,
    logging_steps=10,
    bf16=False,                    # TRL defaults to bf16=True; set False on hardware without bf16
)
```

**While it runs, watch** `rewards/chosen` (does it stay at or above zero?), `rewards/margins` (growing slowly, not exploding), `rewards/accuracies` (not 1.0 after a handful of steps), `logps/chosen` and `logps/rejected`, `grad_norm`, `entropy`, plus the mean generated length and the KL from the reference that you add yourself.

**After it runs.** Compare against the SFT model on a judged set with length control, in both answer orders, and check a general-capability floor (lecture 4's forgetting check). A DPO model that wins the judge by writing more has not necessarily improved.

**Common mistakes.** Treating a falling loss as success. Copying $\beta$ from a paper without logging the KL you reach. Using stale pairs and expecting on-policy behavior. Trusting a reward model on one accuracy number. Running a model-based reward for the whole RL stage.

## Explain it back

<details><summary>Prompt: Explain to a colleague how a policy gradient trains on a reward you cannot differentiate, and why a baseline helps without biasing anything.</summary>

A good explanation covers:

- The reward is computed on sampled text, so you cannot backpropagate through the sampling.
- The identity $\nabla\pi = \pi\nabla\ln\pi$ turns the gradient of expected reward into an expectation, under the policy, of reward times the gradient of the log-probability, which you estimate by sampling.
- A baseline that does not depend on the sampled answer adds the baseline times the gradient of a constant, which is zero.
- It matters because variance falls: shifting every reward by 10 made the estimate 143 times noisier in the example, and a mean baseline removed the shift.
</details>

<details><summary>Prompt: Explain what the importance ratio and the clip do in PPO, and why $\pi_{\text{old}}$ is not $\pi_{\text{ref}}$.</summary>

A good explanation covers:

- The ratio compares the current policy with the policy that generated the batch, so one batch serves several steps.
- The clip removes the incentive to move the ratio past $1\pm\varepsilon$ in the useful direction and keeps the penalty when the move was harmful: at ratio 1.3, a positive-advantage token has zero gradient and a negative-advantage token still pushes back.
- $\pi_{\text{old}}$ changes every iteration and bounds one round of updates; $\pi_{\text{ref}}$ is fixed, and the KL to it bounds total drift.
- In language models the KL penalty is added to each token's reward and the reward-model score lands on the last token.
</details>

<details><summary>Prompt: Walk through the derivation of the DPO loss from the KL-regularized objective.</summary>

A good explanation covers:

- The best policy for a reward is $\pi_{\text{ref}}e^{r/\beta}/Z$, because the objective equals minus $\beta$ times the KL to that distribution plus $\beta\ln Z$.
- Solving for the reward gives $\beta\ln(\pi/\pi_{\text{ref}}) + \beta\ln Z$, and Bradley-Terry uses only reward differences for one prompt, so $\ln Z$ cancels.
- Substituting the trained policy for the optimal one gives a classification loss on log-ratio differences.
- The equivalence is exact in the tabular best case, not guaranteed with finite pairs.
</details>

<details><summary>Prompt: A DPO run shows rising margins and accuracy, but `rewards/chosen` has gone negative. Explain what is happening and what you would do.</summary>

A good explanation covers:

- The loss only constrains the gap, so it can be lowered by lowering both answers; in the GPT-2 run the chosen answer's log-probability rose, then fell below its start while the rejected answer fell by dozens of nats.
- Probability mass moves to other responses, which can be harmful (likelihood displacement); near-identical pairs are the risk.
- Mitigations: an SFT term on the chosen answer, masking shared tokens, filtering near-duplicate pairs, a lower learning rate or earlier stopping.
- Check generations, not only the log.
</details>

## Interview questions

<details><summary>Question: Write the RLHF objective and say why it has a KL term. Per token or per sequence?</summary>

**Model answer.** Maximize the expected reward of the policy's answers minus $\beta$ times the KL divergence from the reference policy, usually the SFT model. The reward model is only reliable near the data it was trained on, so the KL term keeps the policy where the reward can be trusted. A larger $\beta$ is a shorter leash. The KL of a sequence is the sum over tokens of the log-ratio, so a penalty applied token by token with the sampled log-ratio optimizes the same objective; InstructGPT did that with $\beta = 0.02$. The best policy is the reference reweighted by exponentiated reward.

**Common weak answer.** "It stops the model from forgetting." That is at most a side effect; InstructGPT needed a separate pre-training mix term for regressions. The reason is the reward model's reliability off its training distribution.

**Follow-up.** What happens at the extremes of $\beta$? A very large $\beta$ leaves the policy where it started; a very small one concentrates it on the top-reward answer. In the four-answer example $\beta = 0.1$ put the whole mass on answer 1, at KL 2.30.
</details>

<details><summary>Question: Derive the DPO loss.</summary>

**Model answer.** The KL-regularized objective is maximized by $\pi^* = \pi_{\text{ref}}e^{r/\beta}/Z$ (rewrite the objective as $-\beta\,\mathrm{KL}(\pi\|\pi^*) + \beta\ln Z$). Solve for $r = \beta\ln(\pi^*/\pi_{\text{ref}}) + \beta\ln Z$ and put it into the Bradley-Terry probability $\sigma(r_w - r_l)$. The $\beta\ln Z$ terms cancel because they depend only on the prompt. Replace $\pi^*$ with the trainable $\pi_\theta$ and take the negative log-likelihood of the observed preferences. The gradient weights each pair by $\sigma(\hat r_l - \hat r_w)$, so wrongly ranked pairs count more.

**Common weak answer.** "DPO is RLHF without the reward model." It names the result without the reason: the reward is re-expressed through the policy and the normalizer cancels.

**Follow-up.** Is DPO then exactly RLHF? Only in the best case: a policy that can represent any distribution and data that cover every pair. With finite offline pairs DPO can move mass to responses no pair covered.
</details>

<details><summary>Question: What do the ratio and the clip do in PPO, and what is the value function for?</summary>

**Model answer.** The ratio is the current policy's probability of a token over its probability under the policy that generated the batch, which lets you take several steps on one batch. Because the importance weights are unreliable far from 1, the objective takes the minimum of the ratio-weighted advantage and the clipped-ratio-weighted advantage. That flattens the gradient once a good token has become 20% more likely (or a bad one 20% less) and keeps it when the move went the wrong way. The value function predicts the reward still to come at each token, so GAE can build advantages with lower variance than raw returns; in RLHF it is a transformer with a scalar head, often initialized from the reward model.

**Common weak answer.** "The clip keeps the model close to the reference." That is the KL term's job. The clip bounds one round of updates relative to the sampling policy.

**Follow-up.** Why is PPO expensive? Four models in memory (policy, reference, reward model, value) and generation inside the training loop.
</details>

<details><summary>Question: Your DPO run has rising margins and 100% accuracy, but `logps/chosen` is falling. Bug or expected?</summary>

**Model answer.** Expected, and a warning. The loss only needs the gap, and TRL's documentation says DPO typically works by suppressing the rejected answer. If the chosen answer falls too, probability mass moves to other responses, possibly harmful ones (likelihood displacement), especially with near-identical pairs. I would check generations, add an SFT term on the chosen answer (Llama 3 used 0.2), mask shared tokens, filter near-duplicate pairs, and lower the learning rate or stop earlier.

**Common weak answer.** "The accuracy is 100%, so it is working." Accuracy counts positive margins; it says nothing about what the model now generates.

**Follow-up.** What else do you log? The mean generated length and the KL to the reference, since neither is in the loss.
</details>

<details><summary>Question: Your DPO model got more verbose and the judge loves it. How do you check and fix length bias?</summary>

**Model answer.** Check the data first: are chosen answers longer? The sequence log-ratio is a sum over tokens, so the margin grows with length. Then measure with a length-controlled win rate or matched-length answers, judged in both orders. Fixes: a length-matched pair subset, a length-normalized loss (SimPO's average log-probability reward, or TRL's `sigmoid_norm`), and length-balanced pairs as R1 did.

**Common weak answer.** "Add a length penalty at generation time." It hides the symptom and leaves a model that learned the wrong preference.

**Follow-up.** Is it only DPO's problem? No. Singhal et al. found RLHF reward gains were largely length, with a purely length-based reward reproducing most of the improvement, and located the bias mostly in the reward models.
</details>

<details><summary>Question: How do you train and evaluate a reward model?</summary>

**Model answer.** A transformer with a scalar head, trained on the Bradley-Terry loss; all pairs from one prompt go in one batch element to avoid overfitting; the scale means nothing without an anchor. Evaluate with pairwise accuracy on held-out pairs (RewardBench-style), compared with the label-agreement ceiling and an "always pick the longer answer" baseline; per-slice accuracy; and the correlation of the score gap with the length gap. Then check whether optimizing against it keeps improving a held-out gold measure, which is where over-optimization shows.

**Common weak answer.** "Report accuracy." One number cannot show length bias, because held-out labels often carry the same bias.

**Follow-up.** How high should accuracy be? Not far above labeler agreement (72.6% for InstructGPT's trained labelers); much higher suggests leakage or an easy set.
</details>

<details><summary>Question: Offline DPO or an online method for this project?</summary>

**Model answer.** It depends on where the pairs came from and where the target lies. Offline DPO is cheap and works when the pairs come from near the starting model and preferred answers are already plausible under it. If the data is stale or the best answers are unlikely under the reference, on-policy sampling and a negative gradient help (Tajwar et al.), and iterative DPO or PPO reduces the shift Xu et al. describe. With a verifier, an online method is the next step (lecture 7). I would start with DPO plus an SFT term, read the log, and go online only if generations show the gap. Llama 3 chose DPO at scale for compute and instruction following, with the latest batches of data.

**Common weak answer.** "DPO is simpler, so DPO," or "PPO is the real RLHF." Both skip the data question, and the evidence is setup-specific.

**Follow-up.** Which loss variant fixes what? IPO addresses overfitting to deterministic preferences; KTO needs only binary labels; ORPO merges SFT and preference learning; SimPO drops the reference model and normalizes by length.
</details>


## Check yourself

<details><summary>A labeler ranks 6 answers to one prompt. How many pairwise comparisons does that give, and how does InstructGPT batch them?</summary>$\binom{6}{2} = 15$ pairs. All 15 from one prompt go in a single batch element, so each answer is scored once. Shuffling the pairs separately made the model overfit after one pass, because each answer appears in five pairs.</details>

<details><summary>Why does subtracting a baseline from the reward leave the policy gradient unbiased?</summary>The extra term is the baseline times the expected gradient of the log-probability, $\sum_y\pi(y)\nabla\ln\pi(y) = \nabla\sum_y\pi(y) = \nabla 1 = 0$. That holds only if the baseline does not depend on the sampled answer.</details>

<details><summary>In PPO with $\varepsilon = 0.2$, a token has advantage $-1$ and ratio 1.3. Is there a gradient?</summary>Yes. For a negative advantage the objective keeps the unclipped term when the ratio is above $1+\varepsilon$, because the move made the objective worse. The gradient pushes the ratio back down. With a positive advantage at the same ratio the gradient is zero.</details>

<details><summary>In the DPO pair example, why is the gradient weight larger when the model ranks the pair wrongly?</summary>The weight is $\sigma(-\text{margin})$. A negative margin means the current model prefers the rejected answer, which pushes the weight above 0.5 (0.574 in the example). A large positive margin pushes it toward 0, so already-correct pairs stop contributing.</details>

<details><summary>During DPO, `rewards/margins` rises while `rewards/chosen` goes negative. What does that mean?</summary>The model is making the rejected answer less likely faster than it is making the chosen one less likely. The loss is satisfied, but the chosen answer is becoming less probable and its mass may be moving to other responses (likelihood displacement). Check generations and consider an SFT term, shared-token masking, pair filtering or a lower learning rate.</details>

## References
