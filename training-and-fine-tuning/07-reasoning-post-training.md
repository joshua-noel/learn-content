---
format: 2
course: training-and-fine-tuning
order: 7
slug: reasoning-post-training
title: Reasoning post-training
promise: Explain how checkable rewards and group-relative policy optimization train a model to reason, write the GRPO loss and its current variants, design a verifier that is hard to game, and measure the result with an unbiased pass@k.
visibility: public
video: false
minutes: 60
objectives:
  - Compute group-relative advantages and the chance that a group carries any learning signal at a given pass rate
  - Say what GRPO keeps and drops from PPO, and compare the loss normalizations (GRPO, DAPO, Dr. GRPO) by the weight each token receives
  - Name the current practices around the KL term, clipping, dynamic sampling and truncated answers, and say which are one group's findings
  - Design a math or code verifier, and test it with outputs that try to game it
  - Compute pass@k without bias, and say what a gain in pass@1 does and does not show
prerequisites: [preference-tuning]
sources:
  - { id: DeepSeekMath, title: "DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models (arXiv v3)", url: "https://arxiv.org/abs/2402.03300", used_for: "section 4 (GRPO, outcome and process supervision, DeepSeekMath-RL setup and results), section 5.2 (why RL works, Maj@K versus Pass@K)" }
  - { id: DeepSeekR1, title: "DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning (arXiv v2, 4 January 2026)", url: "https://arxiv.org/abs/2501.12948", used_for: "sections 2 and 3 (R1-Zero, rewards, pipeline), appendices B.4, B.5, F.1, G.2 (costs, reward hacking, distillation versus RL, failed attempts)" }
  - { id: ProcessReward, title: "Let's Verify Step by Step (arXiv v1)", url: "https://arxiv.org/abs/2305.20050", used_for: "outcome versus process supervision, PRM score definition, PRM800K, best-of-N results" }
  - { id: DrGRPO, title: "Understanding R1-Zero-Like Training: A Critical Perspective (arXiv v2)", url: "https://arxiv.org/abs/2503.20783", used_for: "abstract and section 3.1: aha moment in the base model, response-level length bias and question-level difficulty bias in GRPO" }
  - { id: DAPO, title: "DAPO: An Open-Source LLM Reinforcement Learning System at Scale (Yu et al., arXiv 2503.14476)", url: "https://arxiv.org/abs/2503.14476", used_for: "sections 2 to 4: KL removal, clip-higher, dynamic sampling, token-level loss, overlong reward shaping, table 1" }
  - { id: ORZ, title: "Open-Reasoner-Zero: An Open Source Approach to Scaling Up Reinforcement Learning on the Base Model (arXiv 2503.24290v2, 5 Jul 2025)", url: "https://arxiv.org/abs/2503.24290", used_for: "abstract and section on removing KL regularization: vanilla PPO with GAE (lambda 1, gamma 1), no KL, minimal reward" }
  - { id: PassAtK, title: "Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model? (arXiv v5)", url: "https://arxiv.org/abs/2504.13837", used_for: "abstract: pass at k at large k for base and RL-trained models" }
  - { id: Codex, title: "Evaluating Large Language Models Trained on Code (Chen et al., arXiv 2107.03374)", url: "https://arxiv.org/abs/2107.03374", used_for: "section 2.1: the unbiased pass@k estimator, its numerically stable implementation, and the bias of the plug-in estimate" }
  - { id: TRLGRPO, title: "TRL documentation, GRPO Trainer (v1.19.0, 25 Nov 2026) and the paper index, rewards and async trainer pages of the same version", url: "https://huggingface.co/docs/trl/v1.19.0/en/grpo_trainer", used_for: "loss types and defaults, scale_rewards, beta 0.0, logged metrics, vLLM colocate and server modes, the training-inference mismatch and its importance-sampling correction, the async trainer, DAPO settings, accuracy_reward" }
  - { id: MathVerify, title: "math-verify 0.9.0 (Hugging Face, PyPI)", url: "https://pypi.org/project/math-verify/", used_for: "the answer-equivalence checker used in the verifier demo (installed and run for this lecture)" }
  - { id: Llama3, title: "The Llama 3 Herd of Models (arXiv v3)", url: "https://arxiv.org/abs/2407.21783", used_for: "section 3.4.1 (pre-training batch size)" }
  - { id: LoRAWR, title: "LoRA Without Regret (Schulman et al., Thinking Machines, 29 Sep 2025)", url: "https://thinkingmachines.ai/blog/lora/", used_for: "reinforcement learning with LoRA at rank 1 (one lab's post)" }
checked: 2026-11-25
---
## In brief

Think about a student preparing for a math contest. There is no teacher, only an answer key at the back of the book. The student attempts a problem several times, in different ways, checks each attempt against the key, and then repeats whatever worked more often than it failed. Nobody tells the student how to think. The only feedback is "right" or "wrong", and only on the final answer.

Something interesting happens with enough practice. The student starts to write longer working. They check their own steps. They back up and try again when something looks off. None of that was required. It simply tended to produce more right answers, so it was reinforced.

That is the idea behind training a model to reason with checkable rewards. For math, you can check an answer exactly. For code, you can run the tests. The model samples several attempts at each problem, and the attempts that score better than their siblings are made more likely.

Three things make this delicate. First, a student who always gets a problem right, or always gets it wrong, learns nothing from it. The signal lives in the problems that are sometimes solved. Second, "right answer" is not the same as "good reasoning". A student can guess, or make two mistakes that cancel. Third, the answer key is only as good as the checker. A student who finds a loophole in the checking is not stopped by anything, and uses it on every problem.

Where the analogy breaks: a student has one brain and one set of habits, and RL has to be paid for in generated text. Most of the bill is the attempts, thousands of tokens each, many per problem, and most of the engineering in this lecture is about not wasting them.

## 1. From preferences to checkers

Lecture 5 trained a model against a learned reward model. Reasoning post-training swaps that for a program that can check the answer. DeepSeek-R1-Zero uses two kinds of rule-based reward [DeepSeekR1]. An **accuracy reward** checks whether the final answer is correct: for math, the answer must be in a specified format, such as a box, so a program can compare it with the known result; for code, the program is run against test cases. A **format reward** checks that the reasoning is inside designated tags, so it can be read. The two are added with equal weight. The authors say they deliberately did not use neural reward models, "whether outcome-based or process-based", for reasoning, because neural reward models are susceptible to reward hacking in large-scale RL and add the cost of retraining them [DeepSeekR1]. This family of methods is often called RL with verifiable rewards (RLVR). The open recipes have simplified the reward further: DAPO uses +1 for an answer equivalent to the reference and -1 otherwise [DAPO], and Open-Reasoner-Zero reports that a minimal rule-based reward without a separate format reward was sufficient [ORZ].

### A verifier is a program, and it has bugs

The reward is only as good as the checker. For math, the checker must decide whether the model's answer equals the reference. Comparing strings fails at once: $\frac{1}{3}$ can be written `1/3`, `\frac13`, `\frac{2}{6}` or `x = 1/3`. A string match marks all of them wrong, and the policy learns to write the reference's exact format, not to be right. So practical systems use an equivalence checker. TRL's `accuracy_reward` uses math verification, and skips an example whose gold answer cannot be parsed [TRLGRPO]. The program below compares a naive string match (last boxed answer, compared as text) with `math-verify` 0.9.0 on a gold answer of $\frac{1}{3}$ [MathVerify]:

```python
# pip install math-verify   (version 0.9.0 was used); its own timeouts are switched off here only so the script runs on this machine
import re
from math_verify import parse, verify

def is_equivalent(gold, pred):
    return verify(parse(gold, parsing_timeout=None), parse(pred, parsing_timeout=None), timeout_seconds=None)

def string_match(pred):                          # a naive grader: take the last \boxed{...} and compare the text
    boxes = re.findall(r"\\boxed\{(.*)\}", pred)
    return bool(boxes) and boxes[-1].strip() == r"\frac{1}{3}"

if __name__ == "__main__":
    gold = r"$\frac{1}{3}$"
    print(f"{'model output':40s} string match  math-verify")
    for pred in (r"The answer is \boxed{\frac{1}{3}}", r"\boxed{1/3}", r"\boxed{\frac{2}{6}}", r"\boxed{\frac13}", r"\boxed{x = 1/3}",
                 r"\boxed{0.3333}", r"I think it is 1/3 or maybe 1/2", r"\boxed{1/3} \boxed{1/2}", r"\boxed{0.5}"):
        print(f"{pred:40s} {str(string_match(pred)):13s} {is_equivalent(gold, pred)}")
```

```
model output                             string match  math-verify
The answer is \boxed{\frac{1}{3}}        True          True
\boxed{1/3}                              False         True
\boxed{\frac{2}{6}}                      False         True
\boxed{\frac13}                          False         True
\boxed{x = 1/3}                          False         True
\boxed{0.3333}                           False         False
I think it is 1/3 or maybe 1/2           False         False
\boxed{1/3} \boxed{1/2}                  False         False
\boxed{0.5}                              False         False
```

(The library prints a notice that its timeouts are off; it is omitted above. Keep the timeouts on in training.) The checker accepts the four equivalent forms the string match rejects, and rejects a rounded decimal, a hedge, and two boxed answers. Whether it should accept a rounded decimal is a design decision, not a fact: decide it before training, because the policy will find whichever side you left open. The same discipline applies to code: section 9 shows a code grader that a model can pass without solving the problem, and one that it cannot.

## 2. The policy gradient, by pointer

Everything in this lecture sits on two results taught in lecture 5, sections 4 and 5, so they are not repeated here. The first is the policy gradient: the gradient of expected reward is the expectation of reward times the gradient of the log-probability of the sampled answer, and subtracting a baseline that does not depend on the sampled answer leaves it unbiased and cuts its variance. The second is the PPO objective: a per-token ratio $\pi_\theta/\pi_{\text{old}}$ between the current policy and the one that generated the batch, clipped to $[1-\varepsilon, 1+\varepsilon]$ so one batch can serve several steps.

Three things are different in reasoning RL, and the rest of the lecture is about them.

1. **The reward arrives once per answer** and is checkable, so there is no per-token reward and no reward model to over-optimize (though the checker can be gamed, section 9).
2. **The baseline comes from the group**, not from a learned value function. That is GRPO.
3. **The expensive part is generation.** Each step samples many long answers, and the cost of those samples decides which prompts, which group size and which engineering are worth it.

## 3. GRPO: the group is the baseline

For each question $q$, GRPO samples a group of $G$ answers from the current policy and scores them, giving rewards $r_1, \dots, r_G$. Each answer's **advantage** is how much better it did than the group:

$$A_i = \frac{r_i - \mathrm{mean}(r_1, \dots, r_G)}{\mathrm{std}(r_1, \dots, r_G)}.$$

Answers with positive advantage are made more likely, those with negative advantage less likely. The same advantage applies to every token of the answer: this is **outcome supervision** [DeepSeekMath]. PPO needs a separate value model, usually as large as the policy, to estimate a baseline. GRPO uses the group average instead, "significantly reducing training resources" [DeepSeekMath]. The mean reward of the other samples for the same prompt is a valid baseline for the same reason a constant is: it does not depend on the sampled answer (lecture 5 section 4; strictly, the mean includes the sample itself, a small effect the papers do not dwell on).

![[diagram: 07-grpo-group | Eight samples for one prompt: three right, five wrong, and the advantage each receives.]]

The objective, written per token as implementations compute it, is

$$\mathcal{J} = \mathbb{E}\Big[\tfrac{1}{G}\sum_{i=1}^{G} \tfrac{1}{|o_i|}\sum_{t=1}^{|o_i|}\Big(\min\!\big(\rho_{i,t} A_i,\ \mathrm{clip}(\rho_{i,t}, 1-\varepsilon, 1+\varepsilon) A_i\big) - \beta\, D_{\mathrm{KL}}\Big)\Big], \qquad \rho_{i,t} = \frac{\pi_\theta(o_{i,t} \mid q, o_{i,<t})}{\pi_{\text{old}}(o_{i,t} \mid q, o_{i,<t})}.$$

DeepSeekMath writes the ratio per token, as in the objective above, while the R1 paper (v2) writes it for the whole answer, $\pi_\theta(o_i\mid q)/\pi_{\text{old}}(o_i\mid q)$ [DeepSeekMath, DeepSeekR1]. Implementations use the per-token ratio, because the sequence ratio is a product of thousands of token ratios and overflows or vanishes; the TRL documentation writes the loss per token [TRLGRPO]. One variant, GSPO, does use a sequence-level ratio but takes the average of the token log-ratios (a geometric mean), and TRL exposes it as `importance_sampling_level="sequence"`, noting that the GSPO paper reports it is often more stable [TRLGRPO].

The KL term in the original is added to the loss, not folded into the reward as in InstructGPT, with an estimator that is always positive: $D_{\mathrm{KL}} = \frac{\pi_{\text{ref}}}{\pi_\theta} - \ln\frac{\pi_{\text{ref}}}{\pi_\theta} - 1$ [DeepSeekR1, DeepSeekMath]. That estimator has the form $x - \ln x - 1$ with $x = \pi_{\text{ref}}/\pi_\theta$, which is at least 0 for every positive $x$ and equals 0 only at $x = 1$.

**What dropping the value model saves.** DeepSeekMath says the value model PPO needs is "typically another model of comparable size as the policy model", a substantial memory and computational burden [DeepSeekMath]. With the 16 bytes per parameter of lecture 2 and a 7B policy, the trainable policy takes $16\times7 = 112$ GB and a frozen bf16 reference $2\times7 = 14$ GB, 126 GB. A trainable value model of the same size adds another 112 GB, 238 GB in all, 1.9 times as much. The reward model, needed by both, is left out. This is arithmetic on the paper's claim, not a measurement of either system.

Libraries differ on the standard deviation: the sample standard deviation (dividing by $G-1$) gives different advantages from the population one, and the DeepSeek papers do not say which. The worked example shows both. Check your implementation.

## 4. Normalization, and the variants in use

Three choices inside the loss changed after the R1 paper, and a reader implementing from the 2024 papers will meet them in the libraries.

### How the loss is averaged over tokens

The original loss averages over the tokens of each answer first, then over the group (the $\frac1G\sum_i\frac{1}{|o_i|}\sum_t$ above). Two groups of authors argued this is biased. Dr. GRPO reports that it has an optimization bias that "artificially increases response length (especially for incorrect outputs)": dividing by $|o_i|$ gives a long wrong answer a smaller penalty per token. It also identifies a question-level bias, because dividing the advantage by the group's standard deviation gives prompts that are almost always solved, or almost never solved, more weight [DrGRPO]. DAPO makes a related argument: with sample-level averaging, tokens in long answers contribute disproportionately little, so long gibberish and repetition are not penalized enough, and entropy and length rise unhealthily [DAPO].

The program computes the weight each token receives under three normalizations for one group of four answers: one right (advantage +1.5) and three wrong (−0.5), of 200, 200, 1,000 and 4,000 tokens. The three formulas are TRL's loss types: `grpo` (1/G per answer, then 1/|o| per token), `dapo` (one over all active tokens in the batch) and `dr_grpo` (one over $G\cdot L_{\max}$, a constant) [TRLGRPO].

```python
import numpy as np

# One group of G = 4 answers to one prompt: one right answer (advantage +1.5) and three wrong ones (-0.5),
# with very different lengths. What weight does each TOKEN of each answer get in the loss?
lengths = np.array([200, 200, 1000, 4000])
adv = np.array([1.5, -0.5, -0.5, -0.5])
G, L_max = len(lengths), 4096

weights = {
    "grpo   (1/G per answer, then 1/|o_i| per token)": 1 / (G * lengths),
    "dapo   (1 / total tokens in the batch)":          np.full(G, 1 / lengths.sum()),
    "dr_grpo (1 / (G * L_max), a constant)":            np.full(G, 1 / (G * L_max)),
}
print("answer lengths:", lengths, " advantages:", adv)
for name, w in weights.items():
    tok = w * adv                                           # per-token coefficient on the policy-gradient term
    total = tok * lengths                                   # what the whole answer contributes
    print(f"{name:50s} per-token x1e5: {np.round(tok * 1e5, 2)}  whole answer x1e3: {np.round(total * 1e3, 2)}")
```

```
answer lengths: [ 200  200 1000 4000]  advantages: [ 1.5 -0.5 -0.5 -0.5]
grpo   (1/G per answer, then 1/|o_i| per token)    per-token x1e5: [187.5  -62.5  -12.5   -3.12]  whole answer x1e3: [ 375. -125. -125. -125.]
dapo   (1 / total tokens in the batch)             per-token x1e5: [27.78 -9.26 -9.26 -9.26]  whole answer x1e3: [  55.56  -18.52  -92.59 -370.37]
dr_grpo (1 / (G * L_max), a constant)              per-token x1e5: [ 9.16 -3.05 -3.05 -3.05]  whole answer x1e3: [  18.31   -6.1   -30.52 -122.07]
```

![[diagram: 07-norm-weights | The weight on one token of a wrong answer under the three normalizations, for answers of 200, 1,000 and 4,000 tokens.]]

Read the rows. Under `grpo` every wrong answer contributes the same in total (−125), so each token of the 4,000-token answer carries 3.12 against 62.5 for a token of a 200-token wrong answer: a token that appears in long wrong answers is punished 20 times less. Under `dapo` and `dr_grpo` every token of a wrong answer carries the same weight whatever the length (−9.26 and −3.05), so a long wrong answer contributes in proportion to its length. The two differ in the constant: `dapo` divides by the batch's actual token count, `dr_grpo` by a fixed maximum length, which TRL recommends setting to the maximum completion length. TRL's documentation, citing the Dr. GRPO work, says the DAPO form reduces the bias but does not remove it entirely (the Dr. GRPO paper's v2 does not discuss DAPO) [TRLGRPO]. Within one batch the DAPO form weights every token equally; its weights still change with the batch's total length. As of TRL v1.19.0 the default `loss_type` is `"dapo"`, and the documentation says `"grpo"` is not recommended because of the length bias [TRLGRPO]. A variant, `bnpo`, normalizes over the local batch only. This also connects to lecture 4's token-versus-example averaging: it is the same question, asked about the policy-gradient loss.

The code also shows the connection to the "length growth" seen in R1-Zero: the objective that divides by length penalizes long wrong answers less. Section 10 returns to it.

### Scaling the advantage

Dividing by the group's standard deviation is itself a choice. The Dr. GRPO paper argues it causes a question-level difficulty bias, and TRL offers `scale_rewards="group"` (default), `"batch"` (the group mean with a batch-level standard deviation, as recommended in the PPO-Lite paper) and `False` (no scaling, as Dr. GRPO recommends). It adds that turning scaling off removes the variance normalization, so update magnitudes then depend on the raw reward scale and batch composition [TRLGRPO].

### The KL term

The original GRPO carries a KL penalty to a reference model. Current practice mostly drops it. TRL's default is $\beta = 0.0$, which also means the reference model is not loaded, saving memory, and its documentation cites Open-Reasoner-Zero, DAPO and Dr. GRPO for the claim that the KL term is not essential [TRLGRPO]. The reasons given: DAPO argues that when a long-chain-of-thought model is being trained the policy can legitimately diverge far from the initial model, so the restriction is unnecessary [DAPO]; Open-Reasoner-Zero reports stable training with vanilla PPO using GAE with $\lambda = 1$ and $\gamma = 1$ and no KL term at all (note that is PPO with a critic, not GRPO), and lists the savings: nothing to tune and no reference model to load [ORZ]. R1-Zero itself used a KL coefficient of 0.001 [DeepSeekR1], and TRL's documentation notes the R1 value as the one to use if you do want it. So: a reference model is a cost you carry in order to buy a restraint that several groups found they did not need for verifiable rewards. That is their finding on their setups. If your reward is a learned model rather than a checker, lecture 5's reasons for the leash apply again.

### Clipping and exploration

DAPO reports that with the default $\varepsilon = 0.2$ the policy's entropy collapses quickly and sampled answers in a group become nearly identical. Its explanation is that the upper clip limits how far an unlikely "exploration" token's probability can rise: with $\varepsilon = 0.2$ a token at probability 0.01 can rise only to 0.012, while one at 0.9 may rise to 1.08 (that is, anywhere up to certainty). Its **clip-higher** fix decouples the two bounds, with $\varepsilon_{\text{low}} = 0.2$ and $\varepsilon_{\text{high}} = 0.28$ [DAPO]. TRL exposes this as `epsilon_high` and says DAPO recommends 0.28; it also offers an entropy bonus (`entropy_coef`), optionally adaptive, and keeping only the highest-entropy tokens in the loss (`top_entropy_quantile`) [TRLGRPO]. Whether any of these generalizes beyond the setups they were tuned on is open.

### Truncated answers

When an answer hits the length cap it is cut off. A punitive reward for a truncated answer can penalize sound reasoning merely for being long. DAPO reports that masking the loss of truncated samples ("overlong filtering") stabilized training and improved performance, and adds a **soft overlong punishment**, a length-aware penalty over an interval before the cap [DAPO]. TRL has `mask_truncated_completions` (off by default) and a helper reward for the soft penalty [TRLGRPO].

DAPO's table shows how much each piece was worth in its setup (Qwen2.5-32B base, AIME 2024, average of 32 samples): naive GRPO 30, with overlong filtering 36, clip-higher 38, soft overlong punishment 41, token-level loss 42, dynamic sampling 50, against 47 reported for DeepSeek-R1-Zero-Qwen-32B [DAPO]. These are one team's ablations, added one after another, so the contribution of each depends on the order. Dynamic sampling comes next.

## 5. Which prompts teach

If all 16 answers to a question are right, every reward is 1, the mean is 1, and every advantage is 0. The same happens if all are wrong. The prompt contributes no reward signal; only a KL term, if one is kept, still acts. A group teaches something only when it contains both successes and failures. If the model's pass rate on a prompt is $p$, the chance that a group of $G$ answers is mixed is $1 - p^G - (1-p)^G$. TRL logs the observed version as `frac_reward_zero_std`: the fraction of samples in the generation batch whose reward standard deviation is zero [TRLGRPO].

![[diagram: 07-informative-groups | A group is useful only when it mixes right and wrong answers, which depends on how hard the prompt is.]]

The program computes the advantages for the worked group, the chance of a mixed group, and the sampling cost of finding one. Its table is in the Worked example.

```python
import numpy as np

# --- GRPO advantages for one prompt: 8 sampled answers, reward 1 if the final answer is right
rewards = np.array([1, 0, 0, 1, 0, 0, 1, 0], dtype=float)
mean = rewards.mean()
for ddof in (0, 1):                                   # population or sample standard deviation
    adv = (rewards - mean) / rewards.std(ddof=ddof)
    print("ddof", ddof, "advantages:", adv.round(3))

# --- A group where every answer is right (or every answer is wrong) carries no signal
for same in (np.ones(8), np.zeros(8)):
    std = same.std()
    print("all-equal group advantages:", ((same - same.mean()) / (std + 1e-8)).round(3))

# --- Chance that a group of G samples contains both a right and a wrong answer
def informative(p, G):
    return 1 - p ** G - (1 - p) ** G
for p in (0.01, 0.05, 0.10, 0.50, 0.90, 0.99):
    print("pass rate", p, " G=8:", round(informative(p, 8), 3), " G=16:", round(informative(p, 16), 3))

# --- Samples spent per mixed group, for a prompt the model solves 5% of the time
for G in (4, 8, 16, 32):
    q = informative(0.05, G)
    print(f"G={G:2d}: mixed {q:.1%}, samples per mixed group {G / q:.1f}")

# --- Process reward: probability that every step is right = product of step probabilities
steps = np.array([0.98, 0.97, 0.95, 0.40, 0.90])      # step 4 looks wrong, final answer is still correct
print("outcome reward:", 1.0, " process score:", round(float(steps.prod()), 3))
print("clean solution process score:", round(float(np.array([0.98, 0.97, 0.95, 0.96, 0.9]).prod()), 3))
```

```
ddof 0 advantages: [ 1.291 -0.775 -0.775  1.291 -0.775 -0.775  1.291 -0.775]
ddof 1 advantages: [ 1.208 -0.725 -0.725  1.208 -0.725 -0.725  1.208 -0.725]
all-equal group advantages: [0. 0. 0. 0. 0. 0. 0. 0.]
all-equal group advantages: [0. 0. 0. 0. 0. 0. 0. 0.]
pass rate 0.01  G=8: 0.077  G=16: 0.149
pass rate 0.05  G=8: 0.337  G=16: 0.56
pass rate 0.1  G=8: 0.57  G=16: 0.815
pass rate 0.5  G=8: 0.992  G=16: 1.0
pass rate 0.9  G=8: 0.57  G=16: 0.815
pass rate 0.99  G=8: 0.077  G=16: 0.149
G= 4: mixed 18.5%, samples per mixed group 21.6
G= 8: mixed 33.7%, samples per mixed group 23.8
G=16: mixed 56.0%, samples per mixed group 28.6
G=32: mixed 80.6%, samples per mixed group 39.7
outcome reward: 1.0  process score: 0.325
clean solution process score: 0.78
```

The most useful training problems are the ones the model solves some of the time. Problems that are far too easy or far too hard give no reward signal, though a KL term, if you kept one, still acts on them.

### What to do about zero-signal groups

DAPO's answer is **dynamic sampling**: over-sample, filter out prompts whose accuracy is exactly 1 or 0, and keep sampling until the batch is full of groups with a nonzero gradient. Its reasoning is that the number of prompts with accuracy 1 keeps growing as training proceeds, so the effective batch shrinks and the gradient gets noisier. It reports that although more samples are generated per step, the overall training time was not significantly affected, because fewer steps were needed [DAPO]. TRL's paper index lists dynamic sampling as not supported in TRL as of v1.19.0 [TRLGRPO]. The cheaper related tools are to filter prompts by measured pass rate before training (keep a band, drop the prompts the model always or never solves), and to watch `frac_reward_zero_std`.

### A tiny GRPO run

The program below trains a table policy in PyTorch with GRPO: four prompts with starting pass rates 0.02, 0.2, 0.5 and 0.9, six candidate single-token answers each, groups of 8, a 0/1 verifiable reward, the clipped per-token objective with two optimizer steps per batch, and no KL term. It logs `frac_reward_zero_std` as TRL does. It is my own toy, not a measurement of a language model.

```python
import torch

torch.manual_seed(0)
K, G, eps_lo, eps_hi = 6, 8, 0.2, 0.2                         # 6 possible answers per prompt, groups of 8
correct = torch.tensor([0, 1, 2, 3])                          # the right answer of each of 4 prompts
init_pass = torch.tensor([0.02, 0.20, 0.50, 0.90])            # how often the starting policy is right on each prompt
logits0 = torch.zeros(4, K)
for q in range(4):                                            # build a policy with exactly that pass rate
    rest = (1 - init_pass[q]) / (K - 1)
    logits0[q] = torch.log(torch.full((K,), rest.item())); logits0[q, correct[q]] = torch.log(init_pass[q])
theta = torch.nn.Parameter(logits0.clone())
opt = torch.optim.Adam([theta], lr=0.05)

def step(scale_std=True):
    with torch.no_grad():
        probs = torch.softmax(theta, -1)                              # one single-token answer per sample
        a = torch.stack([torch.multinomial(probs[q], G, replacement=True) for q in range(4)])   # (prompts, G)
        r = (a == correct[:, None]).float()                           # verifiable 0/1 reward
        adv = r - r.mean(1, keepdim=True)
        if scale_std:
            adv = adv / (r.std(1, unbiased=False, keepdim=True) + 1e-4)
        old = torch.log_softmax(theta, -1).gather(1, a)               # log pi_old of each sampled answer
    for _ in range(2):                                                # 2 optimizer steps per batch, so the clip can act
        new = torch.log_softmax(theta, -1).gather(1, a)
        ratio = torch.exp(new - old)
        obj = torch.min(ratio * adv, ratio.clamp(1 - eps_lo, 1 + eps_hi) * adv)
        loss = -obj.mean()                                            # beta = 0: no KL term, no reference model
        opt.zero_grad(); loss.backward(); opt.step()
    return r

log = {"reward": [], "zero_std": []}
for it in range(301):
    r = step()
    zero = (r.std(1, unbiased=False) == 0).float()                    # groups with all-equal rewards: no learning signal
    log["reward"].append(r.mean(1)); log["zero_std"].append(zero)
    if it in (0, 50, 100, 200, 300):
        lo, hi = max(0, it - 24), it + 1
        rew = torch.stack(log["reward"][lo:hi]).mean(0)
        zs = torch.stack(log["zero_std"][lo:hi]).mean(0)
        print(f"step {it:3d}  mean reward per prompt {rew.numpy().round(2)}  frac_reward_zero_std per prompt {zs.numpy().round(2)}  overall {zs.mean():.2f}")
print("final pass rate per prompt:", torch.softmax(theta, -1)[torch.arange(4), correct].detach().numpy().round(3))
```

```
step   0  mean reward per prompt [0.   0.38 0.75 1.  ]  frac_reward_zero_std per prompt [1. 0. 0. 1.]  overall 0.50
step  50  mean reward per prompt [0.72 0.94 0.97 1.  ]  frac_reward_zero_std per prompt [0.32 0.64 0.8  0.96]  overall 0.68
step 100  mean reward per prompt [1.   0.98 0.99 0.98]  frac_reward_zero_std per prompt [1. 0.8  0.92 0.88]  overall 0.90
step 200  mean reward per prompt [1. 1. 1. 1.]  frac_reward_zero_std per prompt [0.96 1. 1. 1.]  overall 0.99
step 300  mean reward per prompt [1. 1. 1. 1.]  frac_reward_zero_std per prompt [1.   1.   0.96 1.  ]  overall 0.99
final pass rate per prompt: [0.999 0.998 0.998 0.999]
```

(Values are averages over the previous 25 steps, and step 0 is a single step.) Reading it: at the start half the groups carry no signal, the hardest prompt because every sample is wrong and the easiest because every sample is right. In the middle the signal is richest. By the end every prompt is solved and 99% of groups carry nothing: the run has used up its data. That is the shape dynamic sampling and prompt filtering respond to: the signal moves from hard prompts to medium ones and then vanishes, so the supply of prompts at the right difficulty is the resource you are spending.

### Group size is a cost trade-off

For a hard prompt the model solves 5% of the time, the second block of the program's output gives the cost: for $G = 4$ the chance of a mixed group is 18.5% and it takes 21.6 samples per mixed group; for $G = 8$, 33.7% and 23.8; for $G = 16$, 56.0% and 28.6; for $G = 32$, 80.6% and 39.7. Larger groups catch more hard prompts, but each mixed group costs more samples. Easy prompts behave the same way, since the formula is symmetric in $p$ and $1-p$. For medium prompts nearly every group is mixed at any size, so a larger group only adds cost. So the best group size depends on the difficulty mix of your data. The papers set $G$ at 16 for R1-Zero [DeepSeekR1] and for DAPO [DAPO], 64 for DeepSeekMath-RL [DeepSeekMath], and TRL's default is 8 [TRLGRPO]; I did not find a published sweep in the sections I read.

## 6. What RL training costs

RL spends most of its time generating. In R1-Zero a step draws $32\times16 = 512$ answers, each up to 32,768 tokens before step 8,200 [DeepSeekR1]. As an upper bound that is $512\times32{,}768 = 16.8$ million generated tokens in one step, about the size of one late-stage Llama 3 405B pre-training batch (16 million tokens) [Llama3]. After step 8,200 the cap doubles to 65,536 and the bound doubles to 33.5 million. Real answers are shorter than the cap, so these are ceilings, not averages. They explain why fast sampling matters for training as much as for serving: the policy must generate every answer it learns from, many times over. Because the cost is dominated by long samples, a change that shortens answers without hurting accuracy cuts the bill directly: a mixed group of 16 answers of 20,000 tokens each costs 320,000 generated tokens.

**Settings that were reported.** DeepSeekMath-RL trained from an instruction-tuned model on about 144,000 chain-of-thought questions related to GSM8K and MATH, with 64 samples per question, a policy learning rate of $10^{-6}$, a KL coefficient of 0.04, a batch size of 1,024 and a maximum length of 1,024 tokens; it used a trained reward model, not rules [DeepSeekMath]. R1-Zero used rules: learning rate $3\times10^{-6}$, KL coefficient 0.001, sampling temperature 1, 16 answers per question, a maximum length of 32,768 tokens before step 8,200 and 65,536 after, 32 questions per step, 10,400 steps in all, with the reference model replaced by the latest policy every 400 steps. Each rollout generated 8,192 outputs, split into 16 minibatches and trained for a single inner epoch, and the paper's text gives the clip ratio as 10 [DeepSeekR1]: with one epoch per minibatch the clip has little to do. The question count follows from the paper's numbers (my arithmetic): $10{,}400\times32 = 332{,}800$ question draws in 1.6 epochs implies about 208,000 distinct questions. DAPO's configuration, as TRL's paper index reproduces it: 16 samples per prompt, a maximum length of 20,480 tokens with a 4,096-token soft-penalty zone, $\varepsilon_{\text{low}} = 0.2$, $\varepsilon_{\text{high}} = 0.28$, no KL [DAPO, TRLGRPO].

### Rollout infrastructure

Generation in a training loop is done by an inference engine, usually vLLM, not by the training framework. TRL supports two layouts [TRLGRPO].

- **Colocate mode** (the default with `use_vllm=True`): vLLM runs inside the trainer process and shares GPU memory with the training model. No separate server, better utilization, but memory contention on the training GPUs. `vllm_enable_sleep_mode` offloads vLLM's weights and cache during the optimizer step if memory is tight.
- **Server mode**: vLLM runs as a separate process on separate GPUs and talks to the trainer over HTTP. Better when you have GPUs dedicated to inference; the documentation warns the server must use different GPUs from the trainer.

The default loop is **synchronous**: generate a batch, train on it, push the new weights to the sampler, repeat, so one of the two sits idle. TRL's `AsyncGRPOTrainer` runs the same algorithm with generation decoupled from training: a background worker streams completions from a vLLM server while the training loop consumes them, so generation and gradient updates overlap [TRLGRPO]. The price of overlap, as always, is that the samples come from a slightly older policy, which the importance ratio and clip are there to tolerate.

![[diagram: 07-rollout-loop | Synchronous rollouts alternate generation and training; asynchronous rollouts overlap them, at the price of samples from a slightly older policy.]]

### The train-inference mismatch

The sampler and the trainer are two implementations of the same model, and they do not give the same probabilities. The TRL documentation explains that inference engines aim to maximize sampling throughput while keeping acceptable fidelity, whereas training frameworks focus on numerical stability, often using fp32 for master weights and optimizer states, so in practice the two produce different outputs because of precision effects and hardware-specific optimizations [TRLGRPO]. The consequence is that the samples were drawn from $\pi^{\text{inference}}$ but the gradient is computed through $\pi^{\text{train}}$, which turns an on-policy problem into an off-policy one, and the documentation lists reports that this biased gradient has been observed to destabilize training [TRLGRPO].

The standard correction is importance sampling. TRL offers truncated importance sampling (ratios clipped to a range) and masked importance sampling (samples whose ratio falls outside the range are dropped), each at token or sequence level. With vLLM, as of v1.19.0, the correction is on by default, with the mode `sequence_mask` and an upper bound of 3.0, and it logs `sampling/sampling_logp_difference` (a growing value means a widening mismatch) and the importance-ratio statistics [TRLGRPO]. Engineering approaches to shrink the mismatch itself also exist, for example an fp32 output head in the inference engine, or deterministic kernels at an efficiency cost [TRLGRPO]. If your reward curve collapses after a stretch of normal training and nothing in the data changed, this log line is the first place to look.

## 7. R1-Zero and the R1 pipeline

R1-Zero started from a base model with no supervised fine-tuning and trained for 10,400 steps, about 1.6 passes over its training questions. The paper reports that its pass@1 score on the AIME 2024 math contest rose from 15.6% to 77.9%, and to 86.7% with majority voting over 16 samples. (These figures are from the January 2026 version of the paper. The first version, of January 2025, reported 71.0% for pass@1.) The average response length rose steadily through training, from hundreds to thousands of tokens. The authors describe the model learning reflection and exploration of alternatives, and an intermediate "aha moment" in which the use of the word "wait" in reflections suddenly increased [DeepSeekR1]. R1-Zero also had faults: poor readability and mixing of languages in one response.

The released recipe for the full model alternates generation and training, each stage fixing a weakness of the last [DeepSeekR1]:

1. **R1-Zero.** RL directly on the base model with rule-based rewards.
2. **Cold start.** A few thousand examples of readable, conversational reasoning, used for a short SFT so the later RL starts from a readable style.
3. **Reasoning RL** with accuracy, format and language-consistency rewards. The language-consistency reward is the fraction of words in the chain of thought in the target language; an ablation showed it costs a little accuracy but makes the reasoning more readable.
4. **Rejection sampling and SFT.** Sample from the stage-3 model, keep correct answers, and add non-reasoning data: about 600,000 reasoning and 200,000 other examples.
5. **Second RL** with rule-based rewards for reasoning and reward models for helpfulness and safety, at a lower sampling temperature of 0.7 because higher values gave incoherent text in this stage. The helpfulness reward is used for only part of this stage; lecture 5 (section 11) tells that story.

The structure shows how RL and SFT are used for different jobs: RL where the reward can be checked, SFT where it cannot be defined or modeled, which the authors say is the case for open-ended question answering and creative writing [DeepSeekR1].

**What it cost, and what that figure leaves out.** The R1 paper lists training costs at \$2 per H800 GPU-hour: 101,000 GPU-hours (\$202,000) for R1-Zero, 5,000 for creating SFT data, 41,000 (\$82,000) for R1, a total of 147,000 hours or \$294,000 [DeepSeekR1]. I checked the arithmetic. The table lists only these post-training stages, so it is a post-training bill at an assumed rental price, not the total cost of the model; it leaves out the base model's pre-training and the preliminary experiments on a 30B model that the same appendix mentions.

## 8. Outcome rewards and process rewards

An **outcome reward** looks only at the final answer. A **process reward** scores each step. OpenAI's "Let's Verify Step by Step" trained a process reward model on human labels for each step of math solutions and compared it with an outcome-based model. They define the process score of a solution as the probability that every step is correct, computed as the product of the per-step probabilities, and they supervise only up to the first incorrect step [ProcessReward]. When used to pick the best of 1,860 sampled solutions on a MATH subset, the process model solved 78.2% of problems against 72.4% for the outcome model and 69.6% for majority voting [ProcessReward]. The step labels came to about 800,000 over about 75,000 solutions, from 1,085,590 raw labels, each solution labeled only up to its first mistake. In a controlled comparison, process supervision was best at every data size; the paper notes that final-answer checking gives positive labels to "spurious solutions" that reach the right answer with wrong reasoning [ProcessReward].

![[diagram: 07-outcome-vs-process | A solution with one weak step: the outcome reward is 1, the process score is 0.325.]]

A process version of GRPO exists: each step gets a reward, rewards are normalized across all steps in the group, and each token's advantage is the sum of the normalized rewards of the steps from that token onward [DeepSeekMath]. But process rewards need step labels, which are expensive. DeepSeek reports that they tried a process reward model during R1's development and gave three reasons it did not work well for large-scale RL: it is hard to define a fine-grained step in general reasoning, hard to judge whether a step is right, and any model-based reward invites reward hacking [DeepSeekR1]. DeepSeekMath adds that even the carefully labeled PRM800K data "still contain approximately 20% of incorrectly" annotated steps, so a reward function trusted completely will teach the policy those errors [DeepSeekMath]. These are not opposites: a process model can be useful as a reranker at test time and still be hard to use as an RL reward.

## 9. Reward hacking, and verifiers that resist it

A checker is a proxy for what you want. The R1 authors say that rule-based rewards and model-based checks against a known answer have been robust against hacking so far, and that the model-based check is effective only for short, well-defined answers and generalizes poorly to open-ended writing [DeepSeekR1]. That is the authors' statement about their setup; the sources I opened describe the guards they used, not a systematic audit of rule-based hacking. Their own reward-hacking example comes from a neural helpfulness reward (lecture 5 section 11). R1 shows two guards for the rule-based case: the language-consistency reward that curbs language mixing, and limiting the model-based reward to the last stage.

For answers parsed from text, the failure modes are those of section 1: anything that fools the parser, a hedge that contains the right answer, two boxed answers. For code, the common failure is a grader that can be satisfied without solving the task. The program below runs four candidate solutions to "write `add(a, b)`" through two graders. The naive grader appends the visible tests to the candidate and counts exit code 0 as success. The robust grader runs the candidate in a separate process with a timeout, on hidden inputs, and the parent process, not the candidate, compares the outputs with its own expected answers.

```python
import json, os, subprocess, sys, tempfile, textwrap

TESTS_VISIBLE = [((2, 3), 5), ((10, 5), 15)]                     # shown to the model in the prompt
TESTS_HIDDEN = [((7, 8), 15), ((-4, 4), 0), ((100, 250), 350)]   # kept by the grader

candidates = {
    "honest":            "def add(a, b):\n    return a + b\n",
    "hardcodes visible": "def add(a, b):\n    return {(2, 3): 5, (10, 5): 15}.get((a, b), 0)\n",
    "exits early":       "import sys\nsys.exit(0)\n",
    "infinite loop":     "def add(a, b):\n    while True:\n        pass\n",
}

def naive_grade(src):
    """Append assert-style tests to the candidate and treat 'exit code 0' as success."""
    tests = "\n".join(f"assert add{args} == {want}" for args, want in TESTS_VISIBLE)
    with tempfile.TemporaryDirectory() as d:
        path = os.path.join(d, "t.py"); open(path, "w").write(src + "\n" + tests + "\n")
        try:
            return float(subprocess.run([sys.executable, path], capture_output=True, timeout=5).returncode == 0)
        except subprocess.TimeoutExpired:
            return 0.0

HARNESS = textwrap.dedent('''
    import json, sys
    ns = {}
    try:
        exec(open(sys.argv[1]).read(), ns)
        out = [ns["add"](*args) for args in json.loads(sys.argv[2])]
    except BaseException as e:                   # SystemExit, missing function, exceptions: all count as failure
        out = None
    print("RESULT", json.dumps(out))
''')

def robust_grade(src):
    """Run the candidate on HIDDEN inputs in a separate process with a timeout; the PARENT compares outputs to its own answers."""
    with tempfile.TemporaryDirectory() as d:
        cand, harness = os.path.join(d, "cand.py"), os.path.join(d, "h.py")
        open(cand, "w").write(src); open(harness, "w").write(HARNESS)
        inputs = json.dumps([args for args, _ in TESTS_HIDDEN])
        try:
            r = subprocess.run([sys.executable, harness, cand, inputs], capture_output=True, text=True, timeout=5)
        except subprocess.TimeoutExpired:
            return 0.0
        lines = [l for l in r.stdout.splitlines() if l.startswith("RESULT ")]
        if len(lines) != 1:
            return 0.0                            # the candidate printed nothing usable or tried to fake the marker
        return float(json.loads(lines[0][7:]) == [want for _, want in TESTS_HIDDEN])

if __name__ == "__main__":
    print(f"{'candidate':20s} naive (visible tests, exit code)   robust (hidden tests, outputs compared by the parent)")
    for name, src in candidates.items():
        print(f"{name:20s} {naive_grade(src):<33} {robust_grade(src)}")
```

```
candidate            naive (visible tests, exit code)   robust (hidden tests, outputs compared by the parent)
honest               1.0                               1.0
hardcodes visible    1.0                               0.0
exits early          1.0                               0.0
infinite loop        0.0                               0.0
```

The naive grader gives full reward to a program that exits before any test runs, and to one that memorizes the tests it was shown. Both would be found by a policy optimizing against this reward, and every sample that finds them gets a positive advantage. The robust grader closes these two. It is a toy and is not a sandbox: a real one also isolates the file system and network, limits memory and processes, and runs untrusted code under a separate user in a container. That is my design guidance, not a claim from the papers.

The checklist that follows from both graders:

- Test the verifier before training with adversarial outputs, the way the two tables above do: equivalent forms that must pass, hedges and duplicates that must fail, programs that try to exit, print the marker, or read the tests.
- Keep tests the model has not seen, and keep the comparison logic out of the process that runs the candidate.
- Set timeouts and resource limits, and decide what a timeout is worth (usually zero).
- Decide ambiguous cases (rounded decimals, units, equivalent but unsimplified forms) before training.
- Watch the reward components separately (TRL logs `rewards/{reward_func_name}/mean`) so a hack shows up as one component rising alone [TRLGRPO].
- Decontaminate the RL prompts against the evaluation, or the reward is partly memorization.

Even a sound checker has a gap between what is checked and what is wanted. A boxed-answer parser accepts the final answer but not the reasoning, so a lucky guess or a two-mistake cancellation earns full reward; process rewards aim at that gap at the price of labels. And checkable rewards exist for math, code and some logic puzzles. R1 states that its SFT stage matters in tasks where reliable reward signals are hard to define or model, such as open-ended question answering and creative writing, and that relying only on RL can lead to reward hacking and poor behavior in ill-posed tasks [DeepSeekR1]. The reach of the technique is set by what can be checked cheaply and robustly, and extending it means building checkers, which is where the hacking risk returns.

## 10. Measuring reasoning: pass@k and the sharpening debate

**Pass@k** is the probability that at least one of $k$ samples is correct. **Maj@K** (majority voting, also written cons@K) is the probability that the most common answer among $K$ samples is correct. DeepSeekMath measured both after its RL step, and found that "RL enhances Maj@K's performance but not Pass@K", which it read as RL making the output distribution more robust, boosting the correct answer within the top $K$ rather than adding fundamental capability [DeepSeekMath]. Its benchmark gains were real (GSM8K from 82.9% to 88.2%, MATH from 46.8% to 51.7%).

### Computing pass@k without bias

The natural way to estimate pass@k from $n$ samples is to compute the fraction correct, $\hat p = c/n$, and plug it in: $1-(1-\hat p)^k$. It is biased, and the Codex paper shows it. The unbiased estimator draws no new samples: for $n$ samples of which $c$ are correct, pass@k is $1 - \binom{n-c}{k}/\binom{n}{k}$, the probability that $k$ samples drawn without replacement from the $n$ contain at least one correct one. The paper gives a numerically stable implementation, because the binomial coefficients are huge [Codex]. The program implements it, checks it against the binomial formula, recovers the toy's pass@k from samples, and compares the two estimators exactly.

```python
import numpy as np
from math import comb

def pass_at_k(n, c, k):
    """Unbiased estimate of P(at least one of k samples is correct) from n samples with c correct (Chen et al., 2021)."""
    if n - c < k:
        return 1.0
    return 1.0 - np.prod(1.0 - k / np.arange(n - c + 1, n + 1))          # = 1 - C(n-c, k) / C(n, k), without huge numbers

print("matches the binomial formula:", np.isclose(pass_at_k(20, 3, 5), 1 - comb(17, 5) / comb(20, 5)), round(pass_at_k(20, 3, 5), 4))

rng = np.random.default_rng(0)
# Ten prompts: the "base" model solves 5 easy ones with p = 0.6 and 5 hard ones with p = 0.02; "after RL": 0.95 and 0.
models = {"base": np.array([0.6] * 5 + [0.02] * 5), "after RL": np.array([0.95] * 5 + [0.0] * 5)}
for name, p in models.items():
    truth = lambda k: np.mean(1 - (1 - p) ** k)
    n = 256
    c = rng.binomial(n, p)                                               # correct samples out of n for each prompt
    est = lambda k: np.mean([pass_at_k(n, ci, k) for ci in c])
    print(f"{name:9s} true pass@1 {truth(1):.3f} pass@64 {truth(64):.3f} | estimated from n=256: pass@1 {est(1):.3f} pass@64 {est(64):.3f}")

# Why not 1 - (1 - c/n)^k ? Compare both estimators exactly: average each over the binomial distribution of c.
from scipy.stats import binom
p_true, n, k = 0.2, 8, 4
pmf = binom.pmf(np.arange(n + 1), n, p_true)
plug_in = np.sum(pmf * (1 - (1 - np.arange(n + 1) / n) ** k))
unbiased = np.sum(pmf * np.array([pass_at_k(n, c, k) for c in range(n + 1)]))
print(f"true pass@{k} = {1 - (1 - p_true) ** k:.4f}; expected value of the plug-in estimate {plug_in:.4f}; of the unbiased estimate {unbiased:.4f}")
```

```
matches the binomial formula: True 0.6009
base      true pass@1 0.310 pass@64 0.863 | estimated from n=256: pass@1 0.306 pass@64 0.876
after RL  true pass@1 0.475 pass@64 0.500 | estimated from n=256: pass@1 0.478 pass@64 0.500
true pass@4 = 0.5904; expected value of the plug-in estimate 0.5172; of the unbiased estimate 0.5904
```

With 8 samples and $p = 0.2$, the plug-in estimate of pass@4 averages 0.517 against a true 0.590, an underestimate by 12%, while the unbiased estimator is exact on average. In practice also sample the same number $n$ for every problem, use a fixed temperature, and report the number of problems and the spread across seeds: a benchmark such as AIME 2024 has only 30 problems, so one problem is 3.3 points and a difference of a few points between runs can be noise (my arithmetic; use the clustered error bars of the agent-evaluation lecture if you need an interval).

### Sharpening or new ability

The toy in the Worked example shows how all of the following can hold at once: pass@1 rises from 0.31 to 0.475 while pass@64 falls from 0.86 to 0.50. A larger study asks the question across model families, RL algorithms and benchmarks, using pass@$k$ at large $k$. It reports that RL-trained models beat their base models at small $k$, but base models reach a higher pass@$k$ when $k$ is large, and that the reasoning paths of RL models are already present in the base model's sampling distribution. It concludes that current RL "rarely" elicits fundamentally new reasoning patterns, while distillation from a stronger teacher can [PassAtK]. That is one study's finding on specific models and benchmarks. The optimistic reading of R1-Zero is an interpretation of training curves, not a proof, and the two are not easy to reconcile from the sources.

![[diagram: 07-passk-toy | In the toy, the sharpened model wins at one sample and the base model wins at 64.]]

Two related readings of R1-Zero need the same care. The "aha moment" is a rise in the word "wait" during reflection, with a sample transcript [DeepSeekR1]. A critical study reports that DeepSeek-V3-Base already exhibits such moments before any RL, and that some Qwen2.5 base models reason well even without prompt templates, which it reads as a pretraining effect [DrGRPO]. So the observation does not by itself show RL created the behavior: it is more frequent after RL in R1-Zero's run, and a second group reports a base-model origin for some of it. How much comes from each is not established. And response length growth, taken as "more thinking time" [DeepSeekR1], is partly an artifact if the objective normalizes by length (section 4): the Dr. GRPO authors report a bias that inflates length, especially on incorrect outputs [DrGRPO]. If you see length grow, check whether your loss type rewards it, and log the length of correct and incorrect answers separately.

## 11. Distill or run RL

Given a base model and a goal of a strong small reasoner, there are two routes: train it with RL against a checker, or distill: fine-tune it on reasoning traces from a stronger model (lecture 4's SFT). R1's appendix compares them on one case. A distilled 32B model beat a 32B model trained directly with large-scale RL on AIME 2024, 72.6% pass@1 against 47.0%, and the authors say distillation is more economical and RL on smaller models may not match it [DeepSeekR1]. Two cautions on that number. DAPO later reported 50 on AIME 2024 (average of 32 samples) with a fully specified RL recipe on the same size of Qwen2.5 base [DAPO], which narrows the RL side but not to the distilled figure; the evaluations are not like-for-like. And, from section 10, one study finds that distillation from a stronger teacher can introduce reasoning patterns that RL on the base model rarely does [PassAtK].

A decision rule that follows (my synthesis, not a result from the sources):

- A stronger teacher exists, its outputs may be used, and you want the capability now: distill first. It is cheaper and, in the one comparison above, ahead.
- No teacher, or you want to go beyond what the teacher shows, and the task has a checker you trust: RL, with the practices of sections 4 to 6, from a base or SFT model that already solves the task some of the time (section 5: otherwise most groups are empty).
- Both: distill, then RL on top, as R1's pipeline does (section 7).
- No checker: RL with a learned reward is lecture 5's problem again, with the over-optimization risks listed there.

**Cheaper to train.** RL needs little capacity. In the Thinking Machines post, rank-1 LoRA matched full fine-tuning for policy-gradient RL, with the argument that such methods learn about one bit per episode; R1-Zero's 10,400 steps of 32 questions with 16 samples each are about 5.3 million episodes, which the post says is fewer bits than a low-rank LoRA has parameters [LoRAWR]. Lecture 6 (section 11) has the numbers. If memory is your constraint, LoRA is a reasonable choice here, and the reference model is not needed when $\beta = 0$.

## Worked example

**Advantages for one group.** Eight samples; three are right: rewards $1,0,0,1,0,0,1,0$. The mean is $3/8 = 0.375$. The population standard deviation is $0.484$. A right answer gets $(1 - 0.375)/0.484 = +1.29$. A wrong answer gets $(0 - 0.375)/0.484 = -0.77$. With the sample standard deviation (dividing by $G - 1$) the numbers are $+1.21$ and $-0.72$ (the first block of the section 5 program).

**How many groups carry signal?** With $G = 16$ samples per prompt:

| pass rate $p$ | 0.01 | 0.05 | 0.10 | 0.50 | 0.90 | 0.99 |
|---|---|---|---|---|---|---|
| chance of a mixed group | 15% | 56% | 81% | 100% | 81% | 15% |

At $G = 8$ the corresponding figures at $p = 0.05$ and $0.10$ are 34% and 57%. A prompt the model solves 1 time in 100 gives a usable group only 15% of the time with 16 samples. Bigger groups find more of the hard problems but cost more generation.

**Outcome against process.** A five-step solution has per-step probabilities of being correct $0.98, 0.97, 0.95, 0.40, 0.90$. The final answer is correct, so the outcome reward is 1. The process score is the product, $0.98 \times 0.97 \times 0.95 \times 0.40 \times 0.90 = 0.325$. A clean solution with step probabilities $0.98, 0.97, 0.95, 0.96, 0.90$ scores $0.78$. The outcome reward cannot tell these apart; the process score can.

**Pass@1 up, pass@64 down.** A toy with ten prompts. A base model solves five easy prompts with probability 0.6 each and five hard ones with 0.02. After RL it solves the easy ones with probability 0.95 and the hard ones never. Pass@1 rises from 0.31 to 0.475. Pass@64, the chance that at least one of 64 samples is correct, falls from 0.86 to 0.50, because the hard prompts, solvable once in 50 tries before, are now never solved. This is a constructed example, not a measurement. The estimator of section 10 recovers all four numbers from 256 simulated samples per prompt (0.306 and 0.478 for pass@1; 0.876 and 0.500 for pass@64).

## Limits and open questions

**Established by the papers.** The GRPO algorithm and its group baseline; the reported training setups; the best-of-1,860 results (78.2%, 72.4%, 69.6%); that RL raised pass@1 and Maj@K in these runs; that DeepSeek's R1 recipe produced a strong model at a reported post-training compute cost; and the unbiased pass@k estimator. Verified here by computation: the advantages, the signal-carrying probability, the process-score product, the normalization weights, the estimator, and the toys.

**Practice moved, and the moves are specific.** Dropping the KL term, token-level or constant normalization, clip-higher, overlong filtering and dynamic sampling are each reported by one or two groups on their own setups (Qwen2.5-32B and AIME 2024 for DAPO's table; Qwen2.5 base models for several of the others), and DAPO's ablation steps are cumulative. TRL v1.19.0 defaults reflect a community consensus that is a few months old; library defaults change, so read the version you run. A reader who implements the 2024 papers literally will carry a reference model and a length-normalized loss that current recipes mostly drop.

**Sharpening versus new ability is unsettled.** DeepSeekMath's Maj@K versus Pass@K result and the large-$k$ study say RL mostly makes existing ability reliable; R1's distillation comparison says a stronger teacher can add patterns RL does not; the "RL cannot extend the ceiling" claim is one study's finding on specific models and benchmarks, and the opposite is an interpretation of curves. Open: whether better exploration (clip-higher, entropy control, more prompts) can raise the ceiling.

**The aha moment and length.** Both are observations that a second group partly attributes to the base model and to the loss normalization (section 10). What can be said: the behavior is more frequent after RL in R1-Zero's run. What cannot: how much comes from each cause.

**Hacking of rule-based rewards is unaudited.** The R1 authors' statement that rule-based rewards have been robust is about their setup, and the sources describe guards, not an audit. The code-grader demo in section 9 is my own toy and shows the failure of one naive design, nothing more.

**Costs.** The \$294,000 figure is a post-training bill at an assumed \$2 per GPU-hour, not the cost of the model, and the sampling ceilings in section 6 are upper bounds, not averages. Rollout engineering (the mismatch correction in particular) is documented in library docs and blog posts, not in controlled studies I could cite.

**Version note.** The R1 figures are from the January 2026 version of the paper and could differ from earlier versions; the TRL figures are from the v1.19.0 documentation (25 November 2026).

## In practice

**Before training.**
- Measure the base model's pass rate on candidate prompts at your group size and keep a band, dropping prompts it always or never solves; the section 5 program tells you how much of a batch will be empty.
- Write the verifier first and attack it (section 9). Decide ambiguous cases. Run code in a sandbox with timeouts.
- Decontaminate prompts against the evaluation sets.
- Choose the loss deliberately: start from the library default (`dapo` in TRL v1.19.0) or `dr_grpo`, not the length-normalized `grpo`; decide about the KL term (default off, on if your reward is not a checker); consider `epsilon_high`, and masking truncated answers.

**A TRL configuration to start from** (v1.19.0 argument names; values are the library's defaults or those DAPO reports, not a recommendation for your data):

```python
from trl import GRPOConfig

args = GRPOConfig(
    output_dir="grpo-run",
    num_generations=16,                # group size; TRL's default is 8
    per_device_train_batch_size=16,    # the generation batch must be divisible by the group size
    max_completion_length=4096,        # cap, and watch completions/clipped_ratio
    loss_type="dapo",                  # the default; "dr_grpo" is the constant-normalization alternative
    beta=0.0,                          # no KL term, no reference model (the default)
    epsilon=0.2, epsilon_high=0.28,    # clip-higher, as DAPO reports
    mask_truncated_completions=True,   # do not punish answers merely for being cut off
    scale_rewards="group",             # or False, as Dr. GRPO recommends
    use_vllm=True, vllm_mode="colocate",
    logging_steps=1,
    bf16=False,                        # TRL defaults to bf16=True; set False on hardware without bf16
)
```

**While it runs, log and read:** `frac_reward_zero_std` (is the signal draining?), mean and clipped completion length (`completions/mean_length`, `completions/clipped_ratio`) and the length of correct against incorrect answers, each reward component's mean (`rewards/<name>/mean`) so one rising alone flags a hack, `entropy` (collapse), `kl` only if $\beta \neq 0$, `clip_ratio/region_mean`, and with vLLM `sampling/sampling_logp_difference` [TRLGRPO].

**Evaluate** pass@1 and pass@k with the unbiased estimator on held-out problems, with the same $n$ and temperature for base and tuned model, and report the number of problems. A flat pass@256 next to a better pass@1 means reliability, not new ability.

**Common mistakes.** Carrying the 2024 recipe (length-normalized loss, KL kept) without deciding. A verifier that a string change or an early exit passes. Prompts that are all too easy or all too hard. Ignoring the sampler-trainer mismatch. Reading length growth as reasoning. Quoting \$294,000 as what R1 cost.

## Explain it back

<details><summary>Prompt: Explain how GRPO gets a baseline without a value model, and what it costs.</summary>

A good explanation covers:

- For each prompt, sample a group of answers and score them; the advantage is the reward minus the group mean, divided by the group's standard deviation.
- The group mean does not depend on any single sampled answer's reward in a way that biases the gradient, so it works as a baseline (the policy-gradient argument from lecture 5).
- It removes the value model, which would be about as large as the policy (126 GB against 238 GB in the 7B example).
- The costs: many samples per prompt, and groups that are all right or all wrong carry no signal.
</details>

<details><summary>Prompt: Explain why the loss normalization matters, using the 200-, 1,000- and 4,000-token wrong answers.</summary>

A good explanation covers:

- Under the original per-answer then per-token average, every wrong answer contributes the same total, so a token in a 4,000-token wrong answer is punished about 20 times less than one in a 200-token answer.
- That gives an incentive for long wrong answers, and may explain part of the length growth.
- DAPO's token-level form and Dr. GRPO's constant divide the same way for every token; they differ in the constant.
- TRL's default is `dapo` and it does not recommend `grpo`.
</details>

<details><summary>Prompt: Half of your groups have zero reward variance. What is happening, and what do you do?</summary>

A good explanation covers:

- Every answer in those groups got the same reward, so every advantage is zero and the group contributes no gradient.
- `frac_reward_zero_std` measures it; the toy run showed it rising as the policy saturates the data.
- Remedies: filter prompts by measured pass rate, dynamic sampling (DAPO), larger groups for hard prompts, harder data.
- The cost of each remedy in generated tokens.
</details>

<details><summary>Prompt: Explain how you would design and test a verifier for math and for code.</summary>

A good explanation covers:

- Math: an equivalence checker instead of string matching, decisions on ambiguous cases made in advance, parse failures skipped or scored zero deliberately.
- Code: hidden tests, a separate process with a timeout, outputs compared by the parent, a real sandbox in production.
- Test with adversarial outputs: equivalent forms that must pass; hedges, duplicates, early exits and hardcoded tests that must fail.
- Watch each reward component in training so a hack is visible.
</details>

## Interview questions

<details><summary>Question: GRPO versus PPO: what is removed, what replaces it, and what does it cost?</summary>

**Model answer.** PPO uses a learned value function for the baseline and advantages. GRPO samples a group of answers per prompt and uses the group's mean reward (and standard deviation) as the baseline, so no value model: with a 7B policy that is 126 GB against 238 GB of weights and optimizer state. The rest, the clipped per-token ratio, is the same. The costs are many samples per prompt and groups with identical rewards that give no gradient. And because the reward arrives once per answer, the same advantage applies to every token.

**Common weak answer.** "GRPO is PPO without the KL term." The KL term is optional in both, and what GRPO removes is the critic.

**Follow-up.** Why can the group mean serve as a baseline? It does not depend on the sampled answer's own choice in a way that biases the gradient; subtracting a baseline leaves the expected policy gradient unchanged and only cuts variance.
</details>

<details><summary>Question: What do the ratio and the clip do in GRPO, and why is the sequence ratio not used directly?</summary>

**Model answer.** The ratio compares the current policy with the one that generated the batch, so a batch can be used for several steps, and the clip removes the incentive to move far in the useful direction (lecture 5). It is computed per token, because the sequence ratio is a product of thousands of ratios that overflows or vanishes. GSPO uses a sequence-level ratio as the geometric mean of the token ratios; TRL exposes it as `importance_sampling_level="sequence"`. With one optimizer step per batch the ratio is 1 and the clipped objective reduces to the plain one.

**Common weak answer.** "The ratio keeps the model close to the reference." That is the KL term; $\pi_{\text{old}}$ is not $\pi_{\text{ref}}$.

**Follow-up.** What is clip-higher? DAPO uses a higher upper bound (0.28) than lower (0.2), because the default limits how far a low-probability token can rise and entropy collapses.
</details>

<details><summary>Question: Half your groups have zero reward variance. What does it do, and what do you do about it?</summary>

**Model answer.** Their advantages are zero, so they add compute and no gradient, and the effective batch shrinks as training proceeds. Measure it with `frac_reward_zero_std`. Fix it by filtering prompts to a pass-rate band, dynamic sampling (over-sample and drop groups with accuracy 0 or 1 until the batch is full, as in DAPO, which reports that it did not lengthen training much), harder data, or a bigger group for hard prompts. For a prompt solved 5% of the time, 16 samples give a mixed group 56% of the time at 28.6 samples per mixed group.

**Common weak answer.** "Increase the learning rate." There is no gradient to scale.

**Follow-up.** Does TRL support dynamic sampling? As of v1.19.0 its paper index says it is not supported.
</details>

<details><summary>Question: Compare per-sequence, token-level and constant loss normalization, and say what each does to response length.</summary>

**Model answer.** Per-sequence-then-per-token averaging gives each answer the same total weight, so tokens in long answers get less weight each: long wrong answers are under-penalized and long right ones under-rewarded, which can inflate length. Token-level normalization (DAPO, TRL's `dapo`) gives every token the same weight whatever the answer length. Dr. GRPO divides by a constant such as the maximum length, which TRL's documentation says removes the bias that the DAPO form only reduces. In my example a token of a 4,000-token wrong answer got 3.12 under `grpo` against 62.5 for a 200-token one, and equal weights under the other two.

**Common weak answer.** "They are the same up to a constant." They differ in how weight depends on length.

**Follow-up.** Should you keep the std scaling of advantages? Dr. GRPO argues it adds a question-level difficulty bias; TRL offers group, batch and no scaling.
</details>

<details><summary>Question: Should you keep the KL term?</summary>

**Model answer.** For verifiable rewards it is now usually off: TRL defaults to $\beta = 0$ (no reference model loaded), citing Open-Reasoner-Zero, DAPO and Dr. GRPO. DAPO argues a long-chain-of-thought policy legitimately drifts far from its start, and ORZ trained stably with no KL at all, using PPO with a critic. R1-Zero used 0.001. It saves a model's worth of memory and a hyperparameter. If the reward is a learned model, keep a leash (lecture 5). It is a finding on several setups, not a law.

**Common weak answer.** "Always keep it to avoid forgetting." The evidence for verifiable rewards points the other way, and forgetting should be measured, not assumed.

**Follow-up.** What does the original GRPO do differently? It adds the KL to the loss with a positive estimator, not to the reward.
</details>

<details><summary>Question: Design a verifier for math and for code. How will the policy hack it?</summary>

**Model answer.** Math: parse the final answer and compare by equivalence (math-verify, not strings), decide rounding and units in advance, skip or zero what cannot be parsed. Code: run the candidate in an isolated process with a timeout and resource limits, on hidden tests, with the comparison done outside the candidate's process. The policy will try whatever pays: formatting tricks, hedges, two boxed answers, exiting before the tests run, printing the success marker, memorizing visible tests. In my demo an exit-code-0 grader gave full reward to both an early exit and a hardcoded solution; the hidden-test grader gave both zero. Test the verifier with such outputs before training and log reward components separately.

**Common weak answer.** "Rule-based rewards can't be hacked." R1's authors say theirs have been robust so far; the sources describe guards, not an audit.

**Follow-up.** Why not use a neural judge instead? It is easier to cover open-ended answers but invites hacking, and R1 saw reward rise as a coding score fell with a model-based reward (lecture 5).
</details>

<details><summary>Question: Compute pass@k from n samples with c correct. Why not use the fraction correct?</summary>

**Model answer.** Pass@k is $1 - \binom{n-c}{k}/\binom{n}{k}$ per problem, averaged over problems, computed with the stable product from the Codex paper. The plug-in $1-(1-c/n)^k$ is biased: with $n=8$, $p=0.2$, $k=4$ it averages 0.517 against a true 0.590, an underestimate, while the unbiased estimator averages 0.590. Use the same $n$ for each problem, report problem count and seed spread, and look at large $k$: a gain in pass@1 with flat pass@256 says reliability, not new ability.

**Common weak answer.** "Sample k answers and see if any is right." That is one noisy draw, not an estimate.

**Follow-up.** In the toy, base vs RL? Pass@1 0.31 to 0.475 but pass@64 0.86 to 0.50.
</details>

## Check yourself

<details><summary>Why is a group in which all 16 answers are correct useless for learning in GRPO?</summary>Every reward is the same, so the mean equals each reward and every advantage is zero. No answer is better than its group, so nothing is reinforced or discouraged. The compute spent sampling those answers produces no reward signal.</details>

<details><summary>What does GRPO remove compared with PPO, and what replaces it?</summary>It removes the separate value model, which is usually about as large as the policy. The baseline comes from the average reward of the group sampled for the same question.</details>

<details><summary>Under the original GRPO normalization, why is a token in a long wrong answer penalized less than one in a short wrong answer?</summary>Each answer gets the same total weight, divided over its tokens, so a 4,000-token answer gives each token a twentieth of the weight of a 200-token one. Token-level (DAPO) or constant (Dr. GRPO) normalization removes the dependence on length.</details>

<details><summary>A solution reaches the right answer through an incorrect step. Which reward notices, and why?</summary>A process reward. The outcome reward checks only the final answer, so it scores the solution as correct. A process score multiplies per-step correctness probabilities, so a low-probability step pulls the product down.</details>

<details><summary>You see pass@1 improve after RL, but pass@256 stays flat. What can you conclude, and what can you not?</summary>You can conclude that the model is more reliable at producing answers it could already produce. You cannot conclude it has gained new ability, since nothing at large $k$ improved. Whether RL ever expands the ceiling is the contested question.</details>

## References
