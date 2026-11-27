---
format: 2
course: agent-systems
order: 2
slug: tool-contracts
title: Tool contracts
promise: Define a tool so that bad calls are caught, good calls are traceable, every failure tells the model what to do next, and you can measure whether the tool is any good.
visibility: public
video: false
minutes: 46
objectives:
  - Name the four parts of a tool contract and say who writes each one.
  - Write a JSON Schema for a tool, predict which malformed calls it rejects and which it lets through, and say what strict mode guarantees and what it costs.
  - Explain why a schema-valid call can still be wrong, and where each check belongs.
  - Pair every tool call with exactly one result, and write error results that let the model recover.
  - Design a tool set and its responses for a model caller, and measure whether a tool is good.
prerequisites:
  - agent-loop-state-machine
sources:
  - { id: OpenAITools, title: "OpenAI API: Function calling", url: "https://developers.openai.com/api/docs/guides/function-calling", used_for: "definition fields; call_id; strict mode rules; best practices; parallel calls; result formatting; token cost of definitions" }
  - { id: AnthropicTools, title: "Anthropic: Tool use overview, and its child page How tool use works", url: "https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview.md", used_for: "tool_use and tool_result blocks; strict tool use pointer; missing-parameter behavior; token cost of tool use (child page https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works.md)" }
  - { id: AnthropicHandleCalls, title: "Anthropic: Handle tool calls", url: "https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls.md", used_for: "tool_use_id pairing; ordering rules; is_error; instructive errors; untrusted content warning" }
  - { id: AnthropicParallel, title: "Anthropic: Parallel tool use", url: "https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use.md", used_for: "execution semantics; one result per call; skipped calls" }
  - { id: AnthropicStrict, title: "Anthropic: Strict tool use (opened 25 November 2026)", url: "https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use.md", used_for: "grammar-constrained sampling; guarantees; schema caching for 24 hours; no protected health information in schemas" }
  - { id: AnthropicStructured, title: "Anthropic: Structured outputs, sections JSON Schema limitations, Grammar compilation and caching, Schema complexity limits (opened 25 November 2026)", url: "https://platform.claude.com/docs/en/build-with-claude/structured-outputs.md", used_for: "supported and unsupported schema keywords; first-request compile latency; 20 strict tools, 24 optional parameters, 16 union-typed parameters per request" }
  - { id: GuidedGeneration, title: "Efficient Guided Generation for Large Language Models (Willard and Louf), arXiv 2307.09702v4, 19 August 2023", url: "https://arxiv.org/abs/2307.09702", used_for: "token masks from a finite-state machine; the vocabulary index; Example 1 (a floating-point regular expression)" }
  - { id: OpenAPI, title: "OpenAPI Specification 3.1.1", url: "https://spec.openapis.org/oas/v3.1.1.html", used_for: "Schema Object is a superset of JSON Schema 2020-12; type is not implied; operationId" }
  - { id: PromptCaching, title: "Anthropic: Prompt caching", url: "https://platform.claude.com/docs/en/build-with-claude/prompt-caching.md", used_for: "changing a tool definition invalidates the whole cache" }
  - { id: MCP, title: "Model Context Protocol specification, version 2026-07-28: Tools", url: "https://modelcontextprotocol.io/specification/2026-07-28/server/tools.md", used_for: "tool definition fields; outputSchema; protocol errors versus tool execution errors; handles; name rules; annotations" }
  - { id: WritingTools, title: "Anthropic: Writing effective tools for agents (published 11 September 2025, page last modified 13 October 2026)", url: "https://www.anthropic.com/research/writing-tools-for-agents", used_for: "consolidating tools; namespacing; meaningful identifiers; concise and detailed responses (206 versus 72 tokens); truncation, pagination and the 25,000-token default in Claude Code; evaluating tools with held-out tasks and the metrics to record" }
  - { id: BuildingAgents, title: "Anthropic: Building effective agents (published 19 December 2024, last modified 9 October 2026)", url: "https://www.anthropic.com/research/building-effective-agents", used_for: "agent-computer interface; poka-yoke; the absolute-path example; tool format advice" }
  - { id: CodeExecMCP, title: "Anthropic: Code execution with MCP (published 4 November 2025)", url: "https://www.anthropic.com/research/code-execution-with-mcp", used_for: "tools as a code API; the 150,000 to 2,000 token example; the sandbox cost" }
  - { id: ProgrammaticCalling, title: "Anthropic: Programmatic tool calling (opened 25 November 2026)", url: "https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling.md", used_for: "model-written code calling your tools inside a container; fewer round trips" }
  - { id: MultiAgent, title: "Anthropic: How we built our multi-agent research system (13 June 2025)", url: "https://www.anthropic.com/research/multi-agent-research-system", used_for: "the tool-testing agent that rewrote tool descriptions, with the 40% faster completion Anthropic reports" }
  - { id: OpenAIGuide, title: "OpenAI: A practical guide to building agents (PDF, opened 25 November 2026)", url: "https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf", used_for: "tool overload is about overlap, not only count" }
checked: 2026-11-25
---
## In brief

Think of a library request slip. The slip has boxes to fill in: title, edition (hardcover or paperback), and branch (East or West). A patron writes a slip and hands it over the desk. The librarian checks it before anything else. "Edition: purple" is not an option, so the slip goes back with a note: "Pick hardcover or paperback." If the slip is fine, the librarian fetches the book and clips the slip number to its cover, so the patron knows which request it answers. If the book is out, the librarian writes a note that helps: "Out until Friday. The West branch has a copy."

Three things make this work. The form says exactly what is allowed. The librarian checks every slip, every time. And every answer carries the slip number, so a patron who sent three slips can tell which answer belongs to which.

A tool contract is this form for an AI model. The model fills in a request. Your program checks it, does the work, and sends back an answer tied to the request. When something goes wrong, your program writes a note the model can act on.

Two more ideas ride on top. A good library does not give patrons a hundred tiny forms: it offers a few forms built around what patrons actually want, and answers with the page they need, not the whole shelf. And you can measure a form: count how often patrons fill it in wrong, and how many trips a request takes.

Here is where the analogy breaks. A patron who fills in a slip knows the library. The model does not. It fills the boxes by predicting likely text, so it can write a perfectly formed slip for a branch that does not exist, with full confidence. The check at the desk cannot be skipped just because the slip looks right.

## 1. A tool is four parts

A **tool contract** is the agreement between a text generator and your program about what a tool is, what a call looks like, what comes back, and what happens when something fails. The caller is a model. It can emit any text at all, so the contract has to be checked at run time, on every call, and the checks have to be written down as data. Four parts carry the agreement. If any part is loose, the loop breaks in a way that is hard to see.

The **definition** is sent to the model with every request. It has a name, a description and a **schema**, a machine-readable description of the allowed arguments. OpenAI's function definition has `name`, `description`, `parameters` (a JSON Schema) and `strict` [OpenAITools]. Anthropic's has `name`, `description` and `input_schema` [AnthropicTools]. MCP's has the same, plus an optional `outputSchema` [MCP].

The **call** is what the model writes. It carries an ID, the tool name and the arguments as JSON. OpenAI calls the ID `call_id`. Anthropic calls it `id` in the call and `tool_use_id` in the result [OpenAITools] [AnthropicHandleCalls].

The **result** is what your code sends back. It carries the same ID, the content, and a flag that says whether it failed.

The **error path** is the same message with the flag set and a message the model can read. It is not an exception that crashes your loop.

![[diagram: 02-contract-anatomy | The four parts of a tool contract. The definition travels with every request. The id is copied from the call into the result.]]

Who writes what: you write the definition and the result; the model writes the call; and the error path is yours too, since the model only reads it. That split decides where to look when something breaks. A bad call is the model's output, so it is untrusted input. A bad result or a vague error is your bug.

## 2. The schema is the type system, with its traps

JSON Schema lets you say that an argument is a string, an integer between 1 and 12, one of two words, or required. Both major providers use it. So does MCP, which defaults to the 2020-12 dialect [MCP]. OpenAPI 3.1 defines its Schema Object as "a superset of the JSON Schema Specification Draft 2020-12" [OpenAPI], so a schema written for an HTTP API is already in the format a tool definition wants.

Two details trip people up. First, JSON Schema keywords do not imply a type. A `pattern` only applies to strings, and any other value passes it. OpenAPI says so directly: use `type` to constrain the type [OpenAPI]. Second, `format` is usually advisory. A date string such as `2026-13-45` can pass a validator that does not have format checking turned on. The worked example below shows both.

Converting an API specification into tools looks mechanical, because the schemas line up. An OpenAPI operation has an `operationId` that "tools and libraries MAY use" as an identifier; it must be unique and is case-sensitive [OpenAPI]. Three things need care. MCP tool names should be 1 to 128 characters from letters, digits, underscore, hyphen and dot [MCP], and an `operationId` can contain characters outside that set. Descriptions written for developers say what a field is, not when to use the tool. And a Schema Object can hold keywords a provider's strict mode does not accept (next section). The deeper problem with generating one tool per endpoint is granularity, which Section 8 treats.

## 3. Strict mode: mechanism, guarantee, cost

**Strict mode** moves the shape check into the provider. Both vendors implement it by constraining generation, not by validating afterwards. Anthropic describes **grammar-constrained sampling**: the model's token sampling is restricted so that outputs fit your schema [AnthropicStrict]. OpenAI describes it as built on structured outputs, and requires `additionalProperties: false` on every object and every property listed in `required`, with optional fields allowed `null` through a union. If you send `strict: true` and the schema does not meet the rules, the request is rejected. If you omit `strict`, Responses requests try to normalize the schema and fall back to best-effort calling, and the returned tool shows `strict: false` when that happens [OpenAITools].

**How the constraint works.** A model does not write JSON; it writes one token at a time. At each step it produces a score (a logit) for every token in its vocabulary, and sampling picks one. Guided generation changes one thing: before sampling, it sets the probability of every token that cannot continue a valid output to zero. Willard and Louf frame this as a boolean mask over the vocabulary, and the valid tokens at each step as a function of a finite-state machine that matches the pattern [GuidedGeneration]. Checking every token of a vocabulary of tens of thousands at every step would be slow, so they build an index once, before generation: for each state of the machine, the set of vocabulary tokens that can be read in that state. Then each step is a lookup [GuidedGeneration]. Their Example 1 uses the regular expression `([0-9]*)?\.?[0-9]*` for floating-point numbers and a toy vocabulary of `"A"`, `"."`, `"42"`, `".2"` and `"1"`. In the start state `"A"` is masked, and after `".2"` only `"42"` and `"1"` are allowed [GuidedGeneration].

![[diagram: 02-token-mask | A state machine for a number pattern. In each state the index lists the tokens the model may sample. The letter token is never allowed.]]

The script reproduces that example. It builds the index for the paper's vocabulary, then samples from a "model" whose logits favor the letter `A` as strongly as possible. **The code is mine; the pattern and vocabulary are the paper's.**

```python
import math, random

# A finite-state machine for ([0-9]*)?\.?[0-9]*, the regular expression of Willard and Louf's Example 1.
# State 0 start; 1 digits so far; 2 after the dot; 3 digits after the dot. Every state accepts.
def step(state, ch):
    if ch.isdigit():
        return {0: 1, 1: 1, 2: 3, 3: 3}[state]
    if ch == ".":
        return {0: 2, 1: 2}.get(state)          # a second dot is not allowed
    return None

def walk(state, token):                          # run a whole token through the machine
    for ch in token:
        state = step(state, ch)
        if state is None:
            return None
    return state

VOCAB = ["A", ".", "42", ".2", "1", "<eos>"]    # the paper's toy vocabulary, plus an end token

# The index: for each state, which tokens can be sampled there. Built once, before any generation.
index = {s: [t for t in VOCAB if t == "<eos>" or walk(s, t) is not None] for s in range(4)}
for s, toks in index.items():
    print(f"state {s}: allowed {toks}")

def generate(logits, steps=6, seed=0):
    rng, state, out = random.Random(seed), 0, ""
    for _ in range(steps):
        allowed = index[state]                   # the mask: a lookup, not a scan of the vocabulary
        weights = [math.exp(logits[VOCAB.index(t)]) for t in allowed]
        tok = rng.choices(allowed, weights)[0]
        if tok == "<eos>":
            break
        out, state = out + tok, walk(state, tok)
    return out

# A "model" that loves the letter A. Unconstrained it would never write a number.
logits = [5.0, 0.0, 0.0, 0.0, 0.0, -2.0]
print("model's favorite token:", VOCAB[logits.index(max(logits))])
for seed in range(4):
    out = generate(logits, seed=seed)
    print(f"seed {seed}: {out!r:12} matches the pattern: {walk(0, out) is not None}")
```

```text
state 0: allowed ['.', '42', '.2', '1', '<eos>']
state 1: allowed ['.', '42', '.2', '1', '<eos>']
state 2: allowed ['42', '1', '<eos>']
state 3: allowed ['42', '1', '<eos>']
model's favorite token: A
seed 0: '114242.242' matches the pattern: True
seed 1: '.1142142'   matches the pattern: True
seed 2: '11.4211'    matches the pattern: True
seed 3: '.1421142'   matches the pattern: True
```

State 0 allows `.`, `42`, `.2` and `1` and masks `A`, and state 3 allows only `42` and `1`, as the paper describes. The model's favorite token is `A`, and none of the four samples contains one: every output matches the pattern. A real schema is compiled into a grammar rather than a hand-written machine, and a real vocabulary has tens of thousands of tokens that are pieces of words, but the structure is the same.

**What the guarantee covers.** Anthropic lists the guarantees: the tool input follows the schema, and the tool name is valid [AnthropicStrict]. Before strict mode, a model might send `"2"` where you wanted `2`. With it, `passengers: 2` is always an integer. It removes a class of bugs: wrong types, missing fields, bad enum values.

**What it costs.** Three costs follow from the mechanism, and the first two are documented.

- *Not every keyword is supported*, because a keyword has to compile into the grammar. As of 25 November 2026, Anthropic's supported subset excludes recursive schemas, `oneOf` and `not`, numerical constraints such as `minimum` and `maximum`, string length limits, and `additionalProperties` set to anything but `false`; a pattern may not use backreferences or lookahead [AnthropicStructured]. Notice what that does to the range check `party_size` from 1 to 12 in the worked example: under strict mode on that provider, the range stays in your validator. OpenAI says only that not every JSON Schema feature is supported in strict mode [OpenAITools]. I infer the reason (the keyword must become a grammar) from the mechanism and do not find it stated in these pages.
- *The first request with a new schema is slower*, because the grammar compiles. Compiled grammars are cached for 24 hours from last use [AnthropicStructured]. The API also limits complexity: at most 20 strict tools per request, 24 optional parameters and 16 parameters with union types in total, with a compile timeout of 180 seconds [AnthropicStructured]. Optional fields written as unions with `null` count against the last limit.
- *Schemas become data a provider stores.* Because of the cache, Anthropic says to keep protected health information out of property names, enum values, constants and patterns [AnthropicStrict]. Keep real user data out of schemas.

The guarantee is about shape. The next section is about what shape cannot tell you. I found no measurement in the sources I opened of whether grammar-constrained tool calls change the model's accuracy on the content of arguments, as opposed to their shape. That is open. Do not assume the guarantee comes free.

## 4. Valid is not correct

A schema checks shape. It cannot know that restaurant `r_9999` does not exist, or that a date is in the past. Those checks belong in your code, after the schema check and before the side effect.

The model can also fill a required field with a guess. Anthropic's documentation shows a model filling `location: "New York, NY"` and `unit: "fahrenheit"` when the user said only "What's the weather?", and says this is "not guaranteed" either way, more likely for ambiguous prompts and less capable models [AnthropicTools]. A schema-valid invented value is the hardest kind of bad call to catch, because every automated check passes.

Three defenses exist. Make the tool echo its interpretation back to the user before acting. Give the schema a way to say "unknown" so the model has an honest exit. Or check that the value traces back to something the user said. Which works best is, as far as the sources opened here show, not measured. If a wrong guess is costly, make the tool confirm it. And do not make the model supply values your code already knows, such as an order ID from earlier in the conversation: OpenAI advises passing known values from code [OpenAITools]. Every argument the model fills is a place it can be wrong.

![[diagram: 02-validation-layers | Nine example calls pass through three checks. Six are rejected by the schema, two by business rules, one runs.]]

## 5. IDs, pairing and ordering

A turn can contain several calls. Each result must say which call it answers. Anthropic's rule is one `tool_result` for every `tool_use`, matched by `tool_use_id`, all together in the next user message, with the results first [AnthropicHandleCalls] [AnthropicParallel]. OpenAI's flow does the same with `call_id` and a `function_call_output` item [OpenAITools]. The documentation does not prescribe the order in which you run the calls; you may run them concurrently or in sequence [AnthropicParallel].

![[diagram: 02-call-result-pairing | Three calls finish in a different order from the one they were sent in. The ids keep the pairs straight.]]

If you skip a call, still return a result for it, marked as an error, with a short reason [AnthropicParallel]. An unanswered call makes the whole history invalid (Lecture 01 has the loop that keeps this true).

The ordering rules cause real 400 errors. Result blocks must immediately follow the call message, with no message in between. In the user message, the `tool_result` blocks must come first and any text after them; text before a result makes the request fail [AnthropicHandleCalls]. Text after results can also teach the model to end its turn early, which Lecture 01 covers. To stop parallel calls, OpenAI has `parallel_tool_calls: false`, which guarantees zero or one call per turn, and Anthropic has `disable_parallel_tool_use` on `tool_choice` [OpenAITools] [AnthropicTools]. Use them when your tools have ordering dependencies you do not want to manage.

The ID pairs messages, and other parts of the transcript are required with it. OpenAI's reasoning models need the reasoning items that came with a call to be passed back with its output [OpenAITools]. A clean `tool_use_id` is necessary but is not the whole contract.

## 6. Errors are for the model: two channels

When a tool fails, the model reads the message and decides what to do. Anthropic says to set `is_error` and to write messages that say what went wrong and what to try next. Its example is "Rate limit exceeded. Retry after 60 seconds." instead of "failed" [AnthropicHandleCalls]. Anthropic's tools guide says the same about validation errors: communicate specific, actionable improvements rather than opaque error codes or tracebacks [WritingTools].

MCP draws the line between two channels. A malformed request or an unknown tool is a protocol error, returned as a JSON-RPC error. A bad argument value, an API failure or a business-rule failure is a tool execution error, returned in the result with `isError: true`, because the model can often fix it [MCP]. MCP lists input validation errors, such as a date in the wrong format, as execution errors that the model can use to self-correct, and also says servers must validate all tool inputs [MCP]. So validation failures are both mandatory and recoverable, and they belong in the result, not in a protocol error. Some implementations still throw them as protocol errors, and the model never sees the message. When a model keeps repeating the same bad call, check which channel your errors use.

## 7. Results: shapes, size and design

The result side is looser than the call side.

- OpenAI says the output "should typically be a string," with the format up to you: JSON, error codes or plain text. For images and files you can pass an array of objects. If a function has no return value, return a string such as "success" [OpenAITools].
- Anthropic's `content` is a string or a list of blocks of type text, image, document or search result. It may be omitted. `is_error` marks failure [AnthropicHandleCalls].
- MCP returns `content` blocks, an optional `structuredContent` value, and `isError`. If a tool has an `outputSchema`, servers must return structured content that conforms, and clients should validate it. For backward compatibility a tool that returns structured content should also return the JSON serialized in a text block [MCP].

So you have three styles: a string you format yourself, a block list, and typed structured content. Which text format serves the model best (XML, JSON, Markdown) varies by task and agent, and Anthropic says to choose it by measuring on your own evaluation [WritingTools]. MCP's rule gives your own code the typed data and the model the text.

**Shape the response for the model's context.** The result is appended to the transcript and read again by every later call (Lecture 01 has the arithmetic), so size and content matter more than format. Anthropic's tools guide recommends five moves [WritingTools]:

- return high-signal fields and drop low-level identifiers such as `uuid`, `256px_image_url` and `mime_type` that the model cannot use;
- resolve opaque identifiers to meaningful names, or at least to a 0-indexed scheme, which Anthropic reports significantly improves precision in retrieval tasks by reducing hallucinations;
- offer a `response_format` parameter with `concise` and `detailed` values, so the model asks for IDs only when a later call needs them (Anthropic's Slack example: 206 tokens detailed, 72 concise, about a third);
- paginate, select ranges, filter or truncate, with sensible defaults (Claude Code restricts tool responses to 25,000 tokens by default);
- when you truncate, say so and steer: tell the model to make narrower queries instead of one broad one.

The script below applies all five to an invented issue tracker. **The data and the rule of four characters per token are mine; the technique is Anthropic's.**

```python
import json, uuid, random

rng = random.Random(7)
USERS = {f"u{i}": {"id": str(uuid.UUID(int=rng.getrandbits(128))), "name": n}
         for i, n in enumerate(["Jane Park", "Omar Haddad", "Li Wei", "Sofia Rossi", "Tomas Novak"])}
ISSUES = [{"id": str(uuid.UUID(int=rng.getrandbits(128))), "number": 100 + i,
           "title": f"Timeout in job {i} after {30 + i} s", "state": "open" if i % 3 else "closed",
           "author": list(USERS.values())[i % 5], "created_at": f"2026-10-{1 + i % 28:02d}T09:{i % 60:02d}:00Z",
           "labels": ["bug", "timeout"], "body": "Steps to reproduce: " + "x" * (150 + 4 * i),
           "comments_url": f"https://tracker.example/api/issues/{100 + i}/comments"} for i in range(60)]

def tokens(text): return len(text) // 4                         # my rough rule: 4 characters per token

def search_issues(query, response_format="concise", limit=10, cursor=0, max_tokens=500):
    hits = [i for i in ISSUES if query.lower() in i["title"].lower()]
    page = hits[cursor:cursor + limit]
    if response_format == "concise":                            # what the model needs to choose its next step
        rows = [f"#{i['number']} [{i['state']}] {i['title']} (by {i['author']['name']})" for i in page]
    else:                                                       # ids and metadata for follow-up calls
        rows = [json.dumps(i) for i in page]
    out, used = [], 0
    for r in rows:
        if used + tokens(r) > max_tokens:
            out.append(f"[Truncated at {len(out)} of {len(page)} rows to stay under {max_tokens} tokens. "
                       f"Narrow the query, lower limit, or call again with cursor={cursor + len(out)}.]")
            break
        out.append(r); used += tokens(r)
    else:
        if cursor + limit < len(hits):
            out.append(f"[{len(hits) - cursor - limit} more results. Call again with cursor={cursor + limit}.]")
    return "\n".join(out)

if __name__ == "__main__":
    for fmt in ("concise", "detailed"):
        r = search_issues("timeout", fmt, limit=10, max_tokens=10_000)
        print(f"{fmt:9} 10 rows: ~{tokens(r):>5} tokens")
    lines = search_issues("timeout", "detailed", limit=10).splitlines()
    print(f"detailed, cap 500 tokens: {len(lines) - 1} rows, then the message:")
    print(lines[-1])
    print("concise, first page:")
    print(search_issues("timeout", limit=3))
```

```text
concise   10 rows: ~  152 tokens
detailed  10 rows: ~ 1347 tokens
detailed, cap 500 tokens: 3 rows, then the message:
[Truncated at 3 of 10 rows to stay under 500 tokens. Narrow the query, lower limit, or call again with cursor=3.]
concise, first page:
#100 [closed] Timeout in job 0 after 30 s (by Jane Park)
#101 [open] Timeout in job 1 after 31 s (by Omar Haddad)
#102 [open] Timeout in job 2 after 32 s (by Li Wei)
[57 more results. Call again with cursor=3.]
```

![[diagram: 02-response-size | The same ten search hits in three shapes. The detailed form is almost nine times the concise form, and a cap cuts it off with a message that tells the model what to do.]]

Ten hits in the concise format cost about 152 tokens and in the detailed format about 1,347, nearly nine times, because the detailed rows carry two UUIDs, a timestamp and a body. At a cap of 500 tokens the detailed response stops after three rows and says how to continue. That ratio is larger than Anthropic's third because my records are padded with a body field; yours will differ, and the point is to measure it.

**Results are untrusted input.** Anthropic's documentation warns that tool results often carry content from outside your control, such as web pages, inbound email and uploads, and that attackers can embed instructions in them. Its advice is to keep untrusted content inside `tool_result` blocks, not in system prompts or plain user text [AnthropicHandleCalls]. A well-formed result is not a safe one. Lecture 07 owns this attack.

## 8. Designing tools for the caller

A tool is a contract between a deterministic system and a non-deterministic caller, and Anthropic says to design tools for agents rather than to write them the way you would write functions and APIs for developers [WritingTools]. The design questions come before the schema.

**Granularity: build for the task, not for the endpoint.** A common error, in Anthropic's observation, is tools that merely wrap existing API endpoints. Agents have limited context while computer memory is cheap: a tool that returns all contacts makes the model read them one by one, where a `search_contacts` tool does not. Anthropic's examples of consolidation: `schedule_event` instead of `list_users`, `list_events` and `create_event`; `search_logs`, returning relevant lines with some context, instead of `read_logs`; `get_customer_context` instead of three separate lookups [WritingTools]. The advice is to build a few thoughtful tools for high-impact workflows that match your evaluation tasks, and to give each a clear, distinct purpose [WritingTools]. This is the counterweight to the OpenAPI conversion above: one tool per endpoint is often the wrong grain. A consolidated tool also saves model calls, so it saves the quadratic cost of Lecture 01. A generic `http_request` or `sql` tool is also the widest possible grant of power, which Lectures 07 to 09 show is the first thing to narrow.

**Names and parameters.** Namespacing groups related tools under common prefixes, by service (`asana_search`, `jira_search`) or resource (`asana_projects_search`); Anthropic found that prefix versus suffix naming has non-trivial effects on its tool-use evaluations, varying by model, and says to choose by your own evaluation [WritingTools]. Name parameters without ambiguity: `user_id`, not `user` [WritingTools]. Enums make invalid states impossible: OpenAI's example is that `toggle_light(on, off)` allows both to be true [OpenAITools].

**Poka-yoke: change the arguments so mistakes are harder.** Anthropic's example from its SWE-bench agent: the model made mistakes with relative file paths after the agent moved out of the root directory, so the tool was changed to require absolute paths, "and we found that the model used this method flawlessly". It reports spending more time optimizing tools than the overall prompt [BuildingAgents]. Its format advice is similar: a diff needs a line count before the code, and code inside JSON needs escaping, so prefer formats close to what the model has seen in text and with no overhead the model must track [BuildingAgents].

**Descriptions are prompts.** A tool description is not documentation. It is text the model reads, and it steers when and how the tool is called. OpenAI's advice, "pass the intern test", asks whether a person could use the function from what you wrote [OpenAITools]; Anthropic says to describe a tool as to a new hire, making implicit context explicit [WritingTools]. Small changes matter: when Anthropic launched its web search tool it found the model appending `2025` to queries and fixed it in the description [WritingTools]. Because a server controls its own descriptions, they are also an attack surface (Lectures 03 and 07).

**The count is not the whole story.** OpenAI suggests fewer than 20 tools at the start of a turn as a soft guideline, and its practical guide says the issue "isn't solely the number of tools, but their similarity or overlap": some systems manage more than 15 distinct tools while others struggle with fewer than 10 overlapping ones [OpenAITools] [OpenAIGuide]. So read "fewer than 20" as a prompt to check for overlap, not a rule. Definitions cost tokens too: OpenAI says they are injected into the model's context and billed as input tokens [OpenAITools].

## 9. Many tools

Every definition is sent with every request, so a large tool set has a running cost and an accuracy cost. The vendors offer the same remedy under different names. OpenAI lets you group tools in namespaces such as `crm` or `billing`, and mark some tools `defer_loading` so they are loaded only when the model asks; its `tool_search` tool lets the model search for relevant tools and add them to its context, and as of November 2026 the page says only `gpt-5.4` and later models support it [OpenAITools]. Anthropic lists a tool search tool for "thousands of tools", discovered and loaded on demand [AnthropicTools].

MCP clients face the problem from the other side. A host connected to several servers may meet two tools with the same name, such as two servers that each expose `search`. Tool names are unique only within one server, so aggregating clients should disambiguate, for example by prefixing the server's identifier, and should not rely on the server's self-reported name [MCP].

The design rule is the same in each case: the model should see the few tools that matter for this step, and everything else should be one search away.

**Code as the tool interface.** A third remedy changes the interface. Present the tools as a code API (a file per tool, in a directory the model can list), and let the model write code that calls them inside a sandbox. Anthropic's post describes two savings. Definitions load on demand: in its example, the token use falls from 150,000 to 2,000, which it calls a saving of 98.7%. And intermediate results stay in the sandbox, where code filters them: fetching a 10,000-row spreadsheet and logging five rows shows the model five rows [CodeExecMCP]. Anthropic's programmatic tool calling is the same idea as an API feature: model-written code calls your tools in a code execution container, without a model round trip per call, and filters data before it reaches the context [ProgrammaticCalling]. The figure is one example of a vendor, not a benchmark. The cost is real, and the post says so: agent-written code needs a secure execution environment, resource limits and monitoring, which direct tool calls avoid [CodeExecMCP] (Lecture 08 covers sandboxes).

## 10. A registry that enforces the contract

The registry below does the work in the right order. It checks the schema at registration, so a broken schema fails at startup instead of at the first call. It validates arguments with format checking on, runs the tool under a timeout, validates the output if there is an output schema, and always returns one result per call. Definitions are sorted, so the same tool set always produces the same bytes, and a provider's prompt cache stays valid across requests (Lecture 01).

```python
import json
from concurrent.futures import ThreadPoolExecutor, TimeoutError as Timeout
from jsonschema import Draft202012Validator, FormatChecker

class Registry:
    def __init__(self): self.tools = {}
    def register(self, name, description, input_schema, fn, output_schema=None, timeout=5.0):
        Draft202012Validator.check_schema(input_schema)          # a broken schema fails at startup
        self.tools[name] = dict(description=description, input_schema=input_schema,
                                fn=fn, output_schema=output_schema, timeout=timeout)
    def definitions(self):                                       # sorted: same tools, same bytes, same cache prefix
        return [{"name": n, "description": t["description"], "input_schema": t["input_schema"]}
                for n, t in sorted(self.tools.items())]

    def run_one(self, call):
        err = lambda msg: {"type": "tool_result", "tool_use_id": call["id"],
                           "is_error": True, "content": msg}
        tool = self.tools.get(call["name"])
        if tool is None:
            return err(f"Unknown tool {call['name']!r}. Available: {', '.join(sorted(self.tools))}.")
        v = Draft202012Validator(tool["input_schema"], format_checker=FormatChecker())
        bad = sorted(v.iter_errors(call["input"]), key=lambda e: list(e.path))
        if bad:
            e = bad[0]
            return err(f"Invalid argument at {'.'.join(map(str, e.path)) or '(root)'}: {e.message}")
        pool = ThreadPoolExecutor(1)
        try:
            out = pool.submit(tool["fn"], **call["input"]).result(timeout=tool["timeout"])
        except Timeout:
            return err(f"{call['name']} timed out after {tool['timeout']} s. Try again or ask the user.")
        except Exception as e:
            return err(f"{type(e).__name__}: {e}")
        finally:
            pool.shutdown(wait=False)                            # does NOT stop the running thread
        if tool["output_schema"] and not Draft202012Validator(tool["output_schema"]).is_valid(out):
            return err("The tool returned data that does not match its output schema.")
        return {"type": "tool_result", "tool_use_id": call["id"], "is_error": False,
                "content": json.dumps(out)}

    def run_all(self, calls):
        return [self.run_one(c) for c in calls]
```

Five calls through it, with a demo script:

```python
import time
from l02_registry import Registry

reg = Registry()
reg.register("add", "Add two integers.",
             {"type": "object", "properties": {"a": {"type": "integer"}, "b": {"type": "integer"}},
              "required": ["a", "b"], "additionalProperties": False},
             lambda a, b: {"sum": a + b},
             output_schema={"type": "object", "properties": {"sum": {"type": "integer"}}, "required": ["sum"]})
reg.register("slow", "Sleeps for two seconds.", {"type": "object", "additionalProperties": False},
             lambda: time.sleep(2), timeout=0.2)
reg.register("wrong_shape", "Returns a string where an object is promised.",
             {"type": "object", "additionalProperties": False}, lambda: "oops",
             output_schema={"type": "object"})

calls = [{"id": "c1", "name": "add", "input": {"a": 2, "b": 3}},
         {"id": "c2", "name": "add", "input": {"a": "2", "b": 3}},
         {"id": "c3", "name": "nope", "input": {}},
         {"id": "c4", "name": "slow", "input": {}},
         {"id": "c5", "name": "wrong_shape", "input": {}}]
t0 = time.perf_counter()
for c in calls:
    t = time.perf_counter()
    r = reg.run_one(c)
    print(f"{c['id']} error={r['is_error']!s:5} {r['content']}" + (f"   [{time.perf_counter() - t:.1f} s]" if c["name"] == "slow" else ""))
print("one result per call:", [r["tool_use_id"] for r in reg.run_all(calls[:3])] == ["c1", "c2", "c3"])
print("definitions sorted:", [d["name"] for d in reg.definitions()])
```

```text
c1 error=False {"sum": 5}
c2 error=True  Invalid argument at a: '2' is not of type 'integer'
c3 error=True  Unknown tool 'nope'. Available: add, slow, wrong_shape.
c4 error=True  slow timed out after 0.2 s. Try again or ask the user.   [0.2 s]
c5 error=True  The tool returned data that does not match its output schema.
one result per call: True
definitions sorted: ['add', 'slow', 'wrong_shape']
```

A valid `add(2, 3)` returns `{"sum": 5}`. A string where an integer belongs returns a message with the path and the rule. An unknown tool returns the list of tools that exist. A tool that sleeps for 2 seconds under a 0.2 second timeout returns a timeout error after 0.2 seconds, and a tool that returns the wrong shape produces the output-schema error. Every call got exactly one result.

**Timeouts do not cancel.** A Python thread cannot be stopped from outside. The timeout returns an error result, but the sleeping function keeps running (the script took about two seconds to exit for that reason). My first version waited for the thread inside a `with` block and took 2.3 seconds to return a 0.2 second timeout. If the tool had a side effect, it still happens, and the model now believes it failed. Real isolation needs a process you can kill, or a tool that accepts a cancellation signal. The thread-pool timeout is the part people copy, so do not copy it for tools with side effects.

**What the registry leaves out, on purpose.** It runs calls one at a time, so you choose which tools run in parallel (Lecture 01 has a batch runner). It does not retry, because a retry is safe only for tools you know are idempotent. It does not cap result size: Section 7 shows how. And it does not log: write one line per call with the tool name, a hash of the arguments, the outcome and the duration.

**Idempotency belongs to the operation, not the ID.** Call IDs are minted per call. If a tool times out and the model asks again, the second call has a new ID, so a key built from the call ID will not stop a duplicate. Build the key from the operation: tool name plus a canonical form of the arguments, or an ID you hand the model earlier. This is design advice; the provider documents do not promise it. Lecture 10 owns the full treatment of idempotency keys.

**Stateful tools.** MCP is stateless at the protocol level in this revision. A tool that needs state across calls returns an explicit handle and takes it as an argument later, and the model carries it forward (Lecture 03).

## 11. Testing contracts and measuring tools

Two different questions need two different tests.

**Is the contract enforced?** Most of this lecture turns into a test file. Keep a table of malformed calls, like the nine in the worked example, and run it on every change to a schema or a handler. Cover each failure channel once: wrong type, missing field, extra field, bad enum value, out-of-range number, bad format, a business-rule failure, an unknown tool, a timeout, and a result with the wrong shape. For each case assert two things: the loop does not crash, and the result tells the model what to do next. Add the pairing check: for every turn, every call ID appears exactly once in the results. This finds contract bugs in minutes.

**Is the tool good?** A contract test does not tell you whether the model picks the right tool or fills arguments well. That needs an evaluation, and Anthropic's tools guide describes one [WritingTools]:

1. Generate realistic tasks from real uses, with real data, often needing several tool calls. Weak tasks are single lookups (`Schedule a meeting with jane@acme.corp next week`); strong ones need several tools and judgment.
2. Pair each task with a verifiable outcome: an exact comparison, or a model grader. Avoid verifiers so strict that they reject correct answers over formatting.
3. Run each task in a simple loop (Lecture 01) with only your tools, programmatically.
4. Record more than accuracy: runtime of each call and task, number of tool calls, total tokens, and tool errors.
5. Read the transcripts, not only the scores. Many redundant calls suggest your pagination or token limits need resizing; many invalid-parameter errors suggest unclear descriptions or missing examples. What the agent omits in its own feedback can matter more than what it says.
6. Keep a held-out set. Anthropic reports that held-out tasks showed gains beyond its expert-written tools, and used them to avoid overfitting to its training tasks [WritingTools].

The script computes the five metrics for two versions of a description on eight held-out tasks. **The records are invented to show the computation; they are not measurements.**

```python
# INVENTED records, for showing the metrics only. Each is one run of one held-out task:
# (task id, outcome verified true?, tool of the first call, calls made, invalid-argument errors, response tokens seen)
EXPECT = {"t1": "search_issues", "t2": "get_issue", "t3": "search_issues", "t4": "create_issue",
          "t5": "search_issues", "t6": "get_issue", "t7": "search_issues", "t8": "create_issue"}
RUNS = {
 "description v1": [("t1", True, "search_issues", 3, 0, 4100), ("t2", True, "get_issue", 2, 0, 1800),
                    ("t3", False, "get_issue", 7, 2, 9800), ("t4", True, "create_issue", 2, 1, 900),
                    ("t5", True, "search_issues", 4, 0, 5200), ("t6", False, "search_issues", 6, 1, 7700),
                    ("t7", True, "search_issues", 5, 0, 6100), ("t8", False, "create_issue", 4, 3, 1500)],
 "description v2": [("t1", True, "search_issues", 3, 0, 3900), ("t2", True, "get_issue", 2, 0, 1700),
                    ("t3", True, "search_issues", 4, 0, 4300), ("t4", True, "create_issue", 2, 0, 800),
                    ("t5", True, "search_issues", 4, 0, 4800), ("t6", True, "get_issue", 2, 0, 1900),
                    ("t7", True, "search_issues", 4, 0, 5200), ("t8", False, "create_issue", 3, 1, 1300)],
}

def metrics(runs):
    n = len(runs)
    calls = sum(r[3] for r in runs)
    return {"task success": sum(r[1] for r in runs) / n,
            "first call right tool": sum(EXPECT[r[0]] == r[2] for r in runs) / n,
            "invalid-argument rate": sum(r[4] for r in runs) / calls,
            "calls per task": calls / n,
            "tokens per task": sum(r[5] for r in runs) / n}

rows = {name: metrics(runs) for name, runs in RUNS.items()}
print(f"{'metric':24}" + "".join(f"{name:>16}" for name in rows))
for m in next(iter(rows.values())):
    vals = [rows[name][m] for name in rows]
    fmt = (lambda v: f"{v:.0%}") if m in ("task success", "first call right tool", "invalid-argument rate") else (lambda v: f"{v:,.1f}")
    print(f"{m:24}" + "".join(f"{fmt(v):>16}" for v in vals))
```

```text
metric                    description v1  description v2
task success                         62%             88%
first call right tool                75%            100%
invalid-argument rate                21%              4%
calls per task                       4.1             3.0
tokens per task                  4,637.5         2,987.5
```

On these invented runs, version 2 raises task success from 62% to 88%, the share of first calls to the right tool from 75% to 100%, and cuts invalid arguments from 21% to 4% of calls, calls per task from 4.1 to 3.0, and tokens from 4,638 to 2,988. Eight tasks cannot support such a claim: one task is 12.5 points. Lecture 06 covers how many tasks you need and how to compare two versions. Anthropic's report on its own research system is the kind of claim to treat the same way: a tool-testing agent rewrote tool descriptions after trying a flawed tool dozens of times, and later agents using the new descriptions finished 40% faster [MultiAgent]. That is the vendor's figure on its own system.

**Versioning a tool contract.** The sources I opened give no rule for versioning, so this is my advice. Additive changes are safe for the model: a new optional parameter with a default, a new field in the result. Treat renaming a field, changing a type, or changing what a tool means as breaking, and give a breaking change a new tool name rather than editing the old one. Every change to a definition, including descriptions, invalidates the prompt cache for that provider: Anthropic's caching documentation says that changing a tool definition, including names, descriptions and parameters, invalidates the entire cache [PromptCaching]. A tool list that changes mid-run is not just a contract change. It is a cost event.

## Worked example

The tool is `reserve_table`. Its schema requires four fields and forbids extras:

| Field | Rule |
|---|---|
| `restaurant_id` | string matching `^r_[0-9]{4}$` |
| `party_size` | integer from 1 to 12 |
| `date` | string with format `date` |
| `seating` | one of `indoor`, `patio` |

The script runs nine calls through a JSON Schema 2020-12 validator with format checking on, then through the business rules. Today's date in the test is 2026-11-23. Known restaurants are `r_0042` and `r_0100`. It then runs the pairing check on three calls, `toolu_a`, `toolu_b` and `toolu_c`.

```python
import datetime
from jsonschema import Draft202012Validator, FormatChecker

SCHEMA = {"type": "object", "additionalProperties": False,
          "required": ["restaurant_id", "party_size", "date", "seating"],
          "properties": {"restaurant_id": {"type": "string", "pattern": "^r_[0-9]{4}$"},
                         "party_size": {"type": "integer", "minimum": 1, "maximum": 12},
                         "date": {"type": "string", "format": "date"},
                         "seating": {"enum": ["indoor", "patio"]}}}
TODAY, KNOWN = datetime.date(2026, 11, 23), {"r_0042", "r_0100"}
good = {"restaurant_id": "r_0042", "party_size": 4, "date": "2026-12-05", "seating": "patio"}
cases = [("valid call", good), ("party_size as string", {**good, "party_size": "4"}),
         ("seating missing", {k: v for k, v in good.items() if k != "seating"}),
         ("extra field notes", {**good, "notes": "window"}), ("seating outside", {**good, "seating": "outside"}),
         ("party_size 40", {**good, "party_size": 40}), ("date 2026-13-45", {**good, "date": "2026-13-45"}),
         ("date 2020-01-01", {**good, "date": "2020-01-01"}), ("restaurant r_9999", {**good, "restaurant_id": "r_9999"})]

def business_rules(args):
    if datetime.date.fromisoformat(args["date"]) <= TODAY: return "not in the future"
    if args["restaurant_id"] not in KNOWN: return f"No restaurant {args['restaurant_id']}"

def check(schema, args, formats=True):
    v = Draft202012Validator(schema, format_checker=FormatChecker() if formats else None)
    errs = sorted(v.iter_errors(args), key=lambda e: list(e.path))
    return errs[0].message if errs else None

tally = {"schema": 0, "rules": 0, "runs": 0}
for i, (name, args) in enumerate(cases, 1):
    m = check(SCHEMA, args)
    r = None if m else business_rules(args)
    layer = "schema" if m else "rules" if r else "runs"
    tally[layer] += 1
    print(f"{i} {name:22} {layer:6} {m or r or 'executes, confirmation returned'}")
print(tally)
print("format checking off, date 2026-13-45:", check(SCHEMA, cases[6][1], formats=False))
print("pattern without type, value 42:", check({"pattern": "^r_[0-9]{4}$"}, 42))

# The pairing check: every call id answered exactly once.
def pairing(call_ids, result_ids):
    problems = [f"missing result for {c}" for c in call_ids if c not in result_ids]
    problems += [f"duplicate result for {r}" for r in set(result_ids) if result_ids.count(r) > 1]
    problems += [f"unknown id {r}" for r in result_ids if r not in call_ids]
    return problems or "ok"
ids = ["toolu_a", "toolu_b", "toolu_c"]
for label, got in [("finish order b, c, a", ["toolu_b", "toolu_c", "toolu_a"]), ("only a and b", ["toolu_a", "toolu_b"]),
                   ("c answered as an error", ["toolu_a", "toolu_b", "toolu_c"]), ("duplicate a", ["toolu_a", "toolu_a", "toolu_b", "toolu_c"]),
                   ("stale toolu_x", ["toolu_a", "toolu_b", "toolu_x"])]:
    print(f"{label:24} {pairing(ids, got)}")
```

```text
1 valid call             runs   executes, confirmation returned
2 party_size as string   schema '4' is not of type 'integer'
3 seating missing        schema 'seating' is a required property
4 extra field notes      schema Additional properties are not allowed ('notes' was unexpected)
5 seating outside        schema 'outside' is not one of ['indoor', 'patio']
6 party_size 40          schema 40 is greater than the maximum of 12
7 date 2026-13-45        schema '2026-13-45' is not a 'date'
8 date 2020-01-01        rules  not in the future
9 restaurant r_9999      rules  No restaurant r_9999
{'schema': 6, 'rules': 2, 'runs': 1}
format checking off, date 2026-13-45: None
pattern without type, value 42: None
finish order b, c, a     ok
only a and b             ['missing result for toolu_c']
c answered as an error   ok
duplicate a              ['duplicate result for toolu_a']
stale toolu_x            ['missing result for toolu_c', 'unknown id toolu_x']
```

Count them. The schema rejects 6 of 9. The business rules reject 2 more. One call runs. Case 7 shows the `format` trap: with format checking off, the same validator accepts `2026-13-45`, and the bad date would reach the tool code. Remove `type` from a `pattern` rule and the value `42` passes it as well. (On a provider whose strict mode drops `minimum` and `maximum`, case 6 would not be stopped by the grammar, and the validator above is what stops it.)

The pairing check: tools finish in the order b, c, a. A returned list in that order passes, because every ID appears once. A list with only `a` and `b` fails with "missing result for toolu_c". A list with `toolu_c` answered as an error passes. A duplicate `a` fails. A stale `toolu_x` fails twice: unknown ID, and `c` missing.

## Limits and open questions

**Established, claimed, open.** Established by the documentation, and testable against the live APIs: the field names, the pairing and ordering rules, the error channels, what strict mode promises and which keywords one provider's strict mode rejects as of 25 November 2026. These change slowly, though the names are vendor-specific. Claimed but not measured in the sources opened here: that instructive error messages improve recovery, that fewer than 20 tools is a good threshold, that clear descriptions reduce wrong calls, that concise formats beat detailed ones on accuracy rather than only on tokens, and that namespacing by prefix or suffix helps (Anthropic says the effect varies). These are advice from the vendors, and they fit experience. Anthropic's own numbers (206 and 72 tokens, 150,000 and 2,000 tokens, the 40% faster completion) are one company's examples on its own systems. Open: whether grammar-constrained decoding changes accuracy on argument content, how best to version a contract, and what grain of tools is best for a given task, which only an evaluation answers.

**What strict mode does not do.** It does not remove the guess (Section 4), it does not check business rules, and on one provider it drops numeric and length constraints from the schema you send. Some of your validation moves from the schema into code. Keep both layers and test both.

**Timeouts that do not cancel.** The registry's timeout returns control, not safety. For a tool with a side effect you need a killable process or a cancellable call, and an idempotent operation so that a retry is harmless.

**Code as the tool interface trades one problem for another.** It removes tokens and a model round trip per call, and adds a sandbox to build, secure and monitor. The numbers come from the vendor's own example.

**What this lecture did not check.** No provider API was called. The strict-mode and keyword lists are quoted from the pages as opened on 25 November 2026. The behavior of the OpenAI strict mode on specific keywords was not tested. The mask demo uses a hand-written machine, not a real schema compiler.

## In practice

**A tool-design review checklist.** For each tool: one clear purpose, and a consolidated workflow if the model would always call three tools in a row; unambiguous parameter names; enums for closed sets; values your code already knows passed by code, not by the model; absolute paths and other poka-yoke arguments; a description that passes the intern test and says when not to use the tool; a result with only the fields the next step needs.

**Response-size defaults.** Set a default cap on every tool response, pagination for lists, and a `concise` format as the default. Make the truncation message say what to do next. Claude Code's 25,000-token cap is one example of a default, not a recommendation for your tool [WritingTools].

**Per-tool metrics.** Track the error rate by kind (invalid argument, execution, timeout), the invalid-argument rate, the mean response tokens and the calls per task. A tool with a high invalid-argument rate has a description problem; one with many calls per task is a candidate for consolidation or a better filter. Run your held-out tool evaluation on every description change, because a description is part of the prompt.

**In code review, look for:** a validator without format checking turned on; `pattern` or `minimum` without `type`; a thread-pool timeout around a side effect; errors thrown out of the loop instead of returned as results; tool results that return a whole record; a tool generated one-to-one from an API endpoint; a changed tool definition in the middle of a run; and a registry that does not sort its definitions.

**A real example.** A support agent with `list_orders`, `get_order`, `list_refunds` and `create_refund` makes four calls to answer "refund order 41". A `get_order_context` tool that returns the order, its refunds and the refund policy in a concise format makes it one, and the `create_refund` call keeps its own idempotency key and business rules.

## Explain it back

<details><summary>Prompt: Explain to a colleague what a tool contract is and which part of it each side writes.</summary>

A good explanation covers:

- The four parts: definition, call, result tied by an ID, and the error path.
- You write the definition, the result and the errors; the model writes only the call.
- Because the caller is a model, the call is untrusted input and is checked on every call.
- The IDs are what let results pair with calls when several come back in one turn.
- A skipped call still gets an error result, or the history is invalid.

</details>

<details><summary>Prompt: Explain how strict mode works and why some JSON Schema keywords are not supported.</summary>

A good explanation covers:

- The model scores every token of its vocabulary at each step, and guided generation sets the invalid ones to zero before sampling.
- A finite-state machine tracks where the output is in the pattern, and an index lists the allowed tokens for each state, so each step is a lookup.
- The result is a guarantee of shape: types, required fields, enum values, a valid tool name.
- The cost: not every keyword can compile into the grammar (on one provider, no `minimum` or `maximum`), the first request compiles, and schemas are cached by the provider.
- It does not check business rules or stop an invented value.

</details>

<details><summary>Prompt: A tool returns 200 KB. Explain what you do and why it matters for cost.</summary>

A good explanation covers:

- The result is appended to the transcript and read again by every later call.
- Return high-signal fields, resolve identifiers to names, offer concise and detailed formats.
- Paginate, filter, and cap with a default, and say in the truncation message what to try instead.
- Claude Code's 25,000-token default is an example, and Anthropic's 206 versus 72 tokens is one vendor's example of the ratio.
- Measure tokens per task, since the best format varies by task.

</details>

<details><summary>Prompt: A team proposes one tool per API endpoint, 80 tools in all. Explain what you would say.</summary>

A good explanation covers:

- Wrapping endpoints is a common error; design for the agent's tasks.
- Consolidate chained calls (`schedule_event`), return only relevant data, give each tool a distinct purpose.
- The count matters less than overlap, but definitions cost tokens on every request and many tools raise confusion.
- Tool search, namespaces and deferred loading keep rarely used tools out of the context.
- Code as the interface is another option, with a sandbox cost.
- Decide with an evaluation on held-out tasks, not by taste.

</details>

## Interview questions

<details><summary>Question: Design the tool set for a support agent. What goes into a tool description?</summary>

**Model answer.** Start from the tasks, not the endpoints: what does the agent need to accomplish (look up an order, refund it, escalate)? Build a few tools around those workflows, such as `get_order_context` instead of three lookups, each with one clear purpose and no overlap. Name parameters unambiguously (`order_id`, not `id`), use enums for closed sets, pass values the code already knows, and return concise, meaningful fields rather than UUIDs. The description says what the tool does, when to use it and when not, and the input format, written for a new hire. Then I evaluate it on held-out tasks and iterate.

**Common weak answer.** "One tool for each API endpoint, with the endpoint's docs as the description." It is weak because it burns context on intermediate results, multiplies calls, and the descriptions are written for developers, not for a model choosing among tools.

**Follow-up.** *Fifteen tools or fewer than ten: which is safer?* Neither number decides it. OpenAI's guide says some systems manage more than 15 distinct tools while others struggle with fewer than 10 overlapping ones; check for overlap.

</details>

<details><summary>Question: A call passes the schema and is still wrong. Where is that check, and why?</summary>

**Model answer.** In my code, after the schema check and before the side effect. A schema checks shape: types, required fields, enum values. It cannot know that a restaurant does not exist or that a date is in the past, and it cannot tell an invented value from a real one. In the nine-call example the schema rejects six, the business rules two, and one call runs. For invented values I make the tool echo its interpretation, give the schema an "unknown" option, or check the value against what the user said.

**Common weak answer.** "Strict mode guarantees valid arguments." It is weak because the guarantee is about shape only, and an invented but well-formed value passes every automated check.

**Follow-up.** *Why can a date like 2026-13-45 pass a schema check?* In JSON Schema `format` is advisory unless the validator has format checking turned on.

</details>

<details><summary>Question: How does strict mode work, and why are some schema keywords unsupported?</summary>

**Model answer.** The provider constrains token sampling. At each step the model scores the whole vocabulary, and the constraint sets the probability of every token that cannot continue a valid output to zero. A state machine tracks the position in the pattern, and an index built in advance gives the allowed tokens per state, so each step is a lookup rather than a scan. That yields a guarantee of shape. The cost is that a keyword must compile into the grammar: on Anthropic's API, as of November 2026, recursive schemas, `oneOf`, and `minimum`/`maximum` are unsupported, the first request with a schema pays compile latency, grammars are cached 24 hours, and there are limits such as 20 strict tools per request. The reason for the keyword limits is my inference from the mechanism.

**Common weak answer.** "The provider validates the output and retries if it is wrong." It is weak because strict mode constrains generation, so invalid output cannot be produced; it is not validate-and-retry.

**Follow-up.** *What stays your job when you use strict mode?* Business rules, invented values, and any constraint the provider drops from the schema, such as numeric ranges on one provider.

</details>

<details><summary>Question: The model keeps making the same bad call. How do you debug it?</summary>

**Model answer.** First check what the model sees. If validation errors are thrown as protocol errors, the model never gets the message, so I check the channel: MCP puts validation failures in the result with `isError: true` so the model can self-correct. Then read the message: "Error" gives nothing; "Date 2020-01-01 is not in the future. Today is 2026-11-23" says what to change. Then look at the description and parameter names, since ambiguity (`user` versus `user_id`) causes repeated mistakes, and run the held-out tasks to see whether the invalid-argument rate moves.

**Common weak answer.** "Raise the step limit or retry." It is weak because it treats the symptom; the model repeats because the signal it gets does not tell it what to change.

**Follow-up.** *Which MCP errors go in which channel?* Malformed requests and unknown tools are protocol errors; bad argument values, API failures and business-rule failures are tool execution errors in the result.

</details>

<details><summary>Question: You have 200 tools. How do you scale?</summary>

**Model answer.** Keep the model's view small. Group tools in namespaces, mark rarely used tools for deferred loading and use a tool search tool so definitions enter the context only when needed; aggregating MCP clients prefix server names to avoid clashes. Consolidate overlapping tools, since overlap hurts more than count. Where there is a sandbox, present the tools as a code API and let the model write code that calls them: Anthropic reports 150,000 tokens down to 2,000 in its own example, at the price of building and securing the sandbox. Note also that Anthropic's strict mode allows at most 20 strict tools per request.

**Common weak answer.** "Put them all in the prompt, models have long context." It is weak because definitions are billed as input on every request, they invalidate the cache when they change, and a crowded list makes selection worse.

**Follow-up.** *Why does changing one tool definition cost money?* Tools are first in the cached prefix, so a change invalidates the entire cache.

</details>

<details><summary>Question: A tool returns 200 KB. What do you do?</summary>

**Model answer.** Remember that the result is read by every later call, so it is a cost and an accuracy problem. I return only the fields that inform the next step, resolve IDs to names, give the model a `response_format` of concise or detailed, paginate or filter, and set a default cap (Claude Code uses 25,000 tokens). When I truncate, the message says what to do: narrow the query, lower the limit, or fetch the next page with a cursor. If the work is filtering and joining, code as the interface keeps the bulk out of the model's context.

**Common weak answer.** "Truncate to a fixed length." It is weak because a silent cut gives the model no way to continue and may drop the part that mattered; the truncation has to say what was cut and how to ask for more.

**Follow-up.** *In the invented issue tracker, how much smaller is the concise format?* About 152 tokens against 1,347 for ten hits: nearly nine times, a number from my padded data and not a general ratio.

</details>

<details><summary>Question: How do you measure whether a tool is good?</summary>

**Model answer.** With an evaluation, not by reading it. Generate realistic multi-call tasks from real uses, pair each with a verifiable outcome, run each in a simple loop with only the tools under test, and keep a held-out set. Record success, first-call tool choice, invalid-argument rate, calls per task, tokens per task, runtime and errors. Read the transcripts: many redundant calls point to pagination or limits, many invalid arguments to unclear descriptions. Re-run on every change to a description, and use enough tasks and a paired comparison before claiming an improvement.

**Common weak answer.** "Try it a few times and see." It is weak because a handful of runs cannot separate a real improvement from noise, and the failures that matter show up only in transcripts across many tasks.

**Follow-up.** *Why is a contract test not enough?* It shows the loop survives malformed calls and every error says what to do; it says nothing about whether the model picks the right tool or fills arguments well.

</details>

<details><summary>Question: Your timeout fired but the side effect still happened. Why, and what do you do?</summary>

**Model answer.** A timeout in a thread pool returns control to the caller, but the thread keeps running; Python cannot stop it from outside. The tool completes its write while the model is told it failed, and the model may retry, which runs it twice. Fixes: run side-effecting tools in a process you can kill or give them a cancellation signal, and make the operation idempotent with a key built from the operation (tool name and canonical arguments or an ID given earlier), not from the call ID, since a retry has a new call ID.

**Common weak answer.** "Increase the timeout." It is weak because a longer timeout does not change that a timeout cannot cancel the work, and the duplicate still happens when it fires.

**Follow-up.** *Why is the call ID a bad idempotency key?* IDs are minted per call, so the retried call has a new one.

</details>

## Check yourself

<details><summary>Name the four parts of a tool contract.</summary>The definition (name, description, schema), the call (ID, name, arguments), the result (same ID, content, error flag), and the error path, which is the result with the flag set and a message the model can act on.</details>

<details><summary>A date string `2026-13-45` passed a schema check. Why, and how do you fix it?</summary>In JSON Schema, `format` is advisory unless the validator is configured to check formats. Turn format checking on, or add a pattern and a business-rule check in your code.</details>

<details><summary>The model returns three calls. You run two and skip the third. What do you send back?</summary>Three results. Give the skipped call a result with the error flag set and a short reason. An unanswered call makes the history invalid [AnthropicParallel].</details>

<details><summary>In the mask demo, what stops the model from writing the letter it prefers?</summary>Before sampling, the index gives the tokens allowed in the current state of the machine, and the probability of every other token is set to zero, so the letter token is never sampled [GuidedGeneration].</details>

<details><summary>Why return a `concise` format by default and offer `detailed` on request?</summary>The result is read again by every later call, so extra fields cost tokens many times. The model needs IDs only when a later call uses them, so it can ask for the detailed form then [WritingTools].</details>

## References
