---
format: 2
course: training-and-fine-tuning
order: 6
slug: peft-lora-and-qlora
title: "PEFT: LoRA and QLoRA"
promise: Explain how a low-rank update on frozen weights and 4-bit storage of those weights make fine-tuning fit on one GPU, choose the targets, rank and learning rate from current evidence, and compute the parameters, compute and memory involved.
visibility: public
video: false
minutes: 58
objectives:
  - Compute the trainable parameters of a LoRA adapter, and say which backward matmuls it removes and which it keeps
  - Explain why B starts at zero, what happens on the first step, and what alpha, rank and the learning rate each do
  - Choose target modules, rank and learning rate from the evidence, and say why attention-only query and value adapters are out of date
  - Finish a QLoRA memory bill for an 8B model, including activations, and say what paging does
  - Say when LoRA matches full fine-tuning and when it does not, and how to serve many adapters and add new tokens safely
prerequisites: [supervised-fine-tuning, the-training-loop]
sources:
  - { id: LoRA, title: "LoRA: Low-Rank Adaptation of Large Language Models (arXiv v2)", url: "https://arxiv.org/abs/2106.09685", used_for: "sections 3 to 7 (update form, initialization, parameter and memory counts, latency table, rank experiments, comparison with adapters and prefix tuning, limitations)" }
  - { id: QLoRA, title: "QLoRA: Efficient Finetuning of Quantized LLMs (arXiv v1)", url: "https://arxiv.org/abs/2305.14314", used_for: "sections 1 to 3 and 8, appendices A, B.2 (table 9) and E (NF4, double quantization, paged optimizers, memory, hyperparameters, all-linear finding)" }
  - { id: LoRAWR, title: "LoRA Without Regret (Schulman et al., Thinking Machines, 29 Sep 2025)", url: "https://thinkingmachines.ai/blog/lora/", used_for: "all sections: learning-rate sweeps, rank, targets, batch size, capacity, reinforcement learning (one lab's blog post; sweeps on Llama 3 and Qwen3 models)" }
  - { id: PEFT, title: "Hugging Face PEFT documentation: LoRA reference (main, read 25 Nov 2026; PEFT 0.22.0)", url: "https://huggingface.co/docs/peft/main/en/package_reference/lora", used_for: "default initialization, scaling, rsLoRA, DoRA, PiSSA, LoftQ, merging, quantized unmerge note" }
  - { id: PEFTGuide, title: "Hugging Face PEFT documentation: LoRA developer guide and Trainable Tokens (main, read 25 Nov 2026)", url: "https://huggingface.co/docs/peft/main/en/developer_guides/lora", used_for: "target_modules, all-linear, trainable_token_indices, modules_to_save, weight tying" }
  - { id: BnB, title: "bitsandbytes source, functional.py (create_normal_map), main branch as read in November 2026", url: "https://github.com/bitsandbytes-foundation/bitsandbytes/blob/main/bitsandbytes/functional.py", used_for: "how the 16 NF4 values are generated, including the quantile offset; the docstring on the offset was added in February 2026" }
  - { id: LearnsLess, title: "LoRA Learns Less and Forgets Less (arXiv v2, TMLR 2024)", url: "https://arxiv.org/abs/2405.09673", used_for: "abstract, introduction and setup: LoRA compared with full fine-tuning (Llama-2-7B)" }
  - { id: Adapters, title: "Parameter-Efficient Transfer Learning for NLP (Houlsby et al., arXiv 1902.00751)", url: "https://arxiv.org/abs/1902.00751", used_for: "abstract: adapter modules, 3.6% parameters within 0.4% of full fine-tuning on GLUE" }
  - { id: Prefix, title: "Prefix-Tuning: Optimizing Continuous Prompts for Generation (Li and Liang, arXiv 2101.00190)", url: "https://arxiv.org/abs/2101.00190", used_for: "abstract: 0.1% of parameters, a learned prefix" }
  - { id: PromptTuning, title: "The Power of Scale for Parameter-Efficient Prompt Tuning (Lester et al., arXiv 2104.08691)", url: "https://arxiv.org/abs/2104.08691", used_for: "abstract: soft prompts match model tuning as models grow" }
  - { id: Punica, title: "Punica: Multi-Tenant LoRA Serving (Chen et al., arXiv 2310.18547)", url: "https://arxiv.org/abs/2310.18547", used_for: "abstract: batched kernel for different LoRA models, the authors' throughput and latency figures" }
  - { id: SLoRA, title: "S-LoRA: Serving Thousands of Concurrent LoRA Adapters (Sheng et al., arXiv 2311.03285)", url: "https://arxiv.org/abs/2311.03285", used_for: "abstract: unified paging, adapters in host memory, the authors' throughput figure" }
  - { id: VLLMLoRA, title: "vLLM documentation: LoRA Adapters (latest, read 25 Nov 2026)", url: "https://docs.vllm.ai/en/latest/features/lora/", used_for: "per-request adapters, --lora-modules, max_loras, in-place reload" }
  - { id: LoftQ, title: "LoftQ: LoRA-Fine-Tuning-Aware Quantization for Large Language Models (Li et al., arXiv 2310.08659v4)", url: "https://arxiv.org/abs/2310.08659", used_for: "abstract: the gap between full fine-tuning and quantization plus LoRA, and an initialization that reduces it" }
  - { id: DoRA, title: "DoRA: Weight-Decomposed Low-Rank Adaptation (Liu et al., arXiv 2402.09353)", url: "https://arxiv.org/abs/2402.09353", used_for: "abstract: magnitude and direction decomposition" }
  - { id: ActRecompute, title: "Reducing Activation Recomputation in Large Transformer Models (Korthikanti et al., arXiv 2205.05198)", url: "https://arxiv.org/abs/2205.05198", used_for: "per-layer activation memory, used in the memory bill (derived in lecture 2)" }
  - { id: Llama3, title: "The Llama 3 Herd of Models (arXiv v3)", url: "https://arxiv.org/abs/2407.21783", used_for: "table 3: layer count, model and FFN dimensions, heads and key-value heads of the 8B model" }
  - { id: TRLDPO, title: "TRL documentation, DPO Trainer (v1.19.0, 25 Nov 2026)", url: "https://huggingface.co/docs/trl/v1.19.0/en/dpo_trainer", used_for: "constraint on adapters targeting lm_head" }
checked: 2026-11-25
---
## In brief

Suppose you own a huge, finished textbook, and a school wants a version for its own course. You could reprint all 1,000 pages with a few edits. Or you could leave the book exactly as it is and write a thin booklet of corrections: "on page 52, say this instead; on page 310, add this."

The booklet is tiny. It is cheap to write and cheap to store. A school that wants a different course gets a different booklet, and all of them share one copy of the book. To read the adapted version, you read the book and apply the booklet's changes as you go. If you want, you can also paste the corrections into the book once, so that reading is no slower.

That is the idea behind low-rank adaptation. The big model stays frozen. Training produces only a small set of numbers that describe the changes. Because the changes are small and structured, they can be stored in a tiny file. The booklet should have an entry for every kind of page, not only the chapters on one topic: the evidence below says corrections confined to the attention pages work worse than corrections spread over every layer.

A second trick shrinks the book itself. You print the frozen pages in a compressed, slightly blurry form that takes a quarter of the space, and unblur each page just when you read it. Together the two tricks let one ordinary graphics card adapt a model that would normally need a rack of them.

Where the analogy breaks: a booklet of corrections can say anything. A low-rank booklet can only describe changes of a limited shape. For small jobs the limit does not matter, and for large ones, such as teaching a model a whole new domain from billions of tokens, it does. And blurry printing loses a little, so the compressed book is never quite the original.

## 1. What full fine-tuning costs

Training with Adam holds weights, gradients and optimizer state for every parameter. Lecture 2 derives 16 bytes per parameter for mixed precision, and the QLoRA paper's figure uses 12: fine-tuning a 65-billion-parameter model in 16-bit "requires more than 780 GB of GPU memory" [QLoRA], which is exactly 12 bytes per parameter. Either way the bill is several times the size of the weights. And every task needs its own full copy of the model. For GPT-3 175B, the LoRA paper counts 350 GB per copy [LoRA].

**Parameter-efficient fine-tuning** (PEFT) trains only a small number of added parameters and leaves the rest frozen. The best-known method is **LoRA** (low-rank adaptation). **QLoRA** adds a second saving by storing the frozen weights in 4 bits. This lecture takes them in that order, with real code, and with the 2025 evidence that changed the recommended settings.

## 2. The LoRA update and its initialization

Take one weight matrix $W_0$ of shape $d \times k$. LoRA keeps it frozen and learns

$$h = W_0 x + \frac{\alpha}{r}\, B A x,$$

where $x$ is the input, $A$ has shape $r \times k$, $B$ has shape $d \times r$, and $r$ is the **rank**, a small number such as 8 or 16. The scale $\alpha/r$ uses a constant $\alpha$; the authors use it to reduce the need to retune hyperparameters when you change $r$ [LoRA]. The product $BA$ has the same shape as $W_0$ but can only represent updates of rank at most $r$.

![[diagram: 06-lora-overlay | The frozen matrix W and the trainable pair A and B add their outputs.]]

$A$ starts with random values and $B$ starts at zero, so $BA$ is zero and the model begins exactly as the pretrained one [LoRA]. The PEFT library's default does the same: Kaiming-uniform values for $A$ and zeros for $B$, so the adapter begins as an identity [PEFT].

Why is one matrix zero and the other random? Write $s = \alpha/r$ and let $G = \partial L/\partial W$ be the gradient of the loss with respect to the merged weight. The chain rule gives

$$\frac{\partial L}{\partial B} = s\,G A^{\top}, \qquad \frac{\partial L}{\partial A} = s\,B^{\top} G.$$

The gradient for $B$ contains $A$, and the gradient for $A$ contains $B$. At step 1, $B = 0$, so the gradient for $A$ is zero and only $B$ moves; once $B$ is nonzero, $A$ gets gradient too. If both started at zero, both gradients would be zero forever and nothing would train. If both started random, the update $BA$ would not start at zero and the first outputs would change. Zero on one side gives a start that is exactly the pretrained model and still lets training begin.

### The same thing in PEFT and from scratch

The code below builds LoRA twice on a small two-layer network: once by hand (a frozen linear layer plus $\frac{\alpha}{r}B(Ax)$) and once with `peft` 0.22.0, with the same frozen weights and the same $A$. It checks the claims above: the output at initialization equals the base model, the two versions agree after training, and `merge_and_unload()` produces plain linear layers with the same outputs.

```python
import copy, torch, torch.nn as nn
from peft import LoraConfig, get_peft_model

torch.manual_seed(0)

class LoRALinear(nn.Module):
    """LoRA written from scratch: frozen base linear plus (alpha/r) * B(A(x))."""
    def __init__(self, base, r, alpha):
        super().__init__()
        self.base, self.scale = base, alpha / r
        for p in self.base.parameters():
            p.requires_grad_(False)
        self.A = nn.Parameter(torch.empty(r, base.in_features))
        nn.init.kaiming_uniform_(self.A, a=5 ** 0.5)            # the init PEFT uses for A
        self.B = nn.Parameter(torch.zeros(base.out_features, r))
    def forward(self, x):
        return self.base(x) + self.scale * (x @ self.A.T) @ self.B.T

class Toy(nn.Module):
    def __init__(self):
        super().__init__()
        self.up, self.down = nn.Linear(32, 128), nn.Linear(128, 32)
    def forward(self, x):
        return self.down(torch.relu(self.up(x)))

base = Toy()
x, y = torch.randn(256, 32), torch.randn(256, 32)

# PEFT version
peft_model = get_peft_model(copy.deepcopy(base), LoraConfig(r=4, lora_alpha=8, target_modules=["up", "down"]))
# from-scratch version
scratch = copy.deepcopy(base)
scratch.up, scratch.down = LoRALinear(scratch.up, 4, 8), LoRALinear(scratch.down, 4, 8)
# give both the same A (B starts at zero in both)
for name in ("up", "down"):
    getattr(scratch, name).A.data = getattr(peft_model.base_model.model, name).lora_A["default"].weight.data.clone()

print("trainable (PEFT)   :", sum(p.numel() for p in peft_model.parameters() if p.requires_grad))
print("trainable (scratch):", sum(p.numel() for p in scratch.parameters() if p.requires_grad))
print("outputs equal at init (B = 0)  :", torch.allclose(peft_model(x), scratch(x)), "| equal to the base model:", torch.allclose(scratch(x), base(x)))

for model in (peft_model, scratch):
    opt = torch.optim.Adam([p for p in model.parameters() if p.requires_grad], lr=1e-2)
    for _ in range(50):
        loss = ((model(x) - y) ** 2).mean()
        opt.zero_grad(); loss.backward(); opt.step()
    print(f"loss after 50 steps: {loss.item():.4f}")
print("outputs equal after training   :", torch.allclose(peft_model(x), scratch(x), atol=1e-4), "max diff", (peft_model(x) - scratch(x)).abs().max().item())
merged = peft_model.merge_and_unload()
print("merged model equals adapter model:", torch.allclose(merged(x), scratch(x), atol=1e-4), "| type after merge:", type(merged.up).__name__)
```

```
trainable (PEFT)   : 1280
trainable (scratch): 1280
outputs equal at init (B = 0)  : True | equal to the base model: True
loss after 50 steps: 0.8316
loss after 50 steps: 0.8316
outputs equal after training   : True max diff 0.0
merged model equals adapter model: True | type after merge: Linear
```

The count is $r(d_{\text{in}} + d_{\text{out}})$ per adapted layer: $4\times(32+128) + 4\times(128+32) = 1{,}280$. (PyTorch 2.15.0, peft 0.22.0, CPU, seconds.)

## 3. Counting parameters, compute and memory

$W_0$ has $d \times k$ numbers. The pair $B$, $A$ has $r(d + k)$. For a square $4096 \times 4096$ matrix and $r = 8$ that is $65{,}536$ against $16{,}777{,}216$, or 0.39%. The LoRA paper adapted only the query and value matrices of each attention layer. For GPT-3 175B (96 layers, $d = 12{,}288$) at $r = 4$ that gives $2 \times 96 \times 2 \times 12{,}288 \times 4 = 18{,}874{,}368$ trainable parameters, about 18.9 million (the paper rounds to 18M). The checkpoint shrinks from 350 GB to about 35 MB, roughly 10,000 times smaller [LoRA].

**Memory.** Frozen weights need no gradient and no optimizer state. For GPT-3 175B the paper reports training memory falling from 1.2 TB to 350 GB, and a 25% faster training step [LoRA]. The "up to two thirds" figure it gives for memory is about gradient and optimizer state. Activations are not touched: at long sequence lengths they dominate the bill, and the memory section below shows by how much.

**Compute: which backward matmuls disappear.** For a linear layer with input width $d_{\text{in}}$, output width $d_{\text{out}}$ and $n$ tokens, a full fine-tune does three matrix multiplications of the same size per step: the forward pass ($2n\,d_{\text{in}}d_{\text{out}}$ FLOPs), the gradient with respect to the input, which the previous layer needs, and the gradient with respect to the weight. With the weight frozen, the third one is not needed. The second one still is: gradients must flow through every frozen layer to reach the adapters below it. So LoRA removes about one third of the matrix-multiplication work, and adds back a little: through the adapter there are a forward pass and three backward products of size $r$, so $3\times 2nr(d_{\text{in}} + d_{\text{out}})$ FLOPs. The code counts it for the Llama 3 8B shapes [Llama3] (32 layers, $d = 4096$, FFN width 14,336, 32 heads, 8 key-value heads), and also counts adapters for several target choices:

```python
# Llama 3 8B shapes from Table 3 of the Llama 3 paper: 32 layers, d = 4096, FFN 14,336, 32 heads, 8 key/value heads, vocabulary 128,000
L, d, ffn, heads, kv, vocab = 32, 4096, 14336, 32, 8, 128_000
dh = d // heads
mats = {"q": (d, d), "k": (d, kv * dh), "v": (d, kv * dh), "o": (d, d),
        "gate": (d, ffn), "up": (d, ffn), "down": (ffn, d)}                  # (d_in, d_out) of each linear layer in a block

block_params = sum(i * o for i, o in mats.values())
total = L * block_params + 2 * vocab * d                                       # + input embedding and output head (untied)
print(f"block linears {L * block_params / 1e9:.2f}B, embeddings and head {2 * vocab * d / 1e9:.2f}B, total {total / 1e9:.2f}B")

# ---- Matmul work per token for one linear layer d_in -> d_out (a multiply-add counts as 2 FLOPs)
def full_ft(i, o):                  # forward, gradient wrt input, gradient wrt weight
    return 2 * i * o * 3
def lora(i, o, r):                  # forward + input gradient through the frozen W, and 3 matmul pairs through the adapter
    return 2 * i * o * 2 + 3 * 2 * r * (i + o)
r = 16
print("square 4096 layer, r=16: LoRA / full fine-tune matmul FLOPs = %.3f" % (lora(d, d, r) / full_ft(d, d)))
tot_full = sum(full_ft(i, o) for i, o in mats.values())
tot_lora = sum(lora(i, o, r) for i, o in mats.values())
print("whole block (all 7 linears), r=16: %.3f   (attention scores, norms, softmax are not counted)" % (tot_lora / tot_full))

# ---- Adapter sizes
def adapter(names, r):
    return L * sum(r * (mats[n][0] + mats[n][1]) for n in names)
for label, names in (("all linear", list(mats)), ("attention only (q,k,v,o)", ["q", "k", "v", "o"]),
                     ("q and v only", ["q", "v"]), ("MLP only", ["gate", "up", "down"])):
    print(f"{label:26s} r=16: {adapter(names, 16) / 1e6:6.1f}M   r=1: {adapter(names, 1) / 1e6:5.2f}M")
```

```
block linears 6.98B, embeddings and head 1.05B, total 8.03B
square 4096 layer, r=16: LoRA / full fine-tune matmul FLOPs = 0.674
whole block (all 7 linears), r=16: 0.673   (attention scores, norms, softmax are not counted)
all linear                 r=16:   41.9M   r=1:  2.62M
attention only (q,k,v,o)   r=16:   13.6M   r=1:  0.85M
q and v only               r=16:    6.8M   r=1:  0.43M
MLP only                   r=16:   28.3M   r=1:  1.77M
```

![[diagram: 06-backward-matmuls | Freezing the weight removes the weight-gradient matmul, not the input-gradient one; the adapter adds a thin sliver of work.]]

The linear-layer work falls to about 0.67 of a full fine-tune. The measured speedup is smaller than that arithmetic suggests (the paper reports 25% on GPT-3 175B [LoRA]), because the attention score computation, normalization and activation functions do not shrink, and gradient checkpointing (below) adds a forward pass back. The count is my own FLOP arithmetic, not a timing. Three more things follow from it. The adapter is about 0.5% of the 8B model at $r = 16$ on all linear layers (41.9M of 8.03B). The embedding table and output head are 13% of the parameters and no linear-layer adapter touches them. And the number of adapted matrices and their widths set the size, not only the rank: the attention-only adapter is about half the size of the MLP-only one at the same rank, because the MLP matrices are wider.

## 4. How low a rank is enough

The LoRA paper's surprise was how small $r$ can be. On the WikiSQL task with adaptation of both query and value, accuracy was 73.4% at $r = 1$ and 73.8% at $r = 8$ [LoRA]. On these tasks, a rank-1 update captured almost all of the gain; the authors warn that a small rank will not work for every task. Their explanation builds on earlier work showing that pretrained models have a low "intrinsic dimension": they can learn a task well even when training is restricted to a small random subspace. They hypothesize that the weight change during adaptation has a low intrinsic rank too [LoRA]. They tested part of this. Training with $r = 8$ and with $r = 64$ from the same starting model, they compared the directions the two adapters learned, and found that the top directions of the rank-8 adapter overlap strongly with those of the rank-64 adapter. They read this as evidence that a few directions carry most of the change [LoRA]. This is an empirical finding on their tasks and models, not a law.

The experiment below makes the point in a case where we know the answer by construction. A frozen $64\times64$ matrix $W_0$ and a target $W^* = W_0 + \Delta$ where $\Delta$ has rank exactly 2. With 4,000 random inputs, only $A$ and $B$ are trained with Adam. The gradient with respect to $W$ is computed by hand, then the chain rule from section 2 gives the gradients for $B$ and $A$:

```python
import numpy as np

rng = np.random.default_rng(0)
d, n_true, N = 64, 2, 4000

W0 = rng.normal(size=(d, d)) / np.sqrt(d)                       # frozen "pretrained" weight
delta = rng.normal(size=(d, n_true)) @ rng.normal(size=(n_true, d)) / np.sqrt(d)   # true update, rank 2
W_star = W0 + delta
X = rng.normal(size=(N, d))
Y = X @ W_star.T

def train(r, steps=3000, lr=0.01, alpha=None):
    alpha = alpha or r
    A = rng.normal(size=(r, d)) * 0.1            # random init
    B = np.zeros((d, r))                          # zero init: the update starts at exactly 0
    mA, vA, mB, vB = (np.zeros_like(A), np.zeros_like(A), np.zeros_like(B), np.zeros_like(B))
    s = alpha / r
    for t in range(1, steps + 1):
        W = W0 + s * B @ A
        E = X @ W.T - Y                           # residual, shape (N, d)
        G = E.T @ X / N * 2                       # gradient of the squared error w.r.t. W
        gB, gA = s * G @ A.T, s * B.T @ G         # chain rule through W = W0 + s*B@A
        for p, g, m, v in ((A, gA, mA, vA), (B, gB, mB, vB)):
            m *= 0.9; m += 0.1 * g
            v *= 0.999; v += 0.001 * g * g
            p -= lr * (m / (1 - 0.9 ** t)) / (np.sqrt(v / (1 - 0.999 ** t)) + 1e-8)
    return np.mean((X @ (W0 + s * B @ A).T - Y) ** 2), B.size + A.size

print("loss with no update:", round(np.mean((X @ W0.T - Y) ** 2), 5))
for r in (1, 2, 4, 8, 64):
    loss, params = train(r)
    print("rank", r, "trainable", params, "final loss", f"{loss:.6f}")
print("full matrix has", d * d, "weights")
```

![[diagram: 06-rank-sweep | A rank-2 target is fit exactly from rank 2 up, and only partly at rank 1.]]

The table in the Worked example shows the result: rank 2 recovers the target with 256 numbers, one sixteenth of the full matrix, and rank 1 cannot. The best possible rank-1 update leaves a loss of $\sigma_2^2/64 = 0.734$, where $\sigma_2$ is the second singular value of $\Delta$ (6.85); training reached 0.743, within sampling noise of that limit.

A caution about reading this. The toy has a true change of rank 2 by construction. It invites tiny ranks, and for a supervised fine-tune on a large dataset capacity does bind (section 11). Rank 1 is the right size for some kinds of learning, notably reinforcement learning, and the wrong size for others.

## 5. Scale and learning rate

### Alpha over r

The LoRA authors scale the update by $\alpha/r$ to reduce the need to retune hyperparameters when $r$ changes. They say that with Adam, tuning $\alpha$ is "roughly the same as tuning the learning rate" if the initialization is scaled appropriately, and they set $\alpha$ to the first $r$ they try and do not tune it [LoRA]. The PEFT documentation describes a variant, rank-stabilized LoRA (`use_rslora=True`), that uses $\alpha/\sqrt{r}$ instead, which "stabilizes the adapters and increases the performance potential from using a higher `r`" [PEFT]. I did not test that claim on a real model, but a first-step calculation shows what each scale does.

On the first Adam step every entry of $B$ moves by about the learning rate in the direction of its gradient's sign, so the first change to the weight is $\Delta W = s\,\Delta B\, A$ for a scale $s$. The setting below is the $64\times64$ experiment, with $A$ drawn at standard deviation 0.1, learning rate 0.01 and $\alpha = 16$. For each rank and scale the program prints two things about $\Delta W$: its Frobenius norm, and the part of it that points along the descent direction $-G$ (the inner product with $-G$, divided by the norm of $G$), which is the part that reduces the loss:

```python
import numpy as np

rng = np.random.default_rng(0)
d, N = 64, 4000
W0 = rng.normal(size=(d, d)) / np.sqrt(d)
delta = rng.normal(size=(d, 2)) @ rng.normal(size=(2, d)) / np.sqrt(d)
X = rng.normal(size=(N, d))
Y = X @ (W0 + delta).T
G = 2 * (X @ W0.T - Y).T @ X / N                  # gradient with respect to W at the start
lr, alpha = 0.01, 16

def first_step(r):
    """Norm of the first change to W, and its component along the descent direction -G, for both scalings."""
    A = rng.normal(size=(r, d)) * 0.1
    out = []
    for scale in (alpha / r, alpha / np.sqrt(r)):
        dB = -lr * np.sign(scale * G @ A.T)        # first Adam step: every entry of B moves by lr
        dW = scale * dB @ A                        # the first change to W
        out.append((np.linalg.norm(dW), -np.sum(dW * G) / np.linalg.norm(G)))
    return out

ranks = (1, 4, 16, 64)
print("one initialization: norm of the first change to W")
print("rank  alpha/r  alpha/sqrt(r)")
for r in ranks:
    print(r, *[round(float(n), 3) for n, _ in first_step(r)])
means = np.mean([[first_step(r) for r in ranks] for _ in range(200)], axis=0)    # shape (ranks, 2 scalings, 2 quantities)
print("mean over 200 initializations:  norm (alpha/r, alpha/sqrt(r))  |  part along -G (alpha/r, alpha/sqrt(r))")
for r, row in zip(ranks, means):
    print(f"{r:4d}  {row[0, 0]:.3f} {row[1, 0]:.3f}             |  {row[0, 1]:.3f} {row[1, 1]:.3f}")
```

```
one initialization: norm of the first change to W
rank  alpha/r  alpha/sqrt(r)
1 1.138 1.138
4 0.525 1.05
16 0.28 1.119
64 0.165 1.317
mean over 200 initializations:  norm (alpha/r, alpha/sqrt(r))  |  part along -G (alpha/r, alpha/sqrt(r))
   1  1.029 1.029             |  0.096 0.096
   4  0.518 1.037             |  0.095 0.189
  16  0.274 1.097             |  0.092 0.369
  64  0.163 1.303             |  0.092 0.740
```

The norm falls with rank under $\alpha/r$ (1.138, 0.525, 0.280, 0.165 for one initialization; 1.029, 0.518, 0.274, 0.163 averaged over 200) and is nearly flat under $\alpha/\sqrt{r}$ (1.138, 1.050, 1.119, 1.317; 1.029 to 1.303 averaged). But the norm hides two parts. The part along the descent direction is the same for every rank under $\alpha/r$ (about 0.09 here, averaged over initializations) and grows like $\sqrt{r}$ under $\alpha/\sqrt{r}$ (0.096, 0.189, 0.369, 0.740 for ranks 1 to 64). What shrinks with rank under $\alpha/r$ is the random part of the step, which averages out as more rank-1 terms are added. So $\alpha/r$ makes the useful first step rank-independent, and $\alpha/\sqrt{r}$ makes it larger at high rank, which is what rsLoRA intends. This is one toy and one step, so it shows the direction of the effect, not what happens over a whole training run.

The Thinking Machines post gives the other half of the picture for real models. The $1/r$ factor makes the learning curve at the very start of training the same for every rank (it describes being worried that a bug had made the rank parameter do nothing), and the optimal learning rate is approximately independent of rank: it changed by a factor of less than 2 between rank 4 and rank 512, and was lower for rank 1 [LoRAWR]. So with $\alpha/r$ and Adam you can sweep the learning rate once and then change the rank. The post also notes that of the four knobs $\alpha$, the two learning rates and the initialization scale of $A$, only two combinations matter, because the others are redundant under Adam [LoRAWR].

### The learning-rate rule

The largest practical change since the LoRA paper is that the learning rate for LoRA is not the learning rate for full fine-tuning. In the Thinking Machines experiments the optimal LoRA learning rate was consistently about 10 times the full fine-tuning one, for supervised learning and for reinforcement learning. They fitted a function over 14 Llama and Qwen models and found a multiplier of 9.8; for runs shorter than about 100 steps, anecdotal evidence suggested about 15 times, because $B$ starts at zero and the effective learning rate of the adapter grows as $B$ grows [LoRAWR]. As of November 2026 that is one lab's finding from learning-rate sweeps on Llama 3 and Qwen3 models with $\alpha = 32$, not a law, and the post says it has no adequate theory for the factor of 10. The post cites LoRA Learns Less (its Figure S1, sampled evaluations) as finding a similar ratio [LoRAWR], and that study says an exhaustive learning-rate sweep for each method was crucial to a fair comparison [LearnsLess]. Two reference points: QLoRA trained with $r = 64$, $\alpha = 16$ on all linear layers at learning rates of $2\times10^{-4}$ (7B and 13B) and $10^{-4}$ (33B and 65B), with a constant schedule [QLoRA]; TRL's DPO documentation says adapters typically take a higher learning rate than full fine-tuning [TRLDPO].

The rule of thumb is then: start from the learning rate you would use for a full fine-tune, multiply by about 10, run a short sweep around it, and sweep before you compare ranks.

## 6. Where to put adapters

The LoRA paper adapted only the attention query and value matrices, and found that spreading a fixed parameter budget over query and value did better than putting it all in one matrix [LoRA]. That became the default: the PEFT library's default targets the attention query and value layers [PEFTGuide], and its documentation example uses a rank of 16, `lora_alpha` of 16, and dropout 0.1 [PEFT].

**That recipe is out of date for fine-tuning quality.** QLoRA reported that with the standard recipe on query and value it was "not able to replicate full finetuning performance for large base models", that the most critical choice was how many adapters are used in total, that LoRA on all linear layers was required to match full fine-tuning, and that the rank $r$ made no difference once all layers were adapted [QLoRA]. The PEFT guide says the same and supports it with `target_modules="all-linear"` [PEFTGuide].

The Thinking Machines experiments go further and separate the two possible explanations, more parameters versus better placement. On Llama-3.1-8B and a mixture-of-experts Qwen3 model, attention-only LoRA significantly underperformed MLP-only LoRA, and adding attention adapters on top of MLP adapters gave no further gain. It was not explained by parameter count: attention-only at rank 256 (0.25B parameters) underperformed MLP-only at rank 128 (0.24B) [LoRAWR]. The post offers a tentative explanation: the layers with the most parameters dominate the kernel that describes small fine-tuning steps, and the MLP holds most of the parameters [LoRAWR]. The post also notes that QLoRA found MLP plus attention better than MLP alone, which is better than attention alone, while its own results had the first two roughly equal [LoRAWR].

My count for the Llama 3 8B shapes (section 3) gives the same picture in parameters: at one rank, MLP-only has about twice the parameters of attention-only (28.3M against 13.6M at $r=16$). So "attention-only" is cheaper per rank, and also learns less per parameter in these sweeps.

Which do you pick? Adapt all linear layers, MLP included, and choose the rank by the amount of data (section 11). If the memory is tight, reduce the rank before you drop layers. If a tutorial or an older library default adapts only query and value, treat that as a legacy setting to change, not a recommendation.

## 7. 4-bit storage: NF4 and blocks

With LoRA the trainable part is tiny, but the frozen model still takes 2 bytes per weight: 130 GB for a 65B model. QLoRA quantizes the frozen weights to 4 bits. It uses three ideas [QLoRA]:

- **4-bit NormalFloat (NF4)**, a 4-bit data type whose 16 levels are placed to suit normally distributed weights.
- **Double quantization**: the per-block scaling constants are themselves quantized, saving about 0.37 bits per parameter.
- **Paged optimizers**: optimizer state that moves to CPU memory if the GPU runs out, to survive memory spikes (section 8).

Weights are stored in 4 bits and dequantized to 16-bit (bfloat16) only when used. The LoRA adapter stays in 16-bit and is the only part that trains. Gradients flow back through the frozen, quantized weights into the adapter [QLoRA]. QLoRA's headline: a 65B model fine-tuned on a single 48 GB GPU [QLoRA].

![[diagram: 06-qlora-flow | QLoRA stores the base in 4 bits, dequantizes per block for the multiply, and trains only the adapter.]]

The general machinery of block-wise quantization (absmax scaling, group size, outliers) is taught in the quantization lecture of the inference-and-serving course; this lecture keeps what is specific to QLoRA: how the NF4 levels are built, and what the constants cost.

### How NF4 is built

Quantization maps each weight to the nearest of 16 levels after scaling its block so that the largest absolute value is 1. For a plain 4-bit integer grid the levels are evenly spaced. But trained weights are roughly bell-shaped, so most lie near zero and few are large. NF4 puts the 16 levels at quantiles of the normal distribution, so each level covers about equal probability mass [QLoRA]. NF4 is described as "information theoretically optimal" for zero-centered normal data [QLoRA]; that is a statement about an idealized distribution, and real weights have outliers, which is why blocks are small.

The QLoRA paper lists the 16 values in its appendix E. The paper describes the recipe in two steps. Its equation 4 takes quantiles at $i/(2^k + 1)$. It then builds an asymmetric type, with $2^{k-1}$ quantiles for the negative side and $2^{k-1} + 1$ for the positive side, and merges them, dropping the duplicate zero. It does not say how to avoid the infinite quantiles at probabilities 0 and 1. Equation 4 alone, with the infinite end term dropped, gives a symmetric set of 15 levels that does not match the table (I computed it: its first positive level is 0.1079 against the table's 0.0796). The generating code in bitsandbytes fills the gap with an offset. Its `create_normal_map` takes normal quantiles at 9 evenly spaced probabilities from an `offset` of 0.9677083 down to 0.5 (keeping 8 positive values), mirrors 8 evenly spaced ones for the negatives (keeping 7), adds an exact zero, and divides by the maximum. A docstring added in February 2026, almost three years after the paper, says the default offset "was empirically optimized to minimize quantization error for typical neural network weight distributions" [BnB]. The repository publishes no measurement behind this. I implemented the recipe with the standard library and it reproduces the paper's 16 values to better than $10^{-6}$:

```python
import numpy as np
from statistics import NormalDist

paper_nf4 = [-1.0, -0.6961928009986877, -0.5250730514526367, -0.39491748809814453,
             -0.28444138169288635, -0.18477343022823334, -0.09105003625154495, 0.0,
             0.07958029955625534, 0.16093020141124725, 0.24611230194568634, 0.33791524171829224,
             0.44070982933044434, 0.5626170039176941, 0.7229568362236023, 1.0]

nd, offset = NormalDist(), 0.9677083
pos = [nd.inv_cdf(p) for p in np.linspace(offset, 0.5, 9)[:-1]]     # 8 positive quantiles
neg = [-nd.inv_cdf(p) for p in np.linspace(offset, 0.5, 8)[:-1]]    # 7 negative quantiles
nf4 = np.array(sorted(pos + [0.0] + neg))
nf4 /= np.abs(nf4).max()
print("max difference from the paper's table:", np.abs(nf4 - np.array(paper_nf4)).max())

def quantize(w, levels, block):
    w = w.reshape(-1, block)
    scale = np.abs(w).max(1, keepdims=True)                          # one constant per block
    idx = np.abs((w / scale)[..., None] - levels).argmin(-1)         # nearest level for every weight
    return (levels[idx] * scale).reshape(-1)

w = np.random.default_rng(0).normal(size=4096 * 64)
uniform = np.linspace(-1, 1, 16)
for name, lv in (("NF4", nf4), ("uniform 16", uniform)):
    for block in (64, 4096):
        print(name, "block", block, "MSE", round(float(np.mean((w - quantize(w, lv, block)) ** 2)), 5))

# One outlier per 4,096 weights (30 times too large): error on the OTHER weights, NF4
w_out = w.copy(); w_out[::4096] *= 30
keep = np.ones(w.size, bool); keep[::4096] = False
for block in (64, 4096):
    clean = np.mean(((w - quantize(w, nf4, block))[keep]) ** 2)
    dirty = np.mean(((w_out - quantize(w_out, nf4, block))[keep]) ** 2)
    print(f"block {block}: error on the other weights {clean:.4f} -> {dirty:.4f} with outliers")
```

```
max difference from the paper's table: 1.0833071983906706e-07
NF4 block 64 MSE 0.00846
NF4 block 4096 MSE 0.01217
uniform 16 block 64 MSE 0.01017
uniform 16 block 4096 MSE 0.02168
block 64: error on the other weights 0.0085 -> 0.0135 with outliers
block 4096: error on the other weights 0.0122 -> 0.3295 with outliers
```

On 262,144 standard-normal weights NF4 wins at both block sizes, and a small block helps both. A block of 64 is what QLoRA uses [QLoRA]. My test shows NF4 beating a uniform grid on Gaussian data; it does not show how either performs on the weights of a particular trained model, and QLoRA's own comparison between data types is on model accuracy, not just on error.

![[diagram: 06-nf4-levels | NF4 levels crowd toward zero, where normally distributed weights are dense.]]

### Why blocks are small, and what constants cost

One outlier per block stretches the scale and wastes levels for the other values. The last two lines of the printed output show it: multiplying every 4,096th weight by 30 raises the error on the other weights from 0.0122 to 0.3295 with one constant per 4,096 values, but only from 0.0085 to 0.0135 with blocks of 64. Small blocks contain the damage. The cost is one 32-bit constant per block: $32/64 = 0.5$ bits per parameter. Double quantization quantizes those constants to 8 bits in blocks of 256, leaving $8/64 + 32/(64 \cdot 256) = 0.127$ bits, a saving of 0.373 bits per parameter, about 3 GB for a 65B model [QLoRA]. So the frozen weights cost $4 + 0.127 = 4.127$ bits each.

## 8. The QLoRA memory bill

QLoRA's own measurement for a 7B model with LoRA parameters at about 0.2% of the weights: the adapter weights take 26 MB. The gradients of the loss with respect to the adapters' inputs take 567 MB, because they are activation-sized, and gradient checkpointing cuts that to about 18 MB per sequence. The 4-bit base model takes 5,048 MB [QLoRA]. Without checkpointing the three items sum to $5{,}048 + 567 + 26 = 5{,}641$ MB, of which the 4-bit base is 89.5%, the adapter inputs' gradients 10.1% and the adapter itself 0.5%. With checkpointing the sum is $5{,}048 + 18 + 26 = 5{,}092$ MB and the base is 99.1%. The authors conclude that aggressively reducing the number of LoRA parameters "yields only minor memory benefits", which is why they use adapters on every layer [QLoRA]. (That list leaves out the optimizer state for the adapter and the other activations, so the shares describe the listed items, not the whole footprint.) Cutting the adapter to a quarter of its size would save about 20 MB of 5,092, while 4-bit storage of the base took the model from 14 GB to about 5 GB.

**Paged optimizers.** QLoRA uses NVIDIA's unified memory feature, which does automatic page-to-page transfers between CPU and GPU and "works like regular memory paging between CPU RAM and the disk". The optimizer states are allocated as paged memory, automatically evicted to CPU RAM when the GPU runs out of memory, and paged back into GPU memory when the optimizer update needs them [QLoRA]. The purpose is to survive the spikes that gradient checkpointing causes when a mini-batch has a long sequence. The authors report that with batch size 16 on a 65B model on a 48 GB GPU the paged optimizer gave the same speed as a regular one, say paging only happens with long-sequence mini-batches, and leave open when slowdowns occur [QLoRA]. They give no speed table, so I cannot quote how much slower a QLoRA step is than a LoRA step. The architecture implies some cost, since every use of a frozen weight adds a dequantization, but I did not measure it.

**An end-to-end bill for an 8B model.** The program below completes the bill for Llama 3 8B with an $r = 16$ all-linear adapter, a batch of one sequence of 2,048 tokens, and the activation formula from lecture 2 [ActRecompute]. The assumptions are mine and are explicit: the transformer-block linear layers are stored at 4.127 bits; the embedding table and output head stay in bf16; adapter states cost 16 bytes per parameter; fp32 logits are counted once; I did not model dequantization buffers, the CUDA context or fragmentation.

```python
L, d, ffn, heads, kv, vocab = 32, 4096, 14336, 32, 8, 128_000      # Llama 3 8B, Table 3
dh = d // heads
mats = {"q": (d, d), "k": (d, kv * dh), "v": (d, kv * dh), "o": (d, d),
        "gate": (d, ffn), "up": (d, ffn), "down": (ffn, d)}
block_params = sum(i * o for i, o in mats.values())
total = L * block_params + 2 * vocab * d
r = 16
ad = L * sum(r * (i + o) for i, o in mats.values())                              # all-linear adapter parameters

GB = 1e9
nf4_bits = 4 + 8 / 64 + 32 / (64 * 256)                                          # 4.127 bits per weight
base = L * block_params * nf4_bits / 8 / GB
emb = 2 * vocab * d * 2 / GB                                                     # assumed bf16: embedding and head are not quantized
states = ad * 16 / GB                                                            # 16 bytes per trainable parameter (lecture 2)
s, b, a = 2048, 1, heads
per_layer = s * b * d * (34 + 5 * a * s / d)                                     # Korthikanti et al., 16-bit, no recomputation
act_none = L * per_layer / GB
act_full = (2 * s * b * d * L + per_layer) / GB                                  # layer inputs + one layer recomputed at a time
logits = s * b * vocab * 4 / GB                                                  # fp32 logits
print(f"4-bit blocks {base:.2f} GB | embeddings+head bf16 {emb:.2f} GB | adapter r=16 states {states:.2f} GB ({ad / 1e6:.1f}M params)")
print(f"activations: no recompute {act_none:.1f} GB, full recompute {act_full:.2f} GB | fp32 logits {logits:.2f} GB")
print(f"total with full recompute {base + emb + states + act_full + logits:.1f} GB; with none {base + emb + states + act_none + logits:.1f} GB")
print(f"for comparison, full fine-tune states at 16 bytes/param: {total * 16 / GB:.0f} GB; bf16 weights alone {total * 2 / GB:.1f} GB")
```

```
4-bit blocks 3.60 GB | embeddings+head bf16 2.10 GB | adapter r=16 states 0.67 GB (41.9M params)
activations: no recompute 30.6 GB, full recompute 1.49 GB | fp32 logits 1.05 GB
total with full recompute 8.9 GB; with none 38.0 GB
for comparison, full fine-tune states at 16 bytes/param: 128 GB; bf16 weights alone 16.1 GB
```

![[diagram: 06-memory-bill | The QLoRA bill for an 8B model: the base and the activations dominate, the adapter's states are a sliver.]]

Reading it. With full recomputation the job needs about 9 GB on this estimate, which is why QLoRA fits on a consumer card. Without recomputation the 2,048-token activations alone are 30.6 GB and the job no longer fits in 24 GB: the quantization and the adapter did nothing to that term, and LoRA does not remove it, because each adapted linear layer still needs its input stored to compute the adapter's gradient. The formula is derived for a standard multi-head layer and 16-bit activations, so for this model (grouped-query attention, SwiGLU, and in practice fused attention kernels that avoid storing the attention matrix) 30.6 GB is an upper-end number, not a prediction. Confirm with `torch.cuda.max_memory_allocated` on one step, not on belief.

## 9. Merging, swapping and serving adapters

**Merging** is addition: $W = W_0 + \frac{\alpha}{r} BA$, once, so inference has no extra latency [LoRA]. Removing is subtraction, which lets you recover $W_0$ and add a different adapter "with very little memory overhead" [LoRA]. For a quantized base there is a catch: merging means writing the sum back into a quantized or a 16-bit matrix. PEFT's documentation notes that on a quantized model unmerging is not exact, because merging re-quantizes the base weight and repeated merge and unmerge cycles can accumulate rounding error, and that small deviations after merging with quantization are expected [PEFT]. So after merging from a 4-bit base, re-run your evaluation on the merged model; do not assume the adapter's numbers carry over. One way to avoid the re-quantization is to merge into a 16-bit copy of the base (my suggestion, which I did not test here).

**Storing many.** The LoRA paper's example: 100 tasks stored as 100 full copies of a 350 GB model need about 35 TB, while one base plus 100 adapters of 35 MB needs about 354 GB [LoRA]. For the 7B model of section 8 with a 26 MB adapter, serving 50 customer-specific adapters costs $50\times26 = 1{,}300$ MB on top of one copy of the base. Fifty merged copies in 16 bits would be $50\times14 = 700$ GB.

**Serving many at once.** Merged weights differ per task, so a single batch cannot easily mix inputs for different adapters [LoRA]. Systems built to do exactly that exist. Punica adds a kernel that batches the adapter computations of different LoRA models around one shared base; its authors report 12 times the throughput of the serving systems they compared against, adding 2 ms of latency per token [Punica]. S-LoRA keeps all adapters in host memory, fetches those used by running requests into GPU memory with a unified pool shared with the KV cache, and reports up to 4 times the throughput of PEFT and of vLLM with naive LoRA support, while serving thousands of adapters [SLoRA]. Those are the authors' figures on their own benchmarks, and the comparison systems have since changed. vLLM now ships multi-adapter serving: you start the server with `--enable-lora` and `--lora-modules name=path`, a request names the adapter in its `model` field (or a `LoRARequest` offline), requests for different adapters run in parallel with base-model requests according to server settings such as `max_loras`, `max_lora_rank` and `max_cpu_loras`, and adapters can be loaded, unloaded and replaced in place at run time, which the documentation says is common in asynchronous reinforcement learning, where adapters are continuously updated [VLLMLoRA]. Dynamic loading carries a security warning in that documentation: do not enable it outside a trusted environment.

So the decision is: one adapter and latency-critical, merge it. Many adapters, serve them unmerged from a multi-LoRA server and pay a small per-token cost for the extra products.

### The new-special-token trap

A common mistake: you add chat tokens (or any new tokens) to the tokenizer, resize the embedding matrix, attach LoRA adapters to the linear layers, train, and the model never learns to use the tokens. The cause: the embedding rows of the new tokens are not in any adapter. With `target_modules="all-linear"` the frozen embedding matrix is untouched, so the new rows keep their initial values. Transformers initializes new rows by sampling around the old embeddings' mean with their covariance scaled by $10^{-9}$ (I read this in the 5.24 source; the log message at resize time omits the scaling, and the source falls back to the mean itself if the scaled matrix is not positive definite), so two new tokens start almost identical, and the model has nothing to tell them apart with.

PEFT documents the fixes. `trainable_token_indices` in `LoraConfig` trains only the embedding rows you list, saving memory and leaving the rest of the embedding matrix alone; `modules_to_save=["embed_tokens"]` trains and saves the whole matrix; weight tying between the input embedding and the output head (common in causal language models) changes what each setting does, and PEFT has a table for it [PEFTGuide]. TRL's DPO trainer adds one constraint: adapters targeting `lm_head` are not supported, so use `modules_to_save=["lm_head"]` [TRLDPO].

The experiment below is my own. It adds two new tokens, `<|a|>` and `<|b|>`, to GPT-2 small, and trains LoRA (rank 8, all linear layers) on a two-example task: after `<|a|>` the model must say " yes", after `<|b|>` it must say " no". If the model cannot tell the tokens apart, the best it can do is 50% on each, a loss of $\ln 2 = 0.693$.

```python
import torch
from peft import LoraConfig, get_peft_model
from transformers import AutoTokenizer, GPT2LMHeadModel

tok = AutoTokenizer.from_pretrained("gpt2")
tok.add_special_tokens({"additional_special_tokens": ["<|a|>", "<|b|>"]})       # two NEW tokens
a_id, b_id = tok.convert_tokens_to_ids(["<|a|>", "<|b|>"])
yes, no = tok(" yes").input_ids[0], tok(" no").input_ids[0]
inputs = torch.tensor([[a_id], [b_id]])          # "<|a|>" should be followed by " yes", "<|b|>" by " no"
labels = torch.tensor([yes, no])

def run(name, **extra):
    torch.manual_seed(0)
    model = GPT2LMHeadModel.from_pretrained("gpt2")
    model.resize_token_embeddings(len(tok))                       # make room for the new rows
    emb = model.get_input_embeddings().weight
    cos = torch.nn.functional.cosine_similarity(emb[a_id], emb[b_id], dim=0).item()
    cfg = LoraConfig(r=8, lora_alpha=16, target_modules="all-linear", fan_in_fan_out=True, **extra)
    model = get_peft_model(model, cfg)
    opt = torch.optim.Adam([p for p in model.parameters() if p.requires_grad], lr=3e-3)
    for _ in range(150):
        logits = model(inputs).logits[:, -1]
        loss = torch.nn.functional.cross_entropy(logits, labels)
        opt.zero_grad(); loss.backward(); opt.step()
    p = torch.softmax(model(inputs).logits[:, -1], -1)
    n = sum(q.numel() for q in model.parameters() if q.requires_grad)
    print(f"{name:34s} trainable {n:>9,}  cos(emb a, emb b) at start {cos:.3f}  final loss {loss.item():.3f}  "
          f"p(yes|a) {p[0, yes]:.2f}  p(no|b) {p[1, no]:.2f}")

run("LoRA on all linear layers only")
run("+ trainable_token_indices", trainable_token_indices={"wte": [a_id, b_id]})
```

```
LoRA on all linear layers only     trainable 1,179,648  cos(emb a, emb b) at start 1.000  final loss 0.693  p(yes|a) 0.50  p(no|b) 0.50
+ trainable_token_indices          trainable 1,181,184  cos(emb a, emb b) at start 1.000  final loss 0.000  p(yes|a) 1.00  p(no|b) 1.00
```

The new embeddings are nearly identical (cosine 1.000 to three decimals), the adapters see two inputs they cannot separate, and the loss stays at $\ln 2$. Training the two embedding rows adds only 1,536 parameters (2 × 768) and solves it. Two cautions. This is a toy in which the whole task is distinguishing the new tokens, and in a real run the model may learn some use of a new token from context, so the failure shows up as weaker behavior, not a flat loss. And what you must also check is the output side: a token the model never emits because its output row was never trained. For GPT-2, the input and output matrices are tied, and the same trainable rows serve both.

## 10. Alternatives and variants

**Adapters** (Houlsby et al.) insert small bottleneck layers in each Transformer block. They add 3.6% parameters per task and reach within 0.4% of full fine-tuning on GLUE [Adapters]. The LoRA paper's objection is latency: the added layers run sequentially and cannot be merged away. On GPT-2 medium with batch size 1 and 128 tokens it measured 19.8 ms for fine-tuned or LoRA, against 23.9 ms (+20.7%) and 25.8 ms (+30.3%) for the two adapter variants with 11M parameters, and only +2% to +3% at batch 32 and 512 tokens [LoRA]. So adapters cost the most exactly where interactive serving lives.

**Prefix tuning** learns a continuous prefix of "virtual tokens" with 0.1% of the parameters, and the authors report results comparable to fine-tuning in the full-data setting and better in low-data settings [Prefix]. **Prompt tuning** learns soft prompts for a frozen model and becomes competitive with full tuning as models grow beyond billions of parameters [PromptTuning]. The LoRA paper's complaint about both: they use up part of the sequence length, and prefix tuning was hard to optimize, with performance that changed non-monotonically with the number of trainable parameters [LoRA].

**Variants.** The PEFT documentation lists many of them and links their papers; its descriptions are the authors' claims, not independent comparisons.
- **rsLoRA** (`use_rslora=True`) scales by $\alpha/\sqrt{r}$ (section 5).
- **DoRA** (`use_dora=True`) splits the weight into magnitude and direction and uses LoRA for the direction; its authors report that it improves over LoRA on LLaMA and other models without extra inference cost once merged [DoRA]. PEFT notes it has more overhead than plain LoRA during training and recommends merging for inference [PEFTGuide].
- **PiSSA** initializes the adapter with the principal singular values and vectors of the weight; the PEFT documentation says it converges faster than LoRA and reduces quantization error compared with QLoRA, and that the SVD can take several minutes [PEFT].
- **LoftQ** addresses the gap the authors observed between full fine-tuning and quantization plus LoRA, with an initialization chosen to reduce the discrepancy between the quantized and full-precision model [LoftQ]. PEFT recommends considering it when you quantize the base [PEFT].

The number of variants is a signal: no single initialization or reparametrization has settled the field. A sensible workflow is to take plain LoRA on all linear layers as the baseline, tune the learning rate, and try a variant only against that baseline on your own evaluation.

## 11. LoRA versus full fine-tuning

The first LoRA paper reports that LoRA matches or beats full fine-tuning on the models and tasks it tested [LoRA]. A later study compared the two on programming and mathematics, in both instruction fine-tuning (about 100,000 prompt-response pairs) and continued pre-training (about 20 billion unstructured tokens), on Llama-2-7B. It found that "in the standard low-rank settings, LoRA substantially underperforms full finetuning", but that LoRA keeps the base model's performance outside the target domain better, and preserves more diverse generations. It also reports that full fine-tuning learns perturbations with a rank 10 to 100 times higher than typical LoRA configurations [LearnsLess]. These are not contradictory: the authors of the second study note that the earlier tasks "are relatively easy for modern LLMs", and they find that in instruction fine-tuning a high LoRA rank can close most of the gap, while in continued pre-training even high ranks do not [LearnsLess]. "Learns less" is a trade-off, not an insult: it also forgot less. If your goal is a narrow behavior change on a model you want to keep general, that is a feature; if your goal is to teach a new domain at length, it is a limit, and both come from the same property: the update is confined to a low-rank subspace.

### The capacity view

The Thinking Machines post turns this into a rule you can use. Their summary of when LoRA matches full fine-tuning [LoRAWR]:

1. LoRA is applied to all layers, especially the MLP layers (section 6).
2. LoRA is not capacity constrained: the number of trainable parameters exceeds the amount of information to be learned, which is estimated from the dataset size.

Their supervised experiments on instruction-following and reasoning datasets found that for small and medium-sized datasets LoRA performs the same as full fine-tuning; high-rank LoRAs and full fine-tuning have similar learning curves, and lower-rank LoRAs fall off the curve at a number of steps that depends on the rank, as the adapter fills up. For datasets that exceed LoRA's capacity, LoRA does worse, and the loss does not hit a hard floor but trains less efficiently. On size, they cite earlier work on the capacity of networks of about 2 bits per parameter, and note that language datasets have a loss of around 1 bit (0.69 nats) per token, so the first-epoch log-loss gives an upper bound on the bits needed to memorize a dataset. That overestimates the capacity needed for generalizable learning, and the post says how capacity requirements interact with the number of trainable parameters is an open question [LoRAWR]. A usable reading: a fine-tune on thousands to hundreds of thousands of examples is usually in the low-regret regime; continued pre-training on billions of tokens is not.

Their second caveat is batch size: in some settings LoRA is less tolerant of large batches, and the penalty is not removed by raising the rank, so they attribute it to the product-of-matrices parametrization [LoRAWR]. Both LoRA and full fine-tuning did best at smaller batch sizes in their experiment, so the gap may not matter in practice.

### Reinforcement learning needs very little capacity

The post's third claim: policy-gradient reinforcement learning matched full fine-tuning even at rank 1. The argument is about information. Supervised learning gives on the order of one bit per token; a policy-gradient method learns from an advantage, which is $O(1)$ bits per episode [LoRAWR]. For their math run on Llama-3.1-8B, about 10,000 problems with 32 samples each is 320,000 episodes, so at one bit per episode the whole run absorbs 320,000 bits. They put the rank-1 adapter at about 3 million parameters; my count for all linear layers in the blocks is 2.62M (section 3), the same order. DeepSeek-R1-Zero's 10,400 steps of 32 questions with 16 samples each are $10{,}400\times32\times16 = 5{,}324{,}800$ episodes, about 5.3 million bits, which the post says is below the parameter count of a low-rank LoRA, and it predicts the result could be replicated with LoRA [LoRAWR]. They verified it on Qwen3-8B-base with the DeepMath dataset, where ranks and full fine-tuning showed almost identical learning curves, similar AIME results, and the same lengthening chain of thought [LoRAWR]. The one-bit-per-episode count is the post's argument and applies to policy-gradient methods, not to RL in general: the authors say other algorithms could extract more information per episode. Lecture 7 uses this.

## Worked example

**Count the adapter.** GPT-3 175B has 96 layers and $d = 12{,}288$. Rank 4 on query and value matrices: each adapted matrix has $2 \times 12{,}288 \times 4 = 98{,}304$ adapter numbers against $12{,}288^2 = 150{,}994{,}944$ weights, 0.065%. With 192 adapted matrices the total is $98{,}304 \times 192 = 18{,}874{,}368$. Against 175 billion parameters that is a factor of 9,272; the paper's 10,000 refers to the checkpoint size, 350 GB against 35 MB.

**Fit a rank-2 change.** The code in section 4 prints the table. With no update the mean squared error was 2.235.

| rank | trainable numbers | final loss |
|---|---|---|
| 1 | 128 | 0.743 |
| 2 | 256 | 0.000000 |
| 4 | 512 | 0.000000 |
| 8 | 1,024 | 0.000000 |
| 64 | 8,192 | 0.000006 |

The full matrix has 4,096 weights. Rank 2 recovers the target with 256 numbers, one sixteenth as many. Rank 1 cannot: its floor is 0.734 and training reached 0.743.

**Memory for 65B.** Full fine-tuning at 12 bytes per parameter is 780 GB, matching the paper. QLoRA's frozen weights cost $4 + 8/64 + 32/(64\cdot256) = 4.127$ bits per parameter: $65\times10^9\times4.127/8 = 33.5$ GB. The 16-bit weights alone would be 130 GB. Adapters, their optimizer state and activations come on top; the paper reports the total fits under 48 GB [QLoRA].

**Memory for 8B.** Section 8's program: about 9 GB with full recomputation and 38 GB without, against 128 GB for the states of a full fine-tune alone.

## Limits and open questions

**What is established.** The update form, the parameter counts, the checkpoint size, the memory accounting, NF4's construction and its advantage over a uniform grid on Gaussian data (computed here), the zero-initialization gradient asymmetry, and the rank-recovery behavior in my toy. The real `peft` library matches a from-scratch implementation to the last bit on a small network.

**The recipe changed.** The query-and-value, rank-1-is-enough picture of the LoRA paper was replaced: QLoRA reported that all linear layers were needed and that rank mattered little once they were adapted, and the 2025 post found attention-only worse than MLP-only at matched parameters [QLoRA, LoRAWR]. Defaults travel poorly. If you copy a rank and a target list from a paper, check that its setting matches yours.

**One lab's results.** The learning-rate multiple of about 10, the large-batch penalty, the MLP finding and the rank-1 RL result come from one post, with sweeps on Llama 3 and Qwen3 models, a constant learning-rate schedule, log-loss rather than sampled evaluations for the supervised runs, and no adequate theory for the factor of 10 [LoRAWR]. The post cites LoRA Learns Less as finding a similar ratio and a similar MLP result, and QLoRA also found all-linear adapters better, so the direction is supported by more than one group, but treat the numbers as starting points.

**What QLoRA does not establish.** The authors "did not establish that QLoRA can match full 16-bit finetuning performance at 33B and 65B scales", because of the cost of the runs [QLoRA]. The 65B headline shows it is possible to train such a model on one GPU, not that the result equals full fine-tuning. They also find that benchmark performance depends on how similar the fine-tuning data is to the benchmark (FLAN v2 is similar to MMLU and does well there), so a good score can reflect data match as much as method [QLoRA].

**Quantization theory and practice.** NF4's optimality is for ideal Gaussians; the quantile offset in the reference implementation is, according to a 2026 docstring, chosen "empirically" with no published measurement [BnB]. QLoRA's text has no speed table for the dequantization cost, and merging from a 4-bit base is not exact [QLoRA, PEFT].

**Open.** How to choose rank and targets without a sweep; how much of full fine-tuning's advantage on hard tasks comes from rank alone, and how much from the product-of-matrices parametrization; how to estimate the capacity a task needs; and whether any variant beats tuned plain LoRA reliably. Reading adapter claims: ask which tasks, which base size, which rank and targets, and which metric. The LoRA, QLoRA and comparison papers differ on all four, and their conclusions differ with them.

## In practice

**A default to start from** (my synthesis of the sources, to be tuned on your data):

- `target_modules="all-linear"`, not query and value.
- Rank 16 to 64, with $\alpha$ set once (QLoRA used $r = 64$, $\alpha = 16$; the post used $\alpha = 32$) and left alone; sweep the learning rate, not $\alpha$.
- Learning rate about 10 times the one you would use for full fine-tuning, then sweep. Treat that as one lab's finding.
- Gradient checkpointing on, and a memory estimate from section 8 before you pick a GPU.
- `model.print_trainable_parameters()` as a sanity check: the trainable share should be around one percent or less, and it should not be zero.

```python
from peft import LoraConfig

config = LoraConfig(
    r=16,
    lora_alpha=32,
    lora_dropout=0.05,
    target_modules="all-linear",       # not just q_proj and v_proj
    task_type="CAUSAL_LM",
    # if you added tokens to the tokenizer, also train their embedding rows:
    # trainable_token_indices={"embed_tokens": new_token_ids},
)
```

**In a code review, look for:** a target list that is only query and value; a learning rate copied from a full fine-tune; added special tokens with no `trainable_token_indices` or `modules_to_save`; an adapter on `lm_head` in a DPO setup; an evaluation run only on the unmerged adapter; and a merge into a 4-bit base with no re-evaluation.

**Decisions.** Many tasks or customers on one base: adapters and a multi-LoRA server. One task, latency-critical: merge. A large new domain or billions of tokens: expect LoRA to learn less, raise the rank, or fine-tune fully. Reinforcement learning: a low rank is enough (lecture 7). Memory problems: check activations before you shrink the adapter.

**Metrics to watch.** Evaluation loss and your task metric against the full-fine-tune or prompting baseline; a general-capability floor (the forgetting check from lecture 4); peak memory per step; and, after merging, the same evaluation again.

**Common mistakes.** Shrinking the rank to save memory when activations dominate; comparing ranks at a fixed learning rate; forgetting that a quantized-base merge changes the weights; and reading a benchmark gain after QLoRA as a method effect when the data resembles the benchmark.

## Explain it back

<details><summary>Prompt: Explain to a colleague why LoRA initializes B to zero and A randomly, and what happens on the first step.</summary>

A good explanation covers:

- The update is $\frac{\alpha}{r}BA$, so zero $B$ makes the model start exactly as the pretrained one.
- The gradient for $B$ contains $A$, and the gradient for $A$ contains $B$, so with $B=0$ only $B$ moves on step 1.
- If both were zero, both gradients would be zero forever; if both were random, the model would start changed.
- The PEFT default does the same, and the toy check showed outputs equal to the base at initialization.
</details>

<details><summary>Prompt: Explain what LoRA saves in the backward pass and what it does not, and why memory falls less than the parameter count suggests.</summary>

A good explanation covers:

- A frozen layer needs no weight gradient and no optimizer state, so one of the three matmuls and the state disappear.
- The gradient with respect to the input is still needed, so every layer still takes part in the backward pass; the arithmetic gave about 0.67 of the linear-layer work.
- Activations are untouched, and at long sequences they dominate: 30.6 GB against 1.5 GB with recomputation in the 8B bill.
- The quantity that sets adapter size is the number and width of adapted matrices.
</details>

<details><summary>Prompt: Explain what you would put in a LoRA config for a new 7B fine-tune, and why not query and value only.</summary>

A good explanation covers:

- All linear layers, because QLoRA found them necessary and the 2025 sweeps found attention-only worse than MLP-only at matched parameters.
- Rank set by the amount of data; alpha fixed; learning rate about 10 times the full fine-tuning one, swept.
- The PEFT default and the original paper's choice are legacy settings.
- Say which of these is one lab's finding.
</details>

<details><summary>Prompt: Explain what QLoRA stores, what it computes in, and what it trains.</summary>

A good explanation covers:

- Frozen weights in NF4 blocks of 64 with 8-bit double-quantized constants: 4.127 bits per weight.
- Each block is dequantized to bf16 for the multiply; the 4-bit weights get no gradient.
- Only the 16-bit adapter trains; gradients flow through the frozen layers to reach it.
- The memory is dominated by the base and activations, and paged optimizers absorb spikes.
</details>

## Interview questions

<details><summary>Question: Explain LoRA: shapes, parameter count, initialization, merge.</summary>

**Model answer.** For a frozen $d\times k$ weight, learn $B$ ($d\times r$) and $A$ ($r\times k$) and compute $W_0x + \frac{\alpha}{r}BAx$. The trainable count is $r(d+k)$ per matrix: a $4096\times4096$ matrix at rank 8 has 65,536 against 16.8 million, 0.39%. $B$ starts at zero and $A$ random, so the model starts unchanged and the gradient for $A$ becomes nonzero only after $B$ moves. After training you compute $W_0 + \frac{\alpha}{r}BA$ once and serve it with no extra latency.

**Common weak answer.** "It trains a smaller model." It does not; the full model runs forward, and the saving is in gradients and optimizer state.

**Follow-up.** What if both were zero? Both gradients are zero and nothing trains.
</details>

<details><summary>Question: How do you choose rank, alpha and learning rate, and which modules do you adapt?</summary>

**Model answer.** Adapt all linear layers; QLoRA found that required to match full fine-tuning, and a 2025 study found attention-only underperformed MLP-only even at matched parameters. Rank by data amount, 16 to 64 for typical post-training, because rank mattered little once all layers were adapted. Set alpha once; with $\alpha/r$ the best learning rate is roughly independent of rank, so sweep the learning rate. Start from about 10 times the full fine-tuning rate (one lab's finding, with a lower rate for rank 1 and a higher one, around 15 times, for runs under about 100 steps).

**Common weak answer.** "Query and value, rank 8, as in the paper." That recipe is the one both QLoRA and the 2025 evidence say underperforms.

**Follow-up.** Why does the optimal LR not depend on rank? The $1/r$ factor makes the expected first update the same for any rank, so early training is rank-independent.
</details>

<details><summary>Question: Fit a QLoRA fine-tune of an 8B model on one GPU: do the memory bill.</summary>

**Model answer.** Frozen block linears: 6.98B parameters at 4.127 bits is about 3.6 GB. Embeddings and head in bf16: about 2.1 GB. An $r=16$ all-linear adapter has about 42M parameters; at 16 bytes each, 0.67 GB. Activations at 2,048 tokens: about 30 GB without recomputation and about 1.5 GB with full recomputation. Add 1 GB for fp32 logits. About 9 GB with recomputation, so a 24 GB card is fine. The dominant terms are the base and the activations, not the adapter.

**Common weak answer.** "4 bits times 8 billion is 4 GB." It omits the constants (4.127 bits), the unquantized embeddings, the adapter state and especially activations.

**Follow-up.** Does shrinking the rank help? Barely: 20 MB out of 5 GB in QLoRA's own breakdown.
</details>

<details><summary>Question: Why is QLoRA's NF4 better than int4, and why blocks of 64?</summary>

**Model answer.** Trained weights are roughly normal, so most are near zero. NF4 puts the 16 levels at quantiles of a normal distribution so each level covers about equal mass, while int4 spaces them evenly. On 262,144 normal weights NF4's error was 0.00846 against 0.01017 at block 64. Blocks are small because one outlier sets the scale for its block: with outliers the error on the other weights went from 0.0085 to 0.0135 at block 64, but from 0.0122 to 0.3295 at block 4096. The cost is a constant per block, 0.5 bits per weight, cut to 0.127 by double quantization.

**Common weak answer.** "NF4 is optimal." It is optimal for ideal zero-centered normal data, and the offset in the reference implementation is empirical.

**Follow-up.** What does double quantization save? About 0.373 bits per parameter, 3 GB at 65B.
</details>

<details><summary>Question: Does LoRA save time or memory at inference, and how do you serve 50 adapters?</summary>

**Model answer.** A merged adapter costs nothing at inference, and unlike adapter layers it adds no latency; the unmerged form adds small products per layer. For many adapters, keep one base copy and serve adapters unmerged from a multi-LoRA server: Punica and S-LoRA built the batched kernels and memory paging, and vLLM supports per-request adapters. Fifty 26 MB adapters on one 7B base cost 1.3 GB against 700 GB for merged copies. Merging from a 4-bit base re-quantizes and is not exact, so re-evaluate.

**Common weak answer.** "Merge them all." Merged weights differ per task, so batches cannot easily mix requests for different adapters.

**Follow-up.** What are the throughput numbers? The authors' own (Punica 12 times, S-LoRA up to 4 times) against the systems of that day.
</details>

<details><summary>Question: You added chat special tokens and trained LoRA, and the model never emits them or distinguishes them. Why?</summary>

**Model answer.** The new embedding rows are not part of the adapters. With all-linear targets the embedding matrix is frozen, new rows are initialized at the old embeddings' mean with a tiny spread, so they start nearly identical, and the adapters cannot separate inputs that look the same. In my GPT-2 test two new tokens never separated and the loss sat at $\ln 2$; training only their two embedding rows with `trainable_token_indices` took the loss to 0.000. Fix: `trainable_token_indices` or `modules_to_save` for the embedding (and the head, if untied; in TRL's DPO trainer use `modules_to_save=["lm_head"]`).

**Common weak answer.** "Train longer." More steps do not help a frozen input.

**Follow-up.** Why `trainable_token_indices` over `modules_to_save`? It trains only the listed rows and saves memory and disk, instead of the whole matrix.
</details>

<details><summary>Question: When does LoRA fall short of full fine-tuning, and can it do reinforcement learning?</summary>

**Model answer.** When it is capacity constrained: continued pre-training on billions of tokens, or large datasets, where LoRA Learns Less found it substantially underperformed on Llama-2-7B while forgetting less. For instruction-sized data a higher rank closes most of the gap, and the 2025 sweeps found parity when all layers are adapted and the dataset fits the capacity, with a possible large-batch penalty. Policy-gradient RL needs very little capacity (about one bit per episode), and that post found rank 1 matched full fine-tuning.

**Common weak answer.** "LoRA is always as good" or "LoRA is always worse." Both ignore the capacity and layer conditions.

**Follow-up.** How would you estimate capacity? First-epoch log-loss gives an upper bound on the bits to memorize the data; the real need is lower, and the post says this is open.
</details>

## Check yourself

<details><summary>A $4096 \times 4096$ matrix gets a rank-16 adapter. How many trainable numbers is that, and what fraction of the matrix?</summary>$16 \times (4096 + 4096) = 131{,}072$ numbers, out of $16{,}777{,}216$, or 0.78%.</details>

<details><summary>Which of the three matmuls of a linear layer's training step does freezing the weight remove?</summary>The gradient with respect to the weight. The forward pass and the gradient with respect to the input remain, because gradients must flow through frozen layers to reach the adapters below them.</details>

<details><summary>In QLoRA, where do gradients go and where do they not go?</summary>Gradients flow through the dequantized frozen weights to compute the adapter's gradients, but the 4-bit weights themselves get no gradient and no optimizer state. Only the adapter, in 16-bit, is updated.</details>

<details><summary>Why is the recommended `target_modules` now `"all-linear"` and not query and value?</summary>QLoRA found that adapting all linear layers was required to match full fine-tuning at the sizes it tested, and a 2025 study found attention-only LoRA underperformed MLP-only even at matched parameter counts.</details>

<details><summary>A target update has true rank 3. What do you expect from a rank-2 adapter?</summary>It cannot represent the update exactly, so a loss floor remains equal to the energy in the third singular direction. Rank 3 or more should fit. That mirrors the experiment, where rank 1 left a floor against a rank-2 target.</details>

## References
