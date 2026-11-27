---
slug: how-language-models-work
title: How Language Models Work
shelf: language-models
promise: Explain how text becomes model computation, why next-token training produces useful but imperfect behavior, and what a benchmark score does and does not show.
visibility: public
order: 1
cover: { color: "#18191d", accent: "#f4f2ed", motif: "tokens" }
---
**Diagram colors keep one meaning across all eight lectures.** Content that is carried or copied (tokens, vectors, the residual stream, training text) is `--c3`. The token being processed, and a query, is `--c1`. The tokens being looked at, and keys, are `--c2`. Learned weights and the model itself are `--c4`. Predictions, probabilities, attention weights and loss are `--c5`. Position information is `--c6`. `--accent` marks the single thing to look at, such as a chosen token, a threshold or a baseline. Neutral structure uses `--border`, `--surface` and `--muted`.

This course follows one piece of text through a language model, from tokens to a probability table to a trained, scaled and scored system. Each lecture uses real numbers: a tokenizer you can run, GPT-2 small for the probabilities and the block, and the published tables of larger models for size and scale. It is built for engineers who use these tools and want to explain how they work.

The eight lectures, in order:

1. Text becomes tokens
2. Next-token prediction
3. One Transformer block
4. Attention, position, and context limits
5. Decoder-only models
6. Pretraining objectives and data
7. Scaling laws
8. What model scores establish
