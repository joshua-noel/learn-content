---
format: 2
course: distributed-systems
order: 1
slug: partial-failure-and-clocks
title: Partial failure and clocks
promise: Explain why a timeout is only a guess, choose one by its cost, and order events by cause and effect when no two clocks agree.
visibility: public
video: false
minutes: 52
objectives:
  - Name the ways one machine in a group can fail while the rest carry on, and say what each looks like from outside.
  - Predict how a failure detector's timeout trades false alarms against the time to notice a real crash, and say what an adaptive detector changes.
  - Explain why timestamps from two machines cannot be compared safely, and what last-write-wins loses because of it.
  - State the vector-clock theorem exactly, and say what Lamport clocks, vector clocks and hybrid logical clocks each tell you and cost.
  - Show with a fencing token why a lease alone cannot stop a paused client from writing.
prerequisites: [api-contracts-safe-change, reliability-controls]
sources:
  - { id: Lamport78, title: "Lamport, Time, Clocks, and the Ordering of Events in a Distributed System (Communications of the ACM, July 1978)", url: "https://lamport.azurewebsites.net/pubs/time-clocks.pdf", used_for: "happened-before, the Clock Condition, rules IR1 and IR2, the anomaly with events outside the system" }
  - { id: Fidge88, title: "Fidge, Timestamps in Message-Passing Systems That Preserve the Partial Ordering (Proc. 11th Australian Computer Science Conference, 1988)", url: "https://www.cs.uky.edu/~manivann/cs570/Fidge.pdf", used_for: "timestamp arrays; the one-entry comparison (equation EA1); the proof for the asynchronous case (appendix A)" }
  - { id: Mattern89, title: "Mattern, Virtual Time and Global States of Distributed Systems (Proc. Workshop on Parallel and Distributed Algorithms, 1988; North-Holland, 1989)", url: "https://vs.inf.ethz.ch/publ/papers/VirtTimeGlobStates.pdf", used_for: "vector time (section 7), Definition 4, Theorems 9 and 10" }
  - { id: Hypothesis, title: "Hypothesis 6.170.17 documentation and the docstring of hypothesis.find in that release", url: "https://hypothesis.readthedocs.io/en/latest/reference/api.html", used_for: "find returns the minimal value that satisfies a predicate; derandomize for repeatable runs" }
  - { id: FLP, title: "Fischer, Lynch and Paterson, Impossibility of Distributed Consensus with One Faulty Process (Journal of the ACM, April 1985)", url: "https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf", used_for: "the asynchronous model; the statement that a dead process cannot be told from a slow one; what the result assumes" }
  - { id: DLS88, title: "Dwork, Lynch and Stockmeyer, Consensus in the Presence of Partial Synchrony (Journal of the ACM, April 1988)", url: "https://groups.csail.mit.edu/tds/papers/Lynch/jacm88.pdf", used_for: "the two versions of partial synchrony" }
  - { id: CT96, title: "Chandra and Toueg, Unreliable Failure Detectors for Reliable Distributed Systems (Journal of the ACM, March 1996)", url: "https://courses.csail.mit.edu/6.852/08/papers/CT96-JACM.pdf", used_for: "completeness and accuracy; the classes P and eventually-P; the timeout that grows after each mistake (section 6)" }
  - { id: Phi04, title: "Hayashibara, Defago, Yared and Katayama, The phi Accrual Failure Detector (SRDS 2004; JAIST research report IS-RR-2004-010)", url: "https://dspace.jaist.ac.jp/dspace/bitstream/10119/4784/1/IS-RR-2004-010.pdf", used_for: "the definition of phi (equations 2 to 4); the window of 1,000 samples; the meaning of a threshold" }
  - { id: AkkaFD, title: "Akka core documentation, Phi Accrual Failure Detector (opened 2026-11-26)", url: "https://doc.akka.io/libraries/akka-core/current/typed/failure-detector.html", used_for: "default threshold 8; the acceptable-heartbeat-pause margin" }
  - { id: AkkaCluster, title: "Akka core documentation, Cluster Specification (opened 2026-11-26)", url: "https://doc.akka.io/libraries/akka-core/current/typed/cluster-concepts.html", used_for: "a production cluster that uses a phi detector and vector clocks in gossip" }
  - { id: CassYaml, title: "Apache Cassandra documentation, cassandra.yaml file configuration (stable, opened 2026-11-26)", url: "https://cassandra.apache.org/doc/stable/cassandra/managing/configuration/cass_yaml_file.html", used_for: "phi_convict_threshold, default 8" }
  - { id: CassDynamo, title: "Apache Cassandra documentation, Dynamo (stable, opened 2026-11-26)", url: "https://cassandra.apache.org/doc/stable/cassandra/architecture/dynamo.html", used_for: "last-write-wins with client or coordinator timestamps; the warning that correctness depends on the clocks" }
  - { id: Raft, title: "Ongaro and Ousterhout, In Search of an Understandable Consensus Algorithm (extended version)", url: "https://raft.github.io/raft.pdf", used_for: "the failure model Raft is safe under; the timing inequality; unavailability of about one election timeout" }
  - { id: NetReliable, title: "Bailis and Kingsbury, The Network is Reliable (aphyr.com post of 2013-06-02; the ACM Queue version is from 2014)", url: "https://aphyr.com/posts/288-the-network-is-reliable", used_for: "collected reports of real partitions: a quoted list from a 2009 talk by Jeff Dean, a NIC that dropped only inbound packets, a 2012 GitHub failover" }
  - { id: Kleppmann, title: "Kleppmann, How to do distributed locking (blog post, 2016-02-08)", url: "https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html", used_for: "process pauses, leases, fencing tokens; wall clocks that jump" }
  - { id: Antirez16, title: "antirez, Is Redlock safe? (blog post, 2016-02-09)", url: "http://antirez.com/news/101", used_for: "the Redlock author's reply: random tokens with compare-and-set, and the semi-synchronous model" }
  - { id: PyTime, title: "Python 3.15.2 documentation, time: Time access and conversions", url: "https://docs.python.org/3/library/time.html", used_for: "time.time can go backward; time.monotonic cannot and ignores clock updates" }
  - { id: ClockGettime, title: "Linux man-pages, clock_gettime(2) (man7.org, opened 2026-11-26)", url: "https://man7.org/linux/man-pages/man2/clock_gettime.2.html", used_for: "CLOCK_MONOTONIC and frequency adjustments; suspend; CLOCK_BOOTTIME" }
  - { id: RFC5905, title: "RFC 5905, Network Time Protocol Version 4 (June 2010)", url: "https://www.rfc-editor.org/rfc/rfc5905", used_for: "step threshold 125 ms and panic threshold 1000 s; stepping versus normal updates" }
  - { id: HLC14, title: "Kulkarni, Demirbas, Madeppa, Avva and Leone, Logical Physical Clocks and Consistent Snapshots in Globally Distributed Databases (University at Buffalo technical report 2014-04)", url: "https://cse.buffalo.edu/tech-reports/2014-04.pdf", used_for: "the hybrid logical clock algorithm (Figure 5) and Theorems 1 to 3, Corollaries 1 and 3" }
  - { id: CRDBTxn, title: "CockroachDB documentation, Transaction Layer (opened 2026-11-26)", url: "https://www.cockroachlabs.com/docs/stable/architecture/transaction-layer", used_for: "a database that uses hybrid logical clocks; the maximum clock offset and the node that stops when its clock is too far off" }
  - { id: Spanner, title: "Corbett et al., Spanner: Google's Globally Distributed Database (OSDI 2012)", url: "https://research.google.com/archive/spanner-osdi2012.pdf", used_for: "TrueTime intervals, the error bound, commit wait" }
  - { id: Dynamo, title: "DeCandia et al., Dynamo: Amazon's Highly Available Key-value Store (SOSP 2007)", url: "https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf", used_for: "vector clocks and their truncation" }
checked: 2026-11-26
---

## In brief

Two friends live in different towns and talk only by letters. Each has a wristwatch, and the watches disagree: Sam's runs ten minutes fast.

Sam mails a letter at "6:00" by Sam's watch. Alex reads it and writes back at "5:55" by Alex's watch. Put the two stamps side by side and it looks as if Alex answered before Sam asked. Nobody did anything wrong. Two watches that have never been compared cannot be used to order events.

Now a second problem. Alex does not answer. Maybe Alex is away. Maybe the letter was lost. Maybe Alex replied and the reply was lost. From Sam's chair all three look the same: no letter has come. Sam has to choose a number of days after which to assume the worst. Choose too few, and Sam calls the fire department on a friend who was just slow. Choose too many, and a friend in real trouble waits.

This is the ground floor of distributed systems. Machines fail one at a time while the others carry on, and they learn about each other only through messages that may be late, lost or out of order. Two habits follow. Treat silence as a clue, never as proof. And order events by what could have influenced what ("I read your letter before I wrote mine"), or, when you must use clocks, by clocks whose error is known and waited out. Never by two watches nobody compared.

Where the analogy breaks: a slow friend knows that time has passed. A paused program often does not. It can wake up and carry on, certain that it is still in charge, when the world has already moved on without it. Letters also come back marked "no such address"; a network usually gives no such notice.

This lecture builds the toolbox in order: what a failure detector can and cannot promise, how to choose its timeout, what a clock can be trusted for, three kinds of logical clock, and the fencing token that makes a lease safe.

## 1. Failure comes in pieces

On one machine, a crash takes everything with it, and whatever was waiting for that machine learns about it from the operating system. Across a network, nothing tells you. The failures you must design for are these, and the course assumes this list and nothing nastier. The Raft paper states the same threat model: consensus algorithms for practical systems "ensure safety (never returning an incorrect result) under all non-Byzantine conditions, including network delays, partitions, and packet loss, duplication, and reordering" [Raft]. A **Byzantine** fault is a machine that lies or acts maliciously; this course leaves those out.

| Failure | What the others see |
|---|---|
| Crash | Silence, until a restart (if any) |
| Pause (a garbage-collection stall, a page fault, a stop signal sent by mistake) | Silence, then the process resumes as if nothing happened [Kleppmann] |
| Slow node or slow link | Replies that arrive late |
| Lost, duplicated or reordered message | One exchange goes wrong; the next may be fine |
| Partition | Two groups that each see the other as silent while both are fine |
| One-way failure | A hears B, but B does not hear A |

These are not just textbook cases, but there is little good data on how often they happen. Bailis and Kingsbury begin by saying that evidence is scarce, "deployment-specific and closely tied to particular vendors, topologies, and application designs", and that much of what is known is "guesswork and rumor". They then collect reports, and I quote them as theirs, not as measurements of your network. A 2009 talk by Jeff Dean listed what "a typical first year for a new Google cluster" brings: 5 racks going wonky, 8 network maintenances and 3 router failures. A study of Microsoft datacenters (reported by them from a 2011 paper) found an average of 5.2 failing devices and 40.8 failing links per day, with a median repair time near five minutes. They also report a network card that dropped inbound packets but not outbound ones. Its machine could not serve requests, yet it still sent heartbeats to its hot spare, so the spare never took over, and the service was down for five hours until a reboot [NetReliable].

The last row of the table is the nasty one. Nothing is "down", and the two sides disagree about who is alive.

## 2. Silence is a clue, not a fact

The usual way to watch a peer is a **heartbeat**: the peer sends a small message every so often, and a **failure detector** raises a suspicion when none has arrived for a chosen **timeout**. The detector cannot do better. The classic impossibility paper states the underlying fact in its model: there is no way for "one process to tell whether another has died (stopped entirely) or is just running very slowly" [FLP].

![[diagram: 01-silence | A frozen server and a crashed server produce the same silence, so a monitor with a one-second timeout declares both dead at the same moment.]]

In the top row the server freezes for 1.5 seconds and then wakes, so the verdict was wrong. In the bottom row it is right. The monitor sees the same gap. The only extra evidence is later: the frozen server's heartbeats start again. So failure detection by timeout is a **guess you act on**, not a fact you learn. Everything later in the course (leader election, leases, commit protocols) is a way of acting on guesses so that a wrong one costs time and never correctness.

Read the model before the headline. The FLP paper (Fischer, Lynch and Paterson, 1985) is quoted whenever someone says consensus is impossible. It proves that in a model where processing speeds and message delays are unbounded ("asynchronous"), where no process has a synchronized clock, and where one process may stop without announcing it, no deterministic consensus protocol can guarantee to terminate: "every protocol for this problem has the possibility of nontermination, even with only one faulty process". The messages themselves are assumed reliable: delivered "correctly and exactly once". The paper says outright that "algorithms based on time-outs, for example, cannot be used" in its model [FLP]. Its introduction says that the problem "has no robust solution without further assumptions about the computing environment or still greater restrictions on the kind of failures to be tolerated" [FLP].

Real systems add the assumption the model lacks: delays are usually bounded. Dwork, Lynch and Stockmeyer named the middle ground **partial synchrony**. In one version the bounds on message delay and relative speed exist but are not known in advance. In another they are known but hold only from some unknown time on [DLS88]. The usual engineering reading (mine, not the paper's wording) is: be safe whatever the timing, and make progress when the timing behaves. Raft is the example: its safety does not depend on timing, and its liveness does. Its paper says clock faults and extreme message delays "can, at worst, cause availability problems" [Raft]. The theorem does not say consensus fails in practice. It says that you must add a timing assumption, and that you must keep its failure from costing safety.

## 3. What a failure detector can promise

Chandra and Toueg turned this into a specification. A failure detector is judged by two properties. **Strong completeness**: eventually every process that crashes is permanently suspected by every correct process. **Strong accuracy**: no process is suspected before it crashes [CT96]. Completeness alone is worthless, and the paper says why: a detector that permanently suspects everyone satisfies it and tells you nothing. Accuracy is the property that limits mistakes, and the paper concedes that strong accuracy is "difficult (if not impossible)" to achieve in many practical systems, so it defines weaker forms. **Eventual strong accuracy** says there is a time after which correct processes are not suspected by any correct process. A detector with strong completeness and strong accuracy is **Perfect** (class $P$); one with strong completeness and eventual strong accuracy is **Eventually Perfect** (class $\Diamond P$) [CT96].

Two results make this useful. First, the same paper argues that consensus is unsolvable in asynchronous systems because accurate failure detection is impossible there, and that in a fully synchronous system a timeout gives a perfect detector [CT96]. Second, a practical timeout detector gets as close as the model allows. Each process sends "I am alive" messages and suspects a peer that stays silent for its timeout. When a suspected peer turns out to be alive, the process removes the suspicion and increases that peer's timeout. In a partially synchronous system, the paper proves this implements $\Diamond P$ [CT96]. The price is in the word "eventually": there may be any number of false suspicions before the timeout has grown past the real delays, and then the detector is slow. The experiment in the next sections shows both effects.

One more fact about how real systems cope. The paper notes that the Isis system took a different road: a correct process that was wrongly suspected was forced to crash itself, so that to applications the detector made no mistakes [CT96]. That is the same idea as fencing a paused client (section 12): when a wrong verdict is unavoidable, make it come true.

A detector can be wrong in both directions. It can suspect a live peer, and it can trust a dead one: the network-card report in section 1 is a trusted peer that could not serve. It can also give different answers to different observers, which is what a partition is. A design that makes one machine the sole judge of liveness inherits its blind spots. The GitHub failover of 2012 shows the cost. A routine database migration overloaded a MySQL primary. A health check that could not reach it triggered a failover to a cold replica, which was then failed back, and a cluster-manager crash the next morning produced two simultaneous master elections. GitHub's own postmortem said that if anyone in operations "had been asked if the failover should have been performed, the answer would have been a resounding no" [NetReliable]. Treat this as a report, deployment-specific. The pattern, not the number, is the lesson: automatic failover driven by a failure detector turned an overload into an outage. So treat a detector's output as one vote, and make any decision that matters (promote a replica, release a lock, declare a node dead) need agreement from a majority, which is the subject of Lecture 4.

## 4. The timeout trade-off, with numbers

Choose the timeout by what each kind of mistake costs. I wrote a small seeded simulator to see the shape; every rate in it is my assumption. A healthy server sends a heartbeat every 100 ms. The network adds a delay with a median of 5 ms. Half a percent of messages are lost. The server freezes 12 times an hour on average, for a median of 0.4 seconds and with a long tail. For each timeout I counted false alarms in a healthy hour (ten different seeds) and measured how long a monitor takes to notice a real crash. A freeze is modeled by sending the heartbeats due during it at the moment the server wakes. Run as printed, the output is exactly what the table shows.

```python
import math, random

PERIOD = 0.1                                   # a heartbeat every 100 ms

def heartbeats(seed, seconds):
    """(due, arrived) times of heartbeats from a healthy server. All rates are assumptions."""
    rnd = random.Random(seed)
    pauses, t = [], 0.0                        # the server freezes now and then: GC, a swap storm, a VM migration
    while True:
        t += rnd.expovariate(12 / 3600)        # 12 freezes an hour on average
        if t > seconds: break
        pauses.append((t, t + rnd.lognormvariate(math.log(0.4), 1.0)))   # median 0.4 s, long tail
    out = []
    for k in range(int(seconds / PERIOD)):
        due = k * PERIOD
        send = next((end for start, end in pauses if start <= due < end), due)   # a frozen server sends late
        if rnd.random() < 0.005:               # 0.5% of messages are lost
            continue
        out.append((due, send + rnd.lognormvariate(math.log(0.005), 0.5)))       # network delay, median 5 ms
    return out

def false_alarms(hb, timeout):
    """How often a monitor with this timeout would call the healthy server dead."""
    arrivals = sorted(a for _, a in hb)
    return sum(1 for x, y in zip([0.0] + arrivals, arrivals) if y - x > timeout)

def notice_time(hb, timeout, crash):
    """Seconds from a real crash until the monitor gives up: `timeout` after the last heartbeat it got."""
    last = max(a for d, a in hb if d < crash)  # heartbeats sent before the crash still arrive
    return last + timeout - crash

HOUR = 3600
print("timeout   false alarms per healthy hour (mean of 10 seeds)   min to max   mean time to notice a real crash")
for timeout in (0.15, 0.3, 1.0, 3.0):
    counts = [false_alarms(heartbeats(seed, HOUR), timeout) for seed in range(10)]
    hb = heartbeats(7, HOUR)
    rnd = random.Random(99)
    notice = sum(notice_time(hb, timeout, rnd.uniform(10, HOUR - 10)) for _ in range(1000)) / 1000
    print(f"{timeout:5.2f} s   {sum(counts) / 10:30.1f}   {min(counts):7d} to {max(counts):<3d}   {notice:21.3f} s")
```

Output:

```text
timeout   false alarms per healthy hour (mean of 10 seeds)   min to max   mean time to notice a real crash
 0.15 s                            198.4       169 to 227                   0.106 s
 0.30 s                              9.1         5 to 12                    0.256 s
 1.00 s                              3.2         0 to 6                     0.956 s
 3.00 s                              0.6         0 to 2                     2.956 s
```

| Timeout | False alarms per healthy hour (mean of 10 runs) | Range over the 10 runs | Mean time to notice a crash |
|---|---|---|---|
| 0.15 s | 198.4 | 169 to 227 | 0.11 s |
| 0.3 s | 9.1 | 5 to 12 | 0.26 s |
| 1 s | 3.2 | 0 to 6 | 0.96 s |
| 3 s | 0.6 | 0 to 2 | 2.96 s |

![[diagram: 01-detector-tradeoff | Longer timeouts remove false alarms and slow down the detection of real crashes. Results of my seeded simulation with the assumptions in the text.]]

Read three things off the table. First, each step of safety is paid for in time: the time to notice is about the timeout itself. Second, false alarms do not fall smoothly. With 150 ms the monitor reacts to a single lost heartbeat; at 3 s only the long freezes trigger it. Third, a single hour of data misleads: at 1 s one run saw 0 false alarms and another saw 6, so a test that watches one quiet hour proves little.

Three details of the code matter. A heartbeat can be lost or delayed, so the monitor sorts arrivals before it looks for gaps: a late message that arrives after a later one does not hide the gap in between. The time to notice a crash is measured from the true crash, not from the last arrival. And the long tail of freezes, which is what matters for the 1 s and 3 s rows, only shows up in the rare hours that contain a long freeze. The values in my table are not a prediction for your fleet. Measure your own pause and delay distributions, then pick the timeout.

The Raft paper makes the same bargain. Its election timeout should be an order of magnitude longer than the broadcast time and a few orders of magnitude shorter than the mean time between failures of one server, and after a leader crash the cluster is unavailable for roughly one election timeout [Raft].

## 5. Adaptive detectors: phi accrual

A fixed timeout is tuned for one network on one day. Hayashibara and colleagues proposed a detector that returns a number, not a verdict. It keeps a sliding window of recent heartbeat inter-arrival times (1,000 samples in their experiments), fits a normal distribution to them, and computes $\varphi = -\log_{10} P_{\text{later}}(t)$, where $t$ is the time since the last heartbeat and $P_{\text{later}}(t)$ is the probability that a heartbeat arrives more than $t$ after the previous one. The application picks a threshold $\Phi$. The paper reads it this way: with $\Phi = 1$ the chance that a late heartbeat later contradicts the suspicion is about 10%, with $\Phi = 2$ about 1%, with $\Phi = 3$ about 0.1% [Phi04]. The idea of reporting a level, not a yes or no, is what they call an accrual detector. Two production systems use it. Akka's documentation gives the formula $\varphi = -\log_{10}(1 - F(t))$, a default threshold of 8, and says 12 may suit cloud environments [AkkaFD]. Cassandra's `phi_convict_threshold`, the "phi value that must be reached for a host to be marked down", also defaults to 8, and its documentation says that most users should never need to adjust it [CassYaml].

The block below is my own implementation of the paper's equations, run on the same kind of simulated heartbeats as section 4 for two networks: the LAN of section 4, and a slower network with a median delay of 60 ms and a wider tail. It also runs the recipe of Chandra and Toueg: double the timeout after each false suspicion (the paper says "increases"; doubling is my choice). It is a separate program and needs nothing from earlier blocks. The "1 s pause" row follows Akka's `acceptable-heartbeat-pause` idea, which shifts the expected arrival time by a margin; the deviation floor of 50 ms is also mine [AkkaFD].

```python
import math, random
from collections import deque

PERIOD = 0.1

def arrivals(seed, seconds, median_delay=0.005, sigma=0.5, loss=0.005, freezes_per_hour=12):
    """Heartbeat arrival times at the monitor. Same model as the timeout experiment; all rates are assumptions."""
    rnd = random.Random(seed)
    pauses, t = [], 0.0
    while True:
        t += rnd.expovariate(freezes_per_hour / 3600)
        if t > seconds: break
        pauses.append((t, t + rnd.lognormvariate(math.log(0.4), 1.0)))
    out = []
    for k in range(int(seconds / PERIOD)):
        due = k * PERIOD
        send = next((end for start, end in pauses if start <= due < end), due)
        if rnd.random() >= loss:
            out.append(send + rnd.lognormvariate(math.log(median_delay), sigma))
    return sorted(out)

def phi(gap, mean, std):
    """Hayashibara et al. 2004, equations 2 to 4: phi = -log10(P(a heartbeat is later than gap)), normal distribution."""
    p_later = 0.5 * math.erfc((gap - mean) / (std * math.sqrt(2)))
    return -math.log10(p_later) if p_later > 1e-300 else 300.0

def phi_alarms(arr, threshold, window=1000, pause=0.0, min_std=0.0):
    """Counts heartbeat gaps long enough for phi to reach the threshold before the heartbeat came (a false alarm).
    phi only grows while we wait, so it is enough to evaluate it at the gap that actually happened.
    `pause` shifts the mean the way Akka's acceptable-heartbeat-pause does; `min_std` floors the deviation."""
    gaps, s, s2, alarms = deque(), 0.0, 0.0, 0
    for prev, now in zip(arr, arr[1:]):
        gap = now - prev
        if len(gaps) >= 20:                              # wait for some history
            mean = s / len(gaps)
            std = max(math.sqrt(max(s2 / len(gaps) - mean * mean, 0.0)), min_std)
            alarms += phi(gap, mean + pause, std) >= threshold
        gaps.append(gap); s += gap; s2 += gap * gap      # running sums over the sliding window
        if len(gaps) > window:
            old = gaps.popleft(); s -= old; s2 -= old * old
    return alarms

def fixed_alarms(arr, timeout):
    return sum(1 for a, b in zip(arr, arr[1:]) if b - a > timeout)

def doubling(arr, start=0.15):
    """Chandra and Toueg's recipe (section 6): when a suspicion turns out wrong, double the timeout. Returns (mistakes, final timeout)."""
    timeout, mistakes = start, 0
    for a, b in zip(arr, arr[1:]):
        if b - a > timeout:
            mistakes += 1
            timeout *= 2
    return mistakes, timeout

def notice_time(arr, detector, crash):
    """Seconds from a real crash until the detector gives up: it waits `detector(gaps)` after the last heartbeat that arrived."""
    i = max(k for k, a in enumerate(arr) if a < crash)   # the last heartbeat that got through before the crash
    gaps = [b - a for a, b in zip(arr[max(0, i - 1000):i], arr[max(1, i - 999):i + 1])]
    return arr[i] + detector(gaps) - crash

def phi_wait(threshold, pause=0.0, min_std=0.0):
    def wait(gaps):
        mean = sum(gaps) / len(gaps)
        std = max(math.sqrt(sum((g - mean) ** 2 for g in gaps) / len(gaps)), min_std)
        lo, hi = 0.0, 60.0                               # phi is increasing in the gap: bisect for the crossing point
        for _ in range(50):
            mid = (lo + hi) / 2
            lo, hi = (lo, mid) if phi(mid, mean + pause, std) >= threshold else (mid, hi)
        return hi
    return wait

detectors = {"fixed 0.3 s": (lambda a: fixed_alarms(a, 0.3), lambda g: 0.3),
             "fixed 1 s": (lambda a: fixed_alarms(a, 1.0), lambda g: 1.0),
             "phi 3": (lambda a: phi_alarms(a, 3), phi_wait(3)),
             "phi 8": (lambda a: phi_alarms(a, 8), phi_wait(8)),
             "phi 8, 1 s pause, std >= 50 ms": (lambda a: phi_alarms(a, 8, pause=1.0, min_std=0.05), phi_wait(8, 1.0, 0.05))}
networks = {"LAN, median delay 5 ms": dict(median_delay=0.005, sigma=0.5),
            "WAN, median delay 60 ms, wide tail": dict(median_delay=0.060, sigma=0.9)}
table = {name: [] for name in list(detectors) + ["timeout doubles after each mistake"]}
for net in networks.values():
    runs = [arrivals(seed, 3600, **net) for seed in range(5)]
    rnd = random.Random(99)
    crashes = [rnd.uniform(1200, 3500) for _ in range(300)]
    for name, (alarm, wait) in detectors.items():
        table[name] += [sum(alarm(a) for a in runs) / 5, sum(notice_time(runs[0], wait, c) for c in crashes) / 300]
    learned = doubling(runs[0])[1]                       # the timeout after one hour of learning on seed 0
    table["timeout doubles after each mistake"] += [sum(doubling(a)[0] for a in runs) / 5,
                                                    sum(notice_time(runs[0], lambda g: learned, c) for c in crashes) / 300]
print(f"{'':34s}  {'LAN: false alarms/h':>20s} {'notice (s)':>11s}   {'WAN: false alarms/h':>20s} {'notice (s)':>11s}")
for name, (a, n, b, m) in table.items():
    print(f"{name:34s}  {a:20.1f} {n:11.2f}   {b:20.1f} {m:11.2f}")
```

Output:

```text
                                     LAN: false alarms/h  notice (s)    WAN: false alarms/h  notice (s)
fixed 0.3 s                                          9.0        0.25                  175.0        0.23
fixed 1 s                                            3.4        0.95                    3.2        0.93
phi 3                                              190.4        0.10                  192.6        0.23
phi 8                                              170.2        0.14                    6.4        0.40
phi 8, 1 s pause, std >= 50 ms                       2.2        1.34                    1.4        1.40
timeout doubles after each mistake                   4.0        2.35                    4.0        2.33
```

![[diagram: 01-adaptive-detector | False alarms and detection time for six detectors on two simulated networks. Alarm counts in the failure color, seconds to notice in the time color. My simulation.]]

What the run shows, in my model. The fixed 0.3 s timeout that gave 9 false alarms an hour on the LAN gives 175 on the slower network. The phi detector with threshold 8 adapts to that change (6.4 alarms an hour, noticing in 0.40 s), which is what the paper claims for it. But on the LAN it gives 170 false alarms an hour, because the heartbeats there are so regular that a single lost one looks like an event many standard deviations out. A normal fit to the inter-arrival times cannot absorb lost messages and freezes, which are not normal. The margin fixes that (about 2 alarms an hour on both networks) and costs what the fixed 1 s timeout costs: 1.3 to 1.4 s to notice a crash. The doubling rule makes 4 mistakes in its first hour, then stays quiet at a timeout near 2.4 s. None of the six removes both kinds of error. Adaptation moves the timeout to where the network is; it cannot tell a frozen server from a dead one.

## 6. Two clocks, two jobs

A machine has two kinds of clock. The **wall clock** says what time of day it is, and it is adjusted: a time service can step it. Python's documentation warns that `time.time()` "can return a lower value than a previous call if the system clock has been set back" [PyTime]. The **monotonic clock** only counts forward: `time.monotonic()` is "a clock that cannot go backwards" and "is not affected by system clock updates" [PyTime].

How wall clocks get adjusted explains why. The NTP specification (RFC 5905) defines a step threshold of 125 ms and a panic threshold of 1000 s. When the offset to the reference is above the step threshold, but below the panic threshold, the clock is stepped to the correct value; a larger offset should make the program exit with a message. A smaller offset is "the normal case" and is a valid update. The reference code's own comment says the step threshold can be changed "in order to lessen the chance the clock might be stepped backwards" [RFC5905]. So a wall clock can jump, in either direction, when its synchronization gets far enough off.

The monotonic clock has its own fine print. On Linux, `CLOCK_MONOTONIC` "is not affected by discontinuous jumps in the system time (e.g., if the system administrator manually changes the clock), but is affected by frequency adjustments". It does not count time while the system is suspended; `CLOCK_BOOTTIME` does [ClockGettime]. So a monotonic clock is the right tool for an interval on one machine, but "no jumps" is not "exact". Its resolution matters too. This block prints what the clocks in my Python on my machine are (a result about this one setup):

```python
import platform, sys, time

print(f"Python {sys.version.split()[0]} on {platform.system()} {platform.release()}")
for name in ("time", "monotonic", "perf_counter"):
    info = time.get_clock_info(name)
    print(f"{name:13s} implementation={info.implementation:34s} monotonic={info.monotonic!s:5s} adjustable={info.adjustable!s:5s} resolution={info.resolution:g} s")
```

Output:

```text
Python 3.12.10 on Windows 11
time          implementation=GetSystemTimeAsFileTime()          monotonic=False adjustable=True  resolution=0.015625 s
monotonic     implementation=GetTickCount64()                   monotonic=True  adjustable=False resolution=0.015625 s
perf_counter  implementation=QueryPerformanceCounter()          monotonic=True  adjustable=False resolution=1e-07 s
```

On this setup `time.monotonic()` ticks every 15.6 ms. A timing loop that must resolve a millisecond needs `time.perf_counter()`, which is also monotonic and has a resolution of 100 ns here. Check your own platform's numbers.

Three questions are easy to confuse.

- *How long did this take?* One machine, one monotonic clock.
- *Has this deadline passed?* Usually the same monotonic clock, started when the deadline was set. A lease or a timeout is a duration, so it should be counted as one.
- *Which of these two events came first?* Not answerable from wall clocks on two machines. Use causality (the next sections), a single ordering authority, or a clock whose error is bounded and known (section 11).

Kleppmann's article gives a concrete case: Redis, which the Redlock lock algorithm is built on, uses `gettimeofday`, a wall clock and not a monotonic one, to expire keys. He notes that the manual says this clock can jump, and gives his own examples: the clock can jump "if the clock is stepped by NTP because it differs from a NTP server by too much, or if the clock is manually adjusted by an administrator" [Kleppmann]. That is one author's argument in a 2016 article, but the mechanism, a wall clock that jumps, is documented behavior of the clock itself [PyTime].

## 7. Last-write-wins and a clock that runs behind

How bad can a wall-clock comparison be? Take two writes of the same key, where B's write truly follows A's (B read A's value first), and let the store keep the write with the larger timestamp, called **last-write-wins**. This is not a hypothetical design. Cassandra's documentation says that every mutation carries a timestamp "provided either from a client clock or, absent a client-provided timestamp, from the coordinator node's clock", that updates resolve by last write wins, and that its "correctness does depend on these clocks", so a proper time synchronization process must be running [CassDynamo].

![[diagram: 01-clock-skew | B's clock runs 80 ms behind, so its later write carries a smaller timestamp and last-write-wins discards it. Right: how often that happens for four skews, in my simulation.]]

With B's clock 5 ms behind, last-write-wins kept the older write in 4.8% of such pairs. At 20 ms it was 18.2%, at 80 ms 55.2%, at 200 ms 86.3%. The loss is silent: no error, just a newer value that is gone. The closed form $1 - e^{-s/100}$ for a skew of $s$ ms, which holds when B's write follows A's by an exponentially distributed gap with a mean of 100 ms, gives the same numbers to a tenth of a percentage point, as sampling error would predict.

The block below reproduces them. Its second half is the Lamport clock of the next section, so you can see the same race go away: B takes a counter that has seen A's message, and last-write-wins kept the older write in 0.0% of pairs. The block is a complete program on its own.

```python
import random

# Part 1: last-write-wins with a clock that runs behind.
def lww_inversions(skew_ms, trials=100_000, seed=1):
    """A writes at real time 0. B reads it, then writes `gap` ms later by real time.
    Last-write-wins keeps the larger timestamp. Count how often it keeps the OLDER write."""
    rnd = random.Random(seed)
    bad = 0
    for _ in range(trials):
        gap = rnd.expovariate(1 / 100)         # assumption: B's write follows A's by 100 ms on average
        ts_a = 0.0                             # A's clock is exact
        ts_b = gap - skew_ms                   # B's clock runs skew_ms behind
        bad += ts_b < ts_a
    return bad / trials

# Part 2: a Lamport clock obeys the rules in Lamport's paper: IR1 (tick) and IR2 (jump past a received stamp).
class Process:
    def __init__(self, name):
        self.name, self.clock = name, 0
    def event(self):
        self.clock += 1                        # IR1
        return self.clock
    def send(self):
        return self.event()                    # the message carries this stamp
    def receive(self, stamp):
        self.clock = max(self.clock, stamp)    # IR2
        return self.event()

def lww_with_lamport(trials=100_000, seed=1):
    """Same race, but B's clock is a Lamport clock that has seen A's message."""
    rnd = random.Random(seed)
    bad = 0
    for _ in range(trials):
        a, b = Process("A"), Process("B")
        b.clock = rnd.randrange(0, 5)          # B's counter starts anywhere
        stamp_a = a.send()                     # A's write, shipped to B
        b.receive(stamp_a)                     # B reads it ...
        stamp_b = b.event()                    # ... then writes
        bad += stamp_b < stamp_a
    return bad / trials

print("skew of B's clock   writes where last-write-wins keeps the older one")
for skew in (0, 5, 20, 80, 200):
    print(f"{skew:9d} ms        {lww_inversions(skew) * 100:6.1f}%    (formula 1 - e^(-skew/100): {(1 - 2.718281828 ** (-skew / 100)) * 100:5.1f}%)")
print("Lamport clock instead:", f"{lww_with_lamport() * 100:.1f}%")
```

Output:

```text
skew of B's clock   writes where last-write-wins keeps the older one
        0 ms           0.0%    (formula 1 - e^(-skew/100):   0.0%)
        5 ms           4.8%    (formula 1 - e^(-skew/100):   4.9%)
       20 ms          18.2%    (formula 1 - e^(-skew/100):  18.1%)
       80 ms          55.2%    (formula 1 - e^(-skew/100):  55.1%)
      200 ms          86.3%    (formula 1 - e^(-skew/100):  86.5%)
Lamport clock instead: 0.0%
```

The 100,000 trials use seed 1. The 100 ms gap and the skews are my assumptions.

## 8. Order from cause and effect

Lamport's 1978 paper replaces "what time was it" with "what could have influenced what". Event $a$ **happened before** event $b$ if $a$ comes earlier in the same process, or $a$ sends a message that $b$ receives, or the relation chains through other events. If neither happened before the other, the events are **concurrent**: no information could have flowed between them [Lamport78].

A **Lamport clock** is one integer per process with two rules. Between any two events of a process, add 1 to its clock (rule IR1; in code, add 1 before each event). Stamp each message with the sender's clock, and when you receive one, set your clock to at least its own value and above the stamp (rule IR2) [Lamport78]. The paper's Clock Condition then holds: if $a$ happened before $b$, the stamp of $a$ is smaller than the stamp of $b$. That is why B's write in the race of section 7 always wins: it is causally later, so its stamp is larger.

The converse does not hold. A smaller stamp does not mean "happened before"; the paper notes it cannot, since that would force concurrent events to have the same time [Lamport78]. Stamps tell you an order that agrees with causality. They do not tell you whether two events were concurrent.

One more limit, from the paper itself. A person issues request A on one computer, then phones a friend who issues request B on another. The system may stamp B lower than A, because "the system has no way of knowing that A actually preceded B, since that precedence information is based on messages external to the system" [Lamport78]. His two ways out: have the user carry the stamp from A to B, or build clocks that satisfy a stronger condition tied to real time. The second idea, ordering tied to real time, is the one behind **linearizability**, which Lecture 5 defines (my connection, not Lamport's). It is also why TrueTime-style real-time order costs waiting (section 11): real time is the only thing both people share.

## 9. Vector clocks: what they prove, exactly

A Lamport clock loses information: one number cannot say whether two events are concurrent. A **vector clock** keeps one counter per process. Each process increments its own entry before an event and attaches the whole vector to every message. On a receive, it takes the entry-wise maximum with the sender's vector, then increments its own entry. The stamp of an event is the vector after that increment.

Vectors of logical clocks were published by Fidge (February 1988) and by Mattern (a workshop of 1988, printed in the 1989 proceedings); Mattern's paper says Fidge suggested them independently of him [Mattern89]. Write $V(e)$ for the vector stamp of event $e$. For two vectors, Mattern defines $u \le v$ to mean $u[i] \le v[i]$ for every $i$, and $u < v$ to mean $u \le v$ and $u \ne v$; $u \parallel v$ means neither $u < v$ nor $v < u$. His Theorem 10 then says: for all events $e$ and $e'$,

$$e \to e' \iff V(e) < V(e'), \qquad e \parallel e' \iff V(e) \parallel V(e').$$

Here $\to$ is Lamport's happened-before (Mattern writes it $<$). Both directions are in the theorem: the vectors order exactly the pairs that are causally ordered, and call concurrent exactly the pairs that are concurrent [Mattern89]. Mattern gets there through Theorem 9, an isomorphism between the lattice of consistent cuts and the lattice of possible vector times, and says he leaves its proof to the reader [Mattern89]. Fidge's version needs only one comparison. In his notation, for an event $e$ in process $p$ and an event $f$ in process $q$, $e \to f$ holds if and only if $T_e[p] < T_f[p]$, his equation EA1. He proves it for the asynchronous algorithm in his appendix A [Fidge88]. His receive rule differs in a detail (a receiver also sets the sender's own entry one higher than received, to allow for transit time), which is why his test is a strict inequality. With Mattern's rules, which this lecture uses, the same one-entry test reads $V(e)[p] \le V(f)[p]$ for two different events. That reading is my adaptation, and the program below checks it.

The program has no proof in it. It tests the theorem. It runs 3,000 random runs of three processes with up to 12 steps each, generated by Hypothesis (version 6.170.17; `pip install hypothesis==6.170.17`) [Hypothesis], computes happened-before from the event graph alone (program order and message edges, transitive closure), and compares it with the vectors for every pair. It then breaks one rule at a time and asks Hypothesis for the smallest run that exposes the break: its `find` returns "the minimal value" that satisfies a predicate [Hypothesis]. Passing 3,000 runs is evidence, not proof; the proof is in the papers. Run it as a file: Hypothesis derives its fixed seed from the test itself, so pasted into a notebook or a shell the counts below can differ (the verdict and the three minimal runs do not). The break-one-rule step shows what each rule is for.

```python
# Checks the vector-clock theorem (Mattern 1989, Theorem 10; Fidge 1988, rule EA1) with Hypothesis 6.170.17: pip install hypothesis==6.170.17
from hypothesis import find, given, settings, strategies as st

N = 3                                                    # three processes
# A run is a list of steps (p, kind, x). Process p does one event. "send": the message goes to process p+1+x (mod N).
# "recv": p takes message number x (mod how many wait for it); with nothing waiting it is a local event.
steps = st.lists(st.tuples(st.integers(0, N - 1), st.sampled_from(["local", "send", "recv"]), st.integers(0, N - 2)), max_size=12)

def execute(run, merge=True, use_received=True, tick_on_receive=True):
    """Runs the steps. Returns, per event: process, Lamport stamp, vector clock; and the true happened-before relation."""
    V, L, inbox, last = [[0] * N for _ in range(N)], [0] * N, [[] for _ in range(N)], [None] * N
    events, preds = [], []                               # preds[e]: events that directly precede e (program order, message)
    for p, kind, x in run:
        direct = [] if last[p] is None else [last[p]]    # the previous event of the same process
        got = None
        if kind == "recv" and inbox[p]:
            got = inbox[p].pop(x % len(inbox[p]))        # (sending event, its vector, its Lamport stamp)
        if got:
            direct.append(got[0])                        # the send really is a cause of this event, whatever the clock does
            if use_received:
                L[p] = max(L[p], got[2])
                V[p] = [max(a, b) for a, b in zip(V[p], got[1])] if merge else list(got[1])
        if got is None or tick_on_receive:
            L[p] += 1
            V[p][p] += 1
        events.append((p, L[p], list(V[p])))
        preds.append(direct)
        last[p] = len(events) - 1
        if kind == "send":
            inbox[(p + 1 + x) % N].append((len(events) - 1, list(V[p]), L[p]))
    before = [set() for _ in events]                     # before[e]: every event that happened before e (transitive closure)
    for e, direct in enumerate(preds):                   # events are numbered in execution order, so direct predecessors come first
        for d in direct:
            before[e] |= before[d] | {d}
    return events, before

def less(u, v):                                          # Mattern, Definition 4: u < v  iff  u <= v everywhere and u != v
    return all(a <= b for a, b in zip(u, v)) and u != v

def broken(run, **rules):
    """Some pair of events where the vectors disagree with happened-before (theorem 10), or the one-component test fails."""
    events, before = execute(run, **rules)
    for f, (pf, _, vf) in enumerate(events):
        for e, (pe, _, ve) in enumerate(events[:f]):
            if (e in before[f]) != less(ve, vf) or (f in before[e]) != less(vf, ve):
                return True                              # e -> f  iff  V(e) < V(f)
            if (e in before[f]) != (ve[pe] <= vf[pe]):
                return True                              # Fidge's test, in Mattern's convention: compare ONE entry
    return False

seen = {"runs": 0, "pairs": 0, "lamport_wrong_converse": 0}
@settings(max_examples=3000, derandomize=True, database=None, deadline=None)
@given(steps)
def theorem_holds(run):
    seen["runs"] += 1
    events, before = execute(run)
    assert not broken(run)
    for f, (_, lf, _) in enumerate(events):
        for e, (_, le, _) in enumerate(events[:f]):
            seen["pairs"] += 1
            assert (e not in before[f]) or le < lf       # Lamport Clock Condition: e -> f  implies  L(e) < L(f)
            seen["lamport_wrong_converse"] += (le < lf) and e not in before[f]   # a smaller stamp without a cause

theorem_holds()
print(f"correct rules: {seen['runs']} random runs, {seen['pairs']} pairs of events, no counterexample")
print(f"in {seen['lamport_wrong_converse']} of them ({seen['lamport_wrong_converse'] / seen['pairs']:.1%}) the earlier-run event has the smaller Lamport stamp without being a cause of the later one")

print("\nbreak one rule at a time; Hypothesis shrinks the failing run to a smallest one (p, kind, x) per step:")
mutants = {"receive overwrites own vector instead of merging": dict(merge=False),
           "receive ignores the vector in the message": dict(use_received=False),
           "no tick on a receive event": dict(tick_on_receive=False)}
for name, rules in mutants.items():
    smallest = find(steps, lambda run: broken(run, **rules), settings=settings(derandomize=True, database=None, max_examples=3000))
    print(f"  {name}: {smallest}")
```

Output:

```text
correct rules: 3000 random runs, 83686 pairs of events, no counterexample
in 26322 of them (31.5%) the earlier-run event has the smaller Lamport stamp without being a cause of the later one

break one rule at a time; Hypothesis shrinks the failing run to a smallest one (p, kind, x) per step:
  receive overwrites own vector instead of merging: [(0, 'local', 0), (0, 'local', 0), (1, 'send', 1), (0, 'recv', 0)]
  receive ignores the vector in the message: [(0, 'send', 0), (1, 'recv', 0)]
  no tick on a receive event: [(0, 'send', 0), (1, 'recv', 0)]
```

Read the three minimal runs. If a receiver overwrites its vector instead of merging, it forgets what it knew: process 0 does two local events, then receives a message and ends up with a vector that is not larger than its own earlier event, although program order says it should be. If a receiver ignores the vector in the message, or does not tick on a receive, the receive is not ordered after the send. Each rule is needed. The last number in the first block, 31.5%, says why plain Lamport stamps are not enough: in about a third of the pairs the stamps order two events that no message connects.

The next block is the random run of the earlier lecture version, kept because it shows the proportions on one trace and a concrete pair. It is a separate program.

```python
import random

N = 3                                              # three processes
def trace(seed, steps=60):
    """Random run. Each event gets a Lamport stamp and a vector clock."""
    rnd = random.Random(seed)
    lamport, vector = [0] * N, [[0] * N for _ in range(N)]
    inbox = [[] for _ in range(N)]                 # messages in flight, with the sender's stamps
    events = []                                    # (process, lamport stamp, vector clock)
    for _ in range(steps):
        p = rnd.randrange(N)
        if inbox[p] and rnd.random() < 0.6:        # receive: jump past the sender's stamps
            ls, vs = inbox[p].pop(rnd.randrange(len(inbox[p])))
            lamport[p] = max(lamport[p], ls)
            vector[p] = [max(x, y) for x, y in zip(vector[p], vs)]
        lamport[p] += 1
        vector[p][p] += 1
        events.append((p, lamport[p], list(vector[p])))
        if rnd.random() < 0.4:                     # this event also sends a message to someone else
            q = rnd.choice([x for x in range(N) if x != p])
            inbox[q].append((lamport[p], list(vector[p])))
    return events

def before(u, v):                                  # u happened before v: u <= v everywhere, and u != v
    return all(x <= y for x, y in zip(u, v)) and u != v

events = trace(seed=5)
pairs = [(a, b) for i, a in enumerate(events) for b in events[i + 1:]]
ordered = sum(before(a[2], b[2]) or before(b[2], a[2]) for a, b in pairs)
print(f"{len(events)} events, {len(pairs)} pairs")
print(f"causally ordered: {ordered} ({ordered / len(pairs) * 100:.1f}%)   concurrent: {len(pairs) - ordered}")
print("Lamport stamps put every pair in an order, so they invent an order for the concurrent pairs.")
fake = [(a, b) for a, b in pairs if not (before(a[2], b[2]) or before(b[2], a[2])) and a[1] < b[1]]
a, b = fake[0]
print(f"Example: process {a[0]} stamp {a[1]} vs process {b[0]} stamp {b[1]}: {a[1]} < {b[1]}, yet vectors {a[2]} and {b[2]} say concurrent.")
```

Output:

```text
60 events, 1770 pairs
causally ordered: 1401 (79.2%)   concurrent: 369
Lamport stamps put every pair in an order, so they invent an order for the concurrent pairs.
Example: process 2 stamp 1 vs process 0 stamp 2: 1 < 2, yet vectors [0, 0, 1] and [2, 0, 0] say concurrent.
```

The trace is one seeded random run (seed 5). The percentage depends on how often messages flow, so treat 79.2% as an example. The structure does not change: the Lamport order places stamp 1 before stamp 2 while the vectors show the two events could not have influenced each other.

![[diagram: 01-lamport-vector | Six events on three processes. Circles show Lamport stamps and brackets show vector clocks. The first event of process 0 and the second local event of process 2 have stamps 1 and 2 but are concurrent.]]

Vector clocks are used where a system must keep concurrent versions. Dynamo uses this idea to keep the versions of one key: "a vector clock is effectively a list of (node, counter) pairs", and if one version's counters are all less than or equal to another's, the first is an ancestor and "can be forgotten"; otherwise the versions are in conflict and need reconciliation [Dynamo]. Akka's cluster uses vector clocks to merge cluster state exchanged by gossip [AkkaCluster]. The cost is that a vector needs a counter per writer, so it grows with the number of nodes that write. Dynamo's answer is truncation: store a timestamp with each pair, and when the clock reaches a threshold ("say 10") remove the oldest pair. The paper admits "this truncation scheme can lead to inefficiencies in reconciliation as the descendant relationships cannot be derived accurately", and adds that "this problem has not surfaced in production" [Dynamo]. That is the authors' own report on their 2007 system. Note the trade: the exact causal test traded away to keep metadata bounded, with a wall-clock timestamp quietly returning to decide what to drop.

## 10. Hybrid logical clocks

Lamport and vector stamps carry no time of day. You cannot ask "what did the database look like at 14:00?" with them. A wall clock carries time but misorders causes. The **hybrid logical clock** (HLC) of Kulkarni and colleagues keeps both. A stamp is a pair $(l, c)$. The part $l$ follows the largest wall-clock reading the node has heard of, its own or one carried by a message; $c$ is a small counter that separates events with the same $l$. Pairs compare lexicographically. On a local or send event: set $l$ to the larger of its old value and the wall clock, and increment $c$ if $l$ did not change, else reset $c$ to 0. On a receive, $l$ becomes the largest of the old $l$, the message's $l$ and the wall clock, and $c$ is set as the paper's Figure 5 says [HLC14].

The paper proves, among other things, that if $e$ happened before $f$ then the stamp of $e$ is smaller (Theorem 1), that $l$ is never behind the wall clock (Theorem 2), and, if the wall clocks of all nodes stay within $\epsilon$ of each other, that $l$ is at most $\epsilon$ away from the wall clock (Corollary 1) and $c$ is at most $N(\epsilon + 1)$ for $N$ nodes (Corollary 3) [HLC14]. The last two need the clock-synchronization assumption. That is the price: the bound on the stamp's distance from real time is only as good as the bound on the clocks.

![[diagram: 01-hybrid-clock | B's wall clock is 80 ms behind, but its hybrid stamp takes the larger physical value from A's message, so its later write gets the larger stamp. Stamps from the code in this section.]]

The block below is my implementation of Figure 5. Part 1 reruns the race of section 7 with the hybrid clock on B. Part 2 checks Theorems 1 and 2 and the two corollaries on 2,000 random runs where each node's wall clock is off by up to 50 ms. It is a separate program, and its output is a result of my runs, not a quotation.

```python
import random

class HLC:
    """Hybrid logical clock, Kulkarni et al. 2014, Figure 5. l follows the largest physical time heard of; c breaks ties."""
    def __init__(self):
        self.l, self.c = 0, 0
    def send_or_local(self, pt):
        old = self.l
        self.l = max(old, pt)
        self.c = self.c + 1 if self.l == old else 0
        return (self.l, self.c)
    def receive(self, pt, msg):
        lm, cm = msg
        old = self.l
        self.l = max(old, lm, pt)
        if self.l == old == lm: self.c = max(self.c, cm) + 1
        elif self.l == old:     self.c += 1
        elif self.l == lm:      self.c = cm + 1
        else:                   self.c = 0
        return (self.l, self.c)

# Part 1: the 80 ms race from the first part of this lecture. A writes at real time 0, B reads it and writes 5 ms to 250 ms later.
def lww_with_hlc(skew_ms, trials=100_000, seed=1):
    rnd, older = random.Random(seed), 0
    for _ in range(trials):
        a, b = HLC(), HLC()
        gap = rnd.expovariate(1 / 100)                   # B writes `gap` ms of real time after A
        stamp_a = a.send_or_local(pt=1_000_000)          # A's physical clock is exact
        b.receive(pt=int(1_000_000 + gap / 2 - skew_ms), msg=stamp_a)   # B reads A's value halfway, with a clock skew_ms behind
        stamp_b = b.send_or_local(pt=int(1_000_000 + gap - skew_ms))
        older += stamp_b < stamp_a                       # tuples compare by l, then by c
    return older / trials

print("last-write-wins with a hybrid clock on B, whose wall clock is behind by:")
for skew in (0, 20, 80, 200):
    print(f"  {skew:3d} ms: keeps the older write in {lww_with_hlc(skew) * 100:.1f}% of pairs")

# Part 2: three nodes with physical clocks off by up to 50 ms. Check the paper's properties on random runs.
EPS, N = 50, 3                                           # largest difference between two physical clocks, in ms
worst_gap, worst_c, ok = 0, 0, True
for seed in range(2000):
    rnd = random.Random(seed)
    offset = [rnd.randint(0, EPS) for _ in range(N)]     # node i's wall clock reads real time + offset[i]
    node, inbox, real = [HLC() for _ in range(N)], [[] for _ in range(N)], 10_000
    last = [(-1, -1)] * N
    for _ in range(60):
        real += rnd.randint(1, 3)                         # the paper assumes a wall clock moves on between two events of one node
        p = rnd.randrange(N)
        pt = real + offset[p]
        if inbox[p] and rnd.random() < 0.5:
            stamp = node[p].receive(pt, inbox[p].pop(rnd.randrange(len(inbox[p]))))
        else:
            stamp = node[p].send_or_local(pt)
            if rnd.random() < 0.5:
                inbox[rnd.choice([q for q in range(N) if q != p])].append(stamp)
        ok &= stamp > last[p] and stamp[0] >= pt         # strictly increasing on one node; l is never behind the wall clock
        last[p] = stamp
        worst_gap, worst_c = max(worst_gap, stamp[0] - pt), max(worst_c, stamp[1])
print(f"2000 random runs: stamps strictly increase and l >= wall clock: {ok}")
print(f"largest l - wall clock: {worst_gap} ms (the paper's bound is the clock error, {EPS} ms); largest counter c: {worst_c} (bound N*(eps+1) = {N * (EPS + 1)})")
```

Output:

```text
last-write-wins with a hybrid clock on B, whose wall clock is behind by:
    0 ms: keeps the older write in 0.0% of pairs
   20 ms: keeps the older write in 0.0% of pairs
   80 ms: keeps the older write in 0.0% of pairs
  200 ms: keeps the older write in 0.0% of pairs
2000 random runs: stamps strictly increase and l >= wall clock: True
largest l - wall clock: 48 ms (the paper's bound is the clock error, 50 ms); largest counter c: 14 (bound N*(eps+1) = 153)
```

The hybrid clock keeps B's newer write in every one of the 100,000 pairs for every skew, as the Lamport clock did, and its stamp stayed within 50 ms of the wall clock (48 ms at worst) with a counter no larger than 14. CockroachDB's documentation says it uses hybrid logical clocks, describes the physical part as always close to local wall time, and says HLC time is always greater than or equal to the wall time. It also states the dependence on bounded clocks. A node that sees its clock out of sync with at least half the others by 80% of the configured maximum offset "crashes immediately", and serializable consistency holds whatever the skew, but skew beyond the bound "can result in violations of single-key linearizability between causally dependent transactions" [CRDBTxn]. An HLC does not remove the need for synchronized clocks; it makes the damage from imperfect ones smaller and the stamps useful.

## 11. Bounded uncertainty: the idea behind TrueTime

If you cannot make clocks agree, you can make their error explicit. Google's Spanner API, **TrueTime**, does not return a time. `TT.now()` returns an interval that is "guaranteed to contain the absolute time during which TT.now() was invoked" [Spanner]. The error bound $\epsilon$ is half the interval's width. The paper reports, for its own production system, that $\epsilon$ is "typically a sawtooth function of time, varying from about 1 to 7 ms over each poll interval", and "4 ms most of the time" [Spanner]. These are Google's figures for Google's 2012 deployment, built on GPS and atomic-clock time references.

With an interval, ordering becomes safe by waiting. Spanner's **commit wait** keeps a transaction's result invisible until the chosen commit timestamp is certainly in the past, "TT.after(s)". The paper states that, because the wait runs until that timestamp is guaranteed to be past, the expected wait is "at least $2\epsilon$"; with $\epsilon = 4$ ms that is 8 ms at minimum, and the paper says the wait is typically overlapped with Paxos communication [Spanner]. Waiting out the uncertainty is the price of being able to order transactions by time. A system with ordinary clocks and no bound cannot buy this at any price.

Compare it with the previous section. The hybrid clock accepts a bound on the clock error as an assumption and never waits; if the bound is wrong it can misorder. TrueTime makes the error part of every reading and waits it out, so a wrong bound is what it must avoid, and a large bound costs latency. Both depend on a bound; they differ in who pays when it is violated.

## 12. Pauses, leases and fencing tokens

A **lease** is a lock with an expiry: the holder may act until a deadline, and then it must stop. It looks safe because a crashed holder cannot hold the lock forever. But it hides an assumption: the holder must notice that its lease has run out. A paused process does not. Kleppmann lists what can pause a process: a stop-the-world garbage collection, a page fault, a disk read that turns into a slow network request, contention for the CPU, or an accidental stop signal. He says that stop-the-world garbage-collection pauses "have sometimes been known to last for several minutes" [Kleppmann]. The scenario is the one in the diagram.

![[diagram: 01-fencing | Client 1 gets a lease and freezes. The lease expires, client 2 takes it, and client 1 wakes and writes. A fencing token lets storage reject the old holder.]]

The fix he describes is a **fencing token**: "a number that increases (e.g. incremented by the lock service) every time a client acquires the lock", sent with every write, so that the storage service can refuse a write carrying a token older than one it has already seen [Kleppmann]. The checking must happen in the storage, since the paused client cannot be trusted to know it is late.

```python
class LockService:
    """Hands out a lease on one lock. Every grant gets a larger number: the fencing token."""
    def __init__(self, lease):
        self.lease, self.token, self.holder, self.expires = lease, 0, None, 0.0
    def acquire(self, who, now):
        if self.holder is None or now >= self.expires:
            self.token += 1
            self.holder, self.expires = who, now + self.lease
            return self.token
        return None

class Storage:
    """Remembers the highest token it has seen and refuses anything older."""
    def __init__(self, fenced):
        self.fenced, self.highest, self.value = fenced, 0, "start"
    def write(self, who, token, value):
        if self.fenced and token < self.highest:
            return f"{who} write REJECTED (token {token} < {self.highest})"
        self.highest = max(self.highest, token)
        self.value = value
        return f"{who} write accepted (token {token})"

for fenced in (False, True):
    lock, disk = LockService(lease=10.0), Storage(fenced)
    print("fencing on" if fenced else "fencing off")
    t1 = lock.acquire("client-1", now=0.0)          # client-1 gets the lease, token 1 ...
    # ... then freezes for 15 s (a pause it cannot see). The lease expires at t = 10.
    t2 = lock.acquire("client-2", now=11.0)         # client-2 gets the lease, token 2
    print("  ", disk.write("client-2", t2, "from client-2"))
    print("  ", disk.write("client-1", t1, "from client-1"), "<- wakes at t = 15, still believes it holds the lock")
    print("   final value:", disk.value)
```

Output:

```text
fencing off
   client-2 write accepted (token 2)
   client-1 write accepted (token 1) <- wakes at t = 15, still believes it holds the lock
   final value: from client-1
fencing on
   client-2 write accepted (token 2)
   client-1 write REJECTED (token 1 < 2) <- wakes at t = 15, still believes it holds the lock
   final value: from client-2
```

The lock service and the storage here are thirty lines of toy code, not a real lock service. Note what the fix needs: the storage must be able to compare tokens, and the lock service must hand out a strictly increasing number. A lease with no token gives you a lock that is safe only while no process ever pauses past its expiry. That assumption is a bet on bounded drift and bounded pauses, and the second part cannot be checked in the place where it matters, inside the paused process. This is why fencing tokens move the decision to a component that stays awake.

Whether a given lock service is safe is argued from its own assumptions, and writers disagree. The Redlock author replied to Kleppmann the next day. He argued that a random unique token per lock, used for a compare-and-set on the shared resource, serves the same purpose as an increasing counter and needs less from the store, and that Redlock assumes only that processes count time at about the same speed, not that clocks agree [Antirez16]. Kleppmann's article argues for increasing tokens, and against Redlock's timing assumptions. I read both and give no verdict on any product. The mechanism is what this lecture teaches: if an expired holder can still act, only the resource can stop it.

## Worked example

Everything below is a result of my simulations, with seeds and assumptions as stated; the code is in the blocks above.

1. **Pick a timeout.** Requirement: at most about one false alarm an hour, and a real crash noticed within 5 seconds. From the table in section 4, 3 s gives 0.6 false alarms an hour on average (range 0 to 2) and notices a crash in 2.96 s on average. 1 s gives 3.2 and fails the first requirement. 3 s passes both, in this model. If the network may change (section 5), a margin-based phi detector with a 1 s pause gave about 2 false alarms an hour on both networks and noticed in 1.4 s, which also passes.
2. **Cost of a bad clock.** Writes by B follow A's by 100 ms on average. B's clock 20 ms behind loses 18.2% of the newer writes under last-write-wins. The closed form $1 - e^{-s/100}$ gives 18.1%. With a Lamport or hybrid clock on B the loss is 0.0%.
3. **What stamps promise.** In a seeded random run of 3 processes and 60 events (1,770 pairs of events), 1,401 pairs (79.2%) are ordered by cause and effect and 369 are concurrent. A Lamport clock puts all 1,770 pairs in some order, so it invents an order for the 369 concurrent ones. The vectors of the pair (process 2, stamp 1) and (process 0, stamp 2) are $[0,0,1]$ and $[2,0,0]$: neither is below the other, so by Theorem 10 the events are concurrent.
4. **The theorem under test.** 3,000 random runs, 83,686 pairs of events: vectors and happened-before agreed in every pair; three broken rules were each caught with a run of at most four steps.

Lesson: choose the timeout by the cost of each mistake, never compare wall clocks across machines for ordering, and remember that a stamp order is not a causal order unless the stamp is a vector.

## Limits and open questions

**Established by primary sources:** the Lamport clock rules and the Clock Condition; the vector-clock theorem (Mattern's Theorem 10, Fidge's EA1, proved for his algorithm in his appendix A); the statement and the assumptions of the FLP result; the failure-detector classes and the timeout that grows after each mistake; Raft's separation of safety from timing; the hybrid clock's theorems under the bound on clock error; TrueTime's interval API and commit-wait rule; the documented behavior of wall and monotonic clocks and of NTP's step threshold.

**Claimed by authors about their own systems, not independently confirmed here:** Google's $\epsilon$ of 1 to 7 ms; Dynamo's remark that clock truncation has not caused problems; the incident figures in the network collection; the phi paper's reading of a threshold as the chance of a mistake, which holds when inter-arrival times are normal, and which my own run shows breaking when heartbeats are lost.

**Contested.** Whether a lock service built on loosely synchronized clocks is safe in practice. Kleppmann and the Redlock author each argue from their own model; I opened both and state the mechanism, not a verdict on any product. How well the network really behaves: nobody has good data, and the reports are deployment-specific.

**Mine:** every rate in the simulations (freezes per hour, loss rate, delay distribution, the gap between writes), every result computed from them, my implementations of phi and of the hybrid clock, the doubling rule, and the one-entry vector test in Mattern's convention. They show the shape of the trade-offs. They do not describe your system.

**Open.** How to pick a timeout automatically. Phi and the doubling rule move the problem to a threshold or a margin; my experiment shows the margin does most of the work. FLP says that without a timing assumption consensus cannot terminate, and a detector that must never be wrong cannot exist in an asynchronous system; a design that needs the detector to be right will fail on the day it is wrong. What I did not check: how any real system sets its margins, or how often its clocks violate the bound. External causality, the user who carries a stamp from one computer to another, has no general automatic answer short of real-time ordering and its waiting.

## In practice

**Decisions this informs.**

- *Timeouts and failure detection.* Derive the timeout from measured pause and delay distributions, and write down both costs: false-alarm rate and time to notice. If heartbeats are regular, add a margin for lost messages and pauses, as phi detectors do.
- *Time.* Use a monotonic clock for durations and deadlines (`time.monotonic`, or `time.perf_counter` for fine timing), and a wall clock only for display and for records meant to be read by humans.
- *Which write wins.* A client's wall-clock timestamp should not decide. Use a version issued by one authority (a row version or log position), a Lamport or hybrid stamp, or keep both versions and reconcile.
- *Leases.* Give every lease a fencing token and make the resource check it.

**In a code review, look for:** `time.time()` or `datetime.now()` in a subtraction; a timestamp from one host compared with a timestamp from another; a timeout constant with no stated basis; a failure detector's output that directly triggers a promotion or a lock release; a lock or lease whose protected resource does not check a token; a check-then-act on a lease with no re-check at the point of action.

**Metrics to watch:** the false-suspicion rate and the detection time of every detector; the clock offset of every host and its alarm threshold (CockroachDB's rule of stopping a node at 80% of the maximum offset is one example [CRDBTxn]); the longest pause of each process (garbage-collection logs); the share of writes rejected by a fencing check, which should be rare but nonzero and tells you pauses exist.

A small, honest lease check. It counts a margin off the end and uses the monotonic clock. It is still not enough alone, because a process can pause between the check and the write; that gap is what the token is for.

```python
import time

class Lease:
    def __init__(self, seconds, margin):
        self.expires = time.monotonic() + seconds - margin   # stop early, never late

    def valid(self):
        return time.monotonic() < self.expires

lease = Lease(seconds=1.0, margin=0.25)                      # usable for 0.75 s
print("fresh:", lease.valid())
time.sleep(0.9)
print("after 0.9 s:", lease.valid())
```

Output:

```text
fresh: True
after 0.9 s: False
```

**Common mistakes.** Treating a one-hour test of a timeout as proof. Comparing `created_at` columns written on different hosts. Assuming that "the lock has a TTL" means "only one holder at a time". Reading a Lamport stamp as proof of cause.

## Explain it back

<details><summary>Prompt: Explain to a colleague why a timeout is a guess, and how you would choose one.</summary>

A good explanation covers:
- A frozen, a crashed and a slow server look the same from outside, and the FLP model states that a dead process cannot be told from a slow one.
- A timeout adds a timing assumption; wrong guesses are false alarms (live peer declared dead) and slow detection (real crash noticed late).
- The numbers from the simulation: 198.4 false alarms an hour at 0.15 s against 0.6 at 3 s, and 0.11 s against 2.96 s to notice; a single hour of data misleads.
- What an adaptive (phi) detector changes and what it cannot: it follows the network, but needs a margin for lost heartbeats and pauses.
- Act on a detector's output as one vote, not as a fact.
</details>

<details><summary>Prompt: Which clock would you use for a duration, a lease, an ordering of writes on two machines, and a snapshot "as of 14:00"? Say why.</summary>

A good explanation covers:
- Durations and lease expiry on one machine: a monotonic clock, with its limits (frequency adjustments, suspend, resolution).
- Wall clocks can be stepped by NTP (step threshold 125 ms) and are different on every machine; last-write-wins with a clock 20 ms behind lost 18.2% of newer writes.
- Ordering by cause: Lamport clocks (agree with causality, cannot show concurrency) or vector clocks (exactly happened-before, cost grows with writers).
- A snapshot "as of" a time needs time in the stamp: a hybrid logical clock, or TrueTime's interval and commit wait; both depend on a bound on the clock error.
</details>

<details><summary>Prompt: State what a vector clock lets you conclude, and how you would check an implementation.</summary>

A good explanation covers:
- The rules: tick your own entry, attach the vector, take the entry-wise maximum on receive, then tick.
- Mattern's Theorem 10: $e \to e'$ iff $V(e) < V(e')$, and concurrency iff the vectors are incomparable; Fidge's one-entry version.
- A Lamport stamp only gives one direction (cause implies smaller stamp).
- The check: compute happened-before from the event graph independently and compare for every pair; break each rule and see the test fail.
- The cost: one counter per writer, and what Dynamo gives up by truncating.
</details>

<details><summary>Prompt: A client holds a lease, pauses for a minute, and wakes up. What can go wrong and how do you stop it?</summary>

A good explanation covers:
- The lease expired while the client could not see it; another client took the lock and wrote.
- The old client still believes it holds the lock and writes; nothing in the client can prevent it.
- A fencing token that increases at every grant, sent with every write; the storage remembers the highest token and rejects older ones.
- The requirement that the resource can compare tokens; the author's reply on Redlock (random token with compare-and-set) as the other design, and that the debate is about assumptions.
</details>

## Interview questions

<details><summary>Question: A service calls a peer and hears nothing for two seconds. What do you know, and what do you do?</summary>

Model answer. Only that nothing arrived. The request may have been lost, the peer may have crashed before or after doing the work, it may be paused or slow, or the reply may have been lost; from the caller's side these look the same, and in the FLP model a dead process cannot be told from a slow one. So the timeout is a guess I act on. I pick it from the cost of each mistake: a short one gives false alarms (198 an hour at 0.15 s in the lecture's simulation), a long one notices a real crash late (2.96 s at 3 s). I treat the verdict as one vote and design the action so a wrong guess costs time, not correctness.

Weak answer: "The server is down, so retry or fail over." It treats silence as proof. A paused server wakes up and carries on.

Follow-up: FLP says consensus is impossible. Why do real systems work? FLP assumes a fully asynchronous model with no timing at all. Real systems assume partial synchrony: safety never depends on timing, and progress needs timing to behave eventually, which is how Raft is built.
</details>

<details><summary>Question: How would you choose a failure-detector timeout, and what does a phi accrual detector change?</summary>

Model answer. Measure the heartbeat inter-arrival and pause distributions, then pick by the two costs: false alarms against time to notice. In the lecture's model, 3 s gave 0.6 false alarms an hour and 2.96 s to notice, 1 s gave 3.2 and 0.96 s. A fixed value is tuned for one network: the 0.3 s timeout that gave 9 alarms an hour on the LAN gave 175 on a slower network. Phi accrual (Akka's default threshold and Cassandra's `phi_convict_threshold` are both 8) fits the recent inter-arrival times and returns a suspicion level, so it follows the network (6.4 alarms on the slower one). But it assumes roughly normal arrivals: on the regular LAN it fired on every lost heartbeat (170 an hour), and it needed a margin (a pause term) to behave, at about the cost of a fixed 1 s timeout. It does not tell a freeze from a crash.

Weak answer: "Use a short timeout so you recover fast." It ignores false alarms; the simulation's 0.15 s timeout raised about 198 false alarms an hour.

Follow-up: What guarantee does a doubling timeout give? Chandra and Toueg: in a partially synchronous system it implements an eventually perfect detector, with possibly many early mistakes and a slow detector afterward (4 mistakes in the first hour here, then about 2.3 s to notice).
</details>

<details><summary>Question: Why is it wrong to order writes by wall-clock timestamps from two machines, and what do you use instead?</summary>

Model answer. The clocks differ by an unknown amount, and NTP can step them. Take a write by B that causally follows a write by A, with B's clock behind. Last-write-wins keeps the larger timestamp and silently drops B's newer write: 18.2% of pairs at 20 ms of skew in the simulation, 55.2% at 80 ms (the closed form is $1 - e^{-s/100}$ for an exponential gap with a 100 ms mean). Cassandra does resolve by client or coordinator timestamps and its documentation says correctness depends on the clocks. Instead: a version from one authority, a Lamport or hybrid logical clock stamp (0.0% loss in the runs), or keep both versions and reconcile, as Dynamo does.

Weak answer: "Sync the clocks with NTP." Synchronization reduces the error and never removes it, and the loss rate depends on the skew relative to the gap between writes.

Follow-up: What does a Lamport stamp not tell you? Whether two events are concurrent. A smaller stamp does not mean happened-before; the Clock Condition only goes one way.
</details>

<details><summary>Question: State the vector-clock theorem and say how you would test an implementation.</summary>

Model answer. Each process keeps a vector with one counter per process; it ticks its own entry for an event, sends the vector in messages, and on a receive takes the entry-wise maximum and then ticks. With $u < v$ meaning $u \le v$ in every entry and $u \ne v$, Mattern's Theorem 10 says $e \to e'$ iff $V(e) < V(e')$, and $e \parallel e'$ iff the vectors are incomparable. Fidge's form needs one comparison: $e$ in process $p$ happened before $f$ iff $T_e[p] < T_f[p]$ in his notation. To test, I would compute happened-before directly from the event graph and compare it with the vectors for all pairs on random runs (the lecture does this with Hypothesis, 83,686 pairs, no counterexample) and mutate each rule to see the test fail.

Weak answer: "Vector clocks are Lamport clocks with more numbers." The extra numbers are what give the converse, which Lamport stamps lack.

Follow-up: What does it cost? A counter per writing process, so the stamp grows with the number of writers. Dynamo truncates the oldest pair at about 10, at the price of inexact reconciliation.
</details>

<details><summary>Question: What is a hybrid logical clock and when would you pick it over a Lamport or vector clock?</summary>

Model answer. A pair (physical part, counter). The physical part follows the largest wall-clock reading the node has seen, so stamps stay close to real time; the counter separates events with the same physical part; pairs compare lexicographically. If $e$ happened before $f$ then the stamp of $e$ is smaller, so it behaves like a Lamport clock for causality, and it carries a time you can use for "as of 14:00" snapshots, with one fixed-size stamp. The bounds on its distance from the wall clock and on the counter hold only if the wall clocks stay within a known $\epsilon$. CockroachDB uses it, and stops a node whose clock is too far off, because skew beyond the bound can break linearizability between causally dependent transactions. I would choose it when I need time-like stamps and fixed size; a vector clock when I must detect concurrency.

Weak answer: "It is a more accurate clock." It is not more accurate; it is a logical clock kept near the wall clock.

Follow-up: How does it differ from TrueTime? TrueTime returns an interval with a bound and waits out the uncertainty (commit wait, at least $2\epsilon$); the hybrid clock never waits and relies on the bound holding.
</details>

<details><summary>Question: A lock service hands out leases. A client holds one, pauses, and wakes up after it has expired. How do you keep it from corrupting data, and is a lease with a TTL enough?</summary>

Model answer. A TTL is not enough: the client cannot notice that it paused, so it may write as the old holder while the new holder writes too. Use a fencing token: a number that increases at every grant, sent with every write; the storage remembers the highest token it has seen and rejects older ones. In the lecture's toy, the stale write with token 1 is rejected after token 2 has written. The check must be in the resource, since the paused client cannot be trusted. Requirements: a strictly increasing token from the lock service, and a resource that can compare. The Redlock author argues a random token with compare-and-set also works and that Redlock needs only clocks of similar speed; Kleppmann argues the opposite; the mechanism is the same: only the resource can stop an expired holder.

Weak answer: "Make the lease longer, or check the clock before every write." A pause can fall between the check and the write, and a longer lease only makes it rarer.

Follow-up: Where do you get the token? From the lock service (a counter incremented per grant), or a version or log position of the resource itself.
</details>

## Check yourself

<details><summary>A monitor sees no heartbeat for 2 seconds. What can it conclude?</summary>Only that nothing arrived. The server may have crashed, be frozen, be slow, or the network may have lost the messages. In the simulation a frozen server and a crashed one produce identical silence. The monitor can act on the suspicion, but it cannot know.</details>

<details><summary>In my simulation, why did a 150 ms timeout give about 198 false alarms an hour while 3 s gave 0.6?</summary>With a 100 ms heartbeat, 150 ms tolerates almost no delay: one lost message or a short freeze is enough to fire it. Only freezes longer than 3 s trigger the long timeout. The price is that a real crash takes about 3 s to notice instead of about 0.1 s.</details>

<details><summary>Which clock do you use to time a request on one machine, and why?</summary>The monotonic clock. It does not jump when the system time is set, so the elapsed time is never negative or distorted by a time-service step. A wall clock can be set back between two readings. It can still run slightly fast or slow, since frequency adjustments apply, and on some platforms it ticks coarsely.</details>

<details><summary>Machine B's clock is 20 ms behind. Why does last-write-wins sometimes keep the older write?</summary>B writes after reading A's value, but B stamps the write with its own slow clock. If the real gap between the writes is shorter than 20 ms, B's stamp is smaller than A's, so the store treats B's newer write as older and drops it. In my simulation, with a 100 ms average gap, this happened in 18.2% of pairs.</details>

<details><summary>Two events have Lamport stamps 3 and 5. Did the first happen before the second?</summary>Not necessarily. The Clock Condition only says that if one event happened before another, its stamp is smaller. The reverse fails: the events can be concurrent. Vector clocks tell the difference exactly (Mattern's Theorem 10): the first happened before the second if and only if its vector is below the second's in every entry and not equal.</details>

## References
