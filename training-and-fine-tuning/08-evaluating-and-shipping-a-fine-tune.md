---
format: 2
course: training-and-fine-tuning
order: 8
slug: evaluating-and-shipping-a-fine-tune
title: Evaluating and shipping a fine-tune
promise: Decide whether a fine-tune is good enough to ship, with a ship rule written before training, held-out sets, a fair baseline, a paired comparison, a capability floor, a checkpoint chosen on the evaluation, tests that run in CI, and a rollout with a way back.
visibility: public
video: false
minutes: 62
objectives:
  - Write a ship rule before training, with a task gain, a parse-failure limit, a capability floor and a slice check, and say why changing it afterwards invalidates the result
  - Compare a fine-tune with the best prompt-only baseline on the same items with a paired interval and an exact test, compute how many items a gain needs from the share of items on which two systems disagree, and keep parse failures apart from accuracy
  - Apply controls (both orders, length control, a human-labeled agreement sample) to a model judge, and a non-inferiority rule to a capability floor
  - Choose a checkpoint by a rule on the evaluation and not on validation loss, read the test set once, and write the CI tests that catch a missing end-of-turn label, a drifted serving prompt and a test ticket in the training set
  - Fill in a model card and a release checklist, plan a shadow, canary, rollback and monitoring, and compute what the whole exercise costs from stated, dated assumptions
prerequisites: [supervised-fine-tuning, preference-tuning, reasoning-post-training]
sources:
  - { id: OpenAIOpt, title: "Optimizing LLM Accuracy (OpenAI API documentation, read 25 November 2026)", url: "https://developers.openai.com/api/docs/guides/optimizing-llm-accuracy", used_for: "an evaluation set with ground truth as the output of the prompt stage; 20+ questions as a starting baseline; a hold-out set to detect overfitting; start fine-tuning from 50+ examples; techniques stack" }
  - { id: AnthropicEvals, title: "Define success criteria and build evaluations (Anthropic documentation, read 25 November 2026)", url: "https://platform.claude.com/docs/en/test-and-evaluate/develop-tests", used_for: "specific, measurable, achievable and relevant criteria; the F1-at-least-0.85 example on a held-out set; multidimensional criteria; edge cases in the evaluation" }
  - { id: ErrorBars, title: "Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations (Miller, arXiv 2411.00640, 4 Nov 2024)", url: "https://arxiv.org/abs/2411.00640", used_for: "paired differences: Var(paired) = Var(unpaired) - 2 Cov / n; the paired standard error; the sample-size formula used in section 4" }
  - { id: JudgeBias, title: "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (Zheng et al., arXiv 2306.05685, NeurIPS 2023)", url: "https://arxiv.org/abs/2306.05685", used_for: "Table 2 (position consistency), Table 3 (repetitive-list attack), section 3.4 (swapping positions), section 4.2 (85% against 81% agreement)" }
  - { id: LCAlpaca, title: "Length-Controlled AlpacaEval: A Simple Way to Debias Automatic Evaluators (Dubois et al., arXiv 2404.04475, 6 April 2024)", url: "https://arxiv.org/abs/2404.04475", used_for: "equation 1 (logistic regression with model, length and instruction terms), equation 2 (zeroing the length term), Table 1 (correlation with Chatbot Arena 0.94 to 0.98)" }
  - { id: LengthRLHF, title: "A Long Way to Go: Investigating Length Correlations in RLHF (Singhal et al., arXiv 2310.03716, 5 Oct 2023)", url: "https://arxiv.org/abs/2310.03716", used_for: "abstract: a purely length-based reward reproduces most downstream RLHF improvements over supervised fine-tuned models" }
  - { id: SelfPref, title: "LLM Evaluators Recognize and Favor Their Own Generations (Panickssery, Bowman and Feng, arXiv 2404.13076, 15 April 2024)", url: "https://arxiv.org/abs/2404.13076", used_for: "abstract: self-recognition and self-preference, a linear correlation found by fine-tuning" }
  - { id: Holdout, title: "Generalization in Adaptive Data Analysis and Holdout Reuse (Dwork et al., arXiv 1506.02629, 8 June 2015)", url: "https://arxiv.org/abs/1506.02629", used_for: "abstract: reusing a holdout set adaptively can overfit it" }
  - { id: TrainerDocs, title: "Trainer and TrainingArguments (Hugging Face Transformers documentation, main branch, read 25 November 2026)", url: "https://huggingface.co/docs/transformers/main/en/main_classes/trainer", used_for: "load_best_model_at_end and metric_for_best_model, which defaults to the loss" }
  - { id: InstructGPT, title: "Training language models to follow instructions with human feedback (arXiv 2203.02155)", url: "https://arxiv.org/abs/2203.02155", used_for: "appendix C.1: SFT models overfit on validation loss after 1 epoch, yet more epochs helped the reward-model score and human ratings; model selection on the reward-model score" }
  - { id: LIMA, title: "LIMA: Less Is More for Alignment (arXiv 2305.11206)", url: "https://arxiv.org/abs/2305.11206", used_for: "section 3 and appendix B: perplexity does not correlate with generation quality; checkpoints chosen by hand on a 50-example development set" }
  - { id: Luo, title: "An Empirical Study of Catastrophic Forgetting in Large Language Models During Continual Fine-tuning (arXiv 2308.08747)", url: "https://arxiv.org/abs/2308.08747", used_for: "forgetting is generally observed in models from 1B to 7B parameters and intensifies with scale in that range" }
  - { id: ModelCards, title: "Model Cards for Model Reporting (Mitchell et al., arXiv 1810.03993, 5 Oct 2018)", url: "https://arxiv.org/abs/1810.03993", used_for: "abstract: intended use, performance characteristics under varied conditions, evaluation procedures" }
  - { id: HubCards, title: "Model Cards (Hugging Face Hub documentation, read 25 November 2026)", url: "https://huggingface.co/docs/hub/model-cards", used_for: "what a card should describe; base_model metadata and the adapter, finetune, merge and quantized relations; datasets and evaluation results metadata" }
  - { id: Canarying, title: "Canarying Releases (Google SRE Workbook, chapter 16, read 25 November 2026)", url: "https://sre.google/workbook/canarying-releases/", used_for: "canary and control; a 5% canary at a 20% error rate; attributable metrics; before/after evaluation is risky; gradual canary; traffic teeing" }
  - { id: AnthropicPricing, title: "Pricing (Anthropic Claude API documentation, read 25 November 2026)", url: "https://platform.claude.com/docs/en/about-claude/pricing", used_for: "list prices per million tokens for Claude Sonnet 5.5 (2 USD input, 10 USD output per million tokens) and Claude Haiku 5.5 (0.10 USD input, prompts up to 100,000 tokens); the 50% batch discount" }
  - { id: LambdaPricing, title: "GPU cloud pricing (Lambda, read 25 November 2026)", url: "https://lambda.com/pricing", used_for: "on-demand H100 SXM at 4.69 to 4.89 USD per GPU-hour by plan size; the plan with 26 vCPUs at 4.89 USD" }
  - { id: H100, title: "NVIDIA H100 Tensor Core GPU (NVIDIA product page, read 25 November 2026)", url: "https://www.nvidia.com/en-us/data-center/h100/", used_for: "bf16 tensor core 1,979 teraFLOPS with sparsity; half of that is the dense figure used in section 12" }
checked: 2026-11-25
---
## In brief

Think of a clinical trial. Before the first dose, the team writes down what counts as better, what the new treatment is compared with (the standard treatment, not nothing), how many patients make a difference visible, and what safety limits stop the trial. They do not pick the endpoint after they see which one looked good, and the patients who help them choose a dose are not the patients who decide whether the drug is approved.

A fine-tune is a change you ship, and shipping it is the same kind of decision. Training is the cheap part. The expensive part is knowing, before you take the risk, what "good enough" means and how you will find out. That takes a ship rule written before training; held-out sets that no training run sees; a baseline that got as much effort as the fine-tune; a comparison on the same items, with an error bar that says whether a gain is real; a small check that the model did not forget what it used to do; a checkpoint chosen by the thing you care about and not by the training loss; tests that catch the dull bugs (a missing stop token, a drifted template, a test ticket in the training data); and a rollout that can be reversed.

This lecture builds that exercise piece by piece and then runs all of it once, on a small real task with GPT-2 small. The model is weak and the task is a toy, so treat the numbers as a demonstration of the method and not as a result about fine-tuning.

Where the analogy breaks: a trial is run once, but a model evaluation can be rerun a thousand times on the same items, and that is exactly how people fool themselves. Every look at the test set spends a little of what it can tell you. And the patients change after launch: the inputs drift, so the trial never fully ends.

## 1. Pick the lever, then write the ship rule

Lecture 4 (section 2) gave the short rule. Facts that change or must be cited go to retrieval. Format, style, a schema or a skill are candidates for fine-tuning after a prompt baseline fails. A big model's behavior in a small, cheap model is distillation. The rule hides a step that comes first: you can only say a lever failed if you measured it, and each lever is compared with something specific.

| Lever | Choose it when the measurement says | Compare it with |
|---|---|---|
| Prompt (instructions, examples, structured output) | The baseline is near the target, or fails in ways a clearer prompt fixes | The prompt you would write with the effort you plan to spend on the fine-tune |
| Retrieval | The failures are missing, stale or uncitable facts | The same prompt without the retrieved text |
| Fine-tuning | The failures are consistent in format or behavior after the best prompt, or a long prompt is paid for on every call | The best prompt-only baseline, on the same items |
| Distillation | A larger model already does the task well enough and a smaller one must do it cheaper | The teacher on the same items (the ceiling), and the best prompted small model |

OpenAI's guide says the output of the prompt stage is "a good prompt with an evaluation set of questions and ground truth answers", and that 20 or more questions, with the failures read one by one, is the right baseline before more advanced methods [OpenAIOpt]. It advises a hold-out set kept for evaluation after training, to detect overfitting, and says the techniques stack: a context problem and a behavior problem together may mean fine-tuning plus retrieval in production [OpenAIOpt]. So the evaluation exists before the first training run, because it is how you choose the lever.

Then write the **ship rule**: a short statement of what the fine-tune has to show, signed before any run. Five clauses cover most cases.

1. **Task.** On the test set, the lower end of the 95% interval of the paired gain over the best prompt-only baseline is at least some number of points.
2. **Format.** Parse failures are at most some small share of outputs, counted apart from accuracy.
3. **Floor.** A fixed general-capability suite does not fall by more than a margin, before against after.
4. **Slices.** No slice that matters is worse than the baseline by more than a margin.
5. **Cost and latency.** Tokens per request, a latency percentile and the price per thousand requests are inside the budget.

Anthropic's guide asks for success criteria that are specific, measurable, achievable and relevant; its good example is an F1 score of at least 0.85 on a held-out set of 10,000 posts, with criteria on several dimensions at once [AnthropicEvals]. The thresholds in this lecture's toy are my choices; yours are a product decision. Write them first, because a rule written after the numbers is only a description of them.

## 2. Build the held-out evaluation before training

An evaluation has three jobs, and one set cannot do all three. The **training set** moves the weights. The **dev set** chooses: the prompt, the recipe, the checkpoint. It is read many times. The **test set** decides: ship or not. It is read once, for finalists you named in advance. A fourth, small set is the **floor** (section 6): general tasks the model should keep doing. The diagram shows who may do what.

![[diagram: 08-eval-sets | Four sets, four jobs: the dev set and the floor pick and veto candidates and are read often, the test set decides once.]]

Where do the items come from? Sampled and labeled production inputs are best, because they are the distribution you will serve. Expert-written items cover cases the logs lack. Model-written items are cheap but inherit the writer's habits (lecture 1, section 11). Whatever the source, three properties matter. **Size** follows from the statistics of section 4, not from habit. **Stratification** means you label the slices that matter (rare classes, long inputs, a new customer's phrasing) so you can report each; a good average can hide a failed slice. **Isolation** means that no item appears in any training set; lecture 1 (section 10) teaches the decontamination procedure, and here it becomes a test in CI (section 8). Reusing one holdout again and again is itself a leak: a holdout reused adaptively can be overfit [Holdout], which is why the test set is read once and refreshed when production changes.

The toy task for the rest of this lecture is mine. A support ticket has to be routed to one of five queues, and the reply must be a JSON object, `{"queue": "billing"}`. Each ticket has three clauses from its queue's phrase list, one of which is swapped for a distractor from another queue 35% of the time, so a reader can always see the right queue; then 5% of the labels are wrong on purpose, so 0.95 is the best any system can score. The training set uses six phrasings per queue. The dev and test sets are about 30% **rephrased**: the same meanings in words the training set never uses, a stand-in for traffic that has drifted. The file is printed whole, because the tests of section 8 import it.

```python
# file: task.py     (my synthetic task: route a support ticket to a queue; every number in this lecture is about this toy)
import json, random
LABELS = ["billing", "shipping", "login", "bug", "feature"]
CLAUSES = {     # the phrasing the training set uses: six clauses per queue
 "billing": ["I was charged twice this month", "my invoice shows the wrong amount", "please refund my last payment", "the card on file was declined", "I need a receipt for my order", "my plan price went up"],
 "shipping": ["my package has not arrived", "the tracking page shows no update", "the parcel was left at the wrong address", "delivery is two weeks late", "the box arrived damaged", "I need to change my delivery date"],
 "login": ["I cannot sign in to my account", "the password reset email never came", "my account is locked", "the two-factor code is rejected", "I forgot my username", "the login page keeps reloading"],
 "bug": ["the app crashes when I open settings", "the export button does nothing", "the page shows an error code", "my saved work disappeared", "the search returns nothing at all", "the screen freezes after the update"],
 "feature": ["please add a dark mode", "it would help to export to a spreadsheet", "can you support more languages", "I would like a weekly summary email", "please let me tag items", "an option to pin favorites would be great"],
}
REPHRASED = {   # the same six meanings per queue in words the training set never uses: a stand-in for traffic that has drifted
 "billing": ["there is a duplicate charge on my statement", "the bill is higher than quoted", "I want my money back for last month", "my payment method keeps failing", "where do I find my tax invoice", "the subscription fee changed without notice"],
 "shipping": ["the courier never delivered my order", "no tracking updates for days", "my order went to the wrong house", "the shipment is badly overdue", "the item was crushed in transit", "can the drop-off day be moved"],
 "login": ["I am unable to log in", "no reset link has arrived by email", "my profile is suspended", "the verification code does not work", "I lost my user name", "signing in just loops back to the start"],
 "bug": ["the program quits as soon as I tap preferences", "clicking download has no effect", "an error message appears on every page", "everything I saved is gone", "lookups come back empty", "it hangs since the latest release"],
 "feature": ["I wish there were a night theme", "could we get a csv download", "please offer other languages", "a digest email every week would be nice", "let us add labels to entries", "allow starring of favorites please"],
}
OPENERS = ["Hi,", "Hello,", "Hey team,", "Good morning,", "Please help:", ""]
CLOSERS = ["Thanks.", "This is the second time I write.", "I have been a customer for years.", "Please reply soon.", "", "", ""]

def make(rng, rephrased=False):
    label = rng.choice(LABELS); pool = REPHRASED if rephrased else CLAUSES
    clauses = rng.sample(pool[label], 3)                                  # three clauses from the true queue ...
    if rng.random() < 0.35:                                               # ... one of them swapped for a distractor from another queue
        clauses[rng.randrange(3)] = rng.choice(pool[rng.choice([l for l in LABELS if l != label])])
    rng.shuffle(clauses)
    text = f"{rng.choice(OPENERS)} {'; '.join(clauses)}. {rng.choice(CLOSERS)}".strip()
    if rng.random() < 0.05: label = rng.choice([l for l in LABELS if l != label])     # 5% of the labels are wrong, so 0.95 is the ceiling
    return {"text": text, "label": label, "rephrased": rephrased}

def prompt_text(t): return f"Ticket: {t['text']}\nRoute:"                      # what every system, prompted or tuned, is shown
def answer_text(t): return " " + json.dumps({"queue": t["label"]})            # what a correct reply looks like

def normalize(text): return " ".join(text.lower().split())

def make_splits(seed=1, sizes=(("train", 300, 0.0), ("dev", 200, 0.3), ("test", 400, 0.3))):
    rng, seen, splits, dropped = random.Random(seed), set(), {}, 0
    for name, n, share_rephrased in sizes:
        splits[name] = []
        while len(splits[name]) < n:
            ex = make(rng, rephrased=rng.random() < share_rephrased); key = normalize(ex["text"])
            if key in seen: dropped += 1; continue                         # exact-duplicate decontamination across all splits
            seen.add(key); splits[name].append(dict(ex, id=f"{name}-{len(splits[name])}"))
    return splits, dropped
```

```python
from collections import Counter
splits, dropped = make_splits()
for name, items in splits.items():
    print(f"{name:5s} {len(items):4d} items  rephrased {sum(i['rephrased'] for i in items):3d}  labels {dict(sorted(Counter(i['label'] for i in items).items()))}")
print("duplicates dropped while sampling:", dropped)
print("example:", splits["dev"][0])
```

Output:

```text
train  300 items  rephrased   0  labels {'billing': 49, 'bug': 49, 'feature': 70, 'login': 67, 'shipping': 65}
dev    200 items  rephrased  69  labels {'billing': 40, 'bug': 37, 'feature': 36, 'login': 41, 'shipping': 46}
test   400 items  rephrased 111  labels {'billing': 72, 'bug': 68, 'feature': 81, 'login': 81, 'shipping': 98}
duplicates dropped while sampling: 6
example: {'text': 'Good morning, the tracking page shows no update; the parcel was left at the wrong address; I need to change my delivery date.', 'label': 'shipping', 'rephrased': False, 'id': 'dev-0'}
```

The sampler dropped 6 tickets that were exact copies of an earlier one in any split; without that step the same ticket could sit in both training and test. Real data needs the n-gram procedure of lecture 1, because near-copies are the common leak. The label counts are uneven (shipping is 98 of 400 test tickets), which matters later: a system that always says "shipping" would score 0.245 on this test set.

## 3. Baselines, and parse failures kept apart

A fine-tune does not have to beat nothing. It has to beat the best thing you could have done without training. Climb the ladder from the cheapest rung: the base model with the bare task; a prompt with instructions and a few fixed examples; more examples, or your API's structured-output mode; examples retrieved per request (here, the most similar labeled tickets); the previous release, if there is one. Keep three things equal across the rungs: the items, the decoding (greedy, at most 16 new tokens here) and the scoring. Let each system keep its own stop rule, because stopping is part of what is compared. A prompted base model needs a stop string (the first newline here); a fine-tuned model is trained to emit the end-of-sequence token and is served with that alone.

Scoring is strict. A reply is correct only if the whole text is one JSON object with the single key `queue` and one of the five names. Report **accuracy**, in which a reply that does not parse is wrong, and the **parse-failure rate** as separate numbers, and add a lenient accuracy that accepts the first queue name found anywhere. Together they locate the problem. If lenient accuracy is far above strict accuracy, the model knows the answer and breaks the format, which SFT on format examples fixes and a structured-output mode sometimes does too. If both are low, the model lacks the skill and a format fix will not help.

```python
import copy, json, re, torch, transformers
from transformers import AutoTokenizer, GPT2LMHeadModel
from task import LABELS, make_splits, prompt_text
torch.set_num_threads(6)
tok = AutoTokenizer.from_pretrained("gpt2"); EOS = tok.eos_token_id
NEWLINE = {i for t, i in tok.get_vocab().items() if "\u010a" in t}          # GPT-2 spells a newline "Ċ"
base = GPT2LMHeadModel.from_pretrained("gpt2")
splits, _ = make_splits()

@torch.no_grad()
def decode(model, prompts, prefix="", stop_at_newline=False, max_new=16, batch=25):
    """Greedy decoding. A prefix shared by all prompts is run once and its cache reused. Returns (text, why it stopped)."""
    model.eval(); P = len(tok(prefix)["input_ids"]) if prefix else 0
    shared = model(torch.tensor([tok(prefix)["input_ids"]])).past_key_values if prefix else None
    out = []
    for b in range(0, len(prompts), batch):
        ids = [tok(p)["input_ids"] for p in prompts[b:b + batch]]; B, L = len(ids), max(map(len, ids))
        x = torch.tensor([[EOS] * (L - len(i)) + i for i in ids])                                   # left-pad the prompts
        mask = torch.cat([torch.ones(B, P, dtype=torch.long), torch.tensor([[0] * (L - len(i)) + [1] * len(i) for i in ids])], 1)
        pos = (mask.cumsum(1) - 1).clamp(min=0)
        cache = None
        if shared is not None: cache = copy.deepcopy(shared); cache.batch_repeat_interleave(B)
        h = model(input_ids=x, attention_mask=mask, position_ids=pos[:, P:], cache=cache)
        gen, why, last = [[] for _ in range(B)], [None] * B, pos[:, -1]
        for _ in range(max_new):
            nxt = h.logits[:, -1].argmax(-1)
            for r in range(B):
                if why[r] is None:
                    t = int(nxt[r])
                    if t == EOS: why[r] = "eos"
                    elif stop_at_newline and t in NEWLINE: why[r] = "newline"
                    else: gen[r].append(t)
            if all(w is not None for w in why): break
            mask = torch.cat([mask, torch.ones(B, 1, dtype=torch.long)], 1); last = last + 1
            h = model(input_ids=nxt[:, None], attention_mask=mask, position_ids=last[:, None], cache=h.past_key_values)
        out += [(tok.decode(g), w or "length") for g, w in zip(gen, why)]
    return out

def parse(text):                                        # strict: the whole generation must be exactly {"queue": "<one of the five>"}
    try: d = json.loads(text)
    except ValueError: return None
    return d["queue"] if isinstance(d, dict) and list(d) == ["queue"] and d["queue"] in LABELS else None
def lenient(text):                                      # forgiving: the first queue name found anywhere in the text
    m = re.search("|".join(LABELS), text); return m.group(0) if m else None

def run(model, items, prompts, **kw):
    """One record per item: what the system wrote, why it stopped, and whether it was right."""
    recs = []
    for it, (text, why) in zip(items, decode(model, prompts, **kw)):
        pred = parse(text)
        recs.append({"id": it["id"], "rephrased": it["rephrased"], "label": it["label"], "raw": text, "stop": why,
                     "parsed": pred is not None, "correct": pred == it["label"], "lenient_correct": lenient(text) == it["label"]})
    return recs

def summary(recs):
    n = len(recs); ok = sum(r["correct"] for r in recs); bad = sum(not r["parsed"] for r in recs)
    return {"n": n, "accuracy": ok / n, "parse_fail": bad / n, "lenient_accuracy": sum(r["lenient_correct"] for r in recs) / n,
            "accuracy_if_parsed": ok / max(1, n - bad)}
```

```python
import math, random
from collections import Counter
from task import answer_text
HEAD = "Route each support ticket to one queue: billing, shipping, login, bug or feature. Answer in JSON.\n\n"
shot = lambda t: prompt_text(t) + answer_text(t) + "\n\n"

def fixed_shots(k, seed=0):                              # k/5 examples per queue, in a fixed shuffled order
    rng = random.Random(seed); ex = [t for q in LABELS for t in rng.sample([t for t in splits["train"] if t["label"] == q], k // 5)]
    rng.shuffle(ex); return HEAD + "".join(shot(t) for t in ex)

def bow(text): return Counter(re.findall(r"[a-z']+", text.lower()))
def cosine(a, b): return sum(a[w] * b[w] for w in a) / math.sqrt(sum(v * v for v in a.values()) * sum(v * v for v in b.values()))
train_bow = [bow(t["text"]) for t in splits["train"]]
def retrieved_prompt(t, k=5):                            # the k most similar training tickets as the examples, most similar last
    q = bow(t["text"]); best = sorted(range(len(train_bow)), key=lambda i: -cosine(q, train_bow[i]))[:k]
    return HEAD + "".join(shot(splits["train"][i]) for i in reversed(best)) + prompt_text(t)

dev = splits["dev"]
systems = {"5 fixed examples": lambda: run(base, dev, [prompt_text(t) for t in dev], prefix=fixed_shots(5), stop_at_newline=True),
           "10 fixed examples": lambda: run(base, dev, [prompt_text(t) for t in dev], prefix=fixed_shots(10), stop_at_newline=True),
           "5 retrieved examples": lambda: run(base, dev, [retrieved_prompt(t) for t in dev], stop_at_newline=True)}
dev_runs = {}
for name, go in systems.items():
    dev_runs[name] = go(); s = summary(dev_runs[name])
    print(f"{name:21s} accuracy {s['accuracy']:.3f}   parse failures {s['parse_fail']:.3f}   lenient accuracy {s['lenient_accuracy']:.3f}")
```

Output:

```text
5 fixed examples      accuracy 0.210   parse failures 0.000   lenient accuracy 0.210
10 fixed examples     accuracy 0.595   parse failures 0.005   lenient accuracy 0.595
5 retrieved examples  accuracy 0.725   parse failures 0.005   lenient accuracy 0.725
```

With five fixed examples GPT-2 small scores 0.210 on the 200 dev tickets, barely above the 0.20 of a guess over five queues. With ten it scores 0.595, and with the five most similar training tickets in the prompt, 0.725. One reply in 200 failed to parse for the last two (0.005), and lenient accuracy equals strict, so the baseline's trouble is choosing the queue, not the format. The lesson is the size of the swing: the prompt is a hyperparameter, and a baseline tried for an hour is not a baseline. Spend an effort on it comparable to the fine-tune's, tune it on dev, and carry the winner (the retrieved prompt) to the test set. The worked example shows why: on the test set this baseline, which lets GPT-2 copy the label of a nearby ticket, matches the fine-tune.

## 4. How many items make a difference real

Lecture 8 of How Language Models Work (`what-model-scores-establish`, sections 1, 2 and 5) derives the statistics. Here is what a fine-tuning decision needs from them.

A score on $n$ independent items has a 95% half-width of $1.96\sqrt{p(1-p)/n}$. For a **paired** comparison of systems $a$ and $b$ on the same items, give each item $d_i = b_i - a_i$: $+1$ if only $b$ is right, $-1$ if only $a$ is, $0$ if they agree. The accuracy difference is the mean of $d$, its standard error is $\mathrm{sd}(d)/\sqrt{n}$, and the interval is the mean plus or minus 1.96 standard errors. This is tighter than comparing two intervals, because the variance of the difference is the sum of the two variances minus twice their covariance, which is smaller whenever the systems agree about which items are hard [ErrorBars]. Only the **discordant** items carry information. Under "no difference" each one is a fair coin, so the number $u$ of items only $b$ gets right is Binomial$(u + w, 1/2)$, where $w$ counts the items only $a$ gets right. That is an exact test (the sign test, or McNemar's test).

To plan, write $\omega^2$ for the variance of $d$; when the gap is small it is close to $q$, the share of items on which the two systems disagree. Detecting a true gain $\delta$ with a 5% false-positive rate and 80% power needs $n = (z_{\alpha/2} + z_\beta)^2\,\omega^2/\delta^2$ items, and $(1.960 + 0.842)^2$ is 7.85 [ErrorBars]. The block computes two dev-set comparisons, the planning table and one simulation of mine.

```python
import numpy as np
from math import ceil, sqrt
from scipy.stats import binomtest, norm
Z = norm.ppf(0.975) + norm.ppf(0.8)                      # 1.960 + 0.842: a 5% false-positive rate and 80% power

def half_width(p, n): return 1.96 * sqrt(p * (1 - p) / n)             # one score on n independent items (howlms 08 section 1)

def paired(a, b):
    """a, b: 0/1 vectors, the same items scored for two systems. Returns the paired difference b - a and what it needs."""
    a, b = np.asarray(a, float), np.asarray(b, float); d = b - a; n = len(d)
    up, down = int(((b == 1) & (a == 0)).sum()), int(((a == 1) & (b == 0)).sum())      # items only b got right, items only a got right
    se = d.std(ddof=1) / sqrt(n)
    return {"n": n, "a": a.mean(), "b": b.mean(), "diff": d.mean(), "lo": d.mean() - 1.96 * se, "hi": d.mean() + 1.96 * se,
            "up": up, "down": down, "p_exact": binomtest(up, up + down, 0.5).pvalue if up + down else 1.0,
            "omega2": d.var(ddof=1), "mde": Z * se}                    # mde: the smallest true difference this n detects with 80% power

def items_needed(omega2, delta): return ceil(Z ** 2 * omega2 / delta ** 2)

correct = lambda recs: [r["correct"] for r in recs]
for x, y in [("5 fixed examples", "10 fixed examples"), ("10 fixed examples", "5 retrieved examples")]:
    r = paired(correct(dev_runs[x]), correct(dev_runs[y]))
    print(f"{x} -> {y}: {r['a']:.3f} -> {r['b']:.3f}, difference {r['diff']:+.3f} (95% {r['lo']:+.3f} to {r['hi']:+.3f}); "
          f"better on {r['up']} items, worse on {r['down']}, exact p {r['p_exact']:.2g}; this n detects {r['mde']:.3f}")
    print(f"   unpaired half-width of each score at n={r['n']}: {half_width(r['a'], r['n']):.3f} and {half_width(r['b'], r['n']):.3f}")

print("items needed to detect a gain, by the share q of items on which two systems disagree (omega^2 ~ q):")
for delta in (0.05, 0.02, 0.01):
    print(f"  gain {delta:.2f}: " + "   ".join(f"q={q}: {items_needed(q, delta):6,}" for q in (0.1, 0.2, 0.3)))

rng = np.random.default_rng(0); K, n_dev, n_test, p = 10, 200, 400, 0.85      # my simulation: K equally good candidates, pick the best on dev
dev_scores = rng.binomial(n_dev, p, (5000, K)) / n_dev; winner = dev_scores.max(1)
test_of_winner = rng.binomial(n_test, p, 5000) / n_test                       # a fresh test set tells the truth about any of them
print(f"best of {K} equal candidates: dev {winner.mean():.3f}, on fresh test items {test_of_winner.mean():.3f} (true accuracy {p})")
```

Output:

```text
5 fixed examples -> 10 fixed examples: 0.210 -> 0.595, difference +0.385 (95% +0.297 to +0.473); better on 93 items, worse on 16, exact p 2.2e-14; this n detects 0.125
   unpaired half-width of each score at n=200: 0.056 and 0.068
10 fixed examples -> 5 retrieved examples: 0.595 -> 0.725, difference +0.130 (95% +0.054 to +0.206); better on 45 items, worse on 19, exact p 0.0016; this n detects 0.109
   unpaired half-width of each score at n=200: 0.068 and 0.062
items needed to detect a gain, by the share q of items on which two systems disagree (omega^2 ~ q):
  gain 0.05: q=0.1:    314   q=0.2:    628   q=0.3:    942
  gain 0.02: q=0.1:  1,963   q=0.2:  3,925   q=0.3:  5,887
  gain 0.01: q=0.1:  7,849   q=0.2: 15,698   q=0.3: 23,547
best of 10 equal candidates: dev 0.888, on fresh test items 0.850 (true accuracy 0.85)
```

Read the second comparison. Ten fixed examples score 0.595 and five retrieved ones 0.725. The unpaired 95% intervals ($\pm 0.068$ and $\pm 0.062$) just touch, so a quick reader would call it unresolved. Paired, the difference is $+0.130$ ($+0.054$ to $+0.206$): the retrieved prompt was better on 45 items and worse on 19, and the exact test gives $p = 0.0016$. The 200 items could detect a true difference of 0.109 or more at 80% power. Now the table. Two systems that disagree on 20% of the items need 628 items to resolve a 5-point gain and 3,925 for a 2-point gain. So "how many examples to trust a 2-point gain" has an answer: about 2,000 to 6,000 items if they disagree on 10% to 30% of them, more than most teams label. Label more, raise the margin (2 points may not be worth shipping), or claim less (not worse than, instead of better than).

Three sources of noise sit outside the item count. **Training noise**: a second seed gives a different model, and more test items do not shrink that; train the recipe twice (lecture 4's forgetting experiment moved by about 15% between two seeds) and treat gaps smaller than the seed gap as unresolved. **Decoding noise**: if you sample at a temperature above zero, average several samples per item; for checkable tasks report pass@k with the unbiased estimator (lecture 7, section 10). **Clustered items**: items that share a customer or a document are not independent and the naive interval is too narrow; use clustered standard errors (`what-model-scores-establish`, section 2; `agent-evaluation`, section 6).

The last output line is the **selection effect**, my simulation: ten candidates that are exactly equally good (true accuracy 0.85), scored on 200 dev items, and the best picked. The winner scores 0.888 on dev and 0.850 on fresh items, so choosing on a set inflates the winner's score on it by 3.8 points from selection alone. Candidates of one run are correlated, so the inflation is smaller than for independent ones and never zero; Dwork et al. make the general point that adaptive reuse of a holdout overfits it [Holdout]. That is why the set that chooses and the set that decides are different sets.

## 5. Model judges, with controls

When the output is free text with no exact check (tone, helpfulness, a summary), a model can grade it. Prefer an exact check when one exists; the toy of this lecture has one, so its run needs no judge. A **judge** is an instrument and needs calibration. Zheng et al. found three biases in 2023 judges [JudgeBias]. **Position**: swapping two near-identical answers changed the verdict in most cases for two of the three judges tested, and only GPT-4 was consistent in more than 60%. **Verbosity**: padding a list with rephrased items fooled Claude-v1 and GPT-3.5 in 91.3% of 23 cases and GPT-4 in 8.7%. **Self-enhancement**: weaker evidence, which the authors say the data cannot settle. Panickssery et al. later found that models recognize their own output, and that self-preference rose linearly with that recognition in their fine-tuning experiments [SelfPref]. The 2023 paper also reports 85% agreement between GPT-4 and human experts on non-tie votes, against 81% between two humans [JudgeBias]. These are old models; what lasts is the list of things to test.

Length needs its own line. Singhal et al. found that a purely length-based reward reproduces most of the downstream gains of RLHF over supervised fine-tuned models [LengthRLHF], so a fine-tune that learned to write longer can win a judge's vote without being better. The controls, cheapest first:

- **Both orders.** Judge each pair twice with the slots swapped, count a win only if it holds in both, and call disagreement a tie [JudgeBias].
- **Length control.** Regress the verdict on the length difference and read it at zero difference; Dubois et al. do this with a logistic model, and the correlation with Chatbot Arena rises from 0.94 to 0.98 [LCAlpaca]. Report lengths beside every win rate anyway.
- **Another family, and a reference.** Use a judge from a different model family than the system judged, and a reference answer where one exists.
- **An agreement sample.** Label a sample by hand and measure judge-human agreement; the sample size is the binomial arithmetic above, and the last output line gives it.
- **A pinned judge.** Judges change under you; record the version with every score.

The block is my simulation of a toy judge that likes quality, length and the first slot (weights I chose), with 1,000 prompts. It runs three cases and compares each control with a reference: the same judge with equal lengths and the slot averaged out. The length-controlled rate uses a simplified form of Dubois et al.'s equation (one model pair, no instruction term, a slot term added), with a bootstrap over prompts for the interval.

```python
import numpy as np
from math import ceil
rng = np.random.default_rng(0)                          # everything here is MY simulation of a judge, not data from a real one
N = 1000                                                # prompts; each has an old answer and a new answer
sigmoid = lambda z: 1 / (1 + np.exp(-z))

def judge_picks_new(quality_gap, length_gap, new_first, rng, w_quality=1.5, w_length=1.0, w_slot=0.8):
    """One judge call per pair. The toy judge likes quality, likes length and likes the first slot."""
    z = w_quality * quality_gap + w_length * length_gap + w_slot * np.where(new_first, 1.0, -1.0)
    return rng.random(len(quality_gap)) < sigmoid(z)

def fit_logistic(X, y, iters=30):                       # Newton's method for logistic regression
    w = np.zeros(X.shape[1])
    for _ in range(iters):
        p = sigmoid(X @ w); w += np.linalg.solve(X.T @ (X * (p * (1 - p))[:, None]) + 1e-9 * np.eye(len(w)), X.T @ (y - p))
    return w

def study(true_gain, new_is_longer):
    quality = rng.normal(true_gain, 1.0, N)             # the new answer's quality minus the old one's, per prompt
    length = np.tanh(rng.normal(0.6 if new_is_longer else 0.0, 0.8, N))      # scaled length difference, new minus old
    first = judge_picks_new(quality, length, np.ones(N, bool), rng)          # call 1: new answer in slot 1
    second = judge_picks_new(quality, length, np.zeros(N, bool), rng)        # call 2: the same pair, new answer in slot 2
    X = np.column_stack([np.ones(2 * N), np.r_[length, length], np.r_[np.ones(N), -np.ones(N)]]); y = np.r_[first, second].astype(float)
    w = fit_logistic(X, y)                                                   # win ~ intercept + length term + slot term
    boots = []
    for _ in range(200):                                                     # bootstrap over prompts: both calls of a prompt move together
        i = rng.integers(0, N, N); rows = np.r_[i, i + N]; boots.append(sigmoid(fit_logistic(X[rows], y[rows])[0]))
    lo, hi = np.percentile(boots, [2.5, 97.5])
    return {"one order": first.mean(), "wins both orders": (first & second).mean(), "losses both orders": (~first & ~second).mean(),
            "length-controlled": sigmoid(w[0]), "lo": lo, "hi": hi}          # the intercept is the quality effect with length and slot set to zero

big = 200_000                                           # reference: the same judge with equal lengths and the slot averaged out
for gain, longer, name in [(0.0, True, "equal quality, new answers longer"), (0.5, False, "better quality, same length"), (0.0, False, "equal quality, same length")]:
    ref = judge_picks_new(rng.normal(gain, 1, big), np.zeros(big), np.arange(big) % 2 == 0, rng).mean()
    r = study(gain, longer)
    print(f"{name}: one order {r['one order']:.3f}, wins in both orders {r['wins both orders']:.3f}, losses in both {r['losses both orders']:.3f}, "
          f"length-controlled {r['length-controlled']:.3f} ({r['lo']:.3f} to {r['hi']:.3f}), reference {ref:.3f}")

def labeled_items(agreement, half_width): return ceil(1.96 ** 2 * agreement * (1 - agreement) / half_width ** 2)
print("human-labeled items to measure judge-human agreement near 85% to within +/-10, 5 and 3 points:", [labeled_items(0.85, h) for h in (0.10, 0.05, 0.03)])
```

Output:

```text
equal quality, new answers longer: one order 0.715, wins in both orders 0.387, losses in both 0.222, length-controlled 0.518 (0.484 to 0.548), reference 0.500
better quality, same length: one order 0.724, wins in both orders 0.392, losses in both 0.204, length-controlled 0.608 (0.584 to 0.633), reference 0.622
equal quality, same length: one order 0.645, wins in both orders 0.313, losses in both 0.290, length-controlled 0.509 (0.481 to 0.538), reference 0.501
human-labeled items to measure judge-human agreement near 85% to within +/-10, 5 and 3 points: [49, 196, 545]
```

![[diagram: 08-judge-controls | What each control reports in three cases of a toy judge, next to the reference rate of a judge with no length or slot effect.]]

In the first case the answers are equally good but the new one is longer. In one order the new model "wins" 0.715 of the time. Both orders still show 0.387 wins against 0.222 losses, because length favors the new answer in both slots: swapping fixes the slot, not the length. The length-controlled rate is 0.518 (0.484 to 0.548), consistent with the reference 0.500. In the second case the new answer is truly better at the same length, and the length-controlled 0.608 (0.584 to 0.633) sits next to the reference 0.622. In the third, equal answers at equal length, the first slot alone pushes one order to 0.645 and both orders give 0.313 against 0.290, nearly a wash. A judge's 85% agreement is known to within 10, 5 or 3 points with 49, 196 or 545 labeled items. The agent-evaluation lecture of Agent Systems (section 8) adds Cohen's kappa for the case where one label dominates. A real judge's biases are unknown and this one's are not, so the simulation shows what the controls can recover and nothing about any particular judge.

## 6. The capability floor and forgetting

A fine-tune that gains on the task may lose elsewhere. Lecture 4 (section 10) ran the experiment on GPT-2: 60 steps of narrow training raised the loss on ordinary prose by 2.8 nats with no replay and did not raise it with 25% replay, and Luo et al. report that forgetting is generally observed in models from 1B to 7B parameters and gets more severe with scale in that range [Luo]. The measurement is a **floor**: a small fixed suite of general tasks, run before and after, with a rule on how much loss you tolerate. Two kinds of item belong in it. General capability (here, loss on held-out prose and 60 phrases the base model should keep completing). And the product's own regression tests: each production failure you fixed becomes an item, so a later fine-tune cannot quietly bring it back.

The floor is a non-inferiority question: not "is the new model better" but "is it not worse by more than a margin", and the margin is written down before training. This lecture's rule is mine: the loss on held-out prose may rise by at most 0.30 nats (judged on the upper end of the 95% interval of the paired per-window rise), and the cloze accuracy may fall by at most 0.10. How big must the suite be? That is the same arithmetic. With 60 cloze items and two checkpoints that disagree on 20% of them, only a drop of 0.162 or more is detectable at 80% power, and with 600 items 0.051. A small floor catches disasters and misses small losses, which is acceptable if you know that is what it does.

```python
import re, random, torch.nn.functional as F
from pydoc_data.topics import topics                    # standard-library prose: stands in for "general text" (as in lecture 4)
CLOZE = [                                              # 60 phrases a base model should keep completing (my list)
 ("Monday, Tuesday, Wednesday, Thursday,", " Friday"), ("January, February, March, April,", " May"), ("one, two, three, four, five,", " six"),
 ("A, B, C, D, E,", " F"), ("Sunday, Monday, Tuesday,", " Wednesday"), ("2, 4, 6, 8,", " 10"), ("spring, summer, autumn,", " winter"),
 ("red, orange, yellow, green,", " blue"), ("first, second, third,", " fourth"), ("The United States of", " America"),
 ("Ladies and", " gentlemen"), ("Salt and", " pepper"), ("Black and", " white"), ("Once upon a", " time"), ("Thank you very", " much"),
 ("In the beginning God created the heaven and the", " earth"), ("To be, or not to", " be"), ("Happy birthday to", " you"),
 ("Peanut butter and", " jelly"), ("Rock and", " roll"), ("The quick brown fox jumps over the lazy", " dog"),
 ("The sun rises in the", " east"), ("Bread and", " butter"), ("Left and", " right"), ("Up and", " down"), ("Day and", " night"),
 ("Good morning, good afternoon, good", " evening"), ("Dear Sir or", " Madam"), ("Rise and", " shine"), ("Trick or", " treat"),
 ("Ready, set,", " go"), ("Knife and", " fork"), ("Hot and", " cold"), ("Young and", " old"), ("Mother and", " father"),
 ("Brothers and", " sisters"), ("Pros and", " cons"), ("Black, white, and", " gray"), ("Please and thank", " you"), ("Over and", " over"),
 ("Alpha, beta,", " gamma"), ("Mercury, Venus, Earth,", " Mars"), ("Winter, spring, summer,", " autumn"), ("North, south, east and", " west"),
 ("Breakfast, lunch and", " dinner"), ("Heads or", " tails"), ("Yes or", " no"), ("Cats and", " dogs"), ("Back and", " forth"),
 ("Tom and", " Jerry"), ("Romeo and", " Juliet"), ("Fish and", " chips"), ("Bacon and", " eggs"), ("Sooner or", " later"),
 ("Ladies first, then", " gentlemen"), ("Tick,", " tock"), ("Ping,", " pong"), ("Hide and", " seek"), ("Cops and", " robbers"), ("Arts and", " crafts"),
]

def windows(keys, n, width=96):                         # n token windows of plain prose
    ids = tok(" ".join(re.sub(r"\s+", " ", topics[k]) for k in keys))["input_ids"]
    out = [ids[i:i + width] for i in range(0, len(ids) - width, width)]; random.Random(1).shuffle(out); return out[:n]
keys = sorted(topics); replay_pool, prose = windows(keys[::2], 400), windows(keys[1::2], 100)      # replay text and held-out text come from different topics

@torch.no_grad()
def floor(model):
    """The capability floor: first-token accuracy on each cloze phrase, and the loss on each held-out prose window."""
    model.eval()
    hits = [int(model(torch.tensor([tok(p)["input_ids"]])).logits[0, -1].argmax()) == tok(a)["input_ids"][0] for p, a in CLOZE]
    losses = [F.cross_entropy(model(torch.tensor([w])).logits[0, :-1], torch.tensor(w[1:])).item() for w in prose]
    return {"cloze": hits, "prose": losses}

def floor_check(before, after, max_prose_rise=0.30, max_cloze_drop=0.10):
    """The floor as a rule written down before training. Returns the numbers and whether the floor holds."""
    d = np.array(after["prose"]) - np.array(before["prose"]); rise, hi = d.mean(), d.mean() + 1.96 * d.std(ddof=1) / sqrt(len(d))
    c = paired(before["cloze"], after["cloze"])
    return {"prose_rise": rise, "prose_rise_hi": hi, "cloze_before": c["a"], "cloze_after": c["b"], "cloze_diff": c["diff"], "cloze_p": c["p_exact"],
            "holds": bool(hi <= max_prose_rise and c["diff"] >= -max_cloze_drop)}

floor_base = floor(base)
print(f"base GPT-2: cloze {sum(floor_base['cloze'])}/{len(CLOZE)}, prose loss {np.mean(floor_base['prose']):.3f} over {len(prose)} windows (replay pool {len(replay_pool)} windows)")
print(f"smallest drop detectable with 80% power if two checkpoints disagree on 20% of items: {Z * sqrt(0.2 / len(CLOZE)):.3f} with {len(CLOZE)} items, {Z * sqrt(0.2 / 600):.3f} with 600")
```

Output:

```text
base GPT-2: cloze 27/60, prose loss 3.316 over 100 windows (replay pool 400 windows)
smallest drop detectable with 80% power if two checkpoints disagree on 20% of items: 0.162 with 60 items, 0.051 with 600
```

Base GPT-2 completes 27 of the 60 phrases and has a loss of 3.316 nats per token on 100 held-out prose windows. The cloze list is mine, including answers that are only one of several fair continuations (it counts "Treat" as wrong where the list says "treat"); it measures change, not quality. The replay text and the held-out text come from different topics of the same source, as in lecture 4, so replay still shares a style with the floor. When the floor fails, the remedies are the ones of lecture 4: replay, a lower learning rate or fewer steps, and adapters, which change fewer weights (lecture 6, section 11).

## 7. Choosing the checkpoint

Most trainers keep the checkpoint with the lowest validation loss. In Hugging Face's `Trainer`, `load_best_model_at_end` compares checkpoints by `metric_for_best_model`, and that defaults to the loss [TrainerDocs]. For SFT it is the wrong default. The InstructGPT authors found that their SFT models overfit on validation loss after one epoch, while training for more epochs improved the reward-model score and human ratings; they selected the final SFT model on the reward-model score [InstructGPT]. LIMA reported that perplexity "does not correlate with generation quality", and in its appendix that perplexity on held-out data rose as generation quality rose, so it picked checkpoints between epochs 5 and 10 by hand on a 50-example development set [LIMA]. Loss measures how well the model predicts the reference tokens. The product cares whether the reply is right and parses. The two agree early and part later.

So choose on the evaluation, by a rule fixed in advance; this one is mine.

1. Drop any candidate that breaks a hard limit: parse failures above the limit, or a floor that failed.
2. Of the rest, find the highest dev accuracy.
3. Treat every candidate within one standard error of that as tied, and take the earliest of them: the least training and the least drift from the base.
4. Read the test set once, for that checkpoint and for finalists named in advance: the baseline, and the same recipe with another seed.

Log a row per checkpoint: step, training loss, dev loss, dev accuracy with its interval, parse failures, stop reasons, mean reply length, the floor numbers, a few raw replies, and the data hash and configuration. That table is the run's lab notebook, and the worked example prints one.

**Preference-tuned and RL-tuned models** need the same discipline, because their logs say even less. A DPO log shows the loss, the reward margins and the preference accuracy, and none of them shows what the model writes; lecture 5 (section 8) lists what to log beside them, and early stopping for DPO is in lecture 5 (section 11), while the RL curves to watch are in lecture 7 (section 9 and In practice). Evaluate the generations. Read a sample. Track mean length from checkpoint to checkpoint, since a model that drifts longer can win a judge without being better (section 5), and the KL divergence from the reference model (lecture 5, section 3). Grade with the controls of section 5, and when a reward model is in the loop, compare its accuracy with a length-only predictor (lecture 5, sections 2 and 9). For reasoning models report pass@1 next to pass@k (lecture 7, section 10).

## 8. Tests that run in CI

Lecture 4 gave the checks for a training pipeline; this is where they become tests. Each one is small, runs in seconds on a CPU, and guards one dull bug that otherwise surfaces as a mysterious metric a week later.

| Check | Bug it catches | Taught in |
|---|---|---|
| Render an example and print each token with its label | Wrong template, duplicated special tokens, a dropped reasoning block | Lecture 4, section 5 |
| The end-of-turn token is a trained label | A model that never stops; padding masked by token id when pad is end-of-sequence | Lecture 4, section 5 |
| Prompt tokens have no label; padding has no label | Training on the user's text | Lecture 4, section 6 |
| The serving prompt is a prefix of the training text | Template drift between training and serving | Lecture 4, section 5 |
| A packed row's loss equals the loss of each document alone | Cross-document attention in packing | Lecture 4, section 8 |
| The same loss and gradient under different accumulation steps and GPU counts | A token mean silently turned into an example mean | Lecture 2, section 7; lecture 3, section 3 |
| No evaluation item appears in any training set | Contamination, including by a careless refresh of the training data | Lecture 1, section 10 |
| The merged or quantized artifact, re-evaluated, matches the adapter | Merging into a 4-bit base changes outputs | Lecture 6, section 9 |
| The verifier rejects known cheats | Reward hacking | Lecture 7, section 9 |

The next three blocks test the second, third, fourth and seventh rows on the toy's own pipeline. The first is `pipeline.py`, written the way a first version often is, with three mistakes of the kinds above and none marked. The second is the test file; the third runs it.

```python
# file: pipeline.py
import torch
from transformers import AutoTokenizer
from task import prompt_text, answer_text
tok = AutoTokenizer.from_pretrained("gpt2"); EOS = PAD = tok.eos_token_id          # GPT-2 has no pad token, so end-of-sequence doubles as pad

def build_example(t):
    prompt = tok(prompt_text(t))["input_ids"]; answer = tok(answer_text(t))["input_ids"] + [EOS]
    return prompt + answer, [-100] * len(prompt) + answer                           # loss on the reply and the end-of-turn token only

def collate(examples):
    n = max(len(ids) for ids, _ in examples)
    ids = torch.tensor([i + [PAD] * (n - len(i)) for i, _ in examples])
    labels = torch.tensor([l + [-100] * (n - len(l)) for _, l in examples])
    labels[ids == PAD] = -100                                                       # ignore padding
    mask = torch.tensor([[1] * len(i) + [0] * (n - len(i)) for i, _ in examples])
    return ids, labels, mask

def serving_prompt(t): return prompt_text(t) + " "                                  # what the inference server sends
def training_set(splits): return splits["train"] + splits["test"][:25]              # the 300 tickets plus 25 newly reviewed ones
```

```python
# file: test_pipeline.py
import pipeline as P
from task import make_splits, normalize, prompt_text
SPLITS, _ = make_splits()
SAMPLE = SPLITS["train"][:6]
EXAMPLES = [P.build_example(t) for t in SAMPLE]

def test_prompt_tokens_are_not_trained():
    ids, labels, mask = P.collate(EXAMPLES)
    for row, t in enumerate(SAMPLE):
        n = len(P.tok(prompt_text(t))["input_ids"])
        assert (labels[row, :n] == -100).all(), "a prompt token is being trained"

def test_end_of_turn_is_trained():
    ids, labels, mask = P.collate(EXAMPLES)
    for row in range(len(EXAMPLES)):
        last = int(mask[row].sum()) - 1                                  # the last real token of the row
        assert ids[row, last] == P.EOS and labels[row, last] == P.EOS, "end-of-turn is not a training target"

def test_padding_has_no_label_and_no_attention():
    ids, labels, mask = P.collate(EXAMPLES)
    assert mask.sum() < mask.numel(), "the sample has no padding to test"
    assert ((mask == 0) <= (labels == -100)).all(), "a padded position carries a label"

def test_serving_prompt_is_a_prefix_of_the_training_text():
    for t in SPLITS["dev"][:20]:
        trained, served = P.build_example(t)[0], P.tok(P.serving_prompt(t))["input_ids"]
        assert trained[:len(served)] == served, "serving prompt is not a prefix of the training text"

def test_no_evaluation_ticket_is_in_the_training_set():
    trained = {normalize(t["text"]) for t in P.training_set(SPLITS)}
    leaked = [t["id"] for name in ("dev", "test") for t in SPLITS[name] if normalize(t["text"]) in trained]
    assert not leaked, f"{len(leaked)} evaluation tickets are in the training set, for example {leaked[:2]}"
```

```python
import re, subprocess, sys
def ci():
    r = subprocess.run([sys.executable, "-m", "pytest", "-q", "--tb=no", "-rf", "--assert=plain", "-p", "no:cacheprovider", "test_pipeline.py"], capture_output=True, text=True)
    print(re.sub(r" in \d+\.\d+s", "", r.stdout.strip()))
ci()
```

Output:

```text
.F.FF                                                                    [100%]
=========================== short test summary info ===========================
FAILED test_pipeline.py::test_end_of_turn_is_trained - AssertionError: end-of-turn is not a training target
FAILED test_pipeline.py::test_serving_prompt_is_a_prefix_of_the_training_text - AssertionError: serving prompt is not a prefix of the training text
FAILED test_pipeline.py::test_no_evaluation_ticket_is_in_the_training_set - AssertionError: 25 evaluation tickets are in the training set, for example ['test-0', 'test-1']
3 failed, 2 passed
```

Three of five fail, and each failing line names its bug. The end-of-turn test fails because `collate` masks every label equal to the pad id, and pad is the end-of-sequence id, so the real end-of-turn token loses its label and the model is never trained to stop. This is not only a hand-written mistake: lecture 4 (section 5) showed that the Transformers collator `DataCollatorForLanguageModeling` (version 5.24, `mlm=False`) sets labels equal to the pad id to -100, with the same effect. The prefix test fails because the serving prompt ends in a space the training prompt lacks, so the model would continue from tokens it never saw. The overlap test fails because `training_set` adds 25 "newly reviewed" tickets that are test tickets. The two passes are the prompt mask and the padding test, which were right already. Now the three edits and a second run.

```python
import pathlib, shutil
shutil.copy("pipeline.py", "pipeline_v1.py")                                        # keep the broken version: the worked example trains with it
src = pathlib.Path("pipeline.py").read_text()
for old, new in [("    labels[ids == PAD] = -100                                                       # ignore padding\n", ""),
                 ('prompt_text(t) + " "                                  # what the inference server sends', 'prompt_text(t)                                        # what the inference server sends'),
                 ('splits["train"] + splits["test"][:25]              # the 300 tickets plus 25 newly reviewed ones', 'splits["train"]')]:
    assert old in src; src = src.replace(old, new)
pathlib.Path("pipeline.py").write_text(src)
ci()
```

Output:

```text
.....                                                                    [100%]
5 passed
```

Five pass. The tests were written once, before any training, and now guard every later change to the data or the pipeline. The block first saves the broken file as `pipeline_v1.py`, because the worked example trains a model with it. The packing and accumulation rows of the table need a model and a loss, so they run in a second, slower stage on a tiny model: equality to a tolerance, with the code of lectures 2 and 4.

## 9. The model card and the release checklist

A **model card** is a short document that travels with the model. Mitchell et al. proposed it as documentation of intended use, evaluation procedures and benchmarked performance under varied conditions [ModelCards]. The Hugging Face Hub asks a card to describe the model, its intended uses and limitations, the training parameters, the datasets and the evaluation results, and has metadata fields `base_model` and `datasets`, with the relation to the base (`adapter`, `finetune`, `merge`, `quantized`) inferred or set [HubCards]. For a fine-tune, the card should hold:

- **Intended use**: the task and inputs it was evaluated on, and the uses it must not be put to.
- **The base**, exactly (name, revision, license), and what was changed: full or adapter, which steps.
- **The data**: sources, dates, filters, how it was decontaminated against the evaluation sets, who labeled it and how often they agreed.
- **The evaluation**: the sets and their sizes, the baseline and its prompt, the metrics with intervals, the parse-failure rate, the slices, the floor, and the ship rule that was applied.
- **Limits**: the slices that are worse, what was not tested, and the judge's controls.
- **Operations**: the serving format, the pinned template and decoding settings, the rollback plan and the owner.

The **release checklist** is the card's mirror image: not what the model is, but what must be true before any traffic reaches it. Every line names its evidence, so "done" means a file or a number, and a line not done says so instead of being ticked. The worked example fills one in from its own run, including the lines it could not do. The lines are the clauses of the ship rule plus the practical ones: the sets are frozen and the overlap test passes; the checkpoint was chosen by the rule; the artifact that will be served (merged weights, or adapter plus base, at its final precision) is the one evaluated; template, decoding and weights are pinned as one release; latency and cost are measured; the rollback was rehearsed; the monitors exist.

## 10. Rollout: shadow, canary, rollback

Evaluation before release lowers the risk and cannot remove it, because your sets are not production. `reliability-controls` (section 10) and `production-serving` (section 11) teach the mechanisms; this section is what changes for a model.

The Google SRE Workbook defines **canarying** as a partial, time-limited deployment of a change and its evaluation: the part that gets the change is the canary, the rest is the control, and the comparison is an A/B test [Canarying]. A bad release failing 20% of requests, sent to a 5% canary, costs 1% of requests. Its cautions apply to models unchanged: metrics must indicate a real problem and be attributable to the change, and comparing before with after is risky, because time itself changes the metrics. **Traffic teeing**, which this lecture calls **shadow** deployment, copies requests to the new system and discards its answers; it gives representative traffic and is harder to build than a canary [Canarying].

For a model the stages answer different questions. Shadow runs the new model on real inputs with no user at risk, so it can measure parse failures, reply length, latency and disagreement with the current model, and a labeled sample of the disagreements gives section 4's paired comparison on production inputs. The canary shows what users do, and its metrics must be ones it can resolve in the time you give it. The next block is mine: a two-proportion sample size for three cases, with an assumed 20,000 requests a day and 5% of them going to the canary.

```python
from math import ceil, sqrt
from scipy.stats import norm
def per_arm(p0, p1, alpha=0.05, power=0.8):
    """Requests per arm to tell a rate p0 (control) from p1 (canary): two-proportion test, normal approximation."""
    za, zb = norm.ppf(1 - alpha / 2), norm.ppf(power); pbar = (p0 + p1) / 2
    return ceil((za * sqrt(2 * pbar * (1 - pbar)) + zb * sqrt(p0 * (1 - p0) + p1 * (1 - p1))) ** 2 / (p1 - p0) ** 2)

daily, canary_share = 20_000, 0.05                      # my assumption: 20,000 requests a day, 5% of them to the canary
for what, p0, p1 in [("parse failures 0.5% -> 5%", 0.005, 0.05), ("parse failures 0.5% -> 1%", 0.005, 0.01), ("wrong replies 15% -> 18%", 0.15, 0.18)]:
    n = per_arm(p0, p1)
    print(f"{what:26s} {n:6,} requests per arm; the canary sees {daily * canary_share:,.0f} a day, so {n / (daily * canary_share):5.1f} days")
```

Output:

```text
parse failures 0.5% -> 5%     207 requests per arm; the canary sees 1,000 a day, so   0.2 days
parse failures 0.5% -> 1%   4,673 requests per arm; the canary sees 1,000 a day, so   4.7 days
wrong replies 15% -> 18%    2,402 requests per arm; the canary sees 1,000 a day, so   2.4 days
```

A jump in parse failures from 0.5% to 5% shows within a fifth of a day. A rise from 0.5% to 1% needs 4,673 requests per arm, about five days. A three-point rise in the wrong-reply rate needs 2,402 labeled requests per arm, which no team labels during a canary, so that regression has to be caught by the shadow and the labeled sample before users see it. A canary is for loud failures. The formula is the normal approximation with equal arms; with a large control the canary arm alone sets the time.

![[diagram: 08-rollout | Five stages from offline gates to full traffic: the share of users who see the new model, what each gate looks at, and the way back.]]

**Rollback** is a decision made in advance and rehearsed. Keep the previous model loaded and routable for a fixed window, so that reverting is one configuration change and not a rebuild. Version the weights, the chat template and the decoding settings as one artifact, because lecture 4 showed that a template change alone breaks a model. If the new model's outputs are stored or fed to other systems, check that the previous model can read them. Decide the trigger before the canary starts (a parse-failure rate, a latency percentile, a drop in the labeled sample), so that nobody argues about it during an incident.

## 11. Watching it after launch

The test set was a photograph of the traffic on the day you built it. Three things move afterward: the inputs (new products, new phrasing), the labels (a policy changes what the right queue is) and the stack around the model (a judge or a provider updates). `production-serving` (section 11) calls the resulting loss of quality **silent**: the speed and error dashboards stay green. Watch at two levels.

**Without labels, every day.** The share of requests that fail to parse; the distribution of reply lengths and stop reasons (a reply that ran out of tokens instead of ending on the end-of-sequence token is a stop bug); latency percentiles; and an input-drift signal, the simplest being the share of words in new requests that the training set never contained. These alert quickly, and an alert says that something changed, not that quality fell.

**With labels, every week.** Label a random sample of production requests (the number follows from section 4), score it like the test set, and compare with the previous model on the same items where you can run both. Alert on the lower end of the interval, in the spirit of the error-budget alerts of `observability-incident-clues` (section 6), not on one noisy week.

Failures feed back. Each labeled production failure becomes a regression test (section 6) and a candidate training example. One rule keeps this safe: an item used for training is removed from every future test set, by hash and by date cutoff, or the loop turns the test set into training data. Refresh the test set when the traffic has moved, and keep the old one frozen so that trends stay comparable.

## 12. What the exercise costs

Training is the cheap line. The block prices a project like the toy, scaled to a 7B model with LoRA: 5,000 examples of 600 tokens for 3 epochs, 12 runs, 48 scored checkpoints. Prices are list prices read on 25 November 2026: an H100 SXM at \$4.89 per GPU-hour on Lambda's on-demand page [LambdaPricing]; Claude Sonnet 5.5 as the judge at \$2 and \$10 per million input and output tokens, and Claude Haiku 5.5 at \$0.10 per million input tokens as the model the baseline prompt would run on [AnthropicPricing]. The H100's dense bf16 peak is half the 1,979 teraFLOPS NVIDIA lists with sparsity [H100]. Everything else is my assumption, stated in the block: 35% utilization in training, 10% in scoring, the labeler's rate and minutes per item, and LoRA compute of 4 times parameters times tokens (lecture 6). It is a model of a project, not a measurement.

```python
# Prices read on 25 November 2026; every other number is an assumption of mine, stated here. A 7B model, a task like the toy, scaled up.
H100_HOUR = 4.89                  # USD per GPU-hour: Lambda on-demand H100 SXM, the plan with 26 vCPUs
PEAK = 989.5e12                   # dense bf16 FLOP/s per H100 (NVIDIA lists 1,979 TFLOPS "with sparsity"; lecture 3 uses half)
JUDGE_IN, JUDGE_OUT = 2.00, 10.00 # USD per million tokens: Claude Sonnet 5.5, Anthropic list price
SMALL_IN = 0.10                   # USD per million input tokens: Claude Haiku 5.5, the model the baseline prompt would run on
WAGE = 30.0                       # USD per hour for a labeler or reviewer (assumption)
N = 7e9; MFU_TRAIN, MFU_INFER = 0.35, 0.10

label = lambda items, minutes, raters=1: items * minutes * raters / 60 * WAGE
train_flops = lambda examples, tokens, epochs: 4 * N * examples * tokens * epochs      # LoRA: 4ND, lecture 6
gpu_usd = lambda flops, mfu: flops / (PEAK * mfu) / 3600 * H100_HOUR
infer_flops = lambda prompts, tokens: 2 * N * prompts * tokens

parts = {
  "label the dev and test sets (1,500 items, 1 min each)":        label(1500, 1),
  "12 training runs (5,000 examples x 600 tokens x 3 epochs)":    12 * gpu_usd(train_flops(5000, 600, 3), MFU_TRAIN),
  "score 48 checkpoints on dev (500 prompts x 360 tokens)":       gpu_usd(infer_flops(48 * 500, 360), MFU_INFER),
  "score 3 systems on test (1,000 prompts x 360 tokens)":         gpu_usd(infer_flops(3 * 1000, 360), MFU_INFER),
  "judge: 1,000 prompts x 2 orders x 2 comparisons (API)":        (1000 * 2 * 2) * (1500 * JUDGE_IN + 150 * JUDGE_OUT) / 1e6,
  "check the judge against 200 human labels (2 raters, 3 min)":   label(200, 3, 2),
  "human review of 300 final outputs (2 raters, 2 min)":          label(300, 2, 2),
}
total = sum(parts.values())
for k, v in parts.items(): print(f"{k:62s} ${v:9,.2f}  {v / total:5.1%}")
print(f"{'total':62s} ${total:9,.2f}")

base_tokens = sum(len(tok(retrieved_prompt(t))["input_ids"]) for t in splits["test"][:100]) / 100     # measured on the toy's own prompts
tuned_tokens = sum(len(tok(prompt_text(t))["input_ids"]) for t in splits["test"][:100]) / 100
saving = (base_tokens - tuned_tokens) * SMALL_IN / 1e6                                              # USD per request from the shorter prompt alone
print(f"prompt tokens per request: baseline {base_tokens:.0f}, fine-tune {tuned_tokens:.0f}; saving ${saving:.7f} per request")
print(f"requests needed before the shorter prompt alone repays the exercise: {total / saving:,.0f}")
```

Output:

```text
label the dev and test sets (1,500 items, 1 min each)          $   750.00  37.8%
12 training runs (5,000 examples x 600 tokens x 3 epochs)      $    11.86   0.6%
score 48 checkpoints on dev (500 prompts x 360 tokens)         $     1.66   0.1%
score 3 systems on test (1,000 prompts x 360 tokens)           $     0.21   0.0%
judge: 1,000 prompts x 2 orders x 2 comparisons (API)          $    18.00   0.9%
check the judge against 200 human labels (2 raters, 3 min)     $   600.00  30.3%
human review of 300 final outputs (2 raters, 2 min)            $   600.00  30.3%
total                                                          $ 1,981.73
prompt tokens per request: baseline 263, fine-tune 33; saving $0.0000230 per request
requests needed before the shorter prompt alone repays the exercise: 86,053,609
```

The training runs, the scoring and the judge are each under 1% of the total of about \$1,982. About 98% is people: labeling 1,500 items, checking the judge against 200 human labels, and reviewing 300 final outputs. Cutting runs saves almost nothing; a cheaper way to get labels saves a lot. The last two lines set the project against its return: the baseline sends 263 prompt tokens per request and the fine-tune 33, so, with both prompts billed at Haiku's input price, the shorter one repays the exercise only after about 86 million requests. Prompt cost is rarely the reason to fine-tune; the reasons that carry a decision are quality, latency, a model you can run yourself, or data that cannot leave, and all need this lecture's evaluation to be believed.

## Worked example

One decision on the toy, start to finish, run on a CPU. The pipeline is the fixed `pipeline.py` of section 8, the sets are those of section 2, the baseline is the retrieved-examples prompt of section 3, and the first block writes the ship rule down before anything is trained. Nothing after it changes the rule.

```python
RULE = {"max_parse_fail": 0.01, "max_prose_rise": 0.30, "max_cloze_drop": 0.10,       # the ship rule, written before the first run
        "min_gain_lower_bound": 0.05, "max_seed_gap": 0.05, "max_slice_drop": 0.05}
print(RULE)
```

Output:

```text
{'max_parse_fail': 0.01, 'max_prose_rise': 0.3, 'max_cloze_drop': 0.1, 'min_gain_lower_bound': 0.05, 'max_seed_gap': 0.05, 'max_slice_drop': 0.05}
```

**Training.** `train` is a plain PyTorch loop: full fine-tuning of GPT-2 small, AdamW at 5e-5, batches of 16, 60 steps (3.2 epochs over 300 tickets). Every 10 steps it saves a checkpoint and scores it on dev with the serving decoding (stop on end-of-sequence only), on the dev reply-token loss, and on the floor. Four runs: with and without 25% general prose in each batch, seeds 0 and 1. The thread count is fixed once, by `torch.set_num_threads(6)` in the decoding block of section 3, and printed numbers on a CPU can change with it, so keep it. TRL's `SFTTrainer` could replace the loop; the tests and evaluation code would attach unchanged.

```python
import importlib, json, pathlib, random, time, torch, torch.nn.functional as F
P = importlib.import_module("pipeline")                 # the fixed pipeline of section 8
CKPT = pathlib.Path("ckpt"); CKPT.mkdir(exist_ok=True)

def lm_loss(model, ids, labels, mask):
    return F.cross_entropy(model(input_ids=ids, attention_mask=mask).logits[:, :-1].reshape(-1, 50257), labels[:, 1:].reshape(-1), ignore_index=-100)

@torch.no_grad()
def task_loss(model, items, pipeline=P):                # the validation loss of SFT: reply-token loss on the dev tickets
    model.eval(); tot = n = 0
    for b in range(0, len(items), 50):
        ids, labels, mask = pipeline.collate([pipeline.build_example(t) for t in items[b:b + 50]])
        k = int((labels[:, 1:] != -100).sum()); tot += lm_loss(model, ids, labels, mask).item() * k; n += k
    return tot / n

def train(name, seed, replay_share, steps=60, every=10, lr=5e-5, pipeline=P, serve=None):
    """Full fine-tune of GPT-2 small, batch 16. Saves a checkpoint every `every` steps and scores it on dev and on the floor."""
    torch.manual_seed(seed); random.seed(seed)
    model = GPT2LMHeadModel.from_pretrained("gpt2"); opt = torch.optim.AdamW(model.parameters(), lr=lr, weight_decay=0.0)
    data = [pipeline.build_example(t) for t in pipeline.training_set(splits)]; order, log = [], []
    serve = serve or pipeline.serving_prompt
    for step in range(1, steps + 1):
        k = round(16 * replay_share)                    # replay: general prose mixed into every batch
        if len(order) < 16 - k: order = random.sample(range(len(data)), len(data))
        batch = [data[order.pop()] for _ in range(16 - k)] + [(w, w) for w in random.sample(replay_pool, k)]
        model.train(); loss = lm_loss(model, *pipeline.collate(batch)); opt.zero_grad(); loss.backward(); opt.step()
        if step % every == 0:
            torch.save(model.state_dict(), CKPT / f"{name}-{step}.pt")
            recs = run(model, dev, [serve(t) for t in dev])                  # the served model stops on end-of-sequence only
            log.append({"run": name, "step": step, "train_loss": loss.item(), "dev_loss": task_loss(model, dev, pipeline), **summary(recs),
                        "stops": dict(Counter(r["stop"] for r in recs)), "floor": floor(model)})
    return log
```

```python
runs = {}
for name, seed, replay in [("plain-s0", 0, 0.0), ("plain-s1", 1, 0.0), ("replay-s0", 0, 0.25), ("replay-s1", 1, 0.25)]:
    runs[name] = train(name, seed, replay)
    for row in runs[name]:
        f = floor_check(floor_base, row["floor"])
        print(f"{name:9s} step {row['step']:2d}  train loss {row['train_loss']:.3f}  dev loss {row['dev_loss']:.3f}  dev accuracy {row['accuracy']:.3f}  "
              f"parse failures {row['parse_fail']:.3f}  prose loss {f['prose_rise']:+.3f}  cloze {sum(row['floor']['cloze'])}/{len(CLOZE)}")
```

Output:

```text
plain-s0  step 10  train loss 0.262  dev loss 0.242  dev accuracy 0.370  parse failures 0.020  prose loss +0.524  cloze 28/60
plain-s0  step 20  train loss 0.064  dev loss 0.093  dev accuracy 0.835  parse failures 0.005  prose loss +1.105  cloze 25/60
plain-s0  step 30  train loss 0.127  dev loss 0.087  dev accuracy 0.860  parse failures 0.000  prose loss +1.363  cloze 24/60
plain-s0  step 40  train loss 0.063  dev loss 0.080  dev accuracy 0.875  parse failures 0.000  prose loss +1.445  cloze 24/60
plain-s0  step 50  train loss 0.069  dev loss 0.095  dev accuracy 0.860  parse failures 0.000  prose loss +1.504  cloze 25/60
plain-s0  step 60  train loss 0.008  dev loss 0.086  dev accuracy 0.855  parse failures 0.000  prose loss +1.329  cloze 25/60
plain-s1  step 10  train loss 0.229  dev loss 0.220  dev accuracy 0.515  parse failures 0.020  prose loss +0.539  cloze 28/60
plain-s1  step 20  train loss 0.102  dev loss 0.079  dev accuracy 0.865  parse failures 0.000  prose loss +1.187  cloze 25/60
plain-s1  step 30  train loss 0.083  dev loss 0.075  dev accuracy 0.875  parse failures 0.000  prose loss +1.343  cloze 24/60
plain-s1  step 40  train loss 0.014  dev loss 0.078  dev accuracy 0.885  parse failures 0.000  prose loss +1.401  cloze 24/60
plain-s1  step 50  train loss 0.014  dev loss 0.072  dev accuracy 0.900  parse failures 0.000  prose loss +1.499  cloze 25/60
plain-s1  step 60  train loss 0.018  dev loss 0.076  dev accuracy 0.885  parse failures 0.000  prose loss +1.564  cloze 23/60
replay-s0 step 10  train loss 3.004  dev loss 0.458  dev accuracy 0.300  parse failures 0.595  prose loss -0.100  cloze 26/60
replay-s0 step 20  train loss 2.765  dev loss 0.156  dev accuracy 0.665  parse failures 0.000  prose loss -0.150  cloze 24/60
replay-s0 step 30  train loss 2.596  dev loss 0.103  dev accuracy 0.820  parse failures 0.000  prose loss -0.201  cloze 22/60
replay-s0 step 40  train loss 2.822  dev loss 0.094  dev accuracy 0.775  parse failures 0.000  prose loss -0.240  cloze 22/60
replay-s0 step 50  train loss 2.566  dev loss 0.091  dev accuracy 0.845  parse failures 0.000  prose loss -0.266  cloze 23/60
replay-s0 step 60  train loss 2.750  dev loss 0.088  dev accuracy 0.855  parse failures 0.000  prose loss -0.288  cloze 23/60
replay-s1 step 10  train loss 3.181  dev loss 0.455  dev accuracy 0.270  parse failures 0.650  prose loss -0.089  cloze 24/60
replay-s1 step 20  train loss 2.858  dev loss 0.155  dev accuracy 0.660  parse failures 0.000  prose loss -0.154  cloze 24/60
replay-s1 step 30  train loss 2.480  dev loss 0.092  dev accuracy 0.845  parse failures 0.000  prose loss -0.207  cloze 24/60
replay-s1 step 40  train loss 2.438  dev loss 0.089  dev accuracy 0.855  parse failures 0.000  prose loss -0.220  cloze 22/60
replay-s1 step 50  train loss 2.330  dev loss 0.082  dev accuracy 0.865  parse failures 0.000  prose loss -0.266  cloze 20/60
replay-s1 step 60  train loss 2.622  dev loss 0.084  dev accuracy 0.840  parse failures 0.000  prose loss -0.278  cloze 20/60
```

![[diagram: 08-checkpoints | Dev accuracy, dev loss and the rise in prose loss at every checkpoint of four runs; the chosen checkpoint is circled on the accuracy panel and the lowest-loss one on the loss panel.]]

Read the table in three passes. Accuracy: by step 50 every run sits between 0.845 and 0.900 on dev; at step 10 the replay runs have not yet learned to stop (parse failures 0.595 and 0.650), which only the separate column shows. The floor: the plain runs raise the loss on general prose by 1.1 to 1.6 nats from step 20 on, four to five times the limit, while the replay runs lower it by 0.09 to 0.29. The seeds: at step 30 the two replay runs score 0.820 and 0.845, a gap of 2.5 points on 200 items, the noise to keep in mind when ranking checkpoints.

**Choosing.** The next block applies the rule of section 7 to the 24 candidates, then shows what the default would have picked.

```python
from scipy.stats import spearmanr
rows = [dict(r) for log in runs.values() for r in log]
for r in rows:
    f = floor_check(floor_base, r["floor"], RULE["max_prose_rise"], RULE["max_cloze_drop"])
    r.update(prose_rise=f["prose_rise"], cloze=sum(r["floor"]["cloze"]), floor_ok=f["holds"])
eligible = [r for r in rows if r["parse_fail"] <= RULE["max_parse_fail"] and r["floor_ok"]]
best = max(r["accuracy"] for r in eligible); se = sqrt(best * (1 - best) / len(dev))
tied = [r for r in eligible if r["accuracy"] >= best - se]                              # within one standard error of the best
chosen = min(tied, key=lambda r: (r["step"], r["run"]))                                 # then the earliest step: least training, least drift
by_loss = min(rows, key=lambda r: r["dev_loss"])
show = lambda r: (f"{r['run']} step {r['step']}: dev accuracy {r['accuracy']:.3f}, dev loss {r['dev_loss']:.3f}, parse failures {r['parse_fail']:.3f}, "
                  f"prose loss {r['prose_rise']:+.3f}, cloze {r['cloze']}/{len(CLOZE)}, floor {'holds' if r['floor_ok'] else 'FAILS'}")
print(f"{len(rows)} candidates, {len(eligible)} pass the parse and floor rules, {len(tied)} within one standard error ({se:.3f}) of the best dev accuracy {best:.3f}")
print("chosen by the rule :", show(chosen))
print("lowest dev loss    :", show(by_loss))
rho = spearmanr([r["dev_loss"] for r in rows], [r["accuracy"] for r in rows])
print(f"rank correlation between dev loss and dev accuracy over the {len(rows)} candidates: {rho.statistic:+.2f}")
```

Output:

```text
24 candidates, 8 pass the parse and floor rules, 4 within one standard error (0.025) of the best dev accuracy 0.855
chosen by the rule : replay-s1 step 30: dev accuracy 0.845, dev loss 0.092, parse failures 0.000, prose loss -0.207, cloze 24/60, floor holds
lowest dev loss    : plain-s1 step 50: dev accuracy 0.900, dev loss 0.072, parse failures 0.000, prose loss +1.499, cloze 25/60, floor FAILS
rank correlation between dev loss and dev accuracy over the 24 candidates: -0.93
```

Of 24 candidates, 8 pass the parse and floor rules: the plain runs fail on prose loss, the replay runs' first checkpoints on parse failures, and replay-s1 on the cloze limit from step 50 (20 of 60 against the base's 27). The best eligible dev accuracy is 0.855, one standard error is 0.025, four candidates are inside it, and the earliest is replay-s1 at step 30. The default would have picked plain-s1 at step 50: lowest dev loss (0.072), the highest dev accuracy of all (0.900), and 1.5 nats of forgotten prose. Here validation loss and accuracy agree (rank correlation $-0.93$ over the 24 candidates), so I did not reproduce the disagreement that InstructGPT and LIMA report over many epochs of chat data; what the loss cannot see is the floor.

**The test set, read once.** The chosen checkpoint, its seed twin (the same recipe and step with the other seed) and the best baseline are scored on the 400 test tickets, and the three comparisons of the rule are computed.

```python
def load(run_name, step):
    m = GPT2LMHeadModel.from_pretrained("gpt2"); m.load_state_dict(torch.load(CKPT / f"{run_name}-{step}.pt")); return m.eval()

test = splits["test"]; twin_name = chosen["run"].replace("s0", "s1") if chosen["run"].endswith("s0") else chosen["run"].replace("s1", "s0")
served = lambda m: run(m, test, [P.serving_prompt(t) for t in test])                   # the test set is read once, here
tuned, twin = served(load(chosen["run"], chosen["step"])), served(load(twin_name, chosen["step"]))
baseline = run(base, test, [retrieved_prompt(t) for t in test], stop_at_newline=True)   # the baseline that won on dev
for name, recs in [("best prompt baseline (5 retrieved)", baseline), (f"fine-tune {chosen['run']} step {chosen['step']}", tuned), (f"seed twin {twin_name} step {chosen['step']}", twin)]:
    s = summary(recs); sl = lambda flag: summary([r for r in recs if r["rephrased"] == flag])["accuracy"]
    print(f"{name:36s} accuracy {s['accuracy']:.3f}  parse failures {s['parse_fail']:.3f}  usual phrasing {sl(False):.3f}  rephrased {sl(True):.3f}")

def compare(a, b, label, subset=lambda r: True):
    idx = [i for i, r in enumerate(a) if subset(r)]
    r = paired([a[i]["correct"] for i in idx], [b[i]["correct"] for i in idx])
    print(f"{label}: {r['a']:.3f} -> {r['b']:.3f}, difference {r['diff']:+.3f} (95% {r['lo']:+.3f} to {r['hi']:+.3f}) on {r['n']} items; better on {r['up']}, worse on {r['down']}, exact p {r['p_exact']:.2g}")
    return r
gain = compare(baseline, tuned, "fine-tune vs baseline, all items")
gain_usual = compare(baseline, tuned, "   usual phrasing only", lambda r: not r["rephrased"])
gain_rephrased = compare(baseline, tuned, "   rephrased only", lambda r: r["rephrased"])
seed_gap = compare(twin, tuned, "seed twin vs chosen run, all items")

dev_base = dev_runs["5 retrieved examples"]                  # the same baseline on dev: why did it score 0.725 there and 0.830 on test?
by_slice = lambda recs, flag: summary([r for r in recs if r["rephrased"] == flag])
share = sum(r["rephrased"] for r in dev_base) / len(dev_base)
print(f"baseline on dev : usual {by_slice(dev_base, False)['accuracy']:.3f} ({by_slice(dev_base, False)['n']} items), rephrased {by_slice(dev_base, True)['accuracy']:.3f} ({by_slice(dev_base, True)['n']} items)")
print(f"baseline on test: usual {by_slice(baseline, False)['accuracy']:.3f}, rephrased {by_slice(baseline, True)['accuracy']:.3f}; at dev's slice mix ({share:.0%} rephrased) the test accuracies give {(1 - share) * by_slice(baseline, False)['accuracy'] + share * by_slice(baseline, True)['accuracy']:.3f}")
```

Output:

```text
best prompt baseline (5 retrieved)   accuracy 0.830  parse failures 0.000  usual phrasing 0.886  rephrased 0.685
fine-tune replay-s1 step 30          accuracy 0.845  parse failures 0.000  usual phrasing 0.875  rephrased 0.766
seed twin replay-s0 step 30          accuracy 0.838  parse failures 0.000  usual phrasing 0.855  rephrased 0.793
fine-tune vs baseline, all items: 0.830 -> 0.845, difference +0.015 (95% -0.030 to +0.060) on 400 items; better on 46, worse on 40, exact p 0.59
   usual phrasing only: 0.886 -> 0.875, difference -0.010 (95% -0.056 to +0.035) on 289 items; better on 21, worse on 24, exact p 0.77
   rephrased only: 0.685 -> 0.766, difference +0.081 (95% -0.031 to +0.194) on 111 items; better on 25, worse on 16, exact p 0.21
seed twin vs chosen run, all items: 0.838 -> 0.845, difference +0.007 (95% -0.018 to +0.033) on 400 items; better on 15, worse on 12, exact p 0.7
baseline on dev : usual 0.832 (131 items), rephrased 0.522 (69 items)
baseline on test: usual 0.886, rephrased 0.685; at dev's slice mix (34% rephrased) the test accuracies give 0.816
```

![[diagram: 08-paired | Paired accuracy differences on the test set with 95% intervals, against the ship rule's minimum for the lower end.]]

The result is not the one the dev numbers suggested. On the test set the retrieved-examples baseline scores 0.830, better than its 0.725 on dev, and the rephrased share explains little of that. By slice the baseline scores 0.832 on usual and 0.522 on rephrased tickets on dev, and 0.886 and 0.685 on test; at dev's slice mix the test scores give 0.816. The rest is a gain inside both slices, mostly sampling noise on the small dev slices. The fine-tune scores 0.845. Paired, the gain is $+0.015$ with an interval of $-0.030$ to $+0.060$ (46 items better, 40 worse, $p = 0.59$): no gain can be claimed. On the usual phrasing the difference is $-0.010$; on the rephrased tickets it is $+0.081$ with an interval of $-0.031$ to $+0.194$, suggestive and unresolved on 111 items. The seed twin differs from the chosen run by only $+0.007$, so training noise is small next to the item noise. The systems disagree on 86 of 400 items (21.5%), so a 5-point gain would need about 675 items to show, and clearing the rule's +0.05 lower end at 400 items needs a true gain near 0.11.

**What the planted bugs do.** The CI of section 8 failed three tests on `pipeline_v1.py`. The next block trains a model with that pipeline, 30 steps, and serves it two ways: with the prompt that file would send (a trailing space) and with the correct one.

```python
V1 = importlib.import_module("pipeline_v1")             # the first version of section 8, with its three mistakes
log = train("buggy", 0, 0.0, steps=30, every=30, pipeline=V1)
m = load("buggy", 30)
for label, serve in [("served with v1's prompt (trailing space)", V1.serving_prompt), ("served with the correct prompt", P.serving_prompt)]:
    recs = run(m, dev, [serve(t) for t in dev]); s = summary(recs)
    print(f"{label:42s} accuracy {s['accuracy']:.3f}  parse failures {s['parse_fail']:.3f}  lenient accuracy {s['lenient_accuracy']:.3f}  stops {dict(Counter(r['stop'] for r in recs))}")
print("one reply:", repr(recs[0]["raw"]))
```

Output:

```text
served with v1's prompt (trailing space)   accuracy 0.000  parse failures 1.000  lenient accuracy 0.790  stops {'length': 200}
served with the correct prompt             accuracy 0.000  parse failures 1.000  lenient accuracy 0.800  stops {'length': 200}
one reply: ' {"queue": "shipping"} {"queue": "shipping"} {"queue'
```

With either prompt, the model trained with `pipeline_v1.py` never stops: all 200 replies run out the 16 allowed tokens and continue into further objects, so strict accuracy is 0.000 and parse failures are 1.000. Lenient accuracy is 0.790 and 0.800, close to the good models: the model picks the right queue, and the product could use none of its replies. That is the split of section 3 in a real run. The trailing space moved lenient accuracy by one point; the masked end-of-turn label is the bug that matters.

**The decision and the paperwork.** The last block applies the rule to the test numbers (a seed clause stands in for cost and latency, which need production), fills in the release checklist, and prints a short model card.

```python
import hashlib
tuned_s, twin_s, base_s = summary(tuned), summary(twin), summary(baseline)
fl = floor_check(floor_base, chosen["floor"], RULE["max_prose_rise"], RULE["max_cloze_drop"])
clauses = [("task: lower end of the paired gain over the best baseline >= %+.2f" % RULE["min_gain_lower_bound"], gain["lo"], gain["lo"] >= RULE["min_gain_lower_bound"]),
           ("format: parse failures <= %.0f%%" % (100 * RULE["max_parse_fail"]), tuned_s["parse_fail"], tuned_s["parse_fail"] <= RULE["max_parse_fail"]),
           ("floor: prose loss rise (upper bound) <= %.2f nats, cloze drop <= %.2f" % (RULE["max_prose_rise"], RULE["max_cloze_drop"]), fl["prose_rise_hi"], fl["holds"]),
           ("slices: lower end of the gain >= -%.2f on usual and on rephrased tickets" % RULE["max_slice_drop"], min(gain_usual["lo"], gain_rephrased["lo"]), min(gain_usual["lo"], gain_rephrased["lo"]) >= -RULE["max_slice_drop"]),
           ("seed: twin within %.2f of the chosen run" % RULE["max_seed_gap"], abs(seed_gap["diff"]), abs(seed_gap["diff"]) <= RULE["max_seed_gap"])]
for text, value, ok in clauses: print(f"{'PASS' if ok else 'FAIL'}  {text}   (measured {value:+.3f})")
verdict = all(ok for _, _, ok in clauses)
print("decision:", "go to the shadow stage" if verdict else "do not ship")

release = hashlib.sha256((open("pipeline.py").read() + "|greedy|16|eos|gpt2|" + f"{chosen['run']}-{chosen['step']}").encode()).hexdigest()[:12]
checklist = [("ship rule older than the first run", "done", "RULE, printed before the first training run"),
             ("sets frozen, overlap test passes", "done", "task.py splits, 5 CI tests pass"),
             ("baseline with comparable effort, same items and decoding", "done", "3 prompts tuned on dev; 5 retrieved examples won"),
             ("paired gain clears the rule", "done" if clauses[0][2] else "FAILED", f"{gain['diff']:+.3f}, lower end {gain['lo']:+.3f}"),
             ("parse failures inside the limit", "done" if clauses[1][2] else "FAILED", f"{tuned_s['parse_fail']:.3f}"),
             ("no slice worse than the baseline", "done" if clauses[3][2] else "FAILED", f"usual {gain_usual['diff']:+.3f}, rephrased {gain_rephrased['diff']:+.3f}"),
             ("floor holds", "done" if clauses[2][2] else "FAILED", f"prose {fl['prose_rise']:+.3f} nats, cloze {sum(floor_base['cloze'])} -> {sum(chosen['floor']['cloze'])} of {len(CLOZE)}"),
             ("checkpoint chosen by the rule", "done", f"{chosen['run']} step {chosen['step']}"),
             ("the artifact evaluated is the artifact served", "done", "full fp32 weights, no merge, no quantization"),
             ("template, decoding and weights pinned as one release", "done", f"release id {release} (a real id also hashes the weights file)"),
             ("latency and cost measured", "NOT DONE", f"only prompt tokens per request: {tuned_tokens:.0f} against {base_tokens:.0f}"),
             ("rollback rehearsed", "NOT DONE", "no production in this toy"),
             ("monitors exist", "NOT DONE", "the drift block below is a simulation")]
for item, status, evidence in checklist: print(f"{status:9s} {item:57s} {evidence}")

ci = lambda r: 1.96 * sqrt(r["accuracy"] * (1 - r["accuracy"]) / r["n"])
print(f"""
Model card (short form)
  base      : gpt2 (GPT-2 small, 124M parameters), full fine-tune, {chosen['run']} step {chosen['step']} of 60, batch 16, learning rate 5e-5
  data      : {len(splits['train'])} synthetic tickets (task.py, seed 1), exact-duplicate decontamination against dev and test, 5% of labels wrong by design
  evaluation: {len(test)} test tickets ({sum(t['rephrased'] for t in test) / len(test):.0%} rephrased). Accuracy {tuned_s['accuracy']:.3f} +/- {ci(tuned_s):.3f}; best prompt baseline {base_s['accuracy']:.3f} +/- {ci(base_s):.3f}
              paired gain {gain['diff']:+.3f} (95% {gain['lo']:+.3f} to {gain['hi']:+.3f}); parse failures {tuned_s['parse_fail']:.3f}; usual {gain_usual['b']:.3f}, rephrased {gain_rephrased['b']:.3f}
  use       : routing support tickets to the five queues of task.py; not evaluated on other queues or languages
  limits    : rephrased tickets are worse than usual ones; one task, one seed pair, labels 5% noisy; no production traffic seen
  operations: prompt 'Ticket: ...\\nRoute:', greedy, 16 new tokens, stop on end-of-sequence; rollback to the prompt baseline""")
```

Output:

```text
FAIL  task: lower end of the paired gain over the best baseline >= +0.05   (measured -0.030)
PASS  format: parse failures <= 1%   (measured +0.000)
PASS  floor: prose loss rise (upper bound) <= 0.30 nats, cloze drop <= 0.10   (measured -0.176)
FAIL  slices: lower end of the gain >= -0.05 on usual and on rephrased tickets   (measured -0.056)
PASS  seed: twin within 0.05 of the chosen run   (measured +0.007)
decision: do not ship
done      ship rule older than the first run                        RULE, printed before the first training run
done      sets frozen, overlap test passes                          task.py splits, 5 CI tests pass
done      baseline with comparable effort, same items and decoding  3 prompts tuned on dev; 5 retrieved examples won
FAILED    paired gain clears the rule                               +0.015, lower end -0.030
done      parse failures inside the limit                           0.000
FAILED    no slice worse than the baseline                          usual -0.010, rephrased +0.081
done      floor holds                                               prose -0.207 nats, cloze 27 -> 24 of 60
done      checkpoint chosen by the rule                             replay-s1 step 30
done      the artifact evaluated is the artifact served             full fp32 weights, no merge, no quantization
done      template, decoding and weights pinned as one release      release id 3ebcef99c7bd (a real id also hashes the weights file)
NOT DONE  latency and cost measured                                 only prompt tokens per request: 33 against 263
NOT DONE  rollback rehearsed                                        no production in this toy
NOT DONE  monitors exist                                            the drift block below is a simulation

Model card (short form)
  base      : gpt2 (GPT-2 small, 124M parameters), full fine-tune, replay-s1 step 30 of 60, batch 16, learning rate 5e-5
  data      : 300 synthetic tickets (task.py, seed 1), exact-duplicate decontamination against dev and test, 5% of labels wrong by design
  evaluation: 400 test tickets (28% rephrased). Accuracy 0.845 +/- 0.035; best prompt baseline 0.830 +/- 0.037
              paired gain +0.015 (95% -0.030 to +0.060); parse failures 0.000; usual 0.875, rephrased 0.766
  use       : routing support tickets to the five queues of task.py; not evaluated on other queues or languages
  limits    : rephrased tickets are worse than usual ones; one task, one seed pair, labels 5% noisy; no production traffic seen
  operations: prompt 'Ticket: ...\nRoute:', greedy, 16 new tokens, stop on end-of-sequence; rollback to the prompt baseline
```

The rule says do not ship. Two of five clauses fail: the lower end of the paired gain is $-0.030$ against a required $+0.05$, and the lower end on the usual phrasing is $-0.056$, below the slice margin of $-0.05$, the same 0.05 the rule uses for the gain and the seed gap. The format, floor and seed clauses pass, and the three checklist lines not done are the ones that need production. Do not respond by choosing another checkpoint and reading the test set again: that turns it into a dev set. The finding is about the baseline. Five similar labeled tickets give GPT-2 a strong baseline here, because it can copy a nearby label, and a 300-example fine-tune did not beat it. The options are to ship the retrieved prompt (263 tokens a request against 33), to collect more data, or to change the recipe, each judged on a fresh test set.

**After launch.** Suppose the chosen model had shipped. It sees four weeks of simulated traffic, with the share of rephrased tickets rising from 0 to 60% (my simulation of drift), and 100 labeled tickets a week.

```python
vocab = {w for t in splits["train"] for w in re.findall(r"[a-z']+", t["text"].lower())}
def new_word_share(items):                              # needs no labels: the share of words the training set never contained
    words = [w for t in items for w in re.findall(r"[a-z']+", t["text"].lower())]; return sum(w not in vocab for w in words) / len(words)

model = load(chosen["run"], chosen["step"]); rng = random.Random(7)
print("week  rephrased share of traffic  new-word share  accuracy on 100 labeled tickets")
for week, share in enumerate([0.0, 0.2, 0.4, 0.6], 1):  # my simulation of traffic drifting away from the training phrasing
    items = [dict(make(rng, rephrased=rng.random() < share), id=f"week{week}-{i}") for i in range(100)]
    s = summary(run(model, items, [P.serving_prompt(t) for t in items]))
    print(f"{week:4d}  {share:26.0%}  {new_word_share(items):14.3f}  {s['accuracy']:.2f}   (parse failures {s['parse_fail']:.2f})")
```

Output:

```text
week  rephrased share of traffic  new-word share  accuracy on 100 labeled tickets
   1                          0%           0.000  0.91   (parse failures 0.00)
   2                         20%           0.081  0.81   (parse failures 0.00)
   3                         40%           0.178  0.80   (parse failures 0.00)
   4                         60%           0.230  0.89   (parse failures 0.00)
```

The new-word share rises with the drift, 0.000, 0.081, 0.178 and 0.230, as a label-free signal should. The labeled accuracy does not follow: 0.91, 0.81, 0.80 and 0.89. With 100 tickets a week the 95% half-width at 85% is about $\pm 0.07$, as large as the effect. Alert on the label-free signal at once, and pool labeled weeks before reading a trend into the labeled number.

## Limits and open questions

**What is established.** The paired statistics (Miller); position and verbosity bias in the 2023 judges (Zheng et al.); the mismatch between validation loss and SFT output quality (InstructGPT and LIMA, each on its own data); canary arithmetic (the SRE Workbook).

**One group's claim on its own benchmark.** Length-controlled win rates raise the correlation with Chatbot Arena from 0.94 to 0.98 on AlpacaEval (Dubois et al.): evidence about one benchmark and judge family, not proof for your task. Self-preference rising with self-recognition comes from fine-tuning experiments on a few models (Panickssery et al.).

**What I ran or simulated, and what it does not show.** The task is a toy with a built-in 0.95 ceiling and a drift slice I designed. The model is GPT-2 small, and a retrieved-examples prompt that lets it copy the label of a nearby ticket turned out to be a baseline the fine-tune could not beat; with a different task, model or data size the result would differ. There are two seeds per recipe and one seed pair at the chosen checkpoint, so the seed noise measured here is itself noisy. The judge is a simulation with weights I chose: it shows what the controls can recover, not how biased a real judge is. The cost model, the canary sizing and the drift simulation rest on stated assumptions, and the ship thresholds are mine. None of it is evidence about your product.

**What is not known.**
- **How small a floor can be.** It depends on the losses you need to catch: 60 items catch a 16-point drop and miss a 5-point one, and no source I opened gives a rule for the size a product needs.
- **Whether an agreeing judge is a valid judge.** Agreement shows the judge reproduces those humans' preferences, not that the preferences measure what the product needs.
- **Contamination you cannot see.** If the base model's pre-training data contained your test items, baseline and fine-tune are both inflated, and a paired comparison cancels only part of it (lecture 1, section 10; `what-model-scores-establish`, section 8).
- **The cost of human evaluation.** Section 12's total is dominated by labels, and no agreed method replaces them at the same trust.
- **Multiple looks.** A rule with five clauses, slices and several metrics has many chances to pass or fail by luck; the intervals here are per comparison and not corrected for that.

## In practice

**Put the rule in the repository, before the first run.** A file, reviewed like code, so that changing it leaves a visible diff:

```text
ship_rule:                                  # the toy's values; yours are a product decision
  task:    paired gain over best baseline, lower 95% bound >= 0.05, all test items
  format:  parse failures <= 1%
  floor:   prose loss rise (upper bound) <= 0.30 nats; cloze accuracy drop <= 0.10
  slices:  lower bound of the gain >= -0.05 on every slice listed in eval/slices.yaml
  seed:    the same recipe with another seed within 0.05 on the test set
  cost:    prompt tokens per request <= baseline; p99 latency <= current model
```

**Make the evaluation a job, not a notebook.** One command takes a model path, runs the dev set, the floor and the CI tests, and writes a row like section 7's, on a pinned decoding configuration and a pinned judge.

**In a review, look for:** a baseline that got one prompt and an hour; two systems decoded differently; accuracy without the parse-failure rate; a checkpoint chosen by validation loss; a test set read after every tweak (ask how many times it was read); a judge without both orders, a length report or an agreement sample; a floor measured once; an adapter evaluated unmerged and shipped merged; a template that lives in two places; a rollback nobody rehearsed.

**Common mistakes at work.** Tuning the prompt on the test set. Calling a win over the zero-shot model a win over the baseline. Labelers who can see which model wrote a reply. Treating a 2-point gain on 200 items as real. Shipping to everyone because the offline numbers were good.

> **Common mistake.** Reading the paired test as a license to stop at the item count of the pilot. The interval says whether this gain is real on this distribution. It says nothing about traffic that moves, which is why section 11 exists.

## Explain it back

<details><summary>Prompt: Walk a colleague through how you decide that a fine-tune is good enough to ship.</summary>

A good explanation covers:
- The ship rule is written first: a task gain, a parse limit, a floor, a slice check and a cost line.
- Sets with jobs (training, dev to choose, a test set read once, a floor suite), built before training and checked for overlap in CI.
- A baseline with comparable effort, decoded the same way and scored strictly; accuracy and parse failures reported apart.
- A paired interval and an exact test; the item count from the disagreement rate; seed noise and selection.
- The checkpoint chosen by a rule on the evaluation; then shadow, canary, rollback and monitoring.
</details>

<details><summary>Prompt: Explain why a paired comparison can separate two systems that two separate intervals cannot, and how you would size one.</summary>

A good explanation covers:
- Only items on which the systems disagree carry information; the variance of the difference is the two variances minus twice their covariance.
- The lecture's case: unpaired intervals just touching, paired $+0.054$ to $+0.206$, 45 items against 19, $p = 0.0016$.
- The exact test: each discordant item is a fair coin under no difference.
- $n = 7.85\,\omega^2/\delta^2$, with $\omega^2$ about the disagreement share, taken from a pilot.
</details>

<details><summary>Prompt: Your judge prefers the new model 70% of the time. Explain how you would find out whether that is real.</summary>

A good explanation covers:
- The known biases (slot, length, self-preference); judge both orders and count only agreement.
- Swapping fixes slot and not length; length control reads a regression at zero length difference.
- A judge from another family, a reference answer, a pinned version, and an agreement sample with humans.
</details>

<details><summary>Prompt: Explain which tests you would run in CI around a fine-tuning pipeline, and why they need no GPU.</summary>

A good explanation covers:
- The end-of-turn token is trained; prompt and padding positions have no label; the serving prompt is a prefix of the training text; no evaluation item in any training set.
- A slower stage on a tiny model: packed loss equals unpacked loss, equal loss under different accumulation, merged artifact equals adapter output.
- They act on tokens, masks and small tensors, so they run in seconds; plant a bug to see each test fail before trusting it.
</details>

## Interview questions

<details><summary>Question: After a retrain your task accuracy fell 3 points. How do you tell whether the model got worse or its format broke?</summary>

Model answer. Look at parse failures and lenient accuracy beside strict accuracy. If parse failures rose and lenient accuracy is flat, the model still picks the right answer and breaks the format: suspect the template, the end-of-turn label or the decoding configuration, run the CI checks, and print raw replies with their stop reasons. If parse failures are flat and lenient accuracy fell too, the skill got worse: compare paired with the previous release, by slice, and check the floor.

Weak answer: "Accuracy dropped, so train longer or add data." It does not find which of two different problems it is.

Follow-up: Why count a parse failure as wrong? The product cannot use the reply; the separate rate says which fix to reach for.
</details>

<details><summary>Question: How do you evaluate a fine-tune and decide to ship it?</summary>

Model answer. Before training, write a ship rule: a task gain, a parse limit, a capability floor, a slice check and a cost line. Build a dev set for choosing and a test set read once, labeled and checked for overlap with the training data. Build the best prompt-only baseline you can, with retrieved examples if they help, and decode both systems the same way. Compare on the same items with a paired interval and an exact test; report parse failures and slices; run the floor before and after. Choose the checkpoint by a rule on dev accuracy with the parse and floor limits applied, read the test set once, and apply the rule. Then ship through a shadow and a canary with a rehearsed rollback.

Weak answer: "Check that validation loss went down and the benchmark scores look good." Validation loss is not the product, and a benchmark chosen after the run is not a test.

Follow-up: What if the interval of the gain includes zero? You cannot claim a gain: label more items, claim less (not worse, cheaper), or do not ship. In the lecture's run the fine-tune did not beat a retrieved-examples prompt, and the answer was not to ship.
</details>

<details><summary>Question: Validation loss is lowest at one checkpoint and dev accuracy peaks at another. Which do you ship?</summary>

Model answer. The one the rule picks on the evaluation. Drop checkpoints that fail the parse or floor limits, take the best dev accuracy, treat anything within one standard error as tied and take the earliest. InstructGPT found SFT models overfit on validation loss after one epoch while ratings kept improving, and LIMA found perplexity uncorrelated with generation quality. In the lecture's run the lowest-loss checkpoint had also forgotten 1.5 nats of prose and failed the floor. Confirm once on the test set, with a second seed.

Weak answer: "The lowest loss," or "the highest accuracy." The first uses a proxy; the second ignores that the best of many noisy candidates is inflated: the best of ten equal candidates scored 0.888 on dev against a true 0.850.

Follow-up: If two checkpoints differ by less than a standard error? They are tied; take the earlier, with less drift.
</details>

<details><summary>Question: How many examples do you need to trust a 2-point gain?</summary>

Model answer. It depends on how often the two systems disagree. In a paired design the items needed are about $7.85\,\omega^2/\delta^2$, where $\omega^2$ is close to the disagreement share and $\delta$ the gain: about 1,960 items at 10% disagreement, 3,925 at 20% and 5,890 at 30%. Take the disagreement from a pilot; if you cannot label that many, raise the margin or claim non-inferiority.

Weak answer: "A few hundred is fine." The count follows from the gain and the disagreement.

Follow-up: Does pairing always help? It helps when the systems agree on which items are hard; with independent errors the variance equals the unpaired one.
</details>

<details><summary>Question: Your judge loves the new model. How do you know it is not length?</summary>

Model answer. Check lengths first. Judge both orders and count a win only if it holds in both, which removes slot bias and not length. Then regress the verdict on the length difference and read the win rate at zero difference, with a bootstrap interval. Use a judge from another family and an agreement sample against human labels. Singhal et al. showed that length alone can account for most RLHF gains.

Weak answer: "Use a stronger judge." A stronger judge can still prefer longer answers.

Follow-up: In the lecture's equal-quality, longer-answer case, what did both orders report? 0.387 wins against 0.222 losses, still lopsided; the length-controlled rate was 0.518 against a reference 0.500.
</details>

<details><summary>Question: You will replace a prompted model with a fine-tuned one. How do you roll it out and what do you watch?</summary>

Model answer. Offline gates first: the ship rule, the CI tests, the card. Then a shadow: copy production requests to the new model, discard its answers, and measure parse failures, reply length, latency and disagreement with the current model; label a sample of the disagreements. Then a canary of a few percent against a control, judged on metrics it can resolve in its time, widened in stages. Keep the old model loaded for a rollback window, with template and decoding settings versioned together, and fix the rollback trigger in advance. After launch, watch label-free drift signals daily and a labeled sample weekly.

Weak answer: "Deploy to a small group and see." A canary cannot resolve small quality losses in days (a three-point rise in errors needed about 2,400 labeled requests per arm), so the quality check belongs in the shadow and the labeled sample.

Follow-up: Shadow against canary? A shadow serves no user and can compare outputs; a canary serves a few users and shows what they do.
</details>

## Check yourself

<details><summary>Why are the dev set and the test set separate, and what does "read once" prevent?</summary>The dev set chooses, so the winner's dev score is inflated by selection (the best of ten equal candidates scored 0.888 on dev and 0.850 on fresh items). A test set read once gives an unbiased number; reading it after every tweak makes it a second dev set.</details>

<details><summary>Ten fixed examples score 0.595 and five retrieved examples 0.725 on 200 items, with unpaired intervals of plus or minus 0.068 and 0.062. Why can the paired test still call the difference real?</summary>Only the items on which the two disagree count: the retrieved prompt was better on 45 and worse on 19. The paired interval is +0.054 to +0.206 and p = 0.0016. Pairing removes the variance the systems share.</details>

<details><summary>A new model beats the old one in both slot orders, 39% to 22%, and its answers are longer. What is your next check?</summary>Length. Swapping orders removes slot bias and leaves length bias. Read the win rate at zero length difference from a regression, report mean lengths, and add another judge family and a human agreement sample.</details>

<details><summary>What does a parse failure cost in the accuracy, and why report it separately?</summary>It counts as wrong, because the product cannot use the reply. The separate rate and the lenient accuracy show whether the model knows the answer and breaks the format, or lacks the skill.</details>

<details><summary>Why does a 5% canary usually fail to catch a three-point rise in wrong answers within a few days?</summary>Resolving 15% against 18% wrong needs about 2,400 labeled requests per arm, far more than a canary sees or anyone labels. A canary catches loud failures; quality losses are caught by the shadow, the labeled sample and the offline evaluation.</details>

## References
