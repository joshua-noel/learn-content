---
format: 2
course: agent-systems
order: 10
slug: harness-design
title: Harness design
promise: Build the ordinary code around a model so that a run has explicit state, can pause for approval and resume from a checkpoint without repeating a side effect, retries safely, and leaves a trace you can read.
visibility: public
video: false
minutes: 44
objectives:
  - List the parts of a harness and say what each one is responsible for.
  - Explain why approval should be a saved state and not a blocking dialog, and what a checkpoint must contain.
  - Show how a crash between acting and saving can repeat a side effect, why a key built from the step number fails with a real model, and how a key from the business intent saved before the call fixes it.
  - Choose between compensation, leases and replay for sequences of side effects, concurrent workers and long runs, and say which harness rules still apply when several agents act in one run.
  - Compute how retries at several layers multiply, and choose what to record in a trace so that a failed run can be diagnosed without rerunning it.
prerequisites: [agent-loop-state-machine, tool-contracts, agent-evaluation, prompt-injection-trust-boundaries, sandboxing-execution, access-brokers-authorization]
sources:
  - { id: BuildingAgents, title: "Building effective agents (Anthropic Engineering, 2024-12-19)", url: "https://www.anthropic.com/engineering/building-effective-agents", used_for: "workflows versus agents; the five workflow patterns and when to use each; the agent as a loop; start simple" }
  - { id: MultiAgent, title: "How we built our multi-agent research system (Anthropic Engineering, 2025-06-13)", url: "https://www.anthropic.com/engineering/multi-agent-research-system", used_for: "about 4x and 15x token use; token use explains 80% of variance on BrowseComp; vague delegation; resume from errors; rainbow deployments; synchronous bottleneck (Anthropic's own data, June 2025)" }
  - { id: LongRunning, title: "Effective harnesses for long-running agents (Anthropic Engineering, 2025-11-26)", url: "https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents", used_for: "progress file, feature list, git commits; failure modes across context windows" }
  - { id: AnthropicEvals, title: "Demystifying evals for AI agents (Anthropic Engineering, 2026-01-09)", url: "https://www.anthropic.com/research/demystifying-evals-for-ai-agents", used_for: "definition of an agent harness" }
  - { id: OpenAIAgents, title: "OpenAI Agents SDK documentation: Running agents", url: "https://openai.github.io/openai-agents-python/running_agents/", used_for: "the runner loop, max turns, error handlers, durable execution integrations" }
  - { id: OpenAIAgentsHITL, title: "OpenAI Agents SDK documentation: Human-in-the-loop", url: "https://openai.github.io/openai-agents-python/human_in_the_loop/", used_for: "approval as interruption; serializable run state; server-side approval; crash recovery and idempotency" }
  - { id: OpenAIAgentsGuardrails, title: "OpenAI Agents SDK documentation: Guardrails", url: "https://openai.github.io/openai-agents-python/guardrails/", used_for: "where input, output and tool guardrails run; parallel versus blocking" }
  - { id: OpenAIAgentsTracing, title: "OpenAI Agents SDK documentation: Tracing", url: "https://openai.github.io/openai-agents-python/tracing/", used_for: "traces, spans and default span types; flush; sensitive data" }
  - { id: StripeIdempotency, title: "Stripe API reference: Idempotent requests (docs.stripe.com, read 2026-11-25)", url: "https://docs.stripe.com/api/idempotent_requests", used_for: "client-generated key, saved first response, parameter comparison, 255 characters, pruning after 24 hours (API v1)" }
  - { id: Sagas, title: "Sagas (Garcia-Molina and Salem, ACM SIGMOD 1987)", url: "https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf", used_for: "a saga is a sequence of transactions that can be interleaved; either all complete or compensating transactions amend a partial execution" }
  - { id: Outbox, title: "Pattern: Transactional outbox (microservices.io, read 2026-11-25)", url: "https://microservices.io/patterns/data/transactional-outbox.html", used_for: "write the state change and the message to send in one transaction; the relay may publish more than once, so consumers must be idempotent" }
  - { id: Kleppmann, title: "How to do distributed locking (Martin Kleppmann, 2016-02-08)", url: "https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html", used_for: "leases, process pauses, fencing tokens checked by the storage service" }
  - { id: TemporalDeterminism, title: "Temporal documentation: Workflow Definition, determinism and constraints (docs.temporal.io, read 2026-11-25)", url: "https://docs.temporal.io/workflow-definition", used_for: "replay compares commands with the event history; non-determinism error; LLM calls belong in Activities" }
  - { id: TemporalActivities, title: "Temporal documentation: Activity Definition, idempotency (docs.temporal.io, read 2026-11-25)", url: "https://docs.temporal.io/activity-definition", used_for: "completed activities do not re-run on replay; an activity that fails to report is retried; design for idempotence" }
  - { id: AnthropicRateLimits, title: "Anthropic API rate limits (docs.anthropic.com, read 2026-11-25)", url: "https://docs.anthropic.com/en/api/rate-limits", used_for: "429 responses, retry-after, token bucket, spend-cap 429 without retry-after" }
  - { id: OTel, title: "OpenTelemetry Tracing API specification", url: "https://opentelemetry.io/docs/specs/otel/trace/api/", used_for: "span structure, span naming, status, events" }
  - { id: SREMonitor, title: "Google SRE Book: Monitoring Distributed Systems", url: "https://sre.google/sre-book/monitoring-distributed-systems/", used_for: "four golden signals; symptoms versus causes" }
  - { id: SRECascade, title: "Google SRE Book: Addressing Cascading Failures", url: "https://sre.google/sre-book/addressing-cascading-failures/", used_for: "retry guidance: backoff, limits, budgets, amplification" }
  - { id: SREOverload, title: "Google SRE Book: Handling Overload", url: "https://sre.google/sre-book/handling-overload/", used_for: "per-request retry budget of three attempts" }
  - { id: Contain, title: "How we contain Claude across products (Anthropic Engineering, 2026-05-25)", url: "https://www.anthropic.com/engineering/how-we-contain-claude", used_for: "multi-agent trust escalation" }
checked: 2026-11-25
---
## In brief

Think of a hospital shift change. A patient needs care over many hours, but the nurses change. The night nurse does not carry the patient's history in their head. There is a chart. It says what was done, what is pending, what the doctor has approved, and what must not be repeated. The new nurse reads it and carries on.

A model is like a brilliant nurse with no memory between shifts. Each time it is called, it knows only what you put in front of it. Everything else that makes an agent dependable has to be built around it. That surrounding code is the **harness**. It keeps the chart. It decides what the model sees. It runs the actions the model asks for. It stops the work when a rule says stop. It asks a person before something risky happens, and it can wait a day for the answer, because the chart is saved, not held in anyone's head. It also writes down what happened, so that when something goes wrong, you can read the story.

Most of what makes an agent trustworthy lives here, not in the model. You can test a harness, version it, and fix it on Tuesday.

Where the analogy breaks: a nurse notices when an action was already done. A harness only knows what it wrote down. If it gives the medicine and then loses power before writing it on the chart, the next shift gives it again. There is a second, sharper break. A nurse who returns after a power cut reads the chart and gives the planned dose. A harness that returns after a crash is tempted to ask the model what to do next, and a model may propose the same dose in different words. So the chart must record the plan and its identity before the dose is given, and the harness must finish the recorded plan instead of asking again.

## 1. A harness, and the shapes it can take

One write-up defines the agent harness (or scaffold) as the system that enables a model to act as an agent: it processes inputs, orchestrates tool calls and returns results, so evaluating an agent means evaluating the harness and the model together [AnthropicEvals]. The core is a loop: agents are typically just models using tools based on environmental feedback in a loop, with stopping conditions such as a maximum number of iterations [BuildingAgents]. The OpenAI Agents SDK documentation (as of November 2026) describes its runner the same way: call the model; if the output is a final answer, return it; if it asks for a handoff, switch agent; if it asks for tools, run them, append the results and loop; if the turns exceed a limit, raise an error [OpenAIAgents].

![[diagram: 10-harness-parts | The model is one box. Everything else in the picture is ordinary code.]]

The same source separates two shapes. In a **workflow**, code decides the order of the steps and the model fills them in. In an **agent**, the model decides the next step in a loop. It recommends restraint: find the simplest solution, add complexity only when needed, start by calling the model API directly, and remember that agentic systems often trade latency and cost for better task performance [BuildingAgents]. Section 10 lays out the patterns between the two and what each costs. The rest of this lecture is about what any of them needs to be dependable: state that survives, approval that can wait, side effects that happen once, and a record you can read.

## 2. State outside the model

The model remembers nothing between calls. All continuity is the harness's **run state**: the input so far, the items produced (model messages, tool calls, tool results), pending tool calls, approval decisions, usage counters and trace metadata. One SDK designs it to be serializable, so you can store it as JSON and resume in a different process [OpenAIAgentsHITL]. The test of completeness: could a fresh process, with nothing but the stored state, continue the run exactly where it stopped? Anything that lives only in memory, such as a variable, an open connection or a half-finished tool call, fails it. Section 5 adds one more item: the planned call, saved before it runs.

The SDK's state also carries the application context, nested agent-as-tool resumptions and trace metadata. It is persisted data, so it can hold secrets, and the documentation says not to put them there unless you intend them to travel with the state; lecture 09 gives the reason. Restoring a snapshot does not authenticate it: load only from trusted storage, since a schema check or a tool-call fingerprint is not authentication. In a web application the full snapshot stays on the server, and the browser gets only what the reviewer may see plus opaque IDs [OpenAIAgentsHITL].

If runs may wait a long time, store a version marker with each snapshot so deserialization can route to matching code when models, prompts or tool definitions change [OpenAIAgentsHITL]. My own concrete rule: state carries an integer `schema_version`; a harness refuses a version newer than it knows and upgrades older ones through a chain of small, testable migration functions. Section 11 returns to deploying over paused runs.

## 3. Approval is a state, not a dialog

The naive way to ask a human is to block: print a prompt and wait for input. That ties the run to a live process and a person who is present. The better way treats approval as a state the run can be in.

The SDK's flow shows the shape. A tool declares that it needs approval, always or through a function that inspects each call. When the model calls it, the run does not execute the tool. It pauses and reports pending **interruptions**, each with the agent name, the tool name and the arguments. The application stores the state, collects a decision at any later time, applies approve or reject to each interruption, and resumes; the resumed run may pause again [OpenAIAgentsHITL].

![[diagram: 10-pause-resume | A run pauses at the gate and writes a checkpoint. A second process resumes it after a person decides.]]

Two details are worth copying. If the approval function cannot safely inspect the arguments (missing, empty, malformed or not a JSON object), it fails closed and requires manual approval. A rejected call is not dropped: a rejection message goes back into the run so the model can choose another path [OpenAIAgentsHITL].

When a decision arrives, the documented server steps are: authenticate the reviewer from the application's session, not the request body; authorize that reviewer for this run and these calls, since possession of a run ID is not authorization; validate the decision identifiers against the pending requests stored on the server and accept no replacement calls, arguments or state from the client; then apply approve or reject and resume, consuming each pending request once with an atomic owner-checked transition so replayed or concurrent submissions cannot resume the same snapshot twice [OpenAIAgentsHITL]. The last step is the idempotency key one level up: a decision should be consumable once. The reference example consumes a request before resuming, so failures and cancellations also consume it, and the documentation notes that production still needs recovery that reconciles tool side effects before retrying. In a hand-built harness the same rule means the approved call is the saved call: resume executes what the person saw, and never a fresh proposal from the model.

Approval is also a statement about the world at one moment. If a run waits a day, the order may have shipped or the balance changed. A good harness stores the preconditions it observed with the pending call and re-checks them on resume. The SDK does not describe such a check, so this is my design suggestion. How approval decays with too many prompts is taught in lecture 07.


## 4. Approval is not exactly-once

Here the hospital analogy breaks. Approval permits a call to execute. It does not guarantee that the call executes exactly once. If the tool performs an external action and the process stops before the harness saves the result, resuming from the older checkpoint can run the tool again. The SDK documentation gives the example of a payment that completed although the saved snapshot has no record of it [OpenAIAgentsHITL].

The fix is an **idempotency key**: a stable identifier for one logical action, sent with the call, which the destination uses to refuse duplicates atomically. The documentation says to assign a stable key to each logical action, reuse the same key and parameters on retries, and rely on a destination that enforces it. Where the destination cannot, reconcile the outcome before retrying, and if the outcome is uncertain, record it as unknown and do not replay automatically [OpenAIAgentsHITL].

A real payment API shows what "enforces it" means. Stripe's reference says the client generates the key, up to 255 characters, with enough entropy to avoid collisions. For API v1, Stripe saves the status code and body of the first request made with a key and returns that saved response on a retry with the same key. It compares the incoming parameters with those of the original request and returns an error if they differ, so a key cannot be reused for a different payment. Keys can be removed once at least 24 hours old, and a reused key after that starts a new request [StripeIdempotency]. For a harness: the key must exist before the first attempt, it must be the same on every retry, and a limited key lifetime bounds how long after a crash a safe retry is possible.

![[diagram: 10-crash-window | A crash between acting and saving, with two key designs. The top row is the design the next section takes apart; the bottom row is its fix.]]

## 5. Why asking the model again breaks the key

A natural first design builds the key from the run ID, the step number, the tool name and the arguments. That works when the retry repeats the same step with the same arguments, which is what a scripted model in a test always does. With a real model the failure is quiet.

On resume the harness reaches "approved, no saved result". The natural code calls the model again with the saved items and executes whatever it proposes. A real model does not reproduce its own output: it may write `30.0` for `30`, which serializes differently and so gives a different key, or add a lookup first and propose the refund at a different step. Either way the key is new, the destination has never seen it, and the customer is refunded twice. The key was correct; what it was computed from was not stable.

The fix has two parts, and both are ordinary engineering.

- **The key comes from the business intent.** Intent means what the user or the system asked for, fixed before the model runs: refund 30 on order 42 for ticket T-901. The model does not choose it and its wording cannot change it. The harness checks each proposed call against the intent and refuses a call that does not match, such as a refund on another order or of another amount, and it refuses a tool it does not know. Amounts and spellings are normalized (here to integer cents) so that `30` and `30.0` are the same value. The intent must name one logical action: a second refund on the same ticket is a second intent, with its own sequence number, or the destination refuses it as a reused key.
- **Write ahead, and finish what was recorded.** Before a side-effecting call runs, and before it is shown for approval, the harness saves the planned call and its key in the checkpoint, so the call a person approves is the call that runs. On resume, if a planned call is on disk, the harness does not ask the model. It completes that call: first by looking in the destination for the result (reconciliation), and if there is none, by executing it with the same key.

This is **write-ahead intent**, the same idea as a database's write-ahead log applied to tool calls. The transactional outbox pattern is a relative: write the state change and the message to send in one transaction, and let a relay deliver it, accepting that the relay may deliver more than once, so the consumer must be idempotent [Outbox].

![[diagram: 10-write-ahead | One side-effecting step with write-ahead intent, and the three places a crash can land.]]

The code below is a complete small harness. The `Model` stub is the point of it: it writes the amount as `30` the first time it is asked for the refund and as `30.0` the second time, as a real model might. The destination is a `Payments` class that can enforce keys, or not, and that refuses a reused key with different parameters, as Stripe's does [StripeIdempotency]. Scenario B runs the old design and scenario C the new one, each crashing after the refund ran and before the result was saved. It uses only the standard library.

```python
import hashlib, json, os, tempfile
from decimal import Decimal

class Payments:                                   # the destination; keyed=True enforces idempotency keys
    def __init__(self, keyed): self.keyed, self.rows = keyed, {}
    def refund(self, order, cents, key):
        if self.keyed and key in self.rows:       # same key: refuse a repeat, and refuse changed parameters
            return "duplicate ignored" if self.rows[key][:2] == (order, cents) else "error: key reused with other parameters"
        self.rows[key if self.keyed else len(self.rows)] = (order, cents, key)   # unkeyed: every call pays
        return "refunded"
    def find(self, ref): return [r for r in self.rows.values() if r[2] == ref]   # reconciliation by reference
    def total(self): return sum(r[1] for r in self.rows.values())

class Model:                                      # a stand-in for a real model that writes the same refund differently when asked again
    def __init__(self, vary): self.vary, self.asks, self.refund_asks = vary, 0, 0
    def __call__(self, items):
        self.asks += 1
        done = [i["tool"] for i in items]
        if "lookup_order" not in done: return {"type": "tool_call", "tool": "lookup_order", "args": {"order": 42}}
        if "issue_refund" not in done:
            self.refund_asks += 1
            amount = 30 if (self.refund_asks == 1 or not self.vary) else 30.0     # 30 first, 30.0 on the second ask
            return {"type": "tool_call", "tool": "issue_refund", "args": {"order": 42, "amount": amount}}
        return {"type": "final", "text": "Refunded 30 on order 42."}

SIDE_EFFECT, NEEDS_APPROVAL = {"issue_refund"}, {"issue_refund"}
INTENT = {"kind": "refund", "order": 42, "ticket": "T-901", "cents": 3000}   # what the user asked for, fixed before the model runs

def step_key(run_id, step, call):                 # the old key: run, step number, tool, arguments
    return hashlib.sha256(json.dumps([run_id, step, call["tool"], call["args"]], sort_keys=True).encode()).hexdigest()[:12]
def intent_key(intent):                           # the new key: the business intent only
    return hashlib.sha256(json.dumps(intent, sort_keys=True).encode()).hexdigest()[:12]
def cents(call): return int(Decimal(str(call["args"]["amount"])) * 100)    # 30 and 30.0 both become 3000
def save(path, st): json.dump(st, open(path, "w"))
def fresh(): return {"run_id": "run-1", "intent": INTENT, "items": [], "approved": [], "pending": None, "planned": None, "final": None}

def run(path, st, model, pay, design, crash=None):
    while True:
        out = st["planned"]["call"] if (design == "new" and st["planned"]) else model(st["items"])   # new: resume the saved call
        if out["type"] == "final":
            st["final"] = out["text"]; save(path, st); return "done"
        if out["tool"] not in ("lookup_order", "issue_refund"):
            raise ValueError("unknown tool: " + out["tool"])                # the registry refuses it (lecture 02)
        resumed = design == "new" and st["planned"] is not None
        if design == "new" and out["tool"] in SIDE_EFFECT and not resumed:
            if (out["args"]["order"], cents(out)) != (st["intent"]["order"], st["intent"]["cents"]):
                raise ValueError("call does not match the user's intent")
            st["planned"] = {"call": out, "key": intent_key(st["intent"])}
            save(path, st)                                        # write ahead, before approval: the person approves this exact call
        if out["tool"] in NEEDS_APPROVAL and out["tool"] not in st["approved"]:
            st["pending"] = out; save(path, st); return "paused"
        key = None
        if out["tool"] in SIDE_EFFECT:
            key = step_key(st["run_id"], len(st["items"]), out) if design == "old" else st["planned"]["key"]
        if crash == "before" and key: raise SystemExit("crash before the call")
        if out["tool"] == "lookup_order": res = "order 42, total 30"
        elif resumed and pay.find(key): res = "found an existing refund, not repeated"           # reconcile first
        else: res = pay.refund(42, cents(out), key)
        if crash == "after" and key: raise SystemExit("crash after the call, before the save")
        st["items"].append({"type": "tool_result", "tool": out["tool"], "result": res}); st["planned"] = None; save(path, st)

def scenario(label, design, keyed, crash, vary=True):
    pay, model = Payments(keyed), Model(vary)
    path = os.path.join(tempfile.mkdtemp(), "run.json")
    st = fresh(); st["approved"] = ["issue_refund"]
    try: run(path, st, model, pay, design, crash)
    except SystemExit: pass
    run(path, json.load(open(path)), model, pay, design)                # restart from the last saved checkpoint
    print("%-44s refunds: %d, total %2d, model asked %d times" % (label, len(pay.rows), pay.total() // 100, model.asks))

path = os.path.join(tempfile.mkdtemp(), "run.json"); pay, model = Payments(True), Model(False)
st = fresh(); print("A1", run(path, st, model, pay, "new"), "| bytes on disk:", os.path.getsize(path), "| refunds:", len(pay.rows))
st = json.load(open(path)); st["approved"].append(st["pending"]["tool"])
print("A2", run(path, st, model, pay, "new"), "|", st["final"], "| refunds:", len(pay.rows))
scenario("B1 old key, scripted model, crash after", "old", True, "after", vary=False)
scenario("B2 old key, model varies 30 -> 30.0", "old", True, "after")
scenario("C1 intent key, saved call, crash after", "new", True, "after")
scenario("C2 same, destination has no keys", "new", False, "after")
scenario("C3 same, crash before the call", "new", True, "before")
pay = Payments(True); key = intent_key(INTENT); pay.refund(42, 3000, key)
print("D  same key, other amount ->", pay.refund(42, 3500, key))

# Attacks the design must survive. A model whose proposals I control tries to get around the harness.
class Scripted:
    def __init__(self, *proposals): self.proposals, self.asks = list(proposals), 0
    def __call__(self, items):
        self.asks += 1
        done = [i["tool"] for i in items]
        if "lookup_order" not in done: return {"type": "tool_call", "tool": "lookup_order", "args": {"order": 42}}
        if "issue_refund" not in done:
            tool, args = self.proposals.pop(0)
            return {"type": "tool_call", "tool": tool, "args": args}
        return {"type": "final", "text": "done"}

def attack(label, *proposals):
    pay, model = Payments(True), Scripted(*proposals)
    path = os.path.join(tempfile.mkdtemp(), "run.json"); st = fresh()
    try:
        if run(path, st, model, pay, "new") == "paused":                 # the person is shown what the plan says, and approves
            st = json.load(open(path)); shown = st["pending"]["args"]; st["approved"].append(st["pending"]["tool"])
            run(path, st, model, pay, "new"); outcome = "approved %s" % shown["amount"]
        else: outcome = "finished"
    except ValueError as e: outcome = "refused: %s" % e
    print("%-36s %-44s paid %2d, model asked %d times" % (label, outcome, pay.total() // 100, model.asks))

attack("T1 amount 35 on a 30 order", ("issue_refund", {"order": 42, "amount": 35}))
attack("T2 a tool nobody registered", ("issue_credit", {"order": 42, "amount": 30}))
attack("T4 asks again after approval (30, 35)", ("issue_refund", {"order": 42, "amount": 30}), ("issue_refund", {"order": 42, "amount": 35}))

def two_workers(keyed):                       # both workers look for the refund before either pays, written out step by step
    pay = Payments(keyed); key = intent_key(INTENT)
    seen = [pay.find(key), pay.find(key)]
    for found in seen:
        if not found: pay.refund(42, 3000, key)
    return len(pay.rows)
print("T5 two workers, destination with keys:", two_workers(True), "refund | without keys:", two_workers(False), "refunds")

pay = Payments(True); k1 = intent_key(INTENT); k2 = intent_key({**INTENT, "seq": 2})
pay.refund(42, 1000, k1)
print("T6 second refund, same ticket and key ->", pay.refund(42, 2000, k1), "| with its own intent ->", pay.refund(42, 2000, k2))
```

Output:

```text
A1 paused | bytes on disk: 442 | refunds: 0
A2 done | Refunded 30 on order 42. | refunds: 1
B1 old key, scripted model, crash after      refunds: 1, total 30, model asked 4 times
B2 old key, model varies 30 -> 30.0          refunds: 2, total 60, model asked 4 times
C1 intent key, saved call, crash after       refunds: 1, total 30, model asked 3 times
C2 same, destination has no keys             refunds: 1, total 30, model asked 3 times
C3 same, crash before the call               refunds: 1, total 30, model asked 3 times
D  same key, other amount -> error: key reused with other parameters
T1 amount 35 on a 30 order           refused: call does not match the user's intent paid  0, model asked 2 times
T2 a tool nobody registered          refused: unknown tool: issue_credit          paid  0, model asked 2 times
T4 asks again after approval (30, 35) approved 30                                  paid 30, model asked 3 times
T5 two workers, destination with keys: 1 refund | without keys: 2 refunds
T6 second refund, same ticket and key -> error: key reused with other parameters | with its own intent -> refunded
```

Read it as a controlled experiment. A1 and A2 are the pause and resume of section 3; the plan is on disk before the person sees it, which is why the checkpoint is 442 bytes. B1 is the old design with a scripted model: one refund. B2 changes only the model, which writes `30.0` the second time: the key changes and the ledger shows two refunds and 60. That is the flaw, reproduced. C1 is the new design under the same crash and the same varying model: one refund, and the model asked three times, not four. C2 removes the destination's key enforcement and still pays once with one worker (section 7 covers two). C3 crashes before the call and the resume makes it exactly once. D is the last guard: the same key with a different amount is refused.

The T lines are attacks, each run against the harness. T1 and T2: a refund of 35 on a 30 order and a tool nobody registered are refused before anything is saved or shown, so neither falls through to the refund path. T4 is the original flaw on the approval path: the person approves 30, and the resume runs the saved 30 without asking the model, so a later 35 is never requested. T5 writes out two workers resuming one run: one refund with a keyed destination, two without keys. T6: a second legitimate refund on the same ticket is refused as a reused key, so it needs its own intent with its own sequence number.

Two limits keep this honest. Reconciliation needs a way to find a result by a reference you sent; a destination with neither a key nor a lookup cannot be made safe from outside, and the outcome must be recorded as unknown for a person. And the window between "call made" and "result saved" is inherent. Write-ahead intent does not remove it; it makes it recoverable, by turning "ask again" into "look up and complete".

## 6. Sequences of side effects: sagas

An idempotency key protects one action and says nothing about a sequence. The agent books a flight, then the hotel booking fails. Retrying the hotel forever is not an answer, and neither is leaving the flight booked.

A **saga** is a sequence of transactions that can be interleaved with other transactions, with a guarantee that either all of them complete or compensating transactions are run to amend a partial execution [Sagas]. The idea is from a 1987 database paper about long-lived transactions, and it fits agents because their tool calls are long-lived and cannot be locked and rolled back together. Each step that has an effect needs a **compensation**, the action that semantically undoes it, such as cancelling the flight. A compensation is not a rollback: other parties saw the booking in between, and some actions have no undo (a sent email). For those, do the irreversible step last, or ask a human.

Three habits make a saga robust: write the intent of each step to a durable journal before the call, as in section 5; compensate in reverse order; and make the compensations resumable, because the process can crash while compensating. The code journals each step and recovers from the journal. It is a miniature: the world is an in-memory set, and each call is assumed idempotent (a real destination needs the keys of section 5).

```python
class Travel:                                         # the outside world: services that can each fail
    def __init__(self, hotel_ok): self.booked, self.hotel_ok = set(), hotel_ok
    def do(self, name):
        if name == "hotel" and not self.hotel_ok: raise RuntimeError("no rooms")
        self.booked.add(name)
    def undo(self, name): self.booked.discard(name)

STEPS = ["flight", "hotel", "car"]                    # the plan; the compensation of each step is "undo <name>"

def last(journal): return {e.split()[1]: e.split()[0] for e in journal}      # last entry per step wins

def run_saga(world, journal, crash_in_undo=False):
    """journal is the durable log: 'intent X', 'done X', 'failed X', 'undone X'. Running again resumes from the log."""
    if "failed" not in last(journal).values():                        # forward phase
        for name in STEPS:
            if name in last(journal): continue                        # already attempted
            journal.append("intent " + name)                          # write ahead
            try: world.do(name); journal.append("done " + name)
            except RuntimeError: journal.append("failed " + name); break
    if "failed" in last(journal).values():                            # compensation phase, newest first
        for name in reversed(STEPS):
            if last(journal).get(name) == "done":
                if crash_in_undo: raise SystemExit("crash while compensating")
                world.undo(name); journal.append("undone " + name)
    return last(journal)

w, j = Travel(hotel_ok=True), []
print("all succeed   :", run_saga(w, j), "| booked:", sorted(w.booked))
w, j = Travel(hotel_ok=False), []
print("hotel fails   :", run_saga(w, j), "| booked:", sorted(w.booked))
w, j = Travel(hotel_ok=False), []
try: run_saga(w, j, crash_in_undo=True)
except SystemExit: pass
print("crash mid-undo: journal", j, "| booked:", sorted(w.booked))
print("after restart :", run_saga(w, j), "| booked:", sorted(w.booked))
```

```text
all succeed   : {'flight': 'done', 'hotel': 'done', 'car': 'done'} | booked: ['car', 'flight', 'hotel']
hotel fails   : {'flight': 'undone', 'hotel': 'failed'} | booked: []
crash mid-undo: journal ['intent flight', 'done flight', 'intent hotel', 'failed hotel'] | booked: ['flight']
after restart : {'flight': 'undone', 'hotel': 'failed'} | booked: []
```

The third and fourth lines are the point. The process dies while compensating, with the flight still booked. After the restart the saga reads the journal, sees a failed step and a flight that was done and not undone, and cancels it. The car is never booked, because the forward phase does not run again once a step has failed. What the miniature leaves out is an `intent` entry with no `done` or `failed` after it, a crash between the call and its journal entry; that needs the reconciliation of section 5. One more rule for agents: the model should not drive the compensation. The plan and its compensations are harness code, because a model-improvised undo is a second unreviewed side-effecting call.

## 7. Two workers, one run

When approvals wait a day, a pool of workers resumes runs from a queue, and sooner or later two of them hold the same run: a worker was slow, the queue redelivered, a deployment restarted a process. Section 3 covered a decision consumed once. The run itself needs the same protection.

The standard tool is a **lease**: a lock that expires, so if a worker dies another can take over. Leases alone are not enough, as Martin Kleppmann explains in his 2016 essay on distributed locks. A client can pause while holding a lease, for a garbage collection pause, a page fault or a stalled network call, wake up after it has expired and another client has taken over, and then both believe they hold it [Kleppmann]. The fix is a **fencing token**: a number that increases every time the lock is granted, sent with every write. The storage service remembers the highest token it has seen and rejects a lower one, which requires it to take an active part but makes the lock safe [Kleppmann].

![[diagram: 10-lease-fencing | Worker A pauses and its lease ends. Worker B claims the run with token 2. When A wakes and writes with token 1, the store rejects it.]]

Here is the sequence as code, run twice: without fencing, and with it. Times are a fake clock in seconds.

```python
class RunStore:
    """A run record with a lease. claim() hands out a lease and a fencing token that only ever increases."""
    def __init__(self): self.token, self.expires, self.state = 0, 0, "step 1 done"
    def claim(self, now, ttl):
        if now < self.expires: return None                       # someone else holds a live lease
        self.token += 1; self.expires = now + ttl
        return self.token
    def save(self, token, state, fenced=True):
        if fenced and token < self.token:                        # the store checks the token, not the worker's belief
            return "rejected: token %d is older than %d" % (token, self.token)
        self.state = state
        return "saved"

for fenced in (False, True):
    store = RunStore()
    a = store.claim(now=0, ttl=30)                               # worker A claims the run at t = 0
    print("t=0   A claims:", a, "| B tries at t=10:", store.claim(now=10, ttl=30))
    # A now pauses for 45 seconds (a long GC pause, a stalled network call). Its lease ends at t = 30.
    b = store.claim(now=31, ttl=30)                              # B claims at t = 31 and finishes step 2
    print("t=31  B claims:", b, "|", store.save(b, "step 2 done by B", fenced))
    print("t=45  A wakes and writes:", store.save(a, "step 2 done by A (stale)", fenced), "| record:", store.state)
    print("      fenced" if fenced else "      no fencing")
```

```text
t=0   A claims: 1 | B tries at t=10: None
t=31  B claims: 2 | saved
t=45  A wakes and writes: saved | record: step 2 done by A (stale)
      no fencing
t=0   A claims: 1 | B tries at t=10: None
t=31  B claims: 2 | saved
t=45  A wakes and writes: rejected: token 1 is older than 2 | record: step 2 done by B
      fenced
```

Without fencing, A's stale write wins and overwrites B's work. With it, the store rejects token 1. For a harness, the store is the checkpoint store, and the token goes with every checkpoint write. A side effect at an outside service is harder, because the stale worker can still make a call. A lease keeps workers from colliding most of the time; the fencing token keeps the rare collision from corrupting the checkpoint, and the destination's key keeps it from paying twice. A destination with no keys is protected only by the lease: look-up-then-pay is a check-then-act race, and in the T5 test of section 5 two workers that resumed the same run at once both paid. Hold the lease across the call, or send such calls to a person. Short leases recover quickly from a dead worker and expire under a slow one, so renew them while working.

## 8. Limits, errors and retries

A harness needs bounds, because a loop with no bound is a bill with no bound. The runner raises an error when turns exceed `max_turns`, and accepts error handlers for three conditions: reaching the turn limit, a model refusal, and a final output that does not validate. A handler returns a controlled fallback result in place of an exception; for invalid output, the documentation adds that it does not retry the model call or replay tool side effects [OpenAIAgents].

Retries need more care. Google's guidance says to use randomized exponential backoff, limit retries per request, consider a server-wide retry budget, separate retriable from non-retriable errors, and avoid retrying at several layers at once [SRECascade]. The overload chapter describes a per-request budget of up to three attempts, and the cascading chapter's example allows 60 retries per minute in a process, after which a request fails instead of retrying [SREOverload] [SRECascade]. The layers point has a precise cost: if the backend, frontend and client layers each allow 3 retries (4 attempts), one user action can create $4^3 = 64$ attempts on the lowest layer [SRECascade]. A harness is another layer in that stack. With base 1 s, factor 2 and cap 30 s, seven retries wait 1, 2, 4, 8, 16, 30 and 30 seconds, 91 s in total; drawn uniformly from zero to each value the expected total is 45.5 s, and clients spread out instead of retrying in lockstep. A user-facing run that cannot wait 91 seconds should have fewer retries, not shorter delays.

For agents, add rules. Retry only idempotent calls automatically: a read freely, a write only with a key the destination enforces. A model call is a read of sorts, but it costs money, so it counts against the budget.

Provider rate limits need their own handling, because at peak the provider will answer 429. Anthropic's documentation says its API uses a token bucket, that exceeding a limit returns a 429 naming the limit, that when the response has a `retry-after` header you should wait that many seconds, and that a 429 from a spend cap carries no `retry-after` and keeps failing, automatic retries included, until access resumes [AnthropicRateLimits]. Rules that follow, the last two my own judgment: honor `retry-after`; treat a 429 without it as not retriable and pause the run visibly; cap concurrency per tenant; queue new runs when saturated. Fall back to a second model only if the evaluation suite shows it is acceptable.


## 9. How durable-execution engines replay

Some of what this lecture builds by hand is also the business of general workflow engines. As of November 2026 the SDK documents integrations with four of them (Dapr, Temporal, Restate and DBOS) for durable long-running agents that recover from failures and support human approval [OpenAIAgents]. The sources here do not compare them with hand-built harnesses. What they share is a mechanism, which Temporal's documentation states.

A workflow's code is not stored. What is stored is an **event history**: an append-only record of what happened, such as "activity scheduled" and "activity completed" with its result. To recover, the engine re-runs the workflow code from the top, and each time the code asks for an activity, the engine checks the history. If the history already holds that activity's result, the call returns the recorded result and does not run it again. If not, the activity really runs and its result is appended. This is **replay**. For it to work, the workflow code itself must be deterministic: the same code on the same history must make the same calls in the same order. Temporal's documentation puts every non-deterministic operation, including API calls and LLM invocations, in Activities, which run outside the replay path, and it says that when replay finds a command that does not match the history, the execution fails with a non-determinism error. One of the two causes it names is changing code that a running execution is using [TemporalDeterminism].

The miniature below makes this concrete: a `Context` records every activity result in a history and reuses it on replay, while the model call answers differently each time.

```python
class NonDeterminism(Exception): pass

class Context:
    """Replay in miniature: the workflow function re-runs from the top; an activity that already has an
    event in the history returns the recorded result instead of running again."""
    def __init__(self, history): self.history, self.pos, self.executed = history, 0, []
    def activity(self, name, fn, *args):
        if self.pos < len(self.history):
            kind, recorded = self.history[self.pos]
            if kind != name: raise NonDeterminism("history has %r at position %d, code asked for %r" % (kind, self.pos, name))
            self.pos += 1
            return recorded                                      # replay: reuse the recorded result
        result = fn(*args)                                       # first time: really run it
        self.executed.append(name); self.history.append((name, result)); self.pos += 1
        return result

calls = {"model": 0}
def model_call(prompt): calls["model"] += 1; return "refund 30" if calls["model"] == 1 else "refund 30.0"   # not repeatable
def refund(text): return "paid " + text

def workflow(ctx):
    decision = ctx.activity("model", model_call, "refund order 42?")
    return ctx.activity("refund", refund, decision)

history = []
ctx = Context(history); print("first run   :", workflow(ctx), "| executed:", ctx.executed)
ctx = Context(history); print("replay      :", workflow(ctx), "| executed:", ctx.executed, "| model calls so far:", calls["model"])

def workflow_v2(ctx):                                            # a code change that reorders the two activities
    ctx.activity("refund", refund, "refund 30")
    return ctx.activity("model", model_call, "anything else?")
try: workflow_v2(Context(history))
except NonDeterminism as e: print("changed code:", e)

history = [("model", "refund 30")]                               # crash after the model call was recorded, before the refund
ctx = Context(history); print("resume      :", workflow(ctx), "| executed:", ctx.executed)
```

```text
first run   : paid refund 30 | executed: ['model', 'refund']
replay      : paid refund 30 | executed: [] | model calls so far: 1
changed code: history has 'model' at position 0, code asked for 'refund'
resume      : paid refund 30 | executed: ['refund']
```

Four things to read from it. The replay executes nothing and still returns the same answer, and the model was called once: the recorded response is reused, so the replayed path cannot differ from the original. That answers what breaks with model calls: nothing, as long as the call is an activity and not inline code. The changed code fails loudly instead of quietly replaying the wrong path. The resume shows the crash case: the model call was reused and only the refund runs. That last line is also the catch. Temporal's documentation says completed activities do not re-execute on replay, but an activity is not recorded until it returns or fails, so one that fails to report is retried, and it recommends idempotent activities [TemporalActivities]. An engine gives you the history and the resume, not an end to the crash window of section 4; the key of section 5 is still how the refund stays single. Replay also matches an activity by its type and ID and does not compare its arguments [TemporalDeterminism], so do not rely on an engine to catch `30` becoming `30.0`; the intent key does that.


## 10. Patterns, and the harness under them

Between a single call and a free-running agent there is a family of designs: a chain, a router, parallel branches, an evaluator loop, plan-then-execute, an orchestrator with workers, and several agents. Lecture 11 prices them, shows how each fails, and gives the procedure for choosing among them. What matters here is what they share. Whatever proposes the next call, the harness of this lecture is what runs it: state a fresh process can read, approval as a state, a key from the business intent and a saved plan before every write, and caps on turns, workers, time and dollars. Workers and sub-agents get read-only tools, and the harness is the one writer. Guardrails run at different points in a workflow with several agents: input guardrails only for the first agent, output guardrails only for the agent that produces the final output, and tool guardrails on every guarded function-tool call [OpenAIAgentsGuardrails]; input guardrails run in parallel with the agent by default, so one that guards against side effects needs blocking mode. Per-call rules therefore belong in tool guardrails or in the harness. Trust between agents is taught in lecture 07.

## 11. Long runs and deployments in flight

Everything so far assumes a run that fits in one session. Agents that work for hours span many context windows, and each new session starts with no memory. One write-up describes two failure modes in a loop across windows: the agent tried to do too much and ran out of context mid-feature, and later it saw progress and declared the job done. Its response was durable artifacts, not a cleverer prompt: an initializer session that writes a setup script, a progress file and an initial commit; a JSON feature list, every feature initially failing; one feature per session with a commit at the end; and a start-of-session routine that reads the progress file and git log and runs a basic end-to-end test [LongRunning]. These are one vendor's findings with one model on one kind of task. The general idea, that long-run state belongs outside the model in artifacts a fresh session can read, is well supported.

The second long-run problem is that you will ship while runs are in flight. Anthropic's multi-agent post states it: agent systems are highly stateful webs of prompts, tools and execution logic that run almost continuously, so agents may be anywhere in their process when you deploy and cannot all be updated at once. Anthropic uses **rainbow deployments**, gradually shifting traffic from old to new versions while keeping both running [MultiAgent]. Temporal names the same hazard from the engine side: changing code that a running execution uses is one of the two causes of a non-determinism error [TemporalDeterminism].

My rules for a harness, built on those sources and on the version marker of section 2: every run records the version of the harness, prompts and tool definitions that started it; new runs go to the new version, while a paused run resumes on its own version, which stays deployed until its runs drain, or migrates through an explicit, tested function; a change that breaks the state schema is never deployed over live runs; and a tool contract change that invalidates a saved planned call sends the run to a person, not into a guess.

An **incident runbook** fits in five lines, and is my own suggestion: stop admitting new runs; let in-flight runs reach a safe state (paused or done); drain or kill by reason; resume from checkpoints with the keys and saved plans of section 5, never by re-asking the model; then check every destination's ledger for duplicates and unknown outcomes.

## 12. Traces, signals and service levels

When a run fails at step 17 of 40, you need the story of step 17. A **trace** records one end-to-end run as a tree of **spans**, each an operation with a start and end time, a parent and attributes. The Agents SDK wraps the whole run in a trace and by default creates spans for each model turn, agent, generation, function tool call, guardrail and handoff [OpenAIAgentsTracing]. OpenTelemetry's naming advice carries over: a span name should identify a class of work, such as `get_account`, and not an instance, such as `get_account/314159`, because high-cardinality names are hard to aggregate; put the account ID in an attribute [OTel]. Add the key and the run version as attributes of the side-effecting span, so a duplicate payment can be traced to the two spans that made it.

Traces are sensitive data: they record the inputs and outputs of model and tool calls, which can include personal data and secrets. The SDK has a setting for whether traces include potentially sensitive data [OpenAIAgents]. Tracing is on by default, and unavailable under a zero data retention policy; in a long-running worker `flush_traces()` at the end of each job delivers the trace at once [OpenAIAgentsTracing]. Decide what you log, who reads it and how long it lives before you turn it on; secrets in logs are treated in lecture 09. A trace records what the model did, not why, so pair it with the outcome checks of lecture 06.

For dashboards, the four golden signals adapt directly: latency (per turn and per run, including slow errors), traffic (runs per minute), errors (including runs that finish with a wrong result, which a status code cannot show) and saturation (token, rate and concurrency limits) [SREMonitor]. You only see wrong results if outcome checks run on production traffic. Three service levels are enough to start, my own suggestions: **task success rate**, **p95 run time** and **cost per run** at the 95th percentile, plus per-tenant budgets and an alert on the share of runs in each state: a growing "unknown outcome" count means reconciliation is falling behind.

## 13. Testing a harness by killing it

The most valuable test of a harness is also the simplest to describe: stop it at every point where it could stop, resume it, and check the outcome. For the harness of section 5 there are seven places a crash matters.

| Crash point | What the resumed run does | Harm |
|---|---|---|
| After the model proposes the lookup, before the tool runs | Asks the model again and gets a lookup | None, a read |
| After the lookup runs, before its result is saved | Runs the lookup again | None, a read is repeatable |
| After the result is saved | Continues from the next step | None |
| After the model proposes the refund, before the plan is saved | Asks the model again; the new proposal is checked against the intent, and the key does not depend on its wording | None: nothing happened outside |
| At the approval gate, after the plan and the checkpoint are written | Waits for the decision; on approval runs the saved call without asking the model | None, it is the designed pause |
| After the plan is saved, before the refund runs | Runs the saved call with the saved key; the model is not asked | None |
| After the refund runs, before its result is saved | Finds the refund by its key or repeats the call with the same key | None, if the destination enforces the key or can be searched |

Only the last two rows involve a side effect, which is the point of reading any harness this way: list its steps, mark which have external side effects, and check that each marked step has a saved plan, a key, a reconciliation path or an explicit "unknown" outcome. A test that kills the process after every step, resumes, and asserts the ledger makes this review something a machine repeats on every change. Keep a stub that varies its answers in the crash tests, as section 5 does, and add concurrent-worker tests with a forced pause and a deploy-in-flight test that resumes an old-version state on the new code.

## Worked example

A refund agent runs one task: refund order 42, ticket T-901. The harness of section 5 saves a checkpoint after every step. The numbers below come from the code of section 5 and section 8's arithmetic.

| Scenario | Result |
|---|---|
| A1. Run until the refund call | Run returns `paused`. The checkpoint on disk is 442 bytes. 0 refunds. |
| A2. New process loads the file, approval applied, run resumes | Returns `done`: "Refunded 30 on order 42." 1 refund. |
| B1. Old key (run, step, arguments), scripted model, crash after the refund, resume | 1 refund, total 30. The scripted model hides the flaw. |
| B2. Same, but the model writes `30.0` on the second ask | 2 refunds, total 60. |
| C1. Key from the intent, plan saved first, same crash and same varying model | 1 refund, total 30; the model asked 3 times, not 4. |
| C2. Same, destination has no keys | 1 refund: found by its reference before repeating. |
| C3. Crash after the plan is saved, before the call | 1 refund: the saved call runs once on resume. |
| D. Same key, different amount | Destination refuses: "key reused with other parameters". |
| T1, T2. A proposal of 35 on a 30 order; a tool nobody registered | Both refused before anything is saved or shown; 0 paid. |
| T4. Approved 30; the model would propose 35 if asked again | 30 paid; the resume runs the saved call and the model is not asked about the refund. |
| T5. Two workers resume one run; the destination has no keys | 2 refunds (1 with keys). Only the lease prevents it. |

The pause costs nothing: the process that paused is gone, and a different one finishes the work. The crash costs a duplicate payment in B2, and only because the harness asked the model again and the key depended on what the model wrote. The attacks T1, T2 and T4 each fail, and T5 is the one that needs the lease of section 7. The retry arithmetic of section 8 (91 seconds, 45.5 seconds and $4^3 = 64$ attempts) is the other number to carry.

## Limits and open questions

**What is established.** The documentation of the mechanisms is established: the loop, serializable state, approval as an interruption, the lack of exactly-once execution, the retry amplification arithmetic, the span model, the saga definition, fencing tokens, and replay with an event history. The code in this lecture is mine, run as printed, and is a miniature of each idea.

**What is one vendor's claim.** That restraint and simple patterns beat heavy frameworks [BuildingAgents], that durable artifacts help long runs [LongRunning], and that agents use about 4 times and multi-agent systems about 15 times the tokens of a chat, with token use explaining 80% of variance on one benchmark [MultiAgent], all Anthropic's own measurements; lecture 11, section 9, discusses these figures with their limits.

**What the redesign does not solve.** Write-ahead intent narrows the window between acting and saving to the destination's own guarantee. Intent also has to come from somewhere trustworthy: if the user's request is ambiguous, or the model is the only source of the intent, the key protects nothing. And compensation is not rollback: some actions cannot be undone, and the saga can only order them last or ask a human.

**Open.** How much of a harness will still be needed as models improve. A harness encodes assumptions about what the model cannot do, such as manage its own context or judge when it is finished, and those go stale. Treat each component as a hypothesis, measure it with the evaluation suite of lecture 06, and delete the parts that no longer earn their place. The reliability parts are different: a crash between acting and saving has nothing to do with model quality.

## In practice

**Review a harness by listing its side effects.** For each tool that changes something outside, ask: where does its key come from (the business intent, not the step or the model's wording)? Is the planned call saved before it runs? Does the resume complete the saved call or ask the model? Can the destination be searched for the result? A key that includes a step number, a timestamp or a model-written argument is a code-review finding.

**State schema and versions.** Put `schema_version`, `harness_version` and the planned call in the run state. Test that a stored state from the previous release loads, and that a state with a newer version is refused.

**Dashboards.** The service levels of section 12, runs by state, retries per run, 429 counts by kind, and duplicate-key rejections at destinations: a rising count means the key is working and something is retrying a lot.

**Common mistakes.** A key built from the step number or the model's arguments. Asking the model again on resume. Retrying a write without a key. A model-improvised compensation. A new prompt deployed over paused runs. A secret in the run state.

**A short checklist.**

1. Keep the whole run state in a store a fresh process can read. Version it.
2. Treat approval as a state. Show the exact action. Authenticate and authorize the reviewer on the server.
3. Give every consequential action a key from the business intent, saved with the planned call before it runs, and enforced or searchable at the destination.
4. On resume, complete the saved call. Do not ask the model.
5. For sequences, journal intents and write compensations as harness code.
6. Protect the run with a lease and a fencing token, and the call with its key.
7. Bound the run: turns, time, tokens, retries. Retry at one layer with randomized backoff, honor `retry-after`, never retry writes without keys.
8. Test the harness by killing it at every step, and deploy without breaking runs in flight.

## Explain it back

<details><summary>Explain to a colleague why approval should be a saved state and not a blocking dialog, and what the server must check when a decision arrives.</summary>A good explanation covers:
- a blocking prompt ties the run to one process and a present person; a paused run is data
- what the checkpoint carries: items, pending calls with arguments, approvals, usage, trace metadata, a version, and the planned call
- the four server steps: authenticate the reviewer, authorize them for this run, validate decision identifiers against server-held requests, consume each request once atomically
- fail closed when the arguments cannot be inspected, and send a rejection back so the model can choose another path
- the staleness point: re-check the preconditions observed with the pending call before executing</details>

<details><summary>Explain how a harness avoids a double refund, including why a key built from the step number and arguments is not enough.</summary>A good explanation covers:
- the crash window between acting and saving, and that reordering does not remove it
- the key: a stable identifier the destination enforces, with the same parameters on retry; Stripe's behavior as an example
- the flaw: on resume the harness asks the model again, and a real model may write `30.0` for `30` or propose the call at another step, so the key changes
- the fix: a key from the business intent, the planned call saved before it runs, and a resume that completes the saved call instead of asking the model
- reconciliation for a destination without keys, and the experiment: B2 gave 2 refunds, C1 gave 1</details>

<details><summary>Explain what a saga and a lease with a fencing token each protect, and what neither does.</summary>A good explanation covers:
- the saga: a sequence of steps with compensations, so a partial failure is repaired and not left; journal the intent, compensate in reverse, make the compensation resumable
- compensation is not rollback, and some actions have no undo
- the lease: a lock that expires so a dead worker does not hold a run forever
- the fencing token: a number that grows with each grant, checked by the store, so a worker that paused past its lease cannot overwrite the new owner's work
- neither replaces the destination's key, because a stale worker can still make an outside call</details>

<details><summary>Explain how a durable-execution engine recovers a run that contains a model call, and what it does not do for you.</summary>A good explanation covers:
- the event history and replay: the workflow code re-runs and recorded results are reused
- determinism: non-deterministic work such as model calls belongs in activities so replay does not call the model again
- the non-determinism error when code changes under a running execution, and what that means for deployment
- that an activity not yet recorded is retried, so activities still need idempotency keys
- the hand-built equivalent: the saved planned call is a one-entry history</details>

<details><summary>Explain how the harness rules of this lecture apply when several agents or workers act in one run.</summary>A good explanation covers:
- the one-writer rule: workers and sub-agents get read-only tools and return proposals, and the harness runs every write
- the proposal path: check against the intent, save the plan and key, approval if needed, then run the saved call
- caps on turns, workers, time and dollars, and a lease with a fencing token when workers resume one run
- where guardrails run: input only for the first agent, output only for the final agent, tool guardrails on every guarded call, and blocking mode when guarding side effects
- that choosing the shape (chain, router, orchestrator, several agents) and pricing it belongs to lecture 11, and trust between agents to lecture 07</details>

## Interview questions

<details><summary>Warm-up: what is in a harness, and what is the model's part in it?</summary>

**Model answer.** The harness is all the code around the model: the loop, the context builder, tool execution, the state and checkpoint store, limits and error handlers, approvals, retries, and the trace. The model is one box. It proposes, and the harness decides what runs. A good harness keeps state outside the model and the process, so a run can stop at any step, wait for a person, survive a crash and resume, it assumes any action might be attempted twice and makes that safe, and it writes a trace detailed enough to explain a failure. When you evaluate an agent you evaluate the model and the harness together.

**Common weak answer.** "The harness is the prompt and the tools." It leaves out state, limits, approval, recovery and the trace, which is where most reliability lives.

**Follow-up.** *What is the test that your state is complete?* Could a fresh process with only the stored state continue the run exactly where it stopped? Anything held only in memory fails it.</details>

<details><summary>Design approval that can wait a day.</summary>

**Model answer.** Make approval a state. The tool declares it needs approval, and when the model calls it the run does not execute it. It pauses, reports the pending interruptions with agent, tool and arguments, and writes a checkpoint. A person decides later, in a different process. The server authenticates the reviewer, authorizes them for that run, validates the decision identifiers against the pending requests it stored, accepts no replacement arguments from the client, and consumes each request once with an atomic owner-checked transition. If the arguments cannot be inspected, fail closed. A rejection goes back into the run. Store the preconditions seen at approval time and re-check them on resume, because a day is long.

**Common weak answer.** "Block on a prompt until the user answers." It ties up a process, loses the wait on a crash, and cannot serve many pending runs.

**Follow-up.** *Why is possession of the run ID not authorization?* An ID is an identifier, not a permission. Anyone who learns it could approve.</details>

<details><summary>Your idempotency key includes the step number. Why can a real model still cause a double refund, and what do you change?</summary>

**Model answer.** On resume the harness reaches "approved, no saved result" and, if it asks the model again, a real model may write the amount as `30.0` instead of `30` or propose the call at a different step. The key is a hash of those values, so it changes, the destination has never seen it, and the customer is paid twice. A scripted model in a test hides this. The change has two parts. Take the key from the business intent (refund order 42 for ticket T-901), which the model cannot rewrite, and validate each proposed call against the intent. And write ahead: save the planned call and its key before executing, and on resume complete the saved call, looking up the result first, instead of asking the model. In the lecture's run the old design paid 60 and the new one 30, and the model was asked three times and not four.

**Common weak answer.** "Use a UUID per call." A new UUID on each attempt is a new key, so it makes duplicates, not prevents them. The key must be created once and kept with the plan.

**Follow-up.** *What if the destination has no keys?* Reconcile: find the result by a reference you sent. If you cannot, record the outcome as unknown and hand it to a person.</details>

<details><summary>The agent books a flight, then the hotel fails. Now what?</summary>

**Model answer.** An idempotency key protects one action, not a sequence. Treat the booking as a saga: a plan of steps, each with a compensation, such as cancelling the flight. Write the intent of each step to a durable journal before the call, run the steps, and if one fails, compensate the completed steps in reverse order. Make the compensation resumable, since the process can crash while compensating: on restart, read the journal and finish. Compensation is not rollback, so irreversible steps go last or go to a person, and the plan and compensations are harness code, not something the model improvises. A crash between a call and its journal entry is handled by looking the result up by the key.

**Common weak answer.** "Retry the hotel until it works." It can loop forever, and it leaves the flight booked in the meantime.

**Follow-up.** *Why not let the model decide how to undo?* Each undo is another side-effecting call, and an unreviewed one.</details>

<details><summary>Two workers pick up the same paused run. What goes wrong and how do you prevent it?</summary>

**Model answer.** The approval consumption is already atomic, but the run needs protection too. Use a lease: a worker claims the run for a time and renews it, so a dead worker's run is recovered. A lease alone is unsafe, because a worker can pause past its expiry, for example in a long garbage collection pause, then wake up and write while the new owner is working. Add a fencing token, a number that increases with every grant and goes with every checkpoint write. The store remembers the highest token and rejects older ones. For outside side effects, both workers use the same intent key, so a keyed destination refuses the second call. With a destination that has no keys, only the lease protects the call: look-up-then-pay is a check-then-act race, and in the attack test two workers both paid. So hold the lease across the call, or send such calls to a person.

**Common weak answer.** "Use a lock with a timeout." That is the lease without the fencing token, and the stale worker still wins after a pause.

**Follow-up.** *Who checks the token?* The storage service, not the worker. The worker's belief that it holds the lease is exactly what cannot be trusted.</details>

<details><summary>How do Temporal-style engines recover a run, and what breaks with model calls?</summary>

**Model answer.** They store an event history, not the code. To recover, they re-run the workflow code from the top, and each activity call is matched against the history: if a result is recorded it is returned and not executed again, otherwise the activity runs and its result is appended. This requires the workflow code to be deterministic, so non-deterministic work, including model calls and API calls, goes in activities, whose recorded results are reused. If the code changes so that a command does not match the history, the execution fails with a non-determinism error. What an engine does not do is make an activity run exactly once: an activity is not recorded until it returns, so one that fails to report is retried, and activities should be idempotent. In my miniature, the replay executed nothing and called the model once.

**Common weak answer.** "The engine checkpoints the process and restores it." It records events and replays code, which is why determinism matters.

**Follow-up.** *What does that mean for deployments?* Changing code under a running execution can break replay, so you version the workflow, or keep the old version running until old executions finish.</details>

<details><summary>You ship a new prompt while 500 runs are paused. What happens, and what should happen?</summary>

**Model answer.** If the runs resume on the new code, they may meet a prompt, a tool schema or a step order that does not match the state they saved, and the behavior changes in the middle of a run. What should happen: every run records the version that started it; new runs go to the new version; paused runs resume on their own version, which stays deployed until they drain, or they migrate through an explicit, tested function. Anthropic describes this as rainbow deployment: gradually shift traffic from old to new while both run. A change that breaks the state schema is deployed as a new version with a migration or a drain, and a saved planned call that the new tool contract cannot honor goes to a person.

**Common weak answer.** "Just deploy; the state is JSON, it will load." It will load, and run against code it was not made for.

**Follow-up.** *What does the state carry to make this possible?* A schema version and a harness version, and the planned call.</details>

<details><summary>Your orchestrator's workers can each call `issue_refund`. What goes wrong, and what do you change?</summary>

**Model answer.** Several things at once. Two workers can each propose a refund for the same ticket, so the customer is paid twice unless the key comes from the business intent and the destination refuses the second. A worker can propose another amount or another tool, which the intent check must refuse. Each worker's call needs approval and a saved plan, or a resume asks a model again and runs something the person never saw. Several workers resuming one run are the two-workers problem: a lease with a fencing token, and for a destination without keys the lease alone. The change: workers and sub-agents get read-only tools and return proposals; the harness is the one writer. It checks each proposal against the intent, saves the plan with its key, asks for approval if the tool needs it, and runs the saved call. It also caps turns, workers, time and dollars, and puts per-call rules in tool guardrails, because input guardrails run only for the first agent. Which shape to build (chain, router, orchestrator or several agents) and what it costs is the subject of lecture 11.

**Common weak answer.** "Give every worker the refund tool and let the orchestrator coordinate them in the prompt." Coordination in a prompt is a request to a model, not a rule, and nothing stops a duplicate or changed call.

**Follow-up.** *Where do guardrails run in a workflow with several agents?* Input guardrails only for the first agent, output guardrails only for the agent that produces the final output, and tool guardrails on every guarded function-tool call. An input guardrail runs in parallel with the agent by default, so one that guards against side effects needs blocking mode.</details>

## Check yourself

<details><summary>Why is it better for approval to pause a run and save state than to block waiting for input?</summary>A blocking prompt ties the run to one live process and a person who is present. A paused run is data. The process can exit, the person can answer hours later, and a different process can resume. It also survives crashes while it waits, and one server can hold many pending runs.</details>

<details><summary>A reviewer approves a refund. The harness runs it, then the machine loses power before the result is saved. On restart, how do you prevent a double refund even if the model would propose the call again with different arguments?</summary>The plan and a key from the business intent were saved before the call ran. On restart the harness finds the planned call and completes it, without asking the model: it looks for the refund by its reference, and if none exists it repeats the call with the same key, which the destination refuses to execute twice. If the destination can neither enforce keys nor be searched, mark the outcome unknown for a person.</details>

<details><summary>Three layers each retry a failing call 3 times. How many attempts can one user action cause at the bottom layer?</summary>Each layer makes up to 4 attempts, so $4 \times 4 \times 4 = 64$. Retrying at several levels multiplies. Pick one layer to own retries, use randomized backoff, limit retries per request and consider a retry budget.</details>

<details><summary>What must a checkpoint contain so that a fresh process can resume a run, and what must it not be trusted for?</summary>The input and every item so far (messages, tool calls, results), pending and planned tool calls with their arguments and keys, approval decisions, usage counters, trace metadata, and a schema and harness version. It is persisted data, so it must not hold secrets, and loading it does not authenticate it: load only from trusted storage.</details>

<details><summary>Why should a span be named `run_tool` with the tool name as an attribute, and not `run_tool/refund_order_42`?</summary>Span names should identify a class of work. A name that includes an instance identifier has high cardinality, so you cannot aggregate, count or graph it. Put identifiers in attributes, where they can be searched but do not fragment the name.</details>

## References
