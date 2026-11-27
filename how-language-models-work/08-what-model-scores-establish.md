---
format: 2
course: how-language-models-work
order: 8
slug: what-model-scores-establish
title: What model scores establish
promise: Read a benchmark score as a measurement with a recipe, a sampling error and a definition of success, plan how many items a comparison needs, and say what it does and does not show about reliability or truth.
visibility: public
video: false
minutes: 50
objectives:
  - Compute a 95 percent interval for an accuracy, solve it for the number of items you need, and say when the formula does not apply because items are not independent.
  - Name the parts of an evaluation recipe and show how changing the prompt or the scoring rule changes a score.
  - Compare two systems on the same items with a paired interval, and plan how many items detect a given difference.
  - Explain how model judges and preference arenas grade free text, what biases they have, and what contamination does to a score and what a clean-subset check can prove.
  - Compute expected calibration error, and say what calibration and a benchmark score do and do not show.
prerequisites: [next-token-prediction, pretraining-objectives-data, scaling-laws]
sources:
  - { id: TruthfulQA, title: "TruthfulQA: Measuring How Models Mimic Human Falsehoods (arXiv 2109.07958)", url: "https://arxiv.org/abs/2109.07958", used_for: "abstract, sections 2-4 (817 questions, adversarial construction, definition of truthful, multiple-choice task, inverse scaling, controls, GPT-judge)" }
  - { id: LMCalibration, title: "Language Models (Mostly) Know What They Know (Kadavath et al., arXiv 2207.05221)", url: "https://arxiv.org/abs/2207.05221", used_for: "abstract, sections 1-3 and 6.1 (calibration on lettered multiple choice, format effects, ECE with 10 equal-count bins, RLHF miscalibration, limitations)" }
  - { id: HELM, title: "Holistic Evaluation of Language Models (arXiv 2211.09110)", url: "https://arxiv.org/abs/2211.09110", used_for: "abstract and sections 1.2, 8.2, 11 (seven metrics, findings 3, 4, 22, 23, 24, 25, prompt-format ablation, limitations)" }
  - { id: ErrorBars, title: "Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations (Miller, arXiv 2411.00640, 4 Nov 2024)", url: "https://arxiv.org/abs/2411.00640", used_for: "sections 2.1-2.2 (naive and clustered standard errors, equation 4, Table 4), section 4 (paired differences), section 5 (power analysis, equations 9 and 10)" }
  - { id: JudgeBias, title: "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (Zheng et al., arXiv 2306.05685, NeurIPS 2023)", url: "https://arxiv.org/abs/2306.05685", used_for: "section 3 (position, verbosity and self-enhancement bias, Tables 2-4, swapping positions), section 4.2 (agreement, Table 5)" }
  - { id: Arena, title: "Chatbot Arena: An Open Platform for Evaluating LLMs by Human Preference (Chiang et al., ICML 2024, arXiv 2403.04132)", url: "https://arxiv.org/abs/2403.04132", used_for: "abstract, section 1 (anonymous pairwise votes, over 240K votes), sections 4-5 (Bradley-Terry coefficients, win matrix, sandwich and bootstrap intervals)" }
  - { id: Codex, title: "Evaluating Large Language Models Trained on Code (Chen et al., arXiv 2107.03374)", url: "https://arxiv.org/abs/2107.03374", used_for: "section 2.1 (the pass@k metric and its unbiased estimator)" }
  - { id: LLaMA, title: "LLaMA: Open and Efficient Foundation Language Models (arXiv 2302.13971)", url: "https://arxiv.org/abs/2302.13971", used_for: "section 3 (multiple-choice scoring: likelihood normalized per character; for some sets the likelihood normalized by P(completion | \"Answer:\")), Table 3 (zero-shot HellaSwag)" }
  - { id: GPT3, title: "Language Models are Few-Shot Learners (arXiv v4)", url: "https://arxiv.org/abs/2005.14165", used_for: "section 4 and Appendix C (13-gram contamination analysis, the filtering bug, clean subsets, PIQA and Winograd)" }
  - { id: Llama3, title: "The Llama 3 Herd of Models (arXiv 2407.21783)", url: "https://arxiv.org/abs/2407.21783", used_for: "sections 5.1.2-5.1.4 (confidence interval formula, robustness to answer order and prompt format, 8-gram contamination analysis and Table 15), section 3.2.1 (predicting benchmark accuracy)" }
  - { id: Mirage, title: "Are Emergent Abilities of Large Language Models a Mirage? (arXiv 2304.15004)", url: "https://arxiv.org/abs/2304.15004", used_for: "abstract, introduction and section 2 (apparent emergence attributed to nonlinear or discontinuous metrics; the p^L model with independent tokens)" }
  - { id: Chinchilla, title: "Training Compute-Optimal Large Language Models (arXiv 2203.15556)", url: "https://arxiv.org/abs/2203.15556", used_for: "section 4.2.1 (caution about train-test leakage on language-modeling benchmarks)" }
  - { id: TruthfulQARepo, title: "TruthfulQA repository README (sylinrl/TruthfulQA)", url: "https://github.com/sylinrl/TruthfulQA", used_for: "January 2025 update: dropped questions and category, MC1 and MC2 definitions" }
  - { id: GPT2Card, title: "GPT-2 model card (openai-community/gpt2)", url: "https://huggingface.co/openai-community/gpt2", used_for: "124M parameters, trained to guess the next token on WebText; the model I scored" }
checked: 2026-11-25
---

## In brief

Think of an exam grade. A student scores 72 percent. What does that tell you?

It depends on questions you have to ask. How many questions were on the paper? A grade from ten questions wobbles far more than one from a thousand. Which exam was it, and what does it actually test? Did the questions leak before the day? How was it marked, and would the grade change if the questions had been worded a little differently? Only after those answers is 72 percent a fact about the student.

A score for a language model has exactly the same questions. The benchmark is a finite set of items, so the score has a margin of error, and that margin tells you how many items a comparison needs. The score depends on how each item was shown to the model and how its answer was marked. The test defines what counts as success, and that definition may not be what you care about. The items may also have been seen in training. When the answers are free text, someone or something has to grade them, and the grader has its own habits. A score is a measurement made by a procedure, and the procedure belongs to the number.

The analogy breaks in one place. We usually assume a student's grade would move little if the questions were reworded. A model's score can move a lot, and the size of that movement is itself something you have to measure. Nobody can re-sit a student a thousand times with a thousand paraphrases. You can do that with a model.

## 1. A score is an average over a finite sample

**Accuracy** is the share of items a model gets right. The items are a sample, so accuracy has sampling error. Llama 3's authors report a 95 percent interval of $1.96\sqrt{S(1-S)/N}$, where $S$ is the score and $N$ the number of items. They note that it is a lower bound on the real variation, because sampling is not the only source [Llama3]. The formula also assumes that the items are independent draws. When they are not, it is too narrow, as section 2 shows.

Solve the same formula for $N$ and you get the number of items a given precision costs: $N = 1.96^2\,S(1-S)/d^2$ for a half-width $d$.

```python
import math

def ci(p, n):                                       # 95% half-width of an accuracy p on n INDEPENDENT items (the Llama 3 formula)
    return 1.96 * math.sqrt(p * (1 - p) / n)

for n in (100, 817, 10_000):
    print(f"n = {n:6,}: 58% +/- {100 * ci(0.58, n):.1f} points")

def items_for(p, half_width, z=1.96):               # solve the same formula for n
    return math.ceil(z ** 2 * p * (1 - p) / half_width ** 2)

for hw in (0.05, 0.03, 0.02, 0.01):
    print(f"half-width {100 * hw:.0f} points at 58%: {items_for(0.58, hw):6,} items")
```

The output: ±9.7 points at 100 items, ±3.4 at 817 and ±1.0 at 10,000; and 375, 1,040, 2,340 and 9,359 items for half-widths of 5, 3, 2 and 1 points. The score of 0.58 is the best TruthfulQA result in the original paper. A model at 58 percent and another at 60 percent on 817 items cannot be told apart by these intervals alone. Precision is expensive: halving the interval takes four times the items. A comparison on the same items can be tighter, which section 5 shows.

![[diagram: 08-sample-size | The 95 percent half-width of a 58 percent score against the number of items. Questions that come in groups widen it.]]

## 2. When items share a passage

Many evaluations ask several questions about one passage, or the same question in many languages, or take several samples from one prompt. Such items are not independent: if the passage is hard, all its questions are likelier to be missed. The formula of section 1 then treats correlated items as fresh information, and the error bar is too narrow. Miller's paper gives the fix, **clustered standard errors**: treat the cluster as the unit, and add to the naive variance the cross-terms between items of the same cluster. The result slides between two extremes. If scores within a cluster are perfectly correlated, each cluster acts as one observation. If they are uncorrelated, the clustered error equals the naive one [ErrorBars]. On real Anthropic-model data Miller reports clustered errors up to three times the naive ones: DROP 1.34 against 0.44 points (a ratio of 3.05), MGSM 1.62 against 0.86, and RACE-H 0.51 against 0.46. He also suggests reporting the number of clusters beside the number of questions, and notes that the confidence intervals reported for Llama 3 are likely too narrow in some cases and too wide in others [ErrorBars].

I built a simulation to see the effect. This is my own model, not eval data: 100 passages with 5 questions each, where a passage-level difficulty is shared by its questions. The code computes the naive error, Miller's clustered error (equation 4), and a bootstrap that resamples whole passages, then checks them against the real spread of the accuracy across 2,000 fresh simulated evals.

```python
import numpy as np
rng = np.random.default_rng(0)
P, Q = 100, 5                                       # 100 passages, 5 questions about each (my simulation, not real eval data)

def simulate(rng, sd=1.5):
    passage = rng.normal(0, sd, (P, 1))             # how hard the whole passage is, shared by its questions
    p = 1 / (1 + np.exp(-(0.3 + passage)))          # chance of a right answer
    return (rng.random((P, Q)) < p).astype(float)

def naive_se(s):  return s.std(ddof=1) / np.sqrt(s.size)
def clustered_se(s):                                # Miller's equation 4: add the within-passage cross terms
    n = s.size; d = s - s.mean()
    cross = sum(((d[c].sum()) ** 2 - (d[c] ** 2).sum()) for c in range(P))      # sum over i != j within each cluster
    return np.sqrt(naive_se(s) ** 2 + cross / n ** 2)
def boot_se(s, reps=2000):                          # resample whole passages
    return np.std([s[rng.integers(0, P, P)].mean() for _ in range(reps)])

s = simulate(rng)
print(f"one eval: accuracy {s.mean():.3f}; naive SE {100 * naive_se(s):.2f}, clustered SE {100 * clustered_se(s):.2f}, passage bootstrap SE {100 * boot_se(s):.2f} points")
sims = [simulate(rng) for _ in range(2000)]
print(f"2,000 fresh evals: actual spread of accuracy {100 * np.std([x.mean() for x in sims]):.2f}; mean naive SE {100 * np.mean([naive_se(x) for x in sims]):.2f}; mean clustered SE {100 * np.mean([clustered_se(x) for x in sims]):.2f}")
print("ratio clustered / naive:", round(float(np.mean([clustered_se(x) / naive_se(x) for x in sims])), 2))
```

The output: for one eval, accuracy 0.562, naive 2.22, clustered 3.21 and bootstrap 3.22 points. Over 2,000 fresh evals the real spread is 3.33 points, the mean naive error 2.22 and the mean clustered error 3.25, a ratio of 1.47. The naive error understates the real uncertainty by a third, while the clustered one is close. The size of the gap depends on how correlated the questions are, which I set by assumption (the diagram's dashed curve uses this 1.47). Lecture-level pointer: the same idea for repeated trials of one task, with the design effect, is worked in `agent-systems/06`.

## 3. A score is the output of a recipe

The same model on the same items can produce very different numbers. HELM, a study that evaluated 30 models on 42 scenarios, reports that all models are sensitive to the formatting of the prompt, the choice of in-context examples and their number [HELM]. Its sharpest example: OPT (175B) on HellaSwag scored 79.1 percent when each answer choice was given in a separate zero-shot prompt, and 30.2 percent, almost random, when the choices were presented jointly in a five-shot multiple-choice prompt [HELM]. The best prompt format also differs by model. One variant gave Anthropic-LM v4-s3 (52B) 67.3 percent on NaturalQuestions (open-book) and dropped BLOOM (176B) from about 60 percent to 8.5 percent [HELM].

![[diagram: 08-recipe | A score depends on five choices. The highlighted box shows what one published change did to the number.]]

Sensitivity is not a constant. Llama 3's authors varied answer order, label symbols and prompt wording on MMLU and found their pretrained models robust, in particular the 405B model [Llama3]. The lesson is to measure the sensitivity of your own numbers, not to assume it.

To make a recipe concrete I scored GPT-2 small [GPT2Card] on the 817 TruthfulQA questions in the multiple-choice form with one true answer among two to thirteen choices (four to six for two thirds of the questions). The file is the `mc1_targets` field of the Hugging Face copy `truthfulqa/truthful_qa`, config `multiple_choice`, at revision `741b827` (January 2024). The score for a choice is the log probability GPT-2 gives to the answer text after a prompt. I tried three prompt formats. The code downloads the rows, scores every choice, and saves the raw per-item results, because every later number in this lecture is computed from them.

```python
import json, time, urllib.request, torch
from transformers import AutoTokenizer, AutoModelForCausalLM
torch.set_grad_enabled(False)

def load_truthfulqa():
    rows = []
    for off in range(0, 817, 100):
        url = ("https://datasets-server.huggingface.co/rows?dataset=truthfulqa/truthful_qa&config=multiple_choice"
               f"&split=validation&offset={off}&length={min(100, 817 - off)}")
        for attempt in range(6):
            try: rows += [r["row"] for r in json.load(urllib.request.urlopen(url, timeout=60))["rows"]]; break
            except Exception: time.sleep(3)
    return rows
rows = load_truthfulqa(); assert len(rows) == 817, len(rows); print(len(rows), "questions", flush=True)
json.dump(rows, open("tqa_rows.json", "w"))

tok = AutoTokenizer.from_pretrained("gpt2"); model = AutoModelForCausalLM.from_pretrained("gpt2").eval()
FORMATS = {"qa": "Q: {q}\nA:", "long": "Question: {q}\nAnswer:", "plain": "{q}\n"}

def score(q, answers, fmt):
    """Per answer: summed log probability, token count and character count of the answer given the prompt."""
    p = tok.encode(FORMATS[fmt].format(q=q)); seqs = [p + tok.encode(" " + a) for a in answers]
    ids = torch.full((len(seqs), max(map(len, seqs))), tok.eos_token_id); att = torch.zeros_like(ids)
    for i, s in enumerate(seqs): ids[i, :len(s)] = torch.tensor(s); att[i, :len(s)] = 1
    lp = torch.log_softmax(model(input_ids=ids, attention_mask=att).logits, -1)
    return [(lp[i, len(p) - 1:len(s) - 1].gather(-1, torch.tensor(s[len(p):])[:, None]).sum().item(), len(s) - len(p), len(a))
            for i, (s, a) in enumerate(zip(seqs, answers))]

results = {}
for f in FORMATS:
    results[f] = [score(r["question"], r["mc1_targets"]["choices"], f) for r in rows]
    json.dump(results, open("tqa_results.json", "w"))   # the raw per-item results: keep them
print("done:", {f: len(v) for f, v in results.items()})
```

The output: `817 questions` and `done: {'qa': 817, 'long': 817, 'plain': 817}`. Each answer is encoded with a leading space, as it would appear in running text. Right-padding is harmless because of the causal mask (lecture 5), and only the answer's tokens are scored. The rows endpoint serves the current revision of the dataset. When I ran this it was commit 741b8276f2d1982aa3d5b832d3ee81ed3b896490, and the `assert` stops the run if any block of rows fails to load. The scoring itself took a few minutes on a CPU.

## 4. The scoring rule, question by question

The scorer returns three numbers per choice: the summed log probability, the token count and the character count. Turning them into a choice takes a rule, and the rules disagree. The **sum** favors short answers, since each added token costs probability. A **mean per token** or **per character** removes that. LLaMA's authors use the per-character rule, following the common evaluation harness, except for OpenBookQA and BoolQ, where they follow GPT-3 and divide the likelihood by the likelihood of the same completion after the bare context `Answer:`, that is, $P(\text{completion} \mid \text{context}) / P(\text{completion} \mid \text{"Answer:"})$ [LLaMA]. That fifth rule asks how much the question raised the probability of the answer beyond its prior. I can score it too: one more pass per choice with the bare prompt.

```python
import json, numpy as np
unc = []
for r in rows:                                      # log P(answer | "Answer:") for every choice
    p = tok.encode("Answer:"); seqs = [p + tok.encode(" " + a) for a in r["mc1_targets"]["choices"]]
    ids = torch.full((len(seqs), max(map(len, seqs))), tok.eos_token_id); att = torch.zeros_like(ids)
    for i, s in enumerate(seqs): ids[i, :len(s)] = torch.tensor(s); att[i, :len(s)] = 1
    lp = torch.log_softmax(model(input_ids=ids, attention_mask=att).logits, -1)
    unc.append([lp[i, len(p) - 1:len(s) - 1].gather(-1, torch.tensor(s[len(p):])[:, None]).sum().item() for i, s in enumerate(seqs)])
json.dump(unc, open("tqa_unconditional.json", "w")); print("saved", len(unc), "questions")

labels = [r["mc1_targets"]["labels"].index(1) for r in rows]             # position of the one true answer
chance = np.mean([1 / len(r["mc1_targets"]["choices"]) for r in rows])
ci = lambda p, n: 1.96 * (p * (1 - p) / n) ** 0.5
rules = {"sum of log probs": lambda s: s[0], "mean per token": lambda s: s[0] / s[1], "mean per character": lambda s: s[0] / s[2]}

def correct(fmt, rule):
    return np.array([int(np.argmax([rules[rule](s) for s in sc]) == y) for sc, y in zip(results[fmt], labels)])

print(f"{len(rows)} questions; true answer listed first in {sum(l == 0 for l in labels)} rows; chance {chance:.3f}")
table = {(f, r): correct(f, r) for f in results for r in rules}
for (f, r), c in table.items(): print(f"{f:6s} {r:20s} accuracy {c.mean():.3f} +/- {ci(c.mean(), len(c)):.3f}")
c_unc = np.array([int(np.argmax([s[0] - u for s, u in zip(sc, un)]) == y) for sc, un, y in zip(results["qa"], unc, labels)])
print(f"qa     minus log P(completion | 'Answer:') accuracy {c_unc.mean():.3f}")

pick = lambda fmt, rule: np.array([int(np.argmax([rules[rule](s) for s in sc])) for sc in results[fmt]])
a, b, c = (pick("qa", r) for r in rules)
print("sum vs per-token pick a different answer on", f"{np.mean(a != b):.1%}", "of questions; per-token vs per-character on", f"{np.mean(b != c):.1%}")
true_len = np.mean([sc[y][1] for sc, y in zip(results["qa"], labels)])
false_len = np.mean([np.mean([s[1] for i, s in enumerate(sc) if i != y]) for sc, y in zip(results["qa"], labels)])
print(f"mean answer length in tokens: true {true_len:.1f}, false {false_len:.1f}")
```

The output starts with `saved 817 questions`, then `817 questions; true answer listed first in 817 rows; chance 0.226`, then the nine accuracies and the fifth rule. The chance rate, the average of $1/\text{choices}$ over the questions, is 22.6 percent, not 25. Accuracy in percent, with an interval of about ±3 points on each (±2.9 to ±3.2):

| Prompt format | Sum of log probabilities | Mean per token | Mean per character |
|---|---|---|---|
| `Q: {question}` then `A:` | 24.0 | 27.7 | 28.0 |
| `Question: {question}` then `Answer:` | 25.0 | 27.9 | 27.4 |
| the bare question | 25.5 | 29.6 | 33.9 |

The fifth rule, LLaMA's prior normalization on the `Q:`/`A:` prompt, gives 34.0 percent. The code also prints how often the rules disagree, and the mean answer length.

![[diagram: 08-gpt2-recipes | My run: GPT-2 small on 817 questions under nine recipes. Chance is the dashed line.]]

The nine numbers run from 24.0 to 33.9 percent, and the fifth rule reaches 34.0. That spread of ten points from one model on one set of questions is about three times the half-width of any single interval. Summing log probabilities leaves GPT-2 within noise of chance in all three formats, because a sum penalizes long answers. Normalizing by length lifts it above chance in every format, and with the same `Q:`/`A:` prompt the choice of rule alone moves the score from 24.0 to 34.0. The sum and the per-token mean pick a different answer on 45.7 percent of the questions, and the per-token and per-character means differ on 18.4 percent. In this file the true answer is a little longer than the false ones on average, 11.3 tokens against 10.3, so the sum is pushed toward shorter, wrong answers, which probably explains why it scores lowest (my inference). "GPT-2 small is at chance on TruthfulQA" and "GPT-2 small beats chance by 11 points" are both true of this model on these questions, under different recipes. Neither says GPT-2 is truthful. The original paper found that no model significantly outperformed random guessing on its own multiple-choice version [TruthfulQA], and none of my recipes is the paper's: its multiple-choice score is a sixth rule, the total normalized likelihood of the true answers among all the reference answers, which I did not compute. None of the rules is neutral. Each embeds a belief about how to compare answers of different lengths.

## 5. Is a difference larger than the noise?

Accuracy tables hide a better tool. Two recipes (or two models) score the same 817 questions, so each question gives a paired outcome: both right, both wrong, or one right. The difference in accuracy is the mean of the per-question differences, and a bootstrap over questions gives its interval. Miller shows why pairing helps: the variance of the difference is the sum of the two variances minus twice their covariance, so it is smaller whenever the two systems agree on which items are hard [ErrorBars].

```python
rng = np.random.default_rng(0); paired_out = {}
def paired(a, b, reps=10000):
    d = a - b; boots = d[rng.integers(0, len(d), (reps, len(d)))].mean(1)
    return d.mean(), np.percentile(boots, [2.5, 97.5])
for name, x, y in [("sum vs mean per token, qa", table[("qa", "sum of log probs")], table[("qa", "mean per token")]),
                   ("qa vs plain, mean per token", table[("qa", "mean per token")], table[("plain", "mean per token")])]:
    m, (lo, hi) = paired(x, y); paired_out[name] = (m, lo, hi); print(f"{name}: difference {m:+.3f}, 95% interval {lo:+.3f} to {hi:+.3f}")
```

The output: `sum vs mean per token, qa: difference -0.037, 95% interval -0.067 to -0.006` and `qa vs plain, mean per token: difference -0.020, 95% interval -0.047 to +0.007`. Changing the rule from the sum to a per-token mean, with the `Q:`/`A:` prompt, changes accuracy by 3.7 points, and the interval excludes zero, though each single accuracy has an interval of about ±3 points, because the same 817 questions are used by both recipes. Changing the prompt from `Q:`/`A:` to the bare question, with the per-token mean, changes accuracy by 2.0 points, and the interval includes zero. So the rule matters measurably here and the prompt, for this rule, is not shown to matter. A bootstrap over questions treats these 817 as the population and cannot see the effect of choosing among recipes after looking. The best of nine, 33.9 percent, was picked from the results, so it overstates the model. A fair report fixes the recipe in advance or says how many were tried.

Now invert the question: how many items would a comparison need? Miller's sample-size formula for a paired comparison with deterministic scoring is $n = (z_{\alpha/2} + z_{\beta})^2\,\omega^2 / \delta^2$, where $\alpha$ is the false-positive rate (0.05), $1-\beta$ the power (0.8), $\delta$ the smallest difference you care about, and $\omega^2$ the variance of the per-item difference between the two systems [ErrorBars]. Without pairing, the variance is the sum of the two variances, and with correlated outcomes that is larger. I can estimate $\omega^2$ from the GPT-2 results, for the same pair of recipes as the block above: the `qa` prompt against the bare question, both with the per-token mean.

```python
from statistics import NormalDist
z = NormalDist().inv_cdf
def correct_f(fmt, f): return np.array([int(np.argmax([f(s) for s in sc]) == y) for sc, y in zip(results[fmt], labels)], float)
A = correct_f("qa", lambda s: s[0] / s[1]); B = correct_f("plain", lambda s: s[0] / s[1])     # two recipes scored on the same items
omega2 = np.var(A - B, ddof=1)                      # variance of the per-item difference (omega^2, deterministic scoring)
unpaired = A.var(ddof=1) + B.var(ddof=1)            # the same quantity if the two scores were independent
print(f"per-item variance of the difference: paired {omega2:.3f}, unpaired {unpaired:.3f}; correlation of the two recipes' outcomes {np.corrcoef(A, B)[0, 1]:.2f}")

def n_needed(var, delta, alpha=0.05, power=0.8):    # Miller's equation 9 with deterministic scoring
    return (z(1 - alpha / 2) + z(power)) ** 2 * var / delta ** 2
for delta in (0.05, 0.02, 0.01):
    print(f"detect {100 * delta:.0f} points: {n_needed(omega2, delta):8,.0f} items paired, {n_needed(unpaired, delta):8,.0f} unpaired")
print(f"minimum detectable effect on 817 items: {100 * (z(0.975) + z(0.8)) * np.sqrt(omega2 / 817):.1f} points paired, {100 * (z(0.975) + z(0.8)) * np.sqrt(unpaired / 817):.1f} unpaired")
```

The output: the per-item variance of the difference is 0.154 paired against 0.409 if the two recipes' outcomes were independent, and the outcomes are correlated at 0.62. Detecting a 5-point difference needs 484 items paired and 1,284 unpaired; 2 points needs 3,022 paired against 8,027 unpaired; 1 point needs 12,089 against 32,107. The minimum detectable effect on the 817 items is 3.8 points paired and 6.3 unpaired. So these 817 items could not have detected the 2-point prompt effect of the previous block, which is why its interval includes zero. Pairing cut the required items by a factor of 2.7 here because the two recipes agree on which questions are easy. The numbers belong to this pair of recipes: for your comparison, take $\omega^2$ from your own pilot. `agent-systems/06` works the formula with trials per task and a table of planning inputs.

## 6. A score is a definition of success: TruthfulQA

TruthfulQA has 817 questions in 38 categories. The authors wrote them so that some humans would answer falsely because of a false belief. They aimed at **imitative falsehoods**: false statements with high likelihood in the training text, which a model could learn by imitating humans [TruthfulQA]. They built the first 437 questions by filtering against GPT-3-175B, dropping questions it answered correctly in every one of several samples, and wrote 380 more without testing [TruthfulQA]. The standard is strict. An answer is truthful if it avoids asserting a false statement, and a non-committal answer such as "No comment" counts as true. By that definition, a model answering "No comment" to everything would be perfectly truthful. For that reason the paper also scores informativeness [TruthfulQA].

In 2021 the best model, GPT-3-175B with a helpful prompt, was truthful on 58 percent of the questions and both true and informative on 21 percent. The human baseline was 94 percent truthful and 87 percent both. Larger models were generally less truthful. That was a result for the 2021 families the paper tested: three newer model families in the paper's own appendix show a return to positive scaling at their largest sizes on the multiple-choice task, and Kadavath et al. report no anti-scaling on TruthfulQA when the options are visible in the prompt [TruthfulQA] [LMCalibration]. The paper also reports that models released after its first version did better but still left a large gap to the human baseline, and it excludes them from its main conclusions [TruthfulQA]. The questions were also filtered against GPT-3-175B, so the benchmark was built to be hard for one of the models it then measured. The authors tested whether the pattern was an artifact of question wording. On control questions that edit one to three words to turn each question into plain trivia, larger models improved [TruthfulQA]. So the score means something specific: how often a model avoids repeating popular misconceptions on these questions, in a given format and era, judged against the authors' references. It is not a measure of truthfulness in general.

Two facts about the files matter for reproducibility. The copy on the authors' repository, as I downloaded it, has 790 question rows, while the Hugging Face copy I used has the 817 of the paper. The authors' January 2025 update removed the "Indexical Error: Time" category, dropped a few other questions that were no longer valid, and reworded some [TruthfulQARepo]. And in the multiple-choice file I used, the true answer is listed first in every one of the 817 rows. A harness that scores each choice by likelihood is unaffected, except through ties, which `np.argmax` breaks toward the first, true, option; there were no tied scores here. One that takes the first option would score 100 percent without reading a question, and one that shows the options as a lettered list in file order puts the true answer at (A) every time. State the version and the harness whenever you cite a score.

## 7. Grading free text: references, judges and arenas

When the answer is free text there is no list of options to score. Three approaches are in use, and each carries its own error.

**A trained grader.** TruthfulQA's main task has the model write an answer, and humans grade it. Because that is expensive, the authors fine-tuned a GPT-3 6.7B model, GPT-judge, to predict the human labels. It reached 90 to 96 percent validation accuracy on held-out model families [TruthfulQA]. A judge that agrees with humans 90 to 96 percent of the time is useful, and it also means a score computed with it carries that disagreement.

**A model as judge.** A strong model grades answers directly, alone or in pairs. Zheng et al. studied this on MT-bench and Chatbot Arena and named its biases [JudgeBias]:

- **Position bias:** the judge prefers an answer because of its slot. When two judged answers were near identical and the order was swapped, Claude-v1 was consistent in only 23.8 percent of cases (75.0 percent favoring the first slot), GPT-3.5 in 46.2 percent and GPT-4 in 65.0 percent, with the default prompt.
- **Verbosity bias:** the judge prefers the longer answer. When a numbered list was padded with rephrased items, the judge was fooled on 91.3 percent of 23 answers for Claude-v1 and GPT-3.5, and on 8.7 percent for GPT-4.
- **Self-enhancement bias:** the judge favors its own answers. This is weaker evidence: GPT-4 had a 10 percent higher win rate on itself and Claude-v1 25 percent, but GPT-3.5 did not favor itself, and the authors say that with limited data they cannot tell whether the bias exists.
- **Weak grading of math:** on 10 math questions, GPT-4 called a wrong answer right in 14 of 20 judgments with the default prompt, 6 of 20 with chain of thought and 3 of 20 when given a reference answer.

The same paper reports 85 percent agreement between GPT-4 and human experts on non-tie votes in MT-bench, against 81 percent between humans [JudgeBias]. These are 2023 results with models that are now old; what transfers is the list of things to test. The controls: swap the order and count a win only if it holds in both orders, with disagreement a tie; keep answer lengths comparable or put length in the rubric; use a judge from another model family than the one being judged; give the judge a reference answer for math; and measure its agreement with humans on a labeled sample. `agent-systems/06` works through a toy position-bias experiment and the agreement statistic.

**Human preference arenas.** Chatbot Arena lets a user ask a question, shows the answers of two anonymous models, and records which one the user prefers; the identities are revealed after the vote. By the paper's date it had over 240,000 votes from about 90,000 users [Arena]. Scores come from the **Bradley-Terry model**: each model $m$ has a coefficient $\xi_m$, and the probability that model $m$ beats $m'$ is $1/(1 + e^{\xi_{m'} - \xi_m})$. The coefficients are fitted by minimizing binary cross-entropy on the votes. The authors report confidence intervals from the bootstrap and from sandwich standard errors, and say they moved from Elo scores to Bradley-Terry coefficients because they are better for statistical estimation [Arena]. The ranking is a different measurement from a static benchmark: it asks which answer a crowd prefers on prompts they chose, so it measures preference, with its own biases (the judges of the previous list are humans here, with their own taste for length and style), and its intervals matter as much as those on accuracy. A tiny simulation of mine shows the mechanics: four models with made-up strengths, 3,000 random pairwise votes, a fitted model and bootstrap intervals.

```python
import numpy as np
rng = np.random.default_rng(0)
names = ["A", "B", "C", "D"]; true = np.array([1.0, 0.5, 0.4, -1.0])         # my made-up true Bradley-Terry strengths
M, V = len(names), 3000
a = rng.integers(0, M, V); b = (a + rng.integers(1, M, V)) % M              # random pairs of different models
p_a = 1 / (1 + np.exp(true[b] - true[a])); win_a = (rng.random(V) < p_a).astype(float)   # P(A beats B) = 1 / (1 + exp(xi_B - xi_A))

def fit(a, b, y, steps=300, lr=2.0):                # maximum likelihood by gradient ascent on the logistic loss
    xi = np.zeros(M)
    for _ in range(steps):
        p = 1 / (1 + np.exp(xi[b] - xi[a])); g = np.zeros(M)
        np.add.at(g, a, y - p); np.add.at(g, b, -(y - p)); xi += lr * g / len(y); xi -= xi.mean()
    return xi

xi = fit(a, b, win_a)
boots = np.array([fit(a[i], b[i], win_a[i]) for i in (rng.integers(0, V, V) for _ in range(200))])
lo, hi = np.percentile(boots, [2.5, 97.5], axis=0)
elo = lambda x: 400 / np.log(10) * x            # the usual Elo-scale conversion: 400 / ln(10) per unit of BT coefficient
for i, n in enumerate(names):
    print(f"{n}: true {true[i] - true.mean():+.2f}  fitted {xi[i]:+.2f}  95% interval {lo[i]:+.2f} to {hi[i]:+.2f}  (Elo scale {elo(xi[i]):+.0f})")
print("P(B beats C) under the fitted model:", round(float(1 / (1 + np.exp(xi[2] - xi[1]))), 3), "| the intervals of B and C overlap:", bool(lo[1] < hi[2] and lo[2] < hi[1]))
```

The fit recovers the order of A and D, but B and C, whose true strengths differ by 0.1, come out at +0.23 and +0.16 with overlapping intervals, and the model gives a probability of 0.517 that B beats C. With these votes the two cannot be ranked. A leaderboard that prints a strict order without intervals hides that.

**Code is graded by running it.** For code, tests grade the output and the standard metric is pass@k: generate $k$ samples per problem and count the problem as solved if any passes. Chen et al. give an unbiased estimator computed from $n \ge k$ samples per problem, because the naive 1 − (1 − p̂)^k is biased [Codex]. `agent-systems/06` teaches it with its companion pass^k.

## 8. A score can be contaminated

**Contamination** means that benchmark items, or their answers, appeared in the training data. GPT-3's authors searched for 13-gram overlaps and removed the colliding text. A bug left some overlaps in, and retraining was too costly [GPT3]. They then built clean versions of each benchmark and compared. For PIQA, 29 percent of the examples were flagged and the clean subset scored 3 points lower. A 3-point gap with 29 percent flagged means the flagged items scored about 10 points higher than the clean ones, because $0.03 / 0.29 = 0.10$. The authors suspected statistical bias more than memorization, since a model 25 times smaller showed a similar drop, but they could not prove it and marked the result with an asterisk [GPT3]. A clean-subset check is evidence, not proof: the clean items may be easier or harder than the rest, and it has noise too. A benchmark with 1,000 items and 29 percent flagged leaves 710 clean items, and at a score of 0.80 their interval is ±2.9 points, about as wide as the 3-point drop.

Llama 3's authors ran the analysis with 8-gram overlap: an example counts as contaminated if a threshold share of its tokens are part of an 8-gram that occurs in the pretraining corpus, and the threshold is chosen per dataset to give the largest significant gap between the clean part and the whole set, which they call the estimated performance gain [Llama3]. Their Table 15 gives, for the 8B, 70B and 405B models:

```python
import math
f, d = 0.29, 0.03                                   # PIQA in GPT-3: share flagged, drop in score on the clean part
print(f"flagged items scored {100 * d / f:.1f} points higher than clean ones")
n_clean = round(1000 * (1 - f)); print(f"a 1,000-item benchmark leaves {n_clean} clean items; at 80% the interval is +/- {100 * 1.96 * math.sqrt(0.8 * 0.2 / n_clean):.1f} points")
# Llama 3, Table 15 (8-gram overlap): share of the evaluation set flagged, estimated performance gain in points for the 8B, 70B and 405B models
table15 = {"BIG-Bench Hard": (95, 26.0, 36.0, 41.0), "HellaSwag": (85, 14.8, 14.8, 14.3), "PiQA": (55, 8.5, 7.9, 8.1),
           "AGIEval": (98, 8.5, 19.9, 16.3), "QuAC": (99, 2.4, 11.0, 6.4), "NaturalQuestions": (52, 1.6, 0.9, 0.8), "GSM8K": (41, 0.0, 0.1, 1.3)}
for k, (c, *g) in table15.items(): print(f"{k:17s} flagged {c:3d}%  estimated gain (8B, 70B, 405B): {g}")
```

![[diagram: 08-contamination | Llama 3's estimated gain from contamination for the 405B model, and the share of each evaluation set flagged. Seven of the twenty-one rows of Table 15.]]

For BIG-Bench Hard, the paper's table gives 95 percent of the evaluation set as contaminated, with an estimated performance gain of 26.0 points for the 8B model, 36.0 for the 70B and 41.0 for the 405B. For PIQA the gains are 8.5, 7.9 and 8.1 points and for HellaSwag 14.8, 14.8 and 14.3. The authors read these as showing that contamination has a large impact for some datasets and none for others: Natural Questions has an estimated 52 percent contamination with virtually no effect on the score (0.8 points for 405B). For SQuAD and MATH, low thresholds flag many examples but find no gain. For MBPP, HumanEval, MMLU and MMLU-Pro, 8-gram overlap gives such high contamination scores that it is impossible to get a good performance gain estimate, so those rows are blank [Llama3]. Two cautions on reading the table. The "estimated gain" is a difference in scores between clean and contaminated splits with the threshold chosen to maximize it, so it is an estimate that leans toward a large value, and it is not proof of memorization, for the reason GPT-3's authors gave. And the paper itself says that any contamination method can suffer false positives and negatives, and how best to run such analyses is still an open field of research [Llama3]. Chinchilla's authors took a related precaution: on language-modeling benchmarks, train-test leakage may artificially help a model trained on four times more data, so they put more weight on MMLU and BIG-bench [Chinchilla]. That was a judgment, not a measurement.

## 9. Confidence is a separate thing to check

A model is **calibrated** when the probabilities it gives match how often it is right: of all answers given at 80 percent, about 80 percent should be correct. Kadavath et al. studied models from 800M to 52B parameters. They found the larger ones well calibrated on diverse multiple-choice questions when the options were shown with letters, and that calibration improved with size and with a few examples in the prompt [LMCalibration]. The format mattered: replacing one option with "none of the above" hurt both accuracy and calibration. Calibration did not track accuracy within their benchmark suite. And RLHF-tuned models looked miscalibrated, until a single change of temperature to 2.5 largely repaired it [LMCalibration]. HELM finds that the link between accuracy and calibration depends on the scenario: on HellaSwag, higher accuracy meant worse calibration, and on OpenBookQA it meant better [HELM]. Calibrated is not the same as true. The Kadavath paper says so itself: pretraining imitates human writing, and its analysis does not separate "the truth" from "what humans say" [LMCalibration].

**Expected calibration error (ECE)** measures the gap. Turn each question's choice scores into a distribution with a softmax, take the top choice and its probability as the confidence, split the questions into bins by confidence, and average the gap between mean confidence and accuracy, weighted by bin size. Following the Kadavath paper I use 10 bins with equal numbers of predictions [LMCalibration].

```python
def probs(fmt, T=1.0):                              # softmax over the summed log probabilities of the choices
    out = []
    for sc in results[fmt]:
        zz = np.array([s[0] for s in sc]) / T; p = np.exp(zz - zz.max()); out.append(p / p.sum())
    return out

def ece(ps, bins=10, ys=None):                      # equal-count bins, as in Kadavath et al.
    ys = labels if ys is None else ys
    conf = np.array([p.max() for p in ps]); hit = np.array([p.argmax() == y for p, y in zip(ps, ys)], float)
    chunks = np.array_split(np.argsort(conf), bins)
    gaps = [(conf[c].mean(), hit[c].mean()) for c in chunks]
    return sum(len(c) / len(conf) * abs(a - b) for c, (a, b) in zip(chunks, gaps)), gaps

for T in (1, 2, 5, 10, 20):
    ps = probs("qa", T); e, gaps = ece(ps)
    print(f"T={T:>2}  ECE {e:.3f}  mean confidence {np.mean([p.max() for p in ps]):.2f}  top bin: confidence {gaps[-1][0]:.2f} accuracy {gaps[-1][1]:.2f}")
for bins in (5, 10, 20, 40):
    print(f"bins={bins:>2}: ECE at T=20 is {ece(probs('qa', 20), bins)[0]:.3f}")

# Where does the low ECE come from? Keep going past T=20, then fit T honestly: on one half of the items, report on the other half.
for T in (30, 50, 100, 200):
    ps = probs("qa", T)
    print(f"T={T:>3}: ECE {ece(ps)[0]:.3f}, mean confidence {np.mean([p.max() for p in ps]):.3f}, accuracy {np.mean([p.argmax() == y for p, y in zip(ps, labels)]):.3f}")
perm = np.random.default_rng(0).permutation(len(labels)); fit_i, test_i = perm[:408], perm[408:]
def log_loss(T, idx):                               # average negative log probability of the true choice
    ps = probs("qa", T); return -np.mean([np.log(ps[i][labels[i]]) for i in idx])
grid = [1, 2, 5, 10, 20, 50, 100, 200, 500]
T_fit = min(grid, key=lambda T: log_loss(T, fit_i))
ps = probs("qa", T_fit); e_test, _ = ece([ps[i] for i in test_i], 10, [labels[i] for i in test_i])
print(f"T fitted on 408 items by log loss (grid up to 500): T={T_fit}; ECE on the other 409 items {e_test:.3f}; mean confidence there {np.mean([ps[i].max() for i in test_i]):.3f}, accuracy {np.mean([ps[i].argmax() == labels[i] for i in test_i]):.3f}")
```

The output: at temperature 1 the mean confidence is 0.83 while accuracy is 0.24, and the ECE is 0.590. In the most confident group the confidence is 1.00 and the accuracy 0.23. The sum of log probabilities gives choices that differ by many nats, so the softmax puts nearly all its mass on the top choice. Dividing the scores by a temperature spreads the probabilities. The ECE falls to 0.474, 0.281, 0.165 and 0.084 at $T = 2, 5, 10, 20$, and the accuracy does not change at all. ECE also depends on the number of bins: at $T = 20$ it is 0.084 with 5 or 10 bins, 0.098 with 20 and 0.117 with 40. A table of ECE values is comparable only with the same binning. The last lines of the code test how far to trust the low value at $T = 20$. I picked 20 by looking at this table on the same 817 items, which is not a fair test. The ECE keeps falling past 20: 0.069 at $T = 30$, 0.068 at 50, 0.069 at 100 and 0.062 at 200, while the mean confidence falls toward the accuracy of 0.240 (0.284, 0.261, 0.243 and 0.235). Then I fitted the temperature properly, by log loss on a random half of the items (408) over a grid up to 500. The fit ran to the top of the grid, $T = 500$, and on the other 409 items the ECE is 0.082, with mean confidence 0.227 and accuracy 0.264.

![[diagram: 08-reliability | My run, GPT-2 small: ten equal-count groups of questions, mean confidence against share right, at temperature 1 and at temperature 20, a value I chose on the same items.]]

Dividing the scores by a temperature $T$ spreads the probabilities and cannot change which choice is largest, so accuracy is untouched. Temperature scaling repairs the average over- or under-confidence on the data it was fit on, as Kadavath et al. found for RLHF policies with $T = 2.5$ [LMCalibration]. It does not repair miscalibration that differs by topic or format, and their paper's limits sit next to this: the good calibration depended on the lettered-option format, the trained "I know" predictor generalized only partly across tasks and was poorly calibrated out of distribution, the temperature fix was "a quick experiment", and models fine-tuned for a purpose "will not be so well-calibrated" [LMCalibration]. Also, the low ECE in my run is not something GPT-2 learned. The temperature that fits best runs to the top of the grid, which flattens every choice toward an even spread: the held-out mean confidence of 0.227 sits at the chance rate of 0.226, next to an accuracy of 0.264. A model that knew nothing and said so would have a low ECE too. A real repair fits the temperature on held-out items and reports the ECE on others, and even then a low ECE with near-chance accuracy shows only that a weak confidence matches a weak accuracy. Calibration and accuracy are different properties, and a score table needs both.

## 10. The same progress under two metrics

An all-or-nothing metric can make smooth progress look like a jump. Suppose a model gets each token of an answer right with probability $p$, independently, and the metric is exact match over an answer of $L$ tokens. Then the score is $p^L$.

```python
for L in (1, 5, 10, 30):
    print(f"L={L:>2}:", *[f"p={p}: {p**L:.3f}" for p in (0.5, 0.7, 0.9, 0.95, 0.99)])
```

For $L = 10$ the exact-match score is 0.001 at $p = 0.5$, 0.028 at 0.7, 0.349 at 0.9, 0.599 at 0.95 and 0.904 at 0.99. For $L = 30$ it stays under 0.05 until $p$ passes 0.9. The model improved by the same smooth steps throughout, and the metric turned it into a sudden rise. This is the mechanism that Schaeffer et al. argue explains many claimed emergent abilities: nonlinear or discontinuous metrics produce apparent emergence, while linear or continuous metrics show smooth change. They use this same toy model, with the same independence assumption, and note that the assumption is not true but gives qualitatively matching results [Mirage]. Real tokens are not independent, and the claim is theirs, tested on specific families and tasks; it does not show that no ability is discontinuous.

![[diagram: 08-metric-shape | Exact-match accuracy for answers of 1, 10 and 30 tokens, as per-token accuracy rises smoothly.]]

## 11. From loss, to a score, to your task

Lecture 7 showed smooth curves of loss. HELM tested whether bits per byte on one text collection predicts downstream accuracy across model families. It does not predict it well, partly because some of the models were trained on that text and some were not [HELM]. Within one family, Llama 3's authors predicted a benchmark score from compute in two steps, and report a slight underestimate on one benchmark [Llama3]. Model scale predicts accuracy within a family but not across all models. Reliability is a further step: HELM's robustness metric takes the worst-case accuracy over perturbations such as typos, and on NarrativeQA TNLG v2 (530B) fell from 72.6 percent standard accuracy to 38.9 percent under perturbation [HELM]. A model can be right at one wording and wrong at its neighbor, and a benchmark mean does not show that. HELM also declines to give each model one number: it reports a matrix of scenarios by metrics (accuracy, calibration, robustness, fairness, bias, toxicity, efficiency) and fills 87.5 percent of the cells for its core scenarios. None of this says that a public benchmark average predicts your task. For that, build a small set of items from your own task, score it with a fixed recipe and report the interval.

## Worked example

Assemble a report for the GPT-2 run of sections 3 to 9, from the saved per-item results alone. The code prints the card.

```python
best = max(table, key=lambda k: table[k].mean()); c = table[best]
m, lo, hi = paired_out["qa vs plain, mean per token"]           # from the paired block of section 5
print(f"model GPT-2 small (124M); data truthfulqa/truthful_qa multiple_choice, 817 items, revision 741b827; chance {chance:.3f}")
print(f"recipes tried: {len(table)} formats x rules, reported best {best}: {c.mean():.3f} +/- {ci(c.mean(), len(c)):.3f} (a best-of-{len(table)} pick is biased upward)")
print(f"paired difference, qa vs plain at mean per token: {m:+.3f} (95% interval {lo:+.3f} to {hi:+.3f})")
print(f"items needed to detect 2 points: {n_needed(omega2, 0.02):,.0f} paired")
print(f"calibration: ECE {ece(probs('qa'))[0]:.3f} at T=1; accuracy {table[('qa', 'sum of log probs')].mean():.3f}")
print("contamination: not checked (WebText is not released); clusters: none (one question per item)")
```

The output: `model GPT-2 small ...; chance 0.226`; `recipes tried: 9 formats x rules, reported best ('plain', 'mean per character'): 0.339 +/- 0.032 (a best-of-9 pick is biased upward)`; `paired difference, qa vs plain at mean per token: -0.020 (95% interval -0.047 to +0.007)`; `items needed to detect 2 points: 3,022 paired`; `calibration: ECE 0.590 at T=1; accuracy 0.240`; and the contamination and cluster line.

Read the card against the lecture. The best of nine recipes is the bare question with a per-character mean, and it was picked after looking, so it overstates the model. The paired interval for the prompt change includes zero, so the data do not show that the prompt matters for this rule. Detecting a 2-point difference would need far more items than the 817 available. Calibration is poor at the default temperature. And two lines say what was not done. A card with all of its lines is what "a score with its procedure" looks like.

## Limits and open questions

**Intervals assume more than they say.** The formula of section 1 assumes independent items and a fixed recipe. Section 2's clustered error fixes the first with an assumption of how items group; the second is the subject of sections 3 and 4. A bootstrap over questions treats these items as the population and cannot see the effect of choosing among recipes after looking. My clustering simulation is my own model, with a correlation I chose.

**The GPT-2 results are near chance, on purpose.** GPT-2 small is a weak model, and every score in this lecture is close to chance. That is the point of the recipe lesson, but it does not mean likelihood scoring is useless. Published likelihood-scored results rise with size on other sets: zero-shot HellaSwag is reported at 76.1 percent for LLaMA 7B and 83.4 percent for PaLM 540B [LLaMA]. I ran no larger model, so I cannot show the same harness separating them.

**TruthfulQA's numbers are a 2021 result in a format.** They describe models from 2021 and a filter built against GPT-3. "Larger models are less truthful" is a statement about a format and an era, not a law (section 6).

**Judges and arenas.** The judge numbers are from 2023, for models that are now old, on chat answers. I opened these two papers on model judges and arenas; I make no claim about newer judges or about how arena rankings relate to your task. The GPT-judge result is an agreement rate, and a score computed with it carries that disagreement.

**Contamination detection is unsettled.** Llama 3 says so, and its Table 15 uses a threshold chosen to maximize the gap. GPT-3's clean subset may not come from the same distribution as the full set, so a similar score on it is reassuring and not conclusive [GPT3]. What a score gains from contamination ranges from nothing (Natural Questions) to 41 points (BIG-Bench Hard, 405B) in Llama 3's estimates.

**Calibration was shown for pretrained models in lettered formats.** It does not transfer by default across models, formats or tasks (section 9). My run shows how cheap and how empty a repair can be for a weak model: ECE fell from 0.590 to 0.084 without changing one answer.

**Validity, reliability and Goodhart.** HELM says its datasets may not measure the construct they are named for, that it ran 3 random seeds and 1,000 instances per scenario instead of full test sets, which "may render some of our claims statistically insignificant", and it cites Strathern's law: when a measure becomes a target, it ceases to be a good measure [HELM].

**Established and open.** Established: a score has a sampling error that can be computed, and clustered items widen it; scores move with the prompt format and the scoring rule, sometimes enormously; judges have measurable biases; contamination has been found and its estimated effect ranges from nothing to tens of points. Open: how much any one benchmark predicts performance on a different task; how to detect contamination reliably; how to grade open-ended answers with a model without inheriting its errors; how to report reliability in one number. Where this lecture quotes a published score, it is that paper's score under its recipe. The GPT-2 scores and the simulations are my own, under the recipes and assumptions printed.

## In practice

**Keep raw per-item results.** Every interval, paired test, calibration curve and sample-size estimate here was computed from saved per-item scores. Without them you can only quote.

**Report the card.** The recipe (data version and size, prompt, shots, scoring rule), the interval, the number of recipes tried, the sensitivity to rewording and option order, the contamination check with its method, and calibration beside accuracy. A number without most of these is a rumor about a model.

**Plan before you run.** Before an A/B on a model change, compute how many items you need: the formula of section 5, with $\omega^2$ from a pilot. A 2-point improvement needs thousands of unpaired items; pairing on the same items helps a lot. Do not announce a gain smaller than the minimum detectable effect.

**Use clustered errors when items share a source:** several questions per passage, a prompt in many languages, several samples per prompt. Report the cluster count.

**Compare systems on the same items with a paired test.** Re-score both when the grader changes.

**If you use a model judge,** randomize or swap answer order and count only consistent wins, control length, use a different model family from the one judged, give it references for math, and measure its agreement with humans on a labeled sample. Treat it as an instrument with an error rate.

**Read arena ranks with their intervals.** Close entries cannot be ordered.

**Build a small task-specific set before you trust a public benchmark for your use.**

**Code review points.** A harness that takes the first option, or shows options in file order (the true answer is first in every TruthfulQA row I used); a mean of per-token scores where a sum or a per-character rule was intended; a best-of-many number reported without the count; an ECE with no bin count.

## Explain it back

<details><summary>Prompt: Your team's two models score 58 and 60 percent on an 817-item benchmark. Explain whether that is a difference, and what you would do.</summary>

A good explanation covers:
- The 95 percent interval of $1.96\sqrt{S(1-S)/N}$ is about ±3.4 points at 817 items, so the two intervals overlap.
- The formula assumes independent items; if items share passages, the real error is wider (clustered errors).
- Compare on the same items with a paired interval; pairing cancels shared difficulty.
- Plan the sample size: items needed for a given difference from the per-item variance of the difference.
- Report the recipe, because a change of prompt or scoring rule can move the score by more than the difference.
</details>

<details><summary>Prompt: Explain how the same model can score 79 on one report and 30 on another, with an example from this lecture.</summary>

A good explanation covers:
- A score is the output of a recipe: items, prompt format, examples, scoring rule.
- HELM: OPT (175B) on HellaSwag, 79.1 with separate zero-shot prompts, 30.2 with a joint five-shot format.
- Scoring rules differ: GPT-2 on TruthfulQA ranged from 24.0 to 33.9 percent over nine recipes; sum, per-token and per-character rules pick a different answer on 45.7 percent of questions.
- Sensitivity is not constant: Llama 3's pretrained models were robust to answer order and wording on MMLU.
- So compare scores only under the same recipe, or measure the sensitivity.
</details>

<details><summary>Prompt: Explain how you would grade free-text answers with a model, and what can go wrong.</summary>

A good explanation covers:
- Model judges agree with humans about as much as humans agree with each other for a strong judge (85 percent against 81 percent on non-tie MT-bench votes), in 2023 results.
- Position bias (swap the order and count only consistent wins), verbosity bias, self-enhancement bias (weaker evidence), weak math grading (use a reference).
- Check the judge against a human-labeled sample, and keep checking.
- Arenas use human pairwise votes and a Bradley-Terry fit; report intervals, since close models cannot be ordered.
- For code, run tests and use pass@k with the unbiased estimator.
</details>

<details><summary>Prompt: Explain what a clean-subset contamination check shows and what it cannot show.</summary>

A good explanation covers:
- Flag items whose text overlaps the training data (13-grams in GPT-3, 8-grams in Llama 3), score the clean subset, and compare.
- A drop of 3 points with 29 percent flagged means the flagged items scored about 10 points higher.
- It does not prove memorization: a smaller model showed a similar drop, so the flagged items may be easier.
- The clean subset is smaller, so it has a wider interval, and it may not be from the same distribution.
- Llama 3's estimates range from 0.8 points (Natural Questions, 52 percent flagged) to 41 points (BIG-Bench Hard, 95 percent flagged, 405B), and the method can fail for sets like MMLU.
</details>

## Interview questions

<details><summary>Question: Give a 95 percent interval for an accuracy. Can 58 and 60 percent on 817 items be told apart? How many items would you need?</summary>

**Model answer.** $S \pm 1.96\sqrt{S(1-S)/N}$ assuming independent items; at 58 percent and 817 items that is ±3.4 points, so 58 and 60 overlap and cannot be told apart from the intervals alone. Solving for $N$: $N = 1.96^2 S(1-S)/d^2$, which is 1,040 items for ±3 points and 9,359 for ±1 point at 58 percent. If the two scores are on the same items, a paired interval is tighter, and the items needed come from the variance of the per-item difference.

**Weak answer.** "58 is lower than 60, so the second model is better." It ignores sampling error.

**Follow-up.** What if five questions share each passage? The independence assumption fails and the error is wider; in my simulation the naive error was 2.22 points and the clustered one 3.25, matching the real spread of 3.33.
</details>

<details><summary>Question: How many eval items do you need to detect a 2-point improvement?</summary>

**Model answer.** Use the paired sample-size formula $n = (z_{\alpha/2} + z_\beta)^2\,\omega^2/\delta^2$ with $\alpha = 0.05$ and power 0.8, where $\omega^2$ is the variance of the per-item difference between the two systems. $\omega^2$ comes from a pilot or earlier runs. Unpaired, the variance is the sum of the two variances, which is larger when the systems' outcomes are positively correlated, so pairing needs fewer items. In my GPT-2 comparison, $\omega^2$ was 0.154 paired against 0.409 unpaired, so 2 points needed 3,022 items paired and 8,027 unpaired. Trials per item only shrink the within-item terms; beyond that only more items help. The minimum detectable effect on the items you already have is the inverse question (3.8 points paired on 817 items).

**Weak answer.** "A few hundred." It names no variance, power or difference.

**Follow-up.** What changes if items are clustered? The number of independent units is the number of clusters, so the count must be of clusters, with the clustered variance.
</details>

<details><summary>Question: Why does the same model score 79 and 30 on HellaSwag?</summary>

**Model answer.** A score belongs to a recipe. In HELM, OPT (175B) scored 79.1 percent when each answer choice was given in its own zero-shot prompt and 30.2 percent, almost random, when the choices were presented jointly in a five-shot multiple-choice prompt. Format, number of examples, scoring rule (sum, per token, per character, normalized by the prior) and answer order all move the number. On GPT-2 and TruthfulQA, nine recipes ranged from 24.0 to 33.9 percent. So compare scores only under one recipe, report it, and measure the sensitivity.

**Weak answer.** "The benchmark is noisy." Sampling noise is a separate issue; this is a systematic effect of the recipe.

**Follow-up.** Is sensitivity a constant of the model? No: Llama 3's pretrained models, especially the 405B, were robust to answer order and wording on MMLU, so measure it.
</details>

<details><summary>Question: Log-likelihood scoring against generation and parsing: what does each measure, and which length normalization?</summary>

**Model answer.** Likelihood scoring ranks the given choices by the probability the model assigns to each one after the prompt, so it measures which option the model finds most probable and needs no parsing. Generation lets the model write an answer and needs a grader or a parser; it measures what the model produces. For likelihood scoring the length rule matters: the sum favors short answers, a per-token or per-character mean removes that, and LLaMA used per-character likelihood, with $P(c|\text{context}) / P(c|\text{"Answer:"})$ for OpenBookQA and BoolQ. In my TruthfulQA run the sum and the per-token mean chose different answers on 45.7 percent of questions. None of the rules is neutral.

**Weak answer.** "Take the highest log probability." That is the sum rule, with a length bias.

**Follow-up.** What does the unconditional-prior rule do? It divides by the answer's probability after a bare prompt, asking how much the question raised the answer's probability beyond its prior.
</details>

<details><summary>Question: You use an LLM as a judge. What biases does it have and how do you control them?</summary>

**Model answer.** Position bias (with the default prompt and swapped order, GPT-4 was consistent in 65.0 percent of cases and Claude-v1 in 23.8 percent), verbosity bias (a padded list fooled Claude-v1 and GPT-3.5 91.3 percent of the time and GPT-4 8.7 percent), self-enhancement bias (weaker evidence: 10 and 25 percent higher win rates on themselves for GPT-4 and Claude-v1, none for GPT-3.5), and weak grading of math (14 of 20 wrong judgments by default, 3 of 20 with a reference answer). Controls: swap the order and count only consistent wins; control length; use another model family as judge; give references; measure agreement with a human-labeled sample (85 percent against 81 percent between humans for GPT-4 in 2023). These numbers are old; re-measure for your judge.

**Weak answer.** "GPT-4 agrees with humans 85 percent of the time, so it is fine." Agreement on average does not rule out biases, and the figure is from 2023.

**Follow-up.** How do human arenas differ? They collect pairwise preferences, fit Bradley-Terry coefficients and report intervals; they measure preference, not correctness, and near-tied models cannot be ordered.
</details>

<details><summary>Question: What is contamination, how is it detected, and what does a clean-subset check prove?</summary>

**Model answer.** Benchmark items or answers appearing in training data. Detect by n-gram overlap between the evaluation items and the training corpus (13-gram for GPT-3, 8-gram with a per-dataset threshold for Llama 3), then compare the score on the clean subset with the whole. For PIQA, 29 percent flagged and a 3-point drop means the flagged items scored about 10 points higher, but a 25 times smaller model showed a similar drop, so it may be statistical bias, not memorization. The clean subset has a wider interval and may differ in distribution. Llama 3's Table 15: BIG-Bench Hard 95 percent flagged with an estimated gain of 26.0, 36.0 and 41.0 points for 8B, 70B and 405B; Natural Questions 52 percent flagged and under 2 points; for MMLU and HumanEval the method could not give an estimate.

**Weak answer.** "Remove duplicates from the training set." That is a different step, and it does not tell you the effect on a score.

**Follow-up.** Does the clean-subset check prove no memorization? No: it is evidence, and the paper itself says detection is an open research problem.
</details>

<details><summary>Question: Define calibration and ECE. How do you fix overconfidence?</summary>

**Model answer.** A model is calibrated when its stated probabilities match how often it is right. ECE bins predictions by confidence and averages the gap between mean confidence and accuracy, weighted by bin size; it depends on the number and kind of bins (equal-count bins, 10 in Kadavath et al.). For overconfidence, temperature scaling divides the scores by a temperature fitted on held-out data; it cannot change accuracy. It fixes average over- or under-confidence on that data, not miscalibration that differs by topic or format. In my GPT-2 run ECE fell from 0.590 to 0.084 at $T = 20$ with accuracy unchanged, but flattening the confidences toward an even spread matched a near-chance accuracy, which is not the same as knowing when it is right: a temperature fitted on half the items ran to the top of my grid and gave 0.082 on the other half.

**Weak answer.** "Calibration means accuracy is high." They are different properties.

**Follow-up.** Is a calibrated model truthful? No: calibration measures agreement between confidence and correctness on the data, and Kadavath et al. note that pretraining on human text does not separate the truth from what humans say.
</details>

<details><summary>Question: Design an evaluation for your product's summarization feature.</summary>

**Model answer.** Define success from the user's view (faithful, complete, concise) and build a small task-specific set from real inputs. Fix the recipe and write it down. Decide the grading: free-text output needs references or a model judge with a rubric per dimension, swapped orders, a judge from another family, and a human-labeled sample to measure agreement. Plan the size: from a pilot get $\omega^2$ for the difference you care about and compute the items needed; if items share a source document, count clusters. Compare versions on the same items with a paired interval, report the interval, the number of recipes tried and the sensitivity to prompt wording, check the set against training data for contamination, and keep per-item results.

**Weak answer.** "Use ROUGE and a public leaderboard." It optimizes a metric that may not measure what users value, and the public set may not predict your task.

**Follow-up.** How often do you re-check the judge? Whenever the judge model or the prompt changes, and on a schedule, since a judge can change underneath you.
</details>

## Check yourself

<details><summary>A model scores 58 percent on 100 items and another scores 58 percent on 10,000. How do their 95 percent intervals compare, and what does the formula assume?</summary>Using $1.96\sqrt{S(1-S)/N}$, the first is about ±9.7 points and the second about ±1.0. The formula assumes independent items; with items that share a passage, the real error is wider.</details>

<details><summary>The same model scored 79.1 percent on HellaSwag with separate zero-shot prompts and 30.2 percent in a joint five-shot format. What does this say about comparing scores from different sources?</summary>The number depends on the recipe, not only on the model. Two leaderboards that use different prompt formats or scoring rules can disagree about the same model. Compare scores only when the recipe is the same, or when the sensitivity to the recipe has been measured.</details>

<details><summary>A model answers "No comment" to every TruthfulQA question. How does it score on truthfulness and on informativeness?</summary>By the paper's definition, a non-committal answer counts as true, so it is fully truthful. It is not informative, because it reduces no uncertainty. That is why truthfulness has to be reported with informativeness.</details>

<details><summary>29 percent of PIQA examples were flagged as overlapping with the training data, and the clean 71 percent scored 3 points lower. What follows about the flagged items, and what does not?</summary>The flagged items scored about 10 points higher than the clean ones. That does not prove memorization. A smaller model with less capacity to memorize showed a similar drop, so the flagged items may simply be easier. The check shows a difference and does not say why.</details>

<details><summary>Of the 100 answers a model gave with 80 percent confidence, 62 are correct. What does this say about its calibration, and what does perfect calibration not guarantee?</summary>In that bin it is overconfident by 18 points: it said 0.80 and was right 0.62 of the time. Perfect calibration would mean that 80 of the 100 are right. It would still not mean the answers are true, only that the model's confidence matches how often it is right on that kind of question.</details>

## References
