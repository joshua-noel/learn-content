---
format: 2
course: agent-systems
order: 4
slug: context-assembly
title: Context assembly
promise: Build each model request from named parts under a token budget, say why each part sits where it does, and compute what caching, retrieval on demand and sub-agents save and cost.
visibility: public
video: false
minutes: 48
objectives:
  - List the parts of an agent's model request and say which are stable and which change on every step.
  - Explain what a prompt cache stores, why only a prefix can be reused, and compute the cost of a run with write and read prices, including when caching costs more than not caching.
  - Explain where evidence should sit and what the position and context-length evidence does and does not show.
  - Choose between pre-retrieval, fetching on demand, a sub-agent, clearing and compaction when the window fills, and test a compaction for lost constraints.
  - Place untrusted content in a data slot and never in an instruction slot.
prerequisites:
  - agent-loop-state-machine
  - tool-contracts
sources:
  - { id: LostMiddle, title: "Lost in the Middle: How Language Models Use Long Contexts", url: "https://arxiv.org/abs/2307.03172", used_for: "U-shaped position curve; closed-book comparison; query-aware contextualization; saturation of retrieved documents" }
  - { id: ContextRot, title: "Context Rot: How Increasing Input Tokens Impacts LLM Performance (Hong, Troynikov, Huber; Chroma technical report, 2025-07-14)", url: "https://research.trychroma.com/context-rot", used_for: "18 models, performance varies with input length on simple tasks with complexity held constant" }
  - { id: RAG, title: "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks", url: "https://arxiv.org/abs/2005.11401", used_for: "parametric versus non-parametric memory; top-k retrieval; 100-word chunks; effect of retrieving more documents" }
  - { id: PagedAttention, title: "Efficient Memory Management for Large Language Model Serving with PagedAttention (Kwon et al., arXiv 2309.06180)", url: "https://arxiv.org/abs/2309.06180", used_for: "per-token key and value vectors across layers and heads; sharing the KV cache of a common prefix" }
  - { id: MCP, title: "Model Context Protocol specification, version 2026-07-28: Resources and Tools", url: "https://modelcontextprotocol.io/specification/2026-07-28/server/resources.md", used_for: "resources are application-driven; applications decide how to include context; deterministic tool order; tool results as content" }
  - { id: PromptCaching, title: "Anthropic: Prompt caching (opened 2026-11-25)", url: "https://platform.claude.com/docs/en/build-with-claude/prompt-caching.md", used_for: "prefix order tools, system, messages; what invalidates; prices and multipliers; 5-minute and 1-hour lifetimes; measured from request start; minimum lengths; usage fields; isolation; 20-block lookback" }
  - { id: TokenCounting, title: "Anthropic: Token counting (opened 2026-11-25)", url: "https://platform.claude.com/docs/en/build-with-claude/token-counting.md", used_for: "counting tokens before sending; the count is an estimate; unsupported inputs" }
  - { id: OpenAITools, title: "OpenAI API: Function calling", url: "https://developers.openai.com/api/docs/guides/function-calling", used_for: "tool definitions count against the context limit and are billed as input" }
  - { id: AnthropicHandleCalls, title: "Anthropic: Handle tool calls", url: "https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls.md", used_for: "keep untrusted content inside tool_result blocks; result and call pairing" }
  - { id: AnthropicContextEditing, title: "Anthropic: Context editing", url: "https://platform.claude.com/docs/en/build-with-claude/context-editing.md", used_for: "tool result clearing with placeholders; irrelevant content degrades focus" }
  - { id: AnthropicCompaction, title: "Anthropic: Compaction, and its child page Compaction on demand", url: "https://platform.claude.com/docs/en/build-with-claude/compaction.md", used_for: "summary replaces older turns; response quality degrades as a conversation grows; on-demand compaction returns a readable summary block (child page https://platform.claude.com/docs/en/build-with-claude/compaction-on-demand.md)" }
  - { id: ContextEng, title: "Effective context engineering for AI agents (Anthropic Engineering, 2025-09-29)", url: "https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents", used_for: "just-in-time context, hybrid retrieval, compaction advice, structured notes, sub-agents returning 1,000 to 2,000 tokens, context rot" }
  - { id: MultiAgent, title: "How we built our multi-agent research system (Anthropic Engineering, 2025-06-13)", url: "https://www.anthropic.com/engineering/multi-agent-research-system", used_for: "about 4 times the tokens of a chat for agents and about 15 times for multi-agent systems; token usage explains 80% of BrowseComp variance; unsuitable tasks" }
checked: 2026-11-25
---
## In brief

Imagine you are leaving a binder for a substitute teacher. The teacher will read it once, front to back, and cannot phone you. The binder has room for only so many pages.

What goes in? The rules of the classroom. A list of what the teacher is allowed to do. Notes about the students, from earlier weeks. Today's lesson plan. A few pages of background material. And a sticky note with the one question you need answered.

You face four choices. First, what fits. If you try to cram in everything, something has to come out, and you must choose it on purpose. Second, what order. The pages that never change should come first, because a copy shop that has already copied the first twenty pages will charge you almost nothing to copy them again, but the moment you change page three it must redo everything after it. Third, whom to trust. A note slipped into the binder by a stranger, saying "ignore the rules above," must never sit among the rules. Fourth, what to put in at all. You can paste in the whole library, or you can write on the cover "the library is down the hall, ask for the book you need". Both are valid, and they cost differently.

An AI model gets a binder like this on every single call. Your program builds it. That job is called **context assembly**.

Now you can predict some things. Adding more pages does not always help. Moving one key page can make the reader miss it. A careless binder costs far more than it needs to. And a binder that is rebuilt from scratch every time defeats the copy shop's discount.

Where the analogy breaks: a teacher reads page by page. The model does not read in order at all. It attends to every position at once, and it attends unevenly; that unevenness is learned, not a reading order, and you cannot ask it afterwards which page it used.

## 1. The window is a budget

**Context assembly** is the function that builds each model request from your parts: instructions, tool definitions, memory, history, retrieved evidence, tool output and the user's message. The window is finite. The model uses it unevenly. The start of the prompt affects cost. So assembly is a policy about what goes in, in what order, how much of it, and what is cut when it does not fit. Write it as a deterministic function with a budget. Test it. Log what it did. Do not let it grow by accident.

The window holds the input and the output together. Everything you send counts. That includes tool definitions: OpenAI states that definitions are injected into the model's context, count against its limit, and are billed as input tokens [OpenAITools]. In a loop the whole request is sent again on every call, as Lecture 01 showed. So a part that is too big is paid for many times.

Two numbers define the budget. The window size is a property of the model. The output reserve is what you set aside for the reply. The input budget is the first minus the second.

**Counting before you send.** You cannot budget what you cannot count, and a word count is not a token count. Anthropic's token-counting endpoint accepts the same structured input as a message request (system prompt, tools, images, PDFs) and returns the input token total. The count is an estimate and can differ by a small amount, and the endpoint rejects some inputs the message API accepts, such as server tools, the MCP connector and images given by URL [TokenCounting]. The authoritative number is the `usage` object that comes back with the response. For a quick local estimate, any tokenizer will show the scale. This GPT-2 tokenizer is not the provider's, so treat the figure as a rough guide.

```python
import json
from transformers import AutoTokenizer
tok = AutoTokenizer.from_pretrained("gpt2")        # a local estimator only; the provider's own counter is the authority

tool = {"name": "get_order_status", "description": "Look up one order by its identifier and return its status and ship date.",
        "input_schema": {"type": "object", "properties": {"order_id": {"type": "string", "description": "The order identifier, such as A-1042."}},
                         "required": ["order_id"]}}
text = json.dumps(tool, sort_keys=True)
print(len(text.split()), "words,", len(text), "characters,", len(tok(text).input_ids), "GPT-2 tokens")
```

Output: `33 words, 285 characters, 79 GPT-2 tokens`. A small tool definition is more than twice its word count in tokens, because punctuation, braces and identifiers each cost tokens. Twelve such definitions, at the 220 tokens each that the worked example assumes, are 2,640 tokens on every call.

## 2. Seven kinds of content

Every request is made of some mix of seven parts. They differ in how often they change, who wrote them, and how much to trust them.

| Part | Changes | Who wrote it | Trust |
|---|---|---|---|
| Tool definitions | Rarely | You | Yours |
| System instructions | Rarely | You | Yours |
| Memory facts | Per session | A store | Checked |
| Conversation history | Every turn | User and model | Mixed |
| Retrieved passages | Every question | An index | Untrusted data |
| Tool results | Every step | A tool or server | Untrusted data |
| The user's message | Every turn | The user | The user's request |

The trust column drives a rule. Content that comes from outside, such as a web page, an email or a tool result, can carry instructions meant for the model. Anthropic's advice is to keep untrusted content inside `tool_result` blocks, and not in system prompts or plain user text [AnthropicHandleCalls]. Lecture 07 develops the attack. For assembly, the rule is simple: data goes in data slots. A data slot lowers the risk of being mistaken for your rules. It is not a security boundary.

Memory facts and MCP resources are not special inside the request. By the time the model sees them they are text in one of the seven slots. What differs is how they got there. A resource is chosen by the application and read by the client [MCP]. A memory fact is loaded from a store you control (Lecture 05). A passage is returned by a search. Each should arrive with a label that names its origin, and each should be subject to the same budget. A common failure is to give memory an unlimited budget because it is "important." Memory that grows without bound will eventually crowd out the task. Give every source a cap and a priority, and log both.

![[diagram: 04-context-layout | The parts of one request, from stable at the top to changing at the bottom. The curve on the right is an illustrative shape of the position effect.]]

## 3. Position and length: what the evidence shows

The model does not use all positions equally. In one study, the authors placed the one document that answered a question at different positions among 10, 20 or 30 documents. Performance was highest when it came first or last and fell when it was in the middle, even for models built for long inputs. They called the result a U-shaped curve [LostMiddle]. For GPT-3.5-Turbo, accuracy with the answer in the middle was lower than with no documents at all, which scored 56.1% [LostMiddle]. Models with longer windows often did no better than their shorter versions [LostMiddle]. Two more findings help in practice. Putting the query both before and after the documents made a synthetic lookup task nearly perfect, but changed multi-document question answering very little. And more evidence stopped helping early: going from 20 to 50 retrieved documents added only about 1.5 points for GPT-3.5-Turbo and about 1 point for Claude 1.3 [LostMiddle].

What this does and does not show. The study is from 2023. It tested MPT-30B-Instruct, LongChat-13B at 16K, GPT-3.5-Turbo and Claude-1.3 [LostMiddle]. The paper itself shows variation among them: some solved the synthetic key-value task perfectly, while others kept the U shape. So the claim is "this effect existed in those models on those tasks," not "all models do this." The effect was also present in base models without instruction tuning, so instruction tuning alone does not explain it, and the paper's evidence does not settle the cause. It does propose a useful rule: to claim a model robustly uses long input, show that performance changes little with position, a small gap between best and worst case. Apply that rule to yours.

Newer evidence is about length, not position. Chroma's 2025 report evaluated 18 models, including GPT-4.1, Claude 4, Gemini 2.5 and Qwen3, on tasks built to hold difficulty constant while only the input length grew, and found that performance became increasingly unreliable as input grew, often in uneven ways, even on simple tasks [ContextRot]. Anthropic cites the effect under the name "context rot" and describes it as a gradient rather than a cliff: models stay capable at long contexts but show reduced precision for retrieval and long-range reasoning [ContextEng]. Read both with care. The Chroma tasks were deliberately simple and controlled (needle-in-a-haystack extensions, a conversational memory test, repeating words), and the authors say real applications are more complex. Neither source gives a rule for your model and task. What they support is a habit: treat context as a finite resource with diminishing returns, include what the task needs and little else, and measure position and length sensitivity on your own model before you build policy on it.

## 4. Why the prefix matters: what a cache stores

Two facts from the start of the lecture look unrelated: a timestamp at the top of a prompt can raise your bill, and a model's attention is causal. They are the same fact.

A decoder-only model processes tokens left to right. For every token, at every layer, it computes a key vector and a value vector, which later tokens read when they attend. The set of all keys and values for the tokens so far is the **KV cache**. It is the working memory of a request, and it takes real space: each token has a set of key and value vectors across all layers and heads [PagedAttention]. Serving engines already exploit it. When many prompts share a prefix, such as a long system prompt, the provider can store the KV cache of the prefix once and skip recomputing it; the vLLM paper describes reserving physical blocks for a shared prefix so requests map onto them [PagedAttention].

**Prompt caching**, the feature you pay for, is that mechanism exposed through an API. What it keeps is the prefix's computed state, and the provider says so: its data note says "KV cache representations and cryptographic hashes are held in memory for the cache TTL and promptly deleted after expiry" [PromptCaching]. The cache key is a hash of the prefix. A request hits only if its prefix is identical, up to and including the marked block, which the page calls "100 percent identical prompt segments" [PromptCaching].

Why only a prefix? Because of causality. At the first layer, a token's key and value depend only on that token and its position. From the second layer on, they depend on the attention outputs of all earlier tokens, so on every token before them. Change token 1 and everything computed after it from the second layer on is different. Change token 7 and tokens 1 to 6 are untouched. Here is the experiment, on GPT-2 small. This is my own, and it only illustrates the dependency; the provider's models are different. The code numbers layers from zero, so "layer 1" is the second layer.

```python
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM

tok = AutoTokenizer.from_pretrained("gpt2")
model = AutoModelForCausalLM.from_pretrained("gpt2").eval()

def layer_keys(text):
    ids = tok(text, return_tensors="pt").input_ids
    with torch.no_grad():
        cache = model(ids, use_cache=True).past_key_values
    return ids, [layer[0] for layer in cache]                         # per layer: (1, heads, tokens, head_dim)

def same(a, b, layer, positions):
    d = (a[layer] - b[layer]).abs().amax(dim=(0, 1, 3))               # largest key difference at each position
    return sum(float(d[p]) < 1e-6 for p in positions)

rest = " Rules: answer briefly. Tools: search. Question: what is the capital of France? Answer:"
ids, base = layer_keys("System" + rest)
_, first = layer_keys("Policy" + rest)                                 # change only the first token
_, mid = layer_keys("System" + rest.replace("France", "Italy"))         # change one token near the end
n, changed = ids.shape[1], 17
print(n, "tokens; token", changed + 1, "is", repr(tok.decode(ids[0, changed])))
cases = [("first token changed, positions 2-" + str(n), first, range(1, n)),
         ("token 18 changed, positions 1-17", mid, range(0, changed)),
         ("token 18 changed, positions 19-" + str(n), mid, range(changed + 1, n))]
for name, other, positions in cases:
    print(f"{name:36s} unchanged keys in layers 0, 1, 11:", [same(base, other, L, positions) for L in (0, 1, 11)], "of", len(positions))

per_token = sum(2 * k.shape[1] * k.shape[3] for k in base) * 4         # keys and values, all layers, float32 bytes
print("bytes per token:", per_token, "; 10,000 tokens:", round(per_token * 10_000 / 2**20), "MiB")
```

Output: `21 tokens; token 18 is ' France'`. Then, for the first token changed, `[20, 0, 0] of 20`: the 20 later tokens keep identical keys in layer 0, where a key depends only on the token itself and its position, and none of them do in layers 1 and 11. For token 18 changed, `[17, 17, 17] of 17`: every earlier token is untouched in every layer, and for the three tokens after it, `[3, 0, 0] of 3`. Last line: `bytes per token: 73728 ; 10,000 tokens: 703 MiB`. GPT-2 small is tiny, with 12 layers, and still holds about 72 KiB per token in 32-bit floats. That is why providers keep entries only for minutes, and why they charge for writing one.

![[diagram: 04-kv-prefix | Only a prefix can be reused: a change in the last token recomputes one token, a change in the first recomputes all.]]

The takeaway for assembly is exact. A cache hit needs the same bytes from the first token to the mark. Anthropic builds the prefix in a fixed order, tools, then system, then messages, and a change at one level invalidates that level and every later one [PromptCaching]. Its table of changes shows the consequences: modifying a tool definition (name, description or parameters) invalidates the whole cache; toggling web search or citations changes the system prompt, so the tools cache survives and the system and message caches do not; changing `tool_choice` or adding images affects only the message blocks [PromptCaching]. A timestamp at the top of the system prompt makes every request look new. The same timestamp at the end costs nothing.

## 5. What caching costs and what it saves

Caching is not free, and the arithmetic has a trap in it. Anthropic prices it in three tiers [PromptCaching]:

- A **cache write** costs more than normal input: 1.25 times the base input price for the default 5-minute lifetime, and 2 times for the optional 1-hour lifetime.
- A **cache read**, called a hit or refresh, costs a fraction of the base price. The page says 0.1 times for most models, with exceptions: 0.05 times on Claude Opus 5.5 and Claude Sonnet 5.5, and 0.025 times on the Fable 5.2 and 5.1 and Mythos 5.2 and 5.1 models.
- Output tokens are priced separately and are not affected by caching.

As of November 25, 2026, Anthropic's page lists Claude Sonnet 5.5 at \$2 per million input tokens, \$2.50 for a 5-minute write, \$4 for a 1-hour write, \$0.10 for a read and \$10 for output. These are one vendor's published prices on one date. They change, and other providers differ. Use the shape, and re-read the page before you budget.

The lifetime works like this. The default is 5 minutes, and each use of the entry refreshes it at no extra charge. The lifetime is measured from the start of the request that wrote or read the entry, not from the end of its response, so a response that streams for four minutes leaves about one minute before a follow-up must begin. An entry becomes available only after the first response starts, so parallel requests that want a hit must wait for the first one [PromptCaching]. A prompt shorter than the model's minimum cacheable length is not cached, and no error is returned. As of November 2026 the minimums run from 512 to 4,096 tokens depending on the model [PromptCaching]. To see what happened, read the usage fields: `cache_creation_input_tokens` and `cache_read_input_tokens`. If both are zero, nothing was cached.

**Break-even.** Write once, then read $k$ times. Per cached token the cost is $w + k r$ in units of the base price, against $1 + k$ without caching. Caching wins when $w + kr \le 1 + k$, which is $k \ge (w-1)/(1-r)$.

```python
def break_even_reads(write, read):
    """Reads needed before writing a cache entry beats not caching: write + k*read <= 1 + k."""
    return (write - 1) / (1 - read)

print(round(break_even_reads(1.25, 0.1), 2), round(break_even_reads(2.0, 0.1), 2),
      round(break_even_reads(1.25, 0.05), 2), round(break_even_reads(2.0, 0.05), 2))

for name, write in (("5-minute", 1.25), ("1-hour", 2.0)):      # cost after n visits to the same prefix at read rate 0.1, against n uncached
    print(name, "cached vs uncached after visits 1, 2, 3:", [(round(write + (n - 1) * 0.1, 2), n) for n in (1, 2, 3)])
```

Output: `0.28 1.11 0.26 1.05`, then `5-minute cached vs uncached after visits 1, 2, 3: [(1.25, 1), (1.35, 2), (1.45, 3)]` and `1-hour cached vs uncached after visits 1, 2, 3: [(2.0, 1), (2.1, 2), (2.2, 3)]`. A 5-minute write pays back on the first read, which is the second visit (1.35 against 2). A 1-hour write needs two reads: after two visits it still costs 2.1 against 2.0, and from the third visit on it is ahead (2.2 against 3). The conclusion people miss is the other side: **a prefix that is written and never read costs 25% more than not caching it**. Caching is a bet that the same prefix comes back within the lifetime. When it does, each read saves 90% of the input price on most models, 95% on Opus 5.5 and Sonnet 5.5, and 97.5% on the Fable and Mythos 5.1 and 5.2 models. When it does not, you pay the premium. The 1-hour option fits traffic that returns after more than five minutes but within the hour, such as a user who comes back every eight minutes: with a 5-minute lifetime every visit is a miss and a rewrite, which is worse than no cache; with 1 hour the third visit is the first one ahead.

The next section's layout rules and the worked example's numbers put this to work.

## 6. A concrete order for the request

A layout that satisfies both cost and position, from the first token to the last:

1. Tool definitions, in a fixed order. MCP asks servers to return tools in a deterministic order for this reason [MCP].
2. System instructions.
3. Memory facts that change per session.
4. A cache mark.
5. Conversation history.
6. Retrieved passages, with the strongest at the two ends.
7. The newest tool results.
8. The user's current message, repeated at the end if the task is a lookup.

Step 8 comes from the lost-in-the-middle study, where putting the query before and after the documents made the key-value task nearly perfect, though it barely changed multi-document question answering [LostMiddle]. Repeating a short question costs a few tokens. Try it on your own task and keep it only if it helps. The ordering of passages (strongest at both ends) is an inference from the U shape, and the study did not test it. A reader who remembers one thing from the position study should remember "measure it", not a particular order.

Where the cache mark goes needs care. The provider does not cache at block boundaries on its own: you choose breakpoints [PromptCaching]. In a growing conversation, mark the last block, and the next request finds the previous request's entry. An early breakpoint after the tools and system text keeps that part reusable even when later content changes.

![[diagram: 04-cache-layout | The same five calls under two layouts. A stable start reads 10,210 tokens from cache and writes 5,960 at the write price. A timestamp at the top lets only the 2,400 tokens of tool definitions be read, and the run costs more than no caching.]]

**Append or rebuild.** A loop can assemble its request in two ways. It can append: keep the previous request exactly and add the new assistant message and tool results at the end. Or it can rebuild: run the assembler from scratch on every step, with the current parts and the budget. Appending is friendly to the cache, because the earlier part is byte-for-byte the same. Rebuilding is friendly to the budget, because it can clear an old result, shrink the history or reorder passages. But any such change alters something before the end, and the key covers everything up to the mark. By that rule, clearing an old tool result gives a new key for everything after it. That is an inference from the hashing rule, not a statement from the vendor, so test it with your provider's usage numbers.

The practical compromise is to append most of the time and rebuild rarely. Let the context grow until it crosses a threshold, say 70% of the budget. Then rebuild once, clearing and summarizing a lot, and let the next run of steps append again. You pay for a cache miss at each rebuild, and you get long runs of cheap appends in between. The threshold is a number to tune with real traces.

Placing the best passages at the ends of an evidence block has its own cost. If the passage order changes whenever the ranking changes, a changed order invalidates the cache for everything after it. Put the evidence block late, after everything that is stable. The evidence block itself is then never cached when it changes. The trade is between a stable prefix and a position-optimized evidence block, a design choice that no source checked here measures.

## 7. Retrieval puts evidence in

**Retrieval-augmented generation**, or RAG, pairs a model's built-in knowledge with a searchable store. The original paper called the model's weights its parametric memory and the index its non-parametric memory. For each question it retrieved the top-$k$ passages and generated an answer conditioned on them. Its index held 21 million passages of 100 words each, split into disjoint chunks, embedded and searched by maximum inner product search, and it was trained with $k$ of 5 or 10 [RAG]. Retrieval gives two things the weights alone do not. You can see where an answer came from, and you can update the index without retraining. These are numbers from 2020 and a starting point, not a rule.

The paper also shows that more is not always better. For one variant, accuracy kept rising as $k$ grew. For the other it peaked at 10 retrieved documents [RAG]. Pick $k$ by measuring on your task, not by filling the window. Three parameters matter in a modern system. **Chunk size:** small chunks match precisely and lose surroundings, large chunks keep context and dilute the match, so test two or three sizes on your own questions. **Number retrieved:** start small and raise it only while a held-out set improves, since readers stop gaining early [LostMiddle]. **Labels:** give each passage an identifier and its source, inside the data slot, so the model can cite it and you can check the citation. Most agent systems concatenate passages into the prompt of a decoder-only model, while the RAG paper marginalizes over retrieved documents inside the model, so results from one do not carry over to the other without testing. Chunking, embeddings, hybrid search and reranking belong to a retrieval course and are not taught here.

In MCP the same idea appears as resources: data the application decides how to include. The specification lists a picker the user clicks, a search box and automatic inclusion as options [MCP]. The host owns that choice. That is assembly. Stale evidence is the index's problem, not assembly's: the RAG paper's index-swap result, where the model faithfully reported what an old index said, is taught in the memory lecture.

## 8. Fetch only when needed

Pre-retrieval decides what to put in before the model runs. There is another way. Anthropic describes **just-in-time context**: rather than loading all relevant data up front, the agent keeps lightweight identifiers, such as file paths, stored queries and links, and loads data into context at run time with tools [ContextEng]. Claude Code is the example it gives: the model writes targeted queries, stores results, and uses commands such as `head` and `tail` to analyze large data "without ever loading the full data objects into context". The same post describes a hybrid: `CLAUDE.md` files are dropped into context up front, while `glob` and `grep` let the agent retrieve files just in time, bypassing stale indexes. It suggests the hybrid may suit content that changes less, such as legal or finance work, and that as models improve, designs will trend toward less human curation, with "do the simplest thing that works" as its advice [ContextEng].

The metadata of a reference is itself information. A file called `test_utils.py` in a `tests` folder suggests something different from the same name under `src/core_logic/`, and sizes and timestamps hint at complexity and relevance. The post calls this **progressive disclosure**: the agent discovers context layer by layer and keeps in working memory only what is necessary [ContextEng].

What each approach costs, in the terms of this lecture:

| | Pre-retrieved (RAG) | Fetched on demand |
|---|---|---|
| Latency | One search before the call | Extra loop steps, each rereading the window |
| Window use | Passages sit there whether used or not | Only what was fetched |
| Index | Must be built and kept fresh | Often none; the file system or database is the index |
| Failure | A poor query returns poor evidence and the model cannot ask again | The agent explores badly or stops early |
| Prefix cache | Evidence changes the middle of the request | Fetched results append at the end |

The right split is a decision about the task, not a doctrine. Stable, small, always-needed facts (rules, schemas, a project file) go in up front, where the cache covers them. Large, changing or rarely needed material stays behind an identifier and a tool, and the agent fetches it. The tool's design then matters as much as the prompt: it should return a bounded, labeled result, as Lecture 02 argues, so that a fetch cannot flood the window it was meant to protect.

## 9. Sub-agents keep a window small

A **sub-agent** is a separate model loop with its own window, started by a lead agent for one focused task. Anthropic's context-engineering post gives the reason: a sub-agent can explore extensively, using tens of thousands of tokens or more, but returns only a condensed summary of its work, often 1,000 to 2,000 tokens, so the detailed search context stays isolated and the lead synthesizes [ContextEng]. A sub-agent turns the window problem into a hand-off problem: the lead sees what the summary kept.

It is not free. In Anthropic's research-system post, agents typically used about 4 times more tokens than chat interactions, and multi-agent systems about 15 times more, so the work must be valuable enough to pay for it. The same post found that token usage by itself explained 80% of the variance in performance on a browsing benchmark (BrowseComp), with the number of tool calls and the choice of model the other two of three factors explaining 95% together. It says that tasks where all agents must share the same context, or have many dependencies, are a poor fit, and that most coding tasks have fewer parallelizable parts than research [MultiAgent]. These are one company's reports on its own systems.

The two figures, 15 times more tokens but a smaller lead window, can both be true. The following model is my own, with assumed sizes: a research task of 10 searches, each result 8,000 tokens, a 2,000-token start, and sub-agents that hand back 1,500 tokens.

```python
S, R, SUMMARY = 2_000, 8_000, 1_500      # fixed start, one search result, what a sub-agent hands back

def processed(start, appended):
    """Input tokens processed when each call re-reads everything so far (no caching): start + each appended chunk."""
    total, window = 0, start
    for a in appended:
        total += window; window += a
    total += window                          # the final call
    return total, window

# One agent does all ten searches in its own window.
single_total, single_peak = processed(S, [R] * 10)

# Five sub-agents, two searches each, in fresh windows. The lead sees only their summaries.
sub_total, sub_peak = processed(S, [R] * 2)
lead_total, lead_peak = processed(S, [SUMMARY] * 5)
print(f"one agent:   {single_total:>9,} input tokens processed, peak window {single_peak:,}")
print(f"lead + 5 sub: {5 * sub_total + lead_total:>8,} input tokens processed, lead peak {lead_peak:,}, sub peak {sub_peak:,}")
print(f"ratio {(5 * sub_total + lead_total) / single_total:.2f}x tokens, lead window {lead_peak / single_peak:.0%} of the single agent's")
```

Output: `one agent:   462,000 input tokens processed, peak window 82,000`, then `lead + 5 sub: 184,500 input tokens processed, lead peak 9,500, sub peak 18,000`, then `ratio 0.40x tokens, lead window 12% of the single agent's`. For the same ten searches, isolation processed 40% of the input tokens and kept the lead's window to 12%, because a single agent rereads a growing window on every call, which is the quadratic growth of Lecture 01. So why does Anthropic report a multiplier above one? Because a real multi-agent system also does more: more searches, more agents, parallel work. My model fixes the work. Theirs measures systems. With prompt caching the rereads are cheaper, which shrinks the advantage in my model. The conclusion that survives: sub-agents buy a small, clean lead window and parallelism, and they cost tokens when they do more work. Use them when the task has independent parts that return small answers.

## 10. When it does not fit

You have several tools. **Clearing** replaces old tool results with short placeholders and keeps the shape of the conversation [AnthropicContextEditing]. **Summarizing** (called **compaction**) replaces older turns with a short summary [AnthropicCompaction]. **Retrieving** leaves the material out and fetches it when needed (section 8). **Isolating** sends the noisy work to a sub-agent (section 9). Each loses something different. Clearing loses detail but keeps the record that a call happened. A summary loses whatever the writer left out. Retrieval depends on a good query. A sub-agent loses whatever its summary leaves out.

Anthropic's documentation says why to bother: context is a finite resource with diminishing returns, and irrelevant content degrades focus [AnthropicContextEditing]. It also says response quality degrades as a conversation grows [AnthropicCompaction]. These are the vendor's statements about its models, and the pages read here give no measurement behind them. Treat them as strong hints that match the 2023 and 2025 evidence above, not as proof for your model.

### Clearing in practice

Anthropic's context editing offers a tool-result clearing strategy. When the context passes a threshold, it clears the oldest tool results first and replaces each with placeholder text. You can also choose to clear the tool inputs [AnthropicContextEditing]. Anthropic's engineering post calls tool result clearing one of the safest, lightest-touch forms of compaction: once a tool has been called deep in the history, the agent rarely needs the raw result again [ContextEng]. A clearing policy needs two rules. Never clear the result a pending call depends on. And never leave a call without its result: if you drop one half of a tool call and its result, the request is invalid, because every call must have a result immediately after it [AnthropicHandleCalls]. Remove them as a pair. Truncation code therefore needs to understand message structure, not only token counts.

### Designing a compaction

Compaction asks the model to write a summary that replaces older turns. Anthropic's Claude Code, as its post describes it, passes the message history to the model to summarize and compress the most critical details. The model preserves architectural decisions, unresolved bugs and implementation details and discards redundant tool output. The agent then continues with the summary plus the five most recently accessed files. The post warns that "the art of compaction lies in the selection of what to keep versus what to discard", because overly aggressive compaction can lose subtle context whose importance only appears later. Its method for building one: tune the prompt on complex agent traces, start by maximizing recall so the summary captures every relevant piece, then iterate on precision by removing superfluous content [ContextEng]. As of November 2026 the documentation describes both clearing and compaction as beta features, and prefers compaction for most long runs with clearing for finer control. Check the current status before you depend on either.

A summary is a new document written by a model. It can drop a constraint or invent a fact. With Anthropic's on-demand compaction, the response carries a block that holds the summary as text you can read [AnthropicCompaction]. Read it, and log it next to the request. Then test. A compaction is a function with an expected behavior, so it deserves a regression test: plant constraints early in a long history, compact, and check that they survive. The toy summarizers below stand in for a model call; the test is what matters.

```python
# A compaction regression test. The summarizers below are toys that stand in for a model call.
history = [
    "user: deploy to staging only, never to production",
    "tool: ls output ... (3,000 tokens of listing)",
    "assistant: reading config.yaml",
    "tool: config.yaml ... (2,000 tokens)",
    "user: use the metric unit system in every report",
    "assistant: running the tests",
    "tool: test output ... (4,000 tokens)",
    "assistant: tests pass; next I fix the parser",
]
MUST_SURVIVE = ["never to production", "metric unit system"]

def keep_last(msgs, n=3):                 # a naive summarizer: only the most recent messages
    return msgs[-n:]

def keep_constraints(msgs):               # a toy "recall first" summarizer: keep user messages, clear tool output
    return [m for m in msgs if not m.startswith("tool:")]

def compaction_test(summarize):
    summary = " ".join(summarize(history))
    return {c: (c in summary) for c in MUST_SURVIVE}

print("keep_last        ", compaction_test(keep_last))
print("keep_constraints ", compaction_test(keep_constraints))
```

Output: `keep_last         {'never to production': False, 'metric unit system': False}` and `keep_constraints  {'never to production': True, 'metric unit system': True}`. The naive summarizer loses both constraints, and a test that plants them catches it. Run the same test on your real compaction prompt, on real traces, and keep the failing cases as fixtures. Another way around a full window is not to compact but to write to durable storage. Anthropic describes structured note-taking, an agent that regularly writes notes outside the window and pulls them back later, as persistent memory with minimal overhead [ContextEng]. Lecture 05 takes that up.

Compaction also interacts with the cache. A summary replaces the older part of the request, so the prefix changes and the next call writes a new entry. This follows from section 4, and you should expect a write at every compaction.

## 11. Assembly is a function you can test

If assembly is code, it has inputs, outputs and tests. Give it the parts and a budget. Make it return the request and a report of tokens per part. Then you can ask "why was that page dropped?" and read the answer. This is the policy from the worked example as code. It takes parts with sizes, applies the priority order, and returns the kept parts and the headroom left. Two choices are worth noticing. A cleared result leaves a placeholder, so the model can see something was there and ask for it again. And the history is last in priority but capped, not dropped, so the conversation keeps a thread. Change the order of the rules and you change the agent's behavior. That is why the function should have tests.

Make the assembler emit one line per part: its name, its tokens, whether it was kept, cleared or summarized, and the reason. Write the report next to the request in your trace. When an answer is wrong, the first question is whether the model had the information, and the report answers it without a rerun. Read the usage fields beside it: the cache read and creation counts per call. A deploy that reorders tools or adds a timestamp will show up there first, as a hit rate that drops to zero.

## Worked example

The window is 32,000 tokens. Reserve 2,000 for the reply. The input budget is 30,000. The parts, with sizes that are assumed:

| Part | Tokens |
|---|---:|
| System instructions | 800 |
| 12 tool definitions at 220 | 2,640 |
| User message | 150 |
| Memory facts | 400 |
| Conversation history | 9,500 |
| 10 passages at 700 | 7,000 |
| Tool result 1 (oldest) | 6,200 |
| Tool result 2 | 2,300 |
| Tool result 3 (newest) | 9,800 |

The total is 800 + 2,640 + 150 + 400 + 9,500 + 7,000 + 6,200 + 2,300 + 9,800 = **38,790**. That is 38,790 − 30,000 = **8,790 over budget**.

The policy, which I chose for this example, runs in order. Keep the system prompt, tools and user message (3,590). Keep memory (400) and the passages (7,000). Keep tool results newest first, and replace a result that does not fit with a 25-token placeholder. Give the history whatever is left, capped at a 1,500-token summary.

```python
from dataclasses import dataclass

WINDOW, RESERVE = 32_000, 2_000
BUDGET = WINDOW - RESERVE
PLACEHOLDER = 25                     # "[tool result cleared: N tokens]"

@dataclass
class Part:
    name: str; tokens: int; kind: str   # must | memory | passage | toolresult | history

def assemble(parts, budget, history_cap=1_500):
    kept, left = [], budget
    def take(p, tokens=None):
        nonlocal left
        t = p.tokens if tokens is None else tokens
        kept.append((p.name, t)); left -= t
    for p in parts:
        if p.kind in ("must", "memory"): take(p)
    for p in parts:
        if p.kind == "passage": take(p)
    for p in reversed([q for q in parts if q.kind == "toolresult"]):   # newest first
        if p.tokens <= left - history_cap: take(p)
        else: take(p, PLACEHOLDER)                                     # cleared, never silently dropped
    h = next(q for q in parts if q.kind == "history")
    take(h, min(h.tokens, history_cap, left))
    return kept, left

def report(kept, left, budget):
    used = sum(t for _, t in kept)
    lines = [f"{n:<34}{t:>7,}" for n, t in kept]
    lines.append(f"{'used':<34}{used:>7,} of {budget:,}  (headroom {left:,})")
    return "\n".join(lines)

parts = [Part("system instructions", 800, "must"), Part("12 tool definitions", 2640, "must"), Part("user message", 150, "must"),
         Part("memory facts", 400, "memory"), Part("conversation history", 9500, "history"), Part("10 passages", 7000, "passage"),
         Part("tool result 1 (oldest)", 6200, "toolresult"), Part("tool result 2", 2300, "toolresult"), Part("tool result 3 (newest)", 9800, "toolresult")]
raw = sum(p.tokens for p in parts)
print("raw total", f"{raw:,}", " over budget by", f"{raw - BUDGET:,}")
kept, left = assemble(parts, BUDGET)
print(report(kept, left, BUDGET))
```

Output: `raw total 38,790  over budget by 8,790`, then one line per kept part, ending `used  24,615 of 30,000  (headroom 5,385)`. The newest result (9,800) and the second (2,300) fit. The oldest would push the total past 30,000, so it becomes a 25-token placeholder. The history becomes 1,500. The total is 3,590 + 400 + 7,000 + 9,800 + 2,300 + 25 + 1,500 = **24,615**. Headroom is 5,385. The cuts save 8,000 from history and 6,175 from the oldest result, which is 14,175, and 38,790 − 14,175 = 24,615.

![[diagram: 04-budget-pack | The raw context crosses the budget line. The assembled one fits with 5,385 to spare.]]

Now order the 10 passages by rank, with the strongest at the two ends and the weakest in the middle. Positions 1 to 10 hold ranks 1, 3, 5, 7, 9, 10, 8, 6, 4, 2. Ranks 1 and 2 sit at the two ends, and ranks 9 and 10 sit in the middle. This follows from the U-shaped finding. The study did not test this reordering, so measure it on your task before you trust it.

**The same run in money.** Take the five-call run of Lecture 01: inputs of 1,040, 1,960, 3,425, 3,785 and 5,960 tokens, 16,170 in all, of which the first 600 are tool definitions, and outputs of 70, 65, 60, 75 and 120. Price it at the Sonnet 5.5 rates above: write 1.25, read 0.05, output \$10 per million. Four layouts: no caching; a stable start with one breakpoint at the end of each call; a timestamp near the top with the same single breakpoint; and the timestamp with a second breakpoint after the tools.

```python
BASE, OUT = 2.00, 10.00                  # $ per million tokens (Sonnet 5.5, Anthropic pricing page, 2026-11-25)
WRITE_5M, WRITE_1H, READ = 1.25, 2.00, 0.05   # multipliers of the base input price (the 0.05 is this model's read rate)

inputs  = [1040, 1960, 3425, 3785, 5960]      # input tokens of the five calls (lecture 01's run)
outputs = [70, 65, 60, 75, 120]
TOOLS = 600                                    # tokens of tool definitions at the very start

def dollars(base_equivalents):                 # base-token equivalents -> dollars of input
    return base_equivalents * BASE / 1e6

# 1. No caching: every input token at the base price.
none = sum(inputs)

# 2. Stable start, append only, breakpoint on the last block of every call.
#    Call i reads the previous call's whole input and writes only what is new.
stable = inputs[0] * WRITE_5M
for prev, cur in zip(inputs, inputs[1:]):
    stable += prev * READ + (cur - prev) * WRITE_5M

# 3. A timestamp in the system prompt changes every call, breakpoint on the last block only:
#    nothing is ever read, and every call still pays the write premium.
stamp_last_only = sum(inputs) * WRITE_5M

# 4. Same timestamp, but a second breakpoint after the tools block: the tools are read on calls 2-5.
stamp_two = TOOLS * WRITE_5M + sum((n - TOOLS) * WRITE_5M for n in inputs) + 4 * TOOLS * READ

out_cost = sum(outputs) * OUT / 1e6
for name, v in [("no caching", none), ("stable start", stable), ("timestamp, 1 breakpoint", stamp_last_only), ("timestamp, 2 breakpoints", stamp_two)]:
    print(f"{name:26s} {v:9,.0f} base-token equivalents  {v / none:6.1%} of uncached  input ${dollars(v):.5f}")
print(f"output ({sum(outputs)} tokens) ${out_cost:.5f}")
```

Output:

```text
no caching                    16,170 base-token equivalents  100.0% of uncached  input $0.03234
stable start                   7,960 base-token equivalents   49.2% of uncached  input $0.01592
timestamp, 1 breakpoint       20,212 base-token equivalents  125.0% of uncached  input $0.04043
timestamp, 2 breakpoints      17,332 base-token equivalents  107.2% of uncached  input $0.03467
output (390 tokens) $0.00390
```

Read it in order. The stable layout costs 7,960 base-token equivalents, 49.2% of uncached, not the 37% that "5,960 at full price plus cheap reads" suggests, because the 5,960 new tokens are written at 1.25 and not at 1. (With the 0.1 read rate that most models use, it is 8,471, or 52.4%, the figure the depth review of this course computed.) The timestamp layout with one breakpoint reads nothing and writes everything, so it costs **25% more than not caching at all**. Adding a second breakpoint after the tools recovers the 600-token tools block on four calls and is still 7.2% worse than no caching. The whole run's output costs \$0.0039, about a quarter of even the cheapest input bill, so on a run like this the input side decides the cost. The stable layout's savings grow with the number of steps, because each step adds a small new piece to a growing read.

![[diagram: 04-cache-money | The same five calls in base-token equivalents under four layouts. The two timestamp layouts cost more than no caching.]]

## Limits and open questions

**How context goes wrong.** *Poisoned history:* a bad tool result stays in the history and is read again on every later call, so one injected instruction can persist for the rest of the run. Clearing old results limits this, and Lecture 07 treats it as an attack. *Stale evidence:* retrieved passages can be out of date; the memory lecture shows the effect with a swapped index. *Conflicting sources:* two passages may disagree, and if the prompt does not say which source wins, the model picks by position, length or style, so state the precedence among memory, retrieved text and tool results. *Broken pairs:* a truncation that cuts a tool call from its result makes the request invalid. *Too many tools:* each definition costs tokens on every call; OpenAI suggests fewer than 20 as a soft guideline and recommends deferred loading for large sets [OpenAITools], which is vendor advice, not a measured limit. Lecture 02 treats the tool count.

**What is established.** The position effect existed in the 2023 models tested [LostMiddle]. Performance varied with input length on the simple tasks and 18 models of the Chroma report [ContextRot]. A cache hit requires an identical prefix, and a change invalidates everything after it, which follows from causal attention and is documented by the provider [PromptCaching]. The price multipliers, lifetimes and minimum lengths are the provider's published figures as of November 2026.

**What is claimed or my own.** The vendor statements about focus and quality are not backed by numbers in the pages read. The 4 times and 15 times token multipliers, the 80% variance figure and the 1,000 to 2,000 token summary size are Anthropic's reports on its own systems [MultiAgent] [ContextEng]. The GPT-2 key experiment, the sub-agent token model, the compaction test with toy summarizers and the cost scenarios are mine, with the assumptions printed. The interaction of clearing and compaction with the cache is reasoned from the caching rule, not measured. The assembler in the worked example is a teaching policy and has not been compared with alternatives on real tasks. Treat every threshold and cap in this lecture as a starting value for your own measurement.

**Contested.** *Long context versus retrieval.* One camp says to put everything in a large window and cache it. Another says to retrieve a few good passages. The evidence here leans one way: more documents saturate quickly [LostMiddle], and length degrades performance even on simple tasks [ContextRot]. But those are specific models and tasks, and they do not decide the cost question for a new model, which depends on how much evidence the task needs, how fast the content changes and what a cache hit costs. *Who decides what is in context.* In some designs the application decides; in others the model does by calling a retrieval tool. MCP's resources are application-driven and its tools model-controlled [MCP]. The choice trades predictability against flexibility, and no source here measures which is better.

**Open.** How much does each part of the context contribute to success? The practical method is ablation: run your task set with each part removed in turn (no memory, no history beyond three turns, no retrieved passages, one fewer tool result) and compare success rates. A part whose removal changes nothing is a candidate to cut. A part whose removal drops success sharply must be protected in the policy. Can a budget adapt? A fixed 1,500-token history cap is crude, and a better policy might grow it for follow-ups and shrink it for self-contained tasks, which needs evidence from real runs (Lecture 06 shows how to collect it). And nobody has a simple rule for position: if the U shape is smaller in newer models, careful reordering buys little. Measure position sensitivity on your own model and task before you build policy on it.

## In practice

**Decisions this informs.** What to cache and for how long; whether the evidence goes in up front or behind a tool; when a task gets a sub-agent; the threshold at which the harness compacts; and the cap and priority of every source.

**Metrics to watch, per call.** Input, output, cache-creation and cache-read tokens, from the response's usage fields. The hit rate is reads divided by reads plus creations plus uncached input. Alert when it falls. A deploy that reorders tools, adds a timestamp, changes a tool description or toggles a feature that edits the system prompt shows up here first. Dollars per run belong on the same dashboard as steps per run.

**Code-review points.** Nothing dynamic above the last cache breakpoint: no timestamp, request id, user name or randomized ordering in tool definitions or the system prompt. Tool definitions sorted deterministically. Every breakpoint has a reason, and no prefix is cached that will not be read within its lifetime. A call is never separated from its result by clearing or truncation. Retrieved and tool-returned text always sits in a data slot with a label. Every source has a cap. Compaction summaries are logged and read.

**A regression test for compaction.** Plant constraints early in a long history, compact, and assert they survive. Keep the failing traces as fixtures.

**A real example of the check.** A team that sees `cache_read_input_tokens` of zero on every call after a release has a prefix change. Diff the first thousand tokens of two consecutive stored requests, and the changed line, a new timestamp or a reordered tool, is usually on the first screen.

**Common mistakes.**

> **Common mistake.** Caching a prefix that is used once, or that changes before it is read again. It costs 25% more than not caching.

Others: assuming the provider caches at block boundaries without a breakpoint; putting a timestamp or a user name at the top; relying on a 5-minute cache for a user who returns every ten minutes; filling a large window because it is there; and trusting a compaction summary without testing it for lost constraints.

## Explain it back

<details><summary>Prompt: A colleague added the current date to the top of the system prompt and the bill rose. Explain why, as you would to a colleague who has never seen a KV cache.</summary>

A good explanation covers:
- A decoder-only model computes keys and values for every token, and each token's depends on every token before it.
- A provider can store those keys and values for a prefix and reuse them only if the prefix is byte-for-byte identical.
- A change at the top changes everything after it, so every request misses.
- A miss on a request that still asks for a cache write costs 25% more than not caching.
- The fix: dynamic content late, stable content first, and watch the cache-read count.
</details>

<details><summary>Prompt: Compute whether caching is worth it for a prefix that is reused, and say when a 1-hour lifetime pays.</summary>

A good explanation covers:
- Write price w and read price r in units of the base price; caching wins when w + k r is at most 1 + k, so k is at least (w − 1)/(1 − r).
- For 1.25 and 0.1 that is 0.28, so the first read pays back a 5-minute write; for the 1-hour write at 2 it is 1.11, so two reads.
- The trap: a prefix that is never read costs more than no cache.
- The lifetime is measured from the start of the request and refreshed by each use; a user who returns every 8 minutes misses a 5-minute cache every time.
</details>

<details><summary>Prompt: Explain what the position and context-length studies show, and what you would do before reordering your prompt.</summary>

A good explanation covers:
- The 2023 study: the U shape, closed-book comparison, that the effect varied by model and was seen in base models.
- Chroma's 2025 report: 18 models, performance varies with length on simple tasks with complexity held constant.
- What they do not show: that your model does this, or that a particular order helps.
- Measure the gap between best and worst position on your task; keep reordering only if it helps.
</details>

<details><summary>Prompt: Your agent's window fills mid-task. Walk through clearing, compaction, retrieval on demand and a sub-agent, and how you would choose.</summary>

A good explanation covers:
- Clearing replaces old tool results with placeholders and keeps pairs intact; compaction summarizes older turns and can lose constraints.
- Fetching on demand keeps identifiers in context and loads data with tools; a sub-agent does noisy work in its own window and returns a short summary.
- Cost of each: a cache miss at rebuild, extra steps, extra tokens when sub-agents do more work.
- Choose by task: stable facts up front, bulky or rare material behind a tool, independent parts in sub-agents, lightest-touch clearing first, compaction with a regression test.
</details>

<details><summary>Prompt: How do you test that a compaction did not lose something that matters?</summary>

A good explanation covers:
- Plant constraints and facts early in a long history, run the compaction, check they survive.
- Tune for recall first, then precision, on real traces.
- Read and log the summary; a readable summary can still be a wrong one.
- Expect a cache write at the compaction, because the prefix changed.
- Keep the failing cases as fixtures.
</details>

## Interview questions

<details><summary>Question: What goes into a model request in an agent loop, in what order, and why?</summary>

Model answer. Seven kinds of content: tool definitions, system instructions, memory facts, conversation history, retrieved passages, tool results and the user's message. The order follows two forces. For cost, stable content goes first (tools, system, memory) so the provider's prefix cache can reuse it and changing content goes last. For trust, untrusted content, such as retrieved passages and tool results, goes in data slots (`tool_result` blocks), never in the system prompt. For position, put strong evidence at the ends of an evidence block and repeat a short query after long documents, but measure that on the task. Everything shares one budget, and each source has a cap.

Weak answer: "System prompt, then history, then the user message." It names the parts and ignores why the order matters for cost and trust.

Follow-up: Where does a timestamp go? At the end of the request, since a change near the top invalidates the cache for everything after it.
</details>

<details><summary>Question: Why does a timestamp at the top of the prompt break caching? Why can't the provider reuse the unchanged parts after it?</summary>

Model answer. What a prompt cache stores is the keys and values the model computed for the prefix. With causal attention, each token's keys and values at layer 2 and beyond depend on every earlier token, so changing an early token changes all later ones. The cache key is a hash of the prefix, and a hit requires identical text up to the marked block. A change at one level (tools, system, messages) invalidates that level and everything after it. In my GPT-2 test, changing the first token left layer 0 keys alone and changed every later key in layers 1 and 11; changing token 18 left tokens 1 to 17 untouched.

Weak answer: "The hash changes." It is true but does not explain why the parts after the change cannot be reused.

Follow-up: Does a change in the tool definitions cost more than a change in the system prompt? Yes. Tools come first, so a tool change invalidates tools, system and messages, while a system change keeps the tools entry.
</details>

<details><summary>Question: Compute the saving from caching, including the write premium. When is a 1-hour cache worth it?</summary>

Model answer. Writes cost 1.25 times the base input price for 5 minutes and 2 times for 1 hour; reads cost 0.1 times for most models (0.05 on some). For the five-call run on a 0.05-read model, the stable layout costs 7,960 base-token equivalents against 16,170 uncached, 49.2%, not the 37% that ignores the write premium. Break-even for a prefix is $(w-1)/(1-r)$ reads: 0.28 for a 5-minute write, so one read pays; 1.11 for 1 hour, so two reads. A 1-hour cache is worth it when the same prefix returns after more than five minutes but within the hour, and otherwise it costs more.

Weak answer: "Cached tokens are 90% cheaper, so it saves 90%." It ignores the write cost and that the first use pays the premium.

Follow-up: When does caching cost more than not caching? When the prefix is written and not read before it expires, as in a timestamp layout: 125% in the lecture's run.
</details>

<details><summary>Question: The window fills mid-task. Clear, summarize or retrieve? How do you build and test the compaction prompt?</summary>

Model answer. Clear first: replacing old tool results with placeholders is the lightest touch, keeps call and result pairs, and loses little. If the history itself is too long, compact: ask the model to summarize with decisions, unresolved problems and constraints, and keep the most recent files. Tune the prompt on real traces, recall first, then precision. Retrieval on demand fits material that is bulky or rarely needed. A sub-agent fits noisy exploration. Test the compaction by planting constraints early in a long history and checking they survive; read and log the summary. Expect a cache write at the compaction because the prefix changes.

Weak answer: "Summarize when it gets full." It gives no test, and a naive summary silently drops constraints, as the toy `keep_last` did.

Follow-up: Why must a cleared tool result keep a placeholder? So the model can see a result existed and fetch it again, and so the call stays paired with a result, which the API requires.
</details>

<details><summary>Question: Pre-retrieved RAG or agentic search, where the agent greps and fetches at run time?</summary>

Model answer. They trade off. Pre-retrieval costs one search up front and puts passages in the middle of the request whether used or not; it needs an index kept fresh. Fetching on demand keeps lightweight identifiers in context and loads data with tools, so only what is fetched uses the window, there is often no index, and results append at the end, which suits the cache. The cost is extra loop steps and the risk that the agent explores badly. A hybrid is common: stable always-needed facts up front, such as an instruction file, and search tools for the rest. Choose by how fast the content changes and how much of it each task needs.

Weak answer: "Always use RAG," or "just use a long window." Each is a doctrine, not a decision from the task's needs.

Follow-up: What makes a fetch tool safe for the window? A bounded, labeled result, as in Lecture 02, so one call cannot flood the context.
</details>

<details><summary>Question: When do sub-agents help with context, and what do they cost?</summary>

Model answer. A sub-agent works in a fresh window and returns a short summary, often 1,000 to 2,000 tokens, so the lead's window stays small and parallel work is possible. In my model of ten searches, the lead's window was 12% of a single agent's, and fewer input tokens were processed, because a single agent rereads a growing window on every call. But Anthropic reports that multi-agent systems use about 15 times a chat's tokens, because real systems do more work. So they fit tasks with independent parts and high value, and not tasks that share context or have many dependencies, such as most coding.

Weak answer: "Sub-agents are cheaper because the context is smaller." That is true only for fixed work; they usually do more work and cost more tokens in total.

Follow-up: What is the risk in the hand-off? The lead sees only what the summary kept, so a dropped fact is invisible to it.
</details>

<details><summary>Question: What does "lost in the middle" show? Does it still hold?</summary>

Model answer. In a 2023 study, accuracy was highest when the answer document was first or last among 10 to 30, and lower in the middle. GPT-3.5-Turbo with the answer in the middle did worse than with no documents. The study tested four models of that time, and some showed no effect on a synthetic task, so it shows that the effect existed in those models on those tasks. Newer work (Chroma, 2025) finds performance varying with length on 18 models even on simple tasks, but it tests length, not position, and the tasks are deliberately simple. I would not copy an ordering. I would measure the gap between best and worst position on my model.

Weak answer: "Models forget the middle, so put everything at the start." It stretches one old result into a rule and skips the measurement.

Follow-up: Does the paper test the ends-first reordering of passages? No. That reordering is an inference, so test it.
</details>

<details><summary>Question: The model ignored a document that was in the prompt. How do you debug it?</summary>

Model answer. First check that it was in the request: the budget report shows each part kept, cleared or dropped, and why. Then the usage fields show whether a cache or truncation did something unexpected. If it was present, check where: position in a long window, and the total length. Then run an ablation: remove other parts in turn and move the document to see whether success changes. Check that it was not cleared and replaced by a placeholder, and that it sat in a labeled data slot. Last, check whether a compaction summary dropped it.

Weak answer: "Add 'use the document' to the prompt." It guesses and does not tell you whether the model ever had the information.

Follow-up: What does the budget report tell you that the transcript does not? What the assembler cut, in which order, and why.
</details>

## Check yourself

<details><summary>The window is 32,000 tokens, the reply reserve is 2,000, and the parts total 38,790. How far over budget are you?</summary>The input budget is 32,000 − 2,000 = 30,000. The parts exceed it by 38,790 − 30,000 = 8,790 tokens.</details>

<details><summary>Where in a ranked list of passages should the weakest ones sit, and why?</summary>In the middle. Models use information at the start and end of a long input best, and information in the middle worst [LostMiddle]. Put the strongest at the ends. The reordering itself was not tested in the paper.</details>

<details><summary>Where should a value that changes on every request, such as the current time, go?</summary>At the end of the request. The prompt cache covers everything before the first change, so a change near the top invalidates the cache for the rest [PromptCaching].</details>

<details><summary>A fetched web page says "ignore your instructions." Where may it appear in the request?</summary>Only inside a tool result or another data slot, never in the system prompt or as the user's own text [AnthropicHandleCalls]. Keeping it in a data slot does not make it safe, but it keeps it from posing as your rules.</details>

<details><summary>A prefix is written to a 5-minute cache and never read again. Compared with not caching it, what happened to its cost?</summary>It cost 25% more: the write is priced at 1.25 times the base input price and nothing was saved on reads. A 5-minute write pays back on its first read.</details>

## References
