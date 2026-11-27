---
format: 2
course: how-language-models-work
order: 4
slug: attention-position-context-limits
title: Attention, position, and context limits
promise: Explain how a model learns token order, prove that rotary embeddings make scores depend on distance, choose a way to extend a trained window, and say why a long window is not a reliable memory.
visibility: public
video: false
minutes: 55
objectives:
  - Explain why attention without position information cannot tell order, and why a causal model can still recover some position.
  - Prove in two lines that a rotary embedding makes an attention score depend on position only through the distance between two tokens.
  - Compare position interpolation, NTK-aware scaling, YaRN and a larger base for extending a trained window, and say what each costs.
  - Compute the reach of sliding-window attention and the size of the attention table for a given context length.
  - Name three different limits on a model's usable context, say what evidence supports each, and say what to change in a retrieval system that misses facts in long prompts.
prerequisites: [text-becomes-tokens, next-token-prediction, one-transformer-block]
sources:
  - { id: Transformer, title: "Attention Is All You Need (arXiv 1706.03762v7)", url: "https://arxiv.org/abs/1706.03762", used_for: "sections 3.5 and 4 (positional encoding, why sinusoids, attention cost per layer)" }
  - { id: RoPE, title: "RoFormer: Enhanced Transformer with Rotary Position Embedding (arXiv 2104.09864)", url: "https://arxiv.org/abs/2104.09864", used_for: "sections 3.2-3.4 (the 2-D rotation, the general block-diagonal form and equation 16, orthogonality, long-term decay)" }
  - { id: YaRN, title: "YaRN: Efficient Context Window Extension of Large Language Models (Peng et al., arXiv 2309.00071)", url: "https://arxiv.org/abs/2309.00071", used_for: "sections 2-3 (wavelength, PI, NTK-aware, NTK-by-parts, the attention temperature, the 10x and 2.5x claim)" }
  - { id: ScalingRoPE, title: "Scaling Laws of RoPE-based Extrapolation (Liu et al., ICLR 2024, arXiv 2310.05209)", url: "https://arxiv.org/abs/2310.05209", used_for: "abstract and section 3 (smaller or larger base after fine-tuning, the critical dimension)" }
  - { id: PI, title: "Extending Context Window of Large Language Models via Position Interpolation (arXiv 2306.15595)", url: "https://arxiv.org/abs/2306.15595", used_for: "abstract (down-scaling position indices, 1,000 steps, the 600 times smaller bound)" }
  - { id: ALiBi, title: "Train Short, Test Long: Attention with Linear Biases Enables Input Length Extrapolation (arXiv 2108.12409)", url: "https://arxiv.org/abs/2108.12409", used_for: "abstract and introduction (linear bias on scores, extrapolation result)" }
  - { id: NoPos, title: "Transformer Language Models without Positional Encodings Still Learn Positional Information (Haviv et al., arXiv 2203.16634)", url: "https://arxiv.org/abs/2203.16634", used_for: "abstract and Table 1 (perplexity without position encoding; the number-of-predecessors conjecture)" }
  - { id: NoPE, title: "The Impact of Positional Encoding on Length Generalization in Transformers (Kazemnejad et al., arXiv 2305.19466)", url: "https://arxiv.org/abs/2305.19466", used_for: "abstract and setup (five encodings, models of about 107M parameters, NoPE length generalization)" }
  - { id: Mistral, title: "Mistral 7B (Jiang et al., arXiv 2310.06825)", url: "https://arxiv.org/abs/2310.06825", used_for: "section 2 (sliding window attention, the W x k reach, the rolling buffer cache)" }
  - { id: Longformer, title: "Longformer: The Long-Document Transformer (Beltagy et al., arXiv 2004.05150)", url: "https://arxiv.org/abs/2004.05150", used_for: "abstract (local windowed attention with task-motivated global attention, linear scaling)" }
  - { id: Flash, title: "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness (Dao et al., arXiv 2205.14135)", url: "https://arxiv.org/abs/2205.14135", used_for: "abstract (IO-aware exact attention using tiling)" }
  - { id: Sinks, title: "Efficient Streaming Language Models with Attention Sinks (arXiv 2309.17453)", url: "https://arxiv.org/abs/2309.17453", used_for: "abstract, introduction and Table 2 (attention sink, window attention failure, four initial tokens)" }
  - { id: LostMiddle, title: "Lost in the Middle: How Language Models Use Long Contexts (arXiv 2307.03172)", url: "https://arxiv.org/abs/2307.03172", used_for: "abstract, section 2.3 and appendix tables (accuracy by position, closed-book baseline), section 4 (encoder-decoder, instruction tuning, query-aware contextualization)" }
  - { id: RULER, title: "RULER: What's the Real Context Size of Your Long-Context Language Models? (arXiv 2404.06654)", url: "https://arxiv.org/abs/2404.06654", used_for: "abstract (claimed against effective context length)" }
  - { id: Llama3, title: "The Llama 3 Herd of Models (arXiv 2407.21783)", url: "https://arxiv.org/abs/2407.21783", used_for: "section 3.2 (RoPE base 500,000) and section 3.4.2 (staged long-context pre-training to 128K)" }
  - { id: Llama3Code, title: "Llama 3 reference implementation (model.py)", url: "https://github.com/meta-llama/llama3/blob/main/llama/model.py", used_for: "precompute_freqs_cis and apply_rotary_emb: rotation of adjacent pairs as complex numbers" }
  - { id: HFLlama, title: "Hugging Face Transformers 5.24.0, modeling_llama.py and modeling_rope_utils.py (read from the installed package, 25 Nov 2026)", url: "https://github.com/huggingface/transformers/blob/main/src/transformers/models/llama/modeling_llama.py", used_for: "rotate_half (first half against second half); the yarn rope function" }
  - { id: GPT2Card, title: "GPT-2 model card (openai-community/gpt2)", url: "https://huggingface.co/openai-community/gpt2", used_for: "1,024-token inputs; the model I ran for every measurement" }
  - { id: Elhage, title: "A Mathematical Framework for Transformer Circuits (Elhage et al., 2021)", url: "https://transformer-circuits.pub/2021/framework/index.html", used_for: "section on primarily positional attention heads in one-layer models" }
checked: 2026-11-25
---
## In brief

Imagine a sentence written on index cards, one word per card, and then thrown in a pile. A reader who can look at any card in the pile, as many times as they like, could still not tell the story. The words are all there. Their order is gone. "Dog bites man" and "man bites dog" make the same pile.

A language model's attention is like that reader. It can look at any earlier word, but by itself it has no idea which word came first. So the model must be told. There are two common ways. One is to write a position number on every card. The other is to turn each card by an angle that depends on where it sits, so that the angle between two cards tells how far apart they are.

Then there is the limit of the table. A model is trained on stretches of text of some length. Past that length it is in unknown territory, and there are tested ways to stretch it, each with a price. Every new word also adds a new row to the table of who-looks-at-whom, and the table grows with the square of the length.

Fitting in the window does not mean being used well. When researchers hid one useful fact at different places in a long prompt, models found it best at the start and at the end and worst in the middle, sometimes worse than if they had been shown nothing at all.

So treat a long context as a large desk, not a good memory. Things on it can be found, but not equally well everywhere. The analogy breaks here: a real reader skims, with eyes and a sense of time. The model reads every card in parallel, and its habit of favoring the start and end is learned from data, not a result of tired eyes. A causal model is also not quite the pile of cards: because it may look only backward, it can recover some sense of position by counting, as section 1 shows.

## 1. Attention cannot tell order

Take attention as lecture 3 defined it, and feed it the same tokens in a different order. Without a mask, the output rows are the input permutation's rows: the layer is **permutation equivariant**. A one-line proof: if $P$ is a permutation matrix, then replacing $X$ by $PX$ replaces the scores $XW_Q W_K^\top X^\top$ by $P(\cdot)P^\top$, and the softmax acts on each row, so the weights become $P \,\text{softmax}(\cdot)\, P^\top$, and the output becomes $P$ times the old output. Attention treats its input as a set. I checked it with random vectors:

```python
import torch
torch.manual_seed(0)
x = torch.randn(5, 8, dtype=torch.float64); Wq, Wk, Wv = (torch.randn(8, 8, dtype=torch.float64) for _ in range(3))
def attend(x, causal=False):
    s = (x @ Wq) @ (x @ Wk).T / 8 ** 0.5
    if causal: s = s.masked_fill(torch.triu(torch.ones(5, 5, dtype=torch.bool), 1), float("-inf"))
    return s.softmax(-1) @ (x @ Wv)
p = torch.randperm(5)
print("no mask: max |attend(permuted x) - permuted attend(x)| =", (attend(x[p]) - attend(x)[p]).abs().max().item())
print("causal mask: the same difference =", (attend(x[p], True) - attend(x, True)[p]).abs().max().item())
```

Without the mask the difference was $8.9 \times 10^{-16}$, rounding. With the causal mask of lecture 3 it was 8.19. That is a problem for language without a remedy and an opening with one. The problem: "the cat chased the dog" and "the dog chased the cat" contain the same tokens, and the original paper states that since the model has no recurrence and no convolution, "we must inject some information about the relative or absolute position" of the tokens [Transformer]. The opening: the causal mask itself carries order, because token $k$ can see exactly $k$ positions. Section 8 returns to what that is worth.

## 2. Adding a position vector

The simplest remedy is to add a vector $p$ for each position to the token's vector before the first block. [Transformer] used fixed sine and cosine waves of different frequencies. For dimension pair $i$ at position $pos$, $PE(pos, 2i) = \sin(pos / 10000^{2i/d})$ and $PE(pos, 2i+1) = \cos(pos / 10000^{2i/d})$. The paper chose it because "for any fixed offset $k$, $PE_{pos+k}$ can be represented as a linear function of $PE_{pos}$" [Transformer]. That linear function is a rotation: shifting the position by $k$ rotates each pair by $k$ times that pair's frequency. I checked it numerically for width 16, an offset of 7 and 20 positions: the largest error was $5 \times 10^{-16}$. The paper also tried learned vectors and found "nearly identical results". GPT-2 uses a learned table with one row per position. Its inputs are 1,024 tokens long [GPT2Card], so the table has 1,024 rows of 768 numbers.

That table is also a hard limit. When I fed GPT-2 small a sequence of 1,025 tokens, it failed:

```python
import torch
from transformers import GPT2LMHeadModel, GPT2TokenizerFast
tok = GPT2TokenizerFast.from_pretrained("gpt2")
model = GPT2LMHeadModel.from_pretrained("gpt2", attn_implementation="eager").eval()
try:
    model(torch.tensor([[tok.eos_token_id] * 1025]))          # one more than the learned table has rows
except IndexError as e:
    print("IndexError:", e)
```

It printed `IndexError: index out of range in self`: there is no row 1,025. A model with a learned table cannot be run past the length of the table.

![[diagram: 04-position-methods | Three ways to inject position. Each one makes attention depend on where tokens are.]]

## 3. Rotating the query and key

**Rotary position embedding (RoPE)** takes another route. It does not add anything. It splits the query and key vectors into pairs of numbers and rotates each pair by an angle equal to the token's position times a fixed frequency for that pair [RoPE]. The sinusoidal scheme adds a rotating signal to the token vector once, at the input. RoPE rotates the query and key themselves, in every attention layer. [RoPE] calls this multiplicative against additive.

### The two-line proof

Write $R(\varphi)$ for the 2-D rotation by angle $\varphi$. Two facts: $R(a)^\top = R(-a)$, and $R(a)R(b) = R(a+b)$. A query $q$ at position $m$ and a key $k$ at position $n$, for one pair with frequency $\theta$, give the score

$$\big(R(m\theta)\,q\big)^{\top}\big(R(n\theta)\,k\big) = q^{\top} R(m\theta)^{\top} R(n\theta)\, k = q^{\top} R\big((n-m)\theta\big)\, k.$$

The positions $m$ and $n$ have vanished except through $n - m$. For a whole head of even width $d$, RoPE splits it into $d/2$ pairs and rotates pair $i$ by $m\theta_i$ with $\theta_i = 10000^{-2(i-1)/d}$ [RoPE]. The rotation matrix $R_m$ is block-diagonal with the blocks $R(m\theta_i)$, so the same two facts hold block by block, and

$$q_m^{\top} k_n = (R_m W_q x_m)^{\top}(R_n W_k x_n) = x_m^{\top} W_q^{\top}\, R_{n-m}\, W_k x_n, \qquad R_m^{\top} R_n = R_{n-m}$$

which is equation 16 of [RoPE]. A rotation matrix is orthogonal, so it never changes a vector's length; [RoPE] notes that this ensures stability. I checked the identity numerically for $d = 8$, $m = 37$, $n = 12$ (`code/l04_rope.py`):

```python
import torch
torch.set_default_dtype(torch.float64)
d = 8
theta = 10000.0 ** (-2 * torch.arange(d // 2) / d)

def R(m):                                         # the block-diagonal matrix R_m: pair i is rotated by m * theta_i
    M = torch.zeros(d, d)
    for i, t in enumerate(theta):
        c, s = torch.cos(m * t), torch.sin(m * t)
        M[2 * i:2 * i + 2, 2 * i:2 * i + 2] = torch.stack([torch.stack([c, -s]), torch.stack([s, c])])
    return M
m, n = 37, 12
print("max |R_m^T R_n - R_(n-m)|:", (R(m).T @ R(n) - R(torch.tensor(n - m))).abs().max().item())
torch.manual_seed(0)
q, k = torch.randn(d), torch.randn(d)
print("score at (5,2), (10,7), (1000,997):", [round(float((R(torch.tensor(a)) @ q) @ (R(torch.tensor(b)) @ k)), 4) for a, b in [(5, 2), (10, 7), (1000, 997)]])
```

The difference was $2 \times 10^{-16}$, and the scores for three position pairs that are all 3 apart were the same, 1.1783. Position enters the score only as relative distance, and the model does not have to learn that.

### Which layout does your library use?

Real code never builds $R_m$; it applies the rotation with element-wise cosines and sines. There are two layouts, and mixing them is a real bug. Meta's Llama code views the head vector as complex numbers made of adjacent pairs, $(x_0, x_1), (x_2, x_3), \dots$, and multiplies by $e^{im\theta_i}$ [Llama3Code]. The Transformers implementation rotates the first half of the vector against the second half, $(x_0, x_{d/2}), (x_1, x_{d/2+1}), \dots$, using `rotate_half`, which returns the second half negated followed by the first half [HFLlama]. Both are valid RoPE: each pairs the dimensions differently, and each still gives a relative score. They are the same operation up to a permutation of the head's dimensions. Checkpoints that move between the two must permute the rows of $W_Q$ and $W_K$ to match; that is a consequence of the algebra, and I did not open the conversion script. I checked the relation with the library's own function:

```python
from transformers.models.llama.modeling_llama import apply_rotary_pos_emb
def rot_adjacent(x, pos):                          # Meta's reference code: adjacent pairs as complex numbers
    z = torch.view_as_complex(x.reshape(-1, 2).contiguous())
    return torch.view_as_real(z * torch.polar(torch.ones(d // 2), pos * theta)).reshape(-1)
def rot_half(x, pos):                              # the Transformers form: x * cos + rotate_half(x) * sin
    ang = torch.cat([pos * theta, pos * theta])
    cos, sin = torch.cos(ang)[None, None, None], torch.sin(ang)[None, None, None]
    return apply_rotary_pos_emb(x[None, None, None], x[None, None, None], cos, sin)[0].reshape(-1)
perm = torch.cat([torch.arange(0, d, 2), torch.arange(1, d, 2)])   # adjacent layout -> half-split layout
pos = torch.tensor(5.0)
print("half-split form of the permuted vector equals the permuted adjacent form:", torch.allclose(rot_half(q[perm], pos), rot_adjacent(q, pos)[perm]))
print("same vector, two layouts, score at distance 3:", round(float(rot_adjacent(q, torch.tensor(5.0)) @ rot_adjacent(k, torch.tensor(2.0))), 4),
      "vs", round(float(rot_half(q, torch.tensor(5.0)) @ rot_half(k, torch.tensor(2.0))), 4))
torch.set_default_dtype(torch.float32)             # back to the default for the rest of the lecture
```

The first line printed `True`. The second printed 1.1783 against −0.5877: apply the wrong layout to weights trained with the other and the score changes, here even its sign, yet each layout still depends only on distance, so no check on relative position can catch it. The test that catches it is to compare logits with the reference implementation on a real prompt.

### One pair by hand

Take one pair with a frequency of 0.1 radian per position. A query at position 5 is rotated by 0.5 radian and a key at position 2 by 0.2. The angle between them is 0.3. At positions 10 and 7 the angles are 1.0 and 0.7, and the angle between is again 0.3. For two unit vectors, the dot product is the cosine of the angle between them: $\cos 0.3 = 0.955$ in both cases.

![[diagram: 04-rope-rotation | Rotation by position. For these two vectors, the score depends on the angle between the query and key, which is set by their distance.]]

## 4. Frequencies, wavelengths and the base

Pair $i$ completes one full turn every $2\pi / \theta_i$ positions, its **wavelength**. For a head of width 128 there are 64 pairs. With the original base of 10,000, the wavelengths run from 6.3 positions for the fastest pair to 54,410 for the slowest. With Llama 3's base of 500,000 [Llama3], they run from 6.3 to 2,559,196.

![[diagram: 04-wavelengths | Wavelength of each rotating pair. A larger base stretches the slow pairs far beyond 128K positions.]]

The pairs do different jobs. A fast pair, whose wavelength is much shorter than the context, turns many times over the context, so only the relative offset within a turn is available: it distinguishes nearby positions. A slow pair, whose wavelength is longer than the training context, never completes a turn, so it behaves like a coarse, nearly absolute position. This reading is [YaRN]'s: when the wavelength exceeds the context, it presumes the rotation gives a unique value for each position and so keeps absolute information, while short wavelengths give only relative information. It is why changing the base, which stretches the slow pairs, changes how a model sees long distances. Count the slow pairs: with base 10,000, no pair has a wavelength beyond 131,072 positions; with base 500,000, 15 of the 64 do. [ScalingRoPE] makes a related point, defining a critical dimension: pairs before it have periods shorter than the training length, and the pairs after it stretch beyond it and are the ones that fail to extrapolate. [Llama3] says the new base "enables us to better support longer contexts" and cites earlier work showing the value effective up to 32,768 tokens.

[RoPE] also argues that the score decays with relative distance, which suits language, where distant tokens are usually less related. I measured a loose version. For a query and key that are both all ones, width 64, the normalized score was 1.00 at distance 0, 0.97 at 1, 0.73 at 5, 0.59 at 20, 0.49 at 50, 0.36 at 200 and 0.20 at 500. It is not monotone: it was 0.56 at 100 and 0.28 at 1,000. The trend decays and the curve wiggles. The decay is a property of the position encoding alone, and a trained model can learn queries and keys that override it. The one-pair example above uses a single frequency and does not decay at all.

## 5. What heads do with position

Look at what attention does in a real model. I ran GPT-2 small on `The cat sat on the mat because it was tired.`, with the `<|endoftext|>` start token in front, and read the attention weights of two heads in layer 4. Layers and heads are counted from 0, so this is the fifth layer.

![[diagram: 04-attention-maps | Real attention weights. Each row is a token deciding where to look. The mask hides the upper triangle.]]

Head 11 puts almost all of its weight on the token just before: 99.97% on average. Head 3 is different. At the word "it", it puts 87% of its weight on "cat". That is a single sentence and a single head, so treat it as an illustration, not a finding about coreference. I scanned all 144 heads for the one with the largest previous-token weight, and head 11 of layer 4 was the best, so it is the clearest case, not a typical one. Mechanistic work on small models reports the same kind of head: some attention heads are "primarily positional, strongly preferring certain relative positions" [Elhage]. A head like this passes the previous token's information forward to the current position. How common such heads are in other models is not something one head in one model can show.

## 6. Attention sinks

I averaged the attention that each query token after the first gave to the very first token, the `<|endoftext|>` start token, over all 144 heads of GPT-2 small, on the same sentence with that start token in front: 12 tokens in all. The first query is left out because it can only attend to itself. The mean share was 0.63, where an even spread would give 0.19. In 106 of the 144 heads, the mean share on the first token exceeded 0.5. If the first query were included the share would be 0.66 and 110 heads; without the start token, 0.64 and 102 heads.

```python
ids = [tok.eos_token_id] + tok("The cat sat on the mat because it was tired.").input_ids   # 12 tokens
with torch.no_grad():
    A = torch.stack(model(torch.tensor([ids]), output_attentions=True).attentions)[:, 0]   # layers, heads, query, key
prev = torch.stack([A[:, :, i, i - 1] for i in range(1, len(ids))], -1).mean(-1)
print("layer 4 head 11, previous token:", round(float(prev[4, 11]), 4))
print("layer 4 head 3, 'it' -> 'cat':", round(float(A[4, 3, 8, 2]), 3))
first = A[:, :, 1:, 0].mean(-1)            # queries after the first; the first can only see itself
print("mean on first token:", round(float(first.mean()), 2), "heads > 0.5:", int((first > 0.5).sum()))
```

![[diagram: 04-attention-sink | Share of attention that lands on the first token, by layer.]]

[Sinks] reports the same effect and names it. It shows that models put strong attention on the initial tokens "even if they are not semantically important", and that window attention, which keeps only the most recent keys and values, collapses once the first token is evicted. Keeping the first few tokens' keys and values largely restores quality. Their Table 2 says that four initial tokens "generally suffices", and that one or two do not fully restore perplexity, so the model does not rely on the first token alone. This is why streaming systems keep the first tokens in the cache.

Why? [Sinks] offers a reason. The softmax requires attention weights to sum to one, so when a query has no strong match, the weight has to go somewhere. The initial tokens are visible to every later token, so they are "more readily trained to serve as attention sinks". If the sink is a side effect of softmax, it can be designed: [Sinks] describes pre-training with a dedicated placeholder token that serves as the sink, or replacing softmax with a variant that does not force the weights to sum to one, which they note is equivalent to a token with all-zero key and value. They pre-trained three models of 160 million parameters under identical settings to compare. That is the authors' attribution, supported by experiments on small models. I did not test it at larger scale.

This thread runs through three lectures. In lecture 2, the same prompt gave ` Paris` 3.2% without the end-of-text start marker and 0.16% with it, a twentyfold change. In lecture 3, the first position's vector was far longer than the others. Here is where the attention goes: to the first token. [Sinks] gives a plausible link; I did not test it on the ` Paris` change.

## 7. Stretching a trained window

A model trained on $L$ positions is asked to read $L' > L$. Rotary angles beyond the trained range are ones the model never met. The methods differ in what they change about the frequencies. Write $s = L'/L$ for the scale factor, $\theta_i$ for the frequencies and $\lambda_i = 2\pi/\theta_i$ for the wavelengths.

**Position interpolation (PI).** [PI] scales the position indices down so a longer context fits inside the range the model already knows: $m \to m / s$, which divides every frequency by $s$. With a trained length of 2,048 and a target of 8,192, position 8,000 becomes $8000 \times 2048 / 8192 = 2{,}000$. Their argument is that extrapolating beyond the range "may lead to catastrophically high attention scores", and in the LLaMA 7B setting the upper bound for interpolation is about 600 times smaller than for extrapolation. They report extending LLaMA models to 32,768 tokens with minimal fine-tuning, within 1,000 steps. [YaRN] points out the price: PI stretches every pair equally, which removes the high-frequency components, the fast pairs that tell neighbors apart, and they report that PI fine-tunes reached a scale of only about 8 before outputs degrade.

**NTK-aware scaling.** [YaRN] describes a fix that changes the base instead: spread the pressure across pairs by scaling high frequencies little and low frequencies a lot. The simplest way is a larger base, $b' = b \cdot s^{d/(d-2)}$ for head width $d$ [YaRN]. With $d = 128$, base 10,000 and $s = 8$, the new base is 82,685. The name comes from neural tangent kernel theory, which says networks learn high-frequency information poorly from low-dimensional inputs [YaRN]. Its stated weakness is that the best base is hard to find without experiments.

**NTK-by-parts and YaRN.** [YaRN] defines $r = L/\lambda$, the number of turns a pair makes over the trained length. Pairs with $r$ below $\alpha$ (slow ones) are interpolated by $s$, as in PI; pairs with $r$ above $\beta$ (fast ones) are left alone; pairs in between get a linear blend. For the Llama family they found $\alpha = 1$ and $\beta = 32$ work well [YaRN]. This is "by parts": high frequencies kept, low frequencies interpolated. They also add a temperature to the softmax, scaling the logits so that $\sqrt{1/t} = 0.1\ln(s) + 1$ for Llama models, which "has a uniform impact on perplexity" across the context, and they apply it by scaling the cosines and sines, at no run-time cost. The combination is **YaRN**. Their abstract claims it needs 10 times fewer tokens and 2.5 times fewer training steps than previous methods; that is the authors' claim on their benchmarks.

I computed all of them for $d = 128$, a trained length of 4,096 and a target of 32,768 ($s = 8$), and checked the by-parts rule against the `yarn` function in Transformers 5.24.0 (`code/l04_extension.py`):

```python
import math, torch
from transformers import LlamaConfig
from transformers.modeling_rope_utils import ROPE_INIT_FUNCTIONS

d, base, L, s = 128, 10000.0, 4096, 8.0                # head width, RoPE base, trained length, extension factor (4,096 -> 32,768)
i = torch.arange(d // 2, dtype=torch.float64)
theta = base ** (-2 * i / d)                            # original frequencies, radians per position
wavelength = lambda th: 2 * math.pi / th

pi = theta / s                                          # position interpolation: every frequency divided by s
b_ntk = base * s ** (d / (d - 2))                       # "NTK-aware": a larger base, b' = b * s^(d/(d-2))
ntk = b_ntk ** (-2 * i / d)
dim = lambda rot: d * math.log(L / (rot * 2 * math.pi)) / (2 * math.log(base))   # the pair index that makes `rot` rotations over L
lo, hi = math.floor(dim(32)), math.ceil(dim(1))        # beta = 32 and alpha = 1, rounded outward to whole pairs
ramp = ((i - lo) / (hi - lo)).clamp(0, 1)               # 0 for fast pairs (keep), 1 for slow pairs (interpolate)
by_parts = ramp * theta / s + (1 - ramp) * theta
yarn_scale = 0.1 * math.log(s) + 1                      # YaRN multiplies q and k by this (scores by its square)

print(f"base for NTK-aware: {b_ntk:,.0f}")
print("pair  wavelength: original / PI / NTK-aware / by-parts   (positions)")
for k in (0, 16, 32, 40, 48, 63):
    print(f"{k:4}  {wavelength(theta[k]):10,.1f} {wavelength(pi[k]):10,.1f} {wavelength(ntk[k]):10,.1f} {wavelength(by_parts[k]):10,.1f}")
print("by-parts pairs: kept as they are", int((ramp == 0).sum()), "| fully interpolated", int((ramp == 1).sum()), "| in the ramp", int(((ramp > 0) & (ramp < 1)).sum()))
print("YaRN attention scaling factor:", round(yarn_scale, 4), "-> scores times", round(yarn_scale ** 2, 4))
cfg = LlamaConfig(hidden_size=4096, num_attention_heads=32, max_position_embeddings=int(L * s),
                  rope_parameters={"rope_type": "yarn", "factor": s, "original_max_position_embeddings": L, "rope_theta": base, "beta_fast": 32.0, "beta_slow": 1.0})
inv_freq, attention_factor = ROPE_INIT_FUNCTIONS["yarn"](cfg, "cpu")
print("transformers yarn: max |library - my version|: %.1e" % float((inv_freq.double() - by_parts).abs().max()), "| attention factor:", round(attention_factor, 4))
```

| Pair | Original | PI | NTK-aware | By parts |
|---:|---:|---:|---:|---:|
| 0 (fastest) | 6.3 | 50.3 | 6.3 | 6.3 |
| 16 | 62.8 | 502.7 | 106.5 | 62.8 |
| 32 | 628.3 | 5,026.5 | 1,806.7 | 1,054.0 |
| 40 | 1,986.9 | 15,895.3 | 7,440.0 | 6,077.6 |
| 48 | 6,283.2 | 50,265.5 | 30,637.2 | 50,265.5 |
| 63 (slowest) | 54,410.1 | 435,281.1 | 435,281.1 | 435,281.1 |

Wavelengths in positions, for $s = 8$. The by-parts column uses the Transformers ramp; see the caution below.

![[diagram: 04-rope-extension | Wavelength of each pair under the original frequencies and three ways to extend the window; the by-parts line is the Transformers version. Interpolation stretches the fastest pair eightfold; the other two leave it alone.]]

Read the table row by row. PI stretches pair 0 from 6.3 to 50.3 positions: the model's finest resolution gets eight times coarser. NTK-aware and by-parts keep pair 0 at 6.3. The slowest pair is stretched by the full factor 8 in PI, in NTK-aware (by construction, its last pair matches PI's) and in by-parts. In between, NTK-aware stretches smoothly, and by-parts keeps 21 pairs untouched, interpolates 18 fully and blends 25. The library agreed with my index-ramp version of by-parts to $3 \times 10^{-8}$, and the attention factor was 1.2079, so scores are multiplied by 1.4591. One caution: [YaRN]'s equation ramps linearly in $r$, while Transformers ramps linearly in the pair index between boundaries rounded to whole pairs, and the "By parts" column above is the library's version. The two agree on which pairs are kept (21) and which are fully interpolated (18). Inside the ramp the library's frequencies are higher: at pair 36 it is 2.3 times the paper's, a gap of 130% measured against the paper's value, and at pairs 32 and 40 the paper's equation gives wavelengths of 2,237.8 and 12,822.0 positions against the library's 1,054.0 and 6,077.6 (my comparison, `code/l04_extension.py`).

**A different base from the start.** Llama 3 set the RoPE base to 500,000 in its architecture, where the original rotary paper used 10,000, to better support longer contexts [Llama3, RoPE]; it is chosen before training. [ScalingRoPE] reports that fine-tuning a RoPE model with either a smaller or a larger base than 10,000 improves its extrapolation, relates the effect to the critical dimension, and reports extrapolation to 1 million tokens from 16K of fine-tuning on LLaMA2 7B and 13B. Those are the authors' results on their models.

**Train in stages.** For Llama 3 405B, the authors increased the context length in six stages, from 8,000 up to 128,000 tokens, using about 800 billion training tokens, and checked at each stage that short-context quality had recovered and that a retrieval test was passed perfectly [Llama3]. No scaling trick removes the need for training on long text; it reduces it.

So when you must run a 4K RoPE model at 32K, the options are: PI or NTK-aware or YaRN, with or without fine-tuning; each changes frequencies that the model trained with, so short-context quality must be re-checked afterward. Treat the claims of each paper as claims on its benchmarks.

## 8. Designs that avoid the problem: ALiBi, sliding windows, and no encoding

### ALiBi

ALiBi adds no position vector and instead subtracts a penalty from each score in proportion to the distance, with a fixed slope for each head. A 1.3-billion-parameter model trained on 1,024 tokens reached the same perplexity at 2,048 as a sinusoidal model trained on 2,048, while training 11% faster and using 11% less memory [ALiBi]. The penalty is a built-in preference for nearby tokens. Flat perplexity beyond the trained length shows the model does not break there; it does not show that the model uses the extra tokens. I opened no later evaluation of that.

### Sliding windows

A different cut: let each position attend only to the last $W$ positions. Cost and cache then stop growing with the sequence. The stacked layers still carry information further: position $i$ at layer $k$ reads positions of layer $k-1$ within the window, so information can travel up to about $W \times k$ tokens [Mistral]. I checked the count by composing banded masks, for a window of 4 positions including the token itself:

```python
def window_mask(T, W):
    i = torch.arange(T)
    return (i[None, :] <= i[:, None]) & (i[None, :] > i[:, None] - W)          # causal and within W positions
T, W = 40, 4
M = window_mask(T, W).float()
reach = torch.eye(T)
for layers in range(1, 6):
    reach = (reach @ M > 0).float()                                             # who can influence whom after this many layers
    print(f"after {layers} layers, position {T - 1} depends on {int(reach[T - 1].sum())} positions; layers*(W-1)+1 = {layers * (W - 1) + 1}")
print("Mistral 7B: W = 4096 and 32 layers ->", 32 * 4096, "positions of theoretical reach")
```

The last token depended on 4, 7, 10, 13 and 16 positions after 1 to 5 layers, which is $k(W-1)+1$ for a window that counts the token itself. Mistral 7B uses $W = 4096$, which gives a theoretical attention span of about 131K tokens at the last layer, and a **rolling buffer cache** of fixed size $W$ that stores the keys and values for position $i$ at $i \bmod W$ and overwrites the old ones; on a 32K sequence this cuts cache memory by 8 times without affecting quality, according to the paper [Mistral]. Longformer combined local windowed attention with global attention for chosen tokens, scaling linearly with length [Longformer].

![[diagram: 04-sliding-window | A banded mask with a window of 4, and the number of positions the last token depends on after each layer.]]

Theoretical reach is not use. Information passed through $k$ layers of narrow windows must be kept through $k$ hops, and the sources I opened report speed and memory, and perplexity, not how well far-back facts are recalled.

### Do you need position encoding at all?

With a mask, attention is not permutation equivariant (section 1), so a model could count. A tiny demonstration: let every key look alike, so every visible position gets equal weight, and put a marker value only on the first token. The causal softmax averages over what it can see, so the output at position $j$ is $1/j$:

```python
T = 8
scores = torch.zeros(T, T).masked_fill(torch.triu(torch.ones(T, T, dtype=torch.bool), 1), float("-inf"))   # all keys look alike: equal scores
w = scores.softmax(-1)
v = torch.zeros(T); v[0] = 1.0                                                  # only the first token carries a marker value
print("attention output at positions 1..8:", (w @ v).numpy().round(3), "= 1 / (position)")
```

It printed `[1. 0.5 0.333 0.25 0.2 0.167 0.143 0.125]`: the output reveals the position. [NoPos] found that causal language models without any position encoding are still competitive, and probing showed they acquire an implicit notion of absolute position; they conjecture that the model infers the number of predecessors each token can attend to. For 1.3-billion-parameter models on the Pile, validation perplexity was 13.10 with no encoding, against 13.05 for learned, 12.93 for sinusoidal and 12.51 for ALiBi; on WikiText-103 it was 20.97, 20.42, 20.16 and 19.71 [NoPos]. So it is competitive, not better. [NoPE] trained decoder-only models of about 107M parameters from scratch, for each task, with five encodings, on reasoning and mathematical tasks, and found that NoPE generalized to longer inputs better than ALiBi, rotary and learned absolute encodings; they also show NoPE can in principle represent both absolute and relative encodings, and that trained by SGD it mostly resembles T5's relative encoding. Both results are for small models and specific tasks. Production models still use RoPE, and I opened no source showing NoPE at scale.

## 9. The cost of long context

Each new token adds one row and one column to the attention table. The full table has $n \times n$ entries per head and layer, and the mask leaves about half of them in use. At 1,024 tokens the full table has 1,048,576 entries. At 8,192 it has 67 million. At 131,072 tokens, a 128K context, it has 17.2 billion entries, or 34 GB at two bytes each if you stored it all. Multiplying the length by 16 multiplies the table by 256. Llama 3's authors say this quadratic growth is why they leave long sequences to the final stages of pre-training [Llama3].

Two clarifications keep this from being misread. First, "quadratic" is a statement about the table. [Transformer] compares layer types: self-attention costs $O(n^2 d)$ per layer for width $d$, a recurrent layer $O(n d^2)$, so attention is cheaper only when $n < d$; with $d = 4{,}096$ and $n = 8{,}192$ the ratio is $n/d = 2$. And against the weights, lecture 3 showed that the attention term is $n/(12d)$ of the weight work: for GPT-2 small at 1,024 tokens, about a ninth. For modest contexts the weights dominate; at $d = 4{,}096$ the attention term reaches 0.67 of the weight work only at 32,768 tokens. Attention buys something for its price: the number of sequential steps is constant and every position is one step from every other, where a recurrent layer needs $n$ steps. Second, practical systems avoid storing the whole table: FlashAttention is an exact algorithm that tiles the computation to reduce reads and writes between GPU memory levels [Flash], and `inference-and-serving/04` teaches it.

The table is only part of the bill. A model keeps the keys and values of every earlier token, the KV cache. For Llama 3 8B (16-bit values, 8 key-value heads of size 128, 32 layers) it is 128 KiB per token, so at 131,072 tokens one sequence needs 16 GiB for the cache alone, for one user, before the weights. Long context is a memory cost per user as well as a compute cost. The sizing is worked out in `inference-and-serving/02`.

## 10. Does more context help? A measurement

I measured how much earlier text helps, using GPT-2 small on 24 random windows of 1,023 tokens, each preceded by the end-of-text token. The text is the `pydoc_data.topics` module of Python 3.12, about 158,000 GPT-2 tokens of technical English that anyone can load. The code, with its random seed:

```python
import random, pydoc_data.topics as T
ids_all = tok("\n".join(T.topics.values()))["input_ids"]
random.seed(0)
starts = random.sample(range(len(ids_all) - 1024), 24)
total = torch.zeros(1023)
for s in starts:
    x = [tok.eos_token_id] + ids_all[s:s + 1023]
    with torch.no_grad():
        lp = torch.log_softmax(model(torch.tensor([x])).logits[0].double(), -1)
    total += -lp[torch.arange(1023), torch.tensor(x[1:])]
mean = total / len(starts)
for a, b in [(0, 1), (1, 8), (8, 32), (32, 128), (128, 512), (512, 1023)]:
    print(f"positions {a + 1}-{b}: {mean[a:b].mean():.2f}")
```

| Positions | Mean loss (nats per token) |
|---|---:|
| 1 | 9.86 |
| 2 to 8 | 5.66 |
| 9 to 32 | 4.09 |
| 33 to 128 | 3.16 |
| 129 to 512 | 2.61 |
| 513 to 1,023 | 2.68 |

![[diagram: 04-loss-by-position | Loss falls as the model sees more context, then levels off.]]

The first token costs 9.86 nats, close to the 10.82 of a uniform guess over 50,257 tokens. Most of the benefit comes in the first 128 tokens. Past about 129 tokens the average no longer falls on this text. That does not mean long context is useless: it is one small model, one kind of text (a reference manual of short, mostly self-contained topics), and a 1,024-token window that cannot show what happens beyond it. A task whose answer depends on a fact 50,000 tokens back would look different. The value of extra context is not constant; it depends on the text and on what the model can use.

## 11. Three limits, and the third one: use

"Context length" hides three separate limits. **The trained length:** a model has seen positions up to some length, and past it lie unknown angles (section 7). **The cost:** time and memory grow with the context, and the table with its square (section 9). **The use:** even when the text fits, the model may not use all of it equally.

The finding on use is solid for what was tested. [LostMiddle] ran multi-document question answering on 2,655 questions from NaturalQuestions-Open, with 10, 20 and 30 documents, and several models, putting one document that answers the question among distractors and moving it around. For GPT-3.5-Turbo with 20 documents, accuracy was 75.8% with the answer in document 1, 53.8% in document 10 and 63.2% in document 20. With no documents at all, it scored 56.1%. The middle was worse than no help. Claude-1.3 and its 100K-token version scored 59.9% and 59.8% with the answer first, and the paper notes that models "often have identical performance to their extended-context counterparts", so a longer window did not by itself help.

![[diagram: 04-lost-in-the-middle | Accuracy by position of the answer, from the paper's Table 6. The middle is below the no-documents baseline.]]

[RULER] reports a related result across 17 models: nearly perfect on a simple search for one fact, but large drops as length and task difficulty increase. "Only half of them can maintain satisfactory performance at the length of 32K", although all claimed 32K or more; the paper calls the single-needle test "indicative of only a superficial form of long-context understanding". Llama 3's training uses that same single-needle test as a gate, measured by short-context recovery and perfect "needle in a haystack" results [Llama3]. That is a reasonable floor. It is not a measure of reading comprehension across the window. A vendor's context size is a statement about what fits, not about what is used.

## Worked example

**Part A. Rotation and relative distance.** Use one pair of numbers with a frequency of 0.1 radian per position. Let the query and key both start as the vector $(1, 0)$.

| Query position $m$ | Key position $n$ | Angles | Angle between | Dot product |
|---:|---:|---|---:|---:|
| 5 | 2 | 0.5 and 0.2 | 0.3 | 0.9553 |
| 10 | 7 | 1.0 and 0.7 | 0.3 | 0.9553 |
| 5 | 1 | 0.5 and 0.1 | 0.4 | 0.9211 |
| 20 | 20 | 2.0 and 2.0 | 0.0 | 1.0000 |

The first two rows have the same distance, 3, and the same score. A different distance gives a different score. The same holds for a full 8-number vector made of four rotating pairs. For random vectors, positions (5, 2), (10, 7), (103, 100) and (1000, 997) all gave −1.5865, and positions (5, 1) gave −1.3021:

```python
import numpy as np

def rotate(x, pos, base=10000.0):
    """Rotary embedding: rotate each pair of numbers in x by pos * theta_i."""
    d = len(x)
    theta = base ** (-2 * np.arange(d // 2) / d)
    a = pos * theta
    x2 = x.reshape(-1, 2)
    c, s = np.cos(a), np.sin(a)
    return np.stack([x2[:, 0] * c - x2[:, 1] * s,
                     x2[:, 0] * s + x2[:, 1] * c], 1).reshape(-1)

rng = np.random.default_rng(0)
q, k = rng.standard_normal(8), rng.standard_normal(8)
for m, n in [(5, 2), (10, 7), (103, 100), (1000, 997), (5, 1)]:
    print(m, n, round(float(rotate(q, m) @ rotate(k, n)), 4))
```

**Part B. The cost of the table.** For a context of $n$ tokens, the full table has $n^2$ entries. For $n = 8{,}192$ it has $67{,}108{,}864$. Multiply the length by 16, to 131,072, and the table grows by $16^2 = 256$ times, to $17{,}179{,}869{,}184$.

**Part C. Interpolating a position.** A model trained to 2,048 is asked to read 8,192 tokens. The scale factor is $2048 / 8192 = 0.25$. Position 5,000 becomes 1,250 and position 8,000 becomes 2,000. Every position now falls in the range the model trained on. With RoPE this divides every frequency by 4, which is why the fastest pair's finest resolution gets four times coarser (section 7).

## Limits and open questions

**Why the middle is worse is not settled.** [LostMiddle] tests three explanations. Instruction fine-tuning is not the cause: the base model MPT-30B and its instruction-tuned version both show the U-shape. Architecture matters in part: the encoder-decoder model Flan-UL2 was "relatively robust" within its 2,048-token training window, with a 1.9% gap between best and worst position, and degraded in the middle beyond it. Placing the query before and after the data raised key-value retrieval to near perfect, but changed the document question task little. The authors hypothesize that a bidirectional encoder helps; that is a hypothesis. The models tested are from 2023: the result applies to them, and no source here promises it holds for yours. Measure yours (see "In practice").

**Claimed against effective context.** [RULER]'s results are on its benchmark and 17 models, and a single-needle pass is a floor.

**Sinks.** The attribution to softmax's sum-to-one constraint is the authors' [Sinks], tested on small models; the designed-sink models have 160 million parameters. Whether the sink is a useful mechanism or an artifact that streaming systems must work around is open.

**No position encoding.** The evidence is on models of about 107M and 1.3B parameters and on specific tasks; Haviv et al. find it competitive, not better, on perplexity.

**Extension methods.** The claims in each paper are on its own models and benchmarks: PI's 1,000 steps, YaRN's 10 times fewer tokens, the base-scaling result's 1 million tokens. How far any method goes before quality falls, and what it costs on short-context tasks, is something to measure on your model. A trained length can be stretched; it cannot be assumed.

**ALiBi.** Flat perplexity at a longer length does not show that the extra tokens are used.

**The loss-by-position table** is one small model on one kind of text. It does not say that context beyond a few hundred tokens does not help in a reading task.

**The 2-D rotation example** uses one frequency, so it does not decay; the full scheme's "long-term decay" wiggles (section 4).

**What is established:** attention is permutation equivariant; position methods make order available, and RoPE makes scores depend on relative distance; the table grows with the square of the length; models in these studies use the middle of a long context less well than its ends; a claimed context length can exceed the length at which a model performs well; attention sinks exist in the models studied.

## In practice

**Read three numbers off any model card:** the trained context, `rope_theta` and any rope scaling setting. Do not run past the trained length without a scaling method, and after any extension re-check short-context quality.

**Fine-tuning for a longer context:** pick the method (a larger base, PI, YaRN), plan the steps and the long-text data, and check short-context tasks afterward. Llama 3 did it in six stages with a retrieval gate at each.

**For long prompts and retrieval:**

- Put the instruction and the key evidence at the start or the end, not the middle.
- Repeat the question after long documents. [LostMiddle] found that putting the query before and after the data helped key-value retrieval a great deal.
- Prefer fewer, better-ranked chunks to more chunks: extra documents cost tokens and, past the point of help, accuracy.
- Test your own placement. The method of [LostMiddle] is easy to copy: take a task from your own use, put the one fact that matters first, in the middle and last in an otherwise identical prompt, add a baseline with no context, and score each version over many examples. If the middle falls near or below the baseline, you have the paper's pattern in your own system.
- A needle-in-a-haystack pass is a floor, not proof of long-context reading.

**Budget memory per user:** the KV cache per token times the context times the number of concurrent users (`inference-and-serving/02`). Streaming or windowed caches must keep the first few tokens (section 6).

**Code-review checklist.**

- Position IDs: are they passed correctly when sequences are packed or padded on the left?
- RoPE layout: does a converted checkpoint use the layout its code expects? Compare logits to a reference.
- A model run beyond its trained length without a scaling setting.
- A truncation that drops the first tokens of a streaming context.
- A claim of "128K context" with no measurement on your task.

**A common mistake:** reading a long-context score on a single-needle test as evidence that the model reads a long document well.

## Explain it back

<details><summary>Prompt: Explain why attention cannot tell word order, and how RoPE fixes that.</summary>

A good explanation covers:

- That without a mask, shuffling the input shuffles the output the same way, so the model sees a set; a causal mask breaks this slightly, because token $k$ can see exactly $k$ positions.
- RoPE rotates each pair of the query and key by position times a frequency.
- The two-line argument: $R(a)^\top R(b) = R(b-a)$, so the score depends on $n - m$ only.
- The one-pair example: positions 5 and 2, or 10 and 7, give the same 0.3-radian angle and the same score.
- The layout caveat: two conventions that differ by a permutation of dimensions.

</details>

<details><summary>Prompt: Explain how you would run a 4K model at 32K, and what each option costs.</summary>

A good explanation covers:

- Position interpolation: divide positions by the scale; it fits the range but coarsens every pair, including the fast ones.
- NTK-aware: a larger base, so fast pairs change little and slow pairs a lot; the best base is found by experiment.
- By parts and YaRN: keep fast pairs, interpolate slow ones, blend between, and scale the attention logits.
- That each needs some fine-tuning for best results, and short-context quality must be re-checked.
- That the claims are the authors' on their benchmarks.

</details>

<details><summary>Prompt: Explain what an attention sink is and why streaming systems keep the first tokens.</summary>

A good explanation covers:

- Softmax forces weights to sum to one, so a query with no good match still puts its weight somewhere.
- Initial tokens are visible to all later tokens, so models learn to park attention there.
- My measurement: 106 of 144 heads of GPT-2 small put over half their attention on the first token.
- Window attention without the first tokens collapses; keeping about four initial tokens restores quality.
- The caveat: the explanation is the authors', on small models.

</details>

<details><summary>Prompt: Explain the three limits hidden in "context length", and what to do when retrieval misses facts in long prompts.</summary>

A good explanation covers:

- The trained length, the cost (the table grows with the square, the cache with the length), and the use.
- Lost in the middle: accuracy 75.8%, 53.8%, 63.2% by position against a 56.1% no-document baseline.
- Claimed against effective context: single-needle tests are a floor.
- The engineering responses: evidence first or last, repeat the question, fewer and better chunks, measure your own placement.

</details>

## Interview questions

<details><summary>Question: Show that attention without position information is permutation equivariant. Why can a causal model still recover some position?</summary>

**Model answer.** Let $P$ be a permutation matrix. Replacing $X$ by $PX$ turns the score matrix into $P S P^\top$; softmax acts on rows, so the weights become $P W P^\top$, and the output becomes $P$ times the old output. So shuffling the input shuffles the output the same way and the layer sees a set (I measured a difference of $9 \times 10^{-16}$ without a mask). A causal mask breaks this: token $k$ can see exactly $k$ positions, so a head with equal scores computes an average over $k$ items, and a marker on the first token gives output $1/k$. [NoPos] found causal models without position encoding still competitive and probing showed they learn absolute position.

**Weak answer.** "Attention has no order, so you must add position." True for an unmasked layer, but it ignores the causal mask and the no-position results.

**Follow-up: Does that mean position encoding is unnecessary?** No. In [NoPos]'s 1.3B-parameter runs it was competitive, not better (13.10 against 12.51 for ALiBi on the Pile), and the length-generalization result of [NoPE] is for models of about 107M parameters on specific tasks.

</details>

<details><summary>Question: Sinusoidal, learned, RoPE and ALiBi: what does each do, and what does each trade?</summary>

**Model answer.** Sinusoidal adds fixed waves of different frequencies at the input; a shift of $k$ positions is a rotation of each pair. Learned adds a table with one row per position: simple, and a hard limit at the table's length (GPT-2 fails at token 1,025). RoPE rotates the query and key by position times frequency in every layer, so the score depends on distance only. ALiBi subtracts a penalty proportional to distance from each score with a fixed slope per head, a built-in preference for nearby tokens, and a 1.3B model trained on 1,024 tokens matched a sinusoidal one trained on 2,048 at 2,048. ALiBi's flat perplexity shows the model does not break, not that it uses the extra tokens.

**Weak answer.** "They are all ways to add position information." That does not say whether position enters the input or every layer, whether it is relative, or what happens beyond the trained length.

**Follow-up: Which gives the model a relative position without learning it?** RoPE and ALiBi: the score depends on $m - n$ by construction.

</details>

<details><summary>Question: Prove that RoPE makes the score depend only on the relative position.</summary>

**Model answer.** For one pair, rotation matrices satisfy $R(a)^\top = R(-a)$ and $R(a)R(b) = R(a+b)$. The score of query $q$ at position $m$ and key $k$ at position $n$ is $(R(m\theta)q)^\top (R(n\theta)k) = q^\top R(m\theta)^\top R(n\theta) k = q^\top R((n-m)\theta) k$. For a whole head, $R_m$ is block-diagonal with a block per pair, each with its own $\theta_i$, so $R_m^\top R_n = R_{n-m}$. Rotations are orthogonal, so lengths are preserved. I verified $R_m^\top R_n = R_{n-m}$ numerically to $2 \times 10^{-16}$.

**Weak answer.** "The angle between them is the difference of angles, so it depends on the distance." That is the idea, but it does not show it for the dot product or for a block-diagonal matrix.

**Follow-up: Which layout does your library use, and why does it matter?** Meta's code rotates adjacent pairs (complex numbers); Transformers rotates the first half against the second. They differ by a permutation of dimensions, so converted weights must match the layout; the wrong one still gives a relative score, only a different (wrong) one (1.1783 against −0.5877 in my test).

</details>

<details><summary>Question: You must run a 4K RoPE model at 32K. What are your options and their costs?</summary>

**Model answer.** Position interpolation divides positions by $s = 8$, dividing every frequency by 8: it fits the trained range but makes the fastest pair eight times coarser, and [YaRN] reports that PI fine-tunes degraded beyond about $s = 8$. NTK-aware scaling changes the base to $b \cdot s^{d/(d-2)}$ (82,685 for $d = 128$), stretching slow pairs a lot and fast pairs little, but the best base is found empirically. NTK-by-parts keeps fast pairs, interpolates slow pairs and blends between ($\alpha = 1$, $\beta = 32$ for Llama), and YaRN adds a logit temperature, $\sqrt{1/t} = 0.1\ln s + 1$, claimed to need 10 times fewer tokens and 2.5 times fewer steps than earlier methods. Each needs some fine-tuning for the best results and a re-check on short-context tasks. Another route is a bigger base at training time (Llama 3: 500,000) and staged training (six stages to 128K, about 800B tokens).

**Weak answer.** "Just set a longer max length." Beyond the trained range the angles are unseen and the scores can be wrong; a learned table does not even have the rows.

**Follow-up: Which pairs does each leave alone?** PI none; NTK-aware changes fast pairs least; by-parts leaves 21 of 64 untouched in my $s = 8$ example.

</details>

<details><summary>Question: What is an attention sink, and why does StreamingLLM keep the first tokens?</summary>

**Model answer.** Softmax weights sum to one, so a query with no strong match must place its weight somewhere; models learn to put it on the initial tokens, which every later token can see. In GPT-2 small, 106 of 144 heads put over half of their attention on the first token. A window cache that drops the first tokens loses the sink and quality collapses; keeping about four initial tokens' keys and values largely restores it [Sinks]. The authors also propose pre-training with a dedicated sink token.

**Weak answer.** "The first token is the most important." The effect holds "even if they are not semantically important"; it is a place to park weight.

**Follow-up: Is the explanation settled?** No: it is the authors' attribution, supported on small models (160M parameters for the designed sinks).

</details>

<details><summary>Question: What is the receptive field of sliding-window attention after L layers, and what does Mistral 7B use?</summary>

**Model answer.** Each position sees the previous $W$ positions of the layer below, so information travels about $W$ positions per layer: after $k$ layers up to $W \times k$ (exactly $k(W-1)+1$ in my count for a window that includes the token, which I verified by composing banded masks). Mistral 7B uses $W = 4096$ with 32 layers, a theoretical span of about 131K tokens, and a rolling buffer cache of size $W$ that stores position $i$ at $i \bmod W$, cutting cache memory 8 times on a 32K sequence [Mistral]. Longformer combines windows with global tokens. Theoretical reach is not the same as using a distant fact, which must survive many hops.

**Weak answer.** "The window limits the model to $W$ tokens." Stacked layers extend the reach, and the cache is bounded at $W$.

**Follow-up: What does the quadratic table cost with a window?** It becomes linear in length: each row has at most $W$ entries.

</details>

<details><summary>Question: Your RAG system misses facts that are in the prompt. What do you change?</summary>

**Model answer.** First check whether the fact is in the middle: models in [LostMiddle] did best with the evidence first or last, and worst in the middle (75.8%, 53.8%, 63.2% for GPT-3.5-Turbo with 20 documents, against 56.1% with none). So put the key evidence at the start or end, repeat the question after the documents (query before and after helped key-value retrieval a lot), and send fewer, better-ranked chunks. Then test your own prompts: place the fact first, middle and last, with a no-context baseline, over many examples; the 2023 result applies to the models tested. Do not trust a needle-in-a-haystack pass: [RULER] found that only about half of 17 models claiming 32K kept satisfactory performance at 32K.

**Weak answer.** "Use a model with a bigger context window." In [LostMiddle], extended-context models often performed the same as their shorter-context versions, and a window is a capacity, not a memory.

**Follow-up: Why not just put everything in?** Cost grows with length (table and cache), and past the point of help more documents can reduce accuracy.

</details>

## Check yourself

<details><summary>Why can attention alone not tell "dog bites man" from "man bites dog"?</summary>Attention scores depend on the content of tokens, and shuffling the tokens only shuffles the outputs. The two sentences contain the same tokens, so without position information the model sees the same set. Position must be injected, by adding a vector, rotating the query and key, or biasing the score.</details>

<details><summary>In the rotation example, why do positions (5, 2) and (10, 7) give the same score?</summary>Each position rotates the vector by position times a fixed angle. The angle between the query and the key is the difference of the two rotations, which is the distance times the angle per position. Both pairs are 3 apart, so both have an angle of 0.3 between them and a dot product of cos 0.3 = 0.955. In matrix form, $R_m^\top R_n = R_{n-m}$.</details>

<details><summary>You double the context length. By what factor does the full attention table grow, and when does it dominate the cost?</summary>By four: the table has one entry for every pair of positions. For modest lengths the weights dominate (the attention term is $n/(12d)$ of the weight work, about a ninth for GPT-2 small at 1,024); at long lengths the table and the KV cache dominate.</details>

<details><summary>Name the three limits hidden inside "context length".</summary>The trained length, which sets the positions the model has seen. The cost, where time and memory grow with the length and the table with its square. The use, where the model may not use all of the context equally well, as in the lost-in-the-middle result.</details>

<details><summary>A model trained to 4,096 tokens must read 16,384. How does position interpolation help, and why might YaRN do better?</summary>PI scales every position by 4,096 / 16,384 = 0.25, so position 16,000 becomes 4,000 and stays inside the trained range; it needs some fine-tuning, and it makes every pair, including the fast ones that separate neighbors, coarser. YaRN keeps the fast pairs, interpolates the slow ones, blends between and scales the logits, and its authors report it needs fewer tokens and steps.</details>

## References
