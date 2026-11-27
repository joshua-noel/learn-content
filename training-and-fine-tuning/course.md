---
slug: training-and-fine-tuning
title: Training and Fine-Tuning Models
shelf: language-models
promise: Explain how general-purpose models are trained, adapted and rewarded, and compute the memory, compute and signal behind each stage.
visibility: public
order: 2
cover: { color: "#b3202a", accent: "#f6b8c6", motif: "gradient-steps" }
---
This course follows a language model from raw text to a tuned assistant. It starts with the data and the training loop, then shows how the work is spread over thousands of GPUs. The second half covers what happens after pre-training: supervised fine-tuning, preference tuning, low-rank adapters and reward-driven reasoning training. The last lecture is about deciding whether a fine-tune is good enough to ship. Each lecture uses numbers you can recompute, mostly from published papers and small programs you can run.

Diagram colors keep one meaning across all eight lectures. Data (text, examples, batches, signatures) is `--c1`. Model weights, frozen or not, are `--c2`. The learning signal (loss, gradients, updates and adapters) is `--c3`. Optimizer state and other stored statistics, such as quantization constants, are `--c4`. Rewards, preferences and judgments are `--c5`. Devices and the links between them are `--c6`. `--accent` marks the single thing to look at, such as a threshold or a chosen policy. Neutral structure uses `--border`, `--surface` and `--muted`. In the video scripts the same meanings are called data, weights, signal, optimizer state, reward and devices.
