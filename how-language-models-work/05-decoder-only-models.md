---
format: 2
course: how-language-models-work
order: 5
slug: decoder-only-models
title: Decoder-only models
promise: Explain what the causal mask guarantees, why a decoder-only model trains on every position at once but generates one token per pass, and how it differs from encoder-only and encoder-decoder models, so you can choose among them.
visibility: public
video: false
minutes: 45
objectives:
  - Test a model for leaks from later tokens to earlier positions, and say what a pass or a fail means for a decoder and for an encoder.
  - Explain why training handles every position in one pass while generation needs one pass per token, and what a key-value cache does and what invalidates it.
  - Set padding side and position ids for batched generation, and predict what goes wrong when they disagree.
  - Compare decoder-only, encoder-only and encoder-decoder models by mask, objective and use, and choose one for classification, embeddings, translation and chat.
  - Describe BERT's masked-language-model recipe, say why such a model cannot write left to right, and say what is established, and what is not, about why decoder-only models dominate.
prerequisites: [next-token-prediction, one-transformer-block, attention-position-context-limits]
sources:
  - { id: Transformer, title: "Attention Is All You Need (arXiv v7)", url: "https://arxiv.org/abs/1706.03762", used_for: "section 3.2.3 (masking in the decoder to keep the auto-regressive property)" }
  - { id: GPT3, title: "Language Models are Few-Shot Learners (arXiv v4)", url: "https://arxiv.org/abs/2005.14165", used_for: "abstract and section 2.1 (autoregressive model, alternating dense and locally banded sparse attention)" }
  - { id: Llama3, title: "The Llama 3 Herd of Models (arXiv 2407.21783)", url: "https://arxiv.org/abs/2407.21783", used_for: "section 3.2 (dense Transformer, 8 key-value heads, attention mask between documents in a sequence)" }
  - { id: BERT, title: "BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding (Devlin et al., arXiv 1810.04805v2)", url: "https://arxiv.org/abs/1810.04805", used_for: "section 3.1 and appendix C.2 (masked LM, 15 percent, the 80/10/10 rule), section 3 (sizes, fine-tuning), section 5.1 and Table 5 (left-to-right against masked LM)" }
  - { id: T5, title: "Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer (arXiv 1910.10683)", url: "https://arxiv.org/abs/1910.10683", used_for: "sections 3.2.1-3.2.2 (masks, three model structures, parameters and cost, resemblance of the prefix LM to BERT) and Table 2" }
  - { id: Wang2022, title: "What Language Model Architecture and Pretraining Objective Work Best for Zero-Shot Generalization? (arXiv 2204.05832v1)", url: "https://arxiv.org/abs/2204.05832", used_for: "abstract (three architectures, two objectives, over 5 billion parameters, 170 billion tokens, adaptation between them)" }
  - { id: Reversal, title: "The Reversal Curse: LLMs trained on \"A is B\" fail to learn \"B is A\" (ICLR 2024)", url: "https://arxiv.org/abs/2309.12288", used_for: "abstract (a direction-dependent failure of generalization; it does not occur when A is B is in the context)" }
  - { id: GPT2Card, title: "GPT-2 model card (openai-community/gpt2)", url: "https://huggingface.co/openai-community/gpt2", used_for: "targets are the input shifted one token; mask so that position i uses only positions up to i; the model I ran" }
  - { id: ScalingLaws, title: "Scaling Laws for Neural Language Models (arXiv 2001.08361)", url: "https://arxiv.org/abs/2001.08361", used_for: "section 2 (forward-pass cost of about 2N operations per token)" }
  - { id: LostMiddle, title: "Lost in the Middle: How Language Models Use Long Contexts (arXiv 2307.03172v3)", url: "https://arxiv.org/abs/2307.03172", used_for: "section 4.2 (query-aware contextualization in decoder-only models)" }
  - { id: E5Mistral, title: "Improving Text Embeddings with Large Language Models (Wang et al., arXiv 2401.00368)", url: "https://arxiv.org/abs/2401.00368", used_for: "section on the method (an end-of-sequence token appended, the last-layer vector taken as the embedding, contrastive loss)" }
  - { id: LLM2Vec, title: "LLM2Vec: Large Language Models Are Secretly Powerful Text Encoders (BehnamGhader et al., arXiv 2404.05961v2, COLM 2024)", url: "https://arxiv.org/abs/2404.05961", used_for: "introduction, section 2.1 (bidirectional attention, masked next token prediction) and the pooling results of section 3.2" }
  - { id: FIM, title: "Efficient Training of Language Models to Fill in the Middle (Bavarian et al., arXiv 2207.14255v1)", url: "https://arxiv.org/abs/2207.14255", used_for: "section 3.1 (SPM mode: appending to the prefix does not invalidate cached keys and values of the suffix)" }
checked: 2026-11-25
---

## In brief

Picture a student reading with a card laid over the page. The card hides everything to the right of the word being read. At each word the student must guess the next word, then slides the card along to check. Give the student a whole book and one such card for every word, and all the guesses can be made at once, because every guess has its own card and the answer is always underneath it. That is how a **decoder-only** model is trained: it reads a huge amount of text, and at every position it guesses the next token without being able to see it.

Writing is different. When the model writes, there is no book. A new word exists only after it has been chosen, and the next guess needs it. So the model writes one token per pass, slowly, even though it learned fast. The chain of tokens is serial. Tricks exist that spend extra compute to shorten the chain, but a single answer still cannot be spread over many machines token by token.

This one idea explains why a model that only ever looks backward can learn from any text with no labels, and why the same model, unchanged, can then generate by feeding its own output back in. It also marks the limits. A decoder-only model reads each token knowing only what came before it. Other designs let every token see the whole input: an **encoder-only** model such as BERT, which cannot write left to right but reads text in both directions, and an **encoder-decoder** model such as T5, which does both jobs with two stacks.

The analogy breaks in one place. The card in a real model is not a card, and no student slides it. It is a fixed arithmetic rule inside the attention step that makes hidden positions count for exactly zero. The model cannot peek, even by accident, and you can test that it does not.

## 1. From the 2017 decoder to decoder-only

The name comes from the original design. The 2017 Transformer had an encoder that read the input and a decoder that wrote the output, with the decoder's attention masked so that it stayed auto-regressive, meaning each output depends only on earlier outputs [Transformer]. A decoder-only model keeps the decoder half, drops the encoder, and drops the attention that connected the two. The input is no longer a separate thing. It is simply the beginning of the sequence the model continues.

GPT-3 describes itself as an autoregressive language model, and Llama 3 as a standard dense Transformer [GPT3, Llama3]. A chat assistant is such a model, plus a prompt format and further training. A decoder-only model is the block of lecture 3, stacked, with one rule added to its attention: **causal** means position $i$ may read positions $1$ to $i$ and nothing later.

Lecture 3 builds that mask and explains why it is added to the scores before the softmax. In short: a score of minus infinity becomes a weight of exactly zero and the rest of the row is renormalized, while zeroing weights after the softmax would leave rows that no longer sum to one. This lecture starts from what the rule guarantees and builds on it: how training and generation use it, what the cache does, what padding does to it, and how the other families use different masks.

## 2. What the mask guarantees, and how to test it

If position $i$ cannot read later tokens, then changing a later token cannot change position $i$'s output. That is the property everything else depends on, and it is testable. I ran GPT-2 small [GPT2Card] on the start token followed by `The cat sat on the mat.`, 8 tokens in all, and read back the attention weights of all 144 heads. The largest weight anywhere above the diagonal was 0.0. Then I replaced the last two tokens (` mat` and `.` became ` rug` and ` dog`) and compared the logits at every position.

```python
import torch
from transformers import GPT2LMHeadModel, GPT2TokenizerFast
tok = GPT2TokenizerFast.from_pretrained("gpt2")
model = GPT2LMHeadModel.from_pretrained("gpt2", attn_implementation="eager").eval()
torch.set_grad_enabled(False)                                   # inference only, for every block of this lecture
E = tok.eos_token_id
ids = [E] + tok("The cat sat on the mat.").input_ids           # 8 tokens: start token + 7
x = torch.tensor([ids])
out = model(x, output_attentions=True)
A = torch.stack(out.attentions)[:, 0]                           # 12 layers x 12 heads x 8 x 8
print("above diagonal:", float(A[..., torch.triu(torch.ones(8, 8, dtype=torch.bool), 1)].max()))
L = out.logits[0]
ids2 = ids[:-2] + tok(" rug").input_ids + tok(" dog").input_ids    # change the last two tokens
L2 = model(torch.tensor([ids2])).logits[0]
print("change per position:", [round(float((L - L2)[i].abs().max()), 2) for i in range(8)])
```

The output is `above diagonal: 0.0` and `change per position: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 12.06, 29.65]`. Positions 0 to 5 did not move at all. Position 6, whose own token changed, moved by 12.06, and position 7 by 29.65. This is what makes training safe: position 3's prediction cannot depend on token 4, which is the thing it is trying to predict. (I ran this with PyTorch 2.15.0 on a CPU and Transformers 5.24.0.)

The test checks more than the mask. Only attention moves information between positions. The feed-forward layers, the normalization and the output matrix each work on one position at a time. So if the logits of early positions do not move when a late token changes, nothing else in the model carries information backward either. A single extra operation that mixes positions, such as a normalization computed over the whole sequence, would break the guarantee and let training leak the answer. The test is cheap: change a late token and compare the early outputs. Run it whenever you change an architecture or a data pipeline.

A leak does not crash anything. A leaky model trains to a suspiciously low loss and then produces garbage at generation time, because at generation time the future is not there. The loss curve hides the bug, and the test finds it.

An encoder is built to fail this test. To show it, here is the same experiment on PyTorch's own `TransformerEncoder`, with random weights, one run with no mask and one with a causal mask:

```python
import torch, torch.nn as nn
torch.manual_seed(0)
d, n = 16, 8
layer = nn.TransformerEncoderLayer(d, 2, 32, dropout=0.0, batch_first=True, norm_first=True)
net = nn.TransformerEncoder(layer, 2, enable_nested_tensor=False).eval()   # an "encoder" module, random weights
for p in net.parameters():
    if p.dim() > 1: nn.init.normal_(p, std=0.5)                                # larger weights so attention is not near-uniform
xe = torch.randn(1, n, d); xe2 = xe.clone(); xe2[0, -1] = torch.randn(d)           # replace only the LAST position's input
causal = nn.Transformer.generate_square_subsequent_mask(n)
for name, mask in [("no mask (bidirectional)", None), ("causal mask", causal)]:
    diff = (net(xe, mask=mask) - net(xe2, mask=mask)).abs().amax(-1)[0]
    print(f"{name:24s} change at positions 0..7:", " ".join(f"{float(v):.1e}" for v in diff))
```

The output, on my machine, is `2.0e+01 1.1e+01 1.2e+01 1.3e+01 3.0e+00 7.8e+00 1.6e+01 1.3e+01` with no mask, and `0.0e+00` at positions 0 to 6 and `1.3e+01` at position 7 with the causal mask. Without a mask, every position changes when the last input changes, which is exactly what an encoder is for. The magnitudes are an artifact of my random weights. The pattern, zero or not zero, is the point. The module is called an encoder layer because of its history. A causal mask makes the same module behave as a decoder, which is how lecture 6's small model is built.

## 3. Training: shift by one, learn at every position

Take a text and lay it out twice: the tokens as inputs and the same tokens shifted left by one as targets. The model's output at position $i$ is scored against token $i+1$. The GPT-2 model card describes exactly this: the targets are the same sequence shifted one token to the right, and the model uses a mask so that the prediction for token $i$ only uses inputs from $1$ to $i$ [GPT2Card].

![[diagram: 05-causal-mask | The mask, and the target for each row. Row i sees columns 1 to i, and its target is token i+1.]]

Because of the mask, one forward pass over $n$ tokens gives $n$ predictions and $n$ loss terms. For `The cat sat on the mat.` with a start token there are 7 predictions in one pass. Lecture 2 checked that this equals running the model seven separate times: both gave 30.3594 nats. This is the reason decoder-only training is cheap per token: one pass buys a loss term at every position.

In code the shift is one line. If `x` holds the token ids, the inputs are `x[:-1]` and the targets are `x[1:]`. Libraries often do it inside the loss. I checked that the library loss agrees with a hand computation of the average of $-\ln p$ over the 7 targets:

```python
lp = torch.log_softmax(L.double(), -1)                       # L: the logits of the 8-token input above
manual = -sum(lp[i, ids[i + 1]].item() for i in range(7)) / 7
lib = model(x, labels=x).loss.item()
print(f"loss library {lib:.6f} manual {manual:.6f} diff {abs(lib - manual):.1e}")
```

It prints `loss library 4.337052 manual 4.337057 diff 4.4e-06`. (I ran all the blocks of this lecture in order in one session, so each block uses names the earlier ones defined. The whole script is in `diagrams/_gen/code/l05_checks.py`.)

Which positions count in the loss is a training choice, not a feature of the architecture. The mask decides what each position can read. A separate loss mask decides which positions produce a loss term. Lecture 6 takes this up, including padding, separators and prompt tokens.

## 4. Generation: one token per pass

Generation cannot use the training trick. The model needs token $t$ before it can predict token $t+1$. So it runs in two phases. **Prefill** processes the whole prompt in one pass, which can use all the parallelism. **Decode** then adds one token per pass.

The two phases are different workloads, and the reason is arithmetic. A forward pass costs about $2N$ floating-point operations per token, one multiply and one add for each of $N$ non-embedding parameters [ScalingLaws]. In prefill, all $n$ prompt tokens share one read of the weights. In decode, one new token is processed per pass, and a pass has to read all the weights again. For Llama 3 8B with 16-bit weights, $8.03 \times 10^9 \times 2$ bytes is about 16 GB read for each generated token. The ratio of arithmetic to memory traffic is called **arithmetic intensity**: floating-point operations per byte moved. At batch size 1 in 16-bit weights, decode does $2N$ operations on $2N$ bytes, about 1 operation per byte. Accelerators are built to do on the order of a hundred or more operations per byte (the serving course assumes 150), so decode at batch size 1 waits on memory, not on arithmetic. With a batch of $B$ requests, one read of the weights serves $B$ tokens, so the intensity rises roughly in proportion to $B$. That is why serving batches many users together. This is my reasoning from the counts, and the serving course (`inference-and-serving/01`, prefill and decode) develops it with measurements.

I timed the two phases on one CPU with GPT-2 small. This is one run on one machine, and the ratios will be different on yours. The point is the direction.

```python
import time, torch
from transformers import GPT2LMHeadModel
torch.manual_seed(0)
lm = GPT2LMHeadModel.from_pretrained("gpt2").eval()
rand_ids = torch.randint(0, 50257, (1, 150))             # 150 random token ids

def best_of_3(f):
    times = []
    for _ in range(3):
        t0 = time.perf_counter(); f(); times.append(time.perf_counter() - t0)
    return min(times) * 1000

score = best_of_3(lambda: lm(rand_ids))                   # one pass over 150 tokens
gen = lambda cache: best_of_3(lambda: lm.generate(rand_ids[:, :100], max_new_tokens=50, min_new_tokens=50,
                                                  do_sample=False, use_cache=cache, pad_token_id=50256))
with_cache, no_cache = gen(True), gen(False)
print(f"score 150 tokens: {score:.0f} ms ({score/150:.1f} ms/token) | generate 50 with cache: {with_cache:.0f} ms ({with_cache/50:.1f} ms/token) | without: {no_cache:.0f} ms ({no_cache/50:.1f} ms/token)")
print(f"per-token ratio generate/score, with cache: {(with_cache/50)/(score/150):.1f}; without cache over with: {no_cache/with_cache:.1f}")
```

| Measurement (one run, one CPU, best of 3 calls) | Time | Per token |
|---|---:|---:|
| Score 150 tokens in one pass | 130 ms | 0.9 ms |
| Generate 50 tokens after a 100-token prompt, with a cache | 1,157 ms | 23.1 ms |
| The same, without a cache | 3,918 ms | 78.4 ms |

Per token, generating cost 26.7 times more than scoring, even with the cache, and the cache made generation 3.4 times faster than recomputing everything. That is one run. When I ran the same code a second time inside a longer session on a busier machine, it printed 231, 2,928 and 7,809 ms, ratios of 38.0 and 2.7. The first version of this lecture recorded ratios between 20 and 50 and cache speedups between 1.6 and 4.8 on the same shared machine. So quote none of these ratios as a constant. The argument rests on the counts above. The measurement illustrates it.

![[diagram: 05-generation-timing | Scoring many tokens in one pass is far cheaper per token than generating them one by one. One run on one CPU.]]

The serial chain also sets a floor on latency. A single answer takes at least the number of tokens times the time for one pass, and hardware that processes more tokens in parallel helps the prompt, not the chain. That floor is not absolute. **Speculative decoding** uses spare compute to shorten the chain: a small model drafts several tokens and the large model checks them in one pass, with the output distribution unchanged. The serving course teaches it (`inference-and-serving/06`). So the careful statement is: the chain is serial, and the tricks that shorten it trade extra compute for lower latency.

## 5. The KV cache, and what invalidates it

The causal mask makes one more optimization valid. In a decode step, the new token's query must be compared with the keys of all earlier tokens, and its output mixes their values. Position $i$'s keys and values depend only on tokens $1$ to $i$, so they never change once computed. A **key-value cache** stores them. A decode step then projects only the new token into a query, a key and a value, appends the key and value to the cache, and attends over the stored entries. The worked example below does one such step by hand and shows it equals the last row of a full pass.

The cache is an optimization and must not change the answer. I checked it on GPT-2 small: the logits for the last position of the 8-token input, computed with a cache built from the first 7 tokens, differed from the full computation by at most $1.4 \times 10^{-4}$. That is floating-point noise at logits between −132 and −94.

```python
past = model(x[:, :7], use_cache=True).past_key_values       # prefill with 7 tokens, keep keys and values
print("cache:", float((model(x[:, 7:], past_key_values=past).logits[0, -1] - L[-1]).abs().max()))
```

The same property that makes the cache valid limits it. If you change token $k$, every position from $k$ onward changes, which is what the logits in section 2 showed. A cache built for the old text is valid only up to the edit, and everything after it must be recomputed. This follows from the mask. It is a practical reason to put the stable parts of a prompt first and the changing parts last, so that systems that reuse a cached prefix can reuse more of it. The sources opened here give the property, not any system's pricing or caching rules.

The same reasoning shapes data formats. The fill-in-the-middle paper offers a second prompt order, suffix first, whose stated motivation is caching: with it, appending tokens to the prefix does not invalidate the keys and values computed for the suffix [FIM]. The cache size and how real systems store it are taught in `inference-and-serving/02`.

## 6. Padding, positions and batching

Batches hold sequences of different lengths, so the shorter ones are padded. I tested GPT-2 small on the 8-token input with five padding tokens added on the right, then on the left.

```python
xl, m = torch.tensor([[E] * 5 + ids]), torch.tensor([[0] * 5 + [1] * 8])
print("left pad:", float((model(xl, attention_mask=m).logits[0, 5:] - L).abs().max()))
pos = torch.tensor([[0] * 5 + list(range(8))])
print("left pad, fixed positions:", float((model(xl, attention_mask=m, position_ids=pos).logits[0, 5:] - L).abs().max()))
xr, mr = torch.tensor([ids + [E] * 5]), torch.tensor([[1] * 8 + [0] * 5])
print("right pad:", float((model(xr, attention_mask=mr).logits[0, :8] - L).abs().max()))
```

With right padding, the logits at the 8 real positions matched the unpadded run to $7 \times 10^{-5}$. A causal model cannot read later positions, so padding on the right cannot touch the real tokens. Padding on the left is different. With a padding mask but the default position numbers, the real tokens sit at positions 5 to 12 instead of 0 to 7, and the logits differed by up to 61.3. When I also passed position ids that start at 0 at the first real token, the difference fell back to $7 \times 10^{-5}$. Position matters, as lecture 4 said.

Why does anyone pad on the left, then? For generation the next token is read from the last position of each sequence. With right padding, the last positions of the shorter sequences are padding, and the new tokens would be appended after them. With left padding every sequence ends on a real token. The price is that position ids must be computed from the attention mask so that each sequence starts at 0. This reasoning follows from the experiment; check what your framework does by default.

The left-padding error raised no exception. The program ran, returned logits, and only the numbers were wrong. Nothing in the mask or the position code complains when the two disagree. Test it the way I did: pad a sequence, run it, and compare with the unpadded run.

## 7. Three masks, four designs

The causal mask is one of three patterns that [T5] compares. In an **encoder-decoder** design, the encoder uses a fully visible mask, so every position sees every other. The decoder uses a causal mask and also attends to the encoder's output through cross-attention. A **prefix language model** makes the prompt part fully visible and the rest causal. T5 describes the prefix LM as similar to an encoder-decoder model with parameters shared across the two parts and with the cross-attention replaced by full attention over input and target. The same paper notes that a prefix LM closely resembles BERT for classification tasks [T5].

![[diagram: 05-three-masks | The three mask patterns that T5 compares. Dark cells may attend.]]

A fourth design is the **encoder-only** model, which has only the fully visible mask. It has no decoder, so it does not generate text. It reads text and produces a vector for every token. The next section covers it. The diagram shows the three families, and the table below adds the prefix LM.

![[diagram: 05-families | Three model families by mask, training objective and use.]]

| Design | Mask | Trained by | Natural use | Examples |
|---|---|---|---|---|
| Decoder-only | causal | predicting the next token at every position | generation, chat, code, anything phrased as text to continue | GPT-3, Llama 3 |
| Encoder-only | fully visible | filling masked tokens (about 15 percent of positions) | classification, tagging, embeddings | BERT |
| Encoder-decoder | encoder fully visible, decoder causal | rebuilding removed spans of text | translation, summarization, input-to-output tasks | T5 |
| Prefix LM | prompt visible, the rest causal | next token on the continuation | a decoder-only model with a fully read prompt | studied in T5 |

T5 also measured the cost. Let $P$ be the parameters of a 12-layer stack and $M$ the compute to process one input-target pair. An encoder-decoder with 12 layers in each half has about $2P$ parameters and cost $M$, because the encoder runs only on the input and the decoder only on the output. A decoder-only stack of 12 layers has $P$ parameters and the same cost $M$, because its layers run over both. So the two cannot be matched on parameters and compute at once. Table 2 of the paper, with a denoising objective in a fixed setup:

| Architecture | Parameters | Cost | GLUE | SQuAD | SuperGLUE |
|---|---:|---:|---:|---:|---:|
| Encoder-decoder | 2P | M | 83.28 | 80.88 | 71.36 |
| Encoder-decoder, shared | P | M | 82.81 | 80.63 | 70.73 |
| Language model (decoder-only) | P | M | 74.70 | 61.14 | 55.02 |
| Prefix LM | P | M | 81.82 | 78.94 | 68.11 |

With a plain language-model objective instead, the same table has 79.56 for the encoder-decoder, 73.78 for the decoder-only model and 79.68 for the prefix LM on GLUE [T5]. The decoder-only model is behind in this setup, and the prefix LM, which differs only in its mask over the prompt, closes most of the gap. The authors call these comparisons approximate.

Read this table together with a second study before drawing a conclusion. Wang et al. trained models of over 5 billion parameters on more than 170 billion tokens, in three architectures and two objectives. They found that causal decoder-only models trained with an autoregressive objective had the strongest zero-shot generalization after purely unsupervised pretraining, and that models with non-causal visibility on their input, trained with masked language modeling and then fine-tuned on many tasks, performed best of all the combinations. They also found that a model pretrained one way could be adapted to the other [Wang2022]. So whether decoder-only is "worse" depends on the protocol: what you pretrain on, whether you fine-tune on many tasks, and whether you measure zero-shot behavior. Section 11 returns to why practice nevertheless converged on decoder-only models.

## 8. Encoder-only models and masked language modeling

BERT, from 2018, is a stack of Transformer encoder blocks with full visibility. Its two sizes were BERT-base (12 layers, hidden size 768, 110 million parameters) and BERT-large (24 layers, 1,024, 340 million), and its training text was BooksCorpus (800 million words) and English Wikipedia (2,500 million words) [BERT].

A bidirectional model cannot be trained with the next-token objective. The BERT authors say why: standard conditional language models can only be trained left to right or right to left, since bidirectional conditioning would allow each word to indirectly see itself, and a multi-layer model could predict the target trivially [BERT]. Their fix is the **masked language model** (MLM), also known as a cloze task. Hide some input tokens and predict them from the rest.

The recipe is specific. In every sequence, choose 15 percent of the token positions at random. For each chosen position, replace the token with a `[MASK]` token 80 percent of the time, with a random token 10 percent of the time, and leave it unchanged 10 percent of the time. The model's output at each chosen position goes through a softmax over the vocabulary, and the loss is cross-entropy against the original token. The loss is computed only at the chosen positions [BERT]. The reason for the 10 and 10: the `[MASK]` token never appears when the model is used later, so always masking would create a mismatch between pretraining and fine-tuning. Keeping some chosen tokens random or unchanged means the model cannot tell which input tokens it will be asked about, so it must keep a useful representation of every token [BERT].

```python
import random
def mlm_mask(tokens, vocab, seed=0, rate=0.15):
    """BERT's recipe: choose 15% of positions; of those 80% -> [MASK], 10% -> a random token, 10% unchanged. Loss only at chosen positions."""
    rng = random.Random(seed)
    chosen = sorted(rng.sample(range(len(tokens)), round(rate * len(tokens))))
    inp = list(tokens)
    for i in chosen:
        r = rng.random()
        if r < 0.8: inp[i] = "[MASK]"
        elif r < 0.9: inp[i] = rng.choice(vocab)
    return inp, chosen

vocab = "the a dog cat sat on mat apple hairy my is".split()
text = "my dog is hairy and the cat sat on the mat today".split()
inp, chosen = mlm_mask(text, vocab, seed=2, rate=0.4)
print(" ".join(inp)); print("loss at positions", chosen, "targets:", [text[i] for i in chosen])
big = [f"t{i}" for i in range(512)]
inp, chosen = mlm_mask(big, vocab, seed=1)
kinds = [("MASK" if inp[i] == "[MASK]" else "same" if inp[i] == big[i] else "random") for i in chosen]
print("512 tokens: loss terms", len(chosen), {k: kinds.count(k) for k in ("MASK", "random", "same")}, "| causal loss terms:", 511)
```

The output: `[MASK] [MASK] [MASK] hairy and [MASK] cat sat on the [MASK] today`, then `loss at positions [0, 1, 2, 5, 10] targets: ['my', 'dog', 'is', 'the', 'mat']` (a 40 percent rate so that a short sentence shows several holes), and `512 tokens: loss terms 77 {'MASK': 59, 'random': 9, 'same': 9} | causal loss terms: 511`. A 512-token sequence yields 77 loss terms under MLM and 511 under next-token prediction. The BERT paper itself notes this: the masked LM only makes predictions on 15 percent of tokens in each batch, which suggests that more pretraining steps may be required for the model to converge [BERT]. Lecture 6 follows that thread to ELECTRA.

What the full visibility buys is shown by the BERT ablation in Table 5. The authors trained the same model on the same data once with masked LM and once as a left-to-right model, and fine-tuned both.

| Dev set | MNLI (acc) | QNLI (acc) | MRPC (acc) | SST-2 (acc) | SQuAD (F1) |
|---|---:|---:|---:|---:|---:|
| Masked LM, no next-sentence task | 83.9 | 84.9 | 86.5 | 92.6 | 87.9 |
| Left-to-right, no next-sentence task | 82.1 | 84.3 | 77.5 | 92.1 | 77.8 |

The left-to-right model is worse on every task, with large drops on MRPC and SQuAD [BERT]. For SQuAD the authors say it is intuitively clear that a left-to-right model will do poorly at token-level predictions, since the token-level hidden states have no right-side context. This is one lab's ablation at 2018 scale, on tasks that are fine-tuned and short. It does not show how left-to-right and bidirectional models compare as chat models.

Three consequences follow from the design.

**An encoder-only model cannot write left to right.** It was never trained to continue a text. It was trained to fill holes given both sides. To generate with it, you would have to mask positions and fill them iteratively, which is a different generation method. Lecture 6 and the frontier course (`new-architectures-test-time-reasoning/07`) return to such methods.

**Each token's vector has seen the whole input, in one pass.** Every layer lets every token read every other token. A classification head needs only one vector for the sequence, and BERT uses the first token, `[CLS]`, for it. The paper stresses that there is minimal difference between the pretrained architecture and the final downstream one: fine-tuning adds a small output layer and updates all parameters [BERT]. One pass, small size and cheap batches are the reasons to choose an encoder for classification, tagging and embeddings when latency or cost matter. The paper's two sizes, 110 and 340 million parameters, are small by today's standards.

**For embeddings, encoders and encoder-decoders were long the default.** The LLM2Vec authors write that for many years the dominating paradigm for text embedding models relied on pretrained bidirectional encoders or encoder-decoders such as BERT and T5 [LLM2Vec]. That is changing, which the next section covers.

## 9. Embeddings from a decoder

A **text embedding** is one vector for a whole text, used for search, clustering or similarity. A decoder-only model has a hidden vector at every position, so which one do you take? The mask answers part of it. The vector at position $i$ has seen only tokens $1$ to $i$. I checked this directly on GPT-2 small with two sentences that share their first three tokens (the start token, `The` and ` bank`) and then diverge: `The bank of the river` and `The bank approved the loan`.

```python
a = [E] + tok("The bank of the river").input_ids           # E, tok and model are from the first block of section 2
b = [E] + tok("The bank approved the loan").input_ids
ha = model(torch.tensor([a]), output_hidden_states=True).hidden_states[-1][0]
hb = model(torch.tensor([b]), output_hidden_states=True).hidden_states[-1][0]
print("tokens a:", [tok.decode(t) for t in a]); print("tokens b:", [tok.decode(t) for t in b])
for i in range(3):
    print(f"position {i} {tok.decode(a[i])!r}: largest difference between the two sentences {float((ha[i]-hb[i]).abs().max()):.1e}")
print(f"position 3 ({tok.decode(a[3])!r} vs {tok.decode(b[3])!r}): {float((ha[3]-hb[3]).abs().max()):.2f}")
```

The output: the last-layer vector at the token ` bank` is identical in the two sentences, a difference of `0.0e+00`, even though one bank is a river bank and the other a lender. At the fourth position, where the tokens differ, the difference is 16.83. So a causal model's vector for an early token can never be revised by later words, which limits what each early vector can contain. Only the last position has seen everything. Which pooling works best is a separate, empirical question, as the next paragraph shows.

Two published recipes work around this, and I cite them as the papers' claims on their benchmarks. E5-Mistral appends an end-of-sequence token to the text, feeds it to a decoder-only model, takes the last layer's vector at that token as the embedding, and fine-tunes with a contrastive loss [E5Mistral]. LLM2Vec takes the other route. It replaces the causal mask with an all-ones matrix, adapts the model with a masked-token objective so that it can use its new visibility, and then trains it contrastively. The authors found that simply enabling bidirectional attention with no training hurt for two of three models they tried, and that, in their experiments on a 15-task subset of the Massive Text Embedding Benchmark, mean pooling beat last-token pooling for models with causal attention [LLM2Vec]. These are results on one benchmark as of 2024. The mask argument alone would favor the last position, yet mean pooling won, so read the argument as a limit on what each vector can contain, not as a rule for which pooling is best. The results show that a decoder can be turned into an embedding model with fine-tuning. A raw, untuned decoder's vectors are not an embedding model.

## 10. Masks in real models: documents, windows and prefixes

The plain causal mask is not the only one in use. Real pipelines adjust it.

**Documents packed together.** Training data is cut into long fixed-length sequences, which can hold several unrelated documents. A plain causal mask lets a token of one document attend to unrelated earlier documents in the same sequence. Llama 3 uses an attention mask that prevents self-attention between different documents within the same sequence. The authors report limited impact in standard pretraining and an important one in continued pretraining on very long sequences [Llama3].

![[diagram: 05-packed-mask | Left: a plain causal mask in a packed sequence lets document B read document A. Right: a document mask does not.]]

The choice is not cosmetic, and its effect is an empirical question that depends on the setup. If your framework packs sequences, find out whether it applies a document mask, or only places an end-of-text token between documents, and decide on purpose.

**Banded attention.** GPT-3 uses alternating dense and locally banded sparse attention patterns in its layers [GPT3]. A banded mask limits each query to the last $w$ keys, so each row has $w$ entries and the attention cost per token stops growing with the context. The price is that a token in a banded layer cannot read beyond its window in that layer. Information can still travel further through stacked layers, since each layer's window builds on the last.

**A visible prefix.** T5 argues that with a fully causal mask, a prefix position's representation can only depend on prior entries of the prefix, which is unnecessarily limited when the prefix is a prompt [T5].

Only the lower triangle of the score table is used under a causal mask: $n(n+1)/2$ entries, so for $n = 8{,}192$ that is $33{,}558{,}528$, just over half of the $67{,}108{,}864$ in the full square. An implementation that builds the full table and masks it does about twice the work the mask needs. Whether a given implementation skips the hidden half is an implementation detail; the attention-kernel lecture of the serving course (`inference-and-serving/04`) covers it.

## 11. What the direction costs

A causal model reads in one direction, and the direction has costs.

**A direction built into training.** A causal model is trained to predict the next token, left to right. The Reversal Curse paper reports a failure that follows from that direction. If a model is trained on a sentence of the form "A is B", it does not automatically generalize to "B is A", and the likelihood of the correct answer is not higher than for a random name. The paper presents this as a failure of generalization in autoregressive models, and notes that if "A is B" appears in the context, models can deduce the reverse [Reversal]. I did not rerun this. I cite it as a documented limit, not as something I measured. What it shows is that knowing a fact in one phrasing does not guarantee using it in the reverse phrasing.

**Representations that cannot look ahead.** In a causal model, a position's vector can use only earlier positions at every layer, so a token early in the prompt can never be revised in light of a later one (section 9 measured this). Lecture 4 reported a practical workaround: placing the question both before and after the data, so a decoder-only model reads each document knowing the question. It raised key-value retrieval to near perfect and changed document question answering little [LostMiddle]. The mask is a real constraint that engineers design around.

**Why practice converged.** T5's comparison favors the encoder-decoder at its scale and tasks. Wang et al. favor decoder-only for zero-shot behavior after pure pretraining and non-causal models after multitask fine-tuning. Frontier models are decoder-only. The sources I opened do not give a single reason. Plausible ones are that one stack and one objective are simpler, that any task becomes text to continue without task-specific heads, that every position gives a loss, and that generation uses the same machinery as training with a cache. These are my inferences, and none of the sources tests them. The Limits section says what is known.

## Worked example

One decode step by hand. Four tokens, one head, two dimensions, with simple matrices so the arithmetic is readable: queries and keys are the token vectors themselves ($W_Q = W_K = I$), and values mix the two coordinates with $W_V = \begin{bmatrix} 1 & 0 \\ 1 & 2 \end{bmatrix}$. The token vectors are $x_1 = (1, 0)$, $x_2 = (0, 1)$, $x_3 = (1, 1)$ and $x_4 = (2, 0)$. Then the values are $v_1 = (1, 0)$, $v_2 = (1, 2)$, $v_3 = (2, 2)$ and $v_4 = (2, 0)$.

**Prefill.** Tokens 1 to 3 go through earlier, and their keys $(1,0), (0,1), (1,1)$ and values $v_1, v_2, v_3$ are kept. That is the cache.

**Decode token 4.** Only the new token is projected: $q_4 = (2, 0)$, $k_4 = (2, 0)$, $v_4 = (2, 0)$. Append $k_4$ and $v_4$ to the cache. The scores are the dot products of $q_4$ with the four cached keys, divided by $\sqrt 2$: $(2, 0, 2, 4)/1.414 = (1.414, 0, 1.414, 2.828)$. Softmax gives $(0.157, 0.038, 0.157, 0.647)$. The output is $0.157\,v_1 + 0.038\,v_2 + 0.157\,v_3 + 0.647\,v_4 = (1.804, 0.391)$.

**The check.** A full pass over all four tokens, with the causal mask, gives for its last row the same weights and the same output. No row of the full pass needed token 4's key, except its own. The cache replaces three projections of keys and values by three reads.

```python
import numpy as np
np.set_printoptions(suppress=True)
d = 2
x  = np.array([[1., 0.], [0., 1.], [1., 1.], [2., 0.]])    # four token vectors (rows)
Wq = Wk = np.eye(2)                                        # to keep the arithmetic readable: q = k = x
Wv = np.array([[1., 0.], [1., 2.]])                        # values mix the two coordinates

def attend(q, K, V):                                       # one query against the keys it may see
    s = K @ q / np.sqrt(d); w = np.exp(s - s.max()); w /= w.sum(); return s, w, w @ V

Q, K, V = x @ Wq, x @ Wk, x @ Wv
print("values V:\n", V)
# Full pass over all 4 tokens: row i sees tokens 0..i
full = [attend(Q[i], K[:i + 1], V[:i + 1])[2] for i in range(4)]
print("full pass, last row:", full[3].round(4))

# Decode: tokens 0..2 were processed earlier and their K and V were kept (the cache).
Kc, Vc = K[:3], V[:3]
q4, k4, v4 = x[3] @ Wq, x[3] @ Wk, x[3] @ Wv               # only the NEW token is projected
Kc, Vc = np.vstack([Kc, k4]), np.vstack([Vc, v4])          # append to the cache
s, w, out = attend(q4, Kc, Vc)
print("scores of the new query:", s.round(3), "-> weights", w.round(3))
print("cached step        :", out.round(4), "| equal to the full pass:", np.allclose(out, full[3]))

x2 = x.copy(); x2[1] = [3., 1.]                              # edit token 2, then redo the full pass
Q2, K2, V2 = x2 @ Wq, x2 @ Wk, x2 @ Wv
full2 = [attend(Q2[i], K2[:i + 1], V2[:i + 1])[2] for i in range(4)]
print("rows that changed after editing token 2:", [i + 1 for i in range(4) if not np.allclose(full[i], full2[i])])
```

The output: the values matrix `[[1. 0.] [1. 2.] [2. 2.] [2. 0.]]`, then `full pass, last row: [1.8044 0.3911]`, then `scores of the new query: [1.414 0. 1.414 2.828] -> weights [0.157 0.038 0.157 0.647]`, then `cached step : [1.8044 0.3911] | equal to the full pass: True`.

**What an edit does.** Now change token 2 to $x_2 = (3, 1)$ and redo the full pass (the last lines of the code). The printed list is `rows that changed after editing token 2: [2, 3, 4]`. Row 1 does not move, since it reads only itself. Rows 2 to 4 all change, because each reads token 2's key and value. The cache entries for tokens 2 to 4 are all stale, and only token 1's entry survives. The cache is valid only up to the edit.

**The training targets.** For the input `The cat sat on`, the targets are `cat sat on the`. Four positions give four predictions in a single pass.

## Limits and open questions

**Why decoder-only models dominate is not established.** The comparisons that exist disagree by protocol. T5's, in a fixed encoder-decoder setup with fine-tuning on each task, favors the encoder-decoder and the prefix LM over a plain language model. Wang et al.'s favors causal decoder-only models for zero-shot use after pure pretraining, and non-causal models after multitask fine-tuning, and shows that adaptation can convert one into the other [T5, Wang2022]. The reasons practice settled on decoder-only (one stack, one objective, a loss at every position, generation with a cache, a single recipe to scale) are plausible, and they are my inference. I opened no study that tests them at frontier scale, and no source compares decoder-only with the alternatives at that scale.

**How much a visible prefix or bidirectional step would help at frontier scale is open.** T5 and Wang et al. measured models of at most billions of parameters. LLM2Vec and E5-Mistral show that bidirectional or decoder-based embedding models are competitive on one benchmark as of 2024; that is not a general ranking.

**How general the reversal failure is.** The Reversal Curse paper shows it in fine-tuning on fictitious facts and in tests on celebrity facts, and says that it is robust across the sizes and families it tried and is not alleviated by data augmentation [Reversal]. How much it matters in everyday use, and how far training data that contains both orders reduces it, I have not measured.

**How much packing masks matter.** One report, Llama 3's, says limited in standard pretraining and important in continued pretraining on very long sequences [Llama3]. Whether that holds for other models is an empirical question.

**The timings are one machine's.** CPU timings on a shared machine move by factors of two or more between runs. The ratio of 26.7 is a single run. The memory-bound argument rests on the arithmetic of counts, not on the CPU measurement, and on a GPU the numbers and the balance point differ.

**Non-autoregressive generation.** Models that fill many positions at once or revise a draft in several steps exist. This course does not cover them; the frontier course takes up such alternatives (`new-architectures-test-time-reasoning/07`). I opened no source that compares them with decoder-only models at scale, so I make no claim about which is better.

**BERT's numbers are from 2018 and fine-tuned.** The ablation compares models fine-tuned on short-input tasks at 110 million parameters. It supports the claim that bidirectional context helps token-level and sentence-pair tasks, and does not speak to generation.

## In practice

**Run the leak test on any change to an architecture, an attention kernel or a data pipeline.** Change a late token, compare early logits, expect exactly zero difference for a causal model. It takes a few lines and catches a class of bugs that the loss curve hides, because a leaky model trains to a suspiciously low loss and fails at generation time.

**Set padding side and position ids together.** For batched generation, pad on the left and derive position ids from the attention mask, or pad on the right and read each sequence at its own last real token. Compare a padded run with an unpadded one on a few examples; a mismatch of 61 in the logits raises no error.

**Order prompts for reuse.** Put stable parts first (instructions, examples, shared documents) and changing parts last. An edit invalidates the cache from that point on.

**Choose the family by the job.** For embeddings, classification, tagging and ranking, where latency and cost matter and you do not need generated text, consider an encoder: one pass, small, and every token has seen the whole input. For generation, chat and code, use a decoder. For a fixed input-to-output mapping with a clear separation of input and output (translation, summarization), an encoder-decoder is a sound choice. If you embed with a decoder-only model, take the vectors from a model that was trained for embeddings (contrastively, with a pooling rule), not from the raw language model, and use the pooling rule it was trained with.

**Know your packing.** If you pack documents into long sequences, check whether your framework applies a document mask or only inserts an end-of-text token. Check which positions count in the loss (lecture 6).

**Code review points.** A mask added after the softmax. Position ids that ignore the padding. A cache reused after the prompt was edited. A sequence-wide operation in the model that mixes positions. A fine-tuning job that trains on prompt tokens when only the answer should count. For code models, whether the base model was trained for fill-in-the-middle decides whether editor completion works (lecture 6).

**Common mistake.** Quoting a CPU timing ratio as a law. State the machine, the model and the batch size, or use the arithmetic.

## Explain it back

<details><summary>Prompt: Explain to a colleague why a decoder-only model trains on every position at once but generates one token per pass.</summary>

A good explanation covers:
- The causal mask: position $i$ can read only positions $1$ to $i$, so every position's prediction is made without its own answer visible.
- Targets are the inputs shifted by one, so one pass over $n$ tokens gives $n$ predictions and $n$ loss terms.
- In generation the next token does not exist until the previous pass chooses it, so the passes depend on each other.
- Prefill handles the prompt in parallel; decode adds one token per pass, and each pass reads all the weights.
- The chain is serial; tricks such as speculative decoding trade extra compute to shorten it.
</details>

<details><summary>Prompt: Your decoder-only model trains to a very low loss but writes garbage. Explain what you suspect and how you test it.</summary>

A good explanation covers:
- A leak: some operation lets later tokens influence earlier positions, so training can read the answer.
- A leaky model does not crash; the loss looks excellent and the problem shows only at generation time.
- The test: change a late token and compare the logits of earlier positions; any difference means a leak (GPT-2: exactly 0.0 at positions 0 to 5).
- Only attention moves information between positions, so check the mask, then any operation that mixes positions, such as a normalization over the sequence.
- An encoder with no mask fails the same test by design, so the test describes what the architecture promises.
</details>

<details><summary>Prompt: Explain the KV cache: why it is valid, what it saves, and what invalidates it.</summary>

A good explanation covers:
- Position $i$'s keys and values depend only on tokens up to $i$, because of the causal mask, so they never change once computed.
- A decode step projects only the new token, appends its key and value, and attends over the stored entries; the result equals a full recomputation within rounding (1.4e-4 on GPT-2).
- It saves recomputation of keys and values for every earlier token at every step.
- An edit to token $k$ changes everything from $k$ on, so the cache is valid only up to the edit.
- Hence: put stable prompt parts first.
</details>

<details><summary>Prompt: Explain how BERT is trained and why it cannot write text the way GPT does.</summary>

A good explanation covers:
- Full visibility means each token would see itself, so next-token training would be trivial; instead 15 percent of positions are chosen and predicted.
- Of the chosen positions, 80 percent become `[MASK]`, 10 percent a random token and 10 percent stay; this avoids a mismatch with fine-tuning, where `[MASK]` never appears.
- The loss is computed only at the chosen positions: 77 of 512 against 511 for next-token prediction.
- The model was trained to fill holes using both sides, never to continue a text, so there is no left-to-right chain to run.
- What it is good at: one pass gives each token a vector that has seen the whole input, which suits classification, tagging and embeddings.
</details>

## Interview questions

<details><summary>Question: Implement a causal mask in attention. Why add minus infinity to the scores before the softmax, and not zero the weights after it? What goes wrong with a row where everything is masked?</summary>

**Model answer.** Add a matrix that is 0 for $j \le i$ and minus infinity for $j > i$ to the scaled scores, then softmax each row. A score of minus infinity gives $e^{-\infty} = 0$, so the hidden weights are exactly zero and the visible ones are renormalized to sum to one. If you zeroed weights after the softmax, the visible weights would no longer sum to one and would be wrongly scaled. A mask of zero before the softmax hides nothing, since a zero score still gets weight $e^0$. A row that is minus infinity everywhere gives $0/0$ in the softmax, which is NaN. That can happen with padding positions in a batch; implementations use a large finite negative number, or make sure each real query can see itself. A causal mask always lets position $i$ see itself, so it never produces an all-masked row.

**Weak answer.** "Set the upper triangle to zero." It is weak because it hides nothing before normalization and breaks the sum-to-one property.

**Follow-up.** How do you test that a model has no leak? Change a late token and check that earlier positions' outputs do not change at all; in the GPT-2 test, positions 0 to 5 moved by exactly 0.0 when tokens 6 and 7 changed.
</details>

<details><summary>Question: Why is training parallel over positions and generation serial? Why is decoding at batch size 1 memory-bound?</summary>

**Model answer.** In training the true next token is known at every position, and the causal mask stops each position from reading it, so one pass over $n$ tokens gives $n$ predictions and $n$ loss terms. In generation the next token exists only after the previous pass chooses it, so each pass depends on the one before. The prompt is processed in one pass (prefill); then one token per pass (decode). A forward pass costs about $2N$ operations per token. At batch size 1, each decode pass reads all the weights (about 16 GB for Llama 3 8B in 16-bit) to do $2N$ operations: about 1 operation per byte, which is far below the roughly hundred or more that accelerators can sustain, so the pass waits on memory. Batching amortizes the weight read over many requests.

**Weak answer.** "Because generation uses a loop and training does not." It names the symptom, not the dependence, and gives no reason that decode is slow per token.

**Follow-up.** Can single-answer latency be reduced at all? Yes: speculative decoding uses spare compute so that a small model drafts tokens and the large model verifies them in one pass, without changing the output distribution. The chain is serial, but tricks trade compute for latency.
</details>

<details><summary>Question: What is a KV cache, why is it valid, and what invalidates it?</summary>

**Model answer.** It stores the keys and values of tokens already processed, so a decode step computes them only for the new token. It is valid because under a causal mask, position $i$'s keys and values depend only on tokens $1$ to $i$ and never change when later tokens are added. I verified it on GPT-2: logits from a cache built from 7 tokens matched the full computation to 1.4e-4, floating-point noise. An edit to token $k$ changes every position from $k$ on, so the cache is valid only up to the edit and the rest must be recomputed. That is the reason to put stable parts of a prompt first.

**Weak answer.** "It caches the model's outputs so it does not rerun the model." It confuses the cache with an output cache, and it does not say why reuse is correct.

**Follow-up.** Does a batch with different prompt lengths break it? Not if padding and positions are handled: with left padding, position ids must be derived from the attention mask; with default positions the logits differed by up to 61.3 in the experiment.
</details>

<details><summary>Question: You batch prompts of different lengths for generation. Left or right padding, and why do position ids matter?</summary>

**Model answer.** For generation, pad on the left, so each sequence ends on a real token and the next token is read from the last position. Right padding is harmless for a causal model's real positions, since earlier positions never read later ones (7e-5 difference in my test), but then the last positions of shorter sequences are padding. With left padding, the real tokens would sit at positions 5 to 12 with default position numbering, and in the experiment the logits differed by up to 61.3. Passing position ids that start at 0 at the first real token brought it back to 7e-5. So position ids must be derived from the attention mask.

**Weak answer.** "Padding is ignored by the attention mask, so it does not matter." It is weak because the mask handles what is attended, not what position numbers the real tokens get. The error raises no exception.

**Follow-up.** How would you catch this bug? Run a padded batch and the same sequence alone, and compare the logits at the real positions.
</details>

<details><summary>Question: You pack many documents into 8K-token training sequences. What goes wrong without a document mask?</summary>

**Model answer.** With a plain causal mask, tokens of one document attend to unrelated documents earlier in the same sequence. A document mask makes the lower triangle block-diagonal, one block per document. Llama 3 uses one, and reports limited impact in standard pretraining and an important one in continued pretraining on very long sequences. That is one setup's finding, so whether it matters for yours is empirical. At minimum, put an end-of-text token between documents and know what your framework does by default.

**Weak answer.** "Nothing, the model learns to ignore it." It may, but one report shows a case where it mattered, and the claim is untested.

**Follow-up.** What about fill-in-the-middle data in packed sequences? The FIM paper applies the transformation at the document level or after chunking so that a prefix or suffix is not cut out of its context, and keeps an end-of-text token between documents [FIM]. Lecture 6 covers it.
</details>

<details><summary>Question: Encoder-only, encoder-decoder, decoder-only: what is each good for? Which would you use for classification, embeddings, translation and chat?</summary>

**Model answer.** Encoder-only (BERT): fully visible, trained by predicting masked tokens, so each token's vector has seen the whole input in one pass; good for classification, tagging and embeddings; it cannot generate left to right. Encoder-decoder (T5): a fully visible encoder reads the input and a causal decoder writes the output; good for translation and summarization, with about twice the parameters of a decoder-only stack at the same compute. Decoder-only (GPT-3, Llama 3): a causal mask, a loss at every position; generates by continuing text, so chat and code. For classification, an encoder when cost and latency matter; for embeddings, an encoder, or a decoder trained for embeddings; for translation, an encoder-decoder is natural, though decoder-only models are used too; for chat, a decoder-only model. Add the caveat that benchmark comparisons depend on protocol.

**Weak answer.** "Decoder-only is newer, so use it for everything." It ignores that encoders are cheaper and see both directions, and that the evidence on which family is best depends on the protocol.

**Follow-up.** Did T5 show that decoder-only is worse? In its setup with a denoising objective, GLUE was 74.70 against 83.28; Wang et al. found causal decoder-only models strongest for zero-shot generalization after pure pretraining. So it depends on the protocol.
</details>

<details><summary>Question: How do you get a sentence embedding from a decoder-only model?</summary>

**Model answer.** First, understand the constraint: the vector at position $i$ has seen only tokens up to $i$. In GPT-2, the vector at ` bank` was identical in `The bank of the river` and `The bank approved the loan`. So only the last position has seen the whole text. E5-Mistral appends an end-of-sequence token and takes its last-layer vector, after contrastive fine-tuning. LLM2Vec enables bidirectional attention, adapts the model with a masked-token objective, trains contrastively, and found mean pooling better than last-token pooling on its benchmark subset. In both, the model is trained for the task; a raw language model is not an embedding model.

**Weak answer.** "Take any LLM's hidden states and average them; that is an embedding." The pooling rule is not the problem: LLM2Vec found mean pooling better than last-token pooling even with causal attention. The problem is the model: a decoder not trained for embeddings gives poor ones, and the pooling must be the one it was trained with.

**Follow-up.** Why not just take the last token of any LLM? It can only be useful if the model was trained so that its last-token vector summarizes the text, as with the contrastive fine-tuning on an appended end-of-sequence token.
</details>

<details><summary>Question: Why did the field converge on decoder-only models?</summary>

**Model answer.** I would say that it is not established, and then give the evidence and the plausible reasons separately. T5's controlled comparison favored encoder-decoder models, and a prefix LM closed most of the gap to them. Wang et al. found causal decoder-only models with an autoregressive objective strongest at zero-shot after pure pretraining, and non-causal models with masked language modeling plus multitask fine-tuning best overall. Plausible reasons for the convergence are simplicity (one stack, one objective), a loss at every position, any task expressible as text to continue, and generation that reuses training machinery with a cache. Those are inferences, and the sources I opened do not test them at frontier scale.

**Weak answer.** "Because decoder-only models are better." The comparisons disagree by protocol, so the claim is not supported.

**Follow-up.** What does adaptation between architectures show? Wang et al. found a non-causal model can be adapted into a causal generative one, and a causal model into a non-causal one, so the architectures are less rigid than the names suggest.
</details>

## Check yourself

<details><summary>Why is the mask added to the scores before the softmax and not applied to the weights afterward?</summary>Softmax makes the weights in each row sum to one. A minus-infinity score gives weight exactly zero and the remaining weights are renormalized. If you zeroed weights after the softmax, the row would no longer sum to one and the visible weights would be wrongly scaled.</details>

<details><summary>You change token 5 of an 8-token input to a decoder-only model. Which positions' outputs can change, and which cannot?</summary>Positions 5 to 8 can change. Positions 1 to 4 cannot read token 5 or later, so their outputs are identical. In the GPT-2 test, changing the last two tokens left every earlier position's logits exactly the same, a difference of 0.0.</details>

<details><summary>Why can training score all positions in one pass while generation cannot?</summary>In training the true next token is known for every position, and the mask stops each position from reading it. In generation the next token does not exist until the previous pass chooses it, so each pass depends on the one before.</details>

<details><summary>Under BERT's masked-LM recipe, how many loss terms does a 512-token sequence give, compared with next-token prediction, and why are some chosen tokens left unchanged or replaced by a random token?</summary>About 77 against 511. Of the chosen 15 percent, 80 percent become `[MASK]`, 10 percent a random token and 10 percent stay unchanged. The `[MASK]` token does not appear when the model is used later, so keeping some chosen tokens as they are, or random, avoids a pretraining and fine-tuning mismatch and keeps a useful representation of every token.</details>

<details><summary>You pad a batch of prompts on the left and pass the attention mask but not position ids, and no error appears. What went wrong?</summary>The real tokens are numbered from the padding's length instead of from 0, so they sit at the wrong positions. In the GPT-2 test the logits differed by up to 61.3. Derive position ids from the attention mask, so the first real token is position 0 and the difference falls to rounding, 7e-5.</details>

## References
