---
format: 2
course: agent-systems
order: 1
slug: agent-loop-state-machine
title: The agent loop as a state machine
promise: Write an agent loop as named states and exits, price and time a run, and decide whether the task needs a loop at all.
visibility: public
video: false
minutes: 42
objectives:
  - Draw the agent loop as states and transitions, and name every exit and what it returns.
  - Explain why a model never runs a tool, and say which code does.
  - Compute the total input tokens of a loop with the closed form, and price and time a run from input, cache-write, cache-read and output tokens.
  - Choose a step cap, a token or dollar budget and a stuck signal, and say what each one protects against.
  - Decide whether a task needs an agent, a fixed workflow or a single call, and defend the choice with cost and reliability arithmetic.
prerequisites: []
sources:
  - { id: ReAct, title: "ReAct: Synergizing Reasoning and Acting in Language Models", url: "https://arxiv.org/abs/2210.03629", used_for: "abstract; method; HotpotQA and FEVER results; step limits; failure analysis (Table 2)" }
  - { id: Toolformer, title: "Toolformer: Language Models Can Teach Themselves to Use Tools", url: "https://arxiv.org/abs/2302.04761", used_for: "abstract; Section 2 approach and Figure 2; search-tool limitation" }
  - { id: Reflexion, title: "Reflexion: Language Agents with Verbal Reinforcement Learning (arXiv 2303.11366, 20 March 2023)", url: "https://arxiv.org/abs/2303.11366", used_for: "abstract: verbal reflection kept in an episodic memory; the HumanEval figure as the authors report it" }
  - { id: OpenAITools, title: "OpenAI API: Function calling", url: "https://developers.openai.com/api/docs/guides/function-calling", used_for: "the five-step tool-calling flow; call IDs; multiple calls per turn" }
  - { id: AnthropicTools, title: "Anthropic: Tool use overview, and its child page How tool use works", url: "https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview.md", used_for: "the agentic loop keyed on stop_reason, client versus server tools, trained-in schemas (child page https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works.md); SDK tool runner (overview)" }
  - { id: AnthropicPricing, title: "Anthropic: Pricing (opened 25 November 2026)", url: "https://platform.claude.com/docs/en/about-claude/pricing.md", used_for: "price per million tokens for input, 5-minute cache write, cache read and output; the cache multipliers and their per-model exceptions; tool-use system prompt tokens" }
  - { id: PromptCaching, title: "Anthropic: Prompt caching (opened 25 November 2026)", url: "https://platform.claude.com/docs/en/build-with-claude/prompt-caching.md", used_for: "prefix order tools, system, messages; cumulative hash; what invalidates the cache; 5-minute lifetime measured from the start of the request; minimum cacheable length; usage fields; what the provider holds in memory" }
  - { id: AnthropicStopReasons, title: "Anthropic: Stop reasons and fallback", url: "https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons.md", used_for: "the list of stop_reason values; empty end_turn; truncated tool_use; the default server-loop limit" }
  - { id: AnthropicHandleCalls, title: "Anthropic: Handle tool calls", url: "https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls.md", used_for: "one tool_result per tool_use; ordering rules; is_error" }
  - { id: AnthropicParallel, title: "Anthropic: Parallel tool use (opened 25 November 2026)", url: "https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use.md", used_for: "execution semantics of several calls in one turn; skipped calls get an error result" }
  - { id: ReduceLatency, title: "Anthropic: Reducing latency (opened 25 November 2026)", url: "https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-latency.md", used_for: "definitions of baseline latency and time to first token; no published per-model speed in these pages" }
  - { id: OpenAIAgentsRunning, title: "OpenAI Agents SDK: Running agents", url: "https://openai.github.io/openai-agents-python/running_agents/", used_for: "the runner loop; final-output rule; max_turns; tool_not_found_behavior" }
  - { id: BuildingAgents, title: "Anthropic: Building effective agents (published 19 December 2024, page last modified 9 October 2026)", url: "https://www.anthropic.com/research/building-effective-agents", used_for: "workflows versus agents; the five workflow patterns; when to use agents; cost and compounding-error warning" }
  - { id: MultiAgent, title: "Anthropic: How we built our multi-agent research system (13 June 2025)", url: "https://www.anthropic.com/research/multi-agent-research-system", used_for: "Anthropic's own token multipliers (about 4 times a chat for an agent, about 15 times for several agents); early failure modes; effort-scaling rules; parallel tool calls and research time" }
  - { id: OpenAIGuide, title: "OpenAI: A practical guide to building agents (PDF, opened 25 November 2026)", url: "https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf", used_for: "when to build an agent; exit conditions of a run; maximize a single agent first" }
  - { id: Huyen, title: "Chip Huyen: Agents (7 January 2025, adapted from AI Engineering, 2025)", url: "https://huyenchip.com/2025/01/07/agents.html", used_for: "compound mistakes; decoupling planning from execution; validating a plan before running it" }
checked: 2026-11-25
---
## In brief

Picture a busy kitchen. The chef stands at one station and cannot leave it. The chef can only read order tickets and write new ones.

A customer orders soup. The chef writes a ticket: "Need two onions from the pantry." A runner takes the ticket, walks to the pantry, and comes back with two onions. The runner clips a note to the pile: "Two onions, delivered." The chef rereads the whole pile and writes the next ticket. After a few rounds the chef writes: "Soup is ready." The runner carries the soup out.

The chef never touches the pantry. The runner does, and the runner also has rules: "If the chef has asked for ten things and there is still no soup, stop and tell the customer." "If the chef asks for the same thing three times, something is wrong."

An AI agent works the same way. The language model is the chef. It reads text and writes text. Your program is the runner. It does the real work, keeps the pile of tickets and decides when to stop. The back-and-forth is the **agent loop**.

Now you can predict four things. An agent costs more time and money than one question and one answer, because the chef rereads a longer pile on every round, and the kitchen is billed for every word read and every word written. The loop ends only for reasons the runner wrote down. The quality of the soup depends as much on the runner's rules as on the chef. And if you can write the recipe down in advance, you may not need a chef who decides: a fixed recipe is cheaper, faster and easier to test.

Here is where the analogy breaks. A real chef remembers yesterday and learns on the job. The model remembers nothing except the pile in front of it, and it can confidently write a ticket asking for something that does not exist. A real kitchen does not charge more for the chef's own writing than for reading. A model API does: output tokens cost several times what input tokens cost.

## 1. The model proposes, your code acts

An agent is a loop that your code runs around a language model. The model only reads text and writes text. When it wants something done, such as a search or a file read, it writes a structured request. Your code runs the request, appends the result to the text, and calls the model again. The loop ends when the model says it is finished or when your code says stop.

A **tool call** is that structured request: a tool name and a set of arguments. The model emits it. It does not run it. The Anthropic documentation says it plainly: "The model never runs anything on its own. It emits a structured request, your code (or Anthropic's servers) runs the operation, and the result flows back into the conversation" [AnthropicTools]. OpenAI describes the same five steps: send a request with tools, receive a tool call, run code on your side, send a second request with the output, receive the final answer or more tool calls [OpenAITools].

This tells you where control lives. Between "the model asked" and "the thing happened" there is a gap, and your code stands in it. Your code can check the request, refuse it, ask a person, or run it in a sandbox. The model cannot skip the gap.

If you write the loop as a **state machine**, a fixed set of named states with allowed transitions between them, then every way the run can end is a named state. You can test each one. You can also compute what the loop costs, because every trip around it makes the model read everything again. The rest of the lecture does both, then asks whether the task needs a loop at all.

## 2. The loop as states and exits

The loop has few moving parts. **CALL_MODEL** sends the message list and the tool definitions to the model and gets one response. **ROUTE** reads the response's **stop reason**, a field that says why the model stopped writing. **RUN_TOOLS** runs each requested tool and appends one result per request. A **GUARD** sits on the way back to CALL_MODEL and checks the caps you set.

![[diagram: 01-loop-states | The loop as named states. Every exit is a state the harness names.]]

The canonical rule from Anthropic is a `while` loop keyed on `stop_reason`: while it is `tool_use`, run the tools and continue. Any other value exits [AnthropicTools]. As of November 2026 the documented values are `end_turn`, `max_tokens`, `stop_sequence`, `tool_use`, `pause_turn`, `refusal` and `model_context_window_exceeded` [AnthropicStopReasons]. The OpenAI Agents SDK states the same shape in its own words. If the output is a final answer, the loop ends. If it has tool calls, the runner runs them, appends the results and loops again. If it exceeds `max_turns`, it raises an exception [OpenAIAgentsRunning].

So the exits are finite and known. "The agent got stuck" is not a state. "STOPPED_STEPS" is. Write the table before you write the loop. Anything you cannot fill in is a bug waiting.

| Stop reason | Meaning | Transition |
|---|---|---|
| `tool_use` | The model wants tools run. | RUN_TOOLS, then guard, then CALL_MODEL. |
| `end_turn` | The model finished its turn. | DONE, after any success check. |
| `max_tokens` | Output hit your limit. | Retry with a higher limit, or stop. A cut-off tool call is incomplete and must be retried, not run [AnthropicStopReasons]. |
| `stop_sequence` | A stop string you set was emitted. | Application-defined. |
| `pause_turn` | A server-side tool loop hit its iteration limit. | Send the conversation back to continue [AnthropicStopReasons]. |
| `refusal` | The model declined. | Read the details, fall back, or stop. |
| `model_context_window_exceeded` | The window filled. | Treat the response as truncated; compact or stop. |

The diagram names five exits: DONE, TRUNCATED, REFUSED, ERROR and STOPPED. The guard splits STOPPED further, one state for each cap you set (steps, budget, time, repeat). Real SDKs fold the exits again, differently. The OpenAI Agents SDK raises `MaxTurnsExceeded` when the turn cap is hit, so by default the caller handles an exception, not a return value. `max_turns=None` removes the cap, and an `error_handlers` option with a `"max_turns"` key can return a controlled final output instead [OpenAIAgentsRunning]. The same SDK by default raises `ModelBehaviorError` when the model asks for a tool that does not exist, and a configuration option makes it return a model-visible error instead [OpenAIAgentsRunning]. The first choice treats a bad call as a bug in the model. The second treats it as feedback.

The two vendors agree on the shape and differ on the labels (OpenAI's "final output" rule is text of the desired type with no tool calls [OpenAIAgentsRunning]). Your state machine should own its labels and map each vendor's values onto them. An SDK that owns the loop for you, such as Anthropic's tool runner [AnthropicTools], is convenient and hides your exits: find out which exits it names.

One distinction to keep. `end_turn` means the model chose to stop writing. It does not mean the task succeeded. Checking success is a separate job (Lecture 06).

## 3. The loop in code

This is a complete loop with a model you inject. Swap `call_model` for a real client and the rest does not change. It follows the provider contract: the assistant's content goes back unchanged, and every tool call gets exactly one result in the next user message [AnthropicHandleCalls].

```python
import json, hashlib

def run_agent(call_model, tools, user_text, max_steps=8, max_repeats=2):
    messages = [{"role": "user", "content": user_text}]
    seen = {}                                   # call fingerprint -> count

    def answer_all(reply, why):                 # one result per call, even when we do not run it
        return [{"type": "tool_result", "tool_use_id": b["id"], "content": why, "is_error": True}
                for b in reply["content"] if b["type"] == "tool_use"]

    for step in range(1, max_steps + 1):
        reply = call_model(messages)            # {"stop_reason": ..., "content": [blocks]}
        messages.append({"role": "assistant", "content": reply["content"]})
        reason = reply["stop_reason"]
        if reason == "end_turn":
            return "DONE", messages
        if reason != "tool_use":
            return f"STOPPED_{reason.upper()}", messages
        results = []
        for block in reply["content"]:
            if block["type"] != "tool_use":
                continue
            key = hashlib.sha1(json.dumps([block["name"], block["input"]],
                                          sort_keys=True).encode()).hexdigest()
            seen[key] = seen.get(key, 0) + 1
            if seen[key] > max_repeats:
                messages.append({"role": "user", "content": answer_all(reply, "Not run: repeat guard.")})
                return "STOPPED_REPEAT", messages
            try:
                out, is_error = tools[block["name"]](**block["input"]), False
            except Exception as e:              # a failed tool is data for the model
                out, is_error = f"{type(e).__name__}: {e}", True
            results.append({"type": "tool_result", "tool_use_id": block["id"],
                            "content": str(out), "is_error": is_error})
        messages.append({"role": "user", "content": results})
    return "STOPPED_STEPS", messages
```

Run it against scripted models. The test below replays four fixed scripts and checks, after each run, that no `tool_use` is left without a `tool_result`.

```python
from l01_loop import run_agent

def scripted(*replies):                          # a model that replays a fixed script
    it = iter(replies)
    return lambda messages: next(it)

def call(i, name, **args):
    return {"stop_reason": "tool_use",
            "content": [{"type": "tool_use", "id": f"toolu_{i}", "name": name, "input": args}]}

def say(text):
    return {"stop_reason": "end_turn", "content": [{"type": "text", "text": text}]}

def unanswered(messages):                        # every tool_use must have a tool_result
    asked = {b["id"] for m in messages if m["role"] == "assistant" for b in m["content"] if b["type"] == "tool_use"}
    got = {b["tool_use_id"] for m in messages if m["role"] == "user" and isinstance(m["content"], list)
           for b in m["content"] if b["type"] == "tool_result"}
    return sorted(asked - got)

tools = {"add": lambda a, b: a + b, "div": lambda a, b: a / b}

cases = {
  "add then answer":      (scripted(call(1, "add", a=2, b=3), say("5")), {}),
  "same call forever":    (scripted(*[call(i, "add", a=1, b=1) for i in range(10)]), {}),
  "tool raises":          (scripted(call(1, "div", a=1, b=0), say("cannot")), {}),
  "never converges":      (scripted(*[call(i, "add", a=i, b=1) for i in range(10)]), {"max_steps": 3}),
}
for name, (model, kw) in cases.items():
    state, msgs = run_agent(model, tools, "go", **kw)
    print(f"{name:18} -> {state:15} messages={len(msgs):2}  unanswered={unanswered(msgs)}")
```

```text
add then answer    -> DONE            messages= 4  unanswered=[]
same call forever  -> STOPPED_REPEAT  messages= 7  unanswered=[]
tool raises        -> DONE            messages= 4  unanswered=[]
never converges    -> STOPPED_STEPS   messages= 7  unanswered=[]
```

A model that calls `add(2, 3)` and then answers ends in `DONE` with a four-message transcript. A model that asks for `add(1, 1)` ten times ends in `STOPPED_REPEAT` on the third request, before running it. A tool that raises `ZeroDivisionError` returns an error result and the run still reaches `DONE`. A model that never repeats a call but never finishes ends in `STOPPED_STEPS` after three steps. In all four, nothing is left unanswered. That is the point of `answer_all`. An earlier version of this loop returned from the repeat guard with the last `tool_use` unanswered. That transcript cannot be sent back to the API, so a harness that wants to resume would have had to repair it first. A guard that fires before a tool runs should still answer the call, with an error result that says it was not run.

### Several calls in one step

One response can contain several tool calls. The API does not prescribe how to run them. You may run them concurrently or one at a time. Independent, read-only calls are usually safe to run in parallel. Calls with side effects, shared state or ordering needs are usually safer in sequence [AnthropicParallel].

Two rules do not bend. Return one result for every call, together, in the next message. And if you skip a call, still return a result for it with `is_error` set and a short reason [AnthropicParallel]. The Anthropic page gives the case where this happens: you ran a batch in order and an earlier call failed, so you did not run the later ones, and it shows the text "Not executed: the preceding write_file call failed." [AnthropicParallel]. An unanswered call makes the transcript invalid, and the API reports tool-use IDs found without results [AnthropicHandleCalls].

A batch runner that follows both rules is short: reads together, writes one at a time in the model's order, and a failed write turns the writes after it into "not executed" results.

```python
import time
from concurrent.futures import ThreadPoolExecutor

def run_batch(calls, tools, writes):
    """One result per call. Reads run together; writes run one at a time, in order, and stop at the first failure."""
    def run(call):
        try:
            return call["id"], str(tools[call["name"]](**call["input"])), False
        except Exception as e:
            return call["id"], f"{type(e).__name__}: {e}", True

    reads = [c for c in calls if c["name"] not in writes]
    with ThreadPoolExecutor(max_workers=8) as pool:
        done = {cid: (text, err) for cid, text, err in pool.map(run, reads)}
    failed = None
    for c in calls:                                    # writes: sequential, in the order the model gave them
        if c["name"] not in writes:
            continue
        if failed:
            done[c["id"]] = (f"Not executed: the preceding {failed} call failed.", True)
            continue
        cid, text, err = run(c)
        done[cid] = (text, err)
        failed = c["name"] if err else None
    return [{"type": "tool_result", "tool_use_id": c["id"], "content": done[c["id"]][0],
             "is_error": done[c["id"]][1]} for c in calls]          # in the order of the calls

def slow_read(n): time.sleep(0.3); return f"row {n}"
def write_ok(x): return f"saved {x}"
def write_bad(x): raise PermissionError("read-only volume")

tools = {"slow_read": slow_read, "write_ok": write_ok, "write_bad": write_bad}
calls = [{"id": "t1", "name": "slow_read", "input": {"n": 1}}, {"id": "t2", "name": "slow_read", "input": {"n": 2}},
         {"id": "t3", "name": "slow_read", "input": {"n": 3}}, {"id": "t4", "name": "write_bad", "input": {"x": "a"}},
         {"id": "t5", "name": "write_ok", "input": {"x": "b"}}]
t0 = time.perf_counter()
for r in run_batch(calls, tools, writes={"write_ok", "write_bad"}):
    print(r["tool_use_id"], r["is_error"], r["content"])
print(f"three 0.3 s reads took {time.perf_counter() - t0:.2f} s in total")
```

```text
t1 False row 1
t2 False row 2
t3 False row 3
t4 True PermissionError: read-only volume
t5 True Not executed: the preceding write_bad call failed.
three 0.3 s reads took 0.30 s in total
```

The policy is the one the Anthropic page suggests in general terms; the code is mine. Choose it per tool, and let the tool's definition say whether it writes.

### Two failures that come from the provider's rules

**Empty `end_turn` after a tool result.** The Anthropic documentation reports that the model sometimes returns an empty response, two to three tokens, with `end_turn`. A common cause is adding a text block right after the tool results. The history then shows user text after every result, and the model ends its turn to match the pattern [AnthropicStopReasons]. Put results first, and add no text after them unless you must.

**Cut-off tool calls.** If the output hits `max_tokens` in the middle of a tool call, the call is incomplete. Retry with a higher limit instead of running half a call [AnthropicStopReasons].

## 4. Where the loop runs

A **client tool** runs in your code, and you own the loop. A **server tool**, such as a provider's web search, runs on the provider's side in a loop of its own, inside one request. That loop has an iteration limit. When it hits the limit the response carries `pause_turn`, and you send the conversation back to continue [AnthropicTools]. The stop-reasons page gives a default of 10 iterations (November 2026) [AnthropicStopReasons].

![[diagram: 01-who-runs-loop | In a client loop your code drives every round. In a server loop the provider drives rounds inside one request.]]

The consequence is about who owns the cap. You choose the caps on a client loop and you do not choose them on a server loop. If your product promises "stops after 3 searches", you must count server tool blocks yourself in the response, or run the search as a client tool.

A single response can mix the two. A server tool call may be waiting for its result while a client tool call needs yours. Then you answer the client call, keep the same tool list, and the provider runs the waiting call on your next request [AnthropicStopReasons]. Your loop needs no special code for this if it always follows one rule: append the response unchanged, answer every client call, send again.

## 5. Every trip rereads everything

The model keeps nothing between calls. Your code sends the full history each time. So the input of call $k$ is the fixed start plus every earlier model output and every earlier tool result. Let $S$ be the fixed start (system prompt, tool definitions, user message) and let $a_i$ be what trip $i$ appends: the model's output and the tool result. Then call $k$ reads $S + a_1 + \dots + a_{k-1}$ tokens. Add the $N$ calls up. Each $a_i$ is read again by every later call, which is $N - i$ calls, so

$$\text{total input} = N \cdot S + \sum_{i=1}^{N-1} (N - i)\, a_i.$$

In words: the start is read $N$ times, and the result of trip $i$ is read once for every call after it. If every trip appends the same $a$, the sum is $a \cdot N(N-1)/2$, so the total grows with the square of the number of calls.

![[diagram: 01-context-growth | Input size on each of five model calls. The five bars sum to 16,170 tokens, but the last window holds only 5,960.]]

The code checks the formula against a direct sum on the five-call run of the worked example, then tabulates the constant-append case.

```python
S = 1040                                  # fixed start: system + tool definitions + user message
out = [70, 65, 60, 75, 120]               # model output tokens on calls 1..5
res = [850, 1400, 300, 2100]              # tool result tokens appended after calls 1..4
N = len(out)
append = [o + r for o, r in zip(out, res)]            # what each trip adds to the transcript

windows, w = [], S                        # direct sum: the input of call k
for k in range(N):
    windows.append(w)
    if k < N - 1:
        w += append[k]
closed = N * S + sum((N - i) * a for i, a in enumerate(append, start=1))
print("windows", windows, "sum", sum(windows), "closed form", closed, "ratio", round(sum(windows) / windows[-1], 2))

def constant_total(S, a, n):              # every trip appends the same a tokens
    return n * S + a * n * (n - 1) // 2

print(" N   final window   total input   total / final")
for n in (5, 10, 20, 40):
    final = S + 1500 * (n - 1)
    total = constant_total(S, 1500, n)
    print(f"{n:2}   {final:>10,}   {total:>11,}   {total / final:>6.1f}")
```

```text
windows [1040, 1960, 3425, 3785, 5960] sum 16170 closed form 16170 ratio 2.71
 N   final window   total input   total / final
 5        7,040        20,200      2.9
10       14,540        77,900      5.4
20       29,540       305,800     10.4
40       59,540     1,211,600     20.3
```

The first line is the worked example's run: the five windows sum to 16,170 and the closed form gives the same number. The table is a made-up run that adds 1,500 tokens per trip. At 20 calls the loop has read 305,800 tokens to hold a final window of 29,540, ten times its size. At 40 calls it is twenty times. That ratio is why every large agent cost problem is a context problem: the cost is not proportional to the length of the run but to its length times the length of the transcript. It is also why clearing old tool results (Lecture 04) and keeping results small (Lecture 02) pay back at every later call.

## 6. What a run costs in money

The window grows, so the bill is not "the final window once". Three things set the price: the tokens you send, the tokens the model writes, and what the provider can reuse.

**Output costs more than input.** On Anthropic's price list, opened on 25 November 2026, every model's output price is five times its base input price [AnthropicPricing]. Claude Sonnet 5.5, for example, is listed at \$2 per million input tokens and \$10 per million output tokens. A run's output is small next to its input (390 output tokens against 16,170 input tokens in the worked example), so it is easy to ignore, and the 20-call scenario below shows when it stops being small.

**Caching changes the arithmetic, and it has a premium.** Anthropic's caching documentation describes the prefix of a request (tools, then system, then messages) being stored when you mark it, and read back on a later request that starts with the same prefix. As of 25 November 2026, writing a 5-minute entry costs 1.25 times the base input price, writing a 1-hour entry costs 2 times, and reading costs 0.1 times on most models. The pricing page lists exceptions: 0.05 times on Claude Opus 5.5 and Claude Sonnet 5.5, and 0.025 times on the Fable and Mythos 5.1 and 5.2 models [AnthropicPricing] [PromptCaching]. The default lifetime is 5 minutes, refreshed at no extra cost each time the entry is read. The lifetime is measured from the start of the request that writes or reads the entry, not from the end of its response, so a slow response uses up part of it [PromptCaching].

**Why only a prefix.** The provider stores the attention keys and values it computed for the prefix; Anthropic says it holds "KV cache representations and cryptographic hashes" in memory for the lifetime of the entry [PromptCaching]. Each token's keys and values depend on every token before it, so a change anywhere invalidates everything after it. The cache key is a hash of everything up to the marked block, and the order tools, system, messages means that an edited tool definition invalidates the whole prompt [PromptCaching]. Lecture 04, Section 4, shows this on GPT-2.

![[diagram: 01-cache-prefix | Only a prefix can be reused. An edit near the start invalidates all that follows it.]]

**The five-call run, priced.** Mark the end of each request. Call 1 writes 1,040 tokens and reads nothing. Every later call reads the previous request's whole input and writes only what was appended since. Over the five calls that is 10,210 tokens read and 5,960 written (the final window), against 16,170 sent without caching. It is tempting to say that an ideal cache makes the run cost "the final window at full price plus cheaper reads". The 5,960 written tokens are not at full price: they are written at 1.25 times. The code below recomputes the total.

```python
import math

# USD per million tokens, from Anthropic's pricing page, opened 2026-11-25.
# (input, 5-minute cache write, cache read, output)
PRICE = {
    "Claude Haiku 5.5 (prompt <= 100K)": (0.10, 0.125, 0.01, 0.50),
    "Claude Sonnet 5.5":                 (2.00, 2.50, 0.10, 10.00),
    "Claude Sonnet 4.6":                 (3.00, 3.75, 0.30, 15.00),
    "Claude Opus 5.5":                   (4.00, 5.00, 0.20, 20.00),
}

S = 1040
out = [70, 65, 60, 75, 120]
res = [850, 1400, 300, 2100]
windows, w = [], S
for k in range(len(out)):
    windows.append(w)
    if k < len(res):
        w += out[k] + res[k]

def usage(windows, cached):
    """Per call: (cache_read, cache_write, plain_input). One cache mark at the end of every request."""
    rows, prev = [], 0
    for win in windows:
        rows.append((prev, win - prev, 0) if cached else (0, 0, win))
        prev = win
    return rows

def dollars(rows, outputs, price):
    p_in, p_w, p_r, p_out = price
    return sum(r * p_r + w * p_w + i * p_in for r, w, i in rows) / 1e6 + sum(outputs) * p_out / 1e6

plain, cached = usage(windows, False), usage(windows, True)
print("cache reads", sum(r for r, _, _ in cached), " cache writes", sum(w for _, w, _ in cached),
      " plain input", sum(i for _, _, i in plain), " output", sum(out))

# token-equivalents of input, in units of "one uncached input token"
for read_mult in (0.1, 0.05):
    eq = sum(w * 1.25 + r * read_mult for r, w, _ in cached)
    print(f"read at {read_mult}x: {eq:,.1f} token-equivalents of {sum(windows):,} = {eq / sum(windows):.1%}")

print(f"\n{'model':36} {'no cache':>10} {'cached':>10} {'cached/no cache':>16}")
for name, price in PRICE.items():
    a, b = dollars(plain, out, price), dollars(cached, out, price)
    print(f"{name:36} {a:>10.5f} {b:>10.5f} {b / a:>15.1%}")

# Break-even: how many reads repay the write premium?
for label, write in (("5-minute write 1.25x", 1.25), ("1-hour write 2x", 2.0)):
    n = math.ceil((write - 1) / (1 - 0.1))
    print(f"{label}: pays for itself after {n} read(s) at 0.1x")
```

```text
cache reads 10210  cache writes 5960  plain input 16170  output 390
read at 0.1x: 8,471.0 token-equivalents of 16,170 = 52.4%
read at 0.05x: 7,960.5 token-equivalents of 16,170 = 49.2%

model                                  no cache     cached  cached/no cache
Claude Haiku 5.5 (prompt <= 100K)       0.00181    0.00104           57.5%
Claude Sonnet 5.5                       0.03624    0.01982           54.7%
Claude Sonnet 4.6                       0.05436    0.03126           57.5%
Claude Opus 5.5                         0.07248    0.03964           54.7%
5-minute write 1.25x: pays for itself after 1 read(s) at 0.1x
1-hour write 2x: pays for itself after 2 read(s) at 0.1x
```

In units of one uncached input token, caching turns 16,170 into 8,471 at the standard 0.1 times read price, which is 52.4%, not the 37% (5,960 over 16,170) that an "everything new at full price, everything reused free" reading suggests. On Sonnet 5.5 and Opus 5.5, whose reads are listed at 0.05 times, it is 49.2%. With output tokens included, which no cache discounts, the run costs 54.7% of the uncached run on Sonnet 5.5. The worked example gives the dollars; the five-call run is too small to matter in money, and the 20-call run in the next section is not.

**When caching does not pay.** A prefix used once, or one that changes before it is read again, costs 25% more than not caching it; a 5-minute write is repaid after one read and a 1-hour write after two [AnthropicPricing] (Lecture 04, Section 5, derives the break-even). A prompt shorter than the model's minimum cacheable length (512 to 4,096 tokens, depending on the model) is processed without caching and without an error [PromptCaching].

## 7. What a run costs in time

A model call has two phases: the model reads the input, then writes the output one token at a time. Anthropic's latency page defines **time to first token** (TTFT) as the time from sending the prompt to the first generated token, and says that streaming matters because a response can start before it is finished [ReduceLatency]. Those pages give no speed per model, so I use assumed numbers and label them as assumptions. A step's time is then

$$t_{\text{step}} = t_{\text{TTFT}} + \frac{\text{input tokens not read from cache}}{\text{prefill rate}} + \frac{\text{output tokens}}{\text{decode rate}} + t_{\text{tool}}.$$

Caching helps the second term: a cache hit skips the work of reading the prefix, which the documentation describes as improved time to first token [PromptCaching]. It does nothing for decode or tool time.

The next script prices and times a 20-call run. **It is my own scenario, with assumed numbers.** The start is 9,000 tokens (tool definitions, system prompt, user message). Each trip adds a 300-token model output and a 1,500-token tool result. The last call writes 600 tokens. The prices are Sonnet 5.5's from the list above. The time model assumes 0.5 s fixed latency per call, 8,000 input tokens per second of prefill, 60 output tokens per second and 0.8 s per tool call. Replace those four numbers with values from your own traces before you trust any total.

```python
# My own scenario, not a measurement: a 20-call run on Claude Sonnet 5.5 prices (Anthropic, opened 2026-11-25).
P_IN, P_WRITE, P_READ, P_OUT = 2.00, 2.50, 0.10, 10.00      # USD per million tokens
START = 9_000                 # tool definitions + system prompt + user message
APPEND_OUT, APPEND_RES = 300, 1_500     # each trip adds one model output and one tool result
CALLS, FINAL_OUT = 20, 600
# Time model: ALSO MINE. Replace each number with a value measured from your own traces.
TTFT0, PREFILL, DECODE, TOOL = 0.5, 8_000, 60, 0.8   # s, input tokens/s, output tokens/s, s per tool call

def run(cached, gap_after=None):
    rows, prev, win = [], 0, START
    for k in range(1, CALLS + 1):
        out = FINAL_OUT if k == CALLS else APPEND_OUT
        expired = gap_after is not None and k == gap_after + 1      # entry written >5 min ago
        read = 0 if (not cached or expired) else prev
        write = (win - read) if cached else 0
        plain = 0 if cached else win
        usd = (read * P_READ + write * P_WRITE + plain * P_IN + out * P_OUT) / 1e6
        secs = TTFT0 + (win - read) / PREFILL + out / DECODE + (0 if k == CALLS else TOOL)
        rows.append(dict(k=k, win=win, read=read, write=write, plain=plain, out=out, usd=usd, secs=secs))
        prev, win = win, win + APPEND_OUT + APPEND_RES
    return rows

def show(label, rows):
    tin = sum(r["win"] for r in rows)
    print(f"{label:34} input {tin:>8,}  output {sum(r['out'] for r in rows):>6,}  "
          f"cost {sum(r['usd'] for r in rows):.4f} USD  time {sum(r['secs'] for r in rows):6.1f} s")

if __name__ == "__main__":
    a, b, c = run(False), run(True), run(True, gap_after=10)
    show("no cache", a); show("cache, entry always fresh", b); show("cache, 6-minute stall after call 10", c)
    ro, wr, pl = (sum(r[x] for r in b) for x in ("read", "write", "plain"))
    cost = {"cache reads": ro * P_READ, "cache writes": wr * P_WRITE, "output": sum(r["out"] for r in b) * P_OUT}
    tot = sum(cost.values())
    for name, v in cost.items():
        print(f"  cached run, {name:12} {v / 1e6:.4f} USD  {v / tot:5.1%}")
    print("  uncached run, output share", f"{sum(r['out'] for r in a) * P_OUT / sum(r['usd'] * 1e6 for r in a):.1%}")
    # three independent 2-second tool calls in one step
    print("three 2 s calls: sequential", 3 * 2.0, "s, parallel", 2.0, "s")
```

```text
no cache                           input  522,000  output  6,300  cost 1.1070 USD  time  195.5 s
cache, entry always fresh          input  522,000  output  6,300  cost 0.2189 USD  time  135.6 s
cache, 6-minute stall after call 10 input  522,000  output  6,300  cost 0.2794 USD  time  138.8 s
  cached run, cache reads  0.0479 USD  21.9%
  cached run, cache writes 0.1080 USD  49.3%
  cached run, output       0.0630 USD  28.8%
  uncached run, output share 5.7%
three 2 s calls: sequential 6.0 s, parallel 2.0 s
```

![[diagram: 01-run-cost | The 20-call run under three conditions. Caching cuts the cost to about a fifth, and a stall that lets the entry expire gives back part of it.]]

Read the output in four steps. First, the run reads 522,000 input tokens to hold a final window of 43,200 tokens, so the quadratic growth from Section 5 is real here: 12 times the final window. Second, without caching the run costs about 1.11 USD and takes about 196 s in the model; with caching, 0.22 USD and 136 s. Third, look where the cached money goes. Cache writes are 49% of it, because every trip's new tokens, mostly tool results, are written at 1.25 times. Output is 29%, though output is only 5.7% of the uncached bill. Once caching has removed most of the reread cost, what the model writes and what the tools return are what is left to shrink. Fourth, the stall row: if the loop waits 6 minutes after call 10 (a slow tool, a person's approval), the entry has expired. Call 11 writes the whole 27,000-token window again at 1.25 times instead of reading it, and the run costs 0.28 USD, 28% more. The wait itself is not in the time column. A loop that can pause must decide whether to pay for the 1-hour entry or accept a re-write.

Parallel tool calls cut the tool term. Three independent 2-second calls take 6 s in sequence and 2 s together, and they cost one model step instead of three if the model asked for them in one response. Anthropic reports that parallel sub-agents and parallel tool calls cut its research agent's time by up to 90% on complex queries [MultiAgent]; that is its figure for its own system, not a general speedup.

## 8. Caps, budgets and stuck detection

A loop needs caps because nothing inside the model forces it to stop. Each cap protects against a different failure and leads to its own exit state, and each exit should return what the run produced so far.

| Guard | Protects against | Exit state | Weakness |
|---|---|---|---|
| Step cap | A loop that never converges | `STOPPED_STEPS` | A hard task may need more steps than the cap allows. |
| Input-token budget | A convergent loop that costs too much | `STOPPED_BUDGET` | Counts tokens, not value. |
| Dollar budget | The same, in the unit the business reads | `STOPPED_BUDGET` | Needs a price table you keep current, and output and cache tokens counted. |
| Wall-clock limit | Slow tools and retries | `STOPPED_TIME` | Needs cancellation of the tool in flight. |
| Repeat detector | The same call again and again | `STOPPED_REPEAT` | Misses loops that vary one argument. |
| Per-tool timeout | One hung tool | An error result | The model may retry it. |

**A token budget changes the exit.** In the worked example below, a budget of 8,000 input tokens stops the run before call 4, because 6,425 tokens have been read and call 4 would add 3,785 and reach 10,210. Setting `max_steps` to 3 gives the same stop at the same cost. Both runs have already executed the tool for call 3, and the model never sees its result.

**Orphaned side effects.** That detail has a consequence. A guard that runs after execution leaves a result nobody saw. If the tool wrote to a database, the write happened and the transcript does not show it. A guard that runs before execution leaves an unanswered call, an invalid transcript unless you answer it, as `run_agent` does.

**Choosing the numbers.** Measure instead of guessing. Run your task set. Record how many steps, input tokens and dollars each successful run used. Set the step cap a little above the 95th percentile of the successful runs. Then watch the runs that hit it: each is either a hard task that needs a higher cap or a bug in a tool, a prompt or a result format. Re-measure when you change the model or the tool set. Do not copy someone else's number: ReAct's 7 and 5 steps were tuned for two question tasks [ReAct]. Anthropic's research system puts effort rules by task class into its prompt (one agent and 3 to 10 tool calls for a simple fact, more than 10 sub-agents for complex research), because early versions spawned 50 sub-agents for simple queries and searched endlessly for sources that did not exist [MultiAgent]. A cap by task class beats one global cap.

**Stuck detection works on trajectories, not single calls.** The repeat detector hashes the tool name and arguments, so a model that changes one character each time defeats it. Three signals catch more, and each needs a window of recent steps:

- the same tool called many times in the window, whatever the arguments;
- no new information: the result of the call has already been seen;
- a cycle: the sequence of calls repeats.

The script computes the first two on three scripted traces. **The detectors are my own sketch, not a vendor feature and not a validated method.**

```python
import hashlib

def h(x): return hashlib.sha1(repr(x).encode()).hexdigest()[:6]

def signals(trace, window=6):
    """trace: list of (tool, args_dict, result_text). Returns three trajectory-level signals."""
    calls = [(t, tuple(sorted(a.items()))) for t, a, _ in trace]
    exact = max((calls.count(c) for c in set(calls)), default=0)           # same call, same arguments
    last = trace[-window:]
    same_tool = max((sum(1 for t, _, _ in last if t == tool) for tool in {t for t, _, _ in last}), default=0)
    seen, fresh = set(), []
    for _, _, r in trace:                                                  # is this result new information?
        fresh.append(h(r) not in seen); seen.add(h(r))
    novel = sum(fresh[-window:])
    return dict(exact_repeats=exact, same_tool_in_window=same_tool, new_results_in_window=novel)

loop     = [("search", {"q": "timeout"}, "no results")] * 6
drift    = [("search", {"q": f"timeout {i}"}, "no results") for i in range(6)]
healthy  = [("search", {"q": "timeout"}, "12 issues"), ("read", {"id": 7}, "body of 7"),
            ("read", {"id": 9}, "body of 9"), ("search", {"q": "retry"}, "4 issues"),
            ("read", {"id": 11}, "body of 11"), ("calc", {"n": 16}, "16")]
for name, tr in (("same call 6 times", loop), ("arguments drift, same result", drift), ("healthy run", healthy)):
    print(f"{name:30}", signals(tr))
```

```text
same call 6 times              {'exact_repeats': 6, 'same_tool_in_window': 6, 'new_results_in_window': 1}
arguments drift, same result   {'exact_repeats': 1, 'same_tool_in_window': 6, 'new_results_in_window': 1}
healthy run                    {'exact_repeats': 1, 'same_tool_in_window': 3, 'new_results_in_window': 6}
```

The exact-repeat count is 6 for the plain loop but 1 for the drifting one, which is the weakness of the repeat detector. Both loops show the same two signals: the same tool six times in a window of six, and one new result in six. The healthy run has three calls to one tool and six new results. A threshold on "new results in the last six steps" would stop both loops and spare the healthy run on these traces. Three scripted traces are not a test: run the signals over real runs and choose thresholds from the false stops on successful ones.

**Debugging a loop that runs forever in production.** Pull the trajectory. Find the first step after which no result was new. Read the last result the model saw before it began to repeat, since the cause is usually there: an error message that does not say what to change, a result the model cannot parse, a tool that returns the same page for every query. Then count exit states over the last week: a rise in `STOPPED_STEPS` after a deploy is a regression you can see without reading a trace.

## 9. Reliability compounds, and how to fight it

Suppose each step is right with probability 0.95, and steps are independent. That is a toy model, not a measurement. Ten steps all right: $0.95^{10} = 0.599$. Twenty: $0.95^{20} = 0.358$. Huyen makes the same point with 95% per step: about 60% over 10 steps, and 0.6% over 100 [Huyen]. At 0.99 per step, twenty steps give 0.818. Anthropic warns of "higher costs, and the potential for compounding errors" [BuildingAgents]. Long loops need either very reliable steps or checks between steps.

The toy model also tells you what to buy. Add a verifier that catches a wrong step with probability $d$ and a retry that is right with probability $p$. The effective per-step success is $p + (1 - p)\,d\,p$. Put a checkpoint every few steps and a failure found at the end of a segment redoes only that segment. The script computes both. Again **these are my own toy models**: the verifier never flags a right step, failures are always found at the end of the segment, and steps are independent.

```python
# A toy model, not a measurement: independent steps, each right with probability p.
p, steps = 0.95, 20
print(f"no help:                      {p**steps:.3f}")

# A verifier catches a wrong step with probability d (and never flags a right one); one retry, right with probability p.
for d in (0.5, 0.9):
    p_eff = p + (1 - p) * d * p
    print(f"verify + one retry, d={d}:     {p_eff**steps:.3f}   (per-step {p_eff:.4f})")

# Checkpoints: a failure found at the end restarts from the last checkpoint instead of from step 1.
def expected_steps(p, total, segment):
    """Expected steps executed when each segment of `segment` steps is retried until it passes all-right."""
    seg_ok = p ** segment
    per_segment = segment / seg_ok            # expected steps per segment until it succeeds (geometric)
    return (total / segment) * per_segment

for seg in (20, 10, 5, 1):
    print(f"checkpoint every {seg:2} steps: {expected_steps(p, steps, seg):6.1f} expected steps executed")
```

```text
no help:                      0.358
verify + one retry, d=0.5:     0.587   (per-step 0.9738)
verify + one retry, d=0.9:     0.865   (per-step 0.9928)
checkpoint every 20 steps:   55.8 expected steps executed
checkpoint every 10 steps:   33.4 expected steps executed
checkpoint every  5 steps:   25.8 expected steps executed
checkpoint every  1 steps:   21.1 expected steps executed
```

A verifier that catches half the wrong steps lifts 20-step success from 0.358 to 0.587; one that catches 90% lifts it to 0.865. Checkpoints change cost, not success: with no checkpoint, a failure found at the end costs a rerun of the whole run, an expected 55.8 steps for a 20-step task, while checkpointing every 5 steps needs 25.8 and every step needs 21.1. The cheapest checkpoint is the one you already have: a tool result that your code can check against the task, such as a test run, a schema check or a count.

Two things the toy model hides. Real steps are not independent: an early wrong turn makes later turns worse (the ReAct authors call it error propagation [ReAct]), and real agents also recover. And a verifier is itself a model call that can be wrong. The lesson of the 0.95 curve is "put checks where errors are costly", not "long agents cannot work". Measuring the real curve is Lecture 06.

## 10. Reasoning and acting take turns

The loop has a research ancestor. **ReAct** prompts the model to write a thought, then an action, then to read an observation from the world, and to repeat [ReAct]. The authors report that reasoning helps the model "induce, track, and update action plans," and that actions let it fetch facts. On two interactive benchmarks, ALFWorld and WebShop, ReAct beat imitation and reinforcement-learning methods by an absolute success rate of 34% and 10%, using only one or two in-context examples [ReAct].

The same paper is more mixed on question answering. On FEVER, ReAct scored 60.9 against 56.3 for chain-of-thought. On HotpotQA it scored 27.4 against 29.4, slightly behind. The authors combined the methods, and the combinations did best [ReAct]. The lesson is not "loops beat thinking". Grounding in tool results cuts hallucination, freedom to reason cuts search errors, and neither alone is enough on every task. ReAct also capped its own loop, at 7 steps for HotpotQA and 5 for FEVER, and when it failed to answer within the cap it fell back to a chain-of-thought method with self-consistency [ReAct]. That is a guard and a fallback exit, in 2022.

**Toolformer** takes the opposite route. It trains the model to write API calls inline, in one pass. It samples candidate calls, runs them, and keeps a call only if the result lowers the model's loss on the tokens that follow [Toolformer]. The paper also shows a cost of this design. On question answering, Toolformer beats models of its own size but still lags behind the much larger GPT-3. The authors name two likely reasons: the simple search engine, and the model's inability to interact with it, for example by rewording a query when the results are poor [Toolformer].

| | Toolformer | ReAct |
|---|---|---|
| Where tool use lives | In the weights, learned by fine-tuning | In the prompt and the loop |
| How it was made | Sample calls, run them, keep those that lower the next-token loss | Few-shot examples of thought, action, observation |
| Can react to a poor result | No. The paper names this as one likely reason it lags GPT-3 on question answering. | Yes, on the next iteration |
| Cost per tool call | Inline, in one generation | A full model call per step |

Modern APIs mix both. Anthropic says its published tool schemas are "trained-in" and that the model was optimized on many successful trajectories using them [AnthropicTools]. Your code still owns the loop. The training makes calls more reliable, and the loop makes them controllable. Neither replaces the other. For reasoning models, OpenAI's guide notes that the reasoning items returned with tool calls must be passed back with the outputs [OpenAITools]. The state of the loop is the transcript, and the vendor decides which parts of it are mandatory, so do not edit assistant turns.

## 11. Planning and reflection

A loop decides one step at a time. Two patterns add structure around it. Both cost extra model calls, so Section 6 applies to them.

**Plan, validate, execute.** Huyen argues that planning should be decoupled from execution: the agent first produces a plan, the plan is validated, and only a validated plan is run. Validation can be a heuristic, such as rejecting a plan that uses an action the agent does not have, or one longer than a set number of steps; it can also be a model asked whether the plan seems reasonable [Huyen]. The reason is cost: Huyen's example is a 1,000-step plan that does not even accomplish the goal, which an agent without oversight can run for hours before anyone notices [Huyen]. Huyen notes that generating several plans in parallel and having a judge pick one is another trade of cost for latency [Huyen].

**Reflection.** After a failed attempt, the model writes down in words what went wrong and what to try next, and that note goes into the next attempt's context. **Reflexion** does this and keeps the notes in an episodic memory buffer, with no weight updates [Reflexion]. The authors report 91% pass@1 on the HumanEval coding benchmark against 80% for the previous GPT-4 result, in March 2023 on their own setup [Reflexion]. Treat it as one group's result on one benchmark. For your own work the useful point is the mechanism: reflection needs a feedback signal (a test result, an error, a grader), and it adds a model call and a longer context to every retry. Without a trustworthy signal the model reflects on a guess.

Both are the verifier of Section 9, and their cost is the extra calls.

## 12. Agent or workflow?

Before you build the loop, ask whether the task needs one. Anthropic separates two kinds of agentic system. **Workflows** are "systems where LLMs and tools are orchestrated through predefined code paths". **Agents** are "systems where LLMs dynamically direct their own processes and tool usage, maintaining control over how they accomplish tasks" [BuildingAgents]. Its advice is to find the simplest solution possible, because "agentic systems often trade latency and cost for better task performance", and notes that for many applications one LLM call with retrieval and in-context examples is enough [BuildingAgents].

![[diagram: 01-agent-or-workflow | Ask in order: can one call do it, can you write the steps down, does the next step depend on the last result. The more the model decides, the more the cost varies.]]

Anthropic names five workflow patterns between a single call and an agent: prompt chaining, routing, parallelization, orchestrator-workers and evaluator-optimizer [BuildingAgents]. Lecture 11 prices each one in dollars and seconds with the cost model of this lecture, and says when each pays. OpenAI's guide adds when an agent is worth building at all: decisions that need nuanced judgment (its example is refund approval), rule sets too large to maintain, and heavy reliance on unstructured data; "Otherwise, a deterministic solution may suffice" [OpenAIGuide].

In this lecture's terms, a workflow has a fixed number of calls, so its cost and time can be computed before the run, its exits are the ones you drew, and each step can be tested alone. An agent has a variable number of calls, so you must cap it, and its cost is a distribution. Anthropic reports from its own usage about four times a chat's tokens for an agent and about fifteen times for several agents [MultiAgent]; Lecture 11, Section 9, discusses these figures and their limits. Pick the loop when the next step depends on what the last tool returned and you cannot list the steps in advance. Otherwise write the steps.

## Worked example

A scripted model answers "how many open issues mention timeout?" It makes four tool calls and then a final answer. The sizes are assumed, and the arithmetic is exact. The start (system prompt, tool definitions, user message) is 400 + 600 + 40 = 1,040 tokens.

| Call | Input tokens | Output tokens | Tool result appended |
|---:|---|---:|---:|
| 1 | 1,040 | 70 | 850 |
| 2 | 1,040 + 70 + 850 = 1,960 | 65 | 1,400 |
| 3 | 1,960 + 65 + 1,400 = 3,425 | 60 | 300 |
| 4 | 3,425 + 60 + 300 = 3,785 | 75 | 2,100 |
| 5 | 3,785 + 75 + 2,100 = 5,960 | 120 (final) | none |

**Tokens.** Total input processed: 1,040 + 1,960 + 3,425 + 3,785 + 5,960 = **16,170 tokens**, which the closed form of Section 5 reproduces. The final window is 5,960 tokens, so the run processed 16,170 / 5,960 = 2.71 times that. Total output: 70 + 65 + 60 + 75 + 120 = 390 tokens.

**Dollars.** On Sonnet 5.5 prices (\$2 input, \$10 output, \$2.50 for a 5-minute write, \$0.10 for a read, each per million tokens, as of 25 November 2026), no caching costs 16,170 × \$2 / 1,000,000 + 390 × \$10 / 1,000,000 = \$0.03234 + \$0.00390 = **\$0.03624**. With one cache mark at the end of each request, the run reads 10,210 tokens and writes 5,960: 10,210 × \$0.10 + 5,960 × \$2.50 per million = \$0.00102 + \$0.01490, plus the same \$0.00390 for output, is **\$0.01982**. That is 54.7% of the uncached cost, from the script in Section 6. In input tokens alone it is 52.4% at a 0.1 times read price. The tempting "37%" is 5,960 / 16,170, which treats written tokens as free.

**A token budget changes the exit.** Set a budget of 8,000 input tokens. After call 3 the total is 1,040 + 1,960 + 3,425 = 6,425. Call 4 would add 3,785 and reach 10,210, so the guard stops the run with `STOPPED_BUDGET`. Setting `max_steps` to 3 gives the same stop at the same cost, 6,425 tokens. Both runs have already executed the tool for call 3, and the model never sees its result. A dollar budget works the same way, with the uncached prices above. After call 3 the run has cost 6,425 × \$2 / 1,000,000 + 195 × \$10 / 1,000,000 = \$0.01285 + \$0.00195 = \$0.0148. Call 4 would cost 3,785 × \$2 / 1,000,000 + 75 × \$10 / 1,000,000 = \$0.00832, which reaches \$0.0231. With a budget of \$0.02 the guard stops before call 4. The check has to use the price of the next call, not only the cost so far.

**Reliability compounds.** At 0.95 per step, ten steps all right give 0.599 and twenty give 0.358. With a verifier that catches 90% of wrong steps and one retry, twenty steps give 0.865 (Section 9).

## Limits and open questions

**What is established, and what is not.** The documented mechanics are established: the stop reasons, the pairing and ordering rules, the cache order and what invalidates it, the price multipliers on the day they were opened. They are vendor documents and they change. The prices in this lecture are a dated snapshot of one provider's list, opened on 25 November 2026. Check the current page before you build a budget on them. Token counts also differ between model generations: the pricing page says Claude 4.7 and later models use a newer tokenizer that produces about 30% more tokens for the same text [AnthropicPricing], so a token count measured on one model does not carry to another.

**Whose numbers are these?** The ReAct, Toolformer and Reflexion figures are the authors' own measurements on their own benchmarks and older models. The 4 times and 15 times token multipliers and the 90% time cut are Anthropic's reports on its own system, untested here. The cost and time totals, stuck signals and reliability models are my own computations on assumed inputs; the time parameters are placeholders, not measurements of any model.

**Visible thoughts.** ReAct's authors claim improved interpretability from the reasoning traces [ReAct]. That is a claim about readers' impressions; it does not show the thought caused the action. A trace records what was written, not why.

**What "agent" means.** Vendors use the word from one tool call to long autonomous runs. This course means a bounded loop where the model proposes and your code decides; Anthropic's "agentic systems" covers workflows too [BuildingAgents].

**What a loop costs in failure.** In ReAct's sampled HotpotQA failures, reasoning errors were 47% and search-result errors 23%, against 56% hallucination for chain-of-thought. The authors count "failing to recover from repetitive steps" as a reasoning error [ReAct]: the loop gives the model real facts, and then can trap it.

**No rule for caps; no validated stuck detector.** Nobody has a rule for picking a step cap. The signals in Section 8 are a sketch. A model can cycle through a set of different calls that never converges, or make progress that only looks like progress, and detectors that work on whole trajectories are an active need. Whether recovery offsets the 0.95 decay depends on model and task; measure it.

**The transcript is the only state.** In this loop, state is the message list and nothing else. That is clean. It also means a crash between RUN_TOOLS and the append loses the result: the tool ran, the transcript does not say so, and a restart will ask again. If the first call did succeed and the model asks again after a timeout, it now runs twice. The loop is a good state machine for model calls and a poor one for crash recovery. It tracks where the conversation is. It does not track what the outside world has already been told. Lecture 10 covers checkpoints and idempotency.

**What this lecture did not test.** No live API was called. Cache behavior is quoted from the provider's documentation.

## In practice

**Write the transition table first:** every stop reason and guard, with its exit state. In a code review, ask three things of any loop: does every early exit answer every `tool_use` so the transcript stays valid; does every exit return what the run produced; and does the model call itself have a timeout.

**Record one line per run.** The fields: input, output, cache-read and cache-write tokens (the API reports them as separate usage fields [PromptCaching]), number of steps, time in the model, time in tools, and the exit state. From these you can compute the dollar cost of every run with a price table, and you can chart the share of runs ending in each exit state. An alert on a change in that share, for example `STOPPED_STEPS` rising from 2% to 9% after a deploy, finds regressions without anyone reading a trace.

**Budget in dollars as well as tokens.** A token budget ignores that output costs five times input and that a cache read costs a tenth of an input token or less (a twentieth on Sonnet 5.5). A dollar budget priced per call stops the run before the call that would break it.

**Keep the start of the prompt stable.** Do not reorder tools, reword the system prompt, or add a timestamp near the top; per-step content goes at the end. MCP servers return tool lists in a deterministic order for the same reason (Lecture 03). Do not cache a prefix you will use once. If the loop can wait more than five minutes for a person or a slow job, pay for the 1-hour write or plan for the re-write, and measure how many calls find their entry expired.

**Decide agent or workflow in writing:** can one call do it; can I list the steps; does the next step depend on a tool result.

**A common mistake.** Copying ReAct's caps of 7 and 5 as defaults. Measure your own task set.

## Explain it back

<details><summary>Prompt: Explain to a colleague why the model never runs a tool, and why that fact is the reason an agent can be made safe and testable.</summary>

A good explanation covers:

- The model only produces text. A tool call is a structured request inside that text.
- Your code stands between the request and the effect, so it can validate, refuse, ask a person, or sandbox the call.
- Because the code runs the loop, every way the run ends is a state you name and can test.
- `end_turn` is the model stopping, not the task succeeding.
- The provider documents say this directly, for both Anthropic and OpenAI.

</details>

<details><summary>Prompt: A 20-step run costs far more than twenty times a 1-step run. Walk a colleague through why, with the formula.</summary>

A good explanation covers:

- The model keeps nothing between calls, so each call sends the whole transcript.
- Call $k$ reads the start plus everything appended before it.
- Total input is $N \cdot S + \sum (N-i)\, a_i$, which is quadratic in $N$ when appends are constant.
- One number to quote: a 20-call run with 1,500 tokens appended per trip reads about ten times its final window.
- The practical consequences: keep tool results small, clear old results, and use caching.

</details>

<details><summary>Prompt: Explain what prompt caching saves and what it costs, and why a changed tool definition ruins it.</summary>

A good explanation covers:

- The provider stores the attention keys and values of a prefix, so only an unchanged prefix can be reused (Lecture 04 shows why).
- Writing costs more than plain input (1.25 times for a 5-minute entry as of November 2026) and reading costs less (0.1 times on most models), so one read repays a 5-minute write.
- The 5-minute lifetime runs from the start of the request that wrote or read it.
- The five-call example: 52.4% of the input cost, not 37%.
- Tools come first in the prefix, so editing a tool definition invalidates everything after it, which is the whole prompt.
- A prefix used once costs more than not caching it.

</details>

<details><summary>Prompt: Your team wants an "agent" for a task. Explain how you would decide between a single call, a workflow and an agent, and what you would cap if you chose an agent.</summary>

A good explanation covers:

- Anthropic's distinction: predefined code paths versus the model directing its own process.
- The questions in order: can one call do it, can you list the steps, does the next step depend on a result.
- The five workflow patterns, and that a workflow has a computable cost and fixed exits.
- Agents vary in cost and time, with Anthropic's reported 4 times and 15 times token multipliers as its own figures.
- The caps: steps from the 95th percentile of successful runs, a dollar budget, a time limit, a stuck signal.
- Measure, do not copy ReAct's numbers.

</details>

## Interview questions

<details><summary>Question: Walk me through an agent loop. Which code runs the tool, and what are the ways it can end?</summary>

**Model answer.** The loop calls the model with the messages and tool definitions. It reads the stop reason. If it is `tool_use`, my code validates each request, runs it, appends the model's response unchanged and one result per call in the next user message, applies the guard, and calls again. Any other stop reason exits: `end_turn` is done, `max_tokens` is a retry or a stop and a cut-off call is not run, `refusal` and context overflow are their own exits, and each cap I set (steps, budget, time, repeat) has its own state. The model never runs anything; my code does.

**Common weak answer.** "The model calls the tool and returns the answer." It is weak because it puts control in the model and has no exits besides "done".

**Follow-up.** *A guard fires before a tool runs. What must the transcript look like afterwards?* Every `tool_use` in the last assistant message still needs a `tool_result`, so the loop appends an error result such as "Not run: repeat guard", or the transcript cannot be sent back.

</details>

<details><summary>Question: How do input tokens grow over N steps? Give a formula and say why it matters.</summary>

**Model answer.** Each call resends the whole transcript. With start $S$ and trip $i$ appending $a_i$, call $k$ reads $S + a_1 + \dots + a_{k-1}$. The total over $N$ calls is $N \cdot S + \sum_{i=1}^{N-1} (N-i)\,a_i$. With a constant append $a$ it is $N \cdot S + a\,N(N-1)/2$, quadratic in $N$. It matters because cost and latency scale with the number of calls times the transcript length, so the fixes are small tool results, clearing old results and caching the prefix. In the lecture's five-call run the total is 16,170 for a final window of 5,960.

**Common weak answer.** "It grows linearly." It is weak because it counts the transcript's size, not the tokens processed; every old result is read again by every later call.

**Follow-up.** *What happens to the total if every tool result is 1,000 tokens longer in the five-call run?* It grows by 1,000 × (4 + 3 + 2 + 1) = 10,000, because result 1 is read by four later calls, result 2 by three, and so on.

</details>

<details><summary>Question: Estimate the dollar cost and time of a 20-step run, and say what you would measure to be sure.</summary>

**Model answer.** Sum input over the calls with the closed form, split it into cache reads, cache writes and plain input, and price each at the provider's rate, plus output at its rate, which on Anthropic's list is five times the input rate. In my scenario (9,000-token start, 1,800 tokens appended per trip) the run reads 522,000 tokens; at Sonnet 5.5's prices that is about 1.11 USD without caching and 0.22 USD with it, and about half of the cached cost is cache writes of new tool results. Time is time to first token plus uncached input over prefill rate plus output over decode rate plus tool time, per step. I would measure the real usage fields, per-step latency and exit state from traces, since my time numbers are assumptions.

**Common weak answer.** "Multiply the tokens by the price." It is weak because it ignores output pricing, cache write premiums and expiry, and that input is processed many times.

**Follow-up.** *The run pauses for a 6-minute approval after call 10. What changes?* The 5-minute entry has expired, so call 11 rewrites the whole prefix at 1.25 times instead of reading it. In the scenario that added about 28% to the cost; a 1-hour entry or fewer pauses avoids it.

</details>

<details><summary>Question: Your agent pauses for a 6-minute human approval mid-run. What does that do to cost, and what are your options?</summary>

**Model answer.** The 5-minute entry expires, because its lifetime runs from the start of the last request that read it. The next call writes the whole prefix again at 1.25 times instead of reading it at 0.05 to 0.1 times; in the lecture's 20-call scenario that raised the cost from 0.22 to 0.28 USD, 28%. Options: a 1-hour entry (2 times to write, so it needs two reads to pay back), fewer pauses, or accepting one rewrite per pause. I would read `cache_creation_input_tokens` after each pause to see it.

**Common weak answer.** "Caching makes pauses free." It is weak because the entry has a lifetime, and a pause longer than it turns every later read into a write.

**Follow-up.** *Does the pause count in the time column?* No: the model time is unchanged; only the wait is added.

</details>

<details><summary>Question: The agent loops forever in production. How do you find out why?</summary>

**Model answer.** First check the exit-state dashboard to see whether the share of `STOPPED_STEPS` or the cost per run changed and when. Then pull a looping trajectory and use trajectory signals, not only exact repeats: the same tool many times in a window, results that are not new, a repeating cycle. Find the first step after which nothing new came back, and read the last result the model saw; the cause is usually a tool that returns the same page or an error message that does not tell the model what to change. Fix the tool or prompt, and add a stuck guard with thresholds taken from successful runs.

**Common weak answer.** "Add a max steps." It is weak because a cap stops the cost, not the cause, and it hides regressions.

**Follow-up.** *Why is a hash of the tool name and arguments not enough?* A model that varies one argument each time gets a new hash, so the exact-repeat count stays at 1 while the results never change.

</details>

<details><summary>Question: A task could be an agent or a fixed workflow. How do you choose?</summary>

**Model answer.** Start with the simplest thing: one call with retrieval and examples. If the steps can be written in advance, use a workflow (chain, route, parallelize), because its cost and exits are known and each step is testable. Use a loop when the next step depends on what the last tool returned and the number of steps cannot be listed, as with coding or open research. OpenAI's criteria are judgment-heavy decisions, rule sets that have become unmanageable, and unstructured data. Then price it: agents cost more and vary, and Anthropic reports 4 times a chat's tokens for an agent and 15 times for several, as its own figures.

**Common weak answer.** "Agents are more powerful, so use an agent." It is weak because it ignores cost, variance and testability, and every added decision multiplies the failure modes.

**Follow-up.** *Per-step success is 0.95 and the task takes 20 steps. How do you raise end-to-end success?* Add checks where errors are costly: a verifier that catches 90% of wrong steps and one retry lifts it from 0.358 to 0.865 in the toy model, and checkpoints cut the cost of a late failure.

</details>

<details><summary>Question: The model returns three tool calls in one response. How do you run them?</summary>

**Model answer.** The API does not dictate the order. Independent reads can run together, which saves time. Calls with side effects or ordering needs run in sequence, in the order the model gave them. Whatever I do, I return exactly one result per call in the next message, with results before any text. If a write fails and I skip the later ones, I still return a result for each skipped call, marked as an error with a reason such as "Not executed: the preceding write failed".

**Common weak answer.** "Run them all in parallel." It is weak because two writes may depend on order, and a failure in the first should stop the second.

**Follow-up.** *What happens if you return only two results?* The transcript is invalid and the API rejects it for tool-use IDs without results.

</details>

## Check yourself

<details><summary>Why can the model not run a tool itself?</summary>The model only produces text. A tool call is a structured request inside that text. Your code reads it, decides whether to run it, runs it, and sends the result back. The provider docs describe this contract directly [AnthropicTools].</details>

<details><summary>In the worked example, every tool result is 1,000 tokens longer. How many more input tokens does the whole run process?</summary>10,000 more. Result 1 is read again by calls 2 to 5 (4 times), result 2 by calls 3 to 5 (3 times), result 3 twice, and result 4 once. That is 1,000 × (4 + 3 + 2 + 1) = 10,000.</details>

<details><summary>With one cache mark per request, the five-call run reads 10,210 tokens from the cache and writes 5,960. At a 1.25 times write price and a 0.1 times read price, what share of the uncached input cost is it?</summary>(5,960 × 1.25 + 10,210 × 0.1) / 16,170 = 8,471 / 16,170 = 52.4%. The writes are not free: pricing them at 1.0 would give 5,960 / 16,170 = 37% for the written tokens alone, which is the wrong reading.</details>

<details><summary>A run ends with `end_turn`. Is the task done?</summary>Not necessarily. `end_turn` says the model stopped writing. It says nothing about whether the answer is right. Success needs a separate check against the task's goal.</details>

<details><summary>A step is right 90% of the time and a task needs 10 independent steps. What is the chance all are right, and what does a checker that catches 90% of wrong steps, followed by one retry that is right 90% of the time, do to it?</summary>$0.9^{10} = 0.349$, about 35%. The per-step rate becomes $0.9 + 0.1 \cdot 0.9 \cdot 0.9 = 0.981$, and ten steps give $0.981^{10} = 0.825$. The model is a toy (independent steps, a checker that never flags a right step), but it shows why long loops need checks or very reliable steps.</details>

## References
