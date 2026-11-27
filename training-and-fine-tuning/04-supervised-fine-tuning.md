---
format: 2
course: training-and-fine-tuning
order: 4
slug: supervised-fine-tuning
title: Supervised fine-tuning
promise: Decide whether a problem needs fine-tuning, build and check the training examples (template, end-of-turn token, loss mask, packing), compute how the loss mask and the loss average decide what the model learns, and recognize what SFT breaks.
visibility: public
video: false
minutes: 50
objectives:
  - Explain why a pretrained model does not follow instructions and what a demonstration set changes
  - Apply a rule for choosing between prompting, retrieval, fine-tuning and distillation, and name the evidence behind it
  - Render a chat example through its template, print each token with its label, and find a missing end-of-turn target, a drifted template or a cross-document packing leak
  - Compute the SFT loss with the prompt masked, and show how token-level and example-level averaging, accumulation and packing change the weight of each token
  - Choose a learning rate, epoch count and checkpoint for a small SFT run, and say how forgetting is measured and reduced
prerequisites: [the-training-loop, data-curation]
sources:
  - { id: InstructGPT, title: "Training language models to follow instructions with human feedback (arXiv 2203.02155)", url: "https://arxiv.org/abs/2203.02155", used_for: "introduction (misaligned objective), sections 3.2 to 3.5 and appendix C.1 (demonstration data, SFT training details), compute comparison" }
  - { id: T5, title: "Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer (arXiv 1910.10683)", url: "https://arxiv.org/abs/1910.10683", used_for: "sections 2.4, 3.1.2, Table 1 (text-to-text fine-tuning, value of pre-training, fine-tuning settings)" }
  - { id: Llama3, title: "The Llama 3 Herd of Models (arXiv 2407.21783)", url: "https://arxiv.org/abs/2407.21783", used_for: "sections 4.1.1 to 4.2.3 (chat format, SFT loss, learning rate, rejection sampling, SFT data statistics, quality control), section 3.2 (document attention mask)" }
  - { id: LIMA, title: "LIMA: Less Is More for Alignment (arXiv 2305.11206)", url: "https://arxiv.org/abs/2305.11206", used_for: "training protocol, 1,000-example result, ablations, limitations" }
  - { id: NewKnowledge, title: "Does Fine-Tuning LLMs on New Knowledge Encourage Hallucinations? (Gekhman et al., arXiv 2405.05904)", url: "https://arxiv.org/abs/2405.05904", used_for: "known versus unknown examples" }
  - { id: R1, title: "DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning (arXiv v2, 4 January 2026)", url: "https://arxiv.org/abs/2501.12948", used_for: "diagram 04-stages only: the 10,400 RL steps of DeepSeek-R1-Zero" }
  - { id: OpenAIOpt, title: "Optimizing LLM Accuracy (OpenAI API documentation, read 25 November 2026)", url: "https://developers.openai.com/api/docs/guides/optimizing-llm-accuracy", used_for: "context axis versus behavior axis; prompt engineering first; start with 50+ examples; representative examples; fine-tuning to cut prompt tokens" }
  - { id: Ovadia, title: "Fine-Tuning or Retrieval? Comparing Knowledge Injection in LLMs (Ovadia et al., arXiv 2312.05934)", url: "https://arxiv.org/abs/2312.05934", used_for: "retrieval against unsupervised fine-tuning for existing and new knowledge" }
  - { id: Tulu3, title: "Tulu 3: Pushing Frontiers in Open Language Model Post-Training (arXiv 2411.15124)", url: "https://arxiv.org/abs/2411.15124", used_for: "section 4.3 and Table 11 (SFT hyperparameters), loss aggregation and sum loss, stratified subsamples, prompt decontamination" }
  - { id: TRLSFT, title: "SFT Trainer (TRL documentation, main branch, read 25 November 2026)", url: "https://huggingface.co/docs/trl/main/en/sft_trainer", used_for: "completion-only and assistant-only loss, packing, padding-free, default and adapter learning rates, -100 ignore index" }
  - { id: TRLMem, title: "Reducing memory usage (TRL documentation, main branch, read 25 November 2026)", url: "https://huggingface.co/docs/trl/main/en/reducing_memory_usage", used_for: "packing with best-fit decreasing, FlashAttention requirement, padding-free batching" }
  - { id: TRLTemplates, title: "Chat Templates (TRL documentation, main branch, read 25 November 2026)", url: "https://huggingface.co/docs/trl/main/en/chat_templates", used_for: "generation markers, patched training templates and the template defects they fix" }
  - { id: HFTemplates, title: "Chat templates (Hugging Face Transformers documentation, main branch, read 25 November 2026)", url: "https://huggingface.co/docs/transformers/main/en/chat_templating", used_for: "add_generation_prompt, duplicated special tokens, templates for training" }
  - { id: Krell, title: "Efficient Sequence Packing without Cross-contamination (Krell et al., arXiv 2107.02027)", url: "https://arxiv.org/abs/2107.02027", used_for: "padding share, cross-contamination in packed self-attention" }
  - { id: Luo, title: "An Empirical Study of Catastrophic Forgetting in Large Language Models During Continual Fine-tuning (arXiv 2308.08747)", url: "https://arxiv.org/abs/2308.08747", used_for: "forgetting during instruction tuning, 1B to 7B parameters" }
  - { id: KimRush, title: "Sequence-Level Knowledge Distillation (Kim and Rush, arXiv 1606.07947)", url: "https://arxiv.org/abs/1606.07947", used_for: "training a student on a teacher's generated sequences" }
  - { id: InstructionModelling, title: "Instruction Tuning With Loss Over Instructions (Shi et al., arXiv 2405.14394)", url: "https://arxiv.org/abs/2405.14394", used_for: "loss over the instruction as an alternative to output-only loss" }
  - { id: HFCollator, title: "transformers 5.24 data_collator.py (DataCollatorForLanguageModeling, lines 800 and 894) and trl 1.19.0 sft_trainer.py (lines 212, 429 and 1081), read 25 November 2026", url: "https://github.com/huggingface/transformers/blob/main/src/transformers/data/data_collator.py", used_for: "labels equal to the pad id are set to -100 in the Transformers language-modeling collator; TRL's SFT collator pads labels by position and uses the end-of-sequence token as pad when none is set" }
checked: 2026-11-25
---
## In brief

Think about hiring someone who has read every book in a huge library but has never held a job. Ask them a question and they may continue your sentence, or answer with a quote from a novel, or ask three questions back. They know a great deal. They do not know what you want from them.

You fix this by showing, not telling. You write a few thousand examples of the exact behavior you want: a request, and a good reply to it. They read each pair, try to produce the reply themselves, and are corrected when they stray. After enough pairs they pick up the pattern. A question is followed by an answer, the answer is the right length, and when the answer is finished they stop.

That is supervised fine-tuning. For a conversation, the examples mostly teach the format of the exchange and the manner of a helpful reply. They can also teach a narrow skill, but they are a poor way to add facts, and sometimes they teach the model to bluff.

Four details decide whether it works, and each hides a bug. First, the correction applies only to the reply, never to the request. Second, the stop signal is part of the reply: if the model is never corrected on the moment to stop, it may not. Third, how you add up the corrections decides whose examples count most; a long reply and a short one weigh differently under different sums. Fourth, the new habits can crowd out old ones.

Where the analogy breaks: a person can tell you what they do not know, and a person's old skills do not vanish after a week of training on one task. A model told to produce a confident reply about something it never learned will often just produce a confident reply, and a model trained hard on one format can lose ground on text unlike it. Before any of this, decide whether you need to train at all.

## 1. Why a base model does not follow instructions

A pretrained model is trained to continue text, which is not the same thing as following a request. **Supervised fine-tuning** (SFT) continues training the same model on a much smaller set of demonstrations, pairs of a prompt and a good reply, using the same next-token loss as before. The compute is tiny next to pre-training, but it moves the model from "continue this document" to "answer this person".

The InstructGPT authors state the problem directly. The pre-training objective, "predicting the next token on a webpage from the internet", is different from the objective "follow the user's instructions helpfully and safely", so they say the language modeling objective is misaligned [InstructGPT]. A base model given "q: where did the cat sit? a:" has no reason to treat that as a question. A web page might continue with another question, a list of questions, or an unrelated paragraph.

The T5 paper shows the same mechanism in a simpler form. It converts every task to text: input text with a task prefix, output text. For example "translate English to German: That is good." should produce "Das ist gut." The model is trained with the same maximum-likelihood loss for every task [T5]. Fine-tuning is the move from general text to a specific format. Classification outputs a label word, and if the model emits a word that is not a valid label, the answer counts as wrong (the T5 authors say they never saw this happen); the STS-B similarity score is rounded to the nearest 0.2 and written as a string like "2.6", which turns regression into a 21-way classification [T5]. SFT today uses the same trick at a larger scale: define the behavior as a text pattern, then train the model to produce it. The consequence is that evaluation must use the pattern too. If your evaluation parses the reply for a label, a number or a code block, measure the parse-failure rate separately from the accuracy: a format fix can look like a capability gain.

## 2. When to fine-tune at all

Fine-tuning is the last of several levers, not the first. OpenAI's guide to optimizing accuracy puts the choice on two axes. If the problem is **context** (the model lacks knowledge because it was not in its training set, its knowledge is out of date, or it needs proprietary information), the lever is giving it the information: prompt context and retrieval. If the problem is **behavior** (inconsistent output and formatting, the wrong tone or style, reasoning not followed consistently), the lever is training the model on examples [OpenAIOpt]. The guide says to start with prompt engineering and an evaluation, because it is often the only thing needed and it gives a baseline; and it warns that these are levers for different problems, not a fixed order of escalation [OpenAIOpt].

The research evidence agrees on the first axis. Ovadia et al. compared unsupervised fine-tuning with retrieval-augmented generation on knowledge-intensive tasks and found that retrieval consistently outperformed fine-tuning for both knowledge the model already had and entirely new knowledge, and that models struggle to learn new facts by fine-tuning, though exposing them to many paraphrases of a fact helped [Ovadia]. Gekhman et al. (section 10) find that new facts are learned slowly and that learning them raises hallucination. Put together:

- **Facts that change or must be cited**: retrieve. A model cannot cite a document it only absorbed, and weekly changes need a retraining run.
- **Format, style, a schema or a skill**: a candidate for SFT, after the prompt baseline fails. Measure the failure first (for a schema the model ignores, the parse-failure rate), and try the cheaper tools: a clearer prompt, examples in context, and the structured-output or strict mode your API offers (the tool-contracts lecture of the agents course covers strict mode).
- **A long few-shot prompt at high volume**: fine-tuning can replace the in-context examples with trained behavior and so shorten every prompt; OpenAI lists minimizing prompt tokens as a benefit of fine-tuning [OpenAIOpt]. Keep the long prompt as the baseline and compare on a held-out set.
- **A big model's behavior in a small, cheap model**: distillation, which is SFT on the big model's outputs (section 3).

The same guide recommends starting with 50 or more examples, evaluating, and scaling up only if needed; it says quality of training data matters more than quantity and that the most common pitfall is training data that differs subtly from what the model sees in production [OpenAIOpt]. Both fit the LIMA evidence below. These rules are vendor guidance and one study; they are defaults to test. Everything about how to build the held-out evaluation, compare with the prompt-only baseline and decide to ship belongs to the course's lecture on evaluating and shipping a fine-tune (lecture 8); this lecture covers building the training examples correctly.

## 3. Where demonstrations come from

InstructGPT's SFT set had about 13,000 prompts, each with a human-written reply, from the API and from labelers. About 40 contractors wrote the data [InstructGPT]. The paper's own words are that the resulting model aligns to "the stated preferences of a specific group of people (mostly our labelers and researchers), rather than any broader notion of 'human values'" [InstructGPT]; lecture 5 returns to whose preferences these are.

Llama 3 builds its SFT set differently. For each human-written prompt it samples 10 to 30 replies from its latest model, scores them with a reward model, and keeps the best. This is **rejection sampling**. It adds synthetic data aimed at specific skills, and a small amount of human-curated data. The paper notes that many training targets are model-generated, though it still calls the stage supervised fine-tuning [Llama3]. Two engineering details: PagedAttention (a memory manager for the attention cache) lets the prompt's cache pages be shared across all the samples, for a reported throughput gain of over 2 times; and the loop is iterative, over six rounds, each round's model generating the next round's data [Llama3].

**Distillation** is the same idea with a different teacher: SFT on a stronger model's outputs. Kim and Rush's sequence-level distillation trains a student on the sequences a teacher generates (its best beam search output) instead of on human references; their best student ran 10 times faster than its teacher with little loss in translation quality [KimRush]. For language models the recipe is the same: sample from the teacher, filter, train. Lecture 7 shows reasoning distillation. The cost is that the student inherits the teacher's taste and mistakes, and that any benchmark leakage in the teacher's data comes along.

Size varies enormously. The LIMA paper fine-tuned a 65-billion-parameter model on exactly 1,000 examples, about 750,000 tokens, 750 taken from community forums and 250 written by the authors [LIMA]. For scale: Llama 3's pre-training used 15.6 trillion tokens. One pass over LIMA's data is about one part in 20 million of that, and its 15 passes are still only about one part in 1.4 million.

![[diagram: 04-stages | Where SFT sits among the four stages of post-pre-training, with the data each uses.]]

Table 7 of the Llama 3 paper gives the composition of its SFT mix [Llama3]:

| Category | Share of examples | Avg. turns | Avg. tokens per example | Avg. tokens in final reply |
|---|---|---|---|---|
| General English | 52.66% | 6.3 | 974.0 | 317.1 |
| Reasoning and tools | 21.19% | 3.1 | 661.6 | 301.9 |
| Code | 14.89% | 2.7 | 753.3 | 374.5 |
| Exam-like | 8.14% | 2.3 | 297.8 | 173.4 |
| Multilingual | 3.01% | 2.7 | 520.5 | 289.7 |
| Long context | 0.11% | 6.7 | 38,135.6 | 740.5 |

The overall average is 846 tokens per example, of which about 310 are the final reply. If only the final reply carries loss, at most 37% of the tokens read in an SFT batch ($310.4/846.1$) are scored. Long-context examples are 0.11% of the examples but, at about 38,000 tokens each, about 45 times the average cost.

## 4. Curating SFT data

Lecture 1 (section 11) teaches the machinery for post-training data: rule-based cleaning, topic and quality scoring, difficulty scoring, semantic deduplication and decontamination of prompts, as Llama 3 and Tulu 3 do them. Here is what is specific to SFT.

**Quality and diversity beat volume, for style.** LIMA ran ablations on a 7B model, graded by ChatGPT on a 1 to 6 scale, using at least 2,000 examples because 1,000 was less stable at that size. Training on quality-filtered Stack Exchange data (varied prompts) beat training on wikiHow data (uniform prompts), at 2,000 examples each. Training on unfiltered Stack Exchange scored 0.5 points below filtered. And doubling the training set, up to a 16-fold increase, did not improve quality; the curve was flat [LIMA]. The authors conclude that the scaling laws of alignment "are not necessarily subject to quantity alone, but rather a function of prompt diversity while maintaining high quality responses" [LIMA]. Read this with care: the grader is another model, the diversity comparison swaps one source for another, and the 7B setting is not the 65B model of the headline result. The Tulu 3 authors, with far more data, report the opposite direction on average: their models kept improving as stratified subsamples of the SFT mix grew, with large gains on GSM8K, while TruthfulQA fell [Tulu3]. Style needs little data; skills such as math need coverage.

**What to check in a dataset before training:**
- **Read a random sample**, 50 examples, after rendering them through the final template (section 5).
- **Deduplicate and decontaminate** against every evaluation you will report; Tulu 3 found that datasets of real user conversations (ShareGPT, WildChat, LMSYS-Chat) overlapped with evaluation sets and should be decontaminated before use (lecture 1, section 10).
- **Check the length distribution and the per-source token shares.** Under a token mean, the share of loss weight follows token counts, not example counts (section 7).
- **Audit for facts the base model lacks.** Examples that state facts the model does not know are learned slowly and raise hallucination (section 10), so filter or test for them in closed-book style data.
- **Check agreement.** If several people wrote or rated examples, measure how often they agree: InstructGPT's labelers agreed on 72.6% of comparisons (77.3% for held-out labelers), a measure of how much of the target is taste [InstructGPT].
- **Match production.** Examples must look like what the model will see, including the system prompt and any retrieved context [OpenAIOpt].
- **Keep the model-written targets honest.** Rejection-sampled data inherits the reward model's preferences; if the reward model likes a style, the SFT set becomes a record of it. Llama 3 does not publish an analysis of what diversity this costs, so the cost is unmeasured here [Llama3].

## 5. Chat templates, special tokens and stopping

Fine-tuning data is text, so a conversation must be written as a token sequence. Llama 3 defines a chat protocol with header tokens that mark who is speaking and to whom, and termination tokens that mark when a speaker is done; it supports several messages in one turn, for example sending a message to a tool and then to the user [Llama3]. LIMA adds an end-of-turn token after each utterance, a new token instead of the pre-trained end-of-sequence token, to avoid mixing the new meaning with an old one [LIMA]. These tokens teach the model when to stop. Two consequences. The **template is part of the interface**: a model fine-tuned with one set of markers may generalize poorly if a deployment uses different ones. And the **end-of-turn token is part of the answer**: if the loss mask includes it, the model learns to stop; if the mask excludes it, the model gets no training signal for stopping and may keep generating.

Real tooling has sharp edges here, and the documentation lists several.
- Hugging Face's chat-template guide warns that templates already include their special tokens, and adding more when you tokenize the rendered text duplicates them; pass `add_special_tokens=False` when you tokenize rendered text. For training it says to render with `add_generation_prompt=False`, because the tokens that prompt an assistant reply are not wanted in a finished example [HFTemplates].
- TRL's assistant-only loss needs the template to wrap assistant output in `{% generation %}` and `{% endgeneration %}` markers so that `return_assistant_tokens_mask=True` can build the mask [TRLSFT]. TRL ships patched templates for common model families, and their descriptions are a list of real defects. The assistant's content and its end-of-turn token (the token the model must learn to produce and to stop on) go inside the markers while the prompt cue stays outside. One shipped DeepSeek-R1-distill template removed everything up to a `</think>` marker from the assistant text, "which would silently remove the reasoning from the training target" [TRLTemplates].
- Padding must be ignored in the loss with an ignore index, `-100` by default [TRLSFT]. This is the same masking as the 0/1 vector of section 6: positions labeled `-100` contribute no loss and no gradient.

**A cause of "the model never stops" that I can reproduce.** Many tokenizers have no pad token, and the usual fix is `pad_token = eos_token` (TRL's SFT trainer itself falls back to the end-of-sequence token when no pad token is set [HFCollator]). If the collator then masks every position whose id equals the pad id, it also masks the real end-of-turn token (the same id), so the stop signal is never trained. This is not hypothetical: the Transformers language-modeling collator `DataCollatorForLanguageModeling` does exactly that, setting every label equal to the pad id to −100 (transformers 5.24, `mlm=False`), while TRL's SFT collator masks padding by position and does not [HFCollator]. The code below uses the real GPT-2 tokenizer in `transformers` 5.24 with a toy chat template of mine whose end-of-turn token is GPT-2's `<|endoftext|>`. It renders an example, prints each token with its label, reproduces the bug, and defines a check that catches it and one more bug, a template that drifted between training and serving.

```python
import torch, transformers
from transformers import AutoTokenizer
print("transformers", transformers.__version__)

tok = AutoTokenizer.from_pretrained("gpt2")                  # GPT-2's tokenizer; the chat template below is my own toy
tok.chat_template = (
    "{% for m in messages %}"
    "{% if m['role'] == 'user' %}{{ '<|user|>\n' + m['content'] + '\n' }}"
    "{% else %}{{ '<|assistant|>\n' }}{% generation %}{{ m['content'] + eos_token }}{% endgeneration %}{{ '\n' }}"
    "{% endif %}{% endfor %}"
    "{% if add_generation_prompt %}{{ '<|assistant|>\n' }}{% endif %}")
data = [
    [{"role": "user", "content": "Where did the cat sit?"}, {"role": "assistant", "content": "On the mat."}],
    [{"role": "user", "content": "Name a color."}, {"role": "assistant", "content": "Blue."}],
]

def encode(chat):                                           # the template marks which tokens the assistant writes
    out = tok.apply_chat_template(chat, tokenize=True, return_dict=True, return_assistant_tokens_mask=True)
    ids = torch.tensor(out["input_ids"]); m = torch.tensor(out["assistant_masks"])
    return ids, torch.where(m == 1, ids, torch.tensor(-100))

def show(ids, labels, last=7):                              # print each token with its label: the check to run on every dataset
    print("  ".join(f"{tok.decode(int(i))!r}:{'--' if l < 0 else 'train'}" for i, l in list(zip(ids, labels))[-last:]))

ids, labels = encode(data[0])
print("rendered:", repr(tok.decode(ids)))
show(ids, labels)

# The classic bug: pad with the end-of-sequence token, then mask every position whose id equals the pad id.
tok.pad_token = tok.eos_token
enc = [encode(c) for c in data]
batch = tok.pad({"input_ids": [e[0].tolist() for e in enc]}, return_tensors="pt")
width = batch["input_ids"].shape[1]
bad = torch.stack([torch.cat([e[1], torch.full((width - len(e[1]),), -100)]) for e in enc])   # prompt masked, padding masked
bad[batch["input_ids"] == tok.pad_token_id] = -100        # "ignore padding": but the real end-of-turn token has the same id
print("buggy labels, example 0:"); show(batch["input_ids"][0], bad[0], last=4)

def check(ids, labels):
    assert (labels[:20] == -100).all(), "a prompt token is being trained"
    assert labels[(ids == tok.eos_token_id).nonzero()[0]] == tok.eos_token_id, "end-of-turn is not a training target"
    prefix = tok.apply_chat_template(data[0][:1], tokenize=True, add_generation_prompt=True, return_dict=True)["input_ids"]   # what the server sends
    assert ids[:len(prefix)].tolist() == prefix, "serving prompt is not a prefix of the training text"
try:
    check(batch["input_ids"][0][batch["attention_mask"][0] == 1], bad[0][batch["attention_mask"][0] == 1]); print("buggy labels pass the check")
except AssertionError as e: print("check fails on the buggy labels:", e)
check(ids, labels); print("correct labels pass the check")

# A template that drifted between training and serving: the server's prompt is no longer a prefix of what was trained on.
tok.chat_template = tok.chat_template.replace("{{ '<|assistant|>\n' }}{% endif %}", "{{ '<|assistant|> ' }}{% endif %}")
try: check(ids, labels)
except AssertionError as e: print("check fails on the drifted serving template:", e)
```

![[diagram: 04-token-labels | In the correct labels the answer and the end-of-turn token carry loss; masking padding by token id removes the end-of-turn token.]]

It prints the rendered text `<|user|>\nWhere did the cat sit?\n<|assistant|>\nOn the mat.<|endoftext|>\n`, and the tail of the labels: `On`, ` the`, ` mat`, `.` and `<|endoftext|>` carry loss, the surrounding newlines do not. In the buggy collation `<|endoftext|>` shows `--`, and the check fails with "end-of-turn is not a training target". The correct labels pass. Last, a serving template that renders the assistant cue as `<|assistant|> ` instead of `<|assistant|>\n` fails the prefix test: the model would be asked to continue from tokens it never saw in training. Run this check on a sample of every dataset, and run it in CI: it takes seconds and it prints what the model will actually see.

## 6. The masked loss

For a prompt $x$ and a reply $y = (y_1, \dots, y_n)$, the SFT loss is

$$\mathcal{L} = -\frac{1}{n}\sum_{t=1}^{n} \ln p_\theta\left(y_t \mid x, y_{<t}\right).$$

Here $p_\theta$ is the model, $y_t$ is the $t$-th reply token, and the conditioning includes the whole prompt and the reply so far. The sum runs over reply tokens only. Llama 3 states it plainly: a standard cross-entropy loss on the target tokens, "while masking loss on prompt tokens" [Llama3]. The prompt is still fed into the model; it is just not scored. You want the model to learn to produce replies given prompts, and scoring the prompt as well would spend training effort teaching it to predict user questions.

In libraries the mask is a label value. Positions with the label `-100` are ignored by `cross_entropy(..., ignore_index=-100)`, which is the default. The next code block shows that the library's mean equals a hand-computed mean over the unmasked tokens (the token mean of section 7), and that the example mean is a different number.

```python
import torch, torch.nn.functional as F
torch.manual_seed(0)
V = 50
logits = torch.randn(2, 6, V)                                 # 2 examples, 6 positions each
labels = torch.randint(0, V, (2, 6))
labels[0, :4] = -100                                          # example 0: 4 prompt positions, 2 answer positions
labels[1, :1] = -100                                          # example 1: 1 prompt position, 5 answer positions
mask = (labels != -100).float()

per_token = F.cross_entropy(logits.view(-1, V), labels.view(-1), ignore_index=-100, reduction="none").view(2, 6)
print("ignored positions have loss", per_token[0, 0].item(), "(no gradient either)")
print("library mean   :", F.cross_entropy(logits.view(-1, V), labels.view(-1), ignore_index=-100).item())
print("token mean     :", ((per_token * mask).sum() / mask.sum()).item())            # the same number: mean over non-ignored tokens
print("example mean   :", ((per_token * mask).sum(1) / mask.sum(1)).mean().item())   # a different number
```

It prints 0.0 for an ignored position, 4.88494 for both the library mean and the token mean, and 4.95206 for the example mean.

The diagram shows a toy case with real numbers. A small character-level model, trained only on a few sentences, is asked to predict every character of "q: where did the cat sit? a: on the mat." The prompt part scores badly because the model has never seen that format. Counting every position gives a mean loss of 2.13. Counting only the answer gives 1.57.

![[diagram: 04-loss-mask | Per-position loss on a prompt and answer pair: the prompt positions, left of the dashed line, are masked out.]]

**Masking the prompt is a default, not a law.** TRL's SFT trainer computes the loss on the completion only for prompt-completion data and offers assistant-only loss for conversations, which trains on every assistant turn, not only the last; for plain text data the default is the whole sequence [TRLSFT]. Shi et al. propose "instruction modelling", applying the loss to the instruction and prompt as well, and report better results in many settings across 21 benchmarks, most often when instructions are long and outputs short, or when few training examples are used; they attribute the gain to less overfitting and say they are not proposing it as a replacement for current practice [InstructionModelling]. Which turns get loss in multi-turn data is likewise a choice the papers I opened do not settle: Llama 3 says it masks the prompt tokens and does not say whether earlier assistant turns inside the context are trained on [Llama3]. Treat the mask as a hyperparameter to test on your own evaluation, with the default as the baseline.

## 7. Whose tokens count: the averaging choice

A batch holds several examples of different lengths. There are two natural ways to average. The **token mean** adds up the loss over every reply token in the batch and divides by the number of reply tokens. The **example mean** averages the loss within each example, then averages across examples.

These are not equivalent. Suppose one answer has 5 tokens and another has 95. Under the token mean, every token has weight $1/100$, so the long answer gets 95% of the total weight. Under the example mean, each example gets weight $1/2$, so each token of the short answer has weight $1/10$ and each token of the long answer has $1/190$. The short answer's tokens count 19 times more.

![[diagram: 04-loss-weights | The same batch under two averaging rules gives very different weight to short answers.]]

```python
import numpy as np

rng = np.random.default_rng(0)
V = 50

def token_losses(logits, targets):
    z = logits - logits.max(-1, keepdims=True)
    log_p = z - np.log(np.exp(z).sum(-1, keepdims=True))
    return -log_p[np.arange(len(targets)), targets]

def sft_loss(examples, mode):
    """examples: list of (logits, targets, loss_mask). mode: 'token' or 'example'."""
    if mode == "token":                                   # one mean over every counted token in the batch
        total = sum((token_losses(l, t) * m).sum() for l, t, m in examples)
        count = sum(m.sum() for _, _, m in examples)
        return total / count
    per_example = [(token_losses(l, t) * m).sum() / m.sum() for l, t, m in examples]
    return float(np.mean(per_example))                    # mean of per-example means

def make(n_prompt, n_answer, answer_loss_scale):
    T = n_prompt + n_answer
    logits = rng.normal(size=(T, V)) * answer_loss_scale
    targets = rng.integers(0, V, T)
    mask = np.r_[np.zeros(n_prompt), np.ones(n_answer)]  # 0 = prompt (no loss), 1 = answer
    return logits, targets, mask

short = make(20, 5, 1.0)
long = make(20, 95, 1.0)
batch = [short, long]
print("token mean  :", round(sft_loss(batch, "token"), 4))
print("example mean:", round(sft_loss(batch, "example"), 4))

print("weight per short-answer token, token mean  :", 1 / 100)
print("weight per short-answer token, example mean:", 1 / (2 * 5))
print("weight per long-answer token,  example mean:", round(1 / (2 * 95), 5))
```

The output is 4.3215 and 4.3994, then 0.01, 0.1 and 0.00526. The gradient of the mean loss with respect to one token's loss is its weight in the average, so these weights are the relative sizes of the gradient contributions. Neither rule is wrong: the token mean favors long replies and the example mean favors short ones. A third choice, a fixed weight per token regardless of batch (divide by a constant), keeps weights stable across batches but wastes the padding.

**The rule has to survive accumulation and many GPUs.** Lecture 2 (section 7) showed that dividing each micro-batch's mean by the number of micro-batches silently turns a token mean into something else, and lecture 3 (section 3) showed the same for data-parallel ranks. The Tulu 3 report describes this exact bug: with two samples, a single forward gives $(\ell_{n_1} + \ell_{n_2})/(n_1 + n_2)$ but gradient accumulation computes $(\ell_{n_1}/n_1 + \ell_{n_2}/n_2)/2$, "in the second case we weight each example equally, while in the first we weight each token equally", and a similar issue occurs across devices. They fixed it by training with a sum loss, with no denominator, and a retuned learning rate, which they found worked best for their mixtures; their tuned value was $5 \times 10^{-6}$ [Tulu3]. Whichever rule you choose, choose it on purpose and check that changing the accumulation steps or the GPU count does not change it.

## 8. Packing

Short examples waste a batch. Krell et al. measured that in common datasets up to 50% of all tokens can be padding, and up to 89% in extreme cases such as GLUE-CoLA at sequence length 128 [Krell]. **Packing** concatenates several examples into one fixed-length row instead of padding each. TRL implements it as best-fit-decreasing bin packing with `packing=True`, with a strategy for overflow (truncate, or split long sequences), and its documentation says the technique is for SFT with FlashAttention or its variants; **padding-free batching** is an alternative that flattens a batch without cutting examples [TRLMem][TRLSFT].

The risk is **cross-contamination**: with an ordinary causal mask, the tokens of the second example in a row can attend to the first, so its loss depends on an unrelated document, and with absolute positions it also sees shifted positions. Krell et al. name this as the cause of accuracy loss in packed training and show how to make a packed model mathematically equivalent to the unpacked one [Krell]. Llama 3 uses an attention mask that prevents self-attention between different documents in the same sequence; it reports limited impact in standard pre-training but importance in continued pre-training on very long sequences [Llama3]. For SFT, where the examples are unrelated conversations, the sensible default is a document mask and restarted positions, or padding-free batching. The code checks it on real GPT-2 weights: two unrelated documents, A and B, the loss on B's tokens alone, packed behind A with a plain causal mask, and packed with a block-diagonal mask and restarted positions.

```python
import torch, torch.nn.functional as F, transformers
from transformers import AutoTokenizer, GPT2LMHeadModel
print("transformers", transformers.__version__, " torch", torch.__version__)
tok = AutoTokenizer.from_pretrained("gpt2"); model = GPT2LMHeadModel.from_pretrained("gpt2").eval()

A = "The committee met on Tuesday to review the budget, and the chairman asked each member to submit a written summary."
B = "To make the sauce, melt the butter over low heat, stir in the flour, and add the milk a little at a time."
a, b = tok(A)["input_ids"], tok(B)["input_ids"]
eos = [tok.eos_token_id]

def loss_on_b(ids, mask=None, positions=None):
    """Mean loss over the tokens of B (the last len(b) - 1 predictions), given a packed sequence ids."""
    x = torch.tensor([ids])
    kw = {}
    if mask is not None: kw["attention_mask"] = mask[None, None]            # 4D boolean mask: True = may attend
    if positions is not None: kw["position_ids"] = torch.tensor([positions])
    with torch.no_grad(): logits = model(input_ids=x, **kw).logits[0]
    n = len(b) - 1
    return F.cross_entropy(logits[-n - 1:-1], x[0, -n:]).item()

alone = loss_on_b(b)
packed = loss_on_b(a + eos + b)                                           # plain causal attention across the whole row
T, split = len(a) + 1 + len(b), len(a) + 1
block = torch.zeros(T, T, dtype=torch.bool)
block[:split, :split] = torch.tril(torch.ones(split, split, dtype=torch.bool))
block[split:, split:] = torch.tril(torch.ones(T - split, T - split, dtype=torch.bool))   # each document sees only itself
masked = loss_on_b(a + eos + b, mask=block, positions=list(range(split)) + list(range(T - split)))
print(f"loss on B alone                              : {alone:.4f}")
print(f"packed, plain causal mask                    : {packed:.4f}   (difference {packed - alone:+.4f})")
print(f"packed, document mask + restarted positions  : {masked:.4f}   (difference {masked - alone:+.1e})")
```

![[diagram: 04-packing-mask | With a plain causal mask the second document reads the first; with a document mask it does not.]]

It prints a loss on B of 2.2770 alone, 2.1795 packed behind A with the plain mask (a change of −0.0975), and 2.2770 with the document mask and restarted positions (a difference of $2 \times 10^{-7}$, rounding). The contamination here happens to lower the loss; it can as easily raise it, and the point is that the number depends on a document it should not see. This is one pair of sentences on one model, an illustration and not a measure of how much it matters in a run. The check to keep: a packed row's loss on a document must equal its loss alone.

## 9. Learning rate, epochs and checkpoint choice

SFT is gentle. Llama 3's largest models were fine-tuned with a learning rate of $10^{-5}$ over 8,500 to 9,000 steps [Llama3], about eight times lower than the peak pre-training rate of $8 \times 10^{-5}$ in lecture 2. InstructGPT trained for 16 epochs with a cosine schedule; LIMA used 15 epochs, starting at $10^{-5}$ and decaying linearly to $10^{-6}$ [InstructGPT, LIMA]. Tulu 3 used 5e-6 for 8B and 2e-6 for 70B models, with a linear schedule, an effective batch of 128, a maximum length of 4,096 tokens, a 3% warmup and 2 epochs; they found training longer did not help [Tulu3]. All of these are 8B to 405B full fine-tunes by large teams. They are not settings to copy onto a 7B LoRA run: for adapters TRL's documentation says to use a higher learning rate, about $10^{-4}$, "since only new parameters are being learned", against its full fine-tuning default of $2 \times 10^{-5}$ [TRLSFT]. A reader who copies $10^{-5}$ to a LoRA run will see almost no movement (lecture 6 gives the adapter rules).

Several epochs over a small set is normal, which surprises people used to pre-training. InstructGPT used 16 epochs on about 13,000 prompts; with batch size 32 for the 1.3B and 6B models that is about $13{,}000/32 \times 16 = 6{,}500$ steps, and with batch size 8 for the 175B model, 26,000 steps. LIMA's 15 epochs of 1,000 examples at batch size 32 is about 470 steps [InstructGPT, LIMA]. InstructGPT notes that its SFT models overfit on validation loss after one epoch, yet more epochs improved the reward-model score and human ratings [InstructGPT]. LIMA found that perplexity "does not correlate with generation quality", so it chose checkpoints between the 5th and 10th epochs by hand, using a 50-example development set [LIMA]. Both used residual dropout (0.2 for InstructGPT; LIMA ramped from 0 at the bottom layer to 0.3 at the top for 65B). T5 saved a checkpoint every 5,000 steps and reported the best on validation [T5]. Validation loss is a poor guide to when to stop, and there is no accepted automatic rule in the papers I opened; the practice ends in inspecting samples and an evaluation set of your own.

## 10. What SFT teaches, and what it breaks

**Style, and some skill.** LIMA proposes that "alignment can be a simple process where the model learns the style or format for interacting with users, to expose the knowledge and capabilities that were already acquired during pretraining" [LIMA]. Its 1,000-example model was rated equivalent to or better than GPT-4 in 43% of pairwise comparisons, 58% against Bard and 65% against DaVinci003; on an absolute scale 88% of replies met the prompt requirements and 50% were rated excellent. That is a human judgment by comparison on 300 test prompts against products as of early 2023, and the authors list two limits: building such examples takes significant mental effort that is hard to scale, and LIMA is "not as robust as product-grade models" [LIMA]. The finding is that 1,000 good examples go a long way in format and style on a strong 65B base, not that large SFT sets are unnecessary. "The examples teach manner, not facts" is LIMA's hypothesis for chat style. It does not describe all SFT: code, math, tool schemas and distilled reasoning are skills that large, targeted SFT sets teach, as Tulu 3's math gains and Llama 3's code and tool data show [Tulu3, Llama3].

**New facts.** Gekhman et al. controlled the share of "Unknown" examples (facts the model does not know) in a closed-book question-answering setup, on one model family (PaLM 2-S). They find three things: unknown examples are fit much more slowly than known ones; once they are fit, hallucination on the model's existing knowledge rises linearly with their share; and early stopping, or filtering the unknown examples out, reduces the harm [NewKnowledge]. The practical rule is to check that your examples contain only facts the model already has. Whether this holds for long-form generation or other model families is not shown. T5 shows how much pre-training contributes in general: its baseline GLUE score is 83.28 with pre-training and 66.22 without it, for the same fine-tuning steps [T5].

**Forgetting.** Fine-tuning moves every weight (with full fine-tuning) toward the new data, and what the old data needed can erode. Luo et al. studied continual instruction tuning of models from 1B to 7B parameters and report that catastrophic forgetting is generally observed, and that within that range it grew more severe as model size increased [Luo]. The standard remedy is **replay**: mix a share of general data into the fine-tuning batches. I ran a small experiment of my own: full fine-tuning of GPT-2 small (124M parameters) on 300 generated support-ticket examples with one rigid answer format, for 60 steps at a learning rate of $5 \times 10^{-5}$, measuring the loss on held-out general prose (text from the Python language reference, which has nothing in common with the tickets) before and after, with no replay and with 25% of each batch being general text. The task is deliberately narrow and the learning rate high for a model this size, so the effect is exaggerated, and it is two seeds, not a measurement of how large the effect is in your run.

```python
import random, re, torch, torch.nn.functional as F, transformers
from pydoc_data.topics import topics                          # standard-library prose: stands in for "general text"
from transformers import AutoTokenizer, GPT2LMHeadModel
torch.manual_seed(0); random.seed(0)
tok = AutoTokenizer.from_pretrained("gpt2")

def chunks(keys, n, width=96):                                # n token windows of plain prose
    text = " ".join(re.sub(r"\s+", " ", topics[k]) for k in keys)
    ids = tok(text)["input_ids"]; out = [ids[i:i + width] for i in range(0, len(ids) - width, width)]
    random.Random(1).shuffle(out); return out[:n]
keys = sorted(topics); replay_pool, heldout = chunks(keys[::2], 400), chunks(keys[1::2], 40)

# A narrow, distinctive task (my toy): always answer in one rigid format.
issues = ["printer offline", "password expired", "disk full", "vpn drops", "screen flickers", "mouse not detected"]
fixes = ["restart the device", "reset the credentials", "free some space", "reconnect the tunnel", "reseat the cable", "update the driver"]
def example(i):
    p = tok(f"Ticket: {issues[i]}\nAnswer:")["input_ids"]
    a = tok(f" ACTION: {fixes[i]}. CODE 7.")["input_ids"] + [tok.eos_token_id]
    return p + a, [-100] * len(p) + a                          # loss on the answer only

def lm_loss(model, seqs):                                      # seqs: list of (ids, labels)
    n = max(len(s[0]) for s in seqs)
    x = torch.tensor([s[0] + [0] * (n - len(s[0])) for s in seqs]); y = torch.tensor([s[1] + [-100] * (n - len(s[1])) for s in seqs])
    return F.cross_entropy(model(x).logits[:, :-1].reshape(-1, 50257), y[:, 1:].reshape(-1), ignore_index=-100)

def evaluate(model):
    model.eval()
    with torch.no_grad():
        gen = sum(lm_loss(model, [(c, c) for c in heldout[i:i + 10]]).item() for i in range(0, 40, 10)) / 4
        task = lm_loss(model, [example(i) for i in range(6)]).item()
    model.train(); return gen, task

def finetune(replay_share, steps=60, bs=8, lr=5e-5):
    model = GPT2LMHeadModel.from_pretrained("gpt2"); opt = torch.optim.AdamW(model.parameters(), lr=lr, weight_decay=0.0)
    for _ in range(steps):
        k = round(bs * replay_share)                           # replay: general text mixed into every batch
        batch = random.sample(narrow, bs - k) + [(c, c) for c in random.sample(replay_pool, k)]
        opt.zero_grad(); lm_loss(model, batch).backward(); opt.step()
    return evaluate(model)

base = evaluate(GPT2LMHeadModel.from_pretrained("gpt2"))
print(f"before fine-tuning        : general loss {base[0]:.3f}   task loss {base[1]:.3f}")
for seed in (0, 1):                                            # the whole experiment twice, with different random draws
    torch.manual_seed(seed); random.seed(seed)
    narrow = [example(random.randrange(6)) for _ in range(300)]
    for share in (0.0, 0.25):
        g, t = finetune(share)
        print(f"seed {seed}, 60 steps, {share:.0%} general replay : general loss {g:.3f}   task loss {t:.3f}   (general loss change {g - base[0]:+.3f})")
```

It prints a general loss of 3.373 and a task loss of 6.548 before fine-tuning. With seed 0, after 60 steps with no replay the general loss is 6.131 (a rise of 2.758) and the task loss 0.000: the model has learned the rigid format perfectly and lost most of its footing on ordinary prose. With 25% of each batch general text, the task loss is also 0.000 and the general loss is 3.073 (a change of −0.300). With seed 1 the no-replay rise is 2.345 (to 5.718) and the replay run ends at 3.057 (−0.316, task loss 0.001), so the direction holds over the two seeds and the size of the rise varies by about 15%. Read the replay numbers with care: the replay text and the held-out text come from the same source (the Python language reference), so replay also teaches the model that source. The no-replay rise is the forgetting; the replay run shows the forgetting prevented here, not a general improvement. A fair test of your own run uses held-out text that is not in the replay pool's genre, and each seed takes about four to eight minutes on a CPU. The loss is a measure of next-token surprise on that text, a proxy for general capability.

The point is how to measure it and how to reduce it, not the size. Keep a general-capability evaluation (a few benchmarks or a held-out set of general prompts) next to the task evaluation, compare before and after, and when it falls use replay, a lower learning rate, fewer steps, or adapters (lecture 6 reports that LoRA learns less and forgets less).

## Worked example

**Loss on a prompt and an answer.** Take the toy character model above. It is a bigram model: the next-character probabilities are counts from this training text, with add-one smoothing so no probability is zero. The text is the five sentences "the cat sat on the mat. the dog sat on the log. the cat saw the dog and the dog saw the cat. the sun was warm and the mat was soft. the cat and the dog slept on the warm mat. ", repeated three times; the alphabet is that text's characters plus those of the example below, 23 in all. The example is `q: where did the cat sit? a: on the mat.` which has 40 characters. That gives 39 predictions, one per character after the first. These numbers come from one fixed corpus and are exact for it.

- The first 27 predictions have targets inside the prompt. The last 12 have targets inside the answer ` on the mat.`.
- Mean loss over all 39 predictions: 2.134 nats.
- Mean loss over the 12 answer predictions: 1.568 nats.
- A uniform guess over the model's 23 characters would give $\ln 23 = 3.135$.

So masking removes a large block of high-loss positions that belong to the prompt. Fine-tuning on the unmasked mean would spend gradient on learning to predict question text.

```python
import numpy as np
train = ("the cat sat on the mat. the dog sat on the log. the cat saw the dog and the dog saw the cat. "
         "the sun was warm and the mat was soft. the cat and the dog slept on the warm mat. ") * 3
ex = "q: where did the cat sit? a: on the mat."
chars = sorted(set(train) | set(ex)); idx = {c: i for i, c in enumerate(chars)}; V = len(chars)
counts = np.ones((V, V))                                  # add-one smoothing
for a, b in zip(train, train[1:]): counts[idx[a], idx[b]] += 1
p = counts / counts.sum(1, keepdims=True)
loss = np.array([-np.log(p[idx[a], idx[b]]) for a, b in zip(ex, ex[1:])])
print("alphabet", V, " characters", len(ex), " predictions", len(loss))
print("all positions :", round(loss.mean(), 3))
print("answer only   :", round(loss[-12:].mean(), 3), " (prompt predictions:", len(loss) - 12, ")")
print("uniform guess :", round(np.log(V), 3))
```

It prints 23 characters in the alphabet, 39 predictions, 2.134, 1.568 and 3.135.

**Two averages on one batch.** Use the 5-token and 95-token answers from section 7. The weights per token are $0.01$ and $0.01$ under the token mean, and $0.1$ and $0.0053$ under the example mean. The ratio is $0.1/0.00526 = 19$, exactly the ratio of the answer lengths $95/5$. In a program with random model outputs (NumPy `default_rng(0)`), the two averages came out at 4.3215 and 4.3994. They differ because the two rules weight the same tokens differently.

**LIMA's own data under a token mean.** LIMA's Table 1 gives the source and average output length of each part of its training set [LIMA]. Multiply count by length:

| Source | Examples | Avg. output tokens | Share of examples | Share of output tokens |
|---|---|---|---|---|
| Stack Exchange (STEM) | 200 | 523 | 20% | 15.3% |
| Stack Exchange (other) | 200 | 530 | 20% | 15.5% |
| wikiHow | 200 | 1,811 | 20% | 52.9% |
| r/WritingPrompts | 150 | 274 | 15% | 6.0% |
| Natural Instructions | 50 | 92 | 5% | 0.7% |
| Authors' own examples | 200 | 334 | 20% | 9.7% |

The average output is 685 tokens. Under a token mean, wikiHow supplies 53% of the loss weight from 20% of the examples, while Natural Instructions supplies 0.7% from 5%. Under an example mean, each example would count equally. I computed this from the table; the paper does not say which average it used, so this shows what the choice could do, not what happened.

**Cost.** InstructGPT's 175B SFT model took 4.9 petaflop/s-days. GPT-3's pre-training took 3,640 [InstructGPT]. $4.9/3640 = 0.13\%$. LIMA is $6 \times 65 \times 10^9$ parameters times about $750{,}000 \times 15 = 11.25$ million tokens, or $4.4 \times 10^{18}$ FLOPs: 0.05 petaflop/s-days, about 0.0014% of GPT-3's pre-training. Fine-tuning is cheap next to pre-training, which is why teams run many SFT experiments.

**A template, token by token.** The code in section 5 renders `<|user|>\nWhere did the cat sit?\n<|assistant|>\nOn the mat.<|endoftext|>\n` into 26 tokens, of which 5 (the answer and the end-of-turn token) carry loss, and prints them with their labels; a masked end-of-turn token makes the check fail.

## Limits and open questions

**What is established by direct measurement.** SFT is a small fraction of pre-training compute (0.13% for InstructGPT's 175B SFT model); more epochs can help even as validation loss worsens (InstructGPT, LIMA); 1,000 curated examples can produce a competitive assistant on a strong base in LIMA's human evaluation; accumulation and packing change what the loss computes unless handled (my code, Tulu 3 and Krell et al.).

**Claimed, with partial evidence.** That SFT only exposes existing knowledge: the LIMA hypothesis and the new-knowledge study point the same way for chat style and closed-book facts, but each tests one setup (a 65B model with human grading; PaLM 2-S on question answering), and domain skills are taught by SFT. That quality beats quantity: LIMA's ablation is a 7B model graded by ChatGPT, and Tulu 3's subsample curves rise with more data. The retrieval-versus-fine-tuning comparison is one study on specific tasks. That loss on instructions can help (Shi et al.) is one team's result across benchmarks, with a stated dependence on instruction and output lengths.

**What I measured myself.** The template check, the pad-equals-EOS demonstration, the packing leak and the forgetting experiment are small runs on GPT-2 (the forgetting experiment with two seeds, the others with one). They show mechanisms and how to detect them, not how big the effect is in your run. Padding masked by token id is a real path, not only a hypothetical one: Transformers' `DataCollatorForLanguageModeling` (version 5.24, with `mlm=False`) sets every label equal to the pad id to −100, so with the pad token set to end-of-sequence it removes every end-of-sequence label, while TRL's own SFT collator (trl 1.19.0) pads labels with −100 by position and does not [HFCollator]. How common the bug is in practice, the documentation I opened does not say.

**What is not known.** There is no accepted automatic stopping rule for SFT; how rejection sampling narrows style (the SFT set records the reward model's taste) is unmeasured in the papers I read; whether earlier assistant turns in the context are trained on in Llama 3's data is not stated; how much diversity matters against volume at larger scale is open; and how SFT interacts with preference tuning (Llama 3 alternates the two for six rounds) is taken up in the next lecture.

**Whose demonstrations.** A small group of labelers or a single reward model defines the target. InstructGPT's labelers agreed on 72.6% of comparisons, so a share of the target is taste [InstructGPT].

## In practice

**Before training, render and read.** Run the template check of section 5 on a sample of every dataset in CI: print each token with its label for the first and last examples, assert that the end-of-turn token is a trained label, that no prompt token is, and that the server's prompt is a prefix of the training text. This single check catches the pad-as-EOS bug, a missing generation marker, a dropped reasoning block and template drift.

**Choose the mask on purpose.** Completion-only or assistant-only loss, set explicitly in the trainer configuration; know whether every assistant turn or only the last is trained; treat instruction-loss as an experiment.

**Choose the average on purpose.** Token mean by total target tokens (sum loss divided once by the global count, or Tulu 3's sum loss with a retuned rate); check that changing accumulation steps or GPUs does not change the loss value or the gradient. Report per-source token shares before training (the LIMA table is the model).

**Settings to start from, at the scale you will run:** a full fine-tune of a 7B model around $10^{-5}$ to $2 \times 10^{-5}$ (TRL's default is $2 \times 10^{-5}$); LoRA around $10^{-4}$; 2 to 3 epochs for thousands of examples, more for hundreds; a warmup of a few percent; validation by an evaluation set of your own, not validation loss. A configuration that shows the choices explicitly (TRL names; the loss and packing settings are the ones to review):

```text
SFTConfig(learning_rate=2e-5, num_train_epochs=2, assistant_only_loss=True,
          packing=True, packing_strategy="bfd", max_length=4096, eos_token=<the template's end-of-turn token>)
```

**Keep two evaluations.** The task evaluation (accuracy and parse-failure rate separately) and a general-capability floor, both built before training and compared with the prompt-only baseline; lecture 8 covers how. If the task gains 8 points and the floor loses 6, use replay or a lower learning rate before shipping.

**What to look for in a review.** A trainer that sets `pad_token = eos_token` and masks by id. A template with no generation markers and `assistant_only_loss=True`. Packing without a document mask or padding-free batching. A loss divided by the number of micro-batches. A learning rate copied from a 70B recipe. A checkpoint chosen by validation loss alone. Training data with facts the base model lacks.

> **Common mistake.** Treating "the model already has the knowledge, the examples teach the format" as a law. It is LIMA's hypothesis for chat style. If the task needs a skill the base model lacks, SFT can teach it; if it needs facts that change, SFT is the wrong tool.

## Explain it back

<details><summary>Prompt: Explain to a colleague why you mask the prompt in SFT, how it is done in code, and when you would not.</summary>

A good explanation covers:
- The prompt is input, not target: scoring it would spend gradient on predicting user text.
- Labels set to `-100` are ignored by `cross_entropy`; completion-only versus assistant-only loss in TRL, and whether every assistant turn is trained.
- The mean over unmasked tokens equals the token mean; the example mean differs (4.88 against 4.95 in the lecture's toy).
- Shi et al.'s loss over instructions: better in many settings, especially long instructions with short outputs or few examples; so it is a default to test, not a law.
</details>

<details><summary>Prompt: A fine-tuned model never stops, or echoes the prompt. Walk through how you would debug it.</summary>

A good explanation covers:
- Render one training example through the exact template and print each token with its label.
- Check that the end-of-turn token is a trained label; the pad-equals-EOS collator that masks by id removes it.
- Check that the serving prompt is a prefix of the training text; duplicated special tokens; `add_generation_prompt` False in training.
- Check the generation markers in the template if using assistant-only loss, and that the end-of-turn token is inside them.
- Put the check in CI.
</details>

<details><summary>Prompt: Your team debates fine-tuning against prompting or retrieval for three problems. Give your rule and apply it.</summary>

A good explanation covers:
- Context problems (missing, stale, proprietary knowledge) go to retrieval; behavior problems (format, style, consistency) are candidates for fine-tuning after a prompt baseline fails.
- The evidence: retrieval beat fine-tuning for existing and new knowledge in Ovadia et al.; new facts are learned slowly and raise hallucination in Gekhman et al.
- Applying it: the changing, citable knowledge base to retrieval; the ignored schema to a measured parse-failure rate, then structured output, then SFT; the long few-shot classifier to fine-tuning with the prompt as the baseline.
- That distillation is SFT on a stronger model's outputs, for cost.
- That the evaluation is built first.
</details>

<details><summary>Prompt: Explain what packing is, how it leaks, and how to prevent it.</summary>

A good explanation covers:
- Packing fills rows with several examples to avoid padding (up to 50% of tokens can be padding).
- With a plain causal mask, the later example attends to the earlier one, and positions are shifted, so its loss depends on an unrelated document; the GPT-2 check (−0.0975).
- Prevention: a document (block-diagonal) mask with restarted positions, or padding-free batching; TRL's packing needs FlashAttention variants.
- The test: a document's loss packed must equal its loss alone.
- Llama 3's document mask and when it mattered.
</details>

## Interview questions

<details><summary>Question: Fine-tune, prompt, or retrieve? A weekly-changing knowledge base that must be cited; a strict JSON schema the model ignores; a 2,000-token few-shot classifier at high volume.</summary>

Model answer. Separate context problems from behavior problems. The knowledge base is a context problem and changes weekly: retrieve and cite; fine-tuning is slow to update, cannot cite, and Ovadia et al. found retrieval beat fine-tuning even for new knowledge. The ignored schema is a behavior problem, but measure first (parse-failure rate against the prompt baseline), try a clearer prompt and the API's structured-output mode, and fine-tune on schema-conforming examples if the failures remain. The few-shot classifier is a behavior problem with a cost angle: fine-tune on labeled examples to drop the long prompt, with the long prompt as the baseline on a held-out set. In all three the evaluation is built before anything is trained.

Weak answer: "Fine-tune, so the model knows our data." It treats SFT as a way to add facts; Gekhman et al. show new facts are learned slowly and raise hallucination.

Follow-up: When is distillation the answer? When you have a strong model's outputs and need a smaller, cheaper model with that behavior: SFT on the teacher's generations, filtered.
</details>

<details><summary>Question: Why mask the prompt, and what happens if you do not?</summary>

Model answer. The loss should reward producing replies given prompts. Scoring prompt tokens spends gradient on predicting user text (in the lecture's toy the prompt positions had the highest losses and made the mean 2.13 instead of 1.57). In code the prompt labels are `-100`, which `cross_entropy` ignores. It is a default: loss over instructions helps in some settings, especially long instructions with short outputs or very few examples (Shi et al.), so test it against your evaluation.

Weak answer: "Because the prompt is not part of the answer." True but incomplete: it does not say the prompt is still an input, how it is implemented, or that the choice is testable.

Follow-up: In multi-turn data, do you train on every assistant turn? TRL's assistant-only loss does; the Llama 3 paper only says prompt tokens are masked. It is a choice to test.
</details>

<details><summary>Question: Token mean versus example mean: what changes, and what happens with gradient accumulation and several GPUs?</summary>

Model answer. The token mean weights every reply token equally, so long answers dominate (95% of the weight for a 95-token answer next to a 5-token one); the example mean weights each example equally, so a short answer's tokens count 19 times more. With accumulation or data parallelism, dividing each micro-batch's or rank's mean by the count turns a token mean into an example-weighted mean when token counts differ: in the lecture's toy the gradient was off by 0.62 relative. The fix is to divide the summed loss once by the global token count, or to use a sum loss as Tulu 3 does with a retuned learning rate.

Weak answer: "They are the same up to a constant." Only when every example has the same number of tokens.

Follow-up: How would you test your trainer? Run the same batch with different accumulation steps and compare the loss and gradient.
</details>

<details><summary>Question: After fine-tuning, the model never stops, or echoes the prompt. Debug it.</summary>

Model answer. Print one training example through the exact template with each token's label. The common findings: the end-of-turn token is not a trained label (a collator that masks by pad id with pad set to EOS removes it); the template differs between training and serving, so the server's prompt is not a prefix of the training text; special tokens are duplicated; with assistant-only loss the generation markers are missing or exclude the end-of-turn token. Fix, then add the check to CI: end-of-turn trained, no prompt token trained, serving prompt a prefix of training text.

Weak answer: "Train for more epochs" or "lower the temperature." They treat the symptom; the model has not been trained on stopping at all.

Follow-up: Why not reuse the pre-trained EOS token for turn ends? LIMA used a new end-of-turn token to avoid mixing the new meaning with the old; either way, the token must be in the loss.
</details>

<details><summary>Question: What is packing? Why can it leak attention across examples, and how do you prevent it?</summary>

Model answer. Packing concatenates several short examples into one fixed-length row so little compute is spent on padding (up to 50% of tokens can be padding in common datasets). With a plain causal mask a token in the second example can attend to the first and its positions are offset, so its loss depends on an unrelated document: in the lecture's GPT-2 check the loss on a document changed by −0.0975 when packed. Prevent it with a block-diagonal document mask and restarted positions (the packed loss then equals the unpacked loss), or with padding-free batching. TRL's packing needs FlashAttention variants.

Weak answer: "Packing is just concatenation, so it is free." It changes what each token sees unless the mask is right.

Follow-up: How would you test your packing code? Compare a document's loss packed and alone; they should match.
</details>

<details><summary>Question: Your fine-tune gained 8 points on the task and lost 6 on a general benchmark. What now?</summary>

Model answer. That is forgetting: the narrow data pulled the weights away from what the general benchmark needs (Luo et al. report forgetting in 1B to 7B models during instruction tuning). Confirm it is real against the noise of the benchmark, then reduce it: mix general data into the batches (replay), lower the learning rate or the number of steps, or train adapters, which change fewer weights. Keep the general-capability evaluation as a floor in the decision to ship, next to the task evaluation, and compare with the prompt-only baseline, which loses nothing.

Weak answer: "Accept it; the task matters most." Maybe, but only after measuring what is lost and whether replay recovers it.

Follow-up: What did the lecture's GPT-2 experiment show? An exaggerated case with two seeds: after 60 steps of narrow fine-tuning with no replay the loss on general prose rose from 3.37 to 6.13 (seed 0) and 5.72 (seed 1), and with 25% general text in each batch it did not rise (3.07 and 3.06), with the caveat that the replay text and the held-out text share a source.
</details>

<details><summary>Question: Typical hyperparameters for a 7B full fine-tune and for LoRA?</summary>

Model answer. Published SFT recipes are gentle: Llama 3 405B used $10^{-5}$ for 8.5K to 9K steps, Tulu 3 used 5e-6 (8B) and 2e-6 (70B) with batch 128, 2 epochs, 3% warmup and a sum loss, LIMA $10^{-5}$ decaying to $10^{-6}$ for 15 epochs. TRL's full fine-tuning default is $2 \times 10^{-5}$ and its documentation suggests about $10^{-4}$ for adapters because only new parameters learn. So a 7B full fine-tune sits near $10^{-5}$ to $2 \times 10^{-5}$ and LoRA near $10^{-4}$, for 2 to 3 epochs, with the checkpoint chosen on an evaluation set, not validation loss.

Weak answer: "Use 1e-5 for everything." It would barely move a LoRA run.

Follow-up: Why is validation loss a poor stopping signal? Both InstructGPT and LIMA saw it worsen after one epoch while human ratings kept improving.
</details>

## Check yourself

<details><summary>Why is the prompt masked out of the loss but still fed to the model?</summary>The model needs the prompt as context to predict the reply, so it must be an input. But the goal is to learn replies given prompts, not to predict prompts. Scoring prompt tokens would spend gradient on learning to write user questions. In code the prompt labels are `-100`.</details>

<details><summary>A batch has answers of 10, 10 and 80 tokens. Under the token mean, what share of the total weight does the 80-token answer get? Under the example mean?</summary>Token mean: 80 of 100 tokens, so 80%. Example mean: each of the three examples gets 1/3, so 33.3%.</details>

<details><summary>Your trainer sets the pad token to the end-of-sequence token and masks labels wherever the id equals the pad id. What goes wrong, and what check catches it?</summary>The real end-of-turn token has the same id, so it is masked too and the model gets no loss on stopping. Print each token of a rendered example with its label and assert that the end-of-turn token is a trained label.</details>

<details><summary>Validation loss gets worse after the first epoch of SFT, but human ratings keep improving. What does that tell you?</summary>That validation loss is a poor stopping signal for SFT. InstructGPT and LIMA both report this and chose checkpoints using other measures: reward-model score and a small development set rated by hand.</details>

<details><summary>Your fine-tuning set includes confident answers about products the base model has never seen. What does the evidence predict, and what is the better tool for product facts that change?</summary>The model learns those examples slowly, and once it does, it becomes more likely to produce confident but wrong answers about things it does not know; removing such examples or stopping early reduces the effect. For facts that change or must be cited, retrieval is the better tool.</details>

## References
