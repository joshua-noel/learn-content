---
format: 2
course: how-language-models-work
order: 3
slug: one-transformer-block
title: One Transformer block
promise: Write multi-head causal attention in PyTorch with every tensor shape, explain the mask, the residual stream and where the norm sits, and compute a model's parameter count from its block.
visibility: public
video: false
minutes: 52
objectives:
  - Write batched multi-head causal self-attention in PyTorch, state every tensor shape, and check it against a library implementation.
  - Explain the causal mask, meaning why minus infinity goes before the softmax, what happens to an all-masked row, and why it makes parallel training safe.
  - Explain why each sub-layer adds to its input, and what pre-norm changes about gradients and initialization.
  - Compute a Transformer's parameter count from layers, width, head counts and feed-forward size, including grouped-query attention and a gated feed-forward layer.
  - Derive the hidden size of a gated feed-forward layer that keeps the parameter count, and say why Llama 3 does not match it.
prerequisites: [text-becomes-tokens, next-token-prediction]
sources:
  - { id: Transformer, title: "Attention Is All You Need (arXiv 1706.03762v7)", url: "https://arxiv.org/abs/1706.03762", used_for: "section 3 (architecture, scaled dot-product and multi-head attention, masking, feed-forward, residual and normalization, embedding sharing) and Table 1" }
  - { id: GPT3, title: "Language Models are Few-Shot Learners (arXiv 2005.14165)", url: "https://arxiv.org/abs/2005.14165", used_for: "section 2.1 and Table 2.1 (layers, width, heads; pre-normalization; alternating dense and sparse attention)" }
  - { id: Llama3, title: "The Llama 3 Herd of Models (arXiv 2407.21783)", url: "https://arxiv.org/abs/2407.21783", used_for: "section 3.2 and Table 3 (layers, width, FFN size, heads, key-value heads, SwiGLU, RoPE)" }
  - { id: PreNorm, title: "On Layer Normalization in the Transformer Architecture (Xiong et al., arXiv 2002.04745)", url: "https://arxiv.org/abs/2002.04745", used_for: "abstract, Theorem 1 and section 3.4 (gradients of Post-LN and Pre-LN at initialization, warm-up)" }
  - { id: DeepNet, title: "DeepNet: Scaling Transformers to 1,000 Layers (Wang et al., arXiv 2203.00555)", url: "https://arxiv.org/abs/2203.00555", used_for: "abstract and section 4 (DeepNorm; the reported Pre-LN quality gap)" }
  - { id: RMSNorm, title: "Root Mean Square Layer Normalization (arXiv 1910.07467)", url: "https://arxiv.org/abs/1910.07467", used_for: "abstract (RMSNorm definition and speed claim)" }
  - { id: GLU, title: "GLU Variants Improve Transformer (Shazeer, arXiv 2002.05202)", url: "https://arxiv.org/abs/2002.05202", used_for: "sections 1-3 (gated feed-forward layers, three matrices, d_ff reduced from 3072 to 2048, results, no explanation offered)" }
  - { id: GQA, title: "GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints (arXiv 2305.13245)", url: "https://arxiv.org/abs/2305.13245", used_for: "abstract (grouped-query attention)" }
  - { id: GPT2Paper, title: "Language Models are Unsupervised Multitask Learners (Radford et al., 2019)", url: "https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf", used_for: "section 2.3: layer norm moved to the input of each sub-block, an extra norm after the last block, residual weights scaled by 1/sqrt(N) at initialization" }
  - { id: ViT22B, title: "Scaling Vision Transformers to 22 Billion Parameters (Dehghani et al., arXiv 2302.05442)", url: "https://arxiv.org/abs/2302.05442", used_for: "section 2: query/key normalization added after divergent loss at about 8B parameters, caused by very large attention logits" }
  - { id: TunedLens, title: "Eliciting Latent Predictions from Transformers with the Tuned Lens (Belrose et al., arXiv 2303.08112v6)", url: "https://arxiv.org/abs/2303.08112", used_for: "the logit lens is often brittle and hard to interpret because of representational drift" }
  - { id: Geva, title: "Transformer Feed-Forward Layers Are Key-Value Memories (arXiv 2012.14913)", url: "https://arxiv.org/abs/2012.14913", used_for: "abstract (two thirds of parameters; key-value memory interpretation)" }
  - { id: Elhage, title: "A Mathematical Framework for Transformer Circuits (Elhage et al., 2021)", url: "https://transformer-circuits.pub/2021/framework/index.html", used_for: "overview sections (residual stream, heads move information, MLPs harder to interpret)" }
  - { id: Olsson, title: "In-context Learning and Induction Heads (arXiv 2209.11895)", url: "https://arxiv.org/abs/2209.11895", used_for: "abstract (induction heads and in-context learning, the strength of the evidence)" }
  - { id: GPT2Card, title: "GPT-2 model card (openai-community/gpt2)", url: "https://huggingface.co/openai-community/gpt2", used_for: "124M parameters, byte-level BPE vocabulary of 50,257, 1,024-token inputs" }
  - { id: GPT2Config, title: "GPT-2 config.json (openai-community/gpt2)", url: "https://huggingface.co/openai-community/gpt2/blob/main/config.json", used_for: "n_embd 768, n_layer 12, n_head 12, vocab 50,257" }
  - { id: Llama3Code, title: "Llama 3 reference implementation (model.py)", url: "https://github.com/meta-llama/llama3/blob/main/llama/model.py", used_for: "separate input embedding and output matrices; pre-norm RMSNorm; SwiGLU; the FeedForward sizing rule; repeat_kv" }
  - { id: ScalingLaws, title: "Scaling Laws for Neural Language Models (arXiv 2001.08361)", url: "https://arxiv.org/abs/2001.08361", used_for: "section 2 and Table 1 (parameter and forward-pass compute count for a Transformer)" }
checked: 2026-11-25
---
## In brief

Picture an office with one desk for every word in a sentence. Each desk has a note pad. The note on a desk is the current understanding of that word.

A block of the model is one round of office work, in two steps. In the first step, every desk looks at the notes on the desks before it, picks out the ones that matter, and copies a summary onto its own pad. "It" looks back and finds "the cat". A desk is never allowed to look at a desk after it: the sentence is being written left to right, and the later words do not exist yet. In the second step, each desk works alone. It reads its own pad, thinks about it, and writes a few more lines. No desk talks to another one in this step.

One rule matters most. Nobody erases anything. Each step only adds lines below what is already written. The original note survives to the end, and every round leaves its mark underneath.

A real model repeats this round many times, from a dozen rounds in a small model to over a hundred in a large one. The pad at the end of the last round is used to guess the next word. This is why the size of a model is easy to count: a stack of identical rounds is the size of one round times the number of rounds.

The analogy breaks in one place. The desks have no people who decide what to look for or what to write. The rules for both steps are plain arithmetic whose numbers were adjusted by training. Nobody wrote them, and nobody fully knows what each one does. What this lecture gives you is the arithmetic itself: the shapes, the mask, the addition, and where the norm sits.

## 1. Shape in, shape out

A language model turns each token into a vector, a list of $d$ numbers. It passes the whole sequence of vectors through a stack of identically shaped **blocks**, and finally turns the last vector into the table of next-token probabilities. A block has two sub-layers. **Attention** lets each position read from earlier positions. A **feed-forward network** (FFN) then transforms each position separately. Each sub-layer adds its output to its input instead of replacing it [Transformer].

![[diagram: 03-block-anatomy | One block. Both sub-layers read the stream, compute something, and add it back.]]

After tokenization and an embedding lookup, a sequence of $n$ tokens is a table of $n$ rows and $d$ columns. Each row is one token's vector. In GPT-2 small $d = 768$ [GPT2Config]. In the largest GPT-3, $d = 12{,}288$ [GPT3]. In Llama 3 8B, $d = 4{,}096$ [Llama3]. A block takes that table and returns a table of the same shape. Nothing in the block changes $n$ or $d$. This is what makes depth cheap to add: block 2 can accept what block 1 returns. GPT-3's largest model stacks 96 blocks. Llama 3 8B stacks 32, and its largest model stacks 126 [GPT3, Llama3].

Researchers call the table that flows through the stack the **residual stream**. [Elhage] describes it as a communication channel: embeddings, attention heads and feed-forward layers each read from it and write to it, and the stream is the running sum of everything written so far. In a batch, there is one such table per sequence, so the tensor has shape (batch $B$, positions $T$, width $d$). I use that order from here on.

## 2. Queries, keys and values

Attention gives each token three vectors, each made by multiplying its row by a learned matrix: a **query** $q$ (what this position is looking for), a **key** $k$ (what this position offers) and a **value** $v$ (what it passes on if chosen). For token $i$, you score every earlier token $j$ by the dot product $q_i \cdot k_j$, scale, turn the scores into weights with softmax, and take the weighted sum of the values. For all tokens at once:

$$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{Q K^{\top}}{\sqrt{d_k}}\right) V$$

Here $Q$, $K$ and $V$ stack the queries, keys and values of all positions, and $d_k$ is the length of a key [Transformer]. Attention is the only place where information moves between positions. Everything else in the block works on one position at a time.

![[diagram: 03-attention-qkv | Attention for one token. Scores become weights, and the weights mix the values.]]

## 3. Scaling and softmax: why $\sqrt{d_k}$

The paper's footnote gives the reason. If the components of $q$ and $k$ are independent with mean 0 and variance 1, the dot product has mean 0 and variance $d_k$ [Transformer]. Large scores push softmax into regions with tiny gradients. I checked it by simulation with random vectors (`code/l03_sqrt.py`):

```python
import torch
torch.manual_seed(0)
print("d_k   var(q.k)   var(q.k / sqrt(d_k))")
for dk in (4, 64, 1024):
    q, k = torch.randn(200_000, dk), torch.randn(200_000, dk)       # components independent, mean 0, variance 1
    s = (q * k).sum(-1)
    print(f"{dk:5} {s.var().item():9.2f} {(s / dk ** 0.5).var().item():9.2f}")
q, K = torch.randn(10_000, 1, 64), torch.randn(10_000, 16, 64)      # 10,000 queries, each against 16 random keys
s = (q * K).sum(-1)
print("largest softmax weight, averaged:  unscaled %.2f   scaled %.2f   (uniform would be %.4f)" % (
    s.softmax(-1).max(-1).values.mean(), (s / 8).softmax(-1).max(-1).values.mean(), 1 / 16))
```

| $d_k$ | Variance of $q \cdot k$ | Variance of $q \cdot k / \sqrt{d_k}$ |
|---:|---:|---:|
| 4 | 4.01 | 1.00 |
| 64 | 64.01 | 1.00 |
| 1,024 | 1,027.48 | 1.00 |

With 16 random keys and $d_k = 64$, the largest softmax weight averaged 0.84 without scaling, which is almost a hard pick of one key. With scaling it averaged 0.24. Uniform would be 0.0625. Without the scaling, attention starts out nearly one-hot and learning stalls.

The argument assumes unit-variance $q$ and $k$, which is true at initialization and not after training. Large models can break it: [ViT22B] reports that a vision Transformer of about 8 billion parameters had its loss diverge after a few thousand steps, caused by extremely large attention logits that made the weights almost one-hot, and fixed it by applying LayerNorm to the queries and keys before the dot product ("QK normalization"). That is one group's report on a vision model; I did not check which language models use it.

## 4. The causal mask

A language model is trained to predict token $t+1$ from tokens up to $t$ at every position at once (lecture 2). If position $t$ could read token $t+1$ in attention, it would simply copy it, and the loss would be zero and useless. The **causal mask** forbids that: position $i$ may attend only to positions $j \le i$. [Transformer] says it implements this "inside of scaled dot-product attention by masking out (setting to $-\infty$) all values in the input of the softmax which correspond to illegal connections".

The mechanics are two lines. Build a boolean matrix that is true above the diagonal, set those scores to $-\infty$, then take the softmax over each row:

$$\text{weights} = \text{softmax}\big(\text{scores} + M\big), \qquad M_{ij} = \begin{cases} 0 & j \le i \\ -\infty & j > i \end{cases}$$

Because $e^{-\infty} = 0$, a masked position gets a weight of exactly zero, and because the softmax divides by the sum over what is left, the remaining weights add to 1. That is the point of doing it before the softmax. Zeroing the weights after the softmax would leave rows that no longer sum to 1:

```python
import torch
s = torch.tensor([[2.0, 1.0, 3.0, 0.5]])
future = torch.tensor([[False, False, True, True]])             # the last two positions are in the future
w = s.softmax(-1)
print("zero the weights after softmax:", (w * ~future).numpy().round(3), "row sum", round((w * ~future).sum().item(), 3))
print("-inf before softmax:           ", s.masked_fill(future, float("-inf")).softmax(-1).numpy().round(3))
print("every position masked, -inf:   ", torch.full((1, 4), float("-inf")).softmax(-1).numpy())
print("every position masked, finfo.min:", torch.full((1, 4), torch.finfo(torch.float32).min).softmax(-1).numpy())
```

It prints `[[0.232 0.085 0. 0. ]]` with a row sum of 0.317, then `[[0.731 0.269 0. 0. ]]` for the real mask, which equals the zeroed row after renormalizing. The unmasked softmax gave 0.232, 0.085, 0.631, 0.052: the future positions had taken 68% of the weight.

![[diagram: 03-causal-mask | The causal mask on one head of an untrained layer. Cells above the diagonal become minus infinity before the softmax and exactly zero after it.]]

### The all-masked row

In a causal mask alone, every row has at least one visible position (the diagonal), so the problem does not arise. It arises when you add a **padding mask** to batch sequences of different lengths: a row for which every position is masked has all scores at $-\infty$, and the softmax computes $0/0$. The third line of the code printed `[[nan nan nan nan]]`, and a NaN in one row spreads through every later layer and into the loss. Some code avoids the NaN by using the most negative finite number instead of $-\infty$. That gives the fourth line, `[[0.25 0.25 0.25 0.25]]`: no NaN, but a uniform weight over positions that should have been invisible. Both are bugs unless the output at that row is thrown away. In the PyTorch installed here, `scaled_dot_product_attention` with a boolean mask that hid an entire row returned zeros for that row; I did not check other versions or backends, so test your own. Lecture 5 builds on this with padding, caches and the other mask shapes; the mechanism is here.

### The mask makes training one pass

The mask is also what lets lecture 2's one forward pass give $n$ valid training signals: the table at position $t$ cannot depend on later tokens, so a pass over the whole sequence is the same computation as $n$ separate passes over its prefixes. The test is simple and worth putting in a codebase: change the last token and check that the outputs at every earlier position do not move. The next section's layer passes it.

## 5. Many heads, with shapes

One attention pattern per layer is limiting: with a single head, averaging blurs different patterns together [Transformer]. So the layer runs several in parallel, as separate **heads**, each with its own slice of the width. With $h$ heads, each head works with $d_h = d / h$ dimensions. The original model uses $h = 8$ heads with $d_k = d_v = d_{model}/h = 64$, then joins the results and multiplies by one more matrix $W^O$ [Transformer]. Because every head is smaller, the projection matrices for all heads together are still $d \times d$, so the parameter count is $4d^2$ however many heads you pick. GPT-3 175B has 96 heads of size 128, which is 12,288. Llama 3 8B has 32 heads of size 128, which is 4,096 [GPT3, Llama3]. [Elhage] points out that heads can be viewed as independent operations that each add their result into the stream.

Here is the whole layer in PyTorch, with the shape after every step (`code/l03_attn_class.py`):

```python
import math, torch, torch.nn as nn, torch.nn.functional as F

class CausalSelfAttention(nn.Module):
    def __init__(self, d, n_heads):
        super().__init__()
        assert d % n_heads == 0
        self.h, self.dh = n_heads, d // n_heads
        self.qkv = nn.Linear(d, 3 * d)           # W_Q, W_K, W_V side by side: (d) -> (3d)
        self.out = nn.Linear(d, d)               # W_O
    def forward(self, x, trace=False):
        B, T, d = x.shape                                              # x: (B, T, d)
        q, k, v = self.qkv(x).split(d, dim=2)                          # each (B, T, d)
        q, k, v = (t.view(B, T, self.h, self.dh).transpose(1, 2) for t in (q, k, v))   # each (B, h, T, dh)
        scores = q @ k.transpose(-2, -1) / math.sqrt(self.dh)          # (B, h, T, T)
        mask = torch.triu(torch.ones(T, T, dtype=torch.bool, device=x.device), diagonal=1)   # True above the diagonal
        scores = scores.masked_fill(mask, float("-inf"))               # a token may not see later tokens
        w = scores.softmax(dim=-1)                                     # (B, h, T, T), each row sums to 1
        y = (w @ v).transpose(1, 2).reshape(B, T, d)                   # (B, h, T, dh) -> (B, T, h*dh)
        if trace: print("x", tuple(x.shape), "| q", tuple(q.shape), "| scores", tuple(scores.shape), "| per-head output", tuple((w @ v).shape), "| merged", tuple(y.shape))
        return self.out(y)

torch.manual_seed(0)
attn = CausalSelfAttention(d=64, n_heads=4).eval()
x = torch.randn(2, 5, 64)                                              # batch 2, 5 positions, width 64
y = attn(x, trace=True)
```

![[diagram: 03-mha-shapes | The shape after each step: the width is cut into heads, the score table is T by T per head, and merging the heads restores the input shape.]]

The first line it prints is `x (2, 5, 64) | q (2, 4, 5, 16) | scores (2, 4, 5, 5) | per-head output (2, 4, 5, 16) | merged (2, 5, 64)`. Three details are where implementations go wrong. `view` then `transpose(1, 2)` turns $(B, T, d)$ into $(B, h, T, d_h)$ so each head sees all positions; `transpose` followed by `reshape` (not `view`, because the tensor is no longer contiguous) joins the heads back; and the softmax runs over the last axis, the keys. The score table is $T \times T$ per head and per sequence, which is the memory and compute that lecture 4 prices.

Now check it. A correct layer should agree with the library's fused kernel, should not leak, and should reproduce a real model.

```python
def reference(attn, x):
    B, T, d = x.shape
    q, k, v = attn.qkv(x).split(d, dim=2)
    q, k, v = (t.view(B, T, attn.h, attn.dh).transpose(1, 2) for t in (q, k, v))
    return attn.out(F.scaled_dot_product_attention(q, k, v, is_causal=True).transpose(1, 2).reshape(B, T, d))
print("max |mine - scaled_dot_product_attention|:", (y - reference(attn, x)).abs().max().item())

x2 = x.clone(); x2[:, -1] += 10.0                                      # change the last token
print("outputs at positions 1-4 changed by:", (attn(x2)[:, :4] - y[:, :4]).abs().max().item(), "| position 5 changed by:", (attn(x2)[:, 4] - y[:, 4]).abs().max().item())
```

The difference from `scaled_dot_product_attention` was 1.8e-07, float rounding. Changing the last token moved positions 1 to 4 by exactly 0.0 and position 5 by 8.6. I also loaded GPT-2 small's block 1 weights into this class (its `c_attn` and `c_proj` matrices, transposed, because GPT-2 stores weights as (in, out)) and fed it the 24-token input after the block's first normalization: its output matched the library's attention output to 1.9e-06, with shapes $(1, 12, 24, 64)$ for the queries (`code/l03_gpt2_attn.py`). So the 20 lines above are GPT-2's attention.

## 6. Fewer key-value heads: MQA and GQA

During generation a model keeps the keys and values of all earlier tokens so it does not recompute them. That store is the **KV cache**; lecture 4 and `inference-and-serving/02` size it. Its size is set by the number of key and value heads, not query heads. Multi-query attention uses one key-value head for all queries and speeds up decoding, but can lose quality. **Grouped-query attention** (GQA) uses an intermediate number [GQA]. Llama 3 uses 8 key-value heads with 32 query heads for the 8B model to "improve inference speed and to reduce the size of key-value caches" [Llama3]: each key-value head serves a group of 4 query heads, and the reference code expands them back with `repeat_kv` before the dot product [Llama3Code]. The cache is four times smaller than with 32 key-value heads.

The attention weights also shrink: $W_K$ and $W_V$ are $4096 \times 1024$ each (8 heads of 128) instead of $4096 \times 4096$, so a block has $41.9$ million attention weights instead of $4 \times 4096^2 = 67.1$ million. The main saving is the cache, which grows with every user and every token.

The cost of fewer key-value heads is some quality. [GQA] reports that multi-query attention, with a single key-value head, "can lead to quality degradation". Their recipe converts an existing multi-head checkpoint to grouped-query attention using 5% of the original pre-training compute, and they report quality close to multi-head attention with speed comparable to multi-query attention. The saving is large and the loss is small, but it is a measured trade, not a free one.

## 7. The feed-forward network, plain and gated

The FFN takes one token's vector, makes it wider, applies a non-linear function, and makes it narrow again. In the original design it is two matrices with a ReLU between them: $\text{FFN}(x) = \max(0, xW_1 + b_1)W_2 + b_2$. The width goes from $d_{model} = 512$ up to $d_{ff} = 2048$ and back [Transformer]. The same weights are used at every position, and no position sees another one here.

Modern models change the shape of this layer. A gated layer multiplies two projections of the input element by element, and one of them goes through a non-linearity. [GLU] tests variants in the Transformer feed-forward sub-layer. SwiGLU is $\left(\text{Swish}(xW) \otimes xV\right)W_2$. Meta's reference code computes it as `w2(silu(w1(x)) * w3(x))`, three matrices [Llama3Code]. The result [GLU] reports is that "some of them yield quality improvements". They offer no explanation and say so, attributing the success, in their words, "to divine benevolence".

### Why the hidden size is $8d/3$, and why Llama 3 does not use it

Three matrices instead of two cost more, so [GLU] shrinks the hidden size to keep parameters and compute equal to the ReLU baseline: from 3,072 to 2,048 when $d = 768$. The algebra is one line. The classic layer has $2 \times d \times 4d = 8d^2$ weights. A gated layer with hidden size $h$ has $3 \times d \times h$. Setting them equal gives $3dh = 8d^2$, so $h = \tfrac{8}{3}d$, which is $\tfrac{2}{3}$ of $4d$. The reference code starts from exactly that: `int(2 * (4 * dim) / 3)`, which is 10,922 for $d = 4096$ [Llama3Code].

Llama 3 8B does not use 10,922. Its published FFN size is 14,336 [Llama3], which is $3.5d$ and 1.31 times the matched size. The reference code allows a multiplier and rounds the result up to a multiple of a large power of two, and the model was evidently configured with a wider layer; its repository defaults do not say which values, and I did not find them in a source I opened. So "SwiGLU is parameter-matched" is true in [GLU]'s experiments and false for Llama 3: its FFN has 176 million weights per block, against $2 \times 4096 \times 16384 = 134$ million for a ReLU network at the classic $4d$ width. The FFN is where a Llama 3 block puts its weights, which the parameter count below makes concrete.

## 8. Add, don't replace: the residual stream

Each sub-layer's output is added to its input: $x \leftarrow x + \text{Sublayer}(x)$. Two things follow. First, every block starts from what the earlier blocks wrote, so a block can make a small correction instead of rebuilding the whole representation. Second, the input has a direct path through the whole stack, and that path has a one-line gradient argument. For one sub-layer $y = x + f(x)$,

$$\frac{\partial y}{\partial x} = I + \frac{\partial f}{\partial x}.$$

The identity $I$ is always there. Through $L$ blocks the product of such terms expands into $I$ plus terms that contain the sub-layers' derivatives, so the gradient of the loss reaches every layer, and the embeddings, along a path that no sub-layer can shrink. Without the addition the gradient would be a product of $L$ sub-layer derivatives, which can vanish or explode with depth. I measured it on GPT-2 small, with the 23-token Hamlet line and the start marker: the length of the gradient of the loss with respect to the stream (times 1,000, averaged over positions 2 onward) was 98.0 at the embeddings and 15.6, 29.4, 25.1, 21.3, 20.1, 17.2, 14.9, 11.9, 8.8, 7.0 and 5.6 entering blocks 2 to 12 (`code/l03_gpt2_grad.py`). It shrinks toward the output, partly because the stream gets longer, and it is never near zero: the signal at the embeddings is larger than anywhere in the stack.

### Measuring the stream in a real model

I ran GPT-2 small on that line, with the end-of-text marker in front, and measured the average length of each token's vector, skipping the first position, which behaves differently (see "Limits"). The code is `code/l03_stream.py`:

```python
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM
tok = AutoTokenizer.from_pretrained("gpt2")
model = AutoModelForCausalLM.from_pretrained("gpt2").eval()

text = "To be, or not to be, that is the question: Whether 'tis nobler in the mind to suffer"
ids = [tok.eos_token_id] + tok(text)["input_ids"]          # start token plus 23 tokens
captured = {}
def hook(name):
    def f(module, inputs, output):
        captured[name] = (output[0] if isinstance(output, tuple) else output).detach()
    return f
for i, block in enumerate(model.transformer.h):
    block.attn.register_forward_hook(hook((i, "attn")))
    block.mlp.register_forward_hook(hook((i, "mlp")))
with torch.no_grad():
    out = model(torch.tensor([ids]), output_hidden_states=True)
hs = out.hidden_states                        # hs[i] is the stream entering block i + 1
length = lambda v: round(v[0, 1:].norm(dim=-1).mean().item(), 1)   # mean over tokens 2 onward
for i in range(12):
    print(i + 1, "stream", length(hs[i]), "attention", length(captured[(i, "attn")]), "ffn", length(captured[(i, "mlp")]))
print("first position after blocks 3 and 11:", round(hs[3][0, 0].norm().item()), round(hs[11][0, 0].norm().item()))
print("input + attention + ffn = next input, largest difference:",
      max((hs[i] + captured[(i, "attn")] + captured[(i, "mlp")] - hs[i + 1]).abs().max().item() for i in range(11)))
```

![[diagram: 03-residual-stream | Vector lengths in GPT-2 small. The stream grows as blocks add to it. Both sub-layers write relatively small updates in the middle blocks and large ones at the end.]]

Three things stand out. The embedding is short, 5.0. Block 1 writes vectors of length 30 and 31, six times the stream it received. The stream then grows steadily, from 55 to 254, as each block adds. And for blocks 1 to 11 the input plus attention output plus feed-forward output equals the next input, with a maximum difference of 0.0. The stream really is a running sum.

## 9. Where the norm sits

Each sub-layer also has a **normalization** step, which rescales a vector so that its numbers have a steady size. **LayerNorm** subtracts the mean of a vector and divides by its standard deviation, then applies a learned gain and bias. [RMSNorm] argues that the mean subtraction is dispensable and keeps only the rescaling: divide by the root mean square, $x / \sqrt{\text{mean}(x^2) + \epsilon}$. They report comparable quality and a running-time reduction of 7% to 64% depending on the model. Llama 3's reference code uses RMSNorm [Llama3Code].

Where the norm sits matters more than which one it is. The original model normalized after the addition, **post-norm**: $\text{LayerNorm}(x + \text{Sublayer}(x))$ [Transformer]. Most current models normalize before the sub-layer and leave the stream untouched, **pre-norm**: $x + \text{Sublayer}(\text{Norm}(x))$. GPT-3 states that it uses pre-normalization [GPT3], and [GPT2Paper] says GPT-2 moved the norm to the input of each sub-block and added one more after the last block.

![[diagram: 03-norm-placement | Post-norm and pre-norm differ only in where the norm sits.]]

### The mechanism

In post-norm, the stream itself passes through a normalization after every addition, so the skip path of section 8 is not a clean identity: the identity is multiplied by the normalization's Jacobian at every block. In pre-norm the stream is never normalized inside the stack, so the identity path is exact, and each sub-layer sees a normalized copy. [PreNorm] proves with mean-field theory that at initialization, for Post-LN, the expected gradients of the parameters near the output layer are large, so a large learning rate is unstable, which is why a warm-up was needed. For Pre-LN the gradients are well behaved. Their Theorem 1 puts numbers on the last feed-forward layer: its gradient norm is $O(d\sqrt{\ln d})$ for Post-LN, independent of the number of layers $L$, and $O\!\left(d\sqrt{\ln d / L}\right)$ for Pre-LN, so it falls as the model gets deeper [PreNorm].

The reason it falls is visible in the stream. In pre-norm the stream is a sum of $L$ updates, so its length grows with depth, and the final norm divides by that length. I built both kinds of stack from the class above, with $d = 64$, 4 heads and random tokens and labels, and measured at initialization (`code/l03_prenorm.py`; my small model, five seeds). The gradient norm of the last block's second FFN matrix at $L$ = 6, 12, 24 and 48 was 0.179, 0.180, 0.217 and 0.233 for post-norm, flat to slightly rising, and 0.152, 0.124, 0.111 and 0.078 for pre-norm, falling. The pre-norm stream's length before the final norm was 9.8, 12.4, 15.3 and 23.1 at those depths, from an embedding length of 8.0. The paper's layer-by-layer pattern did not reproduce in my setup. For post-norm it reports gradients that grow toward the output; my 24-block post-norm stack rose only from 0.188 at block 1 to 0.217 at block 24. For pre-norm it reports about the same scale at every layer; my pre-norm stack fell from 0.200 at block 1 to 0.111 at block 24, larger at the early layers, which is the pattern [DeepNet] presumes behind its quality gap (below). My statistic also differs: I averaged the gradient norm of one random-label batch over five initializations of a decoder-only stack, while [PreNorm] takes the norm of the gradient averaged over mini-batches in encoder-decoder translation models. So treat my numbers as agreeing with the paper on the direction of the last-layer effect only.

Pre-norm needs a final norm: the stream that leaves the stack has grown, so one norm is applied before the output matrix. And it has a stated cost. [DeepNet] reports that Pre-LN models trained stably to 100 layers but gave 0.5 to 1.0 BLEU less than converged Post-LN models in their translation experiments, which they presume comes from larger gradients at earlier layers; their DeepNorm keeps the post-norm form with a scaled residual and special initialization, and they train to 1,000 layers. That is one group's result on machine translation. Whether pre-norm gives the best quality at the end of training in language models is not established by the sources I opened; it is established that it is easier to train.

### What about warm-up?

[PreNorm]'s abstract says that Pre-LN Transformers "without the warm-up stage can reach comparable results" in their experiments, with less training time and tuning. That is a statement about their setting. Large language models trained with pre-norm still use a warm-up: Llama 3 405B ramps up the learning rate over 8,000 steps (lecture 6 and `training-and-fine-tuning/02`). So pre-norm removes one reason for a warm-up, the large early gradients near the output, and does not make it unnecessary.

### Initialization

The residual sum has a second depth problem: $2L$ writes (two per block) add up. [GPT2Paper] scales the weights of the residual layers at initialization by $1/\sqrt{N}$, with $N$ the number of residual layers. In the code for GPT-2 in `transformers`, the output projection of each attention and MLP is initialized with a standard deviation of the base value divided by $\sqrt{2 \times n_{layer}}$, "2 residual paths per Transformer Block". In my stacks, applying the same $1/\sqrt{2L}$ to the two output matrices of every block kept the final stream length near 8.3, 8.6, 8.8 and 9.2 at $L$ = 6, 12, 24 and 48, against 9.8, 12.4, 15.3 and 23.1 without it (`code/l03_init.py`). Each write is smaller, so the sum stays at a steady size as depth grows.

## 10. From the last block to a prediction

After the last block comes one more normalization. Then each position's vector is multiplied by a matrix with $V$ rows, one per vocabulary token, to give one score per token. Those scores are the logits of lecture 2, and softmax turns them into the table. The original paper shares this output matrix with the input embedding table [Transformer]. GPT-2 small does the same: in the released weights, loaded with `transformers`, the output matrix is the embedding table. Its one table of 38.6 million numbers is 31.0% of the model's 124,439,808 parameters. Because every position's vector gets its own table, one pass over $n$ tokens gives $n$ predictions at once. A model whose input and output tables are separate pays for both. Llama 3 keeps two separate tables [Llama3Code]. For 8B, two tables of $128{,}000 \times 4{,}096$ hold 13% of its parameters; if they were shared, the 8B model would come to 7.50 billion, not 8.03 billion.

### How early does the stream "know" the answer?

After each block I applied the model's final normalization and output matrix to the stream, and measured the loss on the next tokens of the Hamlet line:

| Blocks applied | 1 | 4 | 7 | 9 | 10 | 11 | 12 (the real output) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Loss (nats per token) | 7.86 | 8.40 | 7.32 | 6.08 | 5.41 | 4.09 | 3.49 |

The loss does not fall smoothly. It stays high through the early blocks and then drops in the last few. Reading it as "the stream is a draft of the answer that later blocks refine" overreads the probe. Decoding the middle of a network with the final norm and output matrix is the **logit lens**, and early layers were never trained to be read that way. [TunedLens] reports that the logit lens is often brittle, failing to give plausible predictions for models such as BLOOM and GPT-Neo, and hard to interpret even where it works, because features may be represented differently at different layers (representational drift). Their fix trains a small affine map per layer. My table says how the plain probe behaves on one sentence in one model; it does not say what the middle layers contain.

## 11. Counting parameters

Every weight lives in a matrix, so size is easy to count. In the original design the attention matrices $W_Q, W_K, W_V, W_O$ are each $d \times d$, which gives $4d^2$. The FFN has two matrices of $d \times 4d$, which gives $8d^2$. A block therefore holds about $12d^2$ weights, and a model of $L$ blocks holds about $12Ld^2$, plus the embedding table of $V \times d$ [ScalingLaws]. That rule is right for GPT-2 and GPT-3. It is off for any grouped-query or gated model: a Llama 3 8B block has 218,103,808 matrix weights against $12 \times 4096^2 = 201{,}326{,}592$. Use the shapes of the model, not the rule:

![[diagram: 03-param-share | Most of a block's weights are in the feed-forward layer.]]

```python
def count(L, d, d_ff, n_heads, n_kv, vocab, gated=True, tied=False):
    """Matrix weights only (no norms or biases): attention + feed-forward per block, plus the embedding table(s)."""
    dh = d // n_heads
    attn = 2 * d * d + 2 * d * n_kv * dh                 # W_Q and W_O are d x d; W_K and W_V are d x (n_kv * dh)
    ffn = (3 if gated else 2) * d * d_ff                 # SwiGLU has three matrices, the classic FFN two
    emb = (1 if tied else 2) * vocab * d
    return L * (attn + ffn), emb, attn, ffn

# (name, L, d, d_ff, heads, kv heads, vocab, gated, tied)
models = [("GPT-2 small", 12, 768, 3072, 12, 12, 50257, False, True),
          ("GPT-3 175B", 96, 12288, 4 * 12288, 96, 96, 50257, False, True),
          ("Llama 3 8B", 32, 4096, 14336, 32, 8, 128000, True, False),
          ("Llama 3 70B", 80, 8192, 28672, 64, 8, 128000, True, False),
          ("Llama 3 405B", 126, 16384, 53248, 128, 8, 128000, True, False)]
for name, *cfg in models:
    blocks, emb, attn, ffn = count(*cfg)
    print(f"{name:13} blocks {blocks / 1e9:8.3f}B + embeddings {emb / 1e9:6.3f}B = {(blocks + emb) / 1e9:8.3f}B   (12*L*d^2 = {12 * cfg[0] * cfg[1] ** 2 / 1e9:8.3f}B)")
```

| Model | Blocks | Embeddings | Computed | Reported | $12Ld^2$ |
|---|---:|---:|---:|---:|---:|
| GPT-2 small | 0.085B | 0.039B (tied) | 0.124B | 124M [GPT2Card] | 0.085B |
| GPT-3 175B | 173.946B | 0.618B (tied) | 174.564B | 175.0B [GPT3] | 173.946B |
| Llama 3 8B | 6.979B | 1.049B | 8.028B | "8B" | 6.442B |
| Llama 3 70B | 68.451B | 2.097B | 70.548B | "70B" | 64.425B |
| Llama 3 405B | 401.647B | 4.194B | 405.841B | "405B" | 405.874B |

The computed counts are within 0.5% of the model names. The vocabulary is the 128,000 of [Llama3]'s Table 3. For GPT-2 small, norms and biases add the rest of the 124,439,808: 9,984 non-matrix parameters per block, 0.14% of the block (I counted them in the loaded model). Note the 405B row: the $12Ld^2$ rule happens to land within 0.01% of the true count there, because the savings from grouped-query attention and the extra weight of the gated layer almost cancel. That is a coincidence of those shapes, not a reason to trust the rule.

Where the weights are: in GPT-2 small the FFN holds 66.7% of a block's matrix weights, and in Llama 3 8B 80.8%. [Geva] notes that feed-forward layers hold two thirds of a transformer's parameters, matching GPT-2 small. For total memory, parameters are only the start: serving in 16-bit takes 2 bytes per parameter plus the KV cache (lecture 4), and training with an AdamW-style optimizer takes about 16 bytes per parameter in the ZeRO accounting, before activations (`training-and-fine-tuning/02`). A mixture-of-experts layer replaces the FFN with many, so total and active parameters differ (`new-architectures-test-time-reasoning/08`).

## 12. Where the compute goes

[ScalingLaws] counts the work in a forward pass. For a model with $N$ non-embedding parameters, each token costs about $2N$ floating-point operations, one multiply and one add for each parameter, plus a term for attention over the context: $2 \times n_{layer} \times n_{ctx} \times d_{attn}$, where $n_{ctx}$ is the number of positions attended over and $d_{attn}$ is the total width of the attention. Their Table 1 gives $N = 2 d_{model} n_{layer}(2 d_{attn} + d_{ff})$, which for $d_{attn} = d$ and $d_{ff} = 4d$ is the $12Ld^2$ above. The ratio of the context term to the weight term is $n_{ctx} / (12 d)$.

Plug in numbers. GPT-2 small, with $n = 1{,}024$ and $d = 768$: the ratio is 0.11. The context-dependent part is about a ninth of the weight work. A model with $d = 4{,}096$ at $n = 8{,}192$: 0.17. At $n = 32{,}768$: 0.67. The paper says that when $d_{model} > n_{ctx}/12$ the context term is a small fraction of the total. The count assumes full multi-head attention and ignores the savings from fewer key-value heads. It shows that attention's cost per token grows with the context, and that for modest contexts the weights dominate. Lecture 4 follows the context term.

## 13. Why stack blocks at all

One block lets each position read from earlier ones once. Depth buys repeated rounds, where later blocks read what earlier blocks wrote. [Elhage] studied small attention-only models and found that a one-layer model behaves like an ensemble of bigram and "skip-trigram" statistics. Induction heads, which complete patterns like [A][B] ... [A] followed by [B], "only develop in models with at least two attention layers". Two heads composed across layers can do what no single head can. That is a result about those toy models. It shows why depth matters in principle, not how many blocks a given task needs.

[Olsson] extends the claim to large models, in careful words: "preliminary and indirect evidence for a hypothesis that induction heads might constitute the mechanism for the majority of all in-context learning in large transformer models". Induction heads form at the same point in training as a sudden jump in in-context learning ability. Treat "induction heads explain in-context learning" as a strong, partly tested hypothesis, not a settled fact.

## Worked example

Part A is a block small enough to compute by hand. It is not a trained model, and its weights are small integers chosen so that every number is easy to check. Its only job is to show the order of operations: normalize, attend (with the mask), add, normalize, expand, contract, add. Part B then uses the published sizes of a real model to show that the parameter count follows from the shapes alone.

**Part A. One block on three tokens.** Use a width of $d = 4$, one head with $d_k = 2$, and an FFN hidden size of 6. The inputs are

$$X = \begin{bmatrix} 1&0&2&0 \\ 0&1&0&2 \\ 1&1&1&1 \end{bmatrix}$$

Normalize each row by dividing it by its root mean square. Row 3 already has RMS 1. Rows 1 and 2 have RMS $\sqrt{5/4} = 1.118$, so row 1 becomes $[0.894, 0, 1.789, 0]$. Multiply by $W_Q, W_K, W_V$. For token 3 and the three tokens it can see:

| | Query / Key / Value |
|---|---|
| $q_3$ | $[2, 2]$ |
| $k_1, k_2, k_3$ | $[0.89, 1.79]$, $[1.79, 0.89]$, $[2, 2]$ |
| $v_1, v_2, v_3$ | $[2.68, 1.79]$, $[0, 0.89]$, $[2, 2]$ |

Scores: $q_3 \cdot k_j / \sqrt{2}$ gives $3.79,\ 3.79,\ 5.66$. Token 3 is the last row, so the mask hides nothing from it; for token 1 the mask would set the scores for keys 2 and 3 to $-\infty$, leaving the single weight 1. Softmax gives weights $0.12,\ 0.12,\ 0.76$. The mixed value is $0.12 v_1 + 0.12 v_2 + 0.76 v_3 = [1.84, 1.84]$. A matrix $W_O$ maps this back to width 4: $[1.84, 1.84, 1.84, 1.84]$. First residual add: $x_3 + [1.84 \times 4] = [2.84, 2.84, 2.84, 2.84]$.

Second sub-layer: normalize to $[1,1,1,1]$, expand to 6 numbers, $[2, 0, 2, 0, 0, 0]$ (none is negative here, so the ReLU changes nothing), project back to width 4 to get $[1, 0, 1, 0]$, and add. The output for token 3 is $[3.84, 2.84, 3.84, 2.84]$. Same shape in, same shape out.

```python
import numpy as np
def rms(x): return x / np.sqrt((x**2).mean(-1, keepdims=True) + 1e-6)
X  = np.array([[1,0,2,0],[0,1,0,2],[1,1,1,1]], float)
Wq = np.array([[1,0],[0,1],[1,0],[0,1]], float)
Wk = np.array([[1,0],[0,1],[0,1],[1,0]], float)
Wv = np.array([[1,0],[0,1],[1,1],[0,0]], float)
Wo = np.array([[1,0,0,1],[0,1,1,0]], float)
W1 = np.array([[1,0,1,0,-1,0],[0,1,0,1,0,-1],[1,-1,0,0,1,0],[0,0,1,-1,0,1]], float)
W2 = np.array([[1,0,0,0],[0,1,0,0],[0,0,1,0],[0,0,0,1],[1,0,1,0],[0,1,0,1]], float) * 0.5
N = rms(X); Q, K, V = N @ Wq, N @ Wk, N @ Wv
S = Q @ K.T / np.sqrt(2)
S[np.triu(np.ones((3, 3)), 1).astype(bool)] = -np.inf     # a token cannot see later tokens
A = np.exp(S - S.max(1, keepdims=True)); A /= A.sum(1, keepdims=True)
H = X + (A @ V) @ Wo                                       # attention, add back
Y = H + np.maximum(rms(H) @ W1, 0) @ W2                    # feed-forward, add back
print(A[2].round(3), Y[2].round(3))
```

**Part B. Count Llama 3 8B.** From Table 3 of [Llama3]: 32 layers, $d = 4{,}096$, FFN 14,336, 32 heads (so each head has $4096 / 32 = 128$ dimensions), 8 key-value heads, vocabulary 128,000.

- Attention: $W_Q$ and $W_O$ are $4096 \times 4096$ each. $W_K$ and $W_V$ are $4096 \times 1024$ each (8 heads × 128). Total $2 \times 16{,}777{,}216 + 2 \times 4{,}194{,}304 = 41{,}943{,}040$.
- FFN: three matrices of $4096 \times 14336$: $176{,}160{,}768$.
- One block: $218{,}103{,}808$. Times 32: $6{,}979{,}321{,}856$.
- Embeddings: the reference code keeps separate input and output tables [Llama3Code]: $2 \times 128{,}000 \times 4{,}096 = 1{,}048{,}576{,}000$.
- Total, matrices only: $8{,}027{,}897{,}856$, about $8.03 \times 10^9$ (the small norm weights add a few hundred thousand).

That matches the name "8B", and the code in section 11 gives 70.55B and 405.84B for the other two sizes. Three for three.

## Limits and open questions

**What each sub-layer "does" is an interpretation.** "Attention moves information and the FFN processes it" is the standard summary. [Elhage] gives the clearest version: attention heads read from one token's stream and write to another's. The same paper says its authors had "much less success in understanding MLP layers" than attention, and their detailed results are for small models with only attention layers. For the FFN, [Geva] reports that feed-forward layers operate as key-value memories: each key matches textual patterns in training examples and each value pushes probability toward the tokens that follow them, with lower layers catching shallow patterns and upper layers more semantic ones. Established: the architecture, its arithmetic, and that these readings hold in the cases studied. Contested: how much of a large model's behavior the memory reading explains. These describe what trained weights do, not facts about the design, which says only "mix across positions" and "transform each position".

**Pre-norm against post-norm is not settled by one paper.** [PreNorm] shows that Pre-LN trains without warm-up and gives comparable results on the tasks they test. [DeepNet] reports a quality gap for Pre-LN in translation and proposes a fix. Neither settles which is best at the end of training in language models. The accurate statement is that pre-norm became common because it is easier to train.

**The first position is special.** When I measured vector lengths in GPT-2 small, the first position was far larger than the rest. After block 3, its vector had length 2,579 against a mean of 62 for the others. After block 11 it was 3,158 against 254. That position is the end-of-text marker I placed in front. Large, fixed-looking activations at the start of a sequence are a known effect that later work connects to attention going to the first token. I measured the size, not the cause. Lecture 4 discusses where attention goes.

**Circuits and induction heads.** The cleanest mechanistic results come from small models: [Elhage] studied transformers with two layers or fewer and no feed-forward layers, and the authors say they do not apply their insights to larger models in that paper; they also write that "we remain a very long way from being able to fully reverse engineer such models". [Olsson]'s large-model case is a hypothesis.

**The logit-lens table** (section 10) is a plain probe that is known to be brittle; do not read it as what the middle layers hold.

**How real blocks differ from the paper.** The original describes an encoder and a decoder. Many modern language models keep only the decoder and drop cross-attention [Elhage]. Normalization moved to pre-norm [GPT3, PreNorm]; the paper's sinusoidal position signal gave way to rotary embeddings in Llama 3 (next lecture) [Llama3]; the FFN became gated and attention uses fewer key-value heads [GLU, Llama3]. GPT-3 differs from the dense picture: it "use[s] alternating dense and locally banded sparse attention patterns in the layers" [GPT3], so not every block in a model has to be the same.

**What the toy leaves out.** The worked example used one head, integer weights, a ReLU, and no learned norm gain. Real blocks have many heads mixed by $W_O$, learned weights, and widths of thousands. A trained block's attention weights are rarely as tidy as 0.12, 0.12 and 0.76; lecture 4 measures real ones.

**Open.** I opened no source that measures how many blocks of a trained model could be removed without loss. How much of the FFN's width is used, and whether the pre-norm stream's growth in length hurts later layers, are studied but not settled by the sources opened here. What can be stated with confidence is the structure: a stack of identical-shaped blocks that each add to a shared stream.

## In practice

**Check any model card against its architecture.** This is the most useful habit from this lecture. Take the layers, width, feed-forward size, head counts and vocabulary, compute the parameter count with the shapes (not $12Ld^2$), and compare it with the stated size. A close match, as with the three Llama 3 sizes, means a standard dense block. A large gap points at something else: shared input and output tables, a mixture-of-experts layer, or a feed-forward size you misread. It takes a minute.

**Read a config file with this lecture in mind.** The fields map to what you have seen: `n_layer` or `num_hidden_layers` is $L$; `hidden_size` or `n_embd` is $d$; `intermediate_size` is $d_{ff}$ (a gated model has three matrices of it); `num_attention_heads` and `num_key_value_heads` are $h$ and the key-value head count; `vocab_size`; and `tie_word_embeddings` says whether the output matrix is the embedding table. The key-value head count sets the cache.

**Budget memory with rules, then measure.** Serving in 16-bit: 2 bytes per parameter for weights, plus the KV cache per token and per user (lecture 4). Fine-tuning with AdamW in mixed precision: about 16 bytes per parameter for weights, gradients and optimizer state before activations (`training-and-fine-tuning/02`).

**Code-review checklist for a block.**

- Pre-norm: the norm is inside the residual branch, and there is a final norm before the output matrix.
- The mask is applied to the scores before the softmax, with $-\infty$ (or a verified equivalent), and no row can be fully masked.
- The softmax runs over the key axis and, in half precision, in a safe dtype (the max is subtracted inside the library; check your own).
- Heads are cut with `view` and `transpose` and merged with `transpose` and `reshape`; shapes are asserted in a test.
- A leakage test: change the last token and assert that earlier outputs are identical.
- A comparison test against `scaled_dot_product_attention`.
- Residual projections are initialized with the $1/\sqrt{2L}$ scale for deep stacks.
- Grouped-query attention: the key-value head count divides the query head count, and cached keys and values have the smaller shape.

**A common mistake.** Using $12Ld^2$ on a Llama-family model: the answer is off by 8% for 8B, and it lands near the right number for 405B by coincidence (section 11).

## Explain it back

<details><summary>Prompt: Explain to a colleague how multi-head causal self-attention works, shape by shape.</summary>

A good explanation covers:

- The input $(B, T, d)$ and one matrix giving $q$, $k$, $v$, each cut into $h$ heads of width $d/h$ to give $(B, h, T, d_h)$.
- Scores $q k^\top / \sqrt{d_h}$ of shape $(B, h, T, T)$, then the mask, then the softmax over the last (key) axis.
- Weights times values gives $(B, h, T, d_h)$; the heads are merged back to $(B, T, d)$ and multiplied by $W_O$.
- That the parameter count is $4d^2$ however many heads, and that the output has the input's shape, so blocks stack.

</details>

<details><summary>Prompt: Explain the causal mask and why it is applied before the softmax.</summary>

A good explanation covers:

- Why it exists: position $t$ must not read token $t+1$, or training would be a copy; the mask also makes one pass equal $n$ separate prefix passes.
- The mechanism: set scores above the diagonal to $-\infty$, so the weights are exactly zero and the rest of the row renormalizes.
- What goes wrong if you zero after the softmax: rows that no longer sum to 1.
- The all-masked row: $0/0$ gives NaN with $-\infty$, a uniform weight with the most negative finite number; both are bugs unless the row is discarded.
- The test: change a later token and check earlier outputs do not move.

</details>

<details><summary>Prompt: Explain why blocks add their output to their input, and what pre-norm changes.</summary>

A good explanation covers:

- The gradient of $x + f(x)$ is $I + \partial f / \partial x$, so an identity path carries the gradient through every block.
- Post-norm puts the normalization on that path; pre-norm leaves the stream untouched and needs a final norm.
- The result in [PreNorm]: for post-norm the last-layer gradient does not shrink with depth, for pre-norm it falls, which makes large learning rates safer at the start.
- The caveats: warm-up is still used in large pre-norm runs, and one group reports a quality cost for pre-norm.
- The GPT-2 initialization that scales residual writes by $1/\sqrt{2L}$.

</details>

<details><summary>Prompt: Explain how to count a model's parameters from its configuration, and where $12Ld^2$ fails.</summary>

A good explanation covers:

- Attention: $2d^2$ for $W_Q$ and $W_O$, plus $2 \times d \times (\text{kv heads} \times d_h)$ for $W_K$ and $W_V$.
- FFN: two matrices of $d \times d_{ff}$, or three for a gated layer.
- Embeddings: one table if tied, two if not; the output matrix is the same size as the input table.
- Why $12Ld^2$ works for GPT-2 and GPT-3 and fails for grouped-query, gated models.
- The model-card check: compute, compare, and investigate a gap.

</details>

## Interview questions

<details><summary>Question: Write multi-head causal self-attention in PyTorch and state every tensor shape.</summary>

**Model answer.** Take $x$ of shape $(B, T, d)$. One linear layer maps $d$ to $3d$; split into $q$, $k$, $v$, each $(B, T, d)$. View each as $(B, T, h, d_h)$ and transpose to $(B, h, T, d_h)$. Scores are $q k^\top / \sqrt{d_h}$, shape $(B, h, T, T)$. Build a boolean upper-triangular mask and fill those scores with $-\infty$. Softmax over the last axis. Multiply by $v$ to get $(B, h, T, d_h)$, transpose to $(B, T, h, d_h)$, reshape to $(B, T, d)$, and apply the output projection. I would test it against `F.scaled_dot_product_attention(is_causal=True)`; in my run the difference was 1.8e-07. And I would check that changing the last token leaves earlier outputs unchanged.

**Weak answer.** Describing single-head attention in NumPy and saying "then you do it for each head in a loop." That misses the batched reshape, the head dimension and the merge, which is what the question asks for.

**Follow-up: Why `reshape` and not `view` when merging heads?** After `transpose` the tensor is not contiguous in memory, and `view` requires a compatible layout; `reshape` copies if it must.

</details>

<details><summary>Question: Why divide the scores by $\sqrt{d_k}$?</summary>

**Model answer.** If the components of $q$ and $k$ are independent with mean 0 and variance 1, then $q \cdot k$ has variance $d_k$. Large scores saturate the softmax, which becomes nearly one-hot, and the gradients through it are tiny. Dividing by $\sqrt{d_k}$ restores unit variance. In my simulation with 16 random keys and $d_k = 64$, the largest softmax weight averaged 0.84 without scaling and 0.24 with it; uniform would be 0.0625. The variance table was 4.01, 64.01 and 1,027.48 for $d_k$ of 4, 64 and 1,024, and 1.00 after scaling.

**Weak answer.** "To keep the numbers small." It does not say why that matters (softmax saturation and vanishing gradients) or that it is a variance argument.

**Follow-up: When does the argument fail?** It assumes unit-variance $q$ and $k$, true at initialization and not after training. A vision model of about 8B parameters diverged from very large attention logits and was fixed with query/key normalization [ViT22B].

</details>

<details><summary>Question: How does the causal mask work? What goes wrong if a row is fully masked?</summary>

**Model answer.** Before the softmax, add $-\infty$ to the scores above the diagonal. The exponentials of those are exactly zero, so the weights are zero, and the softmax's denominator sums only over visible positions, so each row still sums to 1. Zeroing after the softmax would leave rows summing to less than 1 (0.317 in my example). The mask makes position $t$ depend only on tokens up to $t$, which is why one forward pass gives $n$ valid training signals. A fully masked row (from a padding mask) has all scores at $-\infty$, so the softmax is $0/0$: NaN, which then spreads. Using the most negative float instead gives a uniform weight over positions that should be invisible. Either way, discard that row's output or avoid creating such rows.

**Weak answer.** "It sets future tokens to zero." That is the effect, but it misses why $-\infty$ before the softmax, the renormalization, and the edge case.

**Follow-up: How would you test for leakage?** Change one token, and assert that the outputs at all earlier positions are bit-for-bit identical. In my layer, positions 1 to 4 changed by exactly 0.0.

</details>

<details><summary>Question: Pre-norm or post-norm: what is the mechanism, and is there a downside?</summary>

**Model answer.** Post-norm normalizes after the addition, $\text{LN}(x + f(x))$, so the residual path passes through a normalization at every block. Pre-norm normalizes the input of the sub-layer, $x + f(\text{LN}(x))$, so the residual path is an exact identity and the gradient of $x + f(x)$, $I + \partial f / \partial x$, always has its identity term. [PreNorm] proves that at initialization the last-layer gradient is $O(d\sqrt{\ln d})$ for post-norm regardless of depth and $O(d\sqrt{\ln d / L})$ for pre-norm, so pre-norm tolerates large learning rates without warm-up in their experiments. In pre-norm the stream grows with depth, so a final norm is needed before the output matrix. Downsides: large runs still use a warm-up (Llama 3 405B: 8,000 steps), and [DeepNet] reports a 0.5 to 1.0 BLEU deficit against converged post-norm in translation, with a post-norm variant that trains 1,000 layers.

**Weak answer.** "Pre-norm is better, so everyone uses it." It is easier to train; its effect on final quality is not settled, and the claim that it removes warm-up is limited to one paper's setting.

**Follow-up: Why scale residual weights by $1/\sqrt{2L}$ at initialization?** Each block makes two writes, and $2L$ writes add up. Scaling keeps the stream's length from growing with depth: in my stacks it stayed near 8.3 to 9.2 across $L$ = 6 to 48, against 9.8 to 23.1 unscaled.

</details>

<details><summary>Question: Count the parameters of Llama 3 8B. Why does $12Ld^2$ not give the answer?</summary>

**Model answer.** Per block: $W_Q$ and $W_O$ are $4096^2$ each; $W_K$ and $W_V$ are $4096 \times 1024$ each because there are 8 key-value heads of 128; that is 41,943,040. The gated FFN has three matrices of $4096 \times 14336$: 176,160,768. One block is 218,103,808, times 32 is 6.979B. Add two separate embedding tables of $128{,}000 \times 4{,}096$, 1.049B, for 8.03B total, matching the name. $12Ld^2$ assumes full multi-head attention ($4d^2$) and a ReLU FFN at $4d$ ($8d^2$); here attention is smaller and the FFN larger, so it gives 6.44B for the blocks, 8% under. For 405B it is within 0.01% only because the errors cancel.

**Weak answer.** Applying $12Ld^2$ and adding the embeddings, or forgetting that Llama 3 has separate input and output tables (shared tables would give 7.50B).

**Follow-up: What would a gap of several billion tell you?** A different architecture: a mixture-of-experts layer, shared tables, or a misread feed-forward size.

</details>

<details><summary>Question: Why is the hidden size of a gated feed-forward layer $8d/3$, and why does Llama 3 8B use 14,336?</summary>

**Model answer.** The classic FFN has $2 \times d \times 4d = 8d^2$ weights. A gated layer has three matrices, $3 \times d \times h$. Equal parameters means $h = 8d/3$, or $\tfrac{2}{3}$ of $4d$; [GLU] used 2,048 for 3,072. The Llama reference code starts from `int(2 * 4d / 3)`, 10,922 for $d = 4096$. Llama 3 8B's published 14,336 is 3.5 times $d$, 1.31 times that: the model was configured with a wider FFN and a rounding to a large multiple, so it is not parameter-matched to a $4d$ ReLU layer (176M against 134M weights per block).

**Weak answer.** "SwiGLU keeps the parameter count the same, so Llama's FFN is $4d$." That is true in [GLU]'s experiments and false for Llama 3, which is the point of the question.

**Follow-up: Why would anyone add a gate?** [GLU] found quality gains and offered no explanation ("divine benevolence"); it is an empirical result.

</details>

<details><summary>Question: What are multi-query and grouped-query attention, and what do they save?</summary>

**Model answer.** In multi-head attention every head has its own query, key and value. Multi-query attention shares one key and value head across all query heads; grouped-query attention shares each key-value head across a group of query heads, an intermediate number. During generation the model caches keys and values for all earlier tokens, and the cache size is set by the number of key-value heads, so fewer heads mean a smaller cache and faster decoding. Llama 3 8B uses 8 key-value heads for 32 query heads: a cache four times smaller than 32 key-value heads, and 41.9M attention weights per block against 67.1M. The cost is some quality: [GQA] says multi-query can degrade quality and reports that a multi-head checkpoint can be converted with 5% of the original pre-training compute with quality close to multi-head attention.

**Weak answer.** "GQA makes attention cheaper." The main saving is cache memory and bandwidth during decoding; the compute of the score table is unchanged.

**Follow-up: How does the model use the shared heads?** Each key-value head is repeated for its group of query heads before the dot product (`repeat_kv` in Meta's code).

</details>

## Check yourself

<details><summary>Which sub-layer moves information between positions, and which one does not?</summary>Attention is the only sub-layer that lets one position read from another. The feed-forward network works on each position separately, with the same weights at every position.</details>

<details><summary>Why is the mask applied before the softmax, not after?</summary>Minus infinity before the softmax gives exactly zero weight and the remaining weights still sum to 1. Zeroing after the softmax leaves rows that sum to less than 1 (0.317 in the example); renormalizing afterward gives the same result as masking before.</details>

<details><summary>In the worked example, why does token 3 give weight 0.76 to itself?</summary>Its query $[2, 2]$ lines up best with its own key $[2, 2]$. The score $5.66$ is clearly above the two scores of $3.79$, and softmax turns that gap into a weight of 0.76 against 0.12 each.</details>

<details><summary>A dense model of the original design has 40 layers and width 5,120. Estimate its non-embedding parameters, and say when the estimate is wrong.</summary>$12Ld^2 = 12 \times 40 \times 5120^2 = 12.6$ billion, assuming full multi-head attention ($4d^2$) and a ReLU feed-forward layer at $4d$ ($8d^2$). It is wrong for grouped-query attention and gated feed-forward layers, as in Llama 3 8B, where it is 8% low.</details>

<details><summary>Where do most of a block's parameters sit?</summary>In the feed-forward layer. In GPT-2 small it holds 66.7% of the block's weight matrices, and in Llama 3 8B 80.8%. Grouped-query attention makes the attention share smaller.</details>

## References
