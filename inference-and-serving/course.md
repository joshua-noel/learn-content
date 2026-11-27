---
slug: inference-and-serving
title: Inference and Model Serving
shelf: language-models
promise: Explain and estimate the cost and latency of generating tokens and of serving many users, on one GPU and across many, and choose the settings that meet a latency target.
visibility: public
order: 3
cover: { color: "#8a9a2b", accent: "#2b1b5a", motif: "cache" }
alert: c6
---
A trained model is only useful if it can answer quickly and cheaply for many people at once. This course follows one request through a serving engine: the prompt pass and the token-by-token loop, the memory that grows with every conversation, the scheduler that shares the GPU, the kernels and low-precision weights that cut memory traffic, speculation that guesses ahead, the metrics that tell you whether the service meets its objectives, and the replicas, routers and spares that serve a model too large for one GPU. Every lecture works its numbers on one small, fully stated model so you can redo the arithmetic yourself.

Diagram colors keep one meaning in every lecture. Color 1 is prompt tokens and prefill work. Color 2 is generated tokens and decode steps. Color 3 is the KV cache, the stored keys and values. Color 4 is model weights and the main GPU memory. Color 5 is an approximation: a draft model's guesses or low-precision numbers. Color 6 is waste, rejection, or error. The accent color marks the bottleneck or the item to notice.
