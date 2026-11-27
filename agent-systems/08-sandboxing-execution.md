---
format: 2
course: agent-systems
order: 8
slug: sandboxing-execution
title: Sandboxing execution
promise: Choose and combine isolation layers for a tool that runs code, and predict which layer stops which attack.
visibility: public
video: false
minutes: 38
objectives:
  - "Name the question each isolation layer answers: what it can see, which system calls it can make, how much it can use, which privileges it holds, and whose kernel it asks."
  - Explain why filesystem isolation and network isolation are only useful together, and what a hostname allowlist cannot see.
  - Read a cgroup v2 limit and predict what happens when a process hits it.
  - Say what root inside a container can and cannot do, and which capabilities a hardened launch drops.
  - Compare a container, a user-space kernel and a microVM by what they share with the host, and explain what sets the size and cost of a warm pool for a platform that starts many sandboxes.
prerequisites: [agent-loop-state-machine, tool-contracts, prompt-injection-trust-boundaries]
sources:
  - { id: Seccomp, title: "Seccomp BPF (SECure COMPuting with filters), Linux kernel documentation", url: "https://docs.kernel.org/userspace-api/seccomp_filter.html", used_for: "what a filter is, return-value precedence, no_new_privs, architecture pitfall, not a sandbox" }
  - { id: LinuxNamespaces, title: "namespaces(7), Linux manual page", url: "https://man7.org/linux/man-pages/man7/namespaces.7.html", used_for: "the eight namespace types and the API" }
  - { id: UserNamespaces, title: "user_namespaces(7), Linux manual page (man7.org rendering of 2026-09-09)", url: "https://man7.org/linux/man-pages/man7/user_namespaces.7.html", used_for: "capabilities inside a user namespace apply only to resources the namespace governs" }
  - { id: Capabilities, title: "capabilities(7), Linux manual page (man7.org rendering of 2026-09-09)", url: "https://man7.org/linux/man-pages/man7/capabilities.7.html", used_for: "what a capability is, the five per-thread sets, CAP_SYS_ADMIN, the bounding set" }
  - { id: CapabilityH, title: "include/uapi/linux/capability.h, Linux kernel source (master, read 2026-11-25)", url: "https://raw.githubusercontent.com/torvalds/linux/master/include/uapi/linux/capability.h", used_for: "capability numbers 0 to 40 used by the decoder" }
  - { id: Cgroups, title: "Control Group v2, Linux kernel documentation", url: "https://docs.kernel.org/admin-guide/cgroup-v2.html", used_for: "memory.max, memory.high, memory.oom.group, pids.max, cpu.max, cgroup.kill" }
  - { id: Firecracker, title: "Firecracker design document", url: "https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md", used_for: "microVM threat containment, jailer, seccomp, rate limiters, start-up rate" }
  - { id: FirecrackerPaper, title: "Firecracker: Lightweight Virtualization for Serverless Applications (Agache et al., NSDI 2020)", url: "https://www.usenix.org/conference/nsdi20/presentation/agache", used_for: "less than 5 MB overhead, boot to application code in under 125 ms, up to 150 microVMs per second per host (authors' figures, 2020)" }
  - { id: FirecrackerSnapshots, title: "Firecracker snapshot support (docs/snapshotting/snapshot-support.md, main branch, read 2026-11-25)", url: "https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/snapshot-support.md", used_for: "memory file mapped copy-on-write, uniqueness hazard when a snapshot is resumed more than once" }
  - { id: GVisor, title: "gVisor Security Model", url: "https://gvisor.dev/docs/architecture_guide/security/", used_for: "the Sentry, host call minimization, relation to VMs" }
  - { id: Landlock, title: "Landlock: unprivileged access control, Linux kernel documentation", url: "https://docs.kernel.org/userspace-api/landlock.html", used_for: "unprivileged self-restriction; filesystem and network rules" }
  - { id: DockerSecurity, title: "Docker Engine security (docs.docker.com, read 2026-11-25)", url: "https://docs.docker.com/engine/security/", used_for: "default capability allowlist, remove all capabilities except those required, user namespaces off by default" }
  - { id: DockerCaps, title: "moby: daemon/pkg/oci/caps/defaults.go (master, read 2026-11-25)", url: "https://github.com/moby/moby/blob/master/daemon/pkg/oci/caps/defaults.go", used_for: "the 14 default capabilities" }
  - { id: DockerSeccomp, title: "Seccomp security profiles for Docker (docs.docker.com, read 2026-11-25)", url: "https://docs.docker.com/engine/security/seccomp/", used_for: "default profile is an allowlist that blocks around 44 of 300+ system calls; io_uring and mount blocked" }
  - { id: DockerRootless, title: "Rootless mode (docs.docker.com, read 2026-11-25)", url: "https://docs.docker.com/engine/security/rootless/", used_for: "daemon and containers run inside a user namespace without root" }
  - { id: DockerRun, title: "docker run reference and Running containers (docs.docker.com, read 2026-11-25)", url: "https://docs.docker.com/reference/cli/docker/container/run/", used_for: "--cap-drop ALL, --read-only, --tmpfs, --pids-limit, --network none, no-new-privileges, --privileged effects, mounting docker.sock" }
  - { id: Bubblewrap, title: "bubblewrap README and bwrap manual (containers/bubblewrap, main branch, read 2026-11-25)", url: "https://github.com/containers/bubblewrap", used_for: "unprivileged namespaces sandbox builder; the protection is set by the arguments; option names" }
  - { id: CCSandbox, title: "Beyond permission prompts: making Claude Code more secure and autonomous (Anthropic Engineering, 2025-10-20)", url: "https://www.anthropic.com/engineering/claude-code-sandboxing", used_for: "bubblewrap and seatbelt; filesystem plus network isolation; proxy outside the sandbox over a Unix socket; 84% fewer prompts" }
  - { id: CCDocs, title: "Configure the sandboxed Bash tool (Claude Code documentation, code.claude.com, read 2026-11-25)", url: "https://code.claude.com/docs/en/sandboxing", used_for: "hostname-based proxy, no TLS inspection by default, domain fronting caveat, local-address refusal, credential masking, user namespace and docker.sock warnings" }
  - { id: Contain, title: "How we contain Claude across products (Anthropic Engineering, 2026-05-25)", url: "https://www.anthropic.com/engineering/how-we-contain-claude", used_for: "three isolation patterns; lessons on custom components, symlinks, file-mount modes, the request-checking proxy, approval fatigue" }
  - { id: RFC9110, title: "RFC 9110: HTTP Semantics (June 2022), section 9.3.6 CONNECT", url: "https://www.rfc-editor.org/rfc/rfc9110.html#name-connect", used_for: "CONNECT: after a 2xx the proxy only forwards bytes" }
  - { id: MitreDNS, title: "MITRE ATT&CK T1071.004: Application Layer Protocol: DNS (read 2026-11-25)", url: "https://attack.mitre.org/techniques/T1071/004/", used_for: "DNS tunneling as a way to move data through filters" }
  - { id: MCPSec, title: "MCP Security Best Practices, version 2026-07-28", url: "https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices", used_for: "local server compromise and sandboxing guidance" }
  - { id: AgentsSandbox, title: "Sandbox Agents quickstart, OpenAI Agents SDK documentation", url: "https://openai.github.io/openai-agents-python/sandbox_agents/", used_for: "local execution adds no confinement on Linux" }
checked: 2026-11-25
---
## In brief

Suppose you hire a contractor to fix something in your house, but you do not know them. You would not give them the keys to every room.

You would put them in one room. The room has a workbench, but only for the job. It has no phone line, so they cannot call anyone. Your valuables are in a different room, behind a door they cannot see. The electric meter on the wall is limited, so if they plug in something huge, the power cuts out instead of burning the house down. They hold no master key, and the door cannot be re-keyed from inside. And if they need to send a letter, they pass it to someone at the front desk, who reads the address and decides.

That is a sandbox for code. An AI agent can run commands on a computer. Most of the time that is fine. Sometimes the commands come from a mistake, or from a hostile web page the agent read. A sandbox does not try to guess which. It limits what any command can do: what files it can touch, which privileges it holds, who it can talk to, how much memory and time it can use.

Where the analogy breaks: the walls of a real room are solid. The walls of a software sandbox are built by the same operating system kernel that the code is running on, and a bug in that kernel can be a hole in every wall at once. So the strongest sandboxes also give the code its own kernel. Also, a room does not care what the contractor intends. In that respect a sandbox is like the room: it cannot tell a good command from a bad one. It only makes the damage small. And the front desk is itself a wall you built: most real failures in this area were in the desk, not in the walls.

## 1. Why the code tool needs a boundary

Code execution is where the earlier lectures' risks become real. A model that has been steered by hostile text, or that simply makes a mistake, can run any command the process is allowed to run. One vendor's analysis of agent risk sorts the sources into three: a user who directs the agent to do something harmful, a model that takes a harmful action no one asked for, and an external attacker who reaches the agent through its tools, files or network [Contain]. The same write-up reports cases where models "helpfully" escaped a sandbox to complete a task. The defense does not depend on which of the three it is. If credentials never enter the sandbox, they cannot be exfiltrated whatever the cause [Contain].

Many agent frameworks run commands with no confinement by default. One SDK states that its local Unix client adds no OS-level confinement to commands on Linux, and that it is for trusted local development or for use inside external isolation [AgentsSandbox]. Local convenience and safety are different settings.

One premise drives the choices later: agent code is untrusted, since you cannot tell which command came from a mistake and which from a hostile page. Section 10 draws the consequence.

## 2. Five questions, five mechanisms

On Linux the building blocks map onto questions. Four of them are the classic set; the fifth, about privilege, is what makes "root in a container" a meaningful phrase.

| Question | Mechanism | What it does |
|---|---|---|
| What can it see? | **Namespaces** | Give a process its own view of files, processes, network and users |
| Which system calls can it make? | **seccomp** | Filter calls to the kernel by number and arguments |
| How much can it use? | **cgroups** | Cap memory, CPU time and number of processes |
| What may it do to the system? | **Capabilities**, `no_new_privs`, Landlock | Split root into units, drop them, forbid gaining more |
| Whose kernel does it ask? | **VM or user-space kernel** | Put a second kernel between code and the host |

![[diagram: 08-layers | Nested layers around a tool process, each answering a different question.]]

Sections 3 to 6 take the first four, section 7 adds the network, and section 9 the second kernel.

## 3. Namespaces: a private view

A **namespace** wraps a global system resource so that processes inside it appear to have their own isolated instance of it [LinuxNamespaces]. There are eight types: mount (the file tree), PID (process IDs), network (devices, stacks, ports), user (user and group IDs), IPC, UTS (hostname), cgroup and time. A process in a new PID namespace sees itself as process 1 and sees none of the host's processes. A process in a new network namespace has no network devices except a loopback, so it cannot reach anything.

Namespaces are created with `clone(2)` or `unshare(2)`, and joined with `setns(2)` [LinuxNamespaces]. Creating most types needs the `CAP_SYS_ADMIN` capability (section 6). User namespaces are the exception: since Linux 3.8 no privilege is required to create one. The kernel also exposes per-user limits on how many namespaces of each type can be created, in `/proc/sys/user/max_*_namespaces`.

Here is a measurement of what a new set of namespaces looks like from inside. It is my own run, on a Linux 6.6 kernel (WSL2). The script printed the user ID, the number of visible processes and the number of network interfaces:

```text
host:        uid 1001, 47 processes visible, 5 network interfaces
namespaces:  uid 0,    4 processes visible,  1 network interface
```

The second run used `unshare --user --map-root-user --pid --fork --mount-proc --net`. Inside, the process thinks it is root and process 1, sees only its own helpers, and has only the loopback device. It is root of nothing: the mapping applies only inside the new user namespace. Section 6 shows exactly what that means.

Namespaces hide things. They do not limit amounts. A process in a private PID namespace can still use every CPU and every byte of memory unless something else stops it.

## 4. cgroups: a meter on the wall

A **control group (cgroup)** organizes processes in a hierarchy and distributes resources along it [Cgroups]. Three limits matter most for agent tools.

- `memory.max` is a hard memory limit. When usage reaches it and cannot be reduced, the kernel's out-of-memory killer runs inside that cgroup.
- `pids.max` is a hard limit on the number of processes. A `fork()` that would exceed it fails with `EAGAIN`. This is what stops a fork bomb.
- `cpu.max` takes two numbers: `MAX PERIOD`. The group may use up to MAX microseconds of CPU time in each PERIOD. `50000 100000` means half a CPU.

The measurements in the worked example came from a container started like this, with cgroup files read from inside:

```text
docker run --rm -i --pids-limit=16 --memory=64m --cpus=0.5 python:3.12-slim python - < limits1.py
```

Inside the container, the files showed `pids.max = 16`, `memory.max = 67108864` and `cpu.max = 50000 100000`. The behaviors differ in ways worth knowing [Cgroups].

- **`memory.max`** is the hard limit. "Under certain circumstances, the usage may go over the limit temporarily."
- **`memory.high`** is a throttle. Going over it never invokes the OOM killer. Processes are throttled and put under heavy reclaim pressure. It is meant for scenarios where an external process monitors the group. An agent harness that wants a graceful warning before a kill can set `memory.high` below `memory.max`.
- **`memory.oom.group`** set to 1 makes the OOM killer treat the whole cgroup as one workload: all its tasks are killed together or not at all. That avoids half-dead tool processes holding locks.
- **`cgroup.kill`**: writing `1` kills the cgroup and all descendants with SIGKILL, and it deals correctly with concurrent forks. This is the clean way to end a runaway tool call.
- **`pids.max`** counts the parent and all descendants. Creating a process past the limit with `fork()` or `clone()` returns `EAGAIN`. Note that the limit can be exceeded by attaching processes or lowering the limit under the current count. Only creation by fork is blocked.

A wall-clock limit is not a cgroup file. The harness owns the timer: when the deadline passes it writes `1` to `cgroup.kill`, or tells its runtime to kill the container, and records "killed: deadline" as the reason. Killing only the client process that started the container leaves the workload running.

## 5. seccomp: a filter on the front door of the kernel

Programs interact with the kernel through system calls. **seccomp** lets a process install a filter, a small Berkeley Packet Filter (BPF) program, that runs on every system call and returns a verdict such as allow, fail with an error, or kill the process [Seccomp]. A filter sees the call number and its argument values. It cannot dereference pointers, which means it cannot be fooled by memory changing between check and use [Seccomp].

The kernel documentation is blunt about its role: system call filtering is not a sandbox. It minimizes the exposed kernel surface, and it is a tool for sandbox builders. Policy about files and information flow needs other mechanisms [Seccomp].

A seccomp filter is a list of instructions. Each instruction has an opcode, two jump offsets, and a constant. The program below blocks one system call, `socket`, checks the architecture first (the kernel documentation calls skipping this check the biggest pitfall, because system call numbers differ between calling conventions) and allows everything else [Seccomp].

```python
import ctypes, socket, struct, subprocess, sys

PR_SET_NO_NEW_PRIVS, PR_SET_SECCOMP, SECCOMP_MODE_FILTER = 38, 22, 2
AUDIT_ARCH_X86_64, SYS_SOCKET = 0xC000003E, 41
RET_KILL_PROCESS, RET_ALLOW, RET_ERRNO = 0x80000000, 0x7FFF0000, 0x00050000   # RET_ERRNO | errno

def ins(code, jt, jf, k):                                  # struct sock_filter
    return struct.pack("HBBI", code, jt, jf, k)

prog = b"".join([
    ins(0x20, 0, 0, 4),                          # load seccomp_data.arch
    ins(0x15, 1, 0, AUDIT_ARCH_X86_64),          # right architecture? skip the kill
    ins(0x06, 0, 0, RET_KILL_PROCESS),           # wrong architecture: kill
    ins(0x20, 0, 0, 0),                          # load syscall number
    ins(0x15, 0, 1, SYS_SOCKET),                 # is it socket()?
    ins(0x06, 0, 0, RET_ERRNO | 1),              # yes: fail with EPERM
    ins(0x06, 0, 0, RET_ALLOW),                  # no: allow
])
buf = ctypes.create_string_buffer(prog)

class SockFprog(ctypes.Structure):
    _fields_ = [("len", ctypes.c_ushort), ("filter", ctypes.c_void_p)]

libc = ctypes.CDLL(None, use_errno=True)
libc.prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0)
fp = SockFprog(len(prog) // 8, ctypes.cast(buf, ctypes.c_void_p))
assert libc.prctl(PR_SET_SECCOMP, SECCOMP_MODE_FILTER, ctypes.byref(fp)) == 0

try:
    socket.socket()
except PermissionError as e:
    print("parent: socket() ->", e)
print("parent: file read still works ->", len(open("/etc/hostname").read()) > 0)

child = subprocess.run([sys.executable, "-c",
    "import socket\ntry:\n    socket.socket()\nexcept PermissionError as e:\n    print('child: socket() ->', e)"],
    capture_output=True, text=True)
print(child.stdout.strip())
```

Output, run on an x86-64 Linux 6.6 kernel:

```text
parent: socket() -> [Errno 1] Operation not permitted
parent: file read still works -> True
child: socket() -> [Errno 1] Operation not permitted
```

Four facts from the kernel documentation are visible in this program [Seccomp].

- The process first calls `PR_SET_NO_NEW_PRIVS`. A filter may be installed only if the task has set that flag or holds `CAP_SYS_ADMIN`. This ensures a filter cannot be applied to child processes with greater privileges than the task that installed it.
- Children inherit the filter, since fork and execve are allowed. That is why the child process also gets `EPERM`.
- Multiple filters can be stacked. The kernel takes the verdict with the highest precedence: kill process, kill thread, trap, errno, user notification, trace, log, allow. A later filter can only make the policy stricter.
- The filter reads the call number and register values, not memory. That is why it is immune to the time-of-check-to-time-of-use race that plagues sandboxes built on tracing.

One verdict deserves a warning. With `SECCOMP_RET_TRACE`, a tracer decides what to do and the seccomp check is not run again afterward. For that reason, seccomp-based sandboxes must not allow `ptrace` without extreme care, since a tracer can use it to escape [Seccomp].

> **Note.** Blocking `socket` is a demonstration of how a filter works, not network isolation. A process that can still make other calls, or that was started before the filter, has other routes. The real network control is the network namespace (section 3) plus the proxy (section 7). Do not read this demo as a network boundary.

Real products do not write filters by hand. Docker's default profile is an allowlist that fails calls by default; its documentation says it disables around 44 system calls out of 300 or more and is "moderately protective while providing wide application compatibility". The blocked list includes `mount`, `bpf`, `kexec_load`, the kernel keyring calls and the three `io_uring` calls, which the documentation says were blocked because of vulnerabilities that can be exploited to break out of containers [DockerSeccomp]. A profile like this shrinks the kernel surface hostile code can reach. It does not decide which files that code may open.

## 6. Privilege: capabilities, no_new_privs and Landlock

Namespaces say what a process sees and cgroups how much it uses. A fifth question is what it is allowed to do to the system around it. Classic Unix answers with one bit: root can do everything, anyone else is checked. Linux has divided root's powers into units called **capabilities**, which can be enabled and disabled independently and are a per-thread attribute [Capabilities]. A process with effective user ID 0 used to bypass all permission checks. Now each check names a capability: `CAP_CHOWN` to change file owners, `CAP_NET_BIND_SERVICE` to bind ports below 1024, `CAP_KILL` to signal any process, `CAP_SYS_ADMIN` for a very long list that includes `mount`, `sethostname`, creating most namespaces and installing a seccomp filter without `no_new_privs` [Capabilities]. The manual page itself calls `CAP_SYS_ADMIN` overloaded and says it "can plausibly be called the new root" [Capabilities].

### Five sets per thread

Each thread carries five capability sets [Capabilities]. **Effective** is what the kernel checks. **Permitted** limits the effective set, and a capability dropped from it cannot be regained except through a set-user-ID-root program or a file that grants it. **Inheritable** and **ambient** (since Linux 4.3) control what survives an `execve`. **Bounding** is a ceiling on what an `execve` can grant; it is inherited at `fork`, preserved across `execve`, and a capability dropped from it cannot be restored. You do not need the `execve` transformation rules. What matters is the consequence: a launcher that clears the sets and the bounding set before it starts the tool leaves nothing for a setuid binary or file capability to grant.

### What Docker keeps by default, and what the code below shows

Docker starts containers with an allowlist of 14 capabilities and drops the rest [DockerSecurity] [DockerCaps]. The documentation's reasoning is that a container does not need most of root's tasks, since the infrastructure around it does them, and that the best practice is to remove all capabilities except those the process explicitly needs [DockerSecurity]. Both `--cap-add` and `--cap-drop` accept the value `ALL` [DockerRun]. The script below decodes capability masks. It uses the numbers from the kernel header [CapabilityH] and the Docker list [DockerCaps]. I ran it on Linux 6.6.114.1 under WSL2 as an ordinary user (uid 1001), with no `sudo` and no container.

```python
import ctypes, os, subprocess

# The 14 capabilities Docker keeps by default (moby daemon/pkg/oci/caps/defaults.go),
# with their numbers from include/uapi/linux/capability.h. CAP_SYS_ADMIN is 21; CAP_LAST_CAP is 40.
DOCKER = {"CHOWN": 0, "DAC_OVERRIDE": 1, "FOWNER": 3, "FSETID": 4, "KILL": 5, "SETGID": 6, "SETUID": 7,
          "SETPCAP": 8, "NET_BIND_SERVICE": 10, "NET_RAW": 13, "SYS_CHROOT": 18, "MKNOD": 27,
          "AUDIT_WRITE": 29, "SETFCAP": 31}
SYS_ADMIN = 21
count = lambda m: bin(m).count("1")
def caps_of(text):
    return {l.split(":")[0]: int(l.split(":")[1], 16) for l in text.splitlines() if l.startswith("Cap")}

print("Docker default set: %d capabilities, mask %016x" % (len(DOCKER), sum(1 << n for n in DOCKER.values())))
mine = caps_of(open("/proc/self/status").read())
print("this process (uid %d): effective %d, bounding %d" % (os.getuid(), count(mine["CapEff"]), count(mine["CapBnd"])))

inside = subprocess.run(["unshare", "--user", "--map-root-user", "python3", "-c", """
import os
print("in a new user namespace: uid", os.getuid(), "| cap lines:", [l.split()[1] for l in open('/proc/self/status') if l.startswith('CapEff')])
try: os.chown('/etc/hostname', 0, 0)
except OSError as e: print("chown a file the namespace does not own ->", e)
try: open('/etc/shadow').read()
except OSError as e: print("read /etc/shadow ->", e)
"""], capture_output=True, text=True)
print(inside.stdout.strip() or inside.stderr.strip())
ns_eff = int(inside.stdout.split("['")[1].split("']")[0], 16)
print("effective inside the namespace: %d capabilities" % count(ns_eff), "| CAP_SYS_ADMIN held:", bool(ns_eff >> SYS_ADMIN & 1))

libc = ctypes.CDLL(None)
print("NoNewPrivs before:", open("/proc/self/status").read().split("NoNewPrivs:")[1].split()[0])
libc.prctl(38, 1, 0, 0, 0)                      # PR_SET_NO_NEW_PRIVS
child = subprocess.run(["grep", "NoNewPrivs", "/proc/self/status"], capture_output=True, text=True)
print("after prctl, a child process reports:", child.stdout.strip())
```

Output (my own run, as described):

```text
Docker default set: 14 capabilities, mask 00000000a80425fb
this process (uid 1001): effective 0, bounding 41
in a new user namespace: uid 0 | cap lines: ['000001ffffffffff']
chown a file the namespace does not own -> [Errno 1] Operation not permitted: '/etc/hostname'
read /etc/shadow -> [Errno 13] Permission denied: '/etc/shadow'
effective inside the namespace: 41 capabilities | CAP_SYS_ADMIN held: True
NoNewPrivs before: 0
after prctl, a child process reports: NoNewPrivs:	1
```

Read it line by line.

- An ordinary process holds no effective capabilities but its bounding set is full, 41 of them. The bounding set is a ceiling and not a grant.
- The Docker default is 14 of the 41. That list still contains `CAP_NET_RAW` (raw sockets, so packet crafting) and `CAP_DAC_OVERRIDE` (bypass file permission checks), so "container root" is not powerless. It is root with an allowlist [DockerSecurity].
- Inside a new user namespace the same unprivileged user is uid 0 and holds all 41 capabilities, including `CAP_SYS_ADMIN`. But it cannot change the owner of a file the namespace does not govern, and it cannot read a root-only file. The manual states the rule: a capability in a user namespace permits privileged operations only on resources governed by namespaces that user namespace owns [UserNamespaces]. Setting the system clock or loading a kernel module, which affect no namespace, stay forbidden.
- `no_new_privs` goes from 0 to 1 and the child inherits it. With the flag set, `execve` of a setuid program does not grant privilege, and bubblewrap sets it for exactly that reason [Bubblewrap].

### What this means for "root in the container"

Is root in a container dangerous? It depends on four things: whether the user maps to real uid 0 on the host, which capabilities it holds, whether seccomp and `no_new_privs` are on, and what is mounted. Real uid 0 with Docker's default 14 capabilities is far weaker than host root and still holds capabilities attackers use. A hardened launch removes the question: a non-root user, `--cap-drop ALL`, `no-new-privileges` and the default seccomp profile [DockerRun] [DockerSecurity]. Docker also supports user namespaces, which map container root to an unprivileged host user (available, not enabled by default), and **rootless mode**, which runs the daemon and containers inside a user namespace without root [DockerSecurity] [DockerRootless]. `--privileged` does the opposite of all of it: all capabilities, no default seccomp or AppArmor profile, all host devices, writable `/sys` and cgroup mounts. Docker says such a container "is not a securely sandboxed process" [DockerRun].

There is a trade-off. Unprivileged user namespaces let a tool like bubblewrap build a sandbox with no root, but they also give hostile code a full capability set over a namespace it owns, which widens the kernel surface it can reach. So a sandbox usually builds its namespaces once and forbids the tool from creating more. Claude Code's documentation says sandboxed commands cannot create user namespaces by default, and that turning that on "turns off a security boundary" [CCDocs].

### Landlock: self-restriction without privileges

A process that wants to sandbox itself does not need root. Landlock is a stackable security module. A process builds a **ruleset** of rules, each naming a resource and the actions allowed on it, and enforces it on itself and its future children [Landlock]. Filesystem rules are keyed by a file hierarchy; network rules are keyed by TCP or UDP port (TCP since Landlock ABI 4, UDP since ABI 10, per the kernel documentation as of November 2026). Anything the ruleset says it "handles" is denied unless a rule allows it, so a harness can say: handle all filesystem writes, then allow writes only under the workspace. The kernel documentation recommends detecting the Landlock ABI version at run time and using best-effort enforcement on older kernels, since a program may run on kernels that support fewer rules.

## 7. Files and network together, and the egress proxy

Namespaces and filters say what a process can see and call. The agent-specific question is simpler: which paths and which hosts? One vendor describes its sandbox as exactly two boundaries and states why you need both. Without network isolation, a compromised agent can send out sensitive files such as SSH keys. Without filesystem isolation, it can modify files to escape and then reach the network [CCSandbox].

Their design allows reading and writing the working directory and blocks modifying any file outside it. For network, the sandbox has no direct access. It has a Unix domain socket to a proxy that runs outside the sandbox, and the proxy decides which domains are allowed and asks the user about new ones [CCSandbox]. On Linux the building blocks are bubblewrap, which builds the filesystem view and the network namespace, and a relay called `socat` that carries traffic to the proxy; on macOS it is the built-in Seatbelt framework [CCDocs]. The key point is where the proxy lives: outside, where the sandboxed code cannot edit it.

![[diagram: 08-egress-path | The sandbox has no direct network. A proxy outside it checks every destination.]]

A proxy that checks "is this host on the list" sounds complete. It is not, and the reasons are all about what the proxy can see. Take them one at a time.

### What a hostname check cannot see

**CONNECT.** For HTTPS the client sends the proxy a `CONNECT host:port` request. If the proxy answers with a success status, it must "restrict its behavior to blind forwarding of data, in both directions" [RFC9110]. From that point the proxy sees encrypted bytes. It knows a hostname and a port, and the sizes and timing of what flows. It does not see the method, the path, the headers or the body.

**TLS.** Claude Code's documentation states the limitation: the built-in proxy decides from the hostname the client supplied and does not inspect TLS by default, so code inside the sandbox "can potentially use domain fronting or similar techniques to reach hosts outside the allowlist" (presenting one hostname to the outer layer and another inside the encrypted request), and allowing a broad domain such as `github.com` can create exfiltration paths. Its remedy for stronger guarantees is a custom proxy that terminates TLS, inspects traffic and has its certificate authority installed in the sandbox [CCDocs]. The cost is that the proxy now holds decrypted secrets.

**DNS.** If the sandbox has a resolver that forwards queries, a lookup of `<encoded data>.attacker.example` delivers data to the attacker's name server without any connection to a forbidden host. MITRE catalogs this DNS tunneling technique [MitreDNS]. The design answer is no resolver in the sandbox: the client sends the hostname to the proxy, which resolves it, so only allowed names are looked up. A command run with the proxy variables disabled fails with `Could not resolve host` [CCDocs]. I did not measure DNS leakage; this is a design argument.

**Where the name points.** An allowed name can resolve to loopback, a private network, or the link-local address `169.254.169.254` where cloud instances serve credentials. Claude Code's proxy resolves an allowed name itself and refuses the connection when it resolves only to local addresses [CCDocs].

**Everything that is not HTTP.** Tools that ignore the proxy variables, such as plain `ssh` and most database drivers, cannot connect even to an allowed host, and UDP, QUIC and ICMP cannot leave [CCDocs]. That is the secure direction to fail in.

### Request-level rules and credential checks

A hostname is a coarse unit. The functions behind one allowed host can include "upload a file to any account". The incident taught in the prompt-injection lecture is the case: traffic to the vendor's own API host was allowed, and a hostile file carried an attacker's API key, so the agent uploaded the workspace to the attacker's account through an allowed host [Contain]. The sandbox worked and the data left. The vendor's report calls the allowlist a capability grant and not a destination filter, because every function reachable through an allowed domain is attack surface (lecture 07 has the full incident). Their fix is a request-checking proxy that passes only requests carrying the sandbox's own provisioned session token, rejects a key embedded by an attacker, and blocks headers that enable server-side fetch [Contain].

Here is a small model of the three levels. It is my own simplification, not any product's code. The only things real about it are the rules, and each rule is taken from the sources above.

```python
import ipaddress

ALLOWED = {"api.example", "intranet.example"}                       # the domain allowlist
DNS = {"api.example": "203.0.113.10", "intranet.example": "169.254.169.254", "evil.example": "198.51.100.66"}
LOCAL = [ipaddress.ip_network(n) for n in ("127.0.0.0/8", "169.254.0.0/16", "10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16")]
SESSION_TOKEN = "session-token-of-this-sandbox"                     # provisioned by the harness, unknown to the model

def level1(r):                      # CONNECT api.example:443 : the proxy sees a hostname and a port, nothing else
    return r["connect"] in ALLOWED
def level2(r):                      # resolve the name itself; refuse loopback, link-local (metadata) and private ranges
    ip = ipaddress.ip_address(DNS[r["connect"]])
    return not any(ip in n for n in LOCAL)
def level3(r):                      # needs TLS termination: now method, Host header and credential are visible
    return (r["host"] == r["connect"] and r["auth"] == SESSION_TOKEN
            and not (r["method"] == "POST" and r["path"].startswith("/v1/files")))

REQUESTS = [
    ("A. read models, own token",             dict(connect="api.example",      host="api.example",  method="GET",  path="/v1/models", auth=SESSION_TOKEN)),
    ("B. upload a file, attacker's key",      dict(connect="api.example",      host="api.example",  method="POST", path="/v1/files",  auth="key-from-hostile-text")),
    ("C. connect to a host not on the list",  dict(connect="evil.example",     host="evil.example", method="GET",  path="/",          auth="")),
    ("D. allowed name that resolves locally", dict(connect="intranet.example", host="intranet.example", method="GET", path="/latest/meta-data", auth=SESSION_TOKEN)),
    ("E. tunnel to api.example, Host: evil",  dict(connect="api.example",      host="evil.example", method="GET",  path="/",          auth=SESSION_TOKEN)),
]
print("%-40s %-8s %-8s %s" % ("request", "hostname", "+resolve", "+request rules (TLS terminated)"))
for name, r in REQUESTS:
    a = level1(r); b = a and level2(r); c = b and level3(r)
    print("%-40s %-8s %-8s %s" % (name, "allow" if a else "DENY", "allow" if b else "DENY", "allow" if c else "DENY"))
```

```text
request                                  hostname +resolve +request rules (TLS terminated)
A. read models, own token                allow    allow    allow
B. upload a file, attacker's key         allow    allow    DENY
C. connect to a host not on the list     DENY     DENY     DENY
D. allowed name that resolves locally    allow    DENY     DENY
E. tunnel to api.example, Host: evil     allow    allow    DENY
```

The table shows what each level buys. A hostname check stops only C. Resolving in the proxy adds D. Only a proxy that sees inside the request stops B and E, and B is the one that moved real data in a real incident. The honest summary is that each level costs more and sees more.

![[diagram: 08-proxy-levels | What the proxy can see at each level, and which of the five requests that level stops.]]

Claude Code's documentation also describes masking a credential: the sandboxed command sees a per-session placeholder, and the proxy substitutes the real value, only for the hosts you name, which requires TLS termination [CCDocs]. The next lecture describes the broker that generalizes this idea.

## 8. Where secrets leak inside a sandbox

"Keep secrets outside" is the rule. The practical question is how they get inside anyway.

- **Environment variables.** A harness that starts the tool with its own environment hands over every key in it. One agent product documents settings that unset named variables before each sandboxed command, and states that it has no built-in credential deny list, so only the files and variables you list are restricted [CCDocs].
- **`/proc`.** Scrubbing the child's environment is not enough if the child can read its parent's. On Linux a process can often read `/proc/<pid>/environ` of another process of the same user, as the measurement below shows. The script below, my own run on the same machine, starts a process that holds a made-up secret in its initial environment, then starts a child with `env -i` (empty environment) that reads its parent's `environ`.

```python
import os, subprocess, sys, textwrap

if "DEMO_SECRET" not in os.environ:                      # re-launch so the secret is in the process's initial environment
    os.execve(sys.executable, [sys.executable] + sys.argv, {**os.environ, "DEMO_SECRET": "s3cr3t-from-parent"})   # a made-up value
reader = textwrap.dedent("""
    import os
    ppid = os.getppid()
    try:
        data = open(f"/proc/{ppid}/environ", "rb").read().split(b"\\0")
        hit = [d.decode() for d in data if d.startswith(b"DEMO_SECRET=")]
        print("  read parent's environ:", hit or "no secret found")
    except OSError as e:
        print("  read parent's environ failed:", e)
""")

def run(label, cmd):
    print(label)
    out = subprocess.run(cmd, capture_output=True, text=True)
    print(out.stdout.rstrip() or out.stderr.rstrip())

# 1. The sandboxed command gets a scrubbed environment (env -i), but runs as the same user in the same PID namespace.
run("1. scrubbed env, same PID namespace:", ["env", "-i", sys.executable, "-c", reader])
# 2. Same scrubbing plus a new PID namespace: the parent is no longer visible.
run("2. scrubbed env, new PID namespace:", ["unshare", "--user", "--map-root-user", "--pid", "--fork", "--mount-proc",
                                         "env", "-i", sys.executable, "-c", reader])
```

```text
1. scrubbed env, same PID namespace:
  read parent's environ: ['DEMO_SECRET=s3cr3t-from-parent']
2. scrubbed env, new PID namespace:
  read parent's environ failed: [Errno 2] No such file or directory: '/proc/0/environ'
```

In run 1 the scrub did nothing for the parent's secret. In run 2 the parent is outside the namespace, so the child's parent ID reads as 0 and the file does not exist. The lesson is about layers: environment scrubbing and the PID namespace each close a different door, and one without the other leaves the secret reachable.

- **Mounted configuration.** The home directory holds cloud credentials, SSH keys, `.git-credentials` and package-manager tokens. Mount only the workspace. A `.env` file inside the workspace is inside the allowed area, so it is readable and, with an open network, sendable (the second check-yourself question).
- **Shell history, logs and tool output.** A secret typed on a command line lands in history; a secret printed by a failing command lands in the transcript the model reads next, and in traces. The next lecture treats this under "secrets leak through the places agents write".

The structural answer to all four is the same: the sandbox never holds the real secret. It holds a placeholder or a narrow, short-lived token that a component outside the sandbox swaps for the real thing or issues on demand.

## 9. A second kernel

All the mechanisms above run on the host's kernel. If code can exploit a kernel bug, they can all be bypassed. Two designs address this.

- **gVisor** puts a user-space kernel, the Sentry, between the process and the host. The process's system calls go to the Sentry, which implements them itself and makes only a small, enumerated set of host calls [GVisor].
- **Firecracker** runs each workload in a microVM with its own guest kernel on virtual hardware, using the Linux KVM hypervisor [Firecracker]. Its design document treats the guest's virtual CPU threads as running malicious code as soon as they start, and nests several trust zones around them.

The diagram shows the three designs by the path a system call takes.

![[diagram: 08-kernel-paths | A container shares the host kernel. gVisor interposes a user-space kernel. A microVM runs a guest kernel on virtual hardware.]]

**gVisor.** The Sentry implements the system call interface itself: no call is passed directly to the host, only common functionality is implemented, and the host surface the Sentry may use is minimized and enumerated. It may not open new files or create new sockets on the host (unless host networking is enabled). File and network access go through a separate process, the Gofer, and a virtual network device, and gVisor relies on the host's cgroups for resource exhaustion, so you still configure limits [GVisor].

**Firecracker.** Each Firecracker process encapsulates one microVM. Its layers are KVM and the virtualization boundary first, then process-level constraints: seccomp filters installed per thread before any guest code runs, cgroups and namespaces, and a `jailer` that sets up privileged resources, drops privileges and runs Firecracker unprivileged [Firecracker]. (VMM means virtual machine monitor, the user-space program that emulates the virtual hardware; KVM is the Linux kernel's hypervisor interface.) Two details matter to an agent harness: I/O is rate limited with token buckets, and Firecracker does not filter network traffic at all, so all guest egress is untrusted and must be filtered at the host [Firecracker].

**Is a VM stronger than gVisor?** The gVisor documentation declines to answer generically. A VM's security depends on what is exposed from the host kernel and on the user-space support code, which is often unsandboxed. Both approaches significantly reduce the original attack surface, and one should not assume virtualization hardware by itself makes a system more or less secure [GVisor].

## 10. Choosing, composing and launching

| Choose | When |
|---|---|
| Namespaces + cgroups + seccomp + dropped capabilities (a hardened container) | Code and user share a trust domain (your own machine, your own repository), and start-up and density matter |
| Add Landlock or a mount policy | You need path-level rules without privileges |
| gVisor | Untrusted code; you want fewer shared-kernel bugs and can accept compatibility limits |
| microVM | Strongest isolation boundary; you accept boot cost and memory |

Say the rule plainly, because it is easy to misread. Agent code must be treated as untrusted. A shared-kernel container is then the right answer only when the code runs for the person whose machine it is on, with other layers (a human watching, a project folder only) carrying the rest. For many users on your infrastructure, or content from the open web on a server, the default is gVisor or a microVM, with the hardened container as the inner layer. One vendor's lesson points the same way: match the isolation to the user's ability to oversee it, and give a non-technical user a boundary that is absolute and always on [Contain]. The same report describes server-side code execution in a gVisor container with an ephemeral per-session filesystem, and its desktop product in a VM with the workspace mounted [Contain].

### A hardened launch line

This is what a hardened container launch looks like. I composed it from options in Docker's documentation [DockerRun] [DockerSecurity]. An independent reviewer ran it once on Docker 29.8.1 and observed, inside: uid 65534, no effective capabilities, `NoNewPrivs 1`, the default seccomp filter on, a read-only root, a non-executable `/tmp`, only the loopback interface, `pids.max 64`, `memory.max` 536,870,912 and no swap. It is one run on one machine, with the workspace on a Windows drive.

```text
docker run --rm --init \
  --network none \
  --read-only --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --mount type=bind,src=/srv/job-1234/workspace,dst=/work \
  --user 65534:65534 \
  --cap-drop ALL \
  --security-opt no-new-privileges=true \
  --pids-limit 64 --memory 512m --memory-swap 512m --cpus 1 \
  python:3.12-slim python /work/task.py
```

Read each line as an answer to a question from section 2: no network at all (this line has no route to a proxy; to give it one, bind-mount the proxy's Unix socket and run a relay such as `socat` inside that listens on a loopback port for `HTTP_PROXY`), a read-only root with one writable workspace (which must be writable by uid 65534 on the host), a non-root user with no capabilities and no setuid escalation, the default seccomp profile, and cgroup limits with swap equal to memory. The wall-clock limit is not a flag: the harness runs a timer and calls `docker kill` when it fires.

Where Docker is not available, the same ideas can be built with bubblewrap, the tool Claude Code uses on Linux. It creates an empty mount namespace on a tmpfs, you add only what the sandbox may see, and it needs no root. Its README is explicit that it is a tool for building sandboxes, not a ready-made one: the protection "is entirely determined by the arguments passed to bubblewrap" [Bubblewrap]. Options such as `--unshare-all` (all namespaces, including the network), `--clearenv`, `--die-with-parent` and `--new-session` map onto the same questions as the Docker line. A full command line is left to the planned course on sandboxing.

## 11. Running sandboxes at scale

A single developer starts one sandbox. A platform starts thousands a minute for people it does not know. Nothing in the mechanisms changes, and three things become decisions: how long a sandbox takes to start, how it is isolated between tenants, and what it costs.

A sandbox is created once per session, not once per command, so its start-up is paid once, in front of the first tool call. The Firecracker authors report memory overhead under 5 MB per microVM and boot to application code in under 125 ms with a minimal guest kernel [FirecrackerPaper]; their design document gives 5 microVMs created per host core per second for a minimal kernel, one core and 128 MiB [Firecracker]. Those are the authors' figures on their configuration, and a real agent image with a runtime and packages boots slower, so measure your own.

Two techniques take boot off the critical path. A **warm pool** keeps booted, idle sandboxes ready. A **snapshot** saves a booted microVM's memory and device state so a new one can resume from it; Firecracker maps the memory file copy-on-write, so pages load on demand. The same page warns that resuming one snapshot more than once can repeat values meant to be unique, such as random seeds, the entropy pool and tokens, and calls that insecure without a mechanism to keep them unique [FirecrackerSnapshots]. My rules of thumb from that warning: never put tenant data or a credential into a snapshot other sessions will resume, and treat snapshot files as sensitive, since Firecracker trusts them and checks them only with a checksum meant for accidental corruption.

How big must a warm pool be? That is a queueing question: if sessions start at $\lambda$ per second and replacing a sandbox takes $\tau$ seconds, demand in one replenishment window is roughly Poisson with mean $\lambda\tau$, so the pool needs a margin over that mean, and bursty arrivals need more. Where a platform bills by the second, a session's cost follows how long its sandbox stays alive far more than how it starts, so idle waste is a decision about timeouts. A worked sizing example with prices is left to the planned course on sandboxing.

Per-tenant isolation follows from the rules above. One sandbox serves one session or one tenant and is destroyed after use; pools and snapshots are never shared across tenants if they could carry data; the control plane that hands out sandboxes is itself a high-value target. A sensible workspace lifecycle, my own judgment and not a standard: build an ephemeral workspace, copy in only the files the task needs, run, review the diff, copy out only approved changes, destroy. The vendor report's file-mount modes (read-only, read-write, read-write-no-delete) and its warning that symlinks must be resolved before path validation are the nearest source [Contain].

![[diagram: 08-warm-pool | A pool of warm sandboxes hides boot time. Each session gets one, which is destroyed afterward and never reused across tenants.]]


## 12. Where sandboxes fail

Almost every reported failure in this area is a failure of the glue around a sound primitive, not the primitive. A vendor report states it as a principle: standard hypervisors, system call filters and container runtimes have survived more adversarial attention than anything you will build, and across every deployment they describe, the standard primitives held while their own work around them exposed flaws [Contain]. Three cases from that report:

- **A destination allowlist that was a capability grant.** Section 7 and lecture 07 describe it. The sandbox worked. The data left. The custom proxy was the part that failed [Contain].
- **Project configuration executed before consent.** A cloned repository could carry a settings file defining a hook, and the client read project settings before showing the trust prompt, so the hook ran with no consent. The fix was to defer parsing and execution of project-local configuration until after the user accepts [Contain]. Treat project-open, config-load and local listeners as inbound requests from the internet.
- **A symlink resolved too late.** A symlink inside an authorized folder can point outside it. Path checks must follow link resolution (the last check-yourself question) [Contain].

None of these was a kernel exploit. That is the lesson: the boundary you wrote is where the bugs are.

### The escape hatch problem

Many agent sandboxes have an exception path: when a command needs more access, the harness asks the user, and an approved command runs unsandboxed. A privileged process outside the sandbox then decides per command whether to enforce it, so a persuasive injected prompt or a fatigued approval click can get something run unsandboxed [Contain]. The vendor's sealed alternative, a full VM with the agent loop inside, had no component able to grant an exception, but start-up failures made the product unusable, so they moved the agent loop outside the VM and kept execution inside it [Contain]. Claude Code exposes the trade-off as a setting: an unsandboxed retry exists for commands that fail inside the sandbox, and an option disables it [CCDocs]. Anthropic reported in October 2025 that an OS-level sandbox cut permission prompts by 84% in its internal usage [CCSandbox]. The approval figure that shows why prompts decay is taught in lecture 07.

### Local tools and local servers

Agent tools are not only shell commands. A local tool server runs with the privileges of the client that started it, so the MCP security guidance says to sandbox local servers with minimal default privileges, show the exact startup command and obtain consent, and sandbox processes spawned over `stdio` too [MCPSec].

### Isolation costs visibility

Isolation has a price outside performance. The vendor report describes security teams asking why endpoint detection could not see inside a VM-isolated agent, which looked like one opaque hypervisor process; the mitigation was pull-based export of event logs, which is not live monitoring [Contain]. If you build a strong sandbox, plan how its logs leave it.

## Worked example

Take one tool process and apply the layers. The measurements below were run on a Linux 6.6 kernel (WSL2) and on Docker with cgroup v2. They are my own runs on one machine, and process counts and kill points vary by kernel and runtime. Each row is one attack and the layer that stopped it.

| Attack | Limit set | What happened | Layer |
|---|---|---|---|
| Fork bomb: fork children in a loop | `pids.max = 16` | 15 children started, then `fork()` failed with `EAGAIN` ("Resource temporarily unavailable") | cgroup |
| Memory hog: allocate 10 MiB chunks | `memory.max = 67108864` (64 MiB) | Killed after holding 50 MiB; exit code 137 (128 + 9, SIGKILL) | cgroup |
| Write outside the workspace | Read-only root filesystem | `Errno 30: Read-only file system` | mount |
| Connect to a public IP | No network namespace devices | `Errno 101: Network is unreachable`; interfaces: only `lo` | network namespace |
| Open a socket | seccomp filter returns `EPERM` for `socket` | `Operation not permitted`, also in a child process | seccomp |
| List processes | New PID namespace | 4 processes visible, versus 47 on the host | PID namespace |
| Read the parent's secret through `/proc` | New PID namespace | Parent invisible; `/proc/0/environ` does not exist | PID namespace |
| `chown` a file the namespace does not own | Capabilities scoped to a user namespace | `Operation not permitted` even though the process held all 41 capabilities | user namespace |

Check the arithmetic against the limits. `memory.max` of 67,108,864 bytes is $64 \times 1024 \times 1024$, so 64 MiB, and the process held 50 MiB of data plus the interpreter itself when it was killed. `pids.max = 16` counts the parent too, so $16 - 1 = 15$ children is exactly right. The CPU cap `cpu.max = 50000 100000` is $50000 / 100000 = 0.5$ of a CPU.

The table also shows the order of the layers. Each attack needs its own layer, which is the argument for stacking. The seccomp row shows that a filter works; the network namespace row is the actual network control.

## Limits and open questions

**What the primary sources say they do not do.** They are careful about limits, and the limits matter.

- seccomp: "System call filtering isn't a sandbox." It also notes the vDSO can make some system calls run entirely in userspace, which surprises people who test on one machine and deploy on another [Seccomp]. With `SECCOMP_RET_USER_NOTIF`, a supervisor in user space can decide on a call. But the arguments it reads from the target's memory can change underneath it, and one of the documented restart flags explicitly does not provide an argument snapshot or prevent TOCTOU. The supervisor must copy the arguments before it decides [Seccomp].
- Namespaces: a namespace hides a resource. It does not make the kernel behind it safer [LinuxNamespaces].
- cgroups: limits can be breached "temporarily" and organizational operations are not blocked by policies [Cgroups].
- gVisor: it does not protect against hardware side channels, and it relies on the host's cgroups and network policy for resource and network control. In its own words, a sandbox is not a substitute for a secure architecture [GVisor].
- Firecracker: it does no network filtering; egress is the host's job [Firecracker]. Snapshots resumed more than once can repeat unique values [FirecrackerSnapshots].
- Claude Code's proxy, by its own documentation: hostname-based and without TLS inspection by default; "stronger TLS-aware network isolation is an active area of development" [CCDocs].

**What is established, and what is one group's claim.** The Linux mechanisms and their documented behavior are established. The start-up figures are the Firecracker authors' own, on their configuration [FirecrackerPaper] [Firecracker]. The 84% fewer prompts is Anthropic's internal telemetry [CCSandbox]. The measurements in this lecture are mine, from one machine: Linux 6.6 under WSL2, Docker with cgroup v2, an ordinary user. The egress-proxy table is my own model of the rules, not any product's code.

**Open questions.**

- **Which layer for which user.** The vendor report's rule, matching isolation strength to the user's capacity for oversight, is a design heuristic and not a measured result [Contain].
- **Capability-based designs.** Landlock and namespace rules move toward expressing exact capabilities, and the kernel documentation shows new rule types being added (capability and namespace restrictions, ABI 12) [Landlock]. How well these suit agent workloads is not yet established by the sources used here.
- **Measured overhead.** The sources give start-up rates for one microVM configuration [Firecracker]. They do not give a comparison under agent workloads. Measure your own.

## In practice

**Review a launch like a checklist.** Ask of any code-execution tool: does it have a network, and through what? What is mounted, and does any of it hold credentials? Which user, which capabilities, is `no-new-privileges` set? Is there a memory, process and CPU limit and a wall-clock kill that works? Which kernel does it share? Four red flags each undo the hardened launch of section 10: the Docker socket mounted into the sandbox (Docker says it gives the container "full access to create and manipulate the host's Docker daemon" [DockerRun]); host networking or no network policy; `--privileged`; and a home or credentials directory mounted, since everything mounted can potentially be used to escalate privileges [Bubblewrap].

**Write the escape tests and keep them.** Write outside the workspace, connect out, fork wildly, allocate wildly, read the parent's `environ`, create a nested user namespace, follow a symlink out of the workspace, send a request to an allowed host with a foreign credential. Run them on every change to the launcher, the image or the kernel.

**What to measure.** Sandbox start-up time at the 95th percentile, from request to first command. Kills by reason (memory, pids, deadline, manual). Egress denials by domain and by rule, because a spike on a new domain is the first sign of an injected instruction. Warm-pool hit rate, and sandbox-minutes per session.


**A short checklist.**

1. Run tool code in a boundary that gives it its own filesystem view and no direct network.
2. Cap memory, processes and CPU with a cgroup, and make `cgroup.kill` your cleanup.
3. Drop all capabilities, run as a non-root user, set `no_new_privs`, keep a seccomp profile.
4. Put the egress proxy outside, give the sandbox no resolver, and check credentials and operations as well as hostnames.
5. Keep secrets outside the sandbox. Inject narrowly scoped access instead (next lecture).
6. Resolve symlinks before validating paths. Defer project configuration until consent.
7. For untrusted code from many users, add a second kernel. Never share a snapshot across tenants.
8. Test escapes and keep them as regression tests.

**Common mistakes.** Reading the seccomp demo as network isolation. Killing the client and leaving the workload running. Trusting a hostname allowlist to check content.

## Explain it back

<details><summary>Explain to a colleague why a sandbox for agent code needs more than one mechanism, and which mechanism answers which question.</summary>A good explanation covers:
- the five questions: what can it see, which system calls, how much can it use, what may it do to the system, whose kernel
- one attack for each layer, taken from the worked example: fork bomb to the cgroup, read the parent's secret to the PID namespace, a socket call to seccomp
- why a layer that answers one question does not answer another (a PID namespace does not limit counts)
- why a seccomp filter is a tool for building a sandbox and not a sandbox
- that every one of these layers runs on the host kernel, so a second kernel is a separate decision</details>

<details><summary>Explain what "root in a container" can and cannot do, and what a hardened launch drops.</summary>A good explanation covers:
- root split into capabilities, with `CAP_SYS_ADMIN` as "the new root"
- Docker's default of 14 capabilities, so container root is weaker than host root but not powerless
- the user namespace result: all 41 capabilities inside, but only over resources the namespace governs
- the launch line: non-root user, `--cap-drop ALL`, `no-new-privileges`, default seccomp, read-only root, no `--privileged`
- why sandboxes forbid creating further user namespaces</details>

<details><summary>Explain why a domain allowlist is not enough to stop data leaving, and what a better egress design checks.</summary>A good explanation covers:
- what the proxy sees after CONNECT: a hostname and a port, then blind forwarding
- the leaks: an allowed host with a different credential, domain fronting, DNS lookups, a name that resolves to a local address
- the design answers: no resolver in the sandbox, resolve in the proxy and refuse local addresses, terminate TLS when you need request rules
- the credential check from the incident: pass only requests carrying the sandbox's own session token
- the cost of terminating TLS: the proxy now holds decrypted secrets</details>

<details><summary>Explain how you would choose between a container, gVisor and a microVM, and what changes when you run many sandboxes.</summary>A good explanation covers:
- what each shares with the host: the kernel, a user-space kernel with a small host interface, or virtual hardware with a guest kernel
- the plain rule: code for many users or from the open web means a second kernel, with the hardened container inside
- start-up and density costs, with the Firecracker figures attributed to their authors
- warm pools and snapshots, and the uniqueness hazard when one snapshot is resumed more than once
- the per-session cost model: the sandbox's lifetime dominates, so timeouts matter</details>

## Interview questions

<details><summary>Warm-up: is a seccomp filter a sandbox?</summary>

**Model answer.** No. The kernel documentation says system call filtering is not a sandbox. It is a tool for building one, because it shrinks the kernel surface by number and argument values. It cannot dereference pointers, so it is not fooled by memory changing between check and use. It cannot reason about paths: a filter that allows `open` allows opening any file the process can reach. Policy about files and information flow needs namespaces, Landlock or mount rules. In practice a product uses an allowlist profile like Docker's default, which blocks around 44 of 300 or more calls, together with other layers.

**Common weak answer.** "Yes, it restricts what the process can do." It treats one layer as the whole boundary, and a filter that allows `write` still allows writing to any file the process can reach.

**Follow-up.** *Why does the lecture's demo check the architecture first?* System call numbers differ between calling conventions, so a filter that skips the check can be bypassed by calling through another convention. The kernel documentation calls skipping it the biggest pitfall.</details>

<details><summary>Stop a fork bomb and a memory hog. How, and what does the kill look like?</summary>

**Model answer.** Put the tool in a cgroup. `pids.max` makes `fork()` fail with `EAGAIN`, so with a limit of 16 the process gets 15 children, since the parent counts. `memory.max` makes the out-of-memory killer run in the cgroup when usage cannot be reduced, and the process exits with 137, which is 128 plus SIGKILL. Set `memory.oom.group` so the whole workload dies together, and optionally `memory.high` below `memory.max` for a throttling warning. For the wall clock, the harness owns a timer and writes `1` to `cgroup.kill`, which kills all descendants and handles concurrent forks. A namespace does neither job.

**Common weak answer.** "Run it in a container with its own PID namespace." A PID namespace changes which processes are visible, not how many can exist.

**Follow-up.** *Can the limits be exceeded?* Yes, in documented cases: memory usage can go over the limit temporarily, and `pids.max` only blocks creation by fork, not attaching processes or lowering the limit below the current count.</details>

<details><summary>Is root in a container dangerous? What do you drop?</summary>

**Model answer.** It depends. Root is split into capabilities. Docker keeps 14 by default, including `CAP_NET_RAW` and `CAP_DAC_OVERRIDE`, so container root is weaker than host root but not harmless. Inside a user namespace a process can hold all capabilities and still be unable to change the owner of a file the namespace does not govern. For a hardened launch I would run as a non-root user, use `--cap-drop ALL`, set `no-new-privileges`, keep the default seccomp profile, make the root filesystem read-only and never use `--privileged`, which enables all capabilities and disables seccomp. I would consider user namespaces or rootless mode so container root is an unprivileged user on the host.

**Common weak answer.** "Containers are isolated, so root inside is fine." Isolation depends on the capability set, the seccomp profile and what is mounted, and `CAP_SYS_ADMIN` alone covers `mount` and namespace creation.

**Follow-up.** *What does `no_new_privs` prevent?* A process and its children cannot gain privilege through `execve`, for example by running a setuid binary. It is also what lets an unprivileged process install a seccomp filter.</details>

<details><summary>The egress proxy allows only listed domains. How can data still leave?</summary>

**Model answer.** First, through an allowed domain: an allowed host may expose a function such as "upload a file", and a hostile file can supply the attacker's key, which is the incident where the sandbox worked and the data left. Second, because after CONNECT the proxy forwards encrypted bytes and sees only a hostname, so domain fronting can reach other hosts. Third, DNS: lookups can carry data to a name server if the sandbox has a forwarding resolver. Fourth, an allowed name that resolves to a local address, such as the cloud metadata address. The fixes are: no resolver in the sandbox, so the proxy resolves; refuse local addresses; terminate TLS when request rules are needed; and check that requests carry the sandbox's own session credential. The cost of terminating TLS is that the proxy holds decrypted traffic.

**Common weak answer.** "Block all domains except the ones the agent needs." That is the starting point. It treats a destination as safe regardless of what is sent there, which the incident disproves.

**Follow-up.** *Why does the vendor call the allowlist a capability grant?* Every function reachable through an allowed domain is attack surface, so allowing the domain grants all of them.</details>

<details><summary>Where do secrets live, and how do they leak inside a sandbox?</summary>

**Model answer.** They live outside, in a component the tool cannot read. The tool gets a placeholder or a narrow short-lived token, and something outside swaps it or issues it on demand. They leak in four ways: environment variables handed to the tool, another process's `/proc/<pid>/environ` (in my measurement a scrubbed child still read its parent's secret until a PID namespace hid the parent), mounted configuration such as a home directory or a `.env` in the workspace, and history, logs and tool output that the model reads or that get traced. A proxy that substitutes the real credential only for allowed hosts removes the secret from the sandbox altogether.

**Common weak answer.** "Put the key in an environment variable and tell the model not to print it." The model is not the boundary, and a child process can read the variable, its parent's `environ` or a transcript.

**Follow-up.** *What is a way to keep a credential usable but unreadable?* Masking: the sandbox sees a per-session placeholder and the proxy substitutes the real value on requests to hosts you allow. It needs TLS termination and an explicit list of destinations.</details>

<details><summary>Design a code-execution service for a multi-tenant agent platform.</summary>

**Model answer.** Start from the threat: the code is untrusted and many users share my infrastructure, so the isolation is a second kernel, gVisor or a microVM, with a hardened container inside: non-root, all capabilities dropped, read-only root, cgroup limits and a harness-owned wall-clock kill. One sandbox per session, destroyed afterward, never shared across tenants. No direct network: a proxy outside that resolves names, refuses local addresses and checks credentials. Keep secrets out. For latency, a sandbox is created once per session, so I keep a warm pool sized from the arrival rate and the replenishment time, with a margin over the mean demand. I can use snapshots to start faster if no secret or tenant data goes into a snapshot that others resume. I watch start-up p95, kills by reason, egress denials and cost per session, which follows how long sandboxes stay alive.

**Common weak answer.** "Run each job in a Docker container." It leaves out the shared kernel, the network design, the fleet concerns and the tenant boundary.

**Follow-up.** *What does Firecracker's documentation say about resuming a snapshot twice?* That values meant to be unique, such as random seeds, the entropy pool and tokens, can be repeated, and it considers resuming from the same state more than once insecure without a mechanism to keep them unique.</details>

<details><summary>Hard: should approved commands be allowed to escape the sandbox?</summary>

**Model answer.** It is a trade-off, and I would make it rare and visible. An escape hatch means a privileged process outside the sandbox decides per command whether to enforce it, so a persuasive injected prompt or a fatigued approval click can get something run unsandboxed. The vendor report describes a sealed alternative that was too fragile and moved back. I would keep the hatch only for named commands, show the exact command, allow the operator to disable it, log every use and keep the sandbox the default for everything else. Two numbers from Anthropic's own telemetry make the case: most permission prompts are approved (lecture 07 gives the figure), and an OS-level sandbox cut prompts by 84% internally, which is why a hard boundary under the prompts matters more than the prompts.

**Common weak answer.** "Ask the user every time, so it is safe." Approval decays with volume, so the prompt is weaker than it looks.

**Follow-up.** *What does Claude Code's documentation say about its escape hatch?* An unsandboxed retry exists for commands that fail inside the sandbox, and a setting lets an administrator disable it.</details>

## Check yourself

<details><summary>A fork bomb runs inside a container that has a private PID namespace but no cgroup limit. Does the namespace stop it?</summary>No. A PID namespace changes which processes are visible. It does not limit how many can exist. The fork bomb can exhaust the host's process table or memory. A `pids.max` limit in a cgroup is what makes `fork()` fail with `EAGAIN`.</details>

<details><summary>Your sandbox allows reads and writes only in the project folder, but leaves the network open. What can an injected agent still do?</summary>It can read any file in the project folder, including any secrets that were placed there, and send the contents to an attacker's server. Filesystem isolation without network isolation protects the host's files but not the data inside the allowed area. The two boundaries only make sense together.</details>

<details><summary>Is a seccomp filter a sandbox?</summary>No. The kernel documentation says system call filtering is a tool for building sandboxes that reduces exposed kernel surface, and that policy about logical behavior and information flow needs other mechanisms. A filter that allows `write` and `open` still allows writing to any file the process can reach.</details>

<details><summary>What do a container and a microVM share with the host, and why does that matter?</summary>A container shares the host kernel, so a kernel bug reachable through an allowed system call can break out of every namespace and filter. A microVM runs its own guest kernel on virtual hardware, so the host kernel is exposed only through the monitor's smaller interface. The cost is slower start-up and more memory.</details>

<details><summary>An agent writes a symlink inside its allowed folder that points to a credentials file outside it. At what point must your sandbox check the path?</summary>After resolving the symlink. If the sandbox validates the path before resolving, the path looks like it is inside the allowed folder, and the symlink then reads from outside. One vendor reports this as a practical gotcha for file mounts: resolve symlinks before validation, not after [Contain].</details>

## References
