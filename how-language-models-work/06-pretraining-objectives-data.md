---
format: 2
course: how-language-models-work
order: 6
slug: pretraining-objectives-data
title: Pretraining objectives and data
promise: Follow training text from a raw web crawl to a parameter update, and say what the objective, the loss mask and the data each decide about the model.
visibility: public
video: false
minutes: 45
objectives:
  - Walk one piece of text through tokens, prediction, loss and a parameter update, with real numbers.
  - Compare next-token prediction, masked language modeling, span corruption and fill-in-the-middle, and say which positions each one scores.
  - Say which tokens belong in the loss and which do not (padding, prompts, separators), and measure the difference.
  - Explain what warm-up and a decay schedule do, and what is and is not known about why.
  - Name the stages of a web-data pipeline, explain why a data mixture is not proportional to source size, and say what repeating data costs.
prerequisites: [next-token-prediction, one-transformer-block, decoder-only-models]
sources:
  - { id: T5, title: "Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer (arXiv 1910.10683)", url: "https://arxiv.org/abs/1910.10683", used_for: "section 2.2 (C4 cleaning rules), sections 3.1.4 and 3.3-3.4 (objective comparison, Tables 2 and 3-9: unfiltered data, repeated data), section 3.1.2 (34B tokens, batch of 65,536 tokens)" }
  - { id: BERT, title: "BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding (arXiv 1810.04805v2)", url: "https://arxiv.org/abs/1810.04805", used_for: "section 3.1 (masked LM: 15 percent of positions, loss only there)" }
  - { id: ELECTRA, title: "ELECTRA: Pre-training Text Encoders as Discriminators Rather Than Generators (Clark et al., ICLR 2020, arXiv 2003.10555v1)", url: "https://arxiv.org/abs/2003.10555", used_for: "abstract and section 1 (MLM learns from only 15 percent of tokens; replaced token detection is defined over all tokens)" }
  - { id: FIM, title: "Efficient Training of Language Models to Fill in the Middle (Bavarian et al., arXiv 2207.14255v1)", url: "https://arxiv.org/abs/2207.14255", used_for: "abstract, sections 1 and 3 (the transformation, sentinels, PSM and SPM, FIM rate, character-level cuts, loss on all three sections, FIM is learned for free in pretraining), section 4 (FIM rate ablation)" }
  - { id: MiniCPM, title: "MiniCPM: Unveiling the Potential of Small Language Models with Scalable Training Strategies (arXiv 2404.06395)", url: "https://arxiv.org/abs/2404.06395", used_for: "section 4 (cosine schedule analysis, the warmup-stable-decay scheduler, a decay of 10 percent of the steps is enough, experiments on 0.036B models)" }
  - { id: RAdam, title: "On the Variance of the Adaptive Learning Rate and Beyond (Liu et al., ICLR 2020, arXiv 1908.03265)", url: "https://arxiv.org/abs/1908.03265", used_for: "abstract (warm-up as variance reduction for adaptive optimizers)" }
  - { id: UntunedWarmup, title: "On the Adequacy of Untuned Warmup for Adaptive Optimization (Ma and Yarats, arXiv 1910.04209)", url: "https://arxiv.org/abs/1910.04209", used_for: "abstract (an alternative explanation based on the size of the update; linear warm-up over 2/(1 - beta2) iterations as a rule of thumb)" }
  - { id: PreLN, title: "On Layer Normalization in the Transformer Architecture (Xiong et al., ICML 2020, arXiv 2002.04745)", url: "https://arxiv.org/abs/2002.04745", used_for: "abstract (post-LN gradients near the output are large at initialization, so warm-up helps; pre-LN removes the need)" }
  - { id: Llama2, title: "Llama 2: Open Foundation and Fine-Tuned Chat Models (arXiv 2307.09288)", url: "https://arxiv.org/abs/2307.09288", used_for: "section 3.1 (supervised fine-tuning: loss zeroed on user-prompt tokens)" }
  - { id: Llama3, title: "The Llama 3 Herd of Models (arXiv 2407.21783)", url: "https://arxiv.org/abs/2407.21783", used_for: "section 3.1 (web data curation, data mix, annealing), section 3.4 (training recipe, learning rate, batch sizes), Figure 1 caption" }
  - { id: GPT3, title: "Language Models are Few-Shot Learners (arXiv v4)", url: "https://arxiv.org/abs/2005.14165", used_for: "section 2.2 and Table 2.2 (dataset mixture and epochs), Appendix A (quality classifier, MinHash), Appendix B (optimizer, packing)" }
  - { id: Chinchilla, title: "Training Compute-Optimal Large Language Models (arXiv 2203.15556)", url: "https://arxiv.org/abs/2203.15556", used_for: "section 2 and Appendix B (cosine schedule length must match training tokens), section 4.1 (AdamW)" }
  - { id: Lee, title: "Deduplicating Training Data Makes Language Models Better (arXiv 2107.06499)", url: "https://arxiv.org/abs/2107.06499", used_for: "abstract (a 61-word sentence repeated over 60,000 times in C4; ten times less memorized text after deduplication)" }
  - { id: Muennighoff, title: "Scaling Data-Constrained Language Models (arXiv 2305.16264)", url: "https://arxiv.org/abs/2305.16264", used_for: "abstract (up to 4 epochs of repeated data cost negligible loss; more repetition decays to zero value; about 400 runs up to 9B parameters and 900B tokens)" }
  - { id: GPT2Card, title: "GPT-2 model card (openai-community/gpt2)", url: "https://huggingface.co/openai-community/gpt2", used_for: "124M parameters; WebText (outbound Reddit links with at least 3 karma, Wikipedia removed, not released); the model I ran for the one-sentence experiment and the loss-mask check" }
checked: 2026-11-25
---

## In brief

A language model learns by reading with the next word covered.

Picture a student in an enormous library. A helper opens a book, covers the next word, and the student guesses it. Then the word is uncovered, and the student shifts a little toward whatever would have been the better guess. Nobody gives a lesson, a definition or a grade. The only signal is how surprised the student was. After trillions of words the guesses get good.

Three things decide what this student becomes.

The first is the game. Covering the next word is one game. Another is to hide a few words in the middle of a sentence and ask for them. Another is to cut a piece out of the middle of a file of code and ask for it back, given what comes before and after. Same library, different practice, and a different set of guesses that get scored.

The second is which guesses count. The teacher can decide that guesses on the question itself earn nothing, and only the answer is graded. Counting the wrong guesses, or counting padding, changes what is learned.

The third is the library. Most of the raw web is menus, spam, error messages and copies of copies. Before the student reads, most of it is thrown away, and then someone decides how much of each shelf to read. A small trusted shelf may be read three times while the giant web shelf is read less than once.

So a model is shaped as much by its reading list and its scoring rule as by its design. The analogy breaks in one place. A student understands each page and can ask whether it is right. The model does none of that. Its only change is small adjustments to billions of shared numbers, made to lower its surprise on the text it was shown. Because the numbers are shared, practice on one page also changes how the model guesses on every other page, sometimes for the worse.

## 1. One text, many examples

**Pretraining** is the first and largest training stage. Text is cut into token sequences, and at every position the model is asked for the next token. The **loss** (how little probability the model gave to the true token) is averaged over a batch, and every parameter is nudged to lower it. Lecture 5 showed that a causal mask lets one pass over a sequence score every position. Pretraining applies that to a very large pile of text. The text is tokenized, joined and cut into fixed-length sequences. Short documents are packed together with an end-of-text token between them [GPT3]. A **batch** is a group of sequences processed together. One **step** averages the loss over the whole batch and changes every parameter once. Llama 3 405B began with batches of 4 million tokens cut into sequences of 4,096 tokens, and doubled both after the first 252 million tokens [Llama3]. A single step is therefore millions of next-token questions, not one.

![[diagram: 06-training-step | One training step. The only thing that changes is the set of parameters, shown by the arrow in the highlight color.]]

Nothing in this loop checks whether a sentence is true, useful or polite. The only question is how much probability the model gave to the token that came next. Two choices decide the outcome more than most architecture details do. The **objective** says which positions are scored and what the right answer is (sections 6 to 9). The **data** says which text is shown and how often (sections 10 and 11). The worked example at the end runs the whole loop on a model so small that you can read every parameter.

## 2. A real loop, end to end

This is the whole loop for a small but real Transformer: 391,072 parameters, byte-level tokens, a causal mask and a warm-up followed by a cosine decay. The text is the Python standard library's help topics, about 517,000 bytes, with the first 80 percent for training.

```python
import math, pydoc_data.topics as T, torch, torch.nn as nn, torch.nn.functional as F
torch.manual_seed(0); torch.set_num_threads(4)

data = torch.tensor(list("\n".join(T.topics.values()).encode("utf-8", "ignore")))   # one token per byte
cut = int(len(data) * 0.8); train_all, val = data[:cut], data[cut:]
CTX, BATCH, STEPS = 64, 32, 1000

class TinyGPT(nn.Module):
    """The class name TransformerEncoderLayer is historical. With the causal mask below this is a decoder-only model."""
    def __init__(s, d=96, layers=3, heads=4):
        super().__init__()
        s.tok, s.pos = nn.Embedding(256, d), nn.Embedding(CTX, d)
        layer = nn.TransformerEncoderLayer(d, heads, 4 * d, dropout=0.0, batch_first=True, norm_first=True)
        s.blocks = nn.TransformerEncoder(layer, layers, enable_nested_tensor=False)
        s.head = nn.Linear(d, 256)
    def forward(s, x):
        mask = nn.Transformer.generate_square_subsequent_mask(x.shape[1])          # causal mask
        return s.head(s.blocks(s.tok(x) + s.pos(torch.arange(x.shape[1])), mask=mask))

def batch(d, g=None):
    i = torch.randint(0, len(d) - CTX - 1, (BATCH,), generator=g)
    return torch.stack([d[j:j+CTX] for j in i]), torch.stack([d[j+1:j+CTX+1] for j in i])  # targets: shifted by one

@torch.no_grad()
def evaluate(m, d):
    g = torch.Generator().manual_seed(1); tot = 0
    for _ in range(20):
        x, y = batch(d, g); tot += F.cross_entropy(m(x).reshape(-1, 256), y.reshape(-1)).item()
    return tot / 20

def cosine(step, peak=3e-3):                                                         # warm up for 100 steps, then cosine to 10%
    return peak * min(1, (step + 1) / 100) * (0.1 + 0.9 * 0.5 * (1 + math.cos(math.pi * step / STEPS)))

def train(d, label, lr_at, every=100):
    torch.manual_seed(0); m = TinyGPT(); opt = torch.optim.AdamW(m.parameters(), lr=3e-3, weight_decay=0.01)
    for step in range(STEPS + 1):
        if step % every == 0: print(f"{label:11s} step {step:4d}  train {evaluate(m, d):.2f}  held-out {evaluate(m, val):.2f}")
        for g in opt.param_groups: g["lr"] = lr_at(step)
        x, y = batch(d); loss = F.cross_entropy(m(x).reshape(-1, 256), y.reshape(-1))
        opt.zero_grad(); loss.backward(); opt.step()

train(train_all, "414 KB", cosine)
train(train_all[:20_000], "20 KB", cosine)
```

The module is named `TransformerEncoderLayer` for historical reasons. The causal mask in `forward` is what makes it a decoder, as lecture 5 showed. I ran it twice, on a CPU, with Python 3.12 and PyTorch 2.15; the pair of runs took 87 seconds in one session and 95 in the other. The help topics change between Python versions, so another version trains on slightly different text. Each step reads $32 \times 64 = 2{,}048$ tokens, so 1,000 steps read 2.05 million. A uniform guess scores $\ln 256 = 5.55$ nats per byte. Values shift in the second decimal with the thread count and machine, so expect similar numbers, not identical ones.

| Run | Step 0 | Step 100 | Step 300 | Step 500 | Step 1000 |
|---|---|---|---|---|---|
| 414 KB, train / held-out | 5.96 / 5.93 | 2.58 / 2.10 | 1.91 / 1.57 | 1.58 / 1.37 | 1.32 / 1.21 |
| 20 KB, train / held-out | 5.93 / 5.93 | 2.49 / 3.06 | 1.44 / 3.44 | 0.88 / 4.00 | 0.38 / 5.26 |

One caution first. The held-out loss in the 414 KB run is lower than the training loss, 1.21 against 1.32. The held-out bytes come from the end of the corpus, where the topics happen to be easier. A held-out loss can be compared only with another loss on the same held-out text. Now three things to read from the table. The start is near the uniform loss, as it must be: random parameters know nothing. With 414 KB the two losses fall together, even though 2.05 million tokens is about five passes over the data. With 20 KB, a hundred passes, the training loss goes to 0.38 and the held-out loss, which had its best value of 3.06 near step 100, climbs to within 0.3 of the uniform guess. This is memorization, and it is the same shape T5 saw in its repeated-data runs [T5].

![[diagram: 06-repeat-curves | The same model and schedule on 414 KB and on 20 KB of text. With the small set, training loss falls and held-out loss rises.]]

## 3. One text, ten steps, on a real model

The tiny run shows memorization over many steps. Here a single text drives a real model, GPT-2 small [GPT2Card], through ten updates. This is fine-tuning, not pretraining, and it is my own run, done once on a CPU. With the model in eval mode there is no randomness, so the code prints the same table every time. The learning rate, $5 \times 10^{-5}$, is ordinary for fine-tuning; what is extreme is ten steps on one sentence. It is a demonstration, not a way to fine-tune.

```python
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM
tok = AutoTokenizer.from_pretrained("gpt2"); model = AutoModelForCausalLM.from_pretrained("gpt2").eval()  # eval(): no dropout
texts = {"train": "The cat sat on the mat.", "near": "The dog sat on the log.",
         "far": "Paris is the capital of France.", "code": "def add(a, b): return a + b"}
def loss(text):
    ids = torch.tensor([[tok.eos_token_id] + tok.encode(text)])   # start marker, then the text
    return model(ids, labels=ids).loss                              # mean next-token loss in nats
opt = torch.optim.AdamW(model.parameters(), lr=5e-5, weight_decay=0.0)
for step in range(11):
    with torch.no_grad(): print(step, *[f"{k} {loss(v).item():.2f}" for k, v in texts.items()])
    opt.zero_grad(); loss(texts["train"]).backward(); opt.step()
```

| Step | Trained on: the cat sat | Near: the dog sat | Far: Paris | Code |
|---|---|---|---|---|
| 0 | 4.34 | 4.80 | 3.03 | 2.47 |
| 1 | 2.91 | 3.75 | 2.92 | 2.43 |
| 3 | 1.22 | 2.92 | 2.85 | 2.44 |
| 5 | 0.48 | 2.75 | 2.88 | 2.51 |
| 7 | 0.04 | 3.24 | 2.99 | 2.65 |
| 10 | 0.01 | 3.97 | 3.26 | 2.92 |

The first steps help the neighbor: a step on `The cat sat on the mat.` lowers the loss on `The dog sat on the log.` from 4.80 to 2.75 by step 5, because the shared parameters learned something about this kind of sentence. After that the model starts to memorize the one text, and every other text gets worse. By step 10 the unrelated sentence is worse than it was at the start, 3.26 against 3.03. A pretraining batch averages the gradient over millions of tokens from many sources, so that no single text can pull the parameters like this. Do not read the table as a pretraining dynamic: it shows what one text does to shared parameters when nothing else is in the batch.

## 4. Schedules, batches and what a step costs

A parameter update has two knobs besides the data: the learning rate and the batch size. Both change during a run. Llama 3 405B used AdamW with a peak learning rate of $8 \times 10^{-5}$, a linear **warm-up** (a rise from zero over the first steps) over 8,000 steps and a cosine decay to $8 \times 10^{-7}$ over 1,200,000 steps [Llama3]. The code prints that schedule next to a variant that section 5 explains.

```python
import math
PEAK, FLOOR, WARM, TOTAL = 8e-5, 8e-7, 8_000, 1_200_000          # Llama 3 405B, as reported in the Llama 3 paper

def llama_cosine(step):                                           # linear warm-up, then cosine decay
    if step < WARM: return PEAK * step / WARM
    t = (step - WARM) / (TOTAL - WARM)
    return FLOOR + (PEAK - FLOOR) * 0.5 * (1 + math.cos(math.pi * t))

def llama_wsd(step, decay_frac=0.1):                              # my illustration: warm-up, hold the peak, decay over the last 10%
    start = int(TOTAL * (1 - decay_frac))
    if step < WARM: return PEAK * step / WARM
    if step < start: return PEAK
    return PEAK + (FLOOR - PEAK) * (step - start) / (TOTAL - start)

for s in (0, 4_000, 8_000, 100_000, 600_000, 1_080_000, 1_200_000):
    print(f"step {s:>9,}  cosine {llama_cosine(s):.2e}  wsd {llama_wsd(s):.2e}")

T, M = 1e12, 1e6                       # batch sizes as reported: 4M tokens, 8M after 252M tokens, 16M after 2.87T
phases = [(252*M, 4*M), (2.87*T - 252*M, 8*M), (15.6*T - 2.87*T, 16*M)]
steps = [tok / batch for tok, batch in phases]
print("steps per phase", [round(s) for s in steps], "total", round(sum(steps)))
```

The cosine learning rate is 0 at step 0, $4.00 \times 10^{-5}$ at 4,000, $8.00 \times 10^{-5}$ at 8,000, $7.88 \times 10^{-5}$ at 100,000, $4.08 \times 10^{-5}$ at 600,000 and $8.00 \times 10^{-7}$ at 1,200,000. The batch phases give 63, 358,718 and 795,625 steps, 1,154,406 in all. That is 4 percent short of the 1,200,000 steps of the schedule. I could not close the gap from the paper. The 1.2 million is the length of the cosine schedule, which need not equal the number of steps taken, and the paper does not give the batch size of the long-context stage, about 800B tokens. Rounding the batch sizes does not help: if "4M", "8M" and "16M" mean $2^{22}$, $2^{23}$ and $2^{24}$ tokens, the total falls to 1,100,928. The paper says the batch starts smaller for stability and grows for efficiency [Llama3].

Two other recipes show how much of this is convention. GPT-3 used Adam with $\beta_2 = 0.95$, clipped the global gradient norm at 1.0, applied weight decay 0.1, decayed the learning rate by cosine to 10 percent over 260 billion tokens, and ramped the batch up from 32,000 tokens over the first 4 to 12 billion tokens [GPT3]. Chinchilla found that the cosine length should match the number of training tokens: with a schedule longer than the run, the loss at a stopping point is higher than for a run scheduled to end there [Chinchilla]. That matters in lecture 7, because a scaling study that ignores it will misjudge how good short runs can be. What AdamW does with these numbers, and why clipping and decoupled weight decay exist, is taught in `training-and-fine-tuning/02`.

![[diagram: 06-schedules | Learning rate against step for the Llama 3 405B schedule and for a warmup-stable-decay variant. A decay can branch off any stable checkpoint.]]

## 5. Why warm-up, and what warmup-stable-decay changes

Warm-up is nearly universal and its cause is contested. Three explanations, each from a paper I opened, point at different things. Liu et al. find that the variance of the adaptive learning rate is problematically large in the early stage, because the optimizer has seen few gradients, and presume that warm-up works as variance reduction [RAdam]. Ma and Yarats refute that analysis and offer another: warm-up matters because of the magnitude of the update term, and a linear warm-up over $2/(1-\beta_2)$ iterations is a sensible default, which is 40 steps for $\beta_2 = 0.95$ and 2,000 for $\beta_2 = 0.999$ [UntunedWarmup]. Xiong et al. show with mean-field theory that in the original post-LN Transformer the expected gradients near the output layer are large at initialization, so a large learning rate there is unstable and warm-up avoids it, whereas a pre-LN Transformer has well-behaved gradients and can train without warm-up [PreLN]. The training course shows the cold-start step by hand (`training-and-fine-tuning/02`, sections 3 and 7).

I can add a small experiment, with the caveat that it is mine, on a tiny model, and says nothing about large runs. The `TinyGPT` of section 2, 200 steps, a peak learning rate of $3 \times 10^{-3}$ or $3 \times 10^{-2}$, with a 100-step linear warm-up or none, three seeds each:

```python
def short_run(peak, warm, steps=200, seed=0):
    torch.manual_seed(seed); m = TinyGPT(); opt = torch.optim.AdamW(m.parameters(), lr=peak, weight_decay=0.01); out = {}
    for step in range(steps + 1):
        if step in (10, 50, steps): out[step] = evaluate(m, val)
        for g in opt.param_groups: g["lr"] = peak * min(1, (step + 1) / warm)       # linear warm-up; warm = 1 means none
        x, y = batch(train_all); loss = F.cross_entropy(m(x).reshape(-1, 256), y.reshape(-1))
        opt.zero_grad(); loss.backward(); opt.step()
    return out

for peak in (3e-3, 3e-2):
    for warm in (1, 100):
        runs = [short_run(peak, warm, seed=s) for s in range(3)]
        print(f"peak {peak:.0e}, warm-up {warm:3d} steps: held-out loss at step 10 / 50 / 200 =",
              " / ".join(f"{sum(r[k] for r in runs) / 3:.2f}" for k in (10, 50, 200)), "(mean of 3 seeds)")
```

| Peak learning rate | Warm-up | Held-out loss at step 10 / 50 / 200 |
|---|---|---|
| $3 \times 10^{-3}$ | none | 2.62 / 2.17 / 1.67 |
| $3 \times 10^{-3}$ | 100 steps | 4.69 / 2.40 / 1.81 |
| $3 \times 10^{-2}$ | none | 61.86 / 9.28 / 2.33 |
| $3 \times 10^{-2}$ | 100 steps | 2.88 / 2.16 / 1.63 |

At the moderate rate, warm-up only costs time: no warm-up is ahead at every checkpoint. At ten times that rate, no warm-up sends the held-out loss to about 62 within 10 steps, over ten times the uniform guess of 5.55, and the run is still behind at step 200, while the warm-up run is the best of the four. Warm-up buys safety at high learning rates. It does not show which of the three mechanisms is at work.

**Warmup-stable-decay (WSD)** splits training in a different way. After warm-up, hold the peak rate for most of the run, then decay over the last part. MiniCPM's authors argue for it: a cosine schedule must know the total number of steps in advance and gives the best result only when its length equals the run, while with WSD the stable phase can be extended and a decay can be started from any stable checkpoint. On 0.036B-parameter models they report that the loss drops quickly once the decay starts, that a decay of 10 percent of the tokens was enough and 2.5 percent fell short [MiniCPM]. My version on the tiny model, with the same warm-up, a peak of $3 \times 10^{-3}$ held until step 800, then a linear decay to 10 percent:

```python
def wsd(step, peak=3e-3, warm=100, stable_until=800):                                # warm up, hold, then decay linearly to 10%
    if step < warm: return peak * (step + 1) / warm
    if step < stable_until: return peak
    return peak * (1 - 0.9 * (step - stable_until) / (STEPS - stable_until))

train(train_all, "414 KB WSD", wsd)
```

The held-out loss was 1.31 at step 600 and 1.24 at step 800, where the cosine run of section 2 also had 1.24, and then 1.18 at step 900 and 1.14 at step 1000, against 1.21 for cosine. The loss falls sharply once the rate decays, which is what MiniCPM reports for its models. This is one seed on a tiny model, and it does not show that WSD beats cosine in general. What it shows is the shape: most of the final improvement arrives in the decay phase, so a checkpoint from the stable phase is a poor guide to the final model.

## 6. Objectives: which positions are scored

The objective turns text into pairs of input and target, and decides which positions produce a loss term. Lecture 5 introduced the masks; here the question is what each objective scores.

| Objective | Input | Target | Loss terms from 512 tokens |
|---|---|---|---|
| Next token | tokens 1 to $i$ | token $i+1$ | 511 |
| Masked language model (BERT) | text with 15 percent of positions masked | the original token at those positions | 77 |
| Replaced-token detection (ELECTRA) | text with some tokens swapped for plausible ones | original or replaced, at every position | 512 |
| Span corruption (T5) | text with spans replaced by markers | the removed spans, each after its marker | 104 |
| Fill-in-the-middle | document cut in three and reordered | each next token of the reordered document | 515 |

![[diagram: 06-objectives | Which of 40 positions give a loss term under four objectives. Filled cells are scored.]]

Next-token prediction is the objective of GPT-3, and Llama 3 describes itself as a model trained to predict the next token [Llama3]. Its strength is that every position gives a loss and generation uses the same machinery. The masked language model of lecture 5 scores only the chosen 15 percent of positions [BERT]. ELECTRA's authors make this the central complaint: masked language modeling methods incur a substantial compute cost because the network only learns from 15 percent of the tokens per example. Their alternative, **replaced-token detection**, swaps some tokens for plausible ones sampled from a small generator model and trains the main model to say, at every position, whether the token was replaced. They report that this is more efficient because the task is defined over all input tokens rather than the small masked subset, and that it beat BERT given the same model size, data and compute [ELECTRA]. This is the classic follow-up to the masked-model recipe: the objective decides how much signal each token of text yields. It is one group's result on encoder models of 2020 and does not transfer by default to decoders, which already score every position.

T5 compared objectives in controlled runs with an encoder-decoder model that was fine-tuned afterward on each task. With the baseline encoder-decoder, a denoising objective scored 83.28 on GLUE and a language-model objective 79.56. The denoising variants scored alike, and the authors suggest choosing among them by computational cost [T5]. That is one lab's measurement on one setup. The Limits section says how far it reaches.

## 7. Span corruption in code

Span corruption hides 15 percent of the tokens in random spans of average length 3, replaces each span with a unique **sentinel** token, and trains the model to output each sentinel followed by the tokens it hides [T5]. It is the objective of the final T5 models. The function picks random span lengths that add up to the corrupted share, and interleaves kept text, sentinels and removed text.

```python
import random

def span_corrupt(tokens, rate=0.15, mean_span=3, seed=0):
    rng = random.Random(seed)
    n = len(tokens); noise = round(n * rate); spans = round(noise / mean_span)
    def split(total, parts):              # random positive parts that add to total
        cuts = sorted(rng.sample(range(1, total), parts - 1))
        return [b - a for a, b in zip([0] + cuts, cuts + [total])]
    keep, drop = split(n - noise, spans), split(noise, spans)
    inp, tgt, i = [], [], 0
    for k, (a, d) in enumerate(zip(keep, drop)):
        inp += tokens[i:i+a] + [f"<X{k}>"]; i += a
        tgt += [f"<X{k}>"] + tokens[i:i+d]; i += d
    tgt.append(f"<X{spans}>")                      # one more sentinel marks the end of the target
    return inp, tgt

sent = "Thank you for inviting me to your party last week .".split()
i, t = span_corrupt(sent, rate=0.3, mean_span=2, seed=3)
print("input :", " ".join(i)); print("target:", " ".join(t))

long = list(range(512))
i, t = span_corrupt(long, seed=1)
print("512 tokens -> input", len(i), "target", len(t), "| next-token loss terms:", len(long) - 1)
```

The output: `input : Thank you <X0> inviting me to your party last <X1>`, `target: <X0> for <X1> week . <X2>`, and `512 tokens -> input 461 target 104 | next-token loss terms: 511`. The rate here is 30 percent so that a ten-word sentence has visible holes. The 512-token line uses the settings of the final T5 models, 15 percent and average span 3: 77 tokens in 26 spans, plus 26 sentinels in the target, and one more sentinel at the end, which makes 104. The saving is in the target. An encoder-decoder model reads the 461-token input once and generates only 104 target tokens, where reconstructing the whole text would mean 512. T5 reports exactly this effect: span corruption produces shorter sequences, so it trains faster than corrupting tokens one by one [T5].

## 8. Fill-in-the-middle

A left-to-right model completes the end of a text. An editor needs more: the cursor is in the middle of a file, and the model should write what fits between the code above and the code below. **Fill-in-the-middle (FIM)** teaches a decoder-only model to do that with a change to the data and no change to the architecture. Bavarian et al. cut a document into three pieces at random, prefix, middle and suffix, and move the middle to the end:

$$\text{document} \to (\text{prefix}, \text{middle}, \text{suffix}) \to (\text{prefix}, \text{suffix}, \text{middle})$$

The pieces are joined with sentinel tokens, in the form `<PRE> prefix <SUF> suffix <MID> middle`, then an end-of-text token. The model is an ordinary causal model, trained on this sequence with the next-token loss. At the end of the sequence it has read both sides, so predicting the middle is just continuing the text. At inference, the editor supplies the prefix and the suffix and the model writes the middle until it emits the end token, which is how it signals that the middle connects to the suffix [FIM].

```python
import random, re

def fim_transform(doc, rng, rate=0.5):
    """Fill-in-the-middle, PSM order: with probability `rate`, cut the document at two random characters
    into prefix, middle, suffix and move the middle to the end behind sentinels."""
    if rng.random() >= rate:
        return doc + "<EOT>"                                         # an ordinary left-to-right document
    a, b = sorted(rng.sample(range(len(doc) + 1), 2))                # character-level cut points
    prefix, middle, suffix = doc[:a], doc[a:b], doc[b:]
    return "<PRE>" + prefix + "<SUF>" + suffix + "<MID>" + middle + "<EOT>"

code = "def add(a, b):\n    return a + b\n"
rng = random.Random(3)
for _ in range(4):
    print(repr(fim_transform(code, rng)))

# At inference an editor supplies the prefix and suffix, and the model writes the middle until it emits <EOT>
prefix, suffix = "def add(a, b):\n    return ", "\n"
print("prompt:", repr("<PRE>" + prefix + "<SUF>" + suffix + "<MID>"))

# Loss terms: with one token per character, a 512-character document becomes 512 characters plus 4 sentinels
doc = fim_transform("x" * 512, random.Random(0), rate=1.0)
parts = re.split(r"(<PRE>|<SUF>|<MID>|<EOT>)", doc)
tokens = sum(1 if p.startswith("<") and p.endswith(">") else len(p) for p in parts)
print("512 characters ->", tokens, "tokens in the FIM sequence;", tokens - 1, "next-token loss terms against", 511, "for the plain text")
```

The output shows two of four documents transformed, for example `'<PRE>def add(<SUF>rn a + b\n<MID>a, b):\n    retu<EOT>'` and `'<PRE><SUF>add(a, b):\n    return a + b\n<MID>def <EOT>'`, while the other two stay in order. The last line prints 516 tokens, 512 characters plus four sentinels, so 515 next-token loss terms against 511 for the plain text without an end token. A document left in order also ends with `<EOT>` in this code, 513 tokens and 512 terms, so the transformation itself adds three terms, one per new sentinel. The details below are the paper's, each from its own experiments, which are on language and code models from 50 million to 6.9 billion parameters.

**Two kinds of documents.** With probability $p$, the FIM rate, a document is transformed, and otherwise it is left alone. The paper's main models use $p = 0.5$. A FIM rate up to 90 percent showed no noticeable effect on left-to-right test loss at 50 billion tokens, while 100 percent degraded it. A higher rate gave a consistent improvement in the infilling pass rate. The authors chose 50 percent for the main series before they saw this ablation, and trained a second 6.9B code model at 90 percent to get the strongest infilling model at that scale [FIM].

**It is nearly free in pretraining.** Models trained with 50 percent FIM matched models trained with none on left-to-right loss and on HumanEval, across the scales tested. The authors call this the FIM-for-free property, and recommend that future autoregressive models be trained with FIM by default. Learning FIM in fine-tuning instead requires a significant amount of extra compute to reach similar levels [FIM].

**Keep the loss on all three parts.** The paper keeps the loss on the prefix, the suffix and the middle, so FIM training does not cut the left-to-right signal, and says that preliminary experiments suggested this was crucial for the free property. Training on the end-of-text token matters in any case, because it signals a successful join to the suffix [FIM].

**Cut by characters, not tokens.** The split happens before tokenization, when the document is still a string of characters. The paper's ablation on medium models compares three ways to choose the middle. Pass rates on random-span infilling were 0.015 for cuts at line boundaries, 0.102 for token-level cuts and 0.321 for character-level cuts, while on single-line infilling the three were close (0.586, 0.548 and 0.557) [FIM]. The authors' explanation is that token-level models never see a token broken across the boundary of the middle, whereas a random character cut creates such subtokens naturally, so there is no mismatch with an editor whose cursor sits inside a word.

**Two orders.** The format above is prefix, suffix, middle (PSM). The paper also trains a suffix-first order (SPM), whose main motivation is caching: appending tokens to the prefix does not invalidate the keys and values computed for the suffix (lecture 5). The main models train on both so that either order works at inference [FIM].

## 9. Which tokens count in the loss

The mask decides what a position can read. A separate choice, the **loss mask**, decides which positions produce a loss term, and the denominator of the mean depends on it. Three cases come up in practice.

**Prompt tokens against answer tokens.** In supervised fine-tuning, Llama 2 concatenates prompts and answers, separates them with a special token, uses the autoregressive objective, and zeroes the loss on the tokens from the user prompt, so that it backpropagates only on answer tokens [Llama2]. In the library, this is done by setting the labels of those positions to $-100$, which the loss ignores.

**Padding.** Batches are padded to one length, and padding positions must be excluded, or the model is trained to predict padding.

**Separators and sentinels.** Packed documents have end-of-text tokens between them, and FIM documents have sentinels. The FIM paper trains on the end-of-text token always, and reports that masking the sentinels does not change the free property [FIM].

```python
import torch
from transformers import GPT2LMHeadModel, GPT2TokenizerFast
torch.set_grad_enabled(False)
tok = GPT2TokenizerFast.from_pretrained("gpt2"); model = GPT2LMHeadModel.from_pretrained("gpt2").eval()
E = tok.eos_token_id

# 1. Prompt tokens against answer tokens (as in supervised fine-tuning)
prompt = [E] + tok("Q: What is the capital of France?\nA:").input_ids
answer = tok(" Paris").input_ids
ids = torch.tensor([prompt + answer])
labels = ids.clone(); labels[0, :len(prompt)] = -100                 # -100 = ignored by the loss
print("all", ids.shape[1] - 1, "targets:", round(model(ids, labels=ids).loss.item(), 3),
      "| answer only,", int((labels[0, 1:] != -100).sum()), "target:", round(model(ids, labels=labels).loss.item(), 3))

# 2. Padding: two sequences of different length, right-padded to the same length
a = [E] + tok("The cat sat on the mat.").input_ids; b = [E] + tok("The cat sat.").input_ids
solo = lambda s: model(torch.tensor([s]), labels=torch.tensor([s])).loss.item()
x = torch.tensor([a, b + [E] * (len(a) - len(b))]); att = torch.tensor([[1] * len(a), [1] * len(b) + [0] * (len(a) - len(b))])
masked = x.clone(); masked[att == 0] = -100                          # padding must not count
n_a, n_b = len(a) - 1, len(b) - 1
print(f"alone: {solo(a):.3f} (7 targets) and {solo(b):.3f} (3 targets); token-weighted mean {(solo(a) * n_a + solo(b) * n_b) / (n_a + n_b):.3f}")
print(f"batch, padding ignored: {model(x, attention_mask=att, labels=masked).loss.item():.3f} | padding counted as targets: {model(x, attention_mask=att, labels=x).loss.item():.3f}")
```

The first print: `all 13 targets: 2.895 | answer only, 1 target: 3.713`. The prompt is 12 tokens after the start token, most of them cheap to predict given a question format, so the average over all 13 targets looks better than the loss on the one token that matters, 3.713 nats for ` Paris`. A model fine-tuned on all 13 would spend most of its gradient on the prompt format. The second print shows that the two short sequences, alone, have losses 4.337 and 6.492 on 7 and 3 targets, whose token-weighted mean is 5.121. The padded batch with padding ignored gives exactly 5.121, and with padding counted as targets 5.692. Padding is not neutral: it adds easy or hard terms depending on what the model expects after an end-of-text token, and it changes the number your loss curve shows. Know the denominator: a mean over all non-ignored tokens in the batch, which weights long sequences more, is not the same as a mean of per-sequence means. Supervised fine-tuning is the subject of `training-and-fine-tuning/04`.

## 10. From crawl to corpus

Data curation is taught in depth in `training-and-fine-tuning/01`: extraction, filters, deduplication, decontamination and mixing, with code for each. This section keeps what this course needs: why the text matters, and one worked sequence.

Raw web text is not training text. The T5 authors report that most of the text in a month of Common Crawl is not natural language but gibberish or boilerplate such as menus, error messages and duplicated text [T5]. They fixed that with plain rules: keep only lines that end in terminal punctuation, drop pages with fewer than three sentences, drop pages with a word from a bad-words list, drop lines mentioning Javascript, drop pages that contain a curly bracket, and keep one copy of any three-sentence span that repeats [T5]. These rules from 2019 are the historical baseline, and I use them because they fit in a few lines of code. Modern pipelines add model-based quality classifiers (below) and global near-duplicate removal. A version of C4 with the heuristic filtering removed scored below filtered C4 on every task [T5].

I applied rules in that style to ten invented pages. Whitespace words, not tokens, are counted.

```python
import re

pages = [
 "Home | About | Contact\nThe river rose slowly after three days of rain. By morning the bridge was under water.\nWe use cookies to improve your experience.\nLocal farmers moved their cattle to higher ground. Nobody was hurt.",
 "Click here to login\nBuy now\nSale!\nMenu",
 "function init() { return 42; }\nThe function above returns a number. It is called once at startup. Nothing else uses it.",
 "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt. Ut enim ad minim veniam.",
 "Enable Javascript to view this page.\nThe committee met on Tuesday. It approved the budget for the new library. The vote was unanimous.",
 "A recipe for bread needs flour, water, salt and yeast. Mix them and let the dough rest for an hour. Bake until the crust is brown.",
 "The river rose slowly after three days of rain. By morning the bridge was under water. Local farmers moved their cattle to higher ground. Nobody was hurt.",
 "Short page. Too few lines.",
 "Photosynthesis turns light, water and carbon dioxide into sugar and oxygen. Plants do this in their leaves. The sugar feeds the plant [1].\nSee our privacy policy for details.\nThe oxygen is released into the air [citation needed].",
 "El gato duerme en el sofá. La casa está en silencio. Es de noche y llueve afuera.",
]
words = lambda ps: sum(len(p.split()) for p in ps)
POLICY = ("terms of use", "privacy policy", "cookie policy", "uses cookies", "use of cookies", "use cookies")

def lines(f):  # apply a line filter to a page
    return lambda p: "\n".join(l for l in p.split("\n") if f(l))
def sentences(p): return len(re.findall(r"[.!?]", p))
STOP = set("the a an of and to in is it for was by that on with as are this be at or".split())
def english(p):  # a crude stand-in for a language detector
    w = re.findall(r"[a-z]+", p.lower()); return len(w) > 0 and sum(x in STOP for x in w) / len(w) >= 0.15

rules = [
 ("drop pages containing {",        lambda p: None if "{" in p else p),
 ("drop lorem ipsum pages",         lambda p: None if "lorem ipsum" in p.lower() else p),
 ("drop lines with Javascript",     lines(lambda l: "javascript" not in l.lower())),
 ("drop policy lines",              lines(lambda l: not any(s in l.lower() for s in POLICY))),
 ("keep lines: end mark, 5+ words", lines(lambda l: l.rstrip().endswith((".", "!", "?", '"')) and len(l.split()) >= 5)),
 ("strip [1], [citation needed]",   lambda p: re.sub(r"\[\d+\]|\[citation needed\]", "", p)),
 ("drop pages under 3 sentences",   lambda p: p if sentences(p) >= 3 else None),
 ("keep English (stop-word share)", lambda p: p if english(p) else None),
]
print(f"{'start':34s} pages {len(pages):2d} words {words(pages):4d}")
cur = pages
for name, f in rules:
    cur = [r for r in (f(p) for p in cur) if r and r.strip()]
    print(f"{name:34s} pages {len(cur):2d} words {words(cur):4d}")

# T5 dedup: keep one copy of any three-sentence span that occurs more than once
seen, out = set(), []
for p in cur:
    s = [x.strip() for x in re.findall(r"[^.!?]+[.!?]", p.replace("\n", " "))]
    keep = []
    for i in range(len(s)):
        span = " ".join(s[i:i+3])
        if len(s[i:i+3]) == 3 and span in seen: continue
        seen.add(span); keep.append(s[i])
    if keep: out.append(" ".join(keep))
print(f"{'dedup 3-sentence spans':34s} pages {len(out):2d} words {words(out):4d}")
```

The output is the diagram below: pages 10, 9, 8, 8, 8, 7, 7, 6, 5, 5 and words 223, 201, 183, 177, 164, 151, 150, 145, 128, 112.

![[diagram: 06-cleaning-funnel | Ten invented pages after each of nine cleaning rules, modeled on the T5 rules. The numbers on the right are the words each rule removed.]]

Order matters here. The curly-bracket rule drops whole pages, so it has to run before the line rules. Run it after them and the code line is already gone, so its page survives: the count ends at 6 pages and 128 words instead of 5 and 112. Every rule also has false positives. The curly-bracket rule removes code and any prose that quotes a set. The punctuation rule removes headings, lists and poems. Llama 3 reports that its line-level dedup also removed frequent high-quality text, yet gave strong gains in its tests, and that removing markdown markers helped a web-trained model [Llama3]. A cleaning rule is a bet that what it removes is worth less than what it keeps.

Two stages go beyond rules. **Quality classifiers** score each page against a reference. GPT-3's classifier was trained with WebText, Wikipedia and a books corpus as positive examples and raw Common Crawl as negative ones, and used to resample Common Crawl so that high scorers were kept with higher probability [GPT3]. Llama 3 used a fast classifier trained to recognize text that Wikipedia would cite, and a heavier classifier trained on Llama 2's judgments of cleaned documents against stated quality requirements [Llama3]. Each defines quality by its reference, which the Limits section returns to. **Deduplication** has an exact form and a near-duplicate form. A near-duplicate page, such as a page with one word inserted, shares most of its text but not its hash. The usual tool compares sets of word triples (shingles) with the Jaccard overlap $J = |A \cap B| / |A \cup B|$, and a **MinHash** signature estimates it: for each of many random hash functions, keep the smallest hash value over a document's shingles, and the chance that two documents agree on one hash function is exactly their Jaccard overlap. Making that work on billions of documents needs a bucketing step (bands and rows), which `training-and-fine-tuning/01` develops with code. The reason to bother is memorization: models trained on deduplicated C4 emitted memorized text ten times less often [Lee]. In that study a single 61-word sentence appeared over 60,000 times in C4.

## 11. The mix, repetition and contamination

Cleaning yields several piles: web pages, books, code, math, an encyclopedia. The **data mixture** says what share of training tokens comes from each pile, and it is not proportional to size. GPT-3's filtered Common Crawl held 410 billion tokens, 82 percent of the available tokens, but supplied 60 percent of the mix, so training saw it less than once. Wikipedia was 0.6 percent of the tokens and 3 percent of the mix, so it was seen 3.4 times. The authors say this accepts "a small amount of overfitting in exchange for higher quality training data" [GPT3].

![[diagram: 06-mix-vs-size | GPT-3's five datasets: the share of tokens available, the share of the training mix, and the epochs that follow.]]

Llama 3 reports its mix by category: roughly 50 percent general knowledge, 25 percent mathematical and reasoning tokens, 17 percent code and 8 percent multilingual. Meta chose it by training small models on candidate mixes and predicting the large model's behavior from them, then adjusted it during training [Llama3]. These are the lab's own choices, judged on the lab's own benchmarks.

An **epoch** is one pass over a dataset, and a mix that samples a small source more often than its size reads it more than once. Repeating data is a budget, not a sin. T5 cut C4 down so that the same tokens repeated 64, 256, 1,024 or 4,096 times inside the same 34-billion-token run, and GLUE fell from 83.28 to 82.87, 82.62, 79.55 and 76.34, with the training loss lower the smaller the set was, which the authors read as possible memorization [T5]. A larger later study ran about 400 experiments, up to 9 billion parameters and 900 billion tokens, and found that up to 4 epochs of repeated data changed the loss negligibly compared with fresh data, and that beyond that the value of extra compute decays toward zero [Muennighoff]. The two do not contradict each other, but they are not one law either; the Limits section says what each covers. How mixes and epoch caps are set is in `training-and-fine-tuning/01`, section 8. The training data can also contain the benchmark you will later use to judge the model. That is contamination, and lecture 8 is its home: how it is found and what a clean-subset check does and does not prove.

## 12. What a falling loss shows

Everything above is judged by one number, loss on text. It falls when the model predicts text like its training text. It says nothing about whether that text was correct, and a low loss on held-out text from the same source is not a test of your task. The size of the number also depends on the tokenizer: "15.6 trillion tokens" is a count in one tokenizer, and Llama 3's compresses a sample of English text to 3.94 characters per token against 3.17 for Llama 2's [Llama3], so token counts and per-token losses are not comparable across families without a conversion (lectures 1 and 2). Lecture 7 asks how loss falls with size and compute. Lecture 8 asks what scores on tasks can and cannot show.

## Worked example

The smallest next-token model is a table. Take the text `the cat sat on the mat . the dog sat on the log .` with whole words as tokens. It has 14 tokens, 8 distinct ones and 13 pairs of current token and next token. The model is an 8 by 8 table of scores: row is the current token, column is the next one. That is 64 parameters, all zero to start, so every next token has probability 1/8 and the loss on every pair is $\ln 8 = 2.079$ nats.

```python
import numpy as np
text = "the cat sat on the mat . the dog sat on the log .".split()
vocab = sorted(set(text)); ix = {w: i for i, w in enumerate(vocab)}
pairs = [(ix[a], ix[b]) for a, b in zip(text, text[1:])]            # (current token, next token)
print(len(text), "tokens,", len(vocab), "distinct,", len(pairs), "pairs; uniform loss", round(float(np.log(len(vocab))), 3))

def softmax(z): e = np.exp(z - z.max(-1, keepdims=True)); return e / e.sum(-1, keepdims=True)
def loss(W, prs): return -np.mean([np.log(softmax(W[a])[b]) for a, b in prs])

# One example, one step: the pair (cat -> sat), step size 1
W = np.zeros((8, 8)); a, b = ix["cat"], ix["sat"]
g = softmax(W[a]); g[b] -= 1                                        # gradient of the loss w.r.t. the scores: p - y
print("gradient row:", g.round(3), "| p(sat) before", softmax(W[a])[b].round(3))
W[a] -= 1.0 * g
print("p(sat) after", softmax(W[a])[b].round(3), "| loss on that pair", round(float(-np.log(softmax(W[a])[b])), 3))

# All 13 pairs, mean loss, step size 4
W = np.zeros((8, 8))
for step in range(1001):
    if step in (0, 1, 10, 100, 1000): print(f"step {step:4d} loss {loss(W, pairs):.3f}")
    G = np.zeros_like(W)
    for a, b in pairs:
        p = softmax(W[a]); p[b] -= 1; G[a] += p / len(pairs)         # mean over the 13 pairs
    W -= 4.0 * G
P = softmax(W)
print("p(sat | cat) =", round(float(P[ix["cat"], ix["sat"]]), 3), "| after 'the':", {w: round(float(P[ix["the"], ix[w]]), 2) for w in ("cat", "mat", "dog", "log")})
print("floor", round(4 / 13 * np.log(4), 3))
unseen = "the cat sat on the log .".split()
print("unseen sentence loss", round(float(loss(W, [(ix[a], ix[b]) for a, b in zip(unseen, unseen[1:])])), 3))
```

**One example, one step.** Take the pair `cat` then `sat`. The probability of `sat` is 0.125. The gradient of the loss with respect to the scores in the `cat` row is the predicted probabilities minus a one for the true token: $+0.125$ for seven columns and $-0.875$ for `sat`. A step of size 1 against that gradient raises the `sat` score to 0.875 and lowers the others to $-0.125$. The probability of `sat` becomes 0.280, and the loss on that pair falls from 2.079 to 1.274.

**All 13 pairs.** Averaging over every pair, with step size 4, the loss reads 2.079 at step 0, 1.776 at step 1, 0.740 at step 10, 0.449 at step 100, 0.429 at step 1,000. It stops near 0.427 and never reaches zero.

**Why 0.427.** The token `the` is followed by `cat`, `mat`, `dog` and `log` once each, so the best any table can do after `the` is probability 0.25 each, costing $\ln 4 = 1.386$ nats. That happens on 4 of the 13 pairs, so the floor is $\tfrac{4}{13} \times 1.386 = 0.427$. This is the entropy floor from lecture 2, found by running the loop.

**What was learned.** After 1,000 steps the table gives `sat` after `cat` at 0.997 and 0.25 to each of four words after `the`. The text is gone. Only the 64 numbers remain. On the unseen sentence `the cat sat on the log .` the loss is 0.464, near the floor because every pair in it appeared in training. A real model replaces the table with a Transformer and keeps the same loop: predict, measure loss, take the gradient, change every parameter. One difference matters. In the table each row is separate, so this step changed nothing about `dog`. In a Transformer the parameters are shared, so a step on one text changes predictions on others, which section 3 measured on GPT-2.

## Limits and open questions

**Which objective is best at scale is open.** T5's result, that denoising beat language modeling, came from a baseline encoder-decoder pretrained on 34 billion tokens and then fine-tuned on each task, and its authors say the denoising variants performed alike and further exploring similar objectives may not lead to significant gains [T5]. BERT's ablation (lecture 5) compared left-to-right and masked models fine-tuned on short tasks at 110 million parameters, and ELECTRA's gain is for encoders. The models these lectures cite, GPT-3 and Llama 3, were trained with next-token prediction, and Llama 3 says so in the caption of its first figure [Llama3]. That fact alone does not show that next-token is best. I opened no source that tests whether the ordering holds for large decoder-only models evaluated by prompting.

**FIM's evidence is the authors' own, and is about code and language models up to 6.9 billion parameters.** The free property is shown on perplexity and sampling benchmarks, including HumanEval, with models trained for 100 billion tokens [FIM]. The paper also finds that changes in FIM settings often show negligible differences in test loss but large differences in sampling benchmarks, a reminder that the loss is a poor guide to what an infilling model can do.

**Why warm-up works is contested, and my small experiments do not settle it.** Three published explanations disagree, and my four configurations on a tiny model show only that warm-up buys safety at a high rate. The WSD claim is MiniCPM's, on models of 0.036B parameters, and my run is one seed.

**Quality is defined by a reference.** Every quality filter needs an example of quality. A reference-based filter keeps what resembles the reference and drops the rest. The sources I opened report benchmark results from filtered data, not what was lost: no source I opened measures which useful kinds of text each filter removed. The cleaning rules in section 10 are the 2019 baseline, not the state of practice.

**Repetition is not one law.** T5's truncated runs showed little harm at 64 repeats and clear harm at 1,024 and 4,096 on a baseline-size model [T5]. The data-constrained study covers up to 9 billion parameters and 900 billion tokens [Muennighoff]. The big labs repeat some sources more: Chinchilla's Wikipedia was seen 3.40 times in 1.4 trillion tokens and its web text 1.24 times [Chinchilla]. The cost of repetition depends on model size, data and schedule, and each paper says only what it measured.

**Mixture effects shrink with scale, and are measured by the lab.** Llama 3 reports that annealing a pretrained 8B model on high-quality code and math raised its GSM8k validation score by 24.0 percent and its MATH score by 6.4 percent, while the gain for the 405B model was negligible. That experiment used the GSM8k and MATH training sets in the annealing data. The authors read the small gain at 405B as the flagship having strong in-context learning and reasoning. That is their interpretation of one pair of results. For the final recipe they state that they include no training sets of commonly used benchmarks in the annealing data [Llama3].

**What is not published.** The data of most models is not released. GPT-2's data was not released as a dataset one can browse, only a list of its top domains [GPT2Card]. The Llama 3 paper describes its sources by kind and its mix by percentages; the sections I read do not list the sites.

**Established and open.** Established by the sources: the loop of section 1; that heavy repetition raises training fit and harms held-out loss in tiny runs and in T5's runs; that data mixtures are tuned by experiments on small models in Llama 3's recipe; that FIM can be learned in pretraining with no measured cost to left-to-right ability in the paper's setups. Open or only claimed: which objective is best for large prompted models; how quality filtering helps at the largest scales and what it removes; how repetition costs depend on scale; what any model's full training data was. The claims in this lecture about what helps are the authors' claims on their benchmarks, not general laws.

## In practice

**Know what your loss averages over.** Padding, prompt tokens, separators and sentinels each change the number. In fine-tuning, train on the answer tokens, not the prompt, unless you have a reason. Keep a held-out split from the same distribution, and compare losses only on the same held-out text.

**Watch the gap.** Training loss falling while held-out loss rises is memorization: more data, deduplication, fewer epochs or a smaller model, in that order of preference. In the tiny run, 100 passes over 20 KB took held-out loss from 3.06 to 5.26.

**Match the schedule length to the planned tokens.** A cosine schedule longer than the run leaves the learning rate too high at the end (Chinchilla). If you may extend the run, a stable-then-decay schedule leaves that option open.

**Set warm-up on purpose.** Warm up linearly for a few thousand steps at large scale; at a high learning rate, skipping warm-up can blow the loss up, as in the tiny run (62 at step 10). If a run diverges early, look at warm-up, the peak rate and the normalization placement before anything else.

**Choose a code model by its training.** Whether the base model was trained with fill-in-the-middle decides whether editor completion works. If you build the prompt yourself, use the sentinels the model was trained with, in the order it was trained with.

**Deduplicate before you train and before you evaluate**, and check your evaluation set against your training data with n-gram overlap (lecture 8).

**Code review points.** A dataloader that packs documents without telling you whether it masks across them. A loss that averages over padding. A fine-tuning script that trains on the prompt. A schedule whose length ignores the token budget. Held-out text that is easier than training text.

**Common mistake.** Reading the ten-step GPT-2 table as a pretraining dynamic: it shows what one text does to shared parameters when nothing else is in the batch.

## Explain it back

<details><summary>Prompt: Walk a colleague through one training step of a language model, with numbers.</summary>

A good explanation covers:
- Text becomes tokens, which are cut into sequences and packed into a batch; Llama 3 405B began with batches of 4 million tokens.
- A forward pass gives a probability for the next token at every position, and the loss is $-\ln$ of the probability of the true token, averaged over the batch.
- The gradient with respect to the scores is the predicted probabilities minus one for the true token, as in the table model ($+0.125$ and $-0.875$).
- The update changes every parameter a little (probability of `sat` from 0.125 to 0.280 in one step).
- The loss cannot reach zero: it stops at the entropy of the data (0.427 in the example).
</details>

<details><summary>Prompt: Compare next-token prediction, masked language modeling and span corruption: which positions are scored, and what does each buy and cost?</summary>

A good explanation covers:
- Next token scores every position (511 of 512) and generation uses the same machinery.
- Masked LM scores about 15 percent of positions (77 of 512) and needs bidirectional visibility; ELECTRA's complaint is that the model learns from only 15 percent of tokens.
- Span corruption scores only the removed spans plus sentinels (104 target tokens) with a short target for the decoder, which is why T5 trains faster with it.
- T5's controlled comparison favored denoising for a fine-tuned encoder-decoder, and it is one lab's setup.
- The objective decides what the model must output where, and how much signal each token yields.
</details>

<details><summary>Prompt: Explain how a code model is trained to fill in the middle, and why a base model matters for editor completion.</summary>

A good explanation covers:
- Cut a document at two random characters into prefix, middle and suffix, and move the middle to the end behind sentinels, then train with the ordinary next-token loss.
- At inference, the editor gives prefix and suffix, the model writes the middle and stops with the end token.
- The loss stays on all three parts; a FIM rate of 50 percent was free for left-to-right ability in the paper's setups.
- Doing it in fine-tuning is far more expensive, so the base model's pretraining decides.
- Use the sentinels and order the model was trained with.
</details>

<details><summary>Prompt: Explain what warm-up and a decay do, and what is and is not known about why.</summary>

A good explanation covers:
- Warm-up raises the learning rate from zero over the first steps (8,000 steps for Llama 3 405B); decay lowers it at the end (cosine to 8e-7).
- Three explanations: variance of the adaptive rate, magnitude of the update, and large post-LN gradients near the output; none is settled.
- Small experiment: no warm-up was fine at a moderate rate and blew the loss up to about 62 at a rate ten times higher; it shows safety, not mechanism.
- Cosine needs the total steps in advance and its length should match the run; WSD holds the peak and decays at the end, and most of the final improvement arrives in the decay.
- AdamW details belong to the training course.
</details>

## Interview questions

<details><summary>Question: Walk through one training step: batch, loss, gradient, update.</summary>

**Model answer.** Sample a batch of token sequences. A forward pass gives a distribution over the vocabulary at each position, and the loss is the average of $-\ln p$ of the true next token over all scored positions. Backpropagation gives the gradient with respect to every parameter; for a softmax output the gradient with respect to the scores is $p - y$. The optimizer, AdamW in practice, takes a step scaled by the learning rate for that step. In the 8-by-8 table model, one step of size 1 on the pair `cat`, `sat` raised the probability of `sat` from 0.125 to 0.280 and cut the loss on that pair from 2.079 to 1.274. The loss on the full data stops at the entropy floor, 0.427 there.

**Weak answer.** "The model sees the text and updates its weights to be more accurate." It names no loss, no gradient and no batch, and does not say why the loss cannot reach zero.

**Follow-up.** Why can't the loss reach zero in the table example? After `the`, four words follow equally often, so the best prediction is 0.25 each, costing $\ln 4$ on 4 of 13 pairs: $4/13 \times 1.386 = 0.427$.
</details>

<details><summary>Question: Causal LM, masked LM, span corruption: which positions produce a loss, and what does each cost and buy?</summary>

**Model answer.** Causal LM scores every position but the first, 511 of 512, and generation reuses the same machinery. Masked LM chooses 15 percent of positions, hides them (80 percent `[MASK]`, 10 percent random, 10 percent unchanged) and scores only those, 77 of 512; it needs bidirectional visibility and cannot generate left to right. ELECTRA's argument is that this wastes signal, since the network learns from only 15 percent of tokens, and its replaced-token detection scores all positions. Span corruption removes spans and replaces each with a sentinel; the decoder scores only the removed tokens plus sentinels, 104 of 512, a short target, so it trains faster. T5 found denoising ahead of language modeling in a fine-tuned encoder-decoder, which is one lab's setup.

**Weak answer.** "Masked LM is better because it is bidirectional." Bidirectionality is a property of the architecture, not the objective's yield, and the evidence is setup-dependent.

**Follow-up.** What did the BERT ablation show? The same model on the same data, trained left to right instead of masked, was worse on all five tasks, with large drops on MRPC (86.5 to 77.5) and SQuAD (87.9 to 77.8 F1).
</details>

<details><summary>Question: How are code models trained to fill in the middle of a file?</summary>

**Model answer.** By changing the data. With probability 0.5 per document, cut it at two random characters into prefix, middle and suffix, and rearrange to `<PRE> prefix <SUF> suffix <MID> middle <EOT>`. Train with the ordinary next-token loss on all three parts. At inference the editor supplies the prefix and suffix; the model generates the middle and stops at `<EOT>`. In the paper's experiments from 50M to 6.9B parameters this cost nothing in left-to-right ability, and a rate up to 90 percent showed no noticeable effect on left-to-right loss, while 100 percent degraded it. Learning FIM only in fine-tuning was much more expensive. A suffix-first order (SPM) helps caching.

**Weak answer.** "The model reads the file twice." It misses that the transformation is data-side and that the loss stays on all pieces.

**Follow-up.** Why cut by characters? The paper found character-level cuts made infilling more robust than cuts on lines or tokens, since an editor's cursor can sit in the middle of a word.
</details>

<details><summary>Question: Training loss keeps falling but held-out loss rises. What is happening and what do you do?</summary>

**Model answer.** The model is memorizing the training text rather than learning patterns that carry over. In the tiny run, 20 KB repeated about 100 times, training loss fell to 0.38 while held-out loss rose from 3.06 at step 100 to 5.26, near the uniform guess of 5.55. T5 saw the same shape in its repeated-data runs (GLUE from 83.28 to 76.34 at 4,096 repeats). Fix: more fresh data, deduplication, fewer epochs, a smaller model, or stopping earlier. A few passes over scarce data are cheap: the data-constrained study found up to 4 epochs changed the loss negligibly in its setup.

**Weak answer.** "Overfitting, so add dropout." Without the cause (repeats of a small set) it prescribes a regularizer instead of fixing the data.

**Follow-up.** Check that the held-out set is comparable: in my 414 KB run the held-out loss was lower than the training loss because the held-out bytes were easier, so compare only against another loss on the same held-out text.
</details>

<details><summary>Question: Why warm-up and a decay? What is a warmup-stable-decay schedule?</summary>

**Model answer.** Warm-up avoids unstable early steps at a high learning rate. The cause is contested: variance of the adaptive step, the size of the update, or large post-LN gradients near the output, each from a published paper. In my small experiment no warm-up at a peak of 3e-2 sent the loss to about 62, while at 3e-3 it did no harm. Decay lowers the rate at the end for a better final loss. Cosine needs the total steps in advance and its length should match the token budget (Chinchilla). WSD holds the peak and decays over about the last 10 percent in MiniCPM's setup, so a stable checkpoint can be extended or decayed whenever you choose.

**Weak answer.** "Warm-up gives the model time to learn." It names no mechanism and says nothing about what goes wrong without it.

**Follow-up.** Does WSD beat cosine? Not shown in general: MiniCPM's evidence is on 0.036B models and my run was one seed on a tiny model; both show that the loss falls sharply in the decay phase.
</details>

<details><summary>Question: Which tokens should count in the loss: padding, separators, prompt tokens?</summary>

**Model answer.** Padding: never, mask it. Prompt tokens in supervised fine-tuning: usually not; Llama 2 zeroes the loss on user-prompt tokens and backpropagates only on answers. Separators such as end-of-text: yes, the model must learn when to stop, and the FIM paper always trains on it. For FIM, the loss stays on all three parts. Check the denominator: a token mean over the batch is not a mean of per-sequence means. In GPT-2, the loss over all 13 targets of a question-answer pair was 2.895 and the loss on the one answer token 3.713; with padding counted, a batch loss was 5.692 against 5.121 when ignored.

**Weak answer.** "All tokens count, the model learns the format." It spends most of the gradient on the prompt and counts padding as data.

**Follow-up.** How does a framework ignore positions? It sets their labels to an ignore index, $-100$ in the library I used, so they are dropped from both the sum and the count.
</details>

<details><summary>Question: How many epochs can you repeat data, and how do you choose a mixture?</summary>

**Model answer.** There is no single law. T5's runs showed little harm at 64 repeats and clear harm at 1,024 and 4,096. The data-constrained study (about 400 runs, up to 9B parameters and 900B tokens) found up to 4 epochs close to fresh data, with value decaying toward zero beyond. Those are the ranges they cover. For a mixture: do not sample in proportion to size. GPT-3's filtered Common Crawl was 82 percent of the tokens but 60 percent of the mix, seen less than once, while Wikipedia, 0.6 percent of tokens, was 3 percent of the mix, seen 3.4 times. Llama 3 chose its mix by training small models on candidate mixes and predicting from them.

**Weak answer.** "Never repeat data." It ignores that a few passes over scarce data are cheap and that labs repeat trusted sources on purpose.

**Follow-up.** What changes at larger model sizes? Mixture effects can shrink: Llama 3's annealing on code and math raised GSM8k by 24.0 percent for the 8B model and a negligible amount for the 405B; the authors' interpretation, not a proven cause.
</details>

<details><summary>Question: Describe a web-data pipeline from crawl to tokens, and say what is outdated in a rule-based one.</summary>

**Model answer.** Crawl, extraction of text, language identification, heuristic filters, quality classifiers, exact and near-duplicate removal, decontamination against evaluation sets, mixing and tokenization. The T5 rules (terminal punctuation, at least three sentences, bad-words list, no curly brackets, one copy of any repeated three-sentence span) are the 2019 baseline, and a version of C4 without them scored below filtered C4 on every task. Modern pipelines lean on classifiers trained against a reference of quality (GPT-3: WebText, Wikipedia and books against raw crawl; Llama 3: text Wikipedia would cite) and global near-duplicate removal with MinHash. Every rule is a bet, and order matters: the curly-bracket rule must run before the line rules.

**Weak answer.** "Remove duplicates and bad words." It names two filters, none of the stages that define quality, and no risk of a rule removing good text.

**Follow-up.** How do you find near-duplicates at billions of documents? Estimate Jaccard overlap with MinHash signatures, and avoid comparing all pairs with banding, which `training-and-fine-tuning/01` develops.
</details>

## Check yourself

<details><summary>Why does one sequence of n tokens give n − 1 training examples, and why does a batch give millions?</summary>With a causal mask, every position predicts the next token in one pass, so a sequence of n tokens has n − 1 scored positions. A batch holds many sequences, and Llama 3 405B started with batches of 4 million tokens. Each token position in the batch is one next-token question, and one step averages them all.</details>

<details><summary>Span corruption on a 512-token sequence gives 104 target tokens, masked language modeling gives 77 loss terms and next-token prediction gives 511. What does that difference buy and cost?</summary>Span corruption buys a shorter target, so less decoder work per sequence, which T5 cites as a reason to prefer it among denoising variants. Masked language modeling scores only 15 percent of positions, which ELECTRA argues wastes signal. Next-token prediction gets the most terms from the same text. T5's comparison showed denoising ahead of language modeling in its fine-tuned encoder-decoder setup, so the lost signal did not show up there.</details>

<details><summary>GPT-3's Common Crawl was 82 percent of the available tokens but 60 percent of the mix. Why not sample in proportion to size?</summary>The lab judged some sources to be higher quality and sampled them more often, accepting some repetition of small sets. Wikipedia was seen 3.4 times while Common Crawl was seen 0.44 times. Proportional sampling would have made 82 percent of training filtered web text.</details>

<details><summary>In the worked example, why does the loss stop at 0.427 instead of 0?</summary>After the token `the`, four different tokens follow equally often. No table can predict which one comes next, so the best it can do is give each 0.25, which costs $\ln 4$ nats on 4 of 13 pairs. The floor is the entropy of the data, and a model that reaches it has learned everything the training text allows.</details>

<details><summary>A fine-tuning batch pads two sequences to equal length. How does counting the padding as targets change the loss, and how do you prevent it?</summary>It adds loss terms for predicting padding, so the average is no longer the mean over real targets. In the GPT-2 check the batch loss was 5.692 with padding counted and 5.121 with it ignored, which equals the token-weighted mean of the two sequences alone. Set the labels at padding positions to the ignore index so they leave both the sum and the count.</details>

## References
