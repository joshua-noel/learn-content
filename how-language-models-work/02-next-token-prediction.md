---
format: 2
course: how-language-models-work
order: 2
slug: next-token-prediction
title: Next-token prediction
promise: Turn a prefix into a probability table, derive the loss and its gradient, and choose and justify the decoding settings (temperature, top-k, top-p, min-p, beam search, penalties, constrained output) that turn the table into text.
visibility: public
video: false
minutes: 52
objectives:
  - Explain how raw scores become probabilities, and derive the gradient of the cross-entropy loss with respect to the logits.
  - Compute the loss, perplexity and bits per byte of a sentence from per-token probabilities, and say why perplexities cannot be compared across tokenizers.
  - Predict how temperature, top-k, top-p and min-p change which tokens can be chosen, and choose between them.
  - Explain why maximizing probability degenerates on open-ended text, what beam search does, and what repetition penalties fix and break.
  - Describe how constrained decoding forces valid structure, and why temperature 0 can still give different outputs.
prerequisites: [text-becomes-tokens]
sources:
  - { id: GPT3, title: "Language Models are Few-Shot Learners (arXiv 2005.14165)", url: "https://arxiv.org/abs/2005.14165", used_for: "abstract; section 2 (zero-, few-shot, multiple choice by likelihood, beam search settings); section 6 (sampling settings)" }
  - { id: T5, title: "Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer (arXiv 1910.10683)", url: "https://arxiv.org/abs/1910.10683", used_for: "section 2.4 (text-to-text framing, task prefix, maximum likelihood objective)" }
  - { id: ScalingLaws, title: "Scaling Laws for Neural Language Models (arXiv 2001.08361)", url: "https://arxiv.org/abs/2001.08361", used_for: "section 1.3 (loss is cross-entropy in nats, averaged over tokens)" }
  - { id: Fan, title: "Hierarchical Neural Story Generation (Fan, Lewis and Dauphin, arXiv 1805.04833)", url: "https://arxiv.org/abs/1805.04833", used_for: "section 5.4: top-k random sampling with k = 10 to generate stories" }
  - { id: Holtzman, title: "The Curious Case of Neural Text Degeneration (arXiv 1904.09751)", url: "https://arxiv.org/abs/1904.09751", used_for: "abstract, sections 1, 3.1, 3.3 (beam search degeneration, unreliable tail, nucleus sampling, temperature)" }
  - { id: MinP, title: "Turning Up the Heat: Min-p Sampling for Creative and Coherent LLM Outputs (Nguyen et al., ICLR 2025, arXiv 2407.01082)", url: "https://arxiv.org/abs/2407.01082", used_for: "the min-p rule (scaled threshold p_base x p_max), the authors' benchmark claims" }
  - { id: CTRL, title: "CTRL: A Conditional Transformer Language Model for Controllable Generation (Keskar et al., arXiv 1909.05858)", url: "https://arxiv.org/abs/1909.05858", used_for: "section 4.1: penalized sampling, the formula, theta of about 1.2 with greedy decoding" }
  - { id: GNMT, title: "Google's Neural Machine Translation System (Wu et al., arXiv 1609.08144)", url: "https://arxiv.org/abs/1609.08144", used_for: "section 7: beam search with length normalization, the length-penalty formula" }
  - { id: Outlines, title: "Efficient Guided Generation for Large Language Models (Willard and Louf, arXiv 2307.09702v4, 19 Aug 2023)", url: "https://arxiv.org/abs/2307.09702", used_for: "section 2.2 (the boolean mask over the vocabulary), the finite-state-machine index, Example 1" }
  - { id: Nondeterminism, title: "Defeating Nondeterminism in LLM Inference (Horace He and Thinking Machines Lab, 10 Sep 2025)", url: "https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/", used_for: "floating-point non-associativity, batch invariance, the 1,000-completion experiment on Qwen3-235B-A22B-Instruct-2507 (a vendor's own report, as of September 2025)" }
  - { id: HFGen, title: "Hugging Face Transformers documentation: text generation configuration (v5.24.1, read 25 Nov 2026)", url: "https://huggingface.co/docs/transformers/en/main_classes/text_generation", used_for: "meaning of top_k, top_p, min_p, repetition_penalty, no_repeat_ngram_size, num_beams, length_penalty" }
  - { id: HFStrategies, title: "Hugging Face Transformers documentation: generation strategies (v5.24, read 25 Nov 2026)", url: "https://huggingface.co/docs/transformers/en/generation_strategies", used_for: "beam search is best suited to input-grounded tasks" }
  - { id: Liger, title: "Liger Kernel: Efficient Triton Kernels for LLM Training (Hsu et al., arXiv 2410.10989)", url: "https://arxiv.org/abs/2410.10989", used_for: "chunked, fused linear cross entropy; the size of the logits tensor for a 256K vocabulary" }
  - { id: Ranzato, title: "Sequence Level Training with Recurrent Neural Networks (arXiv 1511.06732)", url: "https://arxiv.org/abs/1511.06732", used_for: "introduction (definition of exposure bias)" }
  - { id: Llama3, title: "The Llama 3 Herd of Models (arXiv 2407.21783)", url: "https://arxiv.org/abs/2407.21783", used_for: "Table 3 (128,000-token vocabulary, model dimension)" }
  - { id: GPT2Card, title: "GPT-2 model card (openai-community/gpt2)", url: "https://huggingface.co/openai-community/gpt2", used_for: "124M parameters, 50,257-token byte-level BPE vocabulary, trained to guess the next token, limits on fact versus fiction" }
checked: 2026-11-25
---
## In brief

A language model does one thing. You show it some text, and it guesses what comes next.

Picture a hat full of raffle tickets. Every possible next word has its own pile of tickets. After "The cat sat on the", the pile for "floor" is big, the pile for "bed" is a little smaller, and the pile for "quantum" is a single ticket. The model's job is to decide how many tickets go in each pile. Then a draw picks the next word. To write a paragraph, the model draws one word, adds it to the text, and fills a new hat for the longer text. Everything a chatbot says comes out of that loop.

You control the draw, and that is half of this lecture. You can always take the biggest pile. You can shrink the small piles, or throw away every pile below a cutoff. You can try several drafts and keep the best-scoring one. You can forbid any word that would break a required format. The program that calls the model makes those choices, not the model.

Three things follow. A confident-sounding answer is only a big pile of tickets, not a fact that was checked. Asking the same question twice can give different answers, because the draw is random, and, as section 11 shows, the "always take the biggest pile" setting is less repeatable than it sounds. And you can steer the model by choosing the text it starts from: start with "Translate to German:" and the biggest piles are German words.

Learning is the same picture. Take a real sentence, hide its last word, and ask the model to fill the hat. If the true word had only a few tickets, the model is corrected and next time puts a few more tickets there. After billions of corrections the piles become good.

The analogy breaks in one place. A hat of tickets suggests a list that someone wrote down. No such list exists. The model computes the piles fresh for every text, including texts nobody has ever written, from numbers it adjusted during training.

## 1. A function from a prefix to a table

A language model is a function. Its input is a prefix, a sequence of tokens. Its output is a probability for every token in the vocabulary: how likely each one is to come next. To generate, you pick a token from that table, append it to the prefix, and call the function again. To train, you take real text and push up the probability the model gave to the token that actually came next. Chat, code, translation and summaries are not separate machinery. They are what the same table looks like when you choose the prefix and decide how to read the table.

![[diagram: 02-next-token-loop | The loop behind all generation. The weights never change while the loop runs.]]

I ran GPT-2 small, the 124-million-parameter model, for every number in this lecture, with `transformers` 5.24.0 on a CPU. Its vocabulary has 50,257 tokens [GPT2Card]. I put the end-of-text token in front of the prefix as a start marker, and gave it `The cat sat on the`:

```python
import math, torch
from transformers import AutoTokenizer, AutoModelForCausalLM
tok = AutoTokenizer.from_pretrained("gpt2")
model = AutoModelForCausalLM.from_pretrained("gpt2").eval()

@torch.no_grad()
def next_probs(ids, T=1.0):
    logits = model(torch.tensor([ids])).logits[0, -1].double()
    return torch.softmax(logits / T, -1)

def first_probs(text):                              # table after the start token plus the text
    return next_probs([tok.eos_token_id] + tok(text)["input_ids"])

p = first_probs("The cat sat on the")
top = torch.topk(p, 5)
print([(tok.decode(i), round(v.item(), 4)) for v, i in zip(top.values, top.indices)])
```

It prints ` floor` 0.0866, ` bed` 0.0629, ` couch` 0.0516, ` ground` 0.0425 and ` edge` 0.0415. The top token has under 9%. The best five add up to less than 30%. Tens of thousands of other tokens share the rest. This is a typical open-ended prefix: many continuations are fine, so the mass is spread out.

Inside the model the numbers start as raw scores, one per token, called **logits**. **Softmax** turns them into probabilities: exponentiate each score, then divide by the sum so the total is 1.

$$p_i = \frac{e^{z_i}}{\sum_j e^{z_j}}$$

Here $z_i$ is the logit of token $i$. Only differences between scores matter. The ` floor` logit was −81.29 and the ` bed` logit was −81.61. The difference is 0.32, and $e^{0.32} = 1.38$. The probabilities are in the same ratio, $0.0866 / 0.0629 = 1.38$. The absolute level, −81, means nothing.

Adding the same constant to every logit changes nothing, because it cancels. That is why real code subtracts the maximum logit first: without it, $e^{z}$ overflows for large scores. Training needs the log of the probability, not the probability, and the stable way to get it is the log-sum-exp form:

```python
import numpy as np

def log_softmax(z):
    z = z - z.max()                      # shift: same answer, no overflow
    return z - np.log(np.exp(z).sum())   # log p_i = z_i - logsumexp(z)

def token_loss(z, target):
    return -log_softmax(z)[target]       # cross-entropy for one position

ids = [tok.eos_token_id] + tok("The cat sat on the")["input_ids"]
z = model(torch.tensor([ids])).logits[0, -1].detach().double().numpy()
floor = tok.encode(" floor")[0]
print(round(float(np.log(np.exp(z - z.max()).sum()) + z.max()), 2), round(float(z[floor]), 2))
print(round(float(np.exp(-token_loss(z, floor))), 4))
```

The log-sum-exp of the 50,257 logits was −78.85 and the ` floor` logit −81.29, so $\ln p \approx -2.45$ and $p = 0.0866$, the same as softmax gave.

## 2. A sentence is a chain of choices

Text is a sequence of tokens, so its probability splits by the chain rule. The probability of the whole sequence is the product of each token's probability given everything before it:

$$P(x_1, \dots, x_n) = \prod_{t=1}^{n} P(x_t \mid x_1, \dots, x_{t-1})$$

Here $x_t$ is the token at position $t$, and the vertical bar reads "given". A model that handles this one-token-at-a-time question gives you a model of whole sequences, for free. That is why the setup is called **autoregressive**: each step consumes the model's own earlier outputs [GPT3].

Products of many probabilities get tiny fast. For the seven tokens of `The cat sat on the mat.` the product is $6.5 \times 10^{-14}$. That does not mean the sentence is wrong. It means any particular long sequence is improbable. To compare texts, look at the average cost per token instead.

## 3. The loss: cross-entropy, entropy and the gradient

Training needs one number per example that says how good the table was. Take the probability the model gave to the token that really came next, and take $-\ln$ of it. This is the **loss** for that token. A probability of 1 costs 0. A probability of 0.01 costs 4.6. A probability near 0 costs a lot. The loss of a text is the average over its tokens. [ScalingLaws] defines it as the **cross-entropy**, measured in nats, the unit you get from the natural log.

A baseline helps. A model that knows nothing gives every token the same probability, $1/50{,}257$. Its loss is $\ln 50{,}257 = 10.82$ nats. Any loss below that means the model has learned something.

### Entropy, and the floor

Write $q$ for the model's table and $p$ for the true distribution of next tokens in the data. The **entropy** of the data, $H(p) = -\sum_x p(x)\ln p(x)$, measures how unpredictable the next token truly is. The cross-entropy is $H(p, q) = -\sum_x p(x) \ln q(x)$, and it splits into two parts:

$$H(p, q) = H(p) + D_{KL}(p \,\|\, q)$$

$D_{KL}$ is the extra cost from the model being wrong about $p$, and it is never negative. The loss therefore cannot fall below the entropy of the text. A very good model on real text still has loss well above zero, because many continuations are truly possible. This is one reason [ScalingLaws] treats loss as a quantity that keeps falling slowly with scale rather than one that reaches a target. Training on the data's next tokens is maximum likelihood: minimizing this cross-entropy over a corpus is the same as maximizing the probability the model gives the corpus, and the $D_{KL}$ term says what is being minimized, the distance from the model to the data.

The entropy of the model's own table has a plain reading. $e^{H}$ is the number of equally likely choices that would be as uncertain. Section 6 measures it by prefix.

### The gradient is predicted minus actual

Gradient descent needs the derivative of the loss with respect to the logits $z$. For one position with true token $y$, the loss is

$$L = -\ln p_y = -z_y + \ln \sum_j e^{z_j}.$$

Differentiate with respect to a logit $z_i$. The first term gives $-1$ if $i = y$ and 0 otherwise, which is $-\mathbb{1}[i=y]$. The second gives $e^{z_i} / \sum_j e^{z_j} = p_i$. Together:

$$\frac{\partial L}{\partial z_i} = p_i - \mathbb{1}[i = y]$$

That is, the vector of predicted probabilities minus the one-hot vector of the truth. Read it as an instruction: the true token's logit is pushed up by $1 - p_y$, every other token's logit is pushed down by its own probability, and the pushes sum to zero. A wrong answer the model was sure of gets a large push; a right answer it already expected gets almost none. Averaging over $n$ positions divides each by $n$. From here the chain rule carries $p - y$ back through the output matrix into the network, which is why this one vector is the starting signal of training. Lecture 6 uses it in a training step.

```python
torch.manual_seed(0)
z = torch.randn(5, dtype=torch.double, requires_grad=True)     # five logits
y = 2                                                           # index of the true token
loss = -torch.log_softmax(z, -1)[y]                             # cross-entropy for one position
loss.backward()
p5 = torch.softmax(z, -1).detach()
onehot = torch.zeros(5, dtype=torch.double); onehot[y] = 1
print("autograd :", z.grad.numpy().round(4))
print("p - onehot:", (p5 - onehot).numpy().round(4))
```

Both lines print `[ 0.6118  0.0977 -0.9852  0.2313  0.0443]`. On GPT-2, at the position after `The cat sat on the` with true next token ` mat` (probability 0.3147%), autograd gave a gradient of −0.9969 on the ` mat` logit, which is $p - 1$, and +0.0866 on the ` floor` logit, which is its probability $p$. The code is `code/l02_gradient.py`.

## 4. Perplexity and bits per byte

**Perplexity** is $e$ raised to the average loss. It reads as: "the model was as unsure as if it were choosing among this many equally likely tokens at each step." A uniform guess has perplexity 50,257.

Perplexity per token depends on the tokenizer. The same text cut into fewer, larger tokens carries more information per token, so each token is harder to guess. Total information is what stays fixed. For `The cat sat on the mat.` the total loss was 30.36 nats, or 43.80 bits, over 23 bytes. That is 1.90 bits per byte, a number that does not depend on how the text was cut. The per-token perplexity was 76.5. If a hypothetical tokenizer cut the same text into 23 pieces and the model paid the same total, its perplexity would be $e^{30.36/23} = 3.74$: same model quality, a perplexity twenty times smaller. Never compare perplexities across tokenizers. Compare bits per byte, or compare models that share a tokenizer.

## 5. Teacher forcing: every position in one pass

During training, the true prefix is always fed in, never the model's own output. This is **teacher forcing**, and [T5] states that the model is trained with a maximum likelihood objective using it regardless of task. It has a large practical benefit. One forward pass over a sequence of length $n$ produces a table at every position, so you get $n$ training signals from one pass. Lecture 3 shows how the causal mask guarantees that the table at position $t$ depends only on tokens up to $t$, so later tokens in the input cannot leak into earlier predictions.

I checked it:

```python
ids = [tok.eos_token_id] + tok("The cat sat on the mat.")["input_ids"]
with torch.no_grad():
    lp = torch.log_softmax(model(torch.tensor([ids])).logits[0].double(), -1)
    one = -sum(lp[t - 1, ids[t]].item() for t in range(1, len(ids)))      # one pass over all tokens
    seven = 0.0
    for t in range(1, len(ids)):                                          # one pass per prefix
        l = model(torch.tensor([ids[:t]])).logits[0, -1].double()
        seven -= torch.log_softmax(l, -1)[ids[t]].item()
print(round(one, 4), round(seven, 4))
```

Running GPT-2 once over all 7 tokens gave a total loss of 30.3594 nats, and running it 7 times, once per prefix, gave the same 30.3594. They may differ in the fifth decimal on another machine, which is floating-point rounding.

Generation cannot do this. Each new token depends on the one chosen just before, so tokens come out one at a time. This asymmetry, parallel training and serial generation, shapes everything about serving models.

### The other side: exposure bias

In training the prefix is always real text. In generation the prefix is the model's own earlier choices. [Ranzato] named the gap **exposure bias**: the model "is only exposed to the training data distribution, instead of its own predictions", and so errors "quickly accumulate". That paper studied recurrent networks in 2016. I did not find a source among those opened here that measures how large the effect is for current large models, so treat its size as open. The repetition loop in section 9 is at least consistent with the idea: the model's own output makes its next step more repetitive.

## 6. How wide is the table?

The width of the table changes a lot from one prefix to the next. I measured the entropy of GPT-2 small's table for five prefixes, all with the start marker in front, with `H = -(p * p.log()).sum()` on the output of `first_probs`:

| Prefix | Entropy (nats) | Effective choices $e^H$ | Top token |
|---|---:|---:|---|
| `To be, or not to` | 0.16 | 1.2 | ` be` 98.4% |
| `Roses are red, violets are` | 3.41 | 30 | ` green` 21.1% |
| `2 + 2 =` | 4.55 | 95 | ` 2` 12.3% |
| `The cat sat on the` | 5.48 | 239 | ` floor` 8.7% |
| `The capital of France is` | 6.11 | 452 | ` now` 4.8% |

Two prefixes with one obvious ending, a famous quotation and a rhyme, give narrow tables. An open prefix gives a wide one. Notice the arithmetic row. A model with 124 million parameters spreads its mass over digits there, with the correct ` 4` in fourth place. The table reflects what this small model learned, not what is true, and it says nothing about what a current model does on arithmetic.

## 7. From table to text: greedy, sampling, temperature

The table does not say which token to emit. A decoding rule chooses.

- **Greedy:** always take the top token. Fully deterministic, in principle (section 11 revisits that).
- **Sampling:** draw a token with the given probabilities. A token with 8.7% comes out about 8.7% of the time.

Temperature is not a third method. It is a transform of the table that either rule can use: divide every logit by a number $T$ before softmax. $T < 1$ sharpens the table, $T > 1$ flattens it, and $T \to 0$ becomes greedy [Holtzman].

![[diagram: 02-temperature | The same logits at three temperatures. Lower temperature concentrates the mass on fewer tokens.]]

For the cat prefix, at $T = 0.5$ the top token holds 33% and the table is about as wide as 10 equally likely choices. At $T = 1$ the top token holds 8.7% and it acts like 239 choices. At $T = 1.5$ the top token holds 1.9% and it acts like 3,388.

A check that sampling works as stated: I drew 10,000 tokens at $T=1$ from the cat table. ` floor` came out 8.43% of the time against a probability of 8.66%. A binomial count at that probability has a standard error of about 0.28 percentage points, so the gap is within noise.

```python
draws = torch.multinomial(p, 10000, replacement=True, generator=torch.Generator().manual_seed(0))
print(round((draws == tok.encode(" floor")[0]).double().mean().item(), 4), round(p[tok.encode(" floor")[0]].item(), 4))
```

It prints `0.0843 0.0866`.

## 8. Truncation: top-k, top-p and min-p

Sampling from the full table has a problem that [Holtzman] calls the **unreliable tail**: tens of thousands of low-probability tokens that together hold a large share of the mass. At $T = 1$ my cat table needed 769 tokens to reach 90% of the mass. A draw lands in the tail often enough that, over a long text, it will land there many times, and each such draw can derail what follows. **Truncation** rules cut the tail before the draw: they keep a set of tokens, set the rest to zero, and renormalize.

- **Top-k** keeps the $k$ most probable tokens. [Fan] used it with $k = 10$ to generate stories. It is the simplest rule and the one with the least sense of the table's shape: $k$ is the same whether the table is one token wide or thousands.
- **Top-p (nucleus)** keeps the smallest set of top tokens whose probabilities add up to at least $p$ [Holtzman]. Its size follows the table: one token for a famous quotation, hundreds for an open prefix.
- **Min-p** keeps every token whose probability is at least $p_{\text{base}}$ times the probability of the top token [MinP]. With $p_{\text{base}} = 0.1$ and a top token at 40%, the cutoff is 4%; with a top token at 4%, the cutoff is 0.4%. The threshold is relative: it is strict when the model is confident and loose when it is not. The Transformers documentation gives typical values between 0.01 and 0.2 [HFGen].

```python
def top_k(p, k):
    keep = torch.zeros_like(p, dtype=torch.bool); keep[torch.topk(p, k).indices] = True
    return keep

def top_p(p, mass):
    s, i = torch.sort(p, descending=True)
    k = int((torch.cumsum(s, 0) < mass).sum()) + 1           # +1: the token that crosses the line stays in
    keep = torch.zeros_like(p, dtype=torch.bool); keep[i[:k]] = True
    return keep

def min_p(p, base):
    return p >= base * p.max()                                # threshold scales with the top token

rules = {"top-k 50": lambda p: top_k(p, 50), "top-k 10": lambda p: top_k(p, 10), "top-p 0.9": lambda p: top_p(p, 0.9),
         "min-p 0.05": lambda p: min_p(p, 0.05), "min-p 0.1": lambda p: min_p(p, 0.1)}
for text, T in [("To be, or not to", 1.0), ("The cat sat on the", 1.0), ("The cat sat on the", 1.5)]:
    q = torch.softmax(torch.log(first_probs(text)) / T, -1)   # the table at temperature T
    print(f"{text:20} T={T}", {n: (int(r(q).sum()), round(q[r(q)].sum().item(), 2)) for n, r in rules.items()})
```

The comment on the `+ 1` is the part learners get wrong: `cumsum < mass` counts the tokens strictly before the line, so adding one includes the token that crosses it, and the set always has at least one member. I checked my three filters against the `TopKLogitsWarper`, `TopPLogitsWarper` and `MinPLogitsWarper` classes of `transformers`: they select the same tokens (`code/l02_truncation.py`). The sizes:

![[diagram: 02-truncation-rules | How many tokens each truncation rule keeps, on a peaked table, a wide table and the wide table at temperature 1.5.]]

On the quotation, top-k 50 keeps 50 tokens holding 100% of the mass, of which 49 tokens share the 2% outside the top token. Top-p and min-p keep one token. On the wide cat table at $T = 1$, top-p 0.9 keeps 769 tokens, and min-p 0.1 keeps 18 holding 50% of the mass. Raise the temperature to 1.5 and top-p keeps 7,687 tokens: the cutoff follows the flattened table into the tail. Min-p also grows, to 43 tokens at $p_{\text{base}} = 0.1$ and 103 at 0.05, because the top token's probability, which its threshold scales from, falls as the table flattens, but it grows far less. This is the argument of the min-p paper: top-p gets less safe as temperature rises, and a threshold tied to the top token holds up better [MinP]. The authors report better quality and diversity on GPQA, GSM8K and a creative-writing benchmark, human preference for it, and adoption by several frameworks. Those are the authors' own benchmark results; I did not reproduce them, and the sets above show the mechanism, not the quality.

The rules combine in an order that the library fixes, and the order matters. In the installed Transformers 5.24.0 (I read `_get_logits_processor` in its source), the repetition penalty and n-gram blocking are applied first, then temperature, then top-k, then top-p, then min-p. Check the order and the defaults in your stack: the Transformers `top_k` default is 50 unless a model's generation config sets it [HFGen].

![[diagram: 02-nucleus | How many tokens it takes to reach 90 percent of the mass, at three temperatures. The top-p rule picks the cutoff for you.]]

## 9. Search and repetition: greedy, beam, and penalties

### Most probable is not best

The intuition that a good model should prefer good text, so the most probable text should be the best text, is false for open-ended generation. [Holtzman] reports that decoding that maximizes likelihood, such as beam search, produces text that is "incredibly degenerate": generic, repetitive and awkward. They conclude that "maximization is an inappropriate decoding objective for open-ended text generation."

**Beam search** is the search for the most probable whole sequence. It keeps $k$ hypotheses (the beam width). At each step it extends every hypothesis with its $k$ best next tokens, scores the $k^2$ candidates by the sum of their token log-probabilities, and keeps the best $k$. Greedy decoding is a beam of width 1. Because probabilities are below 1, longer hypotheses have lower sums, so real systems normalize by length. [GNMT] divides the log-probability by $lp(Y) = (5+|Y|)^{\alpha} / (5+1)^{\alpha}$, with $|Y|$ the length and $\alpha$ a tuned constant; [GPT3] used a width of 4 and a length penalty of 0.6 for free-form tasks; the Transformers `length_penalty` divides the score by length raised to that power [HFGen].

```python
def enc(text): return torch.tensor([[tok.eos_token_id] + tok(text)["input_ids"]])

@torch.no_grad()
def seq_logprob(ids, n_new):                          # log-probability of the last n_new tokens of ids
    lp = torch.log_softmax(model(ids).logits[0].double(), -1)
    return sum(lp[t - 1, ids[0, t]].item() for t in range(ids.shape[1] - n_new, ids.shape[1]))

@torch.no_grad()
def beam_search(prompt_ids, width, n_new):
    beams = [(0.0, prompt_ids[0].tolist())]           # (sum of log-probs, tokens)
    for _ in range(n_new):
        cand = []
        for score, seq in beams:
            lp = torch.log_softmax(model(torch.tensor([seq])).logits[0, -1].double(), -1)
            top = torch.topk(lp, width)
            cand += [(score + v.item(), seq + [i.item()]) for v, i in zip(top.values, top.indices)]
        beams = sorted(cand, key=lambda c: -c[0])[:width]   # keep the `width` best hypotheses by total log-probability
    return beams[0]

prompt, n = "The cat sat on the", 30
ids = enc(prompt)
g = model.generate(ids, max_new_tokens=n, do_sample=False, pad_token_id=tok.eos_token_id)
b = model.generate(ids, max_new_tokens=n, num_beams=4, do_sample=False, length_penalty=0.0, early_stopping=False, pad_token_id=tok.eos_token_id)
score, seq = beam_search(ids, 4, n)
print("greedy  :", round(seq_logprob(g, n), 2), repr(tok.decode(g[0, 1:])))
print("beam 4  :", round(seq_logprob(b, n), 2), repr(tok.decode(b[0, 1:])))
print("my beam :", round(score, 2), "same tokens as generate(num_beams=4):", seq == b[0].tolist())
```

Over 30 new tokens, greedy decoding scored a total log-probability of −41.98 and beam search with width 4 scored −26.52: the beam found a much more probable sequence. Its text was `The cat sat on the floor of the room, staring at the ceiling.` followed by the same sentence again and the start of a third. Greedy gave the fluent-then-looping text `The cat sat on the floor of the room, its eyes closed.` then a repeated `"I'm sorry,"`. My 12-line beam search and the library's `generate(num_beams=4)` produced identical tokens. With `length_penalty=0.0`, scores are plain sums; here every hypothesis has the same length, so the penalty would not change the winner.

Beam search is right where there is one good answer to search for. The Transformers documentation says it is best suited to input-grounded tasks such as describing an image or recognizing speech [HFStrategies]; [GNMT] uses it for translation. For an open prefix, the most probable sequence is the repetitive one. Over 100 new tokens, the share of repeated word trigrams was 0.52 for greedy and 0.84 for beam search (`code/l02_beam_repeat.py`; my measure, on one prompt).

The mechanism is measurable. [Holtzman] shows that the probability of a repeated phrase increases with each repetition, a positive feedback loop. I measured it: the text was `I don't know.` repeated $n$ times with one space between the copies. After one copy, GPT-2 small gave ` I` a probability of 0.295 as the next token. After two copies it was 0.352, after three 0.454, after five 0.667, and after eight 0.784. With no space between the copies the numbers are completely different, so the format matters.

```python
for n_ in (1, 2, 3, 5, 8):
    pr = first_probs(" ".join(["I don't know."] * n_))
    print(n_, round(pr[tok.encode(" I")[0]].item(), 3))
```

The target is not a perplexity as low as possible. In the paper's measurements with GPT-2 Large, human-written text scored a perplexity of 12.38 under the model. Greedy decoding produced text with perplexity 1.50 and 73.66% repetition. Beam search with 16 beams scored 1.48. Pure sampling scored 22.73. Nucleus sampling with $p = 0.95$ scored 13.13, closest to the human text. Text that the model finds far too probable is a warning sign, and so is text it finds far too improbable [Holtzman]. These numbers are from one model and one set of prompts.

### Fighting repetition

When a model repeats itself in production, the knobs are these.

- **Repetition penalty** [CTRL]. Discount the scores of tokens that already appeared. With $g$ the list of generated tokens, the next-token probability is $p_i = \exp(x_i / (T \cdot I(i \in g))) / \sum_j \exp(x_j / (T \cdot I(j \in g)))$ where $I(c) = \theta$ if $c$ is true and 1 otherwise. The paper found that greedy decoding with $\theta \approx 1.2$ gave a good balance between truthful generation and lack of repetition, and noted that the approach works only if the model has learned a reliable distribution [CTRL]. In Transformers it is `repetition_penalty`, with 1.0 meaning off [HFGen].
- **No-repeat n-gram.** `no_repeat_ngram_size=n` forbids any $n$-token sequence from occurring twice [HFGen].
- **Truncated sampling,** from section 8, with a lower temperature, which avoids the loop by not taking the top token every time.

```python
def gen(text, **kw):
    out = model.generate(enc(text), pad_token_id=tok.eos_token_id, **kw)[0]
    return tok.decode(out[1:])
for name, kw in [("none", {}), ("repetition_penalty=1.2", dict(repetition_penalty=1.2)), ("no_repeat_ngram_size=3", dict(no_repeat_ngram_size=3))]:
    print(f"{name:24}", repr(gen(prompt, max_new_tokens=40, do_sample=False, **kw)))
```

On the greedy loop from above, a penalty of 1.2 broke the loop and gave `...its eyes closed. "I'm sorry," she said softly. "It's not my fault." She looked at her friend and then back to him with an`. The 3-gram block stopped exact repeats and produced `... she said.` followed by stray punctuation and an end-of-text token: a blunt rule can block the continuation the text needs.

What penalties break is text that must repeat: quotations, code, lists, names. The penalty counts tokens in the prompt too. I gave GPT-2 `He said "To be, or not to be, that is the question." Then he repeated it: "To be, or not to`, and asked for 8 new tokens by greedy decoding. At penalty 1.0 it wrote ` be, that is the question."`. At 1.1 it wrote ` be, I am a man of God`, and at 1.3 ` have been" and then added:`. A penalty strong enough to stop a loop will also stop a quotation.

What is established, what is not: maximization degenerates on open-ended text; pure sampling drifts; truncated sampling is better by human judgment in that paper [Holtzman]. What is not: that any one rule is best for other tasks. For code, extraction and classification, where the best answer may simply be the most likely one, greedy or low-temperature decoding is often right, and the open-ended result does not argue against it.

## 10. Constrained decoding

How do you force valid JSON from a model? Do not ask nicely and parse; mask. At each step the model produces logits for every token. A program that knows the required format computes, from the text so far, which tokens could still lead to valid output, and sets the logits of all other tokens to $-\infty$ before softmax. The probabilities of the disallowed tokens are exactly zero, and the rest renormalize. [Outlines] writes this as a boolean mask $m$ applied to the logits, $\tilde{\alpha} = m \odot \alpha$, and notes that building the mask is the expensive step if you scan the whole vocabulary on every token. Its contribution is an index: compile the regular expression or grammar into a finite-state machine, then precompute, for each state, which tokens are allowed, so each step costs a lookup. Their worked example masks a vocabulary to the tokens that keep `([0-9]*)?\.?[0-9]*` (a floating-point number) valid.

The hard part is that grammars speak in characters and models speak in tokens. A token such as `{"` spans two grammar symbols, and a token may be allowed if its text can still be extended to a full match. I wrote the simple version, with no index: at each step, test every one of the 50,257 token strings with a partial regular-expression match (the `regex` library's `partial=True`), mask the rest, and take the best allowed token.

```python
import regex
strings = [tok.decode([i]) for i in range(len(tok))]          # the text of every token in the vocabulary

def allowed_mask(pattern, text_so_far):
    """True for every token whose text can still be extended to a full match of the pattern."""
    return torch.tensor([bool(s) and "\ufffd" not in s and regex.fullmatch(pattern, text_so_far + s, partial=True) is not None for s in strings])

pattern = r'\{"answer": "(yes|no)"\}'
prompt = 'Is Paris the capital of France? Answer in JSON.\n'
ids = [tok.eos_token_id] + tok(prompt)["input_ids"]
out = ""
with torch.no_grad():
    for step in range(1, 20):
        z = model(torch.tensor([ids])).logits[0, -1].double()
        p = torch.softmax(z, -1)
        mask = allowed_mask(pattern, out)
        print(f"step {step:2}: {int(mask.sum()):5} of {len(strings)} tokens allowed, {p[mask].sum().item():6.1%} of the model's mass is on them", end="")
        nxt = int(torch.argmax(z.masked_fill(~mask, -math.inf)))   # greedy among the allowed tokens
        out += strings[nxt]; ids.append(nxt)
        print(f"   picked {strings[nxt]!r}")
        if regex.fullmatch(pattern, out): break
print("result:", out)
```

It prints eight steps and `result: {"answer": "yes"}`. Free greedy decoding on the same prompt gave `Paris is the capital of France.` and more of the same, so the model alone would not have produced JSON.

![[diagram: 02-constrained-steps | Eight steps of constrained decoding on GPT-2 small. In the first three steps the model put under half a percent of its probability on the tokens the pattern allowed.]]

Two things show in the output. First, how hard the mask works: at step 1 only 2 tokens were allowed and they held 0.0% of the model's mass. The format was imposed on a model that did not want it. At step 6, `yes` or `no` and their prefixes held 10.5% and the model picked among them. When the allowed mass is tiny, the mask overrides the model, and the content chosen inside the format is the model's weakest guess. A larger or instruction-tuned model would put more mass on the allowed tokens. Second, token boundaries: GPT-2's own tokenizer encodes the final text as 6 tokens, `{"` `answer` `":` ` "` `yes` `"}`. The mask let the model reach it as 8, `{` then `"`, and `"` then `}`. A mask that allows every token consistent with the text admits tokenizations the model rarely saw. Libraries must decide how to handle that. This is my experiment, on a small model, and measures a mechanism, not the quality of production systems.

Two limits to keep. A constraint guarantees syntax, not truth: `{"answer": "yes"}` is valid JSON whatever Paris is. And validate anyway, because truncation by a maximum length can cut a constrained output mid-structure.

## 11. Decoding is not part of the model

The table is the model. Everything in sections 7 to 10 is a choice made afterward by the program that calls it. The same weights give a deterministic answer under greedy decoding and a different answer on each call under sampling. When two systems disagree on a prompt, ask first whether they share decoding settings. This matters when you read a result. A claim like "the model scored 70%" is incomplete without the prompt format, the number of examples in the prefix, the decoding rule and the temperature. Each one changes the table or the way it is read. [GPT3] reports its results separately for zero-shot, one-shot and few-shot settings, and the same weights score differently under each.

### Temperature 0 is not determinism

You set `temperature=0` and still get different outputs. Three things are at work.

1. **Ties.** Greedy takes the argmax. If two tokens have the same logit, which one wins depends on the implementation. Exact ties are rare, but near-ties are not: on a 1,023-token Python-documentation passage, 2 positions had a gap under 0.001 between the best two logits and 13 had a gap under 0.01 (my measurement, GPT-2 small, teacher-forced real text).
2. **Floating-point addition is not associative.** $(a+b)+c$ can differ from $a+(b+c)$ in the last bits. In Python, `(0.1 + 0.2) + 0.3` is `0.6000000000000001` and `0.1 + (0.2 + 0.3)` is `0.6`. I summed the same 100,000 float32 numbers in four orders and got four different sums, from −90.8251 to −90.8242. A matrix multiplication adds thousands of terms; a different summation order gives a different last digit.
3. **The order of summation changes with the batch.** [Nondeterminism] argues that the usual explanation, concurrent threads finishing in random order, is mostly wrong: the forward pass of a model has few operations that depend on thread timing, and the same kernel on the same input gives the same bits run after run. What varies is the batch. Kernels choose different reduction orders for different batch sizes, and a server's batch size depends on its load at that moment, which from the user's side is random. So a request's result depends on other users' traffic. Their experiment: 1,000 completions at temperature 0 of one prompt on Qwen3-235B-A22B-Instruct-2507, 1,000 tokens each, gave 80 unique completions; the first 102 tokens were identical and the first divergence was at token 103, where 992 completions wrote "Queens, New York" and 8 wrote "New York City". With their batch-invariant kernels, all 1,000 were identical. The fix has a price: in a separate test, with Qwen-3-8B on one GPU, 1,000 requests took 26 seconds with default vLLM, 55 seconds with unoptimized deterministic kernels, and 42 seconds after an attention kernel was improved (a vendor's own report of September 2025).

I saw the same ingredients on a CPU with GPT-2 small. The same prompt's logits, computed alone and as one row of a batch of 8, differed by up to 0.000107. And running greedy decoding for 60 new tokens in float32 and in bfloat16 gave different texts. Counting new tokens from 0, the first difference was at index 1 for `The cat sat on the`, 9 for `In the beginning` and 11 for `Once upon a time`; `The meaning of life is` did not diverge in 60 tokens. A tiny numeric difference flips an argmax at a near-tie, and every later token then conditions on a different prefix. The code is `code/l02_nondeterminism.py`; these are my CPU runs, not a model of any provider.

```python
x = np.random.default_rng(0).standard_normal(100_000).astype(np.float32)
sums = {float(x.sum()), float(np.sort(x).sum()), float(x[::-1].sum()), float(x.reshape(-1, 100).sum(1).sum())}
print(len(sums), "different float32 sums of the same 100,000 numbers:", sorted(sums))
cat = enc("The cat sat on the")
with torch.no_grad():
    alone = model(cat).logits[0, -1]
    batch = model(cat.repeat(8, 1)).logits[3, -1]
print("max |logit difference|, alone vs row 3 of a batch of 8:", (alone - batch).abs().max().item())
```

The block prints `4 different float32 sums...` and a difference of order $10^{-4}$. So do not promise determinism from `temperature=0`. For reproducible tests, cache outputs or use a scripted model.

### The model chooses when to stop

The end-of-text token is part of the vocabulary and takes part in the table like any other token. In one of my sampled runs GPT-2 emitted it by itself in the middle of a sentence, and the output ended there. The run is the code below: prefix `The cat sat on the`, 25 sampled tokens at $T=1$, generator seed 1. Stopping is predicted, not special. A serving system still needs its own stop conditions, such as a maximum length, because a model can also fail to stop.

```python
@torch.no_grad()
def sample_text(prefix, n, seed):
    g = torch.Generator().manual_seed(seed)
    x = [tok.eos_token_id] + tok(prefix)["input_ids"]
    for _ in range(n):
        x.append(int(torch.multinomial(next_probs(x), 1, generator=g)))
    return tok.decode(x[1:])

print(repr(sample_text("The cat sat on the", 25, 1)))       # ends: ...approaching sea.<|endoftext|>Next
```

## 12. The prefix is the task, and the table is a scoring tool

One model, one table, many tasks. The prefix decides which. [T5] frames every problem as text in, text out. To translate, you feed `translate English to German: That is good.` and read the continuation `Das ist gut.` The same objective, maximum likelihood on the next token, trains the model whatever the task [T5]. [GPT3] writes a task and a few examples into the prefix and uses the model with no weight changes: "without any gradient updates or fine-tuning". This is **in-context learning**.

The effect, measured on GPT-2 small. I asked for the capital of France two ways, each with the start token in front, and looked at the ` Paris` token. The exact prompts, with `\n` for a newline:

| Prompt | P(` Paris`) | Rank | Top token |
|---|---:|---:|---|
| `Q: What is the capital of France?\nA:` | 2.4% | 5 | ` The` 33.3% |
| `Q: What is the capital of Italy?\nA: Rome\nQ: What is the capital of France?\nA:` | 36.1% | 1 | ` Paris` 36.1% |

```python
def paris(text):
    pq = first_probs(text); t = tok.encode(" Paris")[0]
    return round(pq[t].item(), 4), int((pq > pq[t]).sum()) + 1       # probability and rank

q = "Q: What is the capital of France?\nA:"
print(paris(q))                                                    # (0.0244, 5)
print(paris("Q: What is the capital of Italy?\nA: Rome\n" + q))    # (0.3608, 1)
```

With a blank line between the two question pairs the probability became 38.7%. One example moved the probability 15-fold and nothing in the weights changed. It showed the model that an answer is a single city name right after `A:`, so the mass moved from sentence starters (` The`, ` It`, ` In`) to city names. But this is not rule learning. The same table gave ` Rome`, the answer from the example, 4.8%, fourth place. The example both clarified the format and invited a copy of its answer. The sources opened here say that in-context learning works [GPT3]. They do not say the model has extracted a rule from the example. A copy of surface form and a learned rule can look the same in the top token and differ in the tail.

You can also use the table without generating anything. For multiple-choice tests, [GPT3] gives the model the question, then compares the likelihood of each candidate answer, usually normalized per token so that longer answers are not unfairly punished. A word the tokenizer splits has the product of several probabilities: ` Paris` is one token in this vocabulary and ` Ouagadougou` is five (`42201, 363, 324, 20805, 280`), so likelihood favors words that cost fewer tokens, other things equal. The normalization is itself a choice that can change which answer wins, and lecture 8 returns to what such scores do and do not show.

Last, the cost of the table. The softmax runs over the whole vocabulary at every position. For a training batch of 8 sequences of 1,024 tokens with $V = 50{,}257$, the logits tensor has $8 \times 1{,}024 \times 50{,}257 = 411{,}705{,}344$ entries: 1.65 GB in 32-bit floats, for one intermediate result. With a 128,000-token vocabulary like Llama 3's [Llama3] at the same batch shape, it is 4.19 GB. Real training code does not hold it whole. The Liger kernels, for example, compute the output projection and the loss in chunks and write the gradient in place, which their authors report cuts memory sharply; they cite a 256K-vocabulary model with batch 8 and length 4,096 whose bfloat16 logits alone would be 16.8 GB [Liger]. The training course covers the memory budget.

## Worked example

The sentence is `The cat sat on the mat.` with the end-of-text start marker in front, run through GPT-2 small. Every probability below came from code (`code/l02_core.py`).

**Step 1. Score each token.** For each position, take the probability the model gave to the true next token.

| Token | Probability | Loss $-\ln p$ | Rank in the table |
|---|---|---|---:|
| `The` | 3.77% | 3.28 | 2 |
| ` cat` | 0.01% | 9.22 | 1,756 |
| ` sat` | 0.11% | 6.84 | 102 |
| ` on` | 22.5% | 1.49 | 1 |
| ` the` | 41.9% | 0.87 | 1 |
| ` mat` | 0.31% | 5.76 | 42 |
| `.` | 5.55% | 2.89 | 6 |

**Step 2. Add and average.** The losses sum to 30.36 nats. There are 7 tokens, so the mean loss is $30.36 / 7 = 4.34$ nats.

**Step 3. Perplexity.** $e^{4.34} = 76.5$. At each step the model was about as unsure as if it were choosing among 76 equally likely tokens, out of 50,257.

**Step 4. Probability of the whole sentence.** $e^{-30.36} = 6.5 \times 10^{-14}$. Matches the product of the seven probabilities.

**Step 5. Compare with the baseline and the units.** A uniform guess costs 10.82 per token. The model's 4.34 is much better, but far from perfect. It was strongly surprised by ` cat` after a bare `The`, and by ` mat`: its top guess there was ` floor` at 8.7%. In bits, the total is $30.36 / \ln 2 = 43.80$, over 23 bytes: 1.90 bits per byte.

**Step 6. The gradient of the ` mat` step.** At that position the gradient on the ` mat` logit is $p - 1 = -0.9969$ and on the ` floor` logit it is $+0.0866$; the 50,257 entries sum to zero.

![[diagram: 02-token-loss | Loss for each token of one sentence. The two tokens that surprised GPT-2 most were "cat" and "sat".]]

Here is the code for the table and the sums:

```python
sent = [tok.eos_token_id] + tok("The cat sat on the mat.")["input_ids"]
with torch.no_grad():
    lp = torch.log_softmax(model(torch.tensor([sent])).logits[0].double(), -1)
tot = 0
for t in range(1, len(sent)):
    l = -lp[t - 1, sent[t]].item(); tot += l
    rank = int((lp[t - 1] > lp[t - 1, sent[t]]).sum()) + 1
    print(repr(tok.decode(sent[t])), f"p={math.exp(-l):.4%}", f"loss={l:.2f}", "rank", rank)
n = len(sent) - 1
print("sum", round(tot, 2), "mean", round(tot / n, 2), "ppl", round(math.exp(tot / n), 1), "P(seq)", f"{math.exp(-tot):.2e}", "bits/byte", round(tot / math.log(2) / len("The cat sat on the mat.".encode()), 2))
```

## Limits and open questions

**Decoding rules.** Established: maximization degenerates on open-ended text, pure sampling drifts, and truncated sampling does better by the human judgment in [Holtzman]. Not established by these sources: that one rule is best for other tasks. The min-p results are the authors' on their chosen benchmarks, with the support of several frameworks adopting it; I showed what the rule keeps, not that it is better. The repetition penalty's value of about 1.2 comes from one model and one setting [CTRL], and my quotation test shows it has a cost.

**Constrained decoding.** I implemented the mask without an index, on a small model. A mask guarantees syntax. How much it costs in answer quality when the model's own mass on the allowed tokens is tiny, and how libraries should treat non-canonical tokenizations, are questions this lecture shows but does not measure.

**Nondeterminism.** The batch-invariance account and the 1,000-completion numbers are one vendor's report on one model, as of September 2025 [Nondeterminism]. My CPU runs show the ingredients on a small model; they do not describe any provider's service.

**Exposure bias.** Measured on recurrent networks in 2016 [Ranzato]. Its size for current models is open.

**A probability is not a truth value.** GPT-2 small, given `The capital of France is`, ranks ` Paris` 93rd, at 0.16%. Its top guess is ` now`. That model is small, and a larger one would do better. But the point holds at any size: the table says what text like this tends to be followed by in the training data, as the model has fit it. The GPT-2 card says it directly: models like this "do not distinguish fact from fiction" [GPT2Card]. Lecture 8 returns to whether the numbers can be trusted as confidence. One more measurement shows how brittle a single table can be: without the start marker, the same prefix gave ` Paris` 3.2%, and with the marker 0.16%. A twentyfold change from one extra token at the front. I did not investigate why, so I make no claim about the cause.

**What the table is.** The sources opened here show that a table trained this way can be pointed at many tasks, by [T5] and by [GPT3]. They do not settle whether to describe it as autocomplete, as a compressor of its training text, or as something with richer internal structure. This lecture does not choose.

## In practice

**Pick decoding settings per task, and record them with every result.** Greedy or low temperature for extraction, classification and code; truncated sampling (top-p, or min-p where your stack offers it) for open text. Do not carry the Holtzman result over to tasks with one right answer.

**Log token log-probabilities and use them.** They give a cheap confidence signal, they score multiple-choice answers without generation (normalize by length, and say that you did), and they let you run evals without sampling noise. They are not truth: section 12 and lecture 8.

**Use constrained decoding, or an API that enforces your schema, for structured output, and validate anyway.** A maximum length can cut an output mid-structure, and a valid structure can hold a wrong value.

**Do not promise determinism from `temperature=0`.** For reproducible tests, cache outputs or use a scripted model. If you self-host and need bitwise repeatability, you need batch-invariant kernels and you will pay for them.

**Always set a maximum token count and stop sequences.** The model may never emit end-of-text.

**Treat repetition penalties as a last resort.** They break legitimate repeats: quotations, code, lists. Try lower temperature or truncated sampling first; if you use a penalty, test it on text that must repeat.

**Code-review checklist.**

- Any comparison of perplexities across different tokenizers. Use bits per byte.
- Any eval that sums log-probabilities over answers of different length without saying so.
- Any claim of a result without the prompt format, the number of examples and the decoding settings.
- Any sampling code that applies top-p to probabilities that were already truncated, or truncates before temperature, without a reason.
- A test that compares generated text exactly at `temperature=0` on a shared server.

**A number to watch:** the share of requests that end at the maximum length without an end-of-text token. A rise means the model, a template or a stop condition changed.

## Explain it back

<details><summary>Prompt: Explain to a colleague what the training loss is and why its gradient is "predicted minus actual".</summary>

A good explanation covers:

- Loss as the negative log probability of the true next token, averaged over positions; cross-entropy in nats.
- The floor: entropy of the data, plus the KL divergence from model to data, which is never negative.
- The two-line derivation: $L = -z_y + \ln\sum_j e^{z_j}$, so the derivative is $p_i - \mathbb{1}[i = y]$.
- What it means: push up the true token, push down every other by its probability; the pushes sum to zero; confident mistakes get large pushes.

</details>

<details><summary>Prompt: Explain what temperature, top-k, top-p and min-p each do to the table, and how you would choose.</summary>

A good explanation covers:

- Temperature divides the logits: lower sharpens, higher flattens, zero is greedy; it is a transform, not a decoding method.
- Top-k keeps a fixed count; top-p keeps the smallest set reaching mass $p$; min-p keeps tokens at least a fraction of the top token's probability.
- That top-k ignores the shape of the table, top-p grows with temperature, min-p tracks the top token (with the caveat that its quality results are the authors').
- The choice: greedy or low temperature for tasks with one right answer; truncated sampling for open text.

</details>

<details><summary>Prompt: Explain why the same prompt at temperature 0 can give different answers from an API.</summary>

A good explanation covers:

- Greedy takes the argmax, so any change in the last digits of the logits can flip a near-tie.
- Floating-point addition is not associative, so a different order of summation gives different last digits.
- The order depends on batch size, which depends on server load, so a request's result depends on other traffic; the forward pass itself is repeatable when the batch is the same.
- That after a flip every later token conditions on a different prefix, so texts diverge.
- What to do: do not rely on determinism; cache outputs; batch-invariant kernels exist at a cost.

</details>

<details><summary>Prompt: Explain how constrained decoding guarantees valid JSON, and what it cannot guarantee.</summary>

A good explanation covers:

- A mask over the vocabulary at each step: tokens that cannot continue a valid output get logit $-\infty$.
- Grammars are in characters and models in tokens, so a token is allowed if its text can still lead to a match; an index precomputed from a finite-state machine makes this a lookup.
- Syntax is guaranteed; truth is not, and a tiny allowed mass means the mask is overriding the model.
- Non-canonical tokenizations and length truncation are real edge cases, so validate anyway.

</details>

## Interview questions

<details><summary>Question: Implement a numerically stable log-softmax and explain why you subtract the max.</summary>

**Model answer.** Softmax is $e^{z_i}/\sum_j e^{z_j}$. Adding a constant to every logit cancels, so subtract the maximum: the largest exponent becomes $e^0 = 1$ and nothing overflows. For the log, use $\log p_i = z_i - \text{logsumexp}(z)$, computed as `z - z.max()` then `z - log(sum(exp(z)))`. Training needs only the log of the true token's probability, so the probability itself is never formed. For GPT-2 on the cat prefix the log-sum-exp was −78.85 and the ` floor` logit −81.29, giving $\ln p \approx -2.45$.

**Weak answer.** "Subtract the max to make the numbers smaller." It does not say why the answer is unchanged (the constant cancels), and it misses that log-sum-exp avoids both overflow and the underflow of tiny probabilities.

**Follow-up: Why not compute softmax, then take the log?** A probability of $10^{-40}$ underflows in 16- and 32-bit floats, and the log of zero is −∞. The log-sum-exp form stays finite.

</details>

<details><summary>Question: Derive the gradient of the softmax cross-entropy loss with respect to the logits.</summary>

**Model answer.** For true token $y$, $L = -\ln p_y = -z_y + \ln\sum_j e^{z_j}$. The derivative of the first term with respect to $z_i$ is $-\mathbb{1}[i=y]$. The derivative of the second is $e^{z_i}/\sum_j e^{z_j} = p_i$. So $\partial L/\partial z_i = p_i - \mathbb{1}[i=y]$: predicted probabilities minus the one-hot truth. It sums to zero, pushes the true logit up by $1 - p_y$, and pushes each other logit down by its probability. I checked it against autograd on GPT-2: $-0.9969$ on the true token, $+0.0866$ on ` floor`.

**Weak answer.** Writing the softmax Jacobian and multiplying through, and getting lost. It works but hides that the log cancels the exponential: the derivation is two lines if you expand $\ln p_y$ first.

**Follow-up: What is the gradient for the mean over $n$ positions in a batch?** Each position's vector divided by $n$, then carried back through the output matrix and the rest of the network by the chain rule.

</details>

<details><summary>Question: Define perplexity. Why can't you compare it across models with different tokenizers, and what do you use instead?</summary>

**Model answer.** Perplexity is $e^{\text{mean loss}}$ with the loss in nats per token, the number of equally likely choices the model is as unsure among. The loss is per token, and tokenizers cut text into different numbers of tokens, so a tokenizer with bigger tokens makes each token harder to predict. For `The cat sat on the mat.` the total was 30.36 nats, perplexity 76.5 over 7 tokens; the same total over 23 pieces would be perplexity 3.74, with identical model quality. Use bits per byte: total loss in bits divided by the bytes of text, here 1.90. Or compare only models that share a tokenizer.

**Weak answer.** "Lower perplexity is always the better model." That is true only for one fixed tokenizer and test set.

**Follow-up: What is the lowest loss a model can reach?** The entropy of the data; the KL term cannot be negative. Real text has a floor well above zero.

</details>

<details><summary>Question: Temperature, top-k, top-p, min-p: what does each do to the distribution, and when do you pick each?</summary>

**Model answer.** Temperature divides the logits before softmax: below 1 sharpens, above 1 flattens, approaching 0 is greedy. It is a transform every sampling rule can use. The other three are truncations: they keep a set of tokens and renormalize. Top-k keeps a fixed number. Top-p keeps the smallest set whose mass reaches $p$, so it adapts to the table: one token for a famous quotation, 769 for the cat prefix at $T=1$. Min-p keeps tokens with probability at least $p_{\text{base}}$ times the top token's, so it is strict when the model is confident and loose when it is not: 18 tokens for the cat prefix against top-p's 769. For extraction and code use greedy or low temperature. For open text use truncated sampling, and prefer min-p or a lower temperature when you must raise the temperature, because top-p grows into the tail as the table flattens (7,687 tokens at $T=1.5$).

**Weak answer.** "Top-p and temperature both control randomness, so they are the same." One reshapes the table, the other cuts it, and they interact.

**Follow-up: What does the `+ 1` in a top-p implementation do?** `cumsum < p` counts the tokens strictly before the line, so adding one includes the token that crosses it and guarantees a non-empty set.

</details>

<details><summary>Question: Why do greedy decoding and beam search degenerate on open-ended text, and where is beam search still right?</summary>

**Model answer.** Maximizing probability picks generic, repetitive text, because the probability of a repeated phrase rises with each repetition: after one `I don't know.` GPT-2 gave ` I` 0.295, after eight 0.784. [Holtzman] measured it: human text had perplexity 12.38, greedy 1.50 with 73.66% repetition. Beam search keeps $k$ hypotheses and scores them by summed log-probability with a length penalty; it finds a more probable sequence than greedy (−26.52 against −41.98 over 30 tokens in my run) and a more repetitive one (repeated trigram share 0.84 against 0.52). It is right where there is one correct output to search for: translation, speech recognition, captioning.

**Weak answer.** "Beam search gives better quality because it finds the most probable sentence." It confuses probability with quality, which is the finding.

**Follow-up: Why a length penalty?** Every added token multiplies in a probability below 1, so raw sums favor short hypotheses. Dividing by a power of the length, as in [GNMT], corrects that.

</details>

<details><summary>Question: A model repeats itself in production. What knobs do you have, and what do they break?</summary>

**Model answer.** First check you are not using greedy or beam search on open-ended text. Then a lower temperature with truncated sampling. Then a repetition penalty (the CTRL formula divides the logits of already-seen tokens by $\theta$; about 1.2 with greedy decoding) or `no_repeat_ngram_size`. They break text that must repeat. In my test a penalty of 1.1 turned a quotation of the model's own earlier line into different words (` be, I am a man of God` instead of ` be, that is the question."`), and a 3-gram ban produced stray punctuation. They also count prompt tokens. If the task needs repeats (code, lists, quotes), test the penalty on such text.

**Weak answer.** "Turn the repetition penalty up until it stops." It trades one failure for another and is blind to legitimate repeats.

**Follow-up: Why does the loop form?** Positive feedback: each repetition raises the probability of the next one, and greedy takes the top token every time.

</details>

<details><summary>Question: You set `temperature=0` and still get different outputs. Why, and how do you force valid JSON?</summary>

**Model answer.** Greedy takes the argmax, so anything that changes the last digits of the logits can flip a near-tie, and then the rest of the text changes. Floating-point addition is not associative, so the order of summation matters, and that order depends on batch size, which depends on server load; so a request's output depends on other traffic [Nondeterminism]. One report: 1,000 completions at temperature 0 gave 80 distinct texts, diverging at token 103, and became identical with batch-invariant kernels. Do not promise determinism; cache outputs for tests. For JSON, use constrained decoding: at each step mask the logits of tokens that cannot continue a valid output (the mask comes from a regular expression or grammar compiled to a finite-state machine and indexed over the vocabulary [Outlines]), or use an API that enforces a schema. It guarantees syntax, not truth, so validate.

**Weak answer.** "Temperature 0 is deterministic, so it must be a bug in the API" or "Ask the model to output JSON and retry on a parse error." The first ignores numerics; the second costs retries and offers no guarantee.

**Follow-up: What goes wrong with tokens in a mask?** Grammars are in characters, and a token can span grammar symbols, so the mask allows a token if its text can still extend to a match. It can admit a tokenization the model rarely saw: in my run it wrote `{` `"` where GPT-2's tokenizer writes `{"`.

</details>

## Check yourself

<details><summary>What does the loss of a single token measure?</summary>It measures how surprised the model was by the token that actually came next: $-\ln$ of the probability it gave to that token. A probability of 1 costs nothing. A small probability costs a lot. Averaged over a text, it is the cross-entropy.</details>

<details><summary>What is the gradient of the cross-entropy loss with respect to the logits, and what does it say?</summary>It is the predicted probabilities minus the one-hot truth, $p_i - \mathbb{1}[i=y]$. The true token's logit is pushed up by $1 - p_y$, every other logit is pushed down by its own probability, and the entries sum to zero.</details>

<details><summary>Why is the probability of a seven-token sentence so small, and what should you compare instead?</summary>The sentence probability is a product of seven numbers, each below 1, so it shrinks with length. It says little about quality. To compare texts of different length, compare the average loss per token, or the perplexity; to compare across tokenizers, bits per byte.</details>

<details><summary>What does lowering the temperature from 1 to 0.5 do to the table, and why does top-p keep thousands of tokens at 1.5?</summary>It divides every logit by 0.5, which sharpens the table: the top token went from 8.7% to 33% and the top-p 0.9 set fell from 769 tokens to 9. At 1.5 the table flattens and the 90% set grows to 7,687 tokens, because the cutoff is a mass, so it follows the table into the tail.</details>

<details><summary>Translation, summarizing and question answering use the same weights. What changes between them?</summary>Only the prefix. The text in front of the continuation tells the model which kind of continuation is likely. [T5] writes the task as a prefix, and [GPT3] writes the task and a few examples into the prefix, with no weight updates.</details>

## References
