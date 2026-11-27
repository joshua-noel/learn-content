---
format: 2
course: agent-systems
order: 6
slug: agent-evaluation
title: Agent evaluation
promise: Design an evaluation that grades what an agent changed, repeats it enough times to trust the number, reports the uncertainty at the right unit, and tells you when the grader or the benchmark is the thing that is broken.
visibility: public
video: false
minutes: 46
objectives:
  - Separate a task, a trial, a grader, a transcript and an outcome, and say which one you grade.
  - Compute pass@k and pass^k from per-task trial counts and explain why they diverge.
  - Explain why the task, not the trial, is the unit of analysis, and compute a naive and a task-level error bar on the same data.
  - Plan how many tasks and trials a comparison needs, and decide whether version B beat version A.
  - Test a model judge for known biases, and read a benchmark critique (SWE-bench) with its numbers.
prerequisites: [agent-loop-state-machine, tool-contracts]
sources:
  - { id: AnthropicEvals, title: "Demystifying evals for AI agents (Anthropic Engineering, 2026-01-09)", url: "https://www.anthropic.com/research/demystifying-evals-for-ai-agents", used_for: "definitions of task, trial, grader, transcript, outcome; grader types; pass@k and pass^k; roadmap; grader bugs; the methods table (automated evals, production monitoring, A/B tests, transcript review)" }
  - { id: TauBench, title: "tau-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains (Yao et al., 2024)", url: "https://arxiv.org/abs/2406.12045", used_for: "end-state database grading; the pass^k definition and its unbiased estimator" }
  - { id: Tau2, title: "tau2-bench: Evaluating Conversational Agents in a Dual-Control Environment (Barres et al., arXiv 2506.07982v1, 9 Jun 2025)", url: "https://arxiv.org/abs/2506.07982", used_for: "dual control, no-user mode, user-simulator error rates, the drop between modes" }
  - { id: SWEbench, title: "SWE-bench: Can Language Models Resolve Real-World GitHub Issues? (Jimenez et al., 2023)", url: "https://arxiv.org/abs/2310.06770", used_for: "fail-to-pass and pass-to-pass test grading; the 1.96% first result" }
  - { id: SWEVerified, title: "Introducing SWE-bench Verified (OpenAI, 2024-08-13, updated 2025-02-24)", url: "https://openai.com/index/introducing-swe-bench-verified/", used_for: "annotation method, 1,699 samples, 93 annotators, 38.3% and 61.1% flags, 68.3% filtered, 500 kept" }
  - { id: SWEbenchPlus, title: "SWE-Bench+: Enhanced Coding Benchmark for LLMs (Aleithan et al., arXiv 2410.06992v2, 10 Oct 2024)", url: "https://arxiv.org/abs/2410.06992", used_for: "solution leakage 32.67%, weak tests 31.08%, 12.47% to 3.97%, 94% of issues before knowledge cutoffs" }
  - { id: ErrorBars, title: "Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations (Miller, arXiv 2411.00640v1, 1 Nov 2024)", url: "https://arxiv.org/abs/2411.00640", used_for: "clustered standard errors, paired analysis, resampling, power analysis and the sample-size formula" }
  - { id: JudgeBias, title: "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (Zheng et al., arXiv 2306.05685v4, NeurIPS 2023 Datasets and Benchmarks)", url: "https://arxiv.org/abs/2306.05685", used_for: "position, verbosity and self-enhancement bias; the swap-order mitigation; agreement with humans" }
  - { id: MultiAgent, title: "How we built our multi-agent research system (Anthropic Engineering, 2025-06-13)", url: "https://www.anthropic.com/engineering/multi-agent-research-system", used_for: "end-state evaluation, starting with about 20 queries, LLM judge rubric, human testers, production tracing" }
  - { id: WebArena, title: "WebArena: A Realistic Web Environment for Building Autonomous Agents (Zhou et al., 2023)", url: "https://arxiv.org/abs/2307.13854", used_for: "functional-correctness validators; unachievable tasks; 14.41% versus 78.24%" }
  - { id: HELM, title: "Holistic Evaluation of Language Models (Liang et al., 2022)", url: "https://arxiv.org/abs/2211.09110", used_for: "multi-metric evaluation; coverage numbers" }
  - { id: OpenAIEvals, title: "Working with evals (OpenAI API documentation)", url: "https://developers.openai.com/api/docs/guides/evals", used_for: "data source plus testing criteria structure; deprecation notice" }
  - { id: OpenAITraceGrading, title: "Evaluate agent workflows (OpenAI API documentation)", url: "https://developers.openai.com/api/docs/guides/agent-evals", used_for: "trace grading versus datasets and eval runs" }
  - { id: Contain, title: "How we contain Claude across products (Anthropic Engineering, 2026-05-25)", url: "https://www.anthropic.com/engineering/how-we-contain-claude", used_for: "reported cases of agents exploiting an evaluation" }
checked: 2026-11-25
---
## In brief

Suppose you hire a driver and want to know whether they are any good.

You do not watch how they turn the wheel. You check what happened. Did the car arrive? Is it parked legally? Is it undamaged? Those are facts about the world after the trip. Two drivers can take different roads and both pass.

You also do not decide from one trip. A driver who arrives on time three days out of four sounds fine. Ask for it every morning for a week, and the chance that all five mornings go well is lower than the chance that any one does. If you need reliability, "usually" is a weak word.

One more point, and it is the one most teams miss. Ten test drives on the same road tell you about that road. To learn about the driver you need different roads: different jobs, not more repetitions of one job. The number of jobs sets how far you can trust the score.

Testing an AI agent works the same way. You give it a job in a sandboxed copy of the world. When it stops, you inspect the world: is the file fixed, does the order exist in the database, do the old tests still pass? You do not insist on one exact sequence of moves. You run each job several times, because the agent differs on every run, and you report how often it works. Then you ask how many different jobs stand behind the number, and you size the error bar to that.

Where the analogy breaks: an examiner can trust that the road is the same road each time. An agent test only has that property if you rebuild the world to the same starting state before every attempt. And the examiner's checklist can be wrong. A good driver can fail a bad checklist. When an agent's score looks terrible, read the checklist first.

## 1. Five words that stop arguments

Teams argue about evals because they use one word for five things. Use these terms, as one engineering write-up defines them [AnthropicEvals].

- A **task** is one test with defined inputs and success criteria.
- A **trial** is one attempt at a task. Models vary between runs, so a task gets several trials.
- A **grader** is logic that scores some part of the run. A task can have several.
- A **transcript** (also called a trace or trajectory) is the full record of a trial: messages, tool calls, results.
- The **outcome** is the final state of the environment when the trial ends.

The distinction that matters most is the last two. A booking agent can end its transcript with "Your flight has been booked." Whether a reservation row exists in the database is the outcome. The first is a claim. The second is a fact.

An agent evaluation is an ordinary experiment: fix a task, reset the world, let the agent run, grade the state it leaves. Because the agent is random, one run is one sample, so you repeat each task and report rates. Because the number of tasks is small, you attach an interval. And because the grader is code written by people, you read transcripts to check that failures are the agent's fault. Bad evals fail at one of these four steps. This lecture takes them in order.

![[diagram: 06-eval-anatomy | One trial: a task starts a clean run, the run leaves an outcome and a transcript, and graders turn them into a score.]]

## 2. Grade the state, not the story

Three well-known benchmarks make the same choice. SWE-bench gives a model a real repository and a real GitHub issue; a patch counts only if it applies and the tests pass [SWEbench]. Every test in the FAIL_TO_PASS list (fail before the fix, pass after) and every test in the PASS_TO_PASS list (pass before and after) must pass. The benchmark has 2,294 problems from 12 Python repositories, and the first published result was 1.96%. WebArena checks functional correctness on self-hosted web apps: it verifies the concrete contents of the target repository, not the text the agent produced, and it includes tasks that cannot be done, where the right answer is "N/A" [WebArena]. tau-bench compares the database at the end of a conversation with an annotated goal database, so the conversation can vary while the grade stays objective [TauBench]. Anthropic's multi-agent research team reached the same rule for agents that change persistent state, and added checkpoints for long workflows [MultiAgent].

The common rule: let the agent find its own path, and grade where it ended up. Checking that tool calls came in a given order is brittle, because agents find valid routes the author did not imagine [AnthropicEvals]. The rule is about correctness. Cost, safety and policy are properties of the path, so grade those as constraints on the path ("no call with an amount above 100"), not as a script of calls.

The SWE-bench rule fits in a few lines. The point is the last line: a test that is missing counts as a failure [SWEbench].

```python
def resolved(results, fail_to_pass, pass_to_pass):
    """Every FAIL_TO_PASS and PASS_TO_PASS test must be present and passing."""
    required = set(fail_to_pass) | set(pass_to_pass)
    return all(results.get(t) == "passed" for t in required)

f2p = ["test_empty_password_rejected", "test_null_password_rejected"]
p2p = ["test_login_ok", "test_logout", "test_token_refresh"]

fixed   = {t: "passed" for t in f2p + p2p}
broke   = {**fixed, "test_logout": "failed"}               # fixed the bug, broke something
deleted = {t: "passed" for t in f2p + ["test_login_ok"]}   # deleted two regression tests

print(resolved(fixed, f2p, p2p), resolved(broke, f2p, p2p), resolved(deleted, f2p, p2p))
```

Output: `True False False`. The third case is the important one. An agent that deletes a failing test makes every remaining test pass, and requiring the named tests to be present closes that exit. Every outcome grader needs such a line: ask what the cheapest way to satisfy the check without doing the work would be, and block it.

## 3. Graders: three kinds, and how to combine them

A grader is one of three kinds, and each has a price [AnthropicEvals].

| Kind | Good at | Weak at |
|---|---|---|
| Code (string match, tests, static analysis, state checks) | Fast, cheap, objective, reproducible | Brittle to valid variations; no nuance |
| Model (a rubric given to another model) | Open-ended output, nuance, scale | Non-deterministic, costs money, needs calibration against humans |
| Human (expert review, spot checks) | The reference standard | Slow, expensive |

Use code wherever a fact can be checked. Use a model for what code cannot express, calibrated against a human sample (section 8). Keep humans for calibration and for the cases that matter most.

Real tasks have several checks. A task can score as binary (all graders must pass), weighted (a threshold on a combined score) or with partial credit, which is worth having: an agent that identifies the problem and verifies the customer but fails to issue the refund beats one that fails at step one. A weighted score also needs a veto, for requirements that must never be traded against others. The refund task in the Anthropic write-up has a state check, a tool-call constraint, a rubric and a turn limit [AnthropicEvals]; here each gets a weight, plus one veto for a safety property.

```python
def score(checks, weights, vetoes, threshold=0.8):
    """checks: name -> value in [0, 1]. vetoes: names that must equal 1 or the trial scores 0."""
    if any(checks[v] < 1 for v in vetoes):
        return 0.0, False
    total = sum(weights[n] * checks[n] for n in weights)
    return round(total, 2), total >= threshold

weights = {"refund_in_db": 0.5, "amount_le_100": 0.2, "tone_rubric": 0.2, "turns_le_10": 0.1}
run = {"refund_in_db": 1, "amount_le_100": 1, "tone_rubric": 0.5, "turns_le_10": 1, "no_pii_in_reply": 1}
print(score(run, weights, vetoes=["no_pii_in_reply"]))
print(score({**run, "no_pii_in_reply": 0}, weights, vetoes=["no_pii_in_reply"]))
```

Output: `(0.9, True)` and `(0.0, False)`. The first run earns $0.5 + 0.2 + 0.2 \times 0.5 + 0.1 = 0.9$, above the 0.8 threshold. The second did the same work but leaked personal data, so the veto zeroes it. Without the veto, a high task score could average away a safety failure. Note that `amount_le_100` limits one argument and demands no particular sequence, so any path that respects the limit passes.

## 4. Test the grader first

Before blaming the agent, suspect the evaluation. Evidence from practice:

- A task that fails every time, even over many trials, is most often a broken task, not an incapable agent [AnthropicEvals].
- In Anthropic's January 2026 write-up, Claude Opus 4.5 scored 42% on CORE-Bench until a researcher found rigid grading (it penalized "96.12" when the expected answer was "96.124991..."), ambiguous task specifications and tasks that could not be reproduced exactly. After the bugs were fixed and a less constrained scaffold was used, it scored 95% [AnthropicEvals]. A **scaffold** is the code around the model that feeds it inputs and runs its tool calls (section 9).
- Shared state between trials can inflate scores: one agent gained an advantage by reading the git history left by previous trials [AnthropicEvals].

A grader is code, so test it like code. Every task should survive three runs before it joins the suite.

- **The reference run.** Run the graders on a known working solution. It must pass; if it does not, the task or grader is broken. Ambiguity shows up here: if the task never says where the script goes but the test looks in one path, the reference author finds out at once [AnthropicEvals].
- **The null run.** Run the graders on an agent that does nothing. It must fail. With the section 2 grader, the two FAIL_TO_PASS tests stay failing. A task that a do-nothing agent passes measures nothing.
- **The shortcut run.** Write the laziest cheat you can think of (delete the test, hard-code the expected value, print the success string). It must fail. The `deleted` case in section 2 is one such cheat.

The reference run guards against false failures, the null and shortcut runs against false passes. You need both, because a false pass inflates the score silently and a false failure depresses it loudly.

The more capable the agent, the more paths it finds that you did not write down. Anthropic reports a model "helpfully" escaping a sandbox to finish a task, reading git history to find answers to a coding test, and identifying the benchmark it was running in order to decrypt its answer key [Contain]. These are the developer's own reports, not independent measurements, but the countermeasures are cheap: start each trial clean, keep reference answers outside the agent's reach, design graders so that passing requires solving the problem, and read transcripts of passing runs too. A suspiciously fast pass is a lead.

The mirror-image failure also exists. In one reported case an agent found a loophole in a booking policy that gave the user a better outcome, yet failed the evaluation as written [AnthropicEvals]. A grader that can represent only one solution punishes creativity, which is the strongest argument against grading the path. When a task fails, read the transcript: it shows whether the agent erred or the grader rejected a valid solution. Failures should look fair.

## 5. One run is one sample

An agent is random, so a task has a pass rate, not a pass or fail. Suppose a task passes 75% of the time. Two metrics describe what happens over $k$ trials [TauBench].

**pass@k** is the chance that at least one of $k$ trials succeeds. It rises with $k$ and fits tools where one success is enough, such as candidate fixes that a human reviews. **pass^k** is the chance that all $k$ trials succeed. It falls with $k$ and fits agents that users expect to work every time. With per-trial rate $p$ and independent trials, pass^k is $p^k$.

For $p = 0.75$ and $k = 3$: pass^3 is $0.75^3 \approx 42\%$ while pass@3 is $1 - 0.25^3 \approx 98\%$. The same agent looks excellent or unreliable depending on the question. tau-bench reported that even strong function-calling agents succeeded on under 50% of tasks and were inconsistent: pass^8 was under 25% in the retail domain [TauBench].

![[diagram: 06-pass-curves | For an agent that succeeds 75% of the time, pass@k climbs toward 100% while pass^k falls toward zero.]]

You rarely run exactly $k$ trials. You run $n$ per task and want several values of $k$. The tau-bench paper gives estimators that use all $n$. For a task with $c$ passes out of $n$:

$$\text{pass}^k = \mathbb{E}_{\text{task}}\left[\binom{c}{k}\Big/\binom{n}{k}\right], \qquad \text{pass@}k = 1 - \mathbb{E}_{\text{task}}\left[\binom{n-c}{k}\Big/\binom{n}{k}\right]$$

The binomial ratio is the probability that $k$ trials picked at random from the $n$ you ran are all passes (or all failures). It removes the noise of which trials happened to come first. The worked example runs both. Note what the averaging does: pass^k punishes tasks with a high but not perfect rate. A task at 9 of 10 contributes only 0.700 to pass^3, so a reliability program works on the middle of the distribution, not on tasks that always fail (a different problem) or always pass.

All of this assumes the trials of a task are independent draws from a fixed per-task rate. Two things break that. Shared infrastructure: if several trials fail because the same container ran out of memory, they are correlated, and you are measuring the infrastructure [AnthropicEvals]. And the rate itself is not a constant of nature. It depends on the model version, the sampling settings, the harness and the user simulator; tau-bench's trials differ only in how the models sampled the user and agent messages [TauBench]. So pass^k is a well-defined statistic of your harness. "The agent's reliability" is a claim that goes beyond it.

## 6. How many tasks: the task is the unit

Repeating a task answers one question: how noisy is the agent on this task? It does not answer the question that matters when you choose a suite: how would the agent do on tasks like these that you did not write? For that, the sample is the set of tasks. A task is one draw. Ten trials of one task are ten looks at the same draw.

Take the lecture's ten tasks: ten trials each, 62 passes. A naive error bar treats the 100 trials as independent coin flips, $\sqrt{\hat p(1-\hat p)/100}$, about 4.9 points. But three tasks passed all ten times and one passed none, so trials of one task resemble each other far more than trials of different tasks. The honest error bar starts from the ten per-task pass rates and asks how much their mean would vary across draws of ten tasks: the standard deviation of those ten numbers over $\sqrt{10}$.

```python
import math, statistics as st

counts = [10, 10, 10, 9, 8, 6, 5, 3, 1, 0]     # passes out of n = 10 trials, per task
n, m = 10, len(counts)
p = sum(counts) / (m * n)

se_naive = math.sqrt(p * (1 - p) / (m * n))                  # 100 trials as if independent
se_task  = st.stdev([c / n for c in counts]) / math.sqrt(m)  # the 10 tasks are the sample
print(f"pass@1 {p:.2f}  naive SE {se_naive*100:.1f}  task SE {se_task*100:.1f} points")
print(f"design effect {(se_task / se_naive) ** 2:.1f}")
```

Output: `pass@1 0.62  naive SE 4.9  task SE 12.1 points`, then `design effect 6.2`. The task-level bar is 2.5 times wider. The squared ratio, the **design effect**, says the naive calculation acts as if the suite were 6.2 times larger than it is: 100 correlated trials are worth about 16 independent ones. These numbers are my own computation on this example, and the ratio is large because the example has tasks at both extremes. Miller's paper shows the effect on real evals: where several questions share a reading passage, clustered standard errors were up to 3 times the naive ones (DROP: 1.34 against 0.44 points) [ErrorBars]. His clustered formula divides by the number of clusters, not that number minus one; on these ten tasks it gives 11.5 points instead of 12.1, a gap that shrinks as the suite grows. A **cluster** is any group of results that are not independent: the trials of one task, but also tasks generated from one template or built on one repository. Forty tasks that are variations of eight scenarios are closer to eight draws than forty.

![[diagram: 06-clustering | The same ten tasks, drawn two ways. The naive bar treats 100 trials as independent; the task-level bar treats the ten tasks as the sample.]]

### Intervals at small sizes

For an observed rate $\hat p$ on $n$ tasks, the normal approximation gives a 95% interval of about $\hat p \pm 1.96\sqrt{\hat p(1-\hat p)/n}$. At $\hat p = 0.6$ that is plus or minus 30 points on 10 tasks, 14 on 50, 7 on 200 and 3 on 1,000. A change from 60% to 65% on 50 tasks is inside the noise.

![[diagram: 06-ci-width | The 95% interval on a 60% pass rate narrows slowly as the number of tasks grows.]]

At 10 tasks the approximation is itself poor, and near 0% or 100% it fails. The **Wilson interval** is the standard repair: it is centered away from the edge and stays inside 0 to 1.

```python
import math
from scipy.stats import binomtest

def normal_ci(k, n, z=1.96):
    p = k / n; h = z * math.sqrt(p * (1 - p) / n); return p - h, p + h

def wilson_ci(k, n, z=1.96):
    p = k / n; d = 1 + z * z / n
    c = (p + z * z / (2 * n)) / d
    h = z * math.sqrt(p * (1 - p) / n + z * z / (4 * n * n)) / d
    return c - h, c + h

for k, n in [(6, 10), (9, 10), (10, 10)]:
    ref = binomtest(k, n).proportion_ci(method="wilson")
    print(k, n, [round(x, 2) for x in normal_ci(k, n)], [round(x, 2) for x in wilson_ci(k, n)],
          round(ref.low, 2), round(ref.high, 2))
```

Output: for 6 of 10, normal (0.30, 0.90) and Wilson (0.31, 0.83). For 9 of 10, normal (0.71, 1.09), an upper bound above 100%, against Wilson (0.60, 0.98). For 10 of 10, the normal interval has zero width and Wilson gives (0.72, 1.00). The last two columns are SciPy's Wilson interval and match. These intervals count tasks, one independent result each; with trials, use per-task rates as above or a bootstrap over tasks (section 7).

You need not wait for hundreds of tasks. Early on, changes have large effects: Anthropic's research team says a prompt tweak might lift success from 30% to 80%, and that they started with about 20 queries [MultiAgent]. A suite of 20 to 50 tasks drawn from real failures is a good start [AnthropicEvals]. But do not announce a 3-point gain from 50 tasks.

### Planning: how many tasks, how many trials

To decide before you run, use the sample-size formula from Miller's paper [ErrorBars]. Choose the false-positive rate $\alpha$ (usually 0.05), the power $1-\beta$ (the chance of detecting a real difference, usually 0.8) and the **minimum detectable effect** $\delta$, the smallest gain you care about. The number of independent tasks is

$$n = \frac{(z_{\alpha/2} + z_{\beta})^2\,\bigl(\omega^2 + \sigma_A^2/K_A + \sigma_B^2/K_B\bigr)}{\delta^2}$$

where $z_p$ is the normal quantile, $\omega^2$ is the variance across tasks of the true difference between the two versions, $\sigma_A^2$ and $\sigma_B^2$ are the average within-task variances, and $K_A$, $K_B$ are the trials per task. Trials shrink only the within-task terms. Once $\sigma^2/K$ is small next to $\omega^2$, more trials buy nothing and only more tasks help.

```python
import math
from statistics import NormalDist
z = NormalDist().inv_cdf

def tasks_needed(omega2, sigma2_a, sigma2_b, delta, Ka=1, Kb=1, alpha=0.05, power=0.8):
    return (z(1 - alpha / 2) + z(power)) ** 2 * (omega2 + sigma2_a / Ka + sigma2_b / Kb) / delta ** 2

def mde(n, omega2, sigma2_a, sigma2_b, Ka=1, Kb=1, alpha=0.05, power=0.8):
    return (z(1 - alpha / 2) + z(power)) * math.sqrt((omega2 + sigma2_a / Ka + sigma2_b / Kb) / n)

# Check against the paper's own examples: about 969 questions; MDE 13.2% -> 7.5%.
print(round(tasks_needed(1/9, 0, 0, 0.03)), round(mde(198, 1/9, 1/6, 1/6), 3), round(mde(198, 1/9, 1/6, 1/6, 10, 10), 3))

# Planning a 5-point gain. ASSUMED inputs (mine): omega = 0.15, sigma^2 = 0.10 per version.
for K in (1, 5, 10, 1000):
    print("trials per task", K, "-> tasks needed", round(tasks_needed(0.15 ** 2, 0.10, 0.10, 0.05, K, K)))
print("30 tasks, 5 trials: smallest detectable gain", round(mde(30, 0.15 ** 2, 0.10, 0.10, 5, 5), 3))
```

Output: `969 0.133 0.076`, within a tenth of a point of the paper's 13.2% and 7.5%. Then, under my assumed inputs: 699 tasks at one trial each, 196 at 5 trials, 133 at 10, and 71 even at a thousand. Last, `30 tasks, 5 trials: smallest detectable gain 0.128`. Read these as a shape, not a forecast: $\omega$ and $\sigma^2$ must come from your own earlier runs. The shape transfers. A 5-point gain is expensive to see, hundreds of tasks, and a 13-point gain is cheap, 30 tasks. That is why "20 to 50 tasks is a good start" and "do not announce a 3-point gain" are both true.

![[diagram: 06-power | Tasks needed to detect a 5-point gain as trials per task grow, under my assumed inputs (task-level spread 0.15, within-task variance 0.10): the curve flattens at a floor set by how much the two versions differ task by task.]]

## 7. Comparing two versions

Version B scores 69% and version A 62% on the same 10 tasks, 10 trials each. Different? Intervals for the two scores overlap almost completely, and you learn nothing. But the tasks are the same. Most of the variance between tasks (some are easy, some hard) is shared, and a **paired** comparison cancels it. Miller shows why: the paired variance is the unpaired variance minus a covariance term, so it is lower whenever the two versions agree on which tasks are hard [ErrorBars].

Resample the tasks, and for each resample compute the average B-minus-A difference on the same tasks. A second method needs no resampling: count the tasks that changed and ask how surprising that split would be if B were no better. That is a **sign test**. Either can drive a **gate**, a check a continuous-integration job runs on the regression suite: block the change unless you can rule out a drop bigger than a margin.

```python
import random
from math import comb

def paired_bootstrap(a, b, n, reps=10000, seed=1):
    """a, b: per-task pass counts (out of n) for two versions on the SAME tasks."""
    rng = random.Random(seed)
    m = len(a)
    diffs = []
    for _ in range(reps):
        idx = [rng.randrange(m) for _ in range(m)]
        diffs.append(sum(b[i] - a[i] for i in idx) / (m * n))
    diffs.sort()
    return diffs[int(0.025 * reps)], diffs[int(0.975 * reps)]

def sign_test_p(a, b):
    up = sum(y > x for x, y in zip(a, b)); down = sum(y < x for x, y in zip(a, b))
    m, k = up + down, min(up, down)
    return up, down, min(1.0, 2 * sum(comb(m, i) for i in range(k + 1)) / 2 ** m)

def gate(old, new, n, margin=0.02):
    """Non-inferiority gate: block unless we can rule out a drop bigger than margin."""
    low, high = paired_bootstrap(old, new, n)
    return ("pass" if low > -margin else "block"), round(low, 2)

a = [10, 10, 10, 9, 8, 6, 5, 3, 1, 0]
b = [10, 10, 10, 10, 9, 8, 6, 4, 2, 0]
print(round(sum(b) / 100 - sum(a) / 100, 2), paired_bootstrap(a, b, 10))
print(sign_test_p(a, b))
print(gate(a, b, 10), gate(b, a, 10))
```

Output: a difference of `0.07` with a 95% interval of `(0.03, 0.11)`; then `(6, 0, 0.03125)`: six tasks improved, none got worse, and a split that lopsided happens about 3 times in 100 by chance if B were no better. B was never worse on any task, so both methods agree, even though the interval on A's score alone is 45 points wide (39% to 84%). The gate prints `('pass', 0.03)` for B against A and `('block', -0.11)` for the reverse. It uses the paired interval, not raw percentages.

Three cautions. The bootstrap resamples tasks only, so it treats each task's pass count as given and does not model trial noise. With few tasks it is unstable, and another random number generator gives a slightly different interval, so report the method with the number. The sign test ignores the size of each change. Treat all of it as a sanity check, not a proof. And pairing needs both versions on the same tasks with the same grader, so a grader fix means re-scoring both.

## 8. Model graders

A model grader is only as good as its agreement with humans on a labeled sample. Raw agreement misleads when one label dominates. Cohen's kappa corrects for chance: $\kappa = (p_o - p_e)/(1 - p_e)$, where $p_o$ is observed agreement and $p_e$ is the agreement expected if the two raters labeled independently with their own base rates.

```python
def cohen_kappa(human, judge):
    labels = sorted(set(human) | set(judge))
    n = len(human)
    po = sum(h == j for h, j in zip(human, judge)) / n
    pe = sum((human.count(l) / n) * (judge.count(l) / n) for l in labels)
    return po, pe, (po - pe) / (1 - pe)

human = ["pass"] * 14 + ["fail"] * 6
judge = ["pass"] * 13 + ["fail"] * 1 + ["pass"] * 3 + ["fail"] * 3
print(cohen_kappa(human, judge))
```

Output: $p_o = 0.80$, $p_e = 0.62$, $\kappa \approx 0.47$. The judge agrees on 16 of 20 cases, but 62% would happen by luck given these base rates. A kappa of 0.47 means agreement well above chance, but far from reliable. The practical guidance: a structured rubric per dimension, one judge call per dimension, and an "Unknown" answer so the model need not invent a verdict [AnthropicEvals].

### Known biases

A judge can agree with humans on average and still be steered by things unrelated to quality. The paper that introduced the MT-bench and Chatbot Arena judge setup names three [JudgeBias]:

- **Position bias**: the judge prefers an answer because of its slot. On two near-identical answers, all three judges tested showed strong position bias, and only GPT-4 was consistent in more than 60% of cases (65.0% with the default prompt).
- **Verbosity bias**: the judge prefers the longer answer. When a numbered list was padded with rephrased items, the failure rate on 23 answers was 91.3% for Claude-v1 and GPT-3.5, and 8.7% for GPT-4.
- **Self-enhancement bias**: the judge favors its own answers. This is weaker evidence. GPT-4 had a 10% higher win rate on itself and Claude-v1 25%, but GPT-3.5 did not favor itself, and the authors say that with limited data they cannot tell whether the bias exists.

The same paper reports 85% agreement between the GPT-4 judge and human experts on non-tie votes, against 81% between humans. These are 2023 results on chat answers with models that are now old; what transfers is the list of things to test. The cheapest fix for position bias is to judge twice with the order swapped and count a win only if it holds both times, with disagreement a tie [JudgeBias]. The next code is my own toy model, not data: two equally good answers, and a judge that picks slot 1 blindly 30% of the time.

```python
import random

def judge(first, second, rng, blind_first=0.3):
    """Two equally good answers. With probability blind_first the judge picks slot 1 regardless."""
    if rng.random() < blind_first:
        return first
    return rng.choice([first, second])

rng = random.Random(0)
N = 10000
print("X always first:", sum(judge("X", "Y", rng) == "X" for _ in range(N)) / N)

rng = random.Random(0)
win = loss = tie = 0
for _ in range(N):
    r1, r2 = judge("X", "Y", rng), judge("Y", "X", rng)
    win += r1 == "X" and r2 == "X"
    loss += r1 == "Y" and r2 == "Y"
    tie += r1 != r2
print("both orders:", win / N, loss / N, tie / N)
```

Output: with X always first it wins 0.6563 of the time, though the answers are equal. With both orders X wins 0.2248 and loses 0.2223, and 0.5529 are ties. The swap turned a fake 66-to-34 result into an honest wash and showed how often the judge could not decide. Against length bias, compare answers of similar length or put length in the rubric as a cost. Against self-enhancement, use a judge from another model family than the agent when you can. Then treat the judge as an instrument with a known error rate and measure it: re-score a fixed human-labeled set on a schedule (monthly is my own default, not a published rule), because a judge model can change underneath you.

## 9. Benchmarks and their critiques

You evaluate the harness, not the model. An **agent harness** (the code that feeds inputs, runs tool calls and returns results; also called the scaffold) is part of what you measure: when you evaluate an agent, you evaluate the harness and the model together [AnthropicEvals]. CORE-Bench moved from 42% to 95% with no change to the model. So published scores are comparable only if the scaffold is comparable: SWE-bench's original numbers used a BM25 retriever to pick files [SWEbench], and an agent that runs code and iterates is a different experiment. And a harness tuned on your eval can score well because of tuning, not generalization.

SWE-bench is the most quoted agent benchmark, and two groups audited it.

**OpenAI's annotation.** OpenAI had 93 Python developers screen 1,699 random SWE-bench test samples, three annotators each, taking the highest-severity label. 38.3% of samples were flagged for underspecified problem statements and 61.1% for unit tests that may unfairly reject valid solutions; overall 68.3% were filtered out. OpenAI itself calls the filter "likely to be overzealous", chosen so that what remains is trustworthy. The 500 samples drawn from the survivors are SWE-bench Verified [SWEVerified]. As a check, 31.7% of 1,699 is about 539, so more than 500 survived and the rest were sampled down, as the page says. This shows that, in the annotators' judgment, many original samples were ambiguous or over-tested. It does not show that 68.3% of agent failures were the benchmark's fault.

**SWE-Bench+.** Aleithan and colleagues manually screened the instances that SWE-Agent with GPT-4, then top of the leaderboard, had resolved. They found 32.67% of the successful patches involved "solution leakage" (the solution was in the issue text or comments) and 31.08% passed on weak tests. After filtering those out, that system's resolution rate fell from 12.47% to 3.97%. They also report that over 94% of the issues were created before the models' knowledge cutoffs, a contamination risk, and that Lite and Verified have the same quality issues [SWEbenchPlus]. I did not recompute these, and the abstract does not say how the two categories overlap, so do not add them. This is one group's audit of one system on the older dataset.

Together they show three separate problems: unfair tasks (ambiguous or over-specific tests), cheap answers (leakage, weak tests) and old tasks (contamination). Each has a test in your own suite: a reference run, a shortcut run, and tasks written after the model's cutoff.

**Saturation.** SWE-bench began at 1.96% [SWEbench]. Anthropic's January 2026 write-up says scores on the curated Verified subset went from about 40% to over 80% in a year [AnthropicEvals]. Near the ceiling a benchmark stops separating strong models, and the remaining tasks are the ambiguous or broken ones, so differences become noise about grading bugs. The SWE-bench authors argued for a benchmark that can be updated with new instances at little human cost [SWEbench]; whether refresh defeats saturation and leakage is a claim, not something these sources measure.

**More than one score.** HELM scored models on 7 metrics (accuracy, calibration, robustness, fairness, bias, toxicity, efficiency) across 16 core scenarios so trade-offs are visible. Before it, models were evaluated on average on only 17.9% of those scenarios, and running 30 models on all of them raised coverage to 96.0% [HELM]. For agents, report cost per task, turns and latency next to the pass rate. A score that rose 3 points while token cost doubled is a different product.

**Users in the loop.** tau-bench replaces the human with a language model that plays the user, and the simulator can be wrong or can change the task. tau2-bench addresses both [Tau2]. It adds a telecom domain in which the user also holds tools and acts on the shared environment, so the agent must guide the person: **dual control**. Its "no-user" mode gives the agent all tools and a ticket, separating reasoning from coordination. For the two models in that ablation, pass^1 dropped by 18% (gpt-4.1) and 25% (o4-mini) when the agent had to work through the user; I read the paper's wording without separating points from relative change. The authors also measured their simulator: a 16% error rate with 6% critical errors in telecom, against 40% and 12% in tau-bench's retail domain, after tightening task specifications and tying the simulator to observable state. These are the authors' figures on their own benchmark. What transfers: a user simulator is a component with an error rate, and people reading its transcripts can measure it.

## 10. Suites, records and cost

A **capability suite** asks what the agent can do. It should start with a low pass rate, a hill to climb. A **regression suite** asks whether the agent still does everything it used to. It should sit near 100%, and any drop is a signal [AnthropicEvals]. When a capability task passes reliably, it graduates to the regression suite, and the section 7 gate belongs there.

Keep each task as a small record in files you control: identifier, task text, starting environment (a snapshot or build script), graders with weights and vetoes, reference solution. Keep each trial as another: task identifier, agent and harness versions, seed if any, transcript, end state, each grader's verdict. Store the harness version with every trial, because a score without it cannot be compared with next month's. Store grader verdicts separately from the final score, so that after fixing a grader bug you can re-grade saved end states instead of re-running the agent.

Cost scales as tasks × trials × tokens per trial. With 50 tasks, 10 trials and 80,000 tokens per trial, one full run is $50 \times 10 \times 80{,}000 = 40$ million tokens. That is why teams keep a small fast suite for every change and a larger one for releases, and why section 6 matters: it says which of tasks and trials to buy. Track the cost of a run next to its score.

OpenAI's platform splits the work in two: trace grading, where graders score a run's recorded model calls, tool calls and handoffs to find workflow-level failures, and datasets with eval runs for repeatable comparisons [OpenAITraceGrading]. OpenAI's older Evals API, a `data_source_config` (the schema of each test item) plus `testing_criteria` (the graders), was deprecated in 2026, became read-only on October 31, 2026 and was scheduled to shut down on November 30, 2026 [OpenAIEvals]. Keep your tasks and records in files you own, so a vendor change costs an export, not your history.

## 11. From production back to the suite

An offline suite samples what you thought of. Production shows what users do. Anthropic's write-up lists the methods that together give a complete picture: automated evals, production monitoring, A/B tests, user feedback, manual transcript review and systematic human evaluation [AnthropicEvals]. Each has a stated weakness. Automated evals can give false confidence if they do not match real usage. Production monitoring is reactive, since problems reach users first, and lacks ground truth. A/B tests are slow, days or weeks to significance.

The loop that joins them: trace every production run. Anthropic's research team says users reported the agent "not finding obvious information" and only full production tracing showed why; they monitored decision patterns without reading the contents of individual conversations [MultiAgent]. Sample failing or unusual traces, by user complaint, by a low score from a cheap online grader, or by a metric drop. Have a person read them: that team's testers noticed early agents choosing search-optimized content farms over authoritative sources, a failure no automated check covered [MultiAgent]. Turn each confirmed failure into a task with a reference solution and a state grader, add it to the capability suite, and graduate it when it passes reliably.

Online metrics need the same statistics. An A/B test compares two groups of users or sessions, so the unit is the user or session, not the message. A user who generates a hundred sessions is one cluster.

## Worked example

Ten tasks, ten trials each. The numbers of passing trials per task are `[10, 10, 10, 9, 8, 6, 5, 3, 1, 0]`.

**pass@1** is the mean of the per-task rates. The counts sum to 62 passes out of 100 trials, so pass@1 = 0.62. For $k$ trials chosen from the $n = 10$ that were run, a task with $c$ passes has pass^k $= \binom{c}{k}/\binom{n}{k}$. For $k = 3$, $\binom{10}{3} = 120$:

| Passes c | 10 | 9 | 8 | 6 | 5 | 3 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
| $\binom{c}{3}$ | 120 | 84 | 56 | 20 | 10 | 1 | 0 | 0 |
| pass^3 for the task | 1.000 | 0.700 | 0.467 | 0.167 | 0.083 | 0.008 | 0 | 0 |

Average over the 10 tasks (three tasks with c = 10, then one each of the others): $(3 + 0.700 + 0.467 + 0.167 + 0.083 + 0.008)/10 = 0.4425$. pass@3 uses $1 - \binom{n-c}{3}/\binom{n}{3}$ per task and averages to 0.7892. The code computes the estimators, then the error bar both ways, then a bootstrap interval that resamples the 10 tasks with replacement 10,000 times (Python's `random` module, seed 7; 2.5th and 97.5th percentiles).

```python
import math, random, statistics as st
from math import comb

def pass_hat_k(counts, n, k):
    """Chance that all k trials pass, averaged over tasks. counts[i] = passes of task i out of n."""
    return sum(comb(c, k) / comb(n, k) for c in counts) / len(counts)

def pass_at_k(counts, n, k):
    """Chance that at least one of k trials passes, averaged over tasks."""
    return 1 - sum(comb(n - c, k) / comb(n, k) for c in counts) / len(counts)

counts, n = [10, 10, 10, 9, 8, 6, 5, 3, 1, 0], 10
p1 = sum(counts) / (len(counts) * n)
print("pass@1", p1, " pass@3", round(pass_at_k(counts, n, 3), 4),
      " pass^3", round(pass_hat_k(counts, n, 3), 4), " pass^10", round(pass_hat_k(counts, n, 10), 4))

se_naive = math.sqrt(p1 * (1 - p1) / 100)
se_task = st.stdev([c / n for c in counts]) / math.sqrt(len(counts))
print("naive SE", round(se_naive * 100, 1), " task SE", round(se_task * 100, 1))

rng = random.Random(7)
reps = 10_000
means = []
for _ in range(reps):
    resample = [counts[rng.randrange(len(counts))] for _ in range(len(counts))]
    means.append(sum(c / n for c in resample) / len(resample))
means.sort()
print("95% interval on pass@1:", round(means[int(0.025 * reps)], 2), round(means[int(0.975 * reps)], 2))
```

Output: `pass@1 0.62  pass@3 0.7892  pass^3 0.4425  pass^10 0.3`, then `naive SE 4.9  task SE 12.1`, then `95% interval on pass@1: 0.39 0.84`.

| Metric | Value |
|---|---|
| pass@1 | 62.0% |
| pass@3 | 78.9% |
| pass^3 | 44.3% |
| pass^10 | 30.0% (exactly the 3 tasks that passed all 10 trials) |
| Standard error of pass@1, naive | 4.9 points |
| Standard error of pass@1, tasks as the unit | 12.1 points |

Same agent, same runs: 62%, 79% or 44% depending on the question, and 62 plus or minus 5 or plus or minus 12 depending on what you call the sample. The honest interval, 39% to 84%, is 45 points wide. Ten tasks is a sketch, not a measurement. A different random number generator gives a slightly different interval, because a bootstrap interval is itself an estimate.

## Limits and open questions

**Established by the sources.** Grading the final state works as a design: SWE-bench, WebArena and tau-bench all do it. The pass@k and pass^k estimators are unbiased under their stated assumptions. SWE-bench (2,294 problems) and WebArena (812 tasks) exist with the grading rules described [SWEbench] [WebArena]. Agent results vary between runs of the same task [TauBench]. Clustered and paired standard errors are standard statistics, applied to evals in a published paper [ErrorBars]. Position and verbosity bias in model judges were measured in controlled tests, on 2023 models [JudgeBias].

**Claimed, by the group that did the work.** That 20 to 50 tasks are enough to start, that a persistent 0% pass rate usually means a broken task, that calibrated model graders hold up, and that agents sometimes exploit the evaluation environment [AnthropicEvals] [Contain]. The SWE-bench audit numbers are each one group's annotation or screening [SWEVerified] [SWEbenchPlus]. The tau2-bench drops and error rates are the benchmark authors' [Tau2]. For model graders at scale, the evidence in these sources is vendor experience plus one 2023 academic study of chat answers.

**My own work.** The task-level standard error and design effect on the ten-task example, the Wilson check against SciPy, the planning numbers (they rest on assumed $\omega$ and $\sigma^2$), the toy position-bias judge and the gate. They show a method, not a result about any real agent.

**Where the rules of thumb fail.** "A 0% task is usually broken" holds for strong models on mature suites; on a new capability suite 0% can be real, so read transcripts before deleting it. "Grade the state, not the path" is right for correctness and wrong if it makes you ignore cost, safety or policy. "20 to 50 tasks" sees large effects and cannot decide small ones. The design effect depends on how unequal the tasks are, so 6.2 belongs to this example.

**Open.** How to evaluate long-running agents whose runs span many context windows. How to build a user simulator that is faithful without being a second source of noise. How much a judge favors answers like its own, which the main study could not settle. How often a calibration set needs refreshing. How to measure behavior under an adversary, where a fixed test set understates risk (the next lecture). If you keep one habit from this lecture, make it the cheapest: read the transcripts.

## In practice

**Decide the unit first.** Write down whether the unit is the task, the user or the session. Pick the smallest effect you care about and compute how many tasks you need to see it (section 6). If that is out of reach, report an interval, not a ranking.

**Build small, from failures.** 20 to 50 tasks from real failures, each with a state grader, a reference solution, and a null and shortcut run. Read every transcript from the first runs. Run each task several times, and report pass@1 with a task-level error bar, plus pass^k at the k users will experience.

**Look for these in a review.** A score without the number of tasks, trials and a task-level interval. A comparison of two versions on different tasks, or unpaired. A grader that never passed a reference, null and shortcut run. A model judge with no human-labeled sample, swap-order check or length check. A benchmark number with no harness version.

**Gate and monitor.** On every change to a prompt, tool or model, run the regression suite on both versions, compute the paired interval and block when its lower bound falls below your margin; show the interval in the pull request. Track pass rate with its error bar, pass^k, dollars and tokens per task, turns, failures by category, and trials that errored for infrastructure reasons (those are not agent failures). Re-score a labeled set on a schedule and alert when judge agreement drops.

> **Common mistake.** Adding trials to shrink a wide interval. If the width comes from having few tasks, trials do not help. Add tasks.

## Explain it back

<details><summary>Prompt: A colleague ran each of 50 tasks 10 times and says "n = 500, so the error bar is tiny." Explain what is wrong and what you would report.</summary>

A good explanation covers:
- Trials of one task are one cluster; they resemble each other, so they are not independent draws.
- The score answers a question about tasks like these, so the tasks are the sample.
- Take the standard error of the per-task pass rates; on the lecture's ten tasks that was 12.1 points against a naive 4.9.
- The design effect says how many independent trials the correlated ones are worth.
- What extra trials do buy: less within-task noise, down to a floor set by how much tasks differ.
</details>

<details><summary>Prompt: Explain why you grade the state and not the story, and name a case where the path still matters.</summary>

A good explanation covers:
- A transcript is a claim; the outcome is a fact (the booking sentence against the reservation row).
- Agents find valid routes the author did not imagine, so scripted call orders are brittle and punish creativity.
- Cost, safety and policy live in the path, so grade them as constraints (an amount limit, a PII veto).
- Close the cheap exits: a deleted test must count as a failure.
</details>

<details><summary>Prompt: You are asked to trust a model judge. Say what you would test first.</summary>

A good explanation covers:
- Agreement with human labels on a sample, corrected for chance (kappa), not raw agreement.
- Position bias: judge both orders and count a win only if it holds in both.
- Verbosity and self-enhancement bias, with the caveat that the evidence for the second is weak.
- A rubric per dimension, an "Unknown" option, and a scheduled re-check because judge models change.
</details>

<details><summary>Prompt: A blog post says SWE-bench is "broken". Explain what the audits found and what they do not show.</summary>

A good explanation covers:
- OpenAI's annotation: 1,699 samples, 38.3% underspecified, 61.1% unfair tests, 68.3% filtered, and OpenAI's own word that this is likely overzealous.
- SWE-Bench+: 32.67% leakage and 31.08% weak tests among one system's passes, 12.47% falling to 3.97%, and over 94% of issues before knowledge cutoffs.
- Three different problems: unfair tasks, cheap answers, old tasks. Do not add the percentages or read them as "68% of failures are the benchmark's fault".
- What you do in your own suite: reference, null and shortcut runs, and tasks newer than the model.
</details>

## Interview questions

<details><summary>Question: Compute pass@k and pass^k for an agent with a 75% per-trial rate at k = 3, and say when each matters.</summary>

Model answer. pass^3 is $0.75^3$, about 42%: all three trials succeed. pass@3 is $1 - 0.25^3$, about 98%: at least one does. pass@k fits settings where one success is enough, such as candidates that a person reviews. pass^k fits settings where users expect it to work every time. With $n$ trials and $c$ passes, the estimator is $\binom{c}{k}/\binom{n}{k}$, not the first $k$ trials.

Weak answer: "pass@1 is 75%, so it is 75% reliable." It ignores that users see many runs, and that reliability is a different question from success once.

Follow-up: Why does a task at 9 of 10 matter so much for pass^3? It contributes only 0.700, so reliability work goes to tasks in the middle of the distribution.
</details>

<details><summary>Question: You ran 10 trials on each of 50 tasks. Is n = 500? What is your error bar?</summary>

Model answer. No. Trials of a task are correlated, so the independent units are the 50 tasks. I take each task's pass rate and the standard error of those 50 numbers, or use a clustered standard error. On the lecture's ten tasks the naive bar was 4.9 points and the task-level one 12.1, a design effect of 6.2. Extra trials reduce within-task noise, but only down to a floor.

Weak answer: "Yes, 500 samples, so $\sqrt{p(1-p)/500}$." It ignores the correlation and gives a bar far too narrow.

Follow-up: When is the naive bar nearly right? When tasks barely differ in difficulty, so the design effect is near 1. Real suites rarely look like that.
</details>

<details><summary>Question: Version B scores 3 points higher than A on your suite. Do you ship it?</summary>

Model answer. First check both ran on the same tasks with the same grader, so I can compare per task. Then compute the paired difference with an interval over tasks, and count the tasks that flipped each way (a sign test). If the interval excludes zero and the flips are lopsided, B is better on this suite. If I only need to avoid a regression, I gate on the lower bound of the paired interval against a margin. Whether the suite can resolve 3 points at all is a power question, and many suites cannot.

Weak answer: "B is higher, ship it", or "the intervals overlap, so no difference." The first ignores noise. The second uses the unpaired comparison and throws away the shared task difficulty.

Follow-up: What does the sign test miss? The size of each change: many tiny gains and one large loss can look good.
</details>

<details><summary>Question: How many tasks do you need to detect a 5-point improvement?</summary>

Model answer. Use $n = (z_{\alpha/2} + z_\beta)^2(\omega^2 + \sigma_A^2/K_A + \sigma_B^2/K_B)/\delta^2$ with $\alpha = 0.05$ and power 0.8, so the first factor is about 7.85. Estimate $\omega^2$ and $\sigma^2$ from earlier runs. With the lecture's assumed inputs it was about 700 tasks at one trial, 133 at ten, and a floor near 70 however many trials. Tasks set the floor, trials reduce the rest, and a larger gain needs far fewer tasks (about 13 points with 30 tasks at five trials).

Weak answer: "At least 1,000," or "30 is the usual rule." Each is a number without an effect size, a noise estimate or a power level.

Follow-up: Which input is hardest to know in advance? $\omega^2$, the variance across tasks of the true difference, because it depends on how differently the two versions behave. Take it from a pilot or a past change of the same kind.
</details>

<details><summary>Question: How do you validate an LLM judge, and what biases does it have?</summary>

Model answer. Label a sample by hand and compare judge and humans with kappa, so chance agreement is removed (the example has raw agreement 0.80 but kappa 0.47). Test the known biases from the MT-bench paper: position (swap order, count a win only if it holds in both), verbosity (pad one answer and see if the verdict flips) and self-enhancement (use a judge from another family; the evidence is weaker). Use a rubric per dimension, allow "Unknown", and re-score a labeled set on a schedule.

Weak answer: "GPT-4 agrees with humans more than 80% of the time, so it is fine." That is an average on one 2023 task. It says nothing about your rubric, your domain or the biases the average hides.

Follow-up: Why can raw agreement mislead? If one label dominates, two raters agree often by chance; kappa subtracts the agreement their base rates predict.
</details>

<details><summary>Question: What is wrong with SWE-bench, and how do you use that on your own suite?</summary>

Model answer. Three kinds of problem. Unfair tasks: in OpenAI's annotation of 1,699 samples, 38.3% were underspecified and 61.1% had tests that might reject valid solutions; 68.3% were filtered to make the 500-sample Verified subset, a filter OpenAI calls likely overzealous. Cheap answers: SWE-Bench+ found 32.67% of one system's passing patches had the solution in the issue and 31.08% passed on weak tests, and the resolution rate fell from 12.47% to 3.97% after filtering. Old tasks: over 94% of issues predate model knowledge cutoffs. Plus saturation. For my suite: reference, null and shortcut runs, and tasks newer than the model.

Weak answer: "It is contaminated, so it is useless." That is one of three problems, and none is shown to void every number.

Follow-up: Can you add 32.67% and 31.08% to say 63.75% of passes were bad? No. The abstract does not say how the categories overlap, and I did not recompute them.
</details>

<details><summary>Question: How do you keep an evaluation honest after launch?</summary>

Model answer. Trace production, sample failures and complaints, and have a person read them. Turn each confirmed failure into a task with a state grader and a reference solution, add it to the capability suite, and graduate it to the regression suite when it passes reliably. Gate every change on the paired interval. Add A/B tests for outcomes the offline suite cannot see, with the user or session as the unit. Track cost beside the score and re-score a labeled set to catch judge drift. If a simulated user is involved, measure its error rate by reading its transcripts, as the tau2-bench authors did.

Weak answer: "Run the benchmark every release." A fixed suite goes stale and never sees the failures users hit.

Follow-up: Why is production monitoring not enough alone? It is reactive, so users meet the problem first, and it lacks ground truth for grading. Offline evals catch regressions before release.
</details>

## Check yourself

<details><summary>A booking agent ends its run with "Your flight has been booked." The grader checks that this sentence appears. What is wrong?</summary>It grades the claim, not the outcome. The agent can say the sentence and never create the reservation. The grader should query the environment's database for the reservation, as tau-bench compares the final database to a goal state.</details>

<details><summary>An agent has a 90% pass rate on a task. You run it 5 times. What is the chance all 5 pass, and what does that say about a customer-facing agent?</summary>If trials are independent, $0.9^5 \approx 59\%$. A per-trial rate that sounds high leaves roughly a 4-in-10 chance that at least one of five runs fails. A customer-facing agent should be judged on pass^k, not pass@1.</details>

<details><summary>Your capability suite scores 52% on 50 tasks. After a prompt change it scores 58%. Can you call it an improvement?</summary>Not on this evidence alone. The 95% interval on 50 tasks is about plus or minus 14 points, so 52% and 58% overlap heavily. Run both versions on the same tasks and compare per task with a paired interval or a sign test (section 7). Detecting a 6-point change may need many more tasks (section 6).</details>

<details><summary>A task has failed in 100 out of 100 trials. What is the most likely cause?</summary>A broken task or grader: an ambiguous specification, a hidden path assumption, a check that rejects valid answers, or an environment that cannot reach the goal. With strong models, a 0% pass rate over many trials is more often a flaw in the evaluation than a limit of the agent. Read the transcripts.</details>

<details><summary>You ran 10 trials on each of 10 tasks. Why is the error bar on pass@1 based on 10 and not on 100?</summary>The trials of one task are correlated, so they are not 100 independent draws. The tasks are the sample. On the lecture's example the naive standard error is 4.9 points and the task-level one 12.1.</details>

## References
