---
format: 2
course: distributed-systems
order: 8
slug: recovery-and-operations
title: Recovery and operations
promise: Say what a snapshot, a membership change and a restore each protect, and what each can lose. Change a Raft cluster's members without ever allowing two majorities, recover a cluster that has lost its quorum and show exactly which acknowledged writes came back, restore a database to a chosen moment, rewind a failed primary, and check that damage is found before the day you need the backup.
visibility: public
video: false
minutes: 65
objectives:
  - Explain how snapshots and log compaction keep a Raft log finite, what a follower that is too far behind receives, and where etcd's own settings fit.
  - Show why switching a cluster from one set of servers to another in one step allows two majorities, and how joint consensus and one-server-at-a-time changes prevent it, including the 2015 bug in the second.
  - Add a member to a real etcd cluster as a learner and explain why adding it as a voter can lose the quorum.
  - "Recover from quorum loss two ways, say which acknowledged writes each way keeps, and prove it with a history checker."
  - Restore PostgreSQL to a point in time, rewind a failed primary, and say what checksums, manifests and test restores each catch.
prerequisites: [replication-and-state-machines, consensus-and-raft, consistency-models, distributed-transactions]
sources:
  - { id: Raft, title: "Ongaro and Ousterhout, In Search of an Understandable Consensus Algorithm (extended version), sections 6 and 7 and Figure 13 (opened 2026-11-26)", url: "https://raft.github.io/raft.pdf", used_for: "joint consensus, the three membership issues, snapshots, InstallSnapshot and its receiver steps, the reasons for independent snapshots" }
  - { id: Ongaro14, title: "Ongaro, Consensus: Bridging Theory and Practice (Stanford PhD dissertation, 2014), chapters 4 and 5 (opened 2026-11-26)", url: "https://web.stanford.edu/~ouster/cgi-bin/papers/OngaroPhD.pdf", used_for: "single-server membership changes, non-voting servers, the disruptive-server problem, log compaction" }
  - { id: Bug2015, title: "Ongaro, bug in single-server membership changes (raft-dev mailing list, 2015-07-10; read 2026-11-26)", url: "https://groups.google.com/g/raft-dev/c/t4xj6dJTP6E", used_for: "the three counter-examples and the fix: no new configuration until the leader has committed an entry of its own term" }
  - { id: EtcdReconf, title: "etcd v3.7 documentation, Runtime reconfiguration (opened 2026-11-26)", url: "https://etcd.io/docs/v3.7/op-guide/runtime-configuration/", used_for: "one change at a time, a majority must be up, learners, restart after majority failure" }
  - { id: EtcdLearner, title: "etcd v3.7 documentation, Learner design (opened 2026-11-26)", url: "https://etcd.io/docs/v3.7/learning/design-learner/", used_for: "why a voting add can lose quorum; what a learner does and does not do" }
  - { id: EtcdRecovery, title: "etcd v3.7 documentation, Disaster recovery (opened 2026-11-26)", url: "https://etcd.io/docs/v3.7/op-guide/recovery/", used_for: "snapshot save, status and restore; new cluster identity; the revision going back; the integrity hash" }
  - { id: EtcdMaint, title: "etcd v3.7 documentation, Maintenance (opened 2026-11-26)", url: "https://etcd.io/docs/v3.7/op-guide/maintenance/", used_for: "Raft log retention and --snapshot-count; history compaction; defragmentation" }
  - { id: EtcdCorrupt, title: "etcd v3.7 documentation, Data corruption (opened 2026-11-26)", url: "https://etcd.io/docs/v3.7/op-guide/data_corruption/", used_for: "initial and periodic corruption checks, the corrupt alarm, what to do after it" }
  - { id: EtcdChg36, title: "etcd CHANGELOG-3.6 (read 2026-11-26)", url: "https://github.com/etcd-io/etcd/blob/main/CHANGELOG/CHANGELOG-3.6.md", used_for: "--snapshot-count default lowered from 100,000 to 10,000" }
  - { id: PGChecksumsChap, title: "PostgreSQL 16 documentation, 30.2 Data Checksums (opened 2026-11-26)", url: "https://www.postgresql.org/docs/16/checksums.html", used_for: "checksums are verified each time a page is read; only data pages are protected" }
  - { id: EtcdPlatforms, title: "etcd v3.7 documentation, Supported platforms (opened 2026-11-26)", url: "https://etcd.io/docs/v3.7/op-guide/supported-platform/", used_for: "AMD64 Windows is Tier 3" }
  - { id: PGArchive, title: "PostgreSQL 16 documentation, 26.3 Continuous Archiving and Point-in-Time Recovery (opened 2026-11-26)", url: "https://www.postgresql.org/docs/16/continuous-archiving.html", used_for: "archive_command, base backups, the recovery procedure, recovery targets, timelines" }
  - { id: PGRewind, title: "PostgreSQL 16 documentation, pg_rewind (opened 2026-11-26)", url: "https://www.postgresql.org/docs/16/app-pgrewind.html", used_for: "what pg_rewind does, its requirements, the WAL it needs" }
  - { id: PGChecksums, title: "PostgreSQL 16 documentation, pg_checksums (opened 2026-11-26)", url: "https://www.postgresql.org/docs/16/app-pgchecksums.html", used_for: "offline checksum verification" }
  - { id: PGVerify, title: "PostgreSQL 16 documentation, pg_verifybackup (opened 2026-11-26)", url: "https://www.postgresql.org/docs/16/app-pgverifybackup.html", used_for: "what a backup manifest check does and does not prove" }
  - { id: PGWalConfig, title: "PostgreSQL 16 documentation, 20.5 Write Ahead Log (recovery targets) (opened 2026-11-26)", url: "https://www.postgresql.org/docs/16/runtime-config-wal.html", used_for: "recovery_target_time, _name, _xid, _lsn and recovery_target_action" }
  - { id: PGWalRel, title: "PostgreSQL 16 documentation, 30.1 Reliability (opened 2026-11-26)", url: "https://www.postgresql.org/docs/16/wal-reliability.html", used_for: "data pages are not checksummed by default" }
  - { id: PGRepl, title: "PostgreSQL 16 documentation, 20.6 Replication (wal_keep_size) (opened 2026-11-26)", url: "https://www.postgresql.org/docs/16/runtime-config-replication.html", used_for: "what wal_keep_size keeps" }
  - { id: SRE26, title: "Beyer et al., Site Reliability Engineering (O'Reilly, 2016), chapter 26, Data Integrity: What You Read Is What You Wrote (opened 2026-11-26)", url: "https://sre.google/sre-book/data-integrity/", used_for: "backups against recovery, layers of defense, out-of-band validation, testing recovery" }
checked: 2026-11-26
---

## In brief

A town registry keeps a ledger. Every change is one line, numbered. Every so often a clerk photocopies the whole register as it stands at line 5,000, and the pages before that line can go in the shredder. A new clerk starts from the photocopy and reads on from line 5,001. After a fire, the registry is rebuilt the same way: the latest photocopy that survived, plus whatever ledger pages survived after it.

That is most of what recovery is: a copy of the state at a known position, and the log after it. The rest is what can go wrong around that plan. The board of clerks can change, and during the change two groups must never both think they are the board. A fire can burn so many offices that no majority is left. A clerk can erase a page by mistake, and every office copies the erasure within a second.

This lecture runs each of those on real software. Raft keeps its log finite with snapshots, and sends one to a follower that is too far behind. It changes membership without ever allowing two majorities, and a 2015 bug shows how subtle that is. A real etcd cluster adds members as non-voting learners, because a voting member that never starts can cost it the quorum. When a majority is gone, no protocol helps; the choices are about which acknowledged writes to give up, and the lecture-5 checker names them. In PostgreSQL, archived log plus a base backup restores the database to a chosen moment, and `pg_rewind` brings a failed primary back as a follower. Checksums and manifests find damage; only a restore proves a backup.

Where the analogy breaks: after a fire the registry can see which ledger pages burned. A cluster that lost two of three machines cannot see which writes it acknowledged lived only on those machines. And a registry has one board; a cluster can have two groups who each believe they are the board.

## 1. What can go wrong, and what each failure needs

Lectures 3 and 4 made a cluster survive the loss of a minority of its machines. That is one row of a longer table, and replication helps with only some of the others.

| What went wrong | Does a replica help? | What helps | Where |
|---|---|---|---|
| One machine dies | Yes: the others carry on | A new member joins and catches up | Sections 2 to 5 |
| A majority is gone for good | No: no majority can agree | Restart from the best surviving copy or a backup, and accept a loss | Section 6 |
| Someone deletes the wrong rows, or a bug writes bad data | No: every replica copies it in a moment | Restore to a moment before it | Section 7 |
| An old primary returns with writes nobody else has | It is the stale copy | Rewind it to the new history, or rebuild it | Section 8 |
| A disk flips bits in a file | Only if the damage is noticed before it spreads or ages out of every backup | Checksums, hashes and checks of backups | Section 9 |
| The cluster changes shape | A change in who counts as a majority is itself a risk | A membership protocol | Sections 3 to 5 |

The Site Reliability Engineering book says it in one sentence: "replication and redundancy are not recoverability" [SRE26]. It also reports that in a study of 19 recovery efforts at Google the most common user-visible scenarios were "data deletion or loss of referential integrity caused by software bugs", and the hardest were corruption found weeks or months late [SRE26]. Replication copies those faithfully.

Two terms recur. I define them as I use them; they are common words in operations, and I have not taken the definitions from one source. The **recovery point** is the moment you can return to, and the **recovery point objective** is how much acknowledged data you may lose, measured as the time between the recovery point and the failure. The **recovery time objective** is how long the service may be down while you recover. A cluster that replicates synchronously to three machines has a recovery point objective of nothing for one machine's loss and none worth the name for the loss of two; a nightly backup has up to a day. Section 6 puts numbers on the first case.

## 2. Snapshots and log compaction

A replicated log grows with every command. Lecture 3 showed that a snapshot of the state at index $k$, plus the log after $k$, equals a full replay, so the log before $k$ may be discarded. Raft adds the rules that make it work between servers [Raft].

Each server takes snapshots on its own, covering only committed entries. The snapshot holds the state, the **last included index** and **last included term** (so the next consistency check has something to match), and the latest cluster configuration. The paper rejected a design where only the leader snapshots and sends it to everyone: it wastes bandwidth and complicates the leader [Raft].

The leader still needs to send snapshots in one case. A follower may be so far behind that the entries it needs are gone, and a new server joining has no log at all. For those, the leader sends **InstallSnapshot**. Figure 13 of the paper gives the receiver's steps: reply at once if the term is old; write the chunks to a file; when the last chunk arrives, save it. If an existing log entry has the same index and term as the snapshot's last included entry, keep the entries after it; otherwise discard the whole log. Then reset the state machine from the snapshot and load its configuration [Raft].

The word "snapshot" means three things in etcd, and mixing them up is a common source of confusion:

- **The Raft snapshot**, the one above. `--snapshot-count` is the number of applied entries between snapshots; after it, the server persists the snapshot and truncates old entries. When a slow follower asks for entries before the compacted index, the leader sends the snapshot and the follower overwrites its state [EtcdMaint]. `--snapshot-catchup-entries` is, in the binary's own `--help`, the "number of entries for a slow follower to catch up after compacting the raft storage entries", so a slightly slow follower does not need a whole snapshot.
- **A backup**, made with `etcdctl snapshot save` (section 6).
- **History compaction**, a different thing again. etcd keeps every revision of every key, and `etcdctl compact` drops old revisions. That frees space in the key-value database; it does not shorten the Raft log [EtcdMaint].

The program below shows the first meaning on a real cluster (etcd v3.7.4, three members, 127.0.0.1 only, ports 48650 to 48655). I set `--snapshot-count 20` and `--snapshot-catchup-entries 5`, far below the defaults, so that 110 writes are enough to compact. A follower is killed, the others take 110 writes, and the follower is restarted. The block counts each member's snapshot files, looks in the follower's log for the sign that it was sent a snapshot, and then asks whether it is serving.

```python
# Log compaction in a real etcd cluster (v3.7.4), 127.0.0.1 only, ports 48650 to 48655: a follower falls so far behind that the leader
# has thrown away the entries it needs. Download etcd, unzip it, and set ETCD_DIR to the folder with etcd and etcdctl.
import glob, json, os, shutil, subprocess, tempfile, time

ETCD_DIR = os.environ.get("ETCD_DIR", "etcd-v3.7.4-windows-amd64")
EXE = ".exe" if os.name == "nt" else ""
NAMES = ("n1", "n2", "n3")
CLIENT = {n: 48650 + i for i, n in enumerate(NAMES)}
PEER = {n: 48653 + i for i, n in enumerate(NAMES)}
DATA, procs = tempfile.mkdtemp(), {}

def start(name):
    cluster = ",".join(f"{n}=http://127.0.0.1:{p}" for n, p in PEER.items())
    procs[name] = subprocess.Popen(
        [os.path.join(ETCD_DIR, "etcd" + EXE), "--name", name, "--data-dir", os.path.join(DATA, name),
         "--snapshot-count", "20", "--snapshot-catchup-entries", "5",           # snapshot every 20 applied entries; keep only 5 for slow followers
         "--listen-client-urls", f"http://127.0.0.1:{CLIENT[name]}", "--advertise-client-urls", f"http://127.0.0.1:{CLIENT[name]}",
         "--listen-peer-urls", f"http://127.0.0.1:{PEER[name]}", "--initial-advertise-peer-urls", f"http://127.0.0.1:{PEER[name]}",
         "--initial-cluster", cluster, "--initial-cluster-token", "demo"],
        stdout=subprocess.DEVNULL, stderr=open(os.path.join(DATA, name + ".log"), "ab"))

def ctl(*args, endpoints=None):
    eps = ",".join(f"127.0.0.1:{CLIENT[n]}" for n in (endpoints or procs))
    return subprocess.run([os.path.join(ETCD_DIR, "etcdctl" + EXE), f"--endpoints={eps}", "--command-timeout=3s", *args], capture_output=True, text=True)

def wait(cond, seconds=20):
    end = time.monotonic() + seconds
    while time.monotonic() < end:
        try:
            if cond(): return True
        except Exception:
            pass
        time.sleep(0.2)
    return False

try:
    for n in NAMES: start(n)
    wait(lambda: ctl("put", "warmup", "1").returncode == 0)
    procs.pop("n3").kill()                                                      # n3 stops hearing the log
    for i in range(110): ctl("put", f"key{i}", "v", endpoints=["n1", "n2"])
    time.sleep(1)
    snaps = {n: len(glob.glob(os.path.join(DATA, n, "member", "snap", "*.snap"))) for n in ("n1", "n2")}
    print("snapshot files after 110 writes with --snapshot-count 20 (one per 20 entries; etcd keeps the newest 5 by default):", snaps)
    start("n3")
    sent = wait(lambda: any("receiving database snapshot" in l for l in open(os.path.join(DATA, "n3.log"), errors="replace")), 15)
    print("the restarted follower was sent a snapshot, because the entries it needed were gone:", sent)
    time.sleep(2)
    alive = ctl("endpoint", "status", endpoints=["n3"]).returncode == 0
    print("the follower then applied it and is serving:", alive)
    log = [json.loads(l) for l in open(os.path.join(DATA, "n3.log"), errors="replace") if l.startswith("{")]   # the follower's log: one JSON object per line
    why = [e for e in log if "rename" in json.dumps(e)]
    if why:                                                                     # the error text names two paths; keep the first words and the last
        print("the follower's log says:", why[0]["error"].split(" (rename")[0], "-", why[0]["error"].rsplit(": ", 1)[1].rstrip(")"))
finally:
    for n in list(procs): procs.pop(n).kill()
    time.sleep(0.5)
    shutil.rmtree(DATA, ignore_errors=True)
```

Output:

```text
snapshot files after 110 writes with --snapshot-count 20 (one per 20 entries; etcd keeps the newest 5 by default): {'n1': 5, 'n2': 5}
the restarted follower was sent a snapshot, because the entries it needed were gone: True
the follower then applied it and is serving: False
the follower's log says: failed to rename database snapshot file - Access is denied.
```

The first two lines are what the lecture's theory predicts. Each member kept snapshot files as the log grew, and the restarted follower was sent a database snapshot because the entries it needed were gone. The third line is a failure on this machine, and I report it as one. The follower did not apply the snapshot: its log says etcd could not rename the received snapshot file over the open database file and the server stopped. The leader's half of the protocol worked and the follower's half did not. etcd lists AMD64 Windows as Tier 3: "guaranteed to build, may be lightly tested (or not), and so it should be considered unstable" [EtcdPlatforms]. On a Linux machine the same program should end in `True`, but I did not run it there.

One more detail. The default `--snapshot-count` is 10,000: etcd v3.6 lowered it from 100,000 [EtcdChg36], and the v3.7.4 binary's `--help` and start-up log both say 10,000. The v3.7 maintenance page still says 100,000 [EtcdMaint]; it is out of date. A higher count holds more entries in memory and gives a slow follower longer to catch up [EtcdMaint].

![[diagram: 08-compaction | The leader's log is a snapshot, a few retained entries and the newest entries. A follower that stopped at an early entry needs one that no longer exists, so the leader sends it the snapshot. Illustrative indexes; the numbers 20 and 5 are the settings of the block above. On this Windows build the follower's apply failed (section 2).]]

## 3. Changing the members: why one step is unsafe

A cluster's configuration is the list of servers whose votes count. "Majority" means a majority of that list. Everything in lectures 3 and 4 assumed the list never changes. Real clusters grow, shrink and replace dead machines, so the list must change too, while the cluster keeps running.

The obvious way is to give every server the new list and let each switch when it gets it. The Raft paper says why it fails: servers switch at different times, and "the cluster can potentially split into two independent majorities" [Raft]. Some servers, still on the old list, form a majority of it and elect a leader. Others, on the new list, form a majority of that and elect a different leader in the same term.

The check below is exhaustive for small clusters. For each change it lists every majority of the old configuration and every majority of the new one, and looks for a pair that shares no server. A pair like that is two groups that can decide independently.

```python
from itertools import combinations

def majorities(servers):
    """Every set of servers that counts as a majority of `servers` (all sets with more than half of them)."""
    need = len(servers) // 2 + 1
    return [set(c) for r in range(need, len(servers) + 1) for c in combinations(sorted(servers), r)]

def disjoint(old, new):
    """A majority of the old configuration and a majority of the new one that share no server: two leaders could be elected."""
    return next(((a, b) for a in majorities(old) for b in majorities(new) if not a & b), None)

CHANGES = {
    "add one server to 3":            ({1, 2, 3}, {1, 2, 3, 4}),
    "add one server to 4":            ({1, 2, 3, 4}, {1, 2, 3, 4, 5}),
    "remove one server from 5":       ({1, 2, 3, 4, 5}, {1, 2, 3, 4}),
    "go from 3 servers to 5 at once": ({1, 2, 3}, {1, 2, 3, 4, 5}),
    "replace one of 3 at once":       ({1, 2, 3}, {1, 2, 4}),
}
for name, (old, new) in CHANGES.items():
    pair = disjoint(old, new)
    print(f"{name:32s} two disjoint majorities possible: {str(bool(pair)):5s}" + (f"  e.g. old {sorted(pair[0])} and new {sorted(pair[1])}" if pair else ""))

old, new = {1, 2, 3}, {1, 2, 3, 4, 5}                 # joint consensus: a decision needs a majority of the old AND a majority of the new
joint = [set(a) | set(b) for a in majorities(old) for b in majorities(new)]
print("joint rule, 3 to 5: every joint quorum meets every old majority and every new majority:",
      all(j & m for j in joint for m in majorities(old) + majorities(new)))

# The 2015 bug in single-server changes (Ongaro, raft-dev): two leaders in different terms each start a one-server change from the SAME configuration.
# Each differs from the old one by one server, but the two new configurations can differ from each other by two.
def rivals_from(n):                                   # all pairs of one-server changes of an n-server cluster whose new configurations have disjoint majorities
    c = set(range(1, n + 1))
    steps = {f"remove {s}": c - {s} for s in sorted(c)} | {f"add {s}": c | {s} for s in (n + 1, n + 2)}
    pairs = list(combinations(steps, 2))
    return [(a, b) for a, b in pairs if disjoint(steps[a], steps[b])], len(pairs)
for n in (3, 4, 5, 6):
    found, total = rivals_from(n)
    print(f"rival one-server changes of {n} servers: {len(found)} of {total} pairs can have disjoint majorities" + (f", e.g. {found[0]}" if found else ""))
print("kinds of rival pairs for 4 servers (Ongaro's three counter-examples):", sorted({(a.split()[0], b.split()[0]) for a, b in rivals_from(4)[0]}))
```

Output:

```text
add one server to 3              two disjoint majorities possible: False
add one server to 4              two disjoint majorities possible: False
remove one server from 5         two disjoint majorities possible: False
go from 3 servers to 5 at once   two disjoint majorities possible: True   e.g. old [1, 2] and new [3, 4, 5]
replace one of 3 at once         two disjoint majorities possible: True   e.g. old [1, 3] and new [2, 4]
joint rule, 3 to 5: every joint quorum meets every old majority and every new majority: True
rival one-server changes of 3 servers: 0 of 10 pairs can have disjoint majorities
rival one-server changes of 4 servers: 15 of 15 pairs can have disjoint majorities, e.g. ('remove 1', 'remove 2')
rival one-server changes of 5 servers: 0 of 21 pairs can have disjoint majorities
rival one-server changes of 6 servers: 28 of 28 pairs can have disjoint majorities, e.g. ('remove 1', 'remove 2')
kinds of rival pairs for 4 servers (Ongaro's three counter-examples): [('add', 'add'), ('remove', 'add'), ('remove', 'remove')]
```

Read the first five lines. Adding one server to a cluster of 3 or 4, or removing one from a cluster of 5, can never give two disjoint majorities, because a majority of the smaller set and a majority of the larger set together hold more servers than the larger set has. Going from 3 servers to 5 in one step can: servers 1 and 2 are a majority of the old three, and servers 3, 4 and 5 a majority of the new five. Replacing one of three servers in one step can too. A replacement is an add and a remove, and has to be two steps.

The sixth line is the idea of joint consensus: a decision in the transition needs a majority of the old and a majority of the new, so it overlaps every majority of either. The last five lines are the 2015 bug of section 4.

![[diagram: 08-overlap | Five membership changes. Adding or removing one server never allows two disjoint majorities; a jump from 3 to 5, or a replacement of one of 3, does. Output of the block above.]]

## 4. Joint consensus, one server at a time, and the bug between them

Two published answers, both from the Raft authors.

**Joint consensus** (the paper) passes through a transition configuration, written $C_{old,new}$. Log entries are replicated to the servers of both configurations. Any server of either may be leader. Agreement, for elections and for committing, needs separate majorities from both. A server uses the latest configuration in its log whether or not it is committed. The leader first appends $C_{old,new}$; once it is committed, the leader appends $C_{new}$, and once that is committed the old configuration is irrelevant [Raft]. At no time can $C_{old}$ and $C_{new}$ decide alone.

The paper names three more issues that any scheme must handle [Raft]:

1. New servers start with no log, and could slow commits while they catch up. They join first as **non-voting members**, receive entries, and are counted only when they have caught up.
2. The leader may not be in the new configuration. It then steps down once $C_{new}$ is committed, and until then it manages a cluster that does not include it.
3. Removed servers may disrupt the cluster. A removed server hears no heartbeats, times out, and starts elections with bigger terms, which forces the real leader to step down. The paper's rule: servers ignore RequestVote messages for the minimum election timeout after hearing from a current leader. The dissertation calls the disruptive-server problem "surprisingly subtle" [Raft] [Ongaro14].

**Single-server changes** (the dissertation, section 4.1) are simpler. The leader adds or removes one server at a time, because "any majority of the old cluster overlaps with any majority of the new cluster": the first five lines of the block above are that statement, checked. The new configuration takes effect as soon as it is appended to the log, not when it is committed, and the leader must not start another change until the previous entry is committed. Servers accept AppendEntries from a leader that is not in their configuration, and vote for candidates that are not, so that a server being added or removed can still take part [Ongaro14]. A bigger change is several single steps in a row.

Then, on 2015-07-10, Ongaro reported a bug in the single-server algorithm, found by Huanchen Zhang (working with Brandon Amos) while formalizing it in a class project at Carnegie Mellon. Within one term, one leader can ensure that each configuration differs from the previous one by one server. Across terms, two leaders can each start a one-server change from the same old configuration, and the two new configurations can differ from each other by two servers. The bug mail gives three counter-examples from a 4-server cluster (an add against a remove, two adds, two removes), and limits the bug to clusters that start with an even number of servers, with concurrent changes and a lost leader. In each, a change is committed by one leader's majority; a server that has not seen it, but has the other leader's uncommitted entry, wins an election in a later term; and the committed entry is overwritten [Bug2015]. The last lines of the block above find all of these: 15 of the 15 pairs of rival one-server changes of a 4-server cluster allow disjoint majorities, and 28 of 28 for 6 servers, but 0 of 10 for 3 servers and 0 of 21 for 5. The mail's fix is a single `if`: a leader may not append a new configuration entry until it has committed an entry from its own term. Raft implementations already append a no-op when a leader is elected, so the change delays membership requests until that no-op commits [Bug2015]. The mail says joint consensus is not affected, and also says there was no formal safety proof of membership changes at the time of writing [Bug2015].

The lesson is not that single-server changes are wrong. A protocol short enough to fit on a page is still subtle, and implementations need testing by schedule exploration (Lecture 9 finds this very bug with a model checker). If you build on a library, check that it has the fix.

## 5. Membership on a real cluster: learners and the voting-add trap

etcd's runtime reconfiguration changes members one at a time: "To increase from 3 to 5 members, issue two add operations", and the cluster can process only one change at a time [EtcdReconf]. A change needs a majority of the existing members up: you cannot repair a cluster that has lost its quorum by adding a member to it. The page also warns that removing a member from a two-member cluster is unsafe [EtcdReconf].

The danger in adding is subtle, and it is the reason for learners [EtcdLearner]. Take three voters. Add a fourth, as a voting member, and the quorum becomes 3 of 4 at once. If the new machine is not up yet, because it was mistyped, started late or cannot be reached, any failure of one of the old three leaves 2 of 4 up. The cluster cannot write, and a configuration change needs a majority too, so it cannot be repaired from the inside. The design page describes the case: once the cluster has lost its quorum there is no way to revert the membership change, and it recommends removing an unhealthy member first when replacing it, because an add changes the size of the quorum [EtcdLearner].

The fix is Raft's non-voting member (issue 1 of section 4). etcd has had **learners** since v3.4. A learner receives the leader's log, never votes, does not count for the quorum, never promotes itself, and rejects client reads and writes. A promote request fails until the learner has caught up with the leader. A cluster may have one learner at a time [EtcdLearner] [EtcdReconf].

The block below does the dangerous add and the safe one on a real three-member cluster (etcd v3.7.4, ports 48650 to 48657). Part A adds a voting member and never starts it. With three old members up the cluster still has 3 of 4, so it works, and nothing warns you. Then one old member is killed. Part B starts again with a learner: the learner is added and not started, one old member is killed, the cluster still has 2 of 3 voters and writes work. The learner is then started with `--initial-cluster-state existing`, a write sent to it is refused, and after it has caught up it is promoted. The block finishes by removing the dead member. Each line is a yes or no, so the run can be repeated.

```python
# Changing the membership of a real etcd cluster (v3.7.4), 127.0.0.1 only, ports 48650 to 48657.
# Download etcd from github.com/etcd-io/etcd/releases/tag/v3.7.4, unzip it, and set ETCD_DIR to the folder with etcd and etcdctl.
import json, os, re, shutil, subprocess, tempfile, time

ETCD_DIR = os.environ.get("ETCD_DIR", "etcd-v3.7.4-windows-amd64")
EXE = ".exe" if os.name == "nt" else ""
NAMES = ("n1", "n2", "n3", "n4")
CLIENT = {"n1": 48650, "n2": 48651, "n3": 48652, "n4": 48656}
PEER = {"n1": 48653, "n2": 48654, "n3": 48655, "n4": 48657}
DATA, procs = tempfile.mkdtemp(), {}

def start(name, state="new", initial=("n1", "n2", "n3")):
    cluster = ",".join(f"{n}=http://127.0.0.1:{PEER[n]}" for n in initial)
    procs[name] = subprocess.Popen(
        [os.path.join(ETCD_DIR, "etcd" + EXE), "--name", name, "--data-dir", os.path.join(DATA, name), "--log-level", "error",
         "--listen-client-urls", f"http://127.0.0.1:{CLIENT[name]}", "--advertise-client-urls", f"http://127.0.0.1:{CLIENT[name]}",
         "--listen-peer-urls", f"http://127.0.0.1:{PEER[name]}", "--initial-advertise-peer-urls", f"http://127.0.0.1:{PEER[name]}",
         "--initial-cluster", cluster, "--initial-cluster-state", state, "--initial-cluster-token", "demo"],
        stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)

def ctl(*args, endpoints=None, timeout=3):
    eps = ",".join(f"127.0.0.1:{CLIENT[n]}" for n in (endpoints or [n for n in procs if n != "n4"]))
    return subprocess.run([os.path.join(ETCD_DIR, "etcdctl" + EXE), f"--endpoints={eps}", f"--command-timeout={timeout}s", *args],
                          capture_output=True, text=True)

def put(key="x", value="1", endpoints=None):
    return ctl("put", key, value, endpoints=endpoints).returncode == 0

def members():
    return {m.get("name") or "(not started)": m for m in json.loads(ctl("member", "list", "-w", "json").stdout)["members"]}

def wait(cond, seconds=20):
    end = time.monotonic() + seconds
    while time.monotonic() < end:
        try:
            if cond(): return True
        except Exception:
            pass
        time.sleep(0.2)
    return False

def add(name, *flags):
    reply = []
    # etcd refuses to add a member while it considers the cluster unhealthy (--strict-reconfig-check, on by default), so retry for a while
    wait(lambda: reply.append(ctl("member", "add", name, f"--peer-urls=http://127.0.0.1:{PEER[name]}", *flags)) or reply[-1].returncode == 0, 30)
    return re.search(r"Member ([0-9a-f]+) added", reply[-1].stdout).group(1)

try:
    for n in NAMES[:3]: start(n)
    print("three members up, a write is acknowledged:", wait(lambda: put()))

    print("\nA. add a VOTING member and never start it (the mistake the learner design describes)")
    voter = add("n4")
    print("  members:", len(members()), "- all three old members up, quorum is now 3 of 4, a write is acknowledged:", put())
    procs.pop("n3").kill()
    print("  one old member fails (2 of 4 up): a write is acknowledged:", put())
    start("n3")
    wait(lambda: put())
    print("  the old member restarts: writes resume:", put())
    ctl("member", "remove", voter)
    print("  the unstarted member is removed again; members:", len(members()))

    print("\nB. add a LEARNER, then promote it after it has caught up")
    learner = add("n4", "--learner")
    procs.pop("n3").kill()
    print("  a learner added but not started; one old member fails (2 of 3 voters up): a write is acknowledged:", wait(lambda: put()))
    start("n4", state="existing", initial=NAMES)
    wait(lambda: ctl("endpoint", "status", endpoints=["n4"]).returncode == 0)
    print("  learner started; the member list marks it as a learner:", members()["n4"].get("isLearner", False))
    print("  a client write sent to the learner is rejected:", not put(endpoints=["n4"]))
    print("  promote after it has caught up:", wait(lambda: ctl("member", "promote", learner).returncode == 0))
    print("  voters now:", sum(1 for m in members().values() if not m.get("isLearner")), "(one of them is the dead n3)")
    dead = format(members()["n3"]["ID"], "x")
    print("  remove the dead member:", wait(lambda: ctl("member", "remove", dead).returncode == 0))
    print("  members:", sorted(members()), "- a write is acknowledged:", wait(lambda: put()))
finally:
    for n in list(procs): procs.pop(n).kill()
    time.sleep(0.5)
    shutil.rmtree(DATA, ignore_errors=True)
```

Output:

```text
three members up, a write is acknowledged: True

A. add a VOTING member and never start it (the mistake the learner design describes)
  members: 4 - all three old members up, quorum is now 3 of 4, a write is acknowledged: True
  one old member fails (2 of 4 up): a write is acknowledged: False
  the old member restarts: writes resume: True
  the unstarted member is removed again; members: 3

B. add a LEARNER, then promote it after it has caught up
  a learner added but not started; one old member fails (2 of 3 voters up): a write is acknowledged: True
  learner started; the member list marks it as a learner: True
  a client write sent to the learner is rejected: True
  promote after it has caught up: True
  voters now: 4 (one of them is the dead n3)
  remove the dead member: True
  members: ['n1', 'n2', 'n4'] - a write is acknowledged: True
```

In part A, writes work with all three old members up and stop when one old member fails. The cluster had been one failure from losing its quorum since the add. Part B shows the quorum staying at 2 of 3 while the learner is absent, the learner refusing client writes, and the promotion succeeding once it had caught up. ("voters now: 4" counts the dead member, which stays a voter until removed; removing it brought the count to three.)

![[diagram: 08-quorum-learner | A fourth member that never starts. Added as a voter, the quorum rises to 3 of 4 and one failure stops writes. Added as a learner, the quorum stays at 2 of 3 and writes continue. Results of the block above.]]

The flag `--strict-reconfig-check` is on by default and, in the binary's `--help`, "reject[s] reconfiguration requests that would cause quorum loss". It did not stop part A: with three old members up, a fourth voter that has not started still leaves 3 of 4 members able to answer, and the check cannot see the next failure. In my first attempt the add was refused with "unhealthy cluster" right after the cluster started, so the program retries it. The strict check is a guard against some mistakes and not a replacement for adding as a learner.

## 6. When a majority is gone

If two of three members are lost for good, the cluster cannot commit anything, and no protocol can bring it back, because the protocol's promise was that a majority had every committed write. All that remains are choices, and each is a choice of which acknowledged writes to give up. The etcd documentation describes the restart after a majority failure as creating a new cluster from old data, forcing one member to become the cluster, and adding the others one at a time [EtcdReconf]. There are two sources for that old data.

**A. Force a survivor.** `etcd --force-new-cluster` on a surviving member's data directory rewrites the membership to that one member. It serves what its log held. Its help text calls it an "unsafe feature". If that member was behind when the others died, acknowledged writes it never saw are gone.

**B. Restore a snapshot.** `etcdctl snapshot save` writes a backup from a live member; `etcdutl snapshot restore` builds a fresh data directory from it. The restore creates new member and cluster identities and a new logical cluster, so the documented way to restore a cluster is to restore each member from the same file [EtcdRecovery]. The restore checks the snapshot's integrity hash, and a copied database file needs `--skip-hash-check` [EtcdRecovery]. Everything written after the snapshot was taken is gone, whatever the surviving members held.

The documentation warns about a side effect of both: "existing clients may perceive the revision going back". The restore command has `--bump-revision` and `--mark-compacted` for this [EtcdRecovery]; I did not run them.

The program below stages a disaster and runs both recoveries. It builds on lecture 5: the check function is that lecture's search with both rules, linearizable and sequential (every key starts at 0 and a write sets it to 1, so a read of an absent key is a read of 0). The scenario is a three-member cluster on etcd v3.7.4, 127.0.0.1 only, ports 48650 to 48655.

The scenario: write `k01` to `k05`; save a snapshot from one member and check it with `etcdutl snapshot status`; write `k06` and `k07`, and compare all three members' key-value hashes (`etcdctl endpoint hashkv`); kill a follower, which becomes the stale survivor holding the first seven writes; write `k08` to `k10`, acknowledged by the other two; check the live cluster as a control; lose the other two members and delete their directories; run recovery A, then recovery B on fresh directories; finally try to restore a damaged copy of the snapshot.

The history for each recovery has a client that wrote each key and got an acknowledgment, and a later reader that sees what the recovered cluster has. A key that the recovered cluster lacks reads as 0 after an acknowledged write of 1, which no linearizable order allows. (A write whose outcome is unknown would get an end time of infinity, as in lecture 5. Here every write was acknowledged.)

```python
# Lose two of three etcd members, recover two ways, and check which acknowledged writes survived. etcd v3.7.4, 127.0.0.1 only, ports 48650 to 48655.
# Download etcd from github.com/etcd-io/etcd/releases/tag/v3.7.4, unzip it, and set ETCD_DIR to the folder with etcd, etcdctl and etcdutl.
import json, os, shutil, subprocess, tempfile, time
from functools import lru_cache

ETCD_DIR = os.environ.get("ETCD_DIR", "etcd-v3.7.4-windows-amd64")
EXE = ".exe" if os.name == "nt" else ""
NAMES = ("n1", "n2", "n3")
CLIENT = {n: 48650 + i for i, n in enumerate(NAMES)}
PEER = {n: 48653 + i for i, n in enumerate(NAMES)}
ROOT, procs = tempfile.mkdtemp(), {}
tool = lambda name: os.path.join(ETCD_DIR, name + EXE)

def check(ops, model="linearizable"):
    """The search of lecture 5. ops: (client, key, start, end, 'W' or 'R', value); every key starts at 0.
    'linearizable': the order must respect real time. 'sequential': it must respect only each client's own order."""
    n, keys = len(ops), sorted({o[1] for o in ops})
    def must_precede(a, b):
        if model == "linearizable": return ops[a][3] < ops[b][2]
        return ops[a][0] == ops[b][0] and ops[a][2] < ops[b][2]
    before = [[j for j in range(n) if j != i and must_precede(j, i)] for i in range(n)]
    @lru_cache(maxsize=None)
    def search(done, values):
        if done == (1 << n) - 1: return True
        for i in range(n):
            if done >> i & 1 or any(not done >> j & 1 for j in before[i]): continue
            _, key, _, _, kind, v = ops[i]; k = keys.index(key)
            if kind == "W": nxt = values[:k] + (v,) + values[k + 1:]
            elif values[k] == v: nxt = values
            else: continue
            if search(done | 1 << i, nxt): return True
        return False
    return search(0, (0,) * len(keys))

def start(name, base, token, extra=()):
    cluster = ",".join(f"{n}=http://127.0.0.1:{p}" for n, p in PEER.items())
    procs[name] = subprocess.Popen(
        [tool("etcd"), "--name", name, "--data-dir", os.path.join(base, name), "--log-level", "error",
         "--listen-client-urls", f"http://127.0.0.1:{CLIENT[name]}", "--advertise-client-urls", f"http://127.0.0.1:{CLIENT[name]}",
         "--listen-peer-urls", f"http://127.0.0.1:{PEER[name]}", "--initial-advertise-peer-urls", f"http://127.0.0.1:{PEER[name]}",
         "--initial-cluster", cluster, "--initial-cluster-token", token, *extra], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)

def ctl(*args, endpoints=None, timeout=3):
    eps = ",".join(f"127.0.0.1:{CLIENT[n]}" for n in (endpoints or procs))
    return subprocess.run([tool("etcdctl"), f"--endpoints={eps}", f"--command-timeout={timeout}s", *args], capture_output=True, text=True)

def wait(cond, seconds=20):
    end = time.monotonic() + seconds
    while time.monotonic() < end:
        try:
            if cond(): return True
        except Exception:
            pass
        time.sleep(0.2)
    return False

def revision(name):
    return json.loads(ctl("endpoint", "status", "-w", "json", endpoints=[name]).stdout)[0]["Status"]["header"]["revision"]

def recovered_history(acked, label):
    """Read every key after the recovery. A key that is gone reads as 0; a key that is there reads as 1."""
    present = set(ctl("get", "--prefix", "k", "--keys-only").stdout.split())
    t = time.monotonic()
    reads = [("c2", k, t + i * 0.01, t + i * 0.01 + 0.005, "R", int(k in present)) for i, k in enumerate(sorted({o[1] for o in acked}))]
    lost = sorted({o[1] for o in acked} - present)
    print(f"  {label}: keys that survived {len(present)} of {len(acked)}; acknowledged writes lost: {lost or 'none'}")
    print(f"  {label}: the history is linearizable: {check(acked + reads)}")
    by_writer = [("c1",) + r[1:] for r in reads]       # the same reads, made by the client that wrote the keys
    print(f"  {label}: sequential rule, reader is another client: {check(acked + reads, 'sequential')}; reader is the writing client: {check(acked + by_writer, 'sequential')}")

try:
    base = os.path.join(ROOT, "old")
    for n in NAMES: start(n, base, "old")
    wait(lambda: ctl("put", "warmup", "1").returncode == 0)
    acked = []
    def write(i):                                         # one write of a new key; recorded only if the cluster acknowledged it
        key = f"k{i:02d}"
        t0 = time.monotonic(); ok = ctl("put", key, "1").returncode == 0; t1 = time.monotonic()
        if ok: acked.append(("c1", key, t0, t1, "W", 1))
    for i in range(1, 6): write(i)
    snap = os.path.join(ROOT, "snapshot.db")
    ctl("snapshot", "save", snap, endpoints=["n1"])
    status = json.loads(subprocess.run([tool("etcdutl"), "snapshot", "status", snap, "-w", "json"], capture_output=True, text=True).stdout)
    print(f"snapshot taken after k05: {status['totalKey']} keys, revision {status['revision']}")
    for i in (6, 7): write(i)
    time.sleep(1)
    hashes = {h["Endpoint"]: h["HashKV"]["hash"] for h in json.loads(ctl("endpoint", "hashkv", "-w", "json").stdout)}
    print("all three members report the same key-value hash:", len(set(hashes.values())) == 1)
    status = lambda n: json.loads(ctl("endpoint", "status", "-w", "json", endpoints=[n]).stdout)[0]["Status"]
    leader = next(n for n in NAMES if status(n)["leader"] == status(n)["header"]["member_id"])
    stale = next(n for n in NAMES if n != leader)         # a follower is down for the next three writes: it will be the stale survivor
    lost = [n for n in NAMES if n != stale]
    procs.pop(stale).kill()
    for i in (8, 9, 10): write(i)
    before = revision(lost[0])
    print(f"{len(acked)} writes acknowledged, revision {before}; the survivor holds only the first 7")
    recovered_history(acked, "before the disaster")
    for n in lost:                                        # the two members that hold every write are lost for good, disks included
        procs.pop(n).kill()
    time.sleep(0.5)
    for n in lost: shutil.rmtree(os.path.join(base, n), ignore_errors=True)
    start(stale, base, "old")
    wait(lambda: ctl("endpoint", "status", endpoints=[stale]).returncode == 0)
    print("two members lost: a write is acknowledged by the survivor:", ctl("put", "after", "1", endpoints=[stale], timeout=2).returncode == 0)
    procs.pop(stale).kill(); time.sleep(0.5)

    print("\nRecovery A: force the stale survivor to become a one-member cluster")
    start(stale, base, "old", ["--force-new-cluster"])
    wait(lambda: ctl("endpoint", "status", endpoints=[stale]).returncode == 0)
    recovered_history(acked, "A")
    print("  A: the revision a client sees went backwards:", revision(stale) < before)
    procs.pop(stale).kill(); time.sleep(0.5)

    print("\nRecovery B: restore the snapshot into three fresh members, a new cluster")
    new = os.path.join(ROOT, "restored")
    cluster = ",".join(f"{n}=http://127.0.0.1:{p}" for n, p in PEER.items())
    for n in NAMES:
        subprocess.run([tool("etcdutl"), "snapshot", "restore", snap, "--name", n, "--data-dir", os.path.join(new, n), "--initial-cluster", cluster,
                        "--initial-cluster-token", "restored", "--initial-advertise-peer-urls", f"http://127.0.0.1:{PEER[n]}"], capture_output=True, check=True)
    for n in NAMES: start(n, new, "restored")
    wait(lambda: ctl("put", "warmup", "1").returncode == 0)
    recovered_history(acked, "B")
    print("  B: the revision a client sees went backwards:", revision("n1") < before)

    bad = os.path.join(ROOT, "bad.db")                    # a snapshot copy with some bytes flipped in the middle
    data = bytearray(open(snap, "rb").read()); data[len(data) // 2: len(data) // 2 + 64] = bytes(64)
    open(bad, "wb").write(data)
    r = subprocess.run([tool("etcdutl"), "snapshot", "restore", bad, "--data-dir", os.path.join(ROOT, "bad")], capture_output=True, text=True)
    print("\nrestoring a damaged copy of the snapshot is refused:", r.returncode != 0)
finally:
    for n in list(procs): procs.pop(n).kill()
    time.sleep(0.5)
    shutil.rmtree(ROOT, ignore_errors=True)
```

Output:

```text
snapshot taken after k05: 6 keys, revision 7
all three members report the same key-value hash: True
10 writes acknowledged, revision 12; the survivor holds only the first 7
  before the disaster: keys that survived 10 of 10; acknowledged writes lost: none
  before the disaster: the history is linearizable: True
  before the disaster: sequential rule, reader is another client: True; reader is the writing client: True
two members lost: a write is acknowledged by the survivor: False

Recovery A: force the stale survivor to become a one-member cluster
  A: keys that survived 7 of 10; acknowledged writes lost: ['k08', 'k09', 'k10']
  A: the history is linearizable: False
  A: sequential rule, reader is another client: True; reader is the writing client: False
  A: the revision a client sees went backwards: True

Recovery B: restore the snapshot into three fresh members, a new cluster
  B: keys that survived 5 of 10; acknowledged writes lost: ['k06', 'k07', 'k08', 'k09', 'k10']
  B: the history is linearizable: False
  B: sequential rule, reader is another client: True; reader is the writing client: False
  B: the revision a client sees went backwards: True

restoring a damaged copy of the snapshot is refused: True
```

Read the output in order.

- **Before the disaster:** all ten acknowledged writes were there and the history is linearizable. The three members' key-value hashes agreed.
- **After the loss of two members:** the survivor could not acknowledge a write.
- **Recovery A** kept seven keys and lost `k08`, `k09` and `k10`. The survivor had never seen them. The checker says the history is not linearizable: three writes that the cluster acknowledged are not in the cluster that now exists. (Under lecture 5's sequential rule this history passes, because the reader is another client; the printed line shows it fails that rule too if the writing client reads.)
- **Recovery B** kept five keys, exactly the snapshot, and lost `k06` to `k10`: it threw away the two writes the survivor had beyond the snapshot. The checker also says not linearizable.
- In both, the revision a client sees went backwards.
- The damaged snapshot copy was refused at restore.

Neither recovery loses nothing, and the amount depends on which copy you choose and how old it is. A is better here because the survivor was newer than the snapshot; had the snapshot been taken after the survivor stopped, B would have kept more. Before forcing a survivor, compare what each survivor has applied (`etcdctl endpoint status` shows each member's Raft index) and start from the one furthest along. A client that got an acknowledgment for `k09` has no way to know it was lost: the acknowledgment was true when sent and false after the recovery, the unknown-outcome problem of lecture 5, only slower. Anything downstream that kept a copy now holds something the database does not.

![[diagram: 08-recovery-paths | Ten acknowledged writes, a snapshot after the fifth, and a survivor that has the first seven. Forcing the survivor loses three writes; restoring the snapshot loses five. Results of the block above.]]

A recovery point objective of "no loss" belongs to a cluster that still has its majority. Past that, it belongs to the backup schedule and to the survivor you picked, which is why backup frequency is a business decision (section 10).

## 7. Point-in-time recovery for a database

Replication cannot undo a deletion: the delete is a committed command, and every replica applies it. What can undo it is a copy of the past, and a log from which to replay forward from that copy to just before the mistake. PostgreSQL calls this **continuous archiving and point-in-time recovery** [PGArchive].

The procedure has three ingredients. A **base backup** is a copy of the data directory (`pg_basebackup`). **Archiving** copies each finished write-ahead log (WAL) segment to a safe place as soon as it is complete: `archive_mode = on` and an `archive_command` that copies `%p`, the segment's path, to a file named `%f` in the archive. The manual's Windows example is `copy "%p" "C:\\server\\archivedir\\%f"` [PGArchive]. To recover, you restore the base backup files, remove whatever is in `pg_wal`, set the recovery configuration (`restore_command` is required, and the target, such as `recovery_target_time`), and create an empty `recovery.signal` file. The server then replays the archive until it reaches the target, and stops or promotes depending on `recovery_target_action` [PGArchive]. After an archive recovery the server begins a **new timeline**, so that WAL written after recovery does not overwrite the archived WAL of the old history [PGArchive].

The block below runs this on PostgreSQL 16.2 (the binaries that ship with the `pgserver` Python package; the programs `initdb`, `pg_ctl`, `psql`, `pg_basebackup`, `pg_verifybackup`, `pg_checksums` and `pg_rewind` are called directly; set `PG_BIN` to their folder; ports 48644 to 48646). It has three parts, in order. This section covers the first.

1. **PITR.** `initdb --data-checksums`, archiving on with the Windows `copy` form, 100 rows, a base backup, 100 more rows, and a note of the time. Then the accident: `DELETE FROM orders WHERE id <= 150`, followed by 50 honest new rows. The server is stopped, the base backup is verified, copied to a new directory, and recovered to the noted time.
2. **Integrity** (section 9). The restored cluster is checked with `pg_checksums`; 16 bytes of one page are overwritten; the check and a query are repeated. A copy of the base backup with one file zeroed goes through `pg_verifybackup`.
3. **Rewind** (section 8). A new primary and standby, a failover with the old primary still running, a write on each, and `pg_rewind`.

The `cp` form of the commands, for Linux, is the manual's form for Unix and I did not run it.

```python
# Point-in-time recovery, damaged data and a rewound old primary on PostgreSQL 16.2, 127.0.0.1 only, ports 48644 to 48646.
# PG_BIN is the folder with initdb, pg_ctl, psql, pg_basebackup, pg_verifybackup, pg_checksums and pg_rewind.
import os, pathlib, shutil, subprocess, tempfile, time

BIN = os.environ.get("PG_BIN", "")
ROOT = pathlib.Path(tempfile.mkdtemp())
ARCHIVE = ROOT / "archive"; ARCHIVE.mkdir()
PRIMARY, STANDBY, RESTORED = 48644, 48645, 48646
WIN = os.name == "nt"

def run(name, *args, check=True):
    return subprocess.run([str(pathlib.Path(BIN) / name), *map(str, args)], capture_output=True, text=True, stdin=subprocess.DEVNULL, check=check)

def psql(port, sql):
    return run("psql", "-h", "127.0.0.1", "-p", port, "-U", "postgres", "-d", "postgres", "-At", "-c", sql).stdout.strip()

def ctl(data, *args):
    subprocess.run([str(pathlib.Path(BIN) / "pg_ctl"), "-D", str(data), "-w", "-l", str(data) + ".log", *args],
                   stdin=subprocess.DEVNULL, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, check=True)

def conf(data, text):
    with open(data / "postgresql.conf", "a") as f: f.write("\n" + text + "\n")

def copy_cmd(src, dst):                                 # the archive and restore commands, in the form the manual gives for each platform
    return f'copy "{src}" "{dst}"'.replace("/", "\\") if WIN else f"cp {src} {dst}"

try:
    # ---- 1. continuous archiving, a base backup, an accident, and a restore to a chosen time ----
    main = ROOT / "main"
    run("initdb", "-D", main, "-U", "postgres", "-A", "trust", "-E", "UTF8", "--data-checksums")
    arch = str(ARCHIVE)
    archive_command = copy_cmd("%p", arch + os.sep + "%f").replace("\\", "\\\\")
    conf(main, f"port = {PRIMARY}\nlisten_addresses = '127.0.0.1'\narchive_mode = on\narchive_command = '{archive_command}'")
    ctl(main, "start")
    psql(PRIMARY, "CREATE TABLE orders (id int PRIMARY KEY, note text)")
    psql(PRIMARY, "INSERT INTO orders SELECT g, 'order ' || g FROM generate_series(1, 100) g")
    base = ROOT / "base"
    run("pg_basebackup", "-h", "127.0.0.1", "-p", PRIMARY, "-U", "postgres", "-D", base, "-c", "fast", "-X", "stream")
    psql(PRIMARY, "INSERT INTO orders SELECT g, 'order ' || g FROM generate_series(101, 200) g")
    time.sleep(0.5)
    good = psql(PRIMARY, "SELECT clock_timestamp()")             # the last moment the data was right
    time.sleep(0.5)
    psql(PRIMARY, "DELETE FROM orders WHERE id <= 150")          # the accident
    psql(PRIMARY, "INSERT INTO orders SELECT g, 'order ' || g FROM generate_series(201, 250) g")   # honest writes after the accident
    filepath = psql(PRIMARY, "SELECT pg_relation_filepath('orders')")
    psql(PRIMARY, "SELECT pg_switch_wal()")
    time.sleep(2)
    print("live table after the accident:", psql(PRIMARY, "SELECT count(*) FROM orders"), "rows; WAL segments archived:", len(list(ARCHIVE.iterdir())) > 0)
    ctl(main, "stop", "-m", "fast")

    print("pg_verifybackup on the base backup:", "ok" if run("pg_verifybackup", base, check=False).returncode == 0 else "FAILED")
    restore = ROOT / "restore"
    shutil.copytree(base, restore)
    for f in (restore / "pg_wal").iterdir():                       # the manual: remove any files in pg_wal; they came from the backup
        if f.is_file(): f.unlink()
    restore_command = copy_cmd(arch + os.sep + "%f", "%p").replace("\\", "\\\\")
    conf(restore, f"port = {RESTORED}\narchive_mode = off\nrestore_command = '{restore_command}'\n"
                  f"recovery_target_time = '{good}'\nrecovery_target_action = 'promote'")
    (restore / "recovery.signal").touch()
    ctl(restore, "start")
    for _ in range(60):
        if psql(RESTORED, "SELECT pg_is_in_recovery()") == "f": break
        time.sleep(0.5)
    print("restored to the last good moment:", psql(RESTORED, "SELECT count(*), min(id), max(id) FROM orders"), "(rows, lowest id, highest id)")
    print("the restored server runs on timeline", psql(RESTORED, "SELECT timeline_id FROM pg_control_checkpoint()"))
    ctl(restore, "stop", "-m", "fast")

    # ---- 2. integrity checks: the clean cluster passes; one damaged page is found ----
    print("\npg_checksums on the restored cluster:", "no errors" if run("pg_checksums", "--check", "-D", restore, check=False).returncode == 0 else "ERRORS")
    page = restore / filepath
    data = bytearray(page.read_bytes()); data[200:216] = bytes(16); page.write_bytes(data)        # damage 16 bytes of the first page
    r = run("pg_checksums", "--check", "-D", restore, check=False)
    print("pg_checksums after damaging one page:", "ERRORS" if r.returncode != 0 else "no errors", "-", " ".join(l.strip() for l in r.stdout.splitlines() if l.startswith("Bad checksums")))
    ctl(restore, "start")
    q = run("psql", "-h", "127.0.0.1", "-p", RESTORED, "-U", "postgres", "-d", "postgres", "-At", "-c", "SELECT count(*) FROM orders", check=False)
    print("a query on the damaged table:", [l for l in q.stderr.splitlines() if l.strip()][-1][:70] if q.returncode else "answered without an error")
    ctl(restore, "stop", "-m", "fast")
    bad = ROOT / "badbackup"; shutil.copytree(base, bad)
    victim = next(p for p in sorted((bad / "base").rglob("*")) if p.is_file() and p.stat().st_size > 8192)
    victim.write_bytes(bytes(victim.stat().st_size))
    print("pg_verifybackup on a backup with one file zeroed:", "ok" if run("pg_verifybackup", bad, check=False).returncode == 0 else "FAILED, as it should")

    # ---- 3. a failed primary comes back: pg_rewind ----
    old = ROOT / "old"
    run("initdb", "-D", old, "-U", "postgres", "-A", "trust", "-E", "UTF8", "--data-checksums")
    conf(old, f"port = {PRIMARY}\nlisten_addresses = '127.0.0.1'\nwal_keep_size = 64MB")
    ctl(old, "start")
    psql(PRIMARY, "CREATE TABLE t (id int)"); psql(PRIMARY, "INSERT INTO t SELECT generate_series(1, 10)")
    new = ROOT / "new"
    run("pg_basebackup", "-h", "127.0.0.1", "-p", PRIMARY, "-U", "postgres", "-D", new, "-R", "-X", "stream", "-c", "fast")
    conf(new, f"port = {STANDBY}")
    ctl(new, "start")
    time.sleep(1)
    ctl(new, "promote")                                            # failover while the old primary is still running: two primaries
    time.sleep(1)
    psql(PRIMARY, "INSERT INTO t SELECT generate_series(101, 105)")   # acknowledged by the old primary, never copied to the new one
    psql(STANDBY, "INSERT INTO t SELECT generate_series(201, 203)")   # the new history
    print("\nbefore the rewind: old primary has", psql(PRIMARY, "SELECT count(*) FROM t"), "rows, new primary has", psql(STANDBY, "SELECT count(*) FROM t"))
    ctl(old, "stop", "-m", "fast")
    r = run("pg_rewind", "--target-pgdata", old, "--source-server", f"host=127.0.0.1 port={STANDBY} user=postgres dbname=postgres", "--write-recovery-conf")
    conf(old, f"port = {PRIMARY}")                                 # pg_rewind copied the new primary's configuration, port included
    ctl(old, "start")
    for _ in range(60):
        if psql(PRIMARY, "SELECT count(*) FROM t") == psql(STANDBY, "SELECT count(*) FROM t"): break
        time.sleep(0.5)
    print("after the rewind: old primary has", psql(PRIMARY, "SELECT count(*) FROM t"), "rows; the five rows it had acknowledged alone:",
          "gone" if psql(PRIMARY, "SELECT count(*) FROM t WHERE id BETWEEN 101 AND 105") == "0" else "still there")
    print("it is a standby again, following timeline", psql(PRIMARY, "SELECT received_tli FROM pg_stat_wal_receiver"))
finally:
    for d in ("main", "restore", "old", "new"):
        if (ROOT / d / "postmaster.pid").exists():
            subprocess.run([str(pathlib.Path(BIN) / "pg_ctl"), "-D", str(ROOT / d), "-m", "immediate", "stop"], stdin=subprocess.DEVNULL, capture_output=True)
    time.sleep(1)
    shutil.rmtree(ROOT, ignore_errors=True)
```

Output:

```text
live table after the accident: 100 rows; WAL segments archived: True
pg_verifybackup on the base backup: ok
restored to the last good moment: 200|1|200 (rows, lowest id, highest id)
the restored server runs on timeline 2

pg_checksums on the restored cluster: no errors
pg_checksums after damaging one page: ERRORS - Bad checksums:  1
a query on the damaged table: ERROR:  invalid page in block 0 of relation base/5/16384
pg_verifybackup on a backup with one file zeroed: FAILED, as it should

before the rewind: old primary has 15 rows, new primary has 13
after the rewind: old primary has 13 rows; the five rows it had acknowledged alone: gone
it is a standby again, following timeline 2
```

The first part, in the output: after the accident the live table held 100 rows (the 50 undeleted from the original 200 and the 50 honest new rows). The base backup passed `pg_verifybackup`. The restore to the noted time gave 200 rows, ids 1 to 200, and the server runs on timeline 2. The 50 honest rows written after the accident are not in the restored database. That is the price of a point-in-time restore: it returns to a moment, and everything after that moment is lost unless something else holds it. The usual follow-up is to restore to a separate server and copy the missing rows into the live one.

![[diagram: 08-pitr | A base backup, the archived log from then on, a noted last good moment, an accident and honest writes after it. The restore replays to the noted moment: 200 rows, and not the 50 written later. My run on PostgreSQL 16.2.]]

Two limits. The stop point must be after the end of the base backup: you cannot use a base backup to recover to a time when it was in progress [PGArchive]. And the choice of moment needs a clock or a marker you trust: the block asks the server for `clock_timestamp()` when it knows the data is right. The manual also offers `recovery_target_name` (a restore point you created), `recovery_target_xid` and `recovery_target_lsn`; at most one target may be set [PGWalConfig]. I used only the time.

## 8. Rewinding a failed primary

After a failover (lecture 3) the old primary holds writes that the new primary never received, and it cannot simply follow the new one: the two logs have diverged at some point. Lecture 3 called that "two histories". The options are to throw the old machine's data away and take a new base backup, or to **rewind** it to the point where the histories split. `pg_rewind` does the second. It "examines the timeline histories of the source and target clusters to determine the point where they diverged", then copies from the source only the blocks that changed on the target since the divergence, plus the files that must match. The result is "analogous to a base backup" of the source [PGRewind].

The requirements matter more than the command [PGRewind]:

- The target needs `wal_log_hints` on, or data checksums enabled when the cluster was created. Neither is the default. `full_page_writes` must also be on, which is the default.
- The target must be shut down cleanly before the rewind.
- The target's `pg_wal` must contain WAL reaching back to the point of divergence. If it ran for a long time after, the old files may be gone; copy them from the archive or use `--restore-target-wal`.
- Afterwards it must be configured as a standby of the source. If it is restarted without that, it may diverge again.

The third requirement failed in my run. My first attempt ended with `could not open file ".../pg_wal/000000010000000000000002"` and `could not find previous WAL record`: the old primary had already recycled the segment it needed. The program sets `wal_keep_size = 64MB` on the old primary, which the manual describes as the minimum amount of past WAL kept in `pg_wal` for standbys [PGRepl]; with it, the rewind succeeded. I did not test whether a smaller value would be enough, and in production the archive and `--restore-target-wal` are the more usual answer.

In the output: before the rewind, the old primary had 15 rows (the 10 shared ones and 5 it had acknowledged alone) and the new primary 13 (the shared 10 and 3 of its own). After the rewind and a restart as a standby, the old primary had 13 rows, the five rows were gone, and it was following timeline 2. `pg_rewind` copied the new primary's configuration file along with the data, and with it the port, so the block sets the port again before starting. Raft has the same event in a safer form (lecture 4): a deposed leader's uncommitted entries are overwritten by the new leader, and they were never acknowledged to clients. In PostgreSQL's asynchronous replication the old primary's five rows *were* acknowledged, which is why they are a loss that someone must be told about, not a clean-up.

![[diagram: 03-two-histories | After a failover the old primary and the new primary each hold writes the other lacks. Reused from lecture 3. In the block above, the old primary had five rows the new one lacked; the rewind removed them.]]

## 9. Integrity: finding damage before you need the backup

Replication and restores both assume the bytes are right. Storage can flip bits, and software can write the wrong ones. Four layers each catch something different, and the checks run in the block above and in the etcd run show what.

**Per-page checksums.** A cluster created with `initdb --data-checksums` stores a checksum in each page. `pg_checksums --check` scans every file with the server shut down cleanly and exits non-zero if any page fails [PGChecksums]. In the run, the clean restored cluster passed. After 16 bytes of one page were overwritten, the check reported one bad checksum, and a query on the table failed with `invalid page in block 0 of relation`. The manual says the checksum is "verified each time the page is read" [PGChecksumsChap], which is what the run showed, so a page nobody reads stays unchecked until a scan such as `pg_checksums` visits it. The manual notes that data pages are not checksummed by default, and not every internal file is covered [PGWalRel].

**Backup manifests.** `pg_basebackup` writes a manifest listing every file with its size and checksum. `pg_verifybackup` checks the files against it [PGVerify]. In the run, it passed the real base backup and failed the copy with one file zeroed. The manual states the limit: its validation "does not and cannot include every check which will be performed by a running server when attempting to make use of the backup", so do test restores too [PGVerify].

**etcd's hashes.** A member's `endpoint hashkv` is a hash of its key-value store at a revision; in the disaster run the three members' hashes agreed before the disaster. A snapshot file carries its own integrity hash; `etcdutl snapshot status` prints the hash, revision, key count and size, and the restore checks the hash, which is why the damaged copy of the snapshot was refused [EtcdRecovery]. A running etcd cluster can check itself in three ways. The v3.7 page names them with `--experimental-` flags, but the v3.7.4 binary rejects those ("flag provided but not defined"); its `--help` has these instead. `--feature-gates=InitialCorruptCheck=true` makes a member compare its state with the others at start and exit on a mismatch. `--feature-gates=CompactHashCheck=true` (with `--compact-hash-check-time`) makes the leader compare a hash computed during compaction, cheaply, which needs regular compaction. `--corrupt-check-time` makes the leader scan the whole content at the latest revision, at high cost, every few hours. A mismatch the leader finds raises a corrupt alarm. The documentation's ways to restore a corrupted member are to purge its persistent state, to replace the member, or to restore the whole cluster [EtcdCorrupt]. I did not run these flags.

**Checks of the data's meaning.** None of the above notices a bug that writes valid-looking wrong data, or a delete nobody noticed. The SRE book calls the third layer of defense early detection through "out-of-band" validation: separate jobs that check invariants across and within datastores. It says to validate only invariants whose violation devastates users, since too strict a validator is abandoned and too loose a one misses damage [SRE26]. For a small service the equivalent is a nightly query that counts orphan rows, checks totals against another source, or compares replica hashes at a recorded position.

Each layer answers one question: is this page the one that was written (checksum), is this backup what was taken (manifest), do the replicas agree (hash), is the data right (validation).

## 10. Backups are tested by restoring: the checklist

The SRE book opens its recovery argument with the line "No one really wants to make backups; what people really want are restores" and gives its test: "backups don't matter; what matters is recovery" [SRE26]. It also states why the point is about dependencies as much as files: recovery dependencies "may be in a latent broken state, which you aren't aware of until you attempt to recover data", so "you only know that you can recover your recent state if you actually do so" [SRE26]. Its defenses are layered: soft deletion first, backups and recovery second, validation third [SRE26]. Replication is not one of the layers.

A recovery checklist, built from this lecture's runs and sources. The order is the order you would act in.

1. **Declare an incident and name one owner.** One person decides; everyone else reports to them.
2. **Stop the damage.** A restore under a still-running bug repeats the loss. Pause automation that could act on the damaged data: failover managers, cron jobs, consumers that copy it onward.
3. **Name the failure.** Machine loss, quorum loss, logical damage, corruption, or a stale primary (section 1's table). Each has a different tool, and a wrong one loses more.
4. **Choose the recovery point on purpose.** A moment, a snapshot or a surviving member: compare what the survivors have applied, or write down the target time and why it is right. Know what lies after it, and who must be told. Check that the archive has no gaps between the backup and the target; a missing WAL segment stops replay there.
5. **Preserve what you have.** Copy the surviving data directories before any destructive step. `--force-new-cluster`, `snapshot restore` into the old directory and a rewind all overwrite things.
6. **Restore into a new place,** and check it before it takes traffic: counts, the integrity checks of section 9, one application query. Make sure the credentials, binaries and runbooks for the restore are reachable without the system you are restoring.
7. **Change the members carefully.** Add replacement members as learners; promote after they catch up; one change at a time.
8. **Tell the clients.** Their revisions or positions may be ahead of the cluster's, and anything downstream that kept a copy needs reconciling.
9. **Write down what you learned**, and fix the cause.

And a drill schedule, which is the point of the lecture: restore the latest backup into a scratch environment on a schedule; measure how long it took (that is your recovery time) and how old the data was (that is your recovery point); run `pg_verifybackup`, `pg_checksums` or `etcdutl snapshot status` on every backup as it is made; keep the drill's numbers next to the objective you promised. A backup nobody has restored is an unchecked claim.

## Worked example

Every number comes from the blocks above; the checker is lecture 5's search. The etcd and PostgreSQL lines are my runs on one Windows machine and say only what happened there.

1. **Compaction (etcd, snapshot every 20 entries).** Two members held 5 snapshot files each after 110 writes. The restarted follower was sent a database snapshot and could not apply it on Windows (rename denied).
2. **Majorities.** One-server changes of 3, 4 and 5: never disjoint. 3 to 5 at once, and replacing one of 3 at once: disjoint majorities exist. Rival one-server changes: 15 of 15 pairs for 4 servers and 28 of 28 for 6, but 0 of 10 for 3 and 0 of 21 for 5, hence the rule to commit an entry of the leader's own term first.
3. **Learner or voter.** A voter that never started: writes worked with three old members up and failed with one down. A learner that never started: writes worked with one old member down; it refused client writes, was promoted after catching up, and the dead member was removed.
4. **Lose two of three.** Ten acknowledged writes, a snapshot after the fifth, a survivor with the first seven. Forcing the survivor kept 7 and lost `k08` to `k10`; restoring the snapshot kept 5 and lost `k06` to `k10`. Both histories not linearizable, the control linearizable, the revision backwards in both, a damaged snapshot refused.
5. **Point in time (PostgreSQL 16.2).** 100 rows live after the accident; 200 restored (ids 1 to 200, timeline 2); the 50 later rows not recovered.
6. **Integrity.** `pg_checksums`: clean, then 1 bad checksum after 16 bytes were overwritten, and the query failed. `pg_verifybackup`: passed the backup, failed one with a file zeroed.
7. **Rewind.** 15 and 13 rows before; 13 and 13 after, on timeline 2. The first attempt failed for lack of WAL until the old primary kept more.

## Limits and open questions

**Established by the sources:** the Raft snapshot structure and InstallSnapshot, the joint-consensus rules and the three issues, the single-server rule and its 2015 bug and fix, the etcd documentation of learners, reconfiguration, snapshots, recovery and corruption checks, PostgreSQL's continuous archiving, `pg_rewind`, checksums and manifest verification as documented in version 16, and the SRE book's account of layers of defense and tested recovery.

**Mine:** every program and every number above; the overlap check; the staging of the disaster and its choice of a stale survivor; the use of lecture 5's checker on recovered histories; the definitions of recovery point and recovery time in section 1; the checklist in section 10. They show what recovery costs in one version on one machine, not how often it happens or how long real restores take.

**What I did not run.** The Linux forms of the archive and restore commands. The follower's snapshot apply in etcd, which failed on this Windows build. `--bump-revision` and `--mark-compacted`, etcd's corruption-check flags and the `CORRUPT` alarm, joint consensus itself (etcd's member commands change one member at a time, although its Raft library implements joint consensus; I report what the paper says), and PostgreSQL `pg_amcheck`, which I did not open. I did not run PostgreSQL's archive on a second machine, nor with many gigabytes.

**Contested or open.** Whether etcd's Tier 3 Windows failure is a bug, a file-locking interaction with the test setup, or expected: I did not investigate. The bug mail's own caution is that membership changes had no formal safety proof when the bug was reported [Bug2015]. I have not read later proofs of them. Testing consensus code with model checking (TLA+), deterministic simulation and fault-injecting history checkers is established practice that Lecture 9 covers.

## In practice

**Decisions this informs.**

- *State your recovery point and recovery time per system*, then check them by restoring. A replicated cluster, a backup and an archive each give a different recovery point.
- *Membership:* add as a learner; promote when caught up; one change at a time; never remove a member from a two-member cluster; before every change count how many members would then have to be up.
- *After quorum loss:* decide first which copy you start from and what you will lose. Do not start with the flag.
- *Backups:* a base backup plus archived log gives a recovery to a moment; a snapshot gives a recovery to when it was taken. Say which one your service has.
- *Integrity:* turn on data checksums when you create a PostgreSQL cluster; store a hash with each backup; add one validation of a business invariant.

**In a code review, look for:** a membership change that adds a voter in one step; a script that removes a member without counting the remaining quorum; a `--force-new-cluster` or `--skip-hash-check` in a runbook with no note on what it discards; a backup job whose success is "the file exists"; an archive command that returns success when the copy failed; a recovery procedure that has never been run; `pg_rewind` with no plan for the WAL it needs; a restore that goes into the live directory.

**Metrics:** the age of the newest backup that has been restored and verified, not only taken; restore duration against the recovery time you promised; the archive's lag; checksum failures; the time since the last drill; members and learners against the intended count; each member's Raft index.

**A test worth writing:** a scheduled job that restores the latest backup into a scratch environment, runs the integrity checks and one business query, and fails loudly if any step does. Keep the output of the drill with the date.

**Common mistakes.** Counting replication as a backup. Adding a voting member that is not ready. Taking a snapshot and never restoring it. Choosing a surviving copy without comparing. Forgetting that clients' revisions can run ahead of the recovered state. Treating a manifest check as a tested restore.

## Explain it back

<details><summary>Prompt: Explain how Raft keeps its log finite, and what happens to a follower that is far behind.</summary>

A good explanation covers:
- Each server snapshots its own state independently, for committed entries only; the snapshot records the last included index and term and the latest configuration, and the log before it is discarded.
- InstallSnapshot: the leader sends one to a follower whose needed entries are gone, or to a new server; the follower keeps the entries after the snapshot if its log matches, otherwise it discards its log.
- The three meanings of "snapshot" in etcd (Raft, backup, history compaction) and its two knobs.
- The run: the follower was sent a snapshot; on Windows it could not apply it.
</details>

<details><summary>Prompt: Why can a cluster not switch from three servers to five in one step, and what do joint consensus and one-server changes do about it?</summary>

A good explanation covers:
- The servers switch at different times; a majority of the old list and a majority of the new can be disjoint (old 1 and 2, new 3, 4 and 5), so two leaders can be elected.
- Joint consensus: a transition configuration that needs separate majorities of both; then the new one.
- One server at a time: any majority of the old overlaps any majority of the new (the check); the change takes effect when appended; no next change before commit.
- The 2015 bug: rival one-server changes from different terms, which matters from an even-sized cluster; the fix is to commit an entry of the leader's own term first.
</details>

<details><summary>Prompt: A three-member etcd cluster loses two members for good. Walk through the recovery and say what is lost.</summary>

A good explanation covers:
- No majority, so nothing can be committed; the protocol cannot help, and the choice is about what to give up.
- Option A: force a survivor into a one-member cluster; it keeps what it had applied, and loses what only the dead members had (`k08` to `k10` in the run).
- Option B: restore a snapshot into fresh members as a new cluster; it loses everything after the snapshot (`k06` to `k10`).
- Choose by comparing; preserve the data first; add the others as learners; revisions go backwards; the checker shows the lost acknowledged writes.
</details>

<details><summary>Prompt: Why is a replica not a backup, and what do you do when someone deletes the wrong rows?</summary>

A good explanation covers:
- A replica applies a delete as it applies anything; "replication and redundancy are not recoverability".
- Base backup plus archived WAL, restore, `recovery_target_time`, a new timeline; the run: 200 rows back, 50 later rows lost.
- Do it on a separate server first and copy the lost rows back.
- Why only a restore proves a backup.
</details>

## Interview questions

<details><summary>Question: A follower has been down for a day and the leader has compacted its log. What happens when it comes back?</summary>

Model answer. The leader has already discarded the next entry it must send this follower, so it cannot use AppendEntries. The leader sends an InstallSnapshot in chunks. The follower saves it; if one of its entries has the snapshot's last included index and term it keeps the entries after it, otherwise it discards its whole log. It resets its state machine and configuration from the snapshot and continues with normal replication after the last included index. In etcd, `--snapshot-count` sets how many applied entries pass between snapshots, and `--snapshot-catchup-entries` keeps a window of older entries so a briefly slow follower does not need one. In my etcd 3.7.4 run the leader sent the snapshot, and on Windows the follower failed to apply it: a platform result, not a statement about the protocol.

Weak answer: "It replays the whole log from the start." The start of the log is gone; that is what compaction means.

Follow-up: What does a higher snapshot count cost? More entries held in memory, in exchange for a longer window in which a slow follower can catch up without a full snapshot [EtcdMaint].
</details>

<details><summary>Question: Why can't you change a cluster from three servers to five by giving every server the new list? How is it done safely?</summary>

Model answer. Servers receive the list at different times, so some use the old and some the new. A majority of the old three (servers 1 and 2) and a majority of the new five (3, 4 and 5) can share no server, and each can elect a leader in the same term. My exhaustive check found that for 3 to 5 and for replacing one of three, and found none for one-server changes. Two safe ways: joint consensus, where a transition configuration needs separate majorities of old and new before the new one is adopted; and one server at a time, where any majority of the old overlaps any majority of the new, so 3 to 5 is two steps. Either way a server uses the latest configuration in its log, committed or not, and new servers join as non-voting first.

Weak answer: "Update the config on all of them and restart." Servers briefly disagree on what a majority is.

Follow-up: What was the 2015 bug? Starting from an even-sized cluster, two leaders in different terms each start a one-server change from the same configuration; the two new configurations differ by two servers and can have disjoint majorities, so a committed configuration can be overwritten. The fix: no new configuration until the leader has committed an entry from its own term [Bug2015].
</details>

<details><summary>Question: You add a fourth member to a healthy three-member etcd cluster and mistype its address. What happens?</summary>

Model answer. As a voter, it raises the quorum to 3 of 4 at once. It never starts, but the three old members still make 3 of 4, so nothing warns you. When one old member fails, 2 of 4 are up and writes stop; a configuration change needs a quorum too, so you cannot remove the bad member from inside. In my run, writes worked with three old members up and failed with one down. Add as a learner (`member add --learner`) instead: it receives the log, does not vote, rejects client requests and leaves the quorum alone, and you promote it once it has caught up. In my run, with a learner that never started and one old member down, writes still worked. Add one member at a time and count the quorum before each change.

Weak answer: "Add it and check the logs." The cluster looks healthy until the next failure, and then it cannot be repaired from within.

Follow-up: How many learners can a cluster have? One by default: the documentation describes the limit of one from v3.4 [EtcdReconf], and the v3.7.4 binary makes it a setting, `--max-learners`, default 1.
</details>

<details><summary>Question: Two of three etcd members are lost permanently. What do you do, and what do you lose?</summary>

Model answer. Preserve the surviving data directory first. There are two sources for a restart: the survivor's own data with `--force-new-cluster`, or an earlier snapshot restored with `etcdutl snapshot restore` into fresh members as a new cluster. Compare them: the survivor has what it had applied, the snapshot what existed when it was taken. In my run the survivor had seven of ten writes and the snapshot five, so forcing lost `k08` to `k10` and restoring lost `k06` to `k10`. The checker called both histories not linearizable: a client told its write succeeded would not find it. Revisions go backwards for clients. Then add the other members as learners, one at a time, and reconcile anything downstream.

Weak answer: "Restart the cluster." Without a majority it serves nothing; the lone member refused a write.

Follow-up: Which is better, forcing a survivor or restoring a snapshot? Whichever holds more acknowledged writes, which you learn by comparing their positions. In my run the survivor was newer.
</details>

<details><summary>Question: Someone ran a DELETE without a WHERE at 14:02 on a PostgreSQL primary with two replicas. What do you do?</summary>

Model answer. The replicas copied the delete, so they cannot undo it. Stop what makes it worse, then use continuous archiving: restore the last base backup before 14:02 on a separate server, empty its `pg_wal`, set `restore_command` and `recovery_target_time` just before 14:02, create `recovery.signal` and start it. It replays the archive to the target and promotes on a new timeline. In my run this gave back all 200 rows, and lost the 50 honest rows written after the accident, so decide whether to copy the missing rows into the live database or accept their loss. Without archived WAL you can only return to the base backup's own time.

Weak answer: "Fail over to a replica." The replica applied the delete a moment after the primary.

Follow-up: What must exist before the accident? `archive_mode` and a working `archive_command`, a base backup, and a tested restore [PGArchive].
</details>

<details><summary>Question: A primary failed and a standby was promoted. The old primary comes back. What are the options?</summary>

Model answer. It holds writes the new primary never received, so it cannot follow it. Either delete its data and take a new base backup, or run `pg_rewind`, which finds where the timelines diverged and copies only the blocks changed since, plus the files that must match. It needs `wal_log_hints` or data checksums, `full_page_writes`, a clean shutdown of the old primary, and WAL back to the divergence in its `pg_wal` or an archive (`--restore-target-wal`). Afterwards configure it as a standby of the new primary. In my run it went from 15 rows to 13 on timeline 2, and my first attempt failed because it had recycled its WAL. Those extra rows were acknowledged to clients, so someone must decide whether to reconcile them.

Weak answer: "Just start it as a standby." Its history has diverged; it may refuse, or diverge again.

Follow-up: Why is rewind faster than a base backup? It copies only blocks changed since the divergence [PGRewind].
</details>

<details><summary>Question: How do you know a backup works?</summary>

Model answer. Only by restoring it. The checks catch different damage: per-page checksums find damaged pages (`pg_checksums` found one and a query failed on it); a manifest check finds a file that is not the one taken (`pg_verifybackup` failed on a zeroed file); a snapshot's hash made etcd refuse a damaged file. None proves the files were a database the server can use; the manual says to do test restores too. The SRE book's rule is that "you only know that you can recover your recent state if you actually do so". So restore on a schedule into a scratch environment, run the integrity checks and one business query, record the duration and the age of the data, and alert on failure.

Weak answer: "The backup job exits with success." That says the job ran; it can succeed on an empty file or write to a place that is gone.

Follow-up: What else silently invalidates old backups? Changes of code and schema: a backup that restores may not match what today's software expects [SRE26].
</details>

## Check yourself

<details><summary>What does a follower receive when the entries it needs have been compacted, and what does it do with its own log?</summary>The leader sends an InstallSnapshot. If the follower has an entry with the snapshot's last included index and term, it keeps the entries after that point. Otherwise it discards its whole log. It then resets its state machine and configuration from the snapshot.</details>

<details><summary>Why is adding a voting member to a three-member cluster dangerous if the new machine is not up, and what does a learner change?</summary>The quorum rises from 2 of 3 to 3 of 4 at once, so the cluster is one failure from losing writes, and it cannot be repaired from inside. A learner does not vote or count for the quorum, so the quorum stays 2 of 3 until it has caught up and been promoted.</details>

<details><summary>Two rival one-server changes of a 4-server (even-sized) cluster started by leaders in different terms can have disjoint majorities. What rule fixes that?</summary>A leader may not append a new configuration entry until it has committed an entry from its own term. The leader's no-op does this when it commits, so membership requests wait for it.</details>

<details><summary>After two of three etcd members are lost, why is neither recovery lossless, and how do you choose?</summary>No majority holds all committed writes any more. Forcing a survivor keeps only what that member had applied; restoring a snapshot keeps only what existed when it was taken. Compare the survivors' positions and the snapshot's revision, and start from the one that holds more; accept the rest as lost and tell the clients.</details>

<details><summary>What does `pg_verifybackup` prove, and what does it not?</summary>It proves that the files in the backup match the manifest's names, sizes and checksums, and, where possible, that the needed WAL parses. It does not prove the backup is a database the server can start and use; only a test restore does.</details>

## References
