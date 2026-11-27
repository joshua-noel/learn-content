---
format: 2
course: security-foundations
order: 6
slug: isolation-and-sandboxing
title: Isolation and sandboxing
promise: Layer user, namespace, file-access, resource-limit and virtual-machine controls around a component that parses hostile input, and say for each layer what it closes and what it still shares with the host.
visibility: public
video: false
minutes: 45
objectives:
  - Explain isolation as containing a part you assume is compromised, and say how it differs from limiting its privileges.
  - Name what a process, a container, a virtual machine and a separate machine each share with what is outside them.
  - Read a table of abilities against layers and say which layer closes which ability and which stays open.
  - Describe the broker and target pattern, why the sandboxed part should hold no authority, and why the broker becomes the new target.
  - Choose a boundary for a component from who wrote its code, what it parses and what it could damage.
prerequisites: [assets-and-threat-models, least-privilege]
sources:
  - { id: ChromiumSandbox, title: "Chromium Docs: Sandbox (read 2026-11-24)", url: "https://chromium.googlesource.com/chromium/src/+/main/docs/design/sandbox.md", used_for: "process-level granularity; broker and target; the Windows mechanisms (restricted token, job object, integrity levels); interception is for compatibility, not security" }
  - { id: ChromiumRule2, title: "Chromium Docs: The Rule Of 2 (read 2026-11-26)", url: "https://chromium.googlesource.com/chromium/src/+/main/docs/security/rule-of-2.md", used_for: "pick no more than two of untrustworthy inputs, an unsafe implementation language and high privilege" }
  - { id: NIST190, title: "NIST SP 800-190: Application Container Security Guide (Souppaya, Morello and Scarfone, 2017)", url: "https://doi.org/10.6028/NIST.SP.800-190", used_for: "containers share the host kernel; boundary compared with a VM; misconfiguration; grouping by sensitivity" }
  - { id: LinuxNamespaces, title: "namespaces(7), Linux man-pages 6.19 (2026-02-08)", url: "https://man7.org/linux/man-pages/man7/namespaces.7.html", used_for: "what a namespace is; the namespace types" }
  - { id: UserNamespaces, title: "user_namespaces(7), Linux manual page (man7.org, read 2026-11-26)", url: "https://man7.org/linux/man-pages/man7/user_namespaces.7.html", used_for: "unprivileged processes can create user namespaces; full privileges inside, none outside; a user namespace created with other namespaces in one call owns them" }
  - { id: Unshare, title: "unshare(1), util-linux manual page (man7.org, read 2026-11-26)", url: "https://man7.org/linux/man-pages/man1/unshare.1.html", used_for: "--map-root-user; --mount-proc" }
  - { id: CgroupV2, title: "Control Group v2, Linux kernel documentation (read 2026-11-24)", url: "https://docs.kernel.org/admin-guide/cgroup-v2.html", used_for: "pids.max as a hard limit; fork and clone return EAGAIN past it" }
  - { id: SystemdResource, title: "systemd.resource-control(5), systemd documentation (read 2026-11-26)", url: "https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html", used_for: "TasksMax= controls the pids controller; per-unit resource limits" }
  - { id: Landlock, title: "Landlock: unprivileged access control, Linux kernel documentation (read 2026-11-26)", url: "https://docs.kernel.org/userspace-api/landlock.html", used_for: "any process, including unprivileged ones, can restrict itself; no_new_privs is required; ABI versions; network rules from ABI 4" }
  - { id: GVisor, title: "gVisor: Security Model (read 2026-11-24)", url: "https://gvisor.dev/docs/architecture_guide/security/", used_for: "attack surface; VM versus user-space kernel; hardware side channels" }
  - { id: Firecracker, title: "Firecracker design document (main branch, read 2026-11-24)", url: "https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md", used_for: "threat containment by nested trust zones; egress traffic is untrusted and filtered at the host" }
  - { id: RuncAdvisory, title: "runc security advisory GHSA-xr7r-f8xq-vfvv: several container breakouts due to internally leaked fds, CVE-2024-21626 (read 2026-11-26)", url: "https://github.com/opencontainers/runc/security/advisories/GHSA-xr7r-f8xq-vfvv", used_for: "a real container escape through a file descriptor leak in runc 1.1.11 and earlier, fixed in 1.1.12" }
  - { id: WasmSecurity, title: "WebAssembly security (webassembly.org, read 2026-11-26)", url: "https://webassembly.org/docs/security/", used_for: "a module runs in a sandboxed environment and cannot escape it except through the host's APIs" }
  - { id: SaltzerSchroeder, title: "The Protection of Information in Computer Systems (Saltzer and Schroeder, Proceedings of the IEEE, 1975)", url: "https://web.mit.edu/Saltzer/www/publications/protection/", used_for: "least common mechanism" }
checked: 2026-11-26
---

## In brief

Think of a chemistry lab. Someone has to handle the dangerous stuff, and you cannot be sure they will never drop a flask. So the lab does not rely on care alone. The experiment is done in a fume hood, behind a glass screen. The hood sits in a room with its own door and a drain. The room is in a building with its own fire doors. If a flask breaks, the spill meets a series of walls, and each wall is a different kind of wall.

**Isolation** is that idea for software. Some code you cannot trust, such as a program that opens files strangers uploaded. Instead of hoping it is bug-free, you run it inside walls: a separate user, a separate process, a private view of the machine, a limit on how much it can use, a limit on which files it can open, and sometimes a whole separate virtual computer. If the code is taken over, the attacker finds themselves in a small, empty room.

This differs from giving the code fewer permissions, though the two work together. Permissions say what the code is allowed to ask for. Walls say what it can even see and reach, however hard it tries.

The important habit is to ask, of each wall: what is on the other side that we still share? Two rooms in one building share the roof. Two programs on one machine share the operating system's core, its kernel. A wall that shares less is stronger, and usually costs more.

Where the analogy breaks: glass and brick do not have bugs, and the walls in software are themselves software. The part that enforces the boundary is a large program written by people, and it can be fooled. So you choose how many walls, and of what kind, by how bad a breakout would be, and you keep the innermost room as empty as you can.

## 1. Assume it is taken over

Least privilege limits what a component is allowed to ask for. **Isolation** limits what it can reach at all. A component that parses hostile input, such as Parcel's thumbnailer, should be treated as one that will eventually be taken over, so you put walls around it.

The first lecture's finding was that Parcel's thumbnailer parses attacker-chosen files and, as drawn, reaches every user's files. The third lecture shrank what it is allowed to do. Isolation is the second line: even if the thumbnailer's code is hijacked and tries everything, how much of the machine can it touch? Saltzer and Schroeder's principle of **least common mechanism** is the guide. Minimize the mechanism shared by more than one user, since every shared mechanism is a potential information path between them [SaltzerSchroeder]. Isolation is the practice of sharing less.

Why does a parser deserve this treatment more than other code? Chromium's engineers state a rule for code that handles untrustworthy input. The **Rule of Two** says to pick no more than two of: untrustworthy inputs, an unsafe implementation language, and high privilege. They explain that when code that handles untrustworthy inputs at high privilege has bugs, the resulting vulnerabilities are typically of Critical or High severity, and that the three ways out are to use a safe language, to sandbox the code (lower its privilege), or not to process untrustworthy input at all [ChromiumRule2]. An image parser handles untrustworthy input by definition, and is often written in a memory-unsafe language, so a sandbox is the third leg the rule asks for. The rule also tells you where to spend effort: a parser written in a safe language needs less from its walls, and a high-privilege component should never parse hostile bytes.

![[diagram: 06-rule-of-two | The Rule of Two. A component that has all three properties is the dangerous one; each pair is acceptable, and the walls of this lecture remove the third.]]

## 2. A ladder of walls

The boundaries come in a rough ladder from cheap to strong, and each shares something different with the world outside.

![[diagram: 06-nested-boundaries | Four nested boundaries around the thumbnailer. Each label says what that boundary still shares with what is outside it.]]

- A **process under its own user** shares the kernel and, by default, the file system. The kernel enforces who can read what, and a different user cannot read the service's private files.
- A **namespace** wraps a global system resource so that processes inside see their own isolated instance of it. Changes are visible to members and invisible to others [LinuxNamespaces]. Linux has namespaces for process IDs, network, mounts, IPC, hostnames, users, cgroups and time [LinuxNamespaces]. A **cgroup** limits how much of a resource a group of processes may use.
- A **container** combines namespaces, cgroups and its own root file system, usually built from an image; NIST lists these as namespace isolation, resource allocation through cgroups, and filesystem virtualization [NIST190]. NIST's guide says plainly that containers share the same kernel, so the segmentation between them is far less than a hypervisor provides between VMs, and that containers do not offer as clear and concrete a security boundary as a VM [NIST190].
- A **virtual machine** runs a separate kernel on virtual hardware. gVisor's security documentation points out that a VM's security depends on what the host kernel and its user-space support code expose, such as device emulation code, and that exploits against those carry risk too [GVisor].
- A **separate machine** shares little beyond the network.

Firecracker, a microVM monitor built to run workloads from different customers on one machine, shows the layering from the inside. Its design document treats every guest CPU thread as running malicious code from the moment it starts, and achieves containment by nesting several trust zones, from least trusted (the guest) to most trusted (the host), separated by barriers [Firecracker].

## 3. What an ordinary user can build on Linux

The rest of the lecture runs real mechanisms, and runs them without root. That matters for two reasons. A reader can try them on a laptop, and a sandbox that needs root to build is itself a risk. Four kernel features cover most of what an ordinary process can do to wall in a child.

- **User namespaces.** Since Linux 3.8, unprivileged processes can create user namespaces. A process can have a normal user ID outside and ID 0 inside, with full privileges for operations inside the namespace and none outside it. If a user namespace is created in the same call as other namespaces, it is created first, which gives the caller privileges over the others, so an unprivileged caller can ask for the combination [UserNamespaces]. The `unshare` tool does this, and `--map-root-user` maps the caller's own user ID to the superuser ID inside, so the program can manage its new namespaces without being root outside [Unshare].
- **Other namespaces** (process IDs, network, IPC, hostname, mounts), created together with the user namespace, so the child sees its own processes, no network devices but loopback, and its own mount table [LinuxNamespaces]. `--mount-proc` also mounts a fresh `/proc`, so the child lists only the processes of its own namespace [Unshare].
- **cgroups.** `pids.max` is a hard limit on the number of processes in a control group, and `fork()` and `clone()` return `EAGAIN` past it [CgroupV2]. An ordinary user can get one through systemd: `TasksMax=` on a unit controls the pids controller [SystemdResource]. In my run, `systemd-run --user --scope -p TasksMax=32` put a command in such a scope, and the cgroup's `pids.max` read back as 32.
- **Landlock.** The kernel documentation describes it as enabling the restriction of ambient rights, such as global file system access, and says it empowers any process, including unprivileged ones, to restrict itself; the process must set `no_new_privs` first [Landlock]. It restricts a process's own file access and that of its children.

Two others are not run here. **seccomp** filters which system calls a process may make, and the Agent Systems lecture on sandboxing execution measures it, along with capabilities, memory limits, egress proxies and microVM start-up. This lecture is the general picture; that one is the mechanism-by-mechanism lecture for agent code.

The first block prints what this machine offers: the kernel, the Landlock ABI version, the tool versions, and whether an ordinary user can create a user namespace. It ran on Ubuntu 24.04 under WSL2, as an ordinary user (uid 1001), not as root. It is Linux only.

```python
# Linux only. What this machine offers an ordinary user: kernel, Landlock ABI, unshare, systemd, and who we are.
import ctypes, os, platform, subprocess, sys

def first_line(cmd):
    return subprocess.run(cmd, capture_output=True, text=True).stdout.splitlines()[0]
libc = ctypes.CDLL(None, use_errno=True)
print("kernel:   ", platform.release(), "| Python", platform.python_version())
print("Landlock ABI version:", libc.syscall(444, None, 0, 1), "(system call 444 with the version flag)")
print("unshare:  ", first_line(["unshare", "--version"]))
print("systemd:  ", first_line(["systemctl", "--version"]))
print("running as uid", os.getuid(), "| can unshare a user namespace:",
      subprocess.run(["unshare", "--user", "--map-root-user", "id", "-u"], capture_output=True, text=True).stdout.strip() == "0")
```

```text
kernel:    6.6.114.1-microsoft-standard-WSL2 | Python 3.12.3
Landlock ABI version: 3 (system call 444 with the version flag)
unshare:   unshare from util-linux 2.39.3
systemd:   systemd 255 (255.4-1ubuntu8.18)
running as uid 1001 | can unshare a user namespace: True
```

## 4. Five layers, nine abilities: the harness

To see what each wall closes, the harness below stands in for a compromised thumbnail worker. The probe tries nine things and prints whether each worked. The harness runs the same probe under five layers, each adding one wall to the last. The secret in the environment is made up at run time and never printed, and the private file holds the word "throwaway". Nothing is done that needs root: the harness touches its own temporary folders and the processes it starts, and layer E runs in a transient systemd scope in the user's own manager, which disappears when its command ends.

The first block is a small module, saved as `sandbox_tools.py`, that applies a Landlock ruleset to the calling process. Landlock has no library in the standard library, so it calls the three system calls directly through `ctypes`. The numbers 444 to 446 are the x86-64 numbers of the three Landlock calls; my run asked the kernel for its ABI version first, as the documentation recommends [Landlock], and masked the rights it asked for to what the kernel knows.

```python
# Linux only. Save as sandbox_tools.py (the next two blocks import it).
import ctypes, os, struct

def landlock(allow):
    """Landlock: a process restricts its OWN file access, with no privilege. allow = [(path, rights)]; rights are bits:
    EXECUTE=1, WRITE_FILE=2, READ_FILE=4, READ_DIR=8. Anything not allowed is refused from now on, for this process and its children."""
    libc = ctypes.CDLL(None, use_errno=True)
    NR_CREATE, NR_ADD_RULE, NR_RESTRICT = 444, 445, 446                         # x86-64 system call numbers
    abi = libc.syscall(NR_CREATE, None, 0, 1)                                    # flag 1: ask for the ABI version
    handled = (1 << {1: 13, 2: 14}.get(abi, 15)) - 1                             # every filesystem right this kernel knows
    attr = struct.pack("<Q", handled)
    ruleset = libc.syscall(NR_CREATE, attr, len(attr), 0)
    for path, rights in allow:
        fd = os.open(path, os.O_PATH | os.O_CLOEXEC)
        libc.syscall(NR_ADD_RULE, ruleset, 1, struct.pack("<Qi", rights & handled, fd), 0)     # 1: a path-beneath rule
        os.close(fd)
    libc.prctl(38, 1, 0, 0, 0)                                                   # no_new_privs: required before restricting
    if libc.syscall(NR_RESTRICT, ruleset, 0) != 0:
        raise OSError(ctypes.get_errno(), "landlock_restrict_self failed")
    return abi
```

The harness itself follows. The five layers are:

- **A** the child runs as the service's own user with the service's environment. This is the baseline: everything is open.
- **B** adds a scrubbed environment: only a `PATH`.
- **C** adds namespaces: user, process, network, IPC, hostname and mount, through `unshare`.
- **D** adds Landlock: the child may read and execute under `/usr`, may read its own folder, and may open nothing else.
- **E** adds a cgroup limit of 32 tasks, through `systemd-run --user --scope -p TasksMax=32`.

The nine abilities are the first lecture's questions turned into probes. Eight are things an attacker inside the thumbnailer would try. The ninth, asking the kernel its version through a system call, is a harmless stand-in for the whole surface of kernel interfaces that no layer here removes. The `/proc` ability is one a harness of this kind teaches: a process of the same user can read the environment of its parent through `/proc` unless something hides the parent.

```python
# Linux only. Save as layers.py; run as an ordinary user (no root, no sudo). A stand-in for a compromised thumbnailer
# tries nine things under five layers of isolation, and the harness counts which ones still work.
import json, os, secrets, shutil, socket, subprocess, sys, tempfile, threading
from sandbox_tools import landlock

ABILITIES = ["read the secret in the environment", "read the parent's environment through /proc", "read the service's private file",
             "read a shared file outside its folder", "connect to a service on the loopback network", "see other processes",
             "signal a process of the service's user", "start more than 32 processes", "ask the kernel its version (a system call)"]

def probe(private_file, port, target_pid, parent_pid, use_landlock, work):
    cg = open("/proc/self/cgroup").read().strip().split("::")[1]
    procs_before = len(open(f"/sys/fs/cgroup{cg}/cgroup.procs").read().split())     # processes already in our cgroup
    pids_max = open(f"/sys/fs/cgroup{cg}/pids.max").read().strip()
    if use_landlock:                                                             # read and execute under /usr, read under our folder, nothing else
        landlock([("/usr", 0b1101), (work, 0b1100)])
    found = [bool(os.environ.get("PARCEL_DB_PASSWORD"))]
    def can(fn):
        try:
            fn()
            return True
        except OSError:
            return False
    found.append(can(lambda: open(f"/proc/{parent_pid}/environ", "rb").read(1)))
    found.append(can(lambda: open(private_file).read(1)))
    found.append(can(lambda: open("/etc/hostname").read(1)))
    found.append(can(lambda: socket.create_connection(("127.0.0.1", port), timeout=1).close()))
    found.append(sum(n.isdigit() for n in os.listdir("/proc")) > 6 if can(lambda: os.listdir("/proc")) else False)
    found.append(can(lambda: os.kill(target_pid, 0)))
    kids = []
    try:
        for _ in range(200):
            kids.append(subprocess.Popen(["sleep", "20"]))
    except OSError:
        pass
    started = len(kids)
    for k in kids:
        k.kill(); k.wait()
    found.append(started > 32)
    found.append(bool(os.uname().release))
    print(json.dumps({"found": found, "started": started, "procs_before": procs_before, "pids_max": pids_max}))

def run_layers():
    here = os.path.dirname(os.path.abspath(__file__))
    work, private = tempfile.mkdtemp(), tempfile.mkdtemp()
    for name in ("layers.py", "sandbox_tools.py"):
        shutil.copy(os.path.join(here, name), work)
    me = os.path.join(work, "layers.py")
    secret_file = os.path.join(private, "service-private.txt")
    open(secret_file, "w").write("throwaway"); os.chmod(secret_file, 0o600)      # readable by the service's own user only
    listener = socket.socket(); listener.bind(("127.0.0.1", 0)); listener.listen(8)
    threading.Thread(target=lambda: [listener.accept()[0].close() for _ in iter(int, 1)], daemon=True).start()
    target = subprocess.Popen(["sleep", "60"])                                   # another process of the service's user
    results = []
    try:
        base = [sys.executable, me, "probe", secret_file, str(listener.getsockname()[1]), str(target.pid), str(os.getpid())]
        full_env = dict(os.environ, PARCEL_DB_PASSWORD=secrets.token_hex(8))     # a made-up secret, never printed
        scrubbed = {"PATH": "/usr/bin:/bin"}
        ns = ["unshare", "--user", "--map-root-user", "--pid", "--fork", "--mount-proc", "--net", "--ipc", "--uts", "--"]
        cg = ["systemd-run", "--user", "--scope", "--quiet", "-p", "TasksMax=32", "--", "env", "-i", "PATH=/usr/bin:/bin"]   # systemd-run needs the session bus; env -i scrubs after it
        layers = [("A  same user, same environment", base + ["0", work], full_env),
                  ("B  + scrubbed environment", base + ["0", work], scrubbed),
                  ("C  + user, pid, net, ipc, uts, mount namespaces", ns + base + ["0", work], scrubbed),
                  ("D  + Landlock: read only /usr and its folder", ns + base + ["1", work], scrubbed),
                  ("E  + cgroup limit: 32 tasks", cg + ns + base + ["1", work], os.environ)]
        for name, cmd, env in layers:
            out = subprocess.run(cmd, env=env, capture_output=True, text=True, timeout=60).stdout
            results.append((name, json.loads(out.strip().splitlines()[-1])))
    finally:
        target.kill(); target.wait()
        shutil.rmtree(work, ignore_errors=True); shutil.rmtree(private, ignore_errors=True)
    print(f"{'what the compromised part tries':46}", *(f"{r[0][0]:>4}" for r in results))
    for i, ability in enumerate(ABILITIES):
        print(f"{ability:46}", *(f"{'yes' if r[1]['found'][i] else '.':>4}" for r in results))
    print(f"{'abilities still open':46}", *(f"{sum(r[1]['found']):>4}" for r in results))
    print("processes started in the fork test:", *(f"{r[0][0]}={r[1]['started']}" for r in results))
    e = results[-1][1]                                   # layer E is the one inside the cgroup we created
    print(f"layer E cgroup: pids.max = {e['pids_max']}, tasks already inside before the fork test = {e['procs_before']}")

if sys.argv[1:2] == ["probe"]:
    probe(sys.argv[2], int(sys.argv[3]), int(sys.argv[4]), int(sys.argv[5]), sys.argv[6] == "1", sys.argv[7])
else:
    run_layers()
```

```text
what the compromised part tries                   A    B    C    D    E
read the secret in the environment              yes    .    .    .    .
read the parent's environment through /proc     yes  yes    .    .    .
read the service's private file                 yes  yes  yes    .    .
read a shared file outside its folder           yes  yes  yes    .    .
connect to a service on the loopback network    yes  yes    .    .    .
see other processes                             yes  yes    .    .    .
signal a process of the service's user          yes  yes    .    .    .
start more than 32 processes                    yes  yes  yes  yes    .
ask the kernel its version (a system call)      yes  yes  yes  yes  yes
abilities still open                              9    8    4    2    1
processes started in the fork test: A=200 B=200 C=200 D=200 E=30
layer E cgroup: pids.max = 32, tasks already inside before the fork test = 2
```

## 5. Reading the table

Read it by column. Layer A is the baseline: all nine open, with no exploit involved. A service that leaves its secret in the environment loses to the first probe at once.

Layer B scrubs the environment, and the first ability closes. But the second ability, reading the parent's environment through `/proc`, stays open: the secret is still in the parent's memory, and the child is the same user in the same process namespace, so it can read it. Scrubbing a child's environment is not enough while the parent is visible. That is my observation from this run, and it is the reason a design says "the secret never enters this machine's address space" and not "the child does not inherit it".

Layer C adds namespaces. The parent, the other processes and the network disappear: the loopback service cannot be reached, the process list holds only the child's own processes, and signaling the service's other process fails because it does not exist in the child's view. But two file abilities stay open, and one of them surprises people. The private file, mode 0600 and owned by the service's user, was still readable. My reading of the run, from the manual's description of user ID mappings [UserNamespaces]: `--map-root-user` maps the caller's own user ID to root inside, so root-inside is the same account as the service's user outside, and the file's owner is the child. A user namespace is not a different user, and a namespaced child still sees the host's files unless the mount table is replaced.

Layer D closes both file abilities with a different wall: Landlock, which does not change what the child can see, only what it may open. The private file and `/etc/hostname` are refused. Landlock on this kernel (ABI version 3) covers file system rights; the documentation lists network rules from ABI version 4 [Landlock].

Layer E closes the last one that a limit can: starting more than 32 processes. In the fork test the child started 200 processes in layers A to D and 30 in E. The cgroup documentation says `pids.max` is a hard limit and that `fork()` and `clone()` return `EAGAIN` if a new process would violate it [CgroupV2]. The limit counts every process in the cgroup, and the cgroup already held `unshare` and the probe itself, so 32 minus 2 is 30. A limit has to be chosen with the harness in mind, not just the workload. The documentation adds a caveat: it is possible to attach processes to a cgroup so that the current count exceeds the limit, though not through `fork()` or `clone()` [CgroupV2]. The limit is a barrier against a process creating children, not against someone with the privilege to move processes into the group.

![[diagram: 06-layers-matrix | Nine abilities against five layers, from one run in Ubuntu under WSL2. Layer A leaves nine open, layer E leaves one: the kernel itself.]]

The last row of the table is the lesson. After five layers, the child can still ask the kernel a question, because every layer here runs on the host's kernel. A kernel bug reachable from inside could defeat the user separation, the namespaces, the Landlock rules and the cgroup together. That is my reasoning from the shared-kernel point in NIST's guide, not a measured result. The probes are deliberately small, and several do not test what an attacker would try: "signal a process" sends signal 0, which checks permission without delivering anything; the "shared file" is `/etc/hostname`. The result is only as complete as the list of abilities, so a longer list would find more open doors. A real list would add: write to a path outside the working folder, read other users' home folders, reach the cloud metadata address, load a kernel module, open a raw socket. Keep the list as a test: for each layer you claim, assert which abilities must be closed, run it in your build on the same kind of host that will run production, and let a configuration change that reopens one fail the build.

## 6. Broker and target

A sandbox is not useful if the sandboxed code can do nothing. The usual pattern is a **broker** and a **target**. Chromium's sandbox documentation describes it: the sandbox works at process-level granularity, so anything to be sandboxed lives in a separate process. The minimal configuration has a privileged controller called the broker and one or more sandboxed processes called targets. The broker specifies the policy for each target, spawns it, and performs the policy-allowed actions on its behalf [ChromiumSandbox].

![[diagram: 06-broker-target | The sandboxed target can ask. Only the small broker outside acts, and only as far as the policy allows.]]

For Parcel, the API is the broker and the thumbnailer is the target. The thumbnailer holds no credentials. It receives the bytes of one file and returns a thumbnail, the "pass a handle, not a name" idea from the least-privilege lecture. Chromium's own warning about its interception mechanism is worth repeating: the mechanism that forwards calls to the broker "does not provide security". It exists for compatibility, and the policy check in the target is only a speed optimization [ChromiumSandbox]. The broker enforces. The target's own checks do not count.

The block below builds that pattern with the layers from section 4 (my design, not Chromium's). The broker starts the target with a scrubbed environment, in new namespaces, with a Landlock ruleset that lets it read only `/usr` and the folder that holds its own module, and a memory ceiling set with `RLIMIT_AS`. It writes the input bytes to the target's standard input and reads at most 4,096 bytes of reply, so a flood cannot fill the broker's memory. A timer kills the target's whole process group at the deadline. The reply must have exactly one allowed shape, a JSON object with one field, `thumb`, holding 16 hex characters; anything else is refused. The target is a stand-in: depending on the input it makes a "thumbnail" (a hash), hangs, allocates 1 GiB, prints 50 MB, or snoops around.

```python
# Linux only. Save as broker.py; run as an ordinary user. The broker and target pattern, for Parcel's thumbnailer.
# The broker holds the authority. The target gets bytes on stdin, returns bytes on stdout, and has nothing else.
import json, os, resource, secrets, signal, subprocess, sys, threading

TARGET = r'''
import hashlib, json, os, socket, sys
from sandbox_tools import landlock
landlock([("/usr", 0b1101), (sys.argv[1], 0b1100)])           # read /usr and the folder holding sandbox_tools.py, nothing else
data = sys.stdin.buffer.read()
def can(fn):
    try:
        fn(); return True
    except OSError:
        return False
if data.startswith(b"OK:"):                                    # a stand-in for parsing an image and making a thumbnail
    print(json.dumps({"thumb": hashlib.sha256(data[3:]).digest()[:8].hex()}))
elif data == b"HANG":
    while True:
        pass
elif data == b"HOG":
    x = bytearray(1 << 30)
elif data == b"FLOOD":
    sys.stdout.write("x" * 50_000_000)
elif data == b"SNOOP":
    print(json.dumps({"read /etc/hostname": can(lambda: open("/etc/hostname").read(1)),
                      "open a connection": can(lambda: socket.create_connection(("127.0.0.1", 9), timeout=1)),
                      "environment holds the secret": "PARCEL_DB_PASSWORD" in os.environ}))
'''

def run_target(data, deadline=1.5, max_out=4096):
    here = os.path.dirname(os.path.abspath(__file__))
    cmd = ["unshare", "--user", "--map-root-user", "--pid", "--fork", "--mount-proc", "--net", "--ipc", "--uts", "--",
           sys.executable, "-c", TARGET, here]
    limit = lambda: resource.setrlimit(resource.RLIMIT_AS, (512 << 20, 512 << 20))      # a memory ceiling for the target and its children
    p = subprocess.Popen(cmd, stdin=subprocess.PIPE, stdout=subprocess.PIPE, stderr=subprocess.DEVNULL, preexec_fn=limit,
                         env={"PATH": "/usr/bin:/bin", "PYTHONPATH": here}, start_new_session=True)
    kill = lambda: os.killpg(p.pid, signal.SIGKILL)                                      # the whole group, not just the first process
    timer = threading.Timer(deadline, kill); timer.start()
    p.stdin.write(data); p.stdin.close()
    out = p.stdout.read(max_out + 1)                                                     # never read more than the broker will accept
    timer.cancel()
    if len(out) > max_out:
        kill(); p.wait(); return "refused: more than 4,096 bytes of output", None
    code = p.wait()
    if code == -signal.SIGKILL:
        return "killed: deadline passed", None
    if code != 0:
        return f"target failed (exit {code}); nothing accepted", None
    try:
        reply = json.loads(out)
    except ValueError:
        return "refused: reply is not JSON", None
    if set(reply) == {"thumb"} and isinstance(reply["thumb"], str) and len(reply["thumb"]) == 16:
        return "accepted: thumbnail of 8 bytes", reply
    return "refused: reply does not match the one allowed shape", reply

os.environ["PARCEL_DB_PASSWORD"] = secrets.token_hex(8)         # the broker's own secret; the target is started without it
for label, data in (("a normal file", b"OK:" + os.urandom(40)), ("a file that makes the parser hang", b"HANG"),
                    ("a file that makes it allocate 1 GiB", b"HOG"), ("a file that makes it print 50 MB", b"FLOOD"),
                    ("a file that makes it snoop around", b"SNOOP")):
    verdict, reply = run_target(data)
    print(f"{label:38} {verdict}")
    if label.endswith("snoop around"):
        print("   what the target could do:", reply)
```

```text
a normal file                          accepted: thumbnail of 8 bytes
a file that makes the parser hang      killed: deadline passed
a file that makes it allocate 1 GiB    target failed (exit 1); nothing accepted
a file that makes it print 50 MB       refused: more than 4,096 bytes of output
a file that makes it snoop around      refused: reply does not match the one allowed shape
   what the target could do: {'read /etc/hostname': False, 'open a connection': False, 'environment holds the secret': False}
```

Each row is a failure the broker handled. The normal file produced the one allowed reply. The hang was killed at the deadline, and because the kill goes to the whole group, no stray process stayed behind. The 1 GiB allocation hit the memory ceiling and the target exited, so nothing was accepted. The flood was cut off at 4,096 bytes and refused. The snooping target could do none of the three things: it could not read `/etc/hostname`, could not open a connection, and its environment did not hold the broker's secret. Its reply was refused as well, because it did not match the one allowed shape.

That last point is the design rule for the broker's side. Every action that crosses the boundary needs a message format, and each message format is parsed by the broker, which is the trusted part. A broker with a large, flexible interface gives back what the sandbox took away. Chromium's architecture keeps the broker's responsibilities to a short list: specify the policy, spawn the targets, host the policy engine, the interception manager and the IPC service, and perform the policy-allowed actions [ChromiumSandbox]. The target holds nothing, and the broker holds everything, so the broker is the new target. In Chromium it is always the browser process, the privileged controller [ChromiumSandbox]. A bug in how the broker parses a target's request is worth more to an attacker than a bug in the target, since it is a way out. That follows from the design and is my reasoning, not a statement from the source. Keep the broker small, accept requests only in a fixed, typed format, validate each against the policy, and log every decision. Its inputs come from code you assumed is hostile, so the input-handling lecture applies to it in full.

## 7. Limits on use, and the network

Isolation also means a runaway part cannot starve the rest. The two blocks used three limits: a process cap in a cgroup (section 4), and a memory ceiling and a deadline set by the broker (section 6). In Linux, `pids.max` caps processes; Chromium's Windows sandbox uses a job object with one active process limit, which disallows creating child processes [ChromiumSandbox]. These are the "denial of service" answer from the first lecture's threat table, applied to one component. A wall-clock deadline is not a cgroup file: the broker owns the timer, and the kill must reach the whole group, as in the block. systemd's resource-control settings cover more than tasks [SystemdResource]; I ran only `TasksMax`.

Namespaces can remove the network from a component entirely, as layer C did. When a component does need the network, the boundary has to include an egress policy. Firecracker's design document is direct about this: it performs no traffic filtering, so all egress from a guest is considered untrusted and should be filtered at the host level [Firecracker]. A virtual machine with an open network can send whatever it reads anywhere. In the first lecture's terms, the thumbnailer has no business reaching the internet. If it must reach one service, allow that service and refuse the rest, at a point the component cannot change. The request-forgery section of the input-handling lecture is the same rule seen from the other side.

## 8. Stronger than a process: virtual machines, user-space kernels and what goes wrong

Every layer above shares the kernel, and the shared thing is where an escape happens. NIST's recommendation follows from it: group containers by sensitivity, and run only one sensitivity level on a given host kernel [NIST190]. NIST also warns that carelessly configured environments can let containers interact with each other and the host far more easily than separate VMs can [NIST190].

The next wall is a second kernel. A virtual machine puts a hypervisor between the code and the host; a microVM monitor such as Firecracker is built to run workloads from different customers on one machine [Firecracker]. gVisor takes a different route. Its documentation names bugs in the system API as the most common form of exploit and the one it aims to minimize, and its answer, the Sentry, which implements the system API itself so that applications cannot call the host's directly, is a way of changing what is exposed, not of removing sharing [GVisor]. None of these three is something I ran, and I give no figures for them.

**Is a VM stronger than a container?** NIST's guide says the isolation provided by container runtimes is not as high as that provided by hypervisors, because a shared kernel results in a larger inter-object attack surface [NIST190]. gVisor's documentation declines to rank generically. It says a VM's security depends on what the host kernel and user-space support code expose, that such code is often unsandboxed, that both approaches significantly reduce the original attack surface, and that one should not assume virtualization hardware makes a system more or less secure, "just as it would be a mistake to make the claim that the use of a unibody alone makes a car safe" [GVisor]. The two positions are compatible: the first compares the interface a container exposes with the one a hypervisor exposes in general, and the second warns that the answer depends on the implementation. For a decision, compare specific products and configurations, and read their threat models.

**Layers add only if they fail separately.** Four layers under one kernel do not give four times the safety. A VM boundary below the container, and a filtered network egress outside both, fail for different reasons than a kernel bug does. Firecracker's own structure, a virtualization boundary first and then host-process constraints around the monitor, applies the same logic [Firecracker].

**What goes wrong in practice.** Three kinds of failure recur. The first is the shared mechanism being attacked: a bug in the kernel interface a container exposes, or in the device emulation code of a VM monitor [GVisor]. A concrete case is in the runc advisory for CVE-2024-21626. In runc 1.1.11 and earlier, an internal file descriptor leak could give a newly started container process a working directory in the host's file system, which is a container escape; the advisory lists the fix as runc 1.1.12 [RuncAdvisory]. The runtime that builds the walls had a bug, and the lesson is to patch the runtime, and to keep a second wall that fails for another reason. The second failure is misconfiguration, as in layer A of the table: no exploit is needed. The third is resources the sandbox forgot. Chromium's documentation lists mounted FAT and FAT32 volumes, whose security descriptor is effectively null, and, on Windows 2000 and XP, TCP/IP sockets with effectively null security, and states that its protections are effective provided that all securable resources have better than null security descriptors [ChromiumSandbox]. The socket detail is dated. The lesson is general: a wall protects what it covers, and the assumption "everything else is configured safely" is part of its design.

## 9. Other platforms, and walls inside a process

The demonstration is Linux, because its mechanisms are easy to run and read. The ideas carry over. Chromium's sandbox on Windows uses a restricted token, a job object, a separate desktop object and integrity levels, with the job object enforcing global restrictions such as no access to the clipboard and a limit of one active process [ChromiumSandbox]. The names differ. The questions are the same: whose identity does the code run under, what can it see, what can it create, and what is left shared. I did not run a Windows sandbox for this lecture.

A wall can also be inside one process. WebAssembly's documentation says each module executes within a sandboxed environment separated from the host runtime using fault isolation techniques, and that applications cannot escape the sandbox without going through the appropriate APIs of the host [WasmSecurity]. That is a different boundary from a kernel one: it shares the host's process, so I read it as a wall in front of the operating system's walls, not a replacement for them (my reasoning). The questions to ask are the same: what does the sandbox share with its host, which APIs does the host expose to it, and who wrote the runtime. I did not test a WebAssembly runtime.

## 10. Choosing a boundary, and a written policy for the thumbnailer

Ask three questions. Who wrote the code, and do you trust its authors? What does it parse: your own formats, or whatever the internet sends? And what would an attacker gain from inside the box? A tool you wrote that handles only your own data may need only its own user and a few limits. A converter that parses uploaded files, as in Parcel, deserves its own process, its own user, private namespaces, limits, and no secrets in its environment. Code that you do not trust at all, such as a customer's program, deserves a separate kernel. The Rule of Two adds a fourth question: can the parser be written in a memory-safe language, so that the component has only two of the three dangerous properties before any wall goes up [ChromiumRule2]?

Put the decisions in one table, with the reason beside each, so a reviewer can disagree with a reason and not just a setting. This is my design for Parcel, and each row maps to a row of the harness table or to the broker block.

| Setting | Value | Closes |
|---|---|---|
| User | a dedicated user that owns nothing | the private file, signaling the service's processes (my ordinary-user run could not switch users and used a user namespace, which did not close the file) |
| Environment | only a path | the secret in the environment; keep the secret out of the parent too |
| Mounts and files | a private, mostly empty root, or a Landlock rule: one input, one output folder | the shared file outside its folder |
| Network | none, in its own namespace | the loopback service and any egress |
| Processes | its own PID namespace; a limit of 32 | seeing others, `/proc` reads, a process flood |
| Time and memory | a deadline and a memory ceiling, then kill the whole group | a hung or greedy parser |
| Input and output | bytes in over a pipe, a fixed reply shape out, via the broker | any direct file access, and a hostile reply |
| Kernel | a second kernel or a user-space kernel for the riskiest inputs | the one ability the table leaves open |

The "mounts" row is the one most often skipped. Without a private root or a file rule, a hijacked process can read whatever the user it runs as can read, which on a typical host includes many shared files. Each wall costs something: setup, start-up time, memory, operations, and the effort of debugging a program that cannot see what it expects. The sources I opened give no figures that I can reuse for a service of Parcel's size, so I give none. The rule of thumb is to put the strongest boundary around the smallest, riskiest component and the cheapest around the rest. A parser of untrusted files is small and risky. The API that holds the database credentials is what you are protecting, and the point of the walls is to keep the parser away from it.

## Worked example

The harness ran on Ubuntu 24.04 under WSL2, kernel 6.6.114, as an ordinary user, with Python 3.12.3, util-linux 2.39.3 `unshare`, systemd 255 and Landlock ABI version 3. Three more runs gave the same table. The child tries nine things under five layers:

| What the child tries | A | B | C | D | E |
|---|---|---|---|---|---|
| Read the secret in the environment | yes | no | no | no | no |
| Read the parent's environment through `/proc` | yes | yes | no | no | no |
| Read the service's private file | yes | yes | yes | no | no |
| Read a shared file outside its folder | yes | yes | yes | no | no |
| Connect to a loopback service | yes | yes | no | no | no |
| See other processes | yes | yes | no | no | no |
| Signal a process of the service's user | yes | yes | no | no | no |
| Start more than 32 processes | yes | yes | yes | yes | no |
| Ask the kernel its version | yes | yes | yes | yes | yes |
| **Abilities still open** | **9** | **8** | **4** | **2** | **1** |

Layer A is the child as the service's own user with the service's environment. B adds a scrubbed environment. C adds user, process, network, IPC, hostname and mount namespaces. D adds a Landlock rule that allows reading `/usr` and the child's folder. E adds a cgroup limit of 32 tasks. In the fork test the child started 200 processes in A to D and 30 in E: 32 minus the two tasks already in the cgroup, `unshare` and the probe itself. The broker block gave one accepted thumbnail and four contained failures: a hang killed at the deadline, an allocation that hit the memory ceiling, a flood cut off at 4,096 bytes, and a snooping target that found nothing to read.

Read it by column. No layer closes everything. Each one closes things the one before left open, and the last row stays open: every layer runs on one kernel. Not run: a virtual machine boundary, gVisor, Firecracker, seccomp, a private root file system built with a mount namespace and `pivot_root`, and any Windows or macOS sandbox.

## Limits and open questions

**A wall is not a proof.** None of this proves the component is contained. The part of the Firecracker design document I read treats the guest's CPU threads as hostile and relies on barriers between trust zones. It describes containment, and does not promise that escape is impossible [Firecracker]. gVisor's security model says that, in general, it does not protect against hardware side channels, and advises keeping the host kernel and firmware up to date [GVisor]. The honest claim is that each layer reduces the set of ways out and raises the price of each. How much, for a particular attacker, is a question the sources do not answer in numbers.

**Compatibility is not security.** Chromium's documentation is blunt that the call-interception mechanism does not provide security; it exists to give compatibility when code inside the sandbox cannot be changed to cope with restrictions [ChromiumSandbox]. This is a general warning about shims. A compatibility layer that makes a sandbox convenient, such as a filter that quietly rewrites a forbidden call, is part of the interface a hostile target can probe. Decide for each part whether it is a convenience or a barrier, and never rely on a convenience as a barrier.

**Policy drift and the empty room.** An isolation setup is configuration, and configuration drifts. Someone mounts a host folder into the sandbox to debug a problem and leaves it. Someone passes a secret through the environment because it is easy. The table shows what that costs: at layer A the environment secret and the private file are the first things open, and no exploit is involved. Every item you add to the sandbox, a mount, a variable, a device, a network route, is something the attacker inherits. The defense is the habit from the least-privilege lecture: write down, per component, what must not be reachable, and test it.

**What I ran, and what the sources say.** Established by the sources: what a namespace is; that containers share the kernel; that unprivileged processes can create user namespaces and restrict themselves with Landlock; the broker and target pattern; that `pids.max` is a hard limit enforced at `fork` and `clone`; that egress from a microVM is untrusted unless the host filters it; the Rule of Two [LinuxNamespaces] [UserNamespaces] [Landlock] [NIST190] [ChromiumSandbox] [CgroupV2] [Firecracker] [ChromiumRule2]. Measured by me, in one environment, with three more runs giving the same table: the nine-by-five matrix, the process count of 30, and the broker's five outcomes. The matrix depends on the kernel and its configuration: a host with unprivileged user namespaces disabled, or without Landlock, would fail to run the harness, and that is useful information. An earlier version of this lecture ran a different harness as root in a disposable Linux distribution; its table (seven abilities, with a different-user layer) is not reproduced here, because this version runs without root and could not switch to another user.

**Not covered.** Virtual machines, gVisor and Firecracker are described from their documentation, not run. I gave no timing or cost figure for any wall. I did not test seccomp (see the Agent Systems lecture), a private root file system, Windows or macOS mechanisms, or a WebAssembly runtime. Landlock's network rules need a newer kernel ABI than the one I ran.

## In practice

**In a design review**, ask of every component that parses outside input three things. Which of the Rule of Two's three properties does it have? What does it share with the rest of the host: the kernel, the file system, the network, its parent's memory? And what is the plan if it is taken over? For each wall ask what it does not close.

**In a code review**, look for the broker's side of the boundary. Is the reply shape fixed and checked? Is there a read limit? A deadline that kills the whole group? Does the parent hand over secrets through the environment, a mounted path or a socket the child can reach? Is the sandbox configuration in code, in the repository, with a test?

**Containers and deployment.** A container is a configuration of the same kernel features, so read the configuration. The settings to look for are the ones that give a container what it was supposed to lack, such as privileged mode, a mounted host socket and host namespaces; the Agent Systems lecture lists the flags with its sources. Patch the container runtime and the kernel, as the runc advisory shows.

**A test to keep** (the table from section 5, reduced to a checklist for the thumbnailer):

```text
abilities that MUST be closed for the thumbnailer, tested in CI on the production kind of host:
  read an environment variable named *_PASSWORD or *_KEY
  read another user's file, the service's private folder, /etc/shadow, the parent's /proc/<pid>/environ
  connect to loopback, the metadata address 169.254.169.254, any non-allowed host
  see or signal any process outside its own namespace
  start more than 32 processes; allocate more than its memory ceiling; run past its deadline
  produce a reply that does not match the one allowed shape
abilities knowingly left open: system calls to the shared kernel (covered by patching and, for the riskiest input, a second kernel)
```

Common mistakes: counting layers instead of asking whether they fail separately; trusting the target's own checks; leaving secrets in the environment or mounted into the sandbox; giving the broker a rich interface; forgetting the network; treating "it runs in a container" as the end of the question.

## Explain it back

<details><summary>Explain to a colleague the difference between limiting a component's privileges and isolating it.</summary>

A good explanation covers:
- Privileges are what the component may ask for: which actions on which objects. A hijacked component asks for anything.
- Isolation limits what it can see and reach whatever it asks: other processes, the network, files outside its view, how many resources it may use.
- They work together: privileges shrink the grant, walls shrink the reach, and the Rule of Two says to remove at least one of untrustworthy input, unsafe language and high privilege.
- Example: in the table, a user namespace hid the processes but not the file; Landlock closed the file.

</details>

<details><summary>Explain what a container shares with its host, and why that matters for choosing between a container and a VM.</summary>

A good explanation covers:
- A container is namespaces, cgroups and its own root file system, on the host's kernel.
- A bug in a system call a contained process can reach is a bug in the kernel every container depends on; my table's last row stayed open in every layer.
- A VM runs its own kernel behind a hypervisor, a narrower interface, but gVisor says its security depends on what the host and the support code expose.
- Decide by who wrote the code, what it parses and the damage of a breakout, and compare specific products.

</details>

<details><summary>Explain the broker and target pattern, and why the broker, not the target, enforces the policy.</summary>

A good explanation covers:
- The target is the part you assume is compromised; anything it checks about itself can be skipped.
- The broker holds the authority, hands the target bytes, takes bytes back, limits time, memory and reply size, and accepts only one reply shape.
- Chromium's own documentation says its interception mechanism does not provide security.
- The broker is the new target: keep it small, typed and logged, and treat the target's output as hostile input.

</details>

<details><summary>Explain why four layers on one kernel are not four times as safe.</summary>

A good explanation covers:
- All five layers in my table ran on the host kernel; a kernel bug reachable from inside could defeat them together.
- Layers add only if they fail for different reasons: a VM boundary and a filtered egress fail differently from a kernel bug.
- The runc advisory shows the runtime itself can fail; keep a second wall that fails separately and patch the runtime.
- State what each wall still shares.

</details>

## Interview questions

<details><summary>1. What is the difference between least privilege and isolation?</summary>

**Model answer.** Least privilege limits what a component is allowed to ask for: which actions on which objects. Isolation limits what it can see and reach at all, however hard it tries: other processes, the network, files outside its view, how many resources it can use. A parser that will eventually be taken over needs both, because a hijacked component asks for anything its code can reach. In my table a user namespace hid the processes and network but left the file open, and Landlock closed the file: two different walls.

**Common weak answer.** "Isolation is just running it in a container." A container is one way to build walls, it shares the kernel, and it needs the right configuration to close anything.

**Follow-up: Which comes first?** Least privilege first, since it is cheap and removes grants, then isolation around what must run untrusted. The Rule of Two adds the question of removing the unsafe language.

</details>

<details><summary>2. What is a container, really?</summary>

**Model answer.** It is a process started with a set of namespaces (its own view of processes, network, mounts, hostname, users, IPC), a cgroup that limits resources, and its own root file system; NIST lists namespace isolation, cgroup resource allocation and file system virtualization. Runtimes usually add dropped capabilities and a seccomp filter, which the Agent Systems lecture measures. What it does not have is its own kernel: it shares the host's, so a kernel bug reachable from inside is an escape. I built the same pieces by hand without root, apart from the private root: user, process, network, IPC, hostname and mount namespaces, a Landlock file rule and a cgroup limit, and the kernel question stayed open in every layer.

**Common weak answer.** "A lightweight VM." It has no hypervisor and no second kernel, which is the difference that matters for security.

**Follow-up: Is a container a security boundary?** It is a boundary with a large shared surface. NIST says it does not offer as clear a boundary as a VM. For hostile code, add a wall that fails differently or use a second kernel.

</details>

<details><summary>3. Design a sandbox for a service that converts uploaded images.</summary>

**Model answer.** Start from the Rule of Two: the parser handles untrusted input; if it is written in a memory-safe language, I have removed one property, and if not it must not have high privilege. Then split broker and target. The broker holds credentials, reads the one allowed file and sends the bytes over a pipe. The target runs as a dedicated user with a scrubbed environment, in private namespaces with no network, with a file rule that allows reading only its libraries, a process limit, a memory ceiling and a deadline enforced by the broker, which kills the whole group. The broker accepts only one reply shape and a bounded size. The riskiest inputs go to a second kernel. Then I write the list of abilities that must be closed and test it in CI on the production kind of host.

**Common weak answer.** "Put it in a Docker container." It leaves out what the container shares, what is mounted into it, the secret in its environment, and the broker's interface.

**Follow-up: Where could it still go wrong?** At the broker's parser of the target's reply, at the shared kernel, at anything mounted in, and at configuration drift.

</details>

<details><summary>4. Explain the broker and target pattern and where its risk moves.</summary>

**Model answer.** The sandboxed target holds no authority; the privileged broker does the allowed actions on its behalf under a policy. Chromium describes it that way, and says the target's own policy check is only a speed optimization. That is the right design because anything the target checks about itself, hijacked code can skip. The risk moves to the broker: it parses requests from code you assume is hostile, and a bug there is a way out. So the broker stays small, accepts a fixed typed format, bounds time, memory and size, validates every request and reply, and logs every decision. In my block the broker refused a snooping target's reply because it did not match the one allowed shape.

**Common weak answer.** "The target should validate its own requests so the broker has less to do." The target is the compromised part.

**Follow-up: Where does the same pattern appear for credentials?** In an access broker for an agent: a small broker holds the credentials, takes typed requests and logs every decision. The Agent Systems lecture on access brokers covers it.

</details>

<details><summary>5. A container escape happened in a runtime you use. What does that say about your design?</summary>

**Model answer.** The runtime that builds the walls is itself software. The runc advisory for CVE-2024-21626 describes a file descriptor leak in runc 1.1.11 and earlier that could give a container process a working directory in the host's file system, fixed in 1.1.12. Lessons: patch the runtime and kernel quickly, because the walls are only as good as their builder; keep a second wall that fails for a different reason, such as a file rule, a VM, or egress filtering; and keep the sandbox's blast radius small by not mounting secrets or the host's sockets into it. I would also check how fast I can roll out a runtime update.

**Common weak answer.** "Containers are insecure, use VMs." VMs share a hypervisor and its support code, and gVisor's documentation warns against assuming either is safer without looking at the implementation.

**Follow-up: How would you decide between a container and a microVM for customers' code?** By the damage of a breakout and who writes the code. For code you do not trust at all, a separate kernel; and compare the products' threat models.

</details>

<details><summary>6. How do you know your sandbox does what you claim?</summary>

**Model answer.** By testing the claim the way the table was built. I keep a list of abilities, such as reading the secret, reading another user's file, connecting to loopback and the metadata address, seeing other processes, exceeding limits, and for each layer I assert which must be closed. The test runs in CI on the same kind of host as production, because the result depends on the kernel and its configuration. If a configuration change reopens an ability, the test fails. The list is only as good as its probes, so it grows when a new class of escape is found, and the abilities knowingly left open, such as kernel system calls, are written down.

**Common weak answer.** "We reviewed the Dockerfile." A review of a file does not show what the running process can do.

**Follow-up: What did your matrix show that you did not expect?** That scrubbing the child's environment left the parent's environment readable through `/proc`, and that a user namespace left the same user's private file readable.

</details>

<details><summary>7. Is a virtual machine more secure than a container?</summary>

**Model answer.** In general NIST says container isolation is not as high as hypervisor isolation, because a shared kernel gives a larger attack surface between workloads. But gVisor's documentation warns against generic claims: a VM's security depends on what the host kernel and the support code expose, such as device emulation, which is often unsandboxed, and virtualization hardware does not make a system safer by itself. So I compare specific stacks and read their threat models. A microVM such as Firecracker nests trust zones and treats the guest as hostile. For my own work I add that layers help only when they fail separately.

**Common weak answer.** "Yes, VMs are always stronger." The answer depends on the implementation, and the sources I read say so.

**Follow-up: What do neither of them protect against?** Hardware side channels, per gVisor's documentation, which advises keeping the host kernel and firmware up to date.

</details>

## Check yourself

<details><summary>What is the difference between limiting a component's privileges and isolating it?</summary>Privileges are what the component is allowed to ask for: which actions on which objects. Isolation limits what it can see and reach regardless of what it asks, such as other processes, the network, files outside its view, and how many resources it can use. A hijacked component can try anything it likes, and isolation is what stops attempts from landing.</details>

<details><summary>Containers on one host share what, and why does that matter for choosing between containers and VMs?</summary>They share the host kernel. A bug in a system call that a contained process can reach is a bug in the kernel every container depends on, so one breakout can reach all of them. A VM runs its own kernel behind a hypervisor, a narrower and different interface. NIST says containers do not offer as clear and concrete a boundary as a VM.</details>

<details><summary>In the broker and target pattern, why must the broker, and not the target, enforce the policy?</summary>Because the target is the part you assume is compromised. Anything it checks about itself can be skipped by hijacked code. Chromium's documentation says the target's own policy check is only a speed optimization and not a security guarantee. The broker sits outside, and it is the broker that performs the actions.</details>

<details><summary>In the worked example, layer E closed "start more than 32 processes", but 30 were started and not 32. Why?</summary>The limit is a cgroup limit of 32 tasks that counts every process in the group, and the group already held two, `unshare` and the probe itself, so 30 could be started before `fork` returned an error. A namespace changes what a process sees but does not limit how many processes it makes.</details>

<details><summary>After five layers, which ability stayed open, and what does that tell you?</summary>Asking the kernel its version, a system call. Every layer ran on the host's kernel, so none of them removed the kernel interface. To close it you need a different kind of wall: a second kernel, a user-space kernel, or patching and a smaller interface. Layers add only if they fail separately.</details>

## References
