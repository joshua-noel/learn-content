---
slug: agent-systems
title: "Agent Systems: Tools, Context, Evaluation, and Harnesses"
shelf: agents
promise: Build a bounded agent loop whose tools, state, evaluation, and permissions are explicit.
visibility: public
order: 1
cover: { color: "#d9a42b", accent: "#1b1b1f", motif: "loop" }
alert: c6
---
**Diagram colors in this course.** One meaning per color, in every lecture and every video script. Authors of lectures 06 to 10 must follow this table. In diagrams use the variable. In video scripts use the name in the last column (never a hue such as "blue").

| Variable | Meaning | Examples | Name in video scripts |
|---|---|---|---|
| `var(--c1)` | The model: its calls, its output, its decisions | "model call" box, assistant message, a proposed tool call | model color |
| `var(--c2)` | A tool or an action in the world | tool box, executor, a side effect, a server | tool color |
| `var(--c3)` | Data coming back: a result or an observation | tool result, retrieved passage, a score | data color |
| `var(--c4)` | Context: what is inside the model's window right now | the window, the prompt, a message list | context color |
| `var(--c5)` | Durable state outside the window | database, file, memory store, checkpoint, log | durable-state color |
| `var(--c6)` | Untrusted, failing, or rejected | hostile text, an error, a blocked call, a failed check | alert color |
| `var(--accent)` | The harness: your deterministic code, its rules, checks and approvals | the loop, validator, policy, permission gate, the stop condition | harness color |
| `var(--muted)` / `var(--border)` | Neutral structure | arrows, outlines, labels, boundaries, lanes | neutral color |
| `currentColor` / `var(--fg)` | Text | all labels | text color |

Arrows are `var(--muted)` unless they carry one thing (model output, data, untrusted text, a harness decision), then they take that thing's color. A dashed outline means a boundary (trust, process, or window). A box with `var(--surface)` fill and a colored outline is the default node. Bars that stand for amounts of a thing are filled with that thing's color.

This course teaches one idea ten ways: a language model is a function from text to text, and an agent is the ordinary program you write around that function. The program decides what the model sees, which of its requests are run, what is remembered, how it is judged, what it is allowed to touch, and when it stops. Each lecture takes one of those decisions and makes it explicit, so you can explain it, test it and build a bounded version.

Lectures 01 to 05 cover the loop, tool contracts, MCP, context assembly and memory. Lectures 06 to 10 cover evaluation, prompt injection, sandboxing, authorization and harness design. Lecture 11 chooses the shape of a system (single call, workflow, agent or several agents) and prices each in dollars and seconds.
