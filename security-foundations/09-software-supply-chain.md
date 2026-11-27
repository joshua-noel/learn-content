---
format: 2
course: security-foundations
order: 9
slug: software-supply-chain
title: The software supply chain and the build pipeline
promise: Trace what runs in production back to who wrote it and who built it, and add the checks that make each step verifiable.
visibility: public
video: false
minutes: 60
objectives:
  - Count the direct and transitive dependencies of a project from a lockfile, and explain what each one adds to the set of parties you trust.
  - Show a changed artifact refused by hash-checking mode, and say what a version pin alone does not stop.
  - Demonstrate dependency confusion and fix it with index configuration, exact pins and hashes, and explain the index-priority trap in uv.
  - Review a CI workflow for the common attack paths, and state what a signature or a provenance statement does and does not prove.
  - Triage a list of advisories with EPSS, a known-exploited catalog and reachability, and record the decisions in an SBOM.
prerequisites: [assets-and-threat-models, least-privilege, cryptography-in-software, input-handling-and-injection]
sources:
  - { id: SLSA, title: "SLSA specification, version 1.2: Build track basics (read 2026-11-26)", url: "https://slsa.dev/spec/v1.2/build-track-basics", used_for: "Build L1 to L3 and what each protects against; the Source Track added in 1.2" }
  - { id: SLSAProv, title: "SLSA specification, version 1.2: Build provenance (read 2026-11-26)", url: "https://slsa.dev/spec/v1.2/build-provenance", used_for: "the provenance predicate type, builder.id and externalParameters; use in-toto statements" }
  - { id: Sigstore, title: "Sigstore overview (docs.sigstore.dev, read 2026-11-26)", url: "https://docs.sigstore.dev/about/overview/", used_for: "ephemeral signing keys and a tamper-resistant public log; described, not run" }
  - { id: SSDF, title: "NIST SP 800-218: Secure Software Development Framework (SSDF) Version 1.1 (read 2026-11-26)", url: "https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-218.pdf", used_for: "PO.5.1 separate and protect each environment; PS.2.1 integrity verification information; PS.3.2 provenance and SBOM; PW.4.1 and PW.4.4 acquired components" }
  - { id: Scorecard, title: "OpenSSF Scorecard (github.com/ossf/scorecard, README read 2026-11-26)", url: "https://github.com/ossf/scorecard", used_for: "automated checks of open source repositories, including Pinned-Dependencies, Token-Permissions and Signed-Releases; not run" }
  - { id: ASVS5, title: "OWASP Application Security Verification Standard 5.0.0 (May 2025), V15 Secure Coding and Architecture", url: "https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x24-V15-Secure-Coding-and-Architecture.md", used_for: "15.1.1 remediation time frames; 15.1.2 inventory such as an SBOM; 15.2.1 components within the time frames; 15.2.4 dependency confusion" }
  - { id: PipSecure, title: "pip documentation: Secure installs (read 2026-11-26)", url: "https://pip.pypa.io/en/stable/topics/secure-installs/", used_for: "hash-checking mode is all or nothing; requirements must be pinned; --only-binary" }
  - { id: PipInstall, title: "pip documentation: pip install, the --extra-index-url warning (read 2026-11-26)", url: "https://pip.pypa.io/en/stable/cli/pip_install/", used_for: "searching extra indexes for private packages is unsafe: dependency confusion" }
  - { id: UvIndexes, title: "uv documentation: Package indexes (read 2026-11-26)", url: "https://docs.astral.sh/uv/concepts/indexes/", used_for: "index priority; the default index has the lowest priority; first-index and unsafe-best-match; the torchtriton attack" }
  - { id: PEP503, title: "PEP 503: Simple Repository API (read 2026-11-26)", url: "https://peps.python.org/pep-0503/", used_for: "project names are compared in normalized form" }
  - { id: GHHardening, title: "GitHub Docs: Security hardening for GitHub Actions (read 2026-11-26, read again for the lockfile text)", url: "https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions", used_for: "script injection and the intermediate environment variable; restricting token permissions; pull_request_target; the workflow lockfile and, as the fallback, pinning to a full-length commit SHA; CODEOWNERS for workflow files; self-hosted runners" }
  - { id: TJAdvisory, title: "GitHub Advisory GHSA-mrrh-fwg8-r2c3: tj-actions/changed-files, CVE-2025-30066 (published 2025-03-15, updated 2025-10-22; read 2026-11-26)", url: "https://github.com/advisories/GHSA-mrrh-fwg8-r2c3", used_for: "tags moved to a malicious commit; secrets printed to workflow logs; patched in 46.0.1" }
  - { id: XZPost, title: "Andres Freund, backdoor in upstream xz/liblzma leading to ssh server compromise (oss-security, 2024-03-29; read 2026-11-26)", url: "https://www.openwall.com/lists/oss-security/2024/03/29/4", used_for: "how the backdoor was found; the part that is only in the release tarballs; CVE-2024-3094" }
  - { id: ReproDate, title: "reproducible-builds.org: SOURCE_DATE_EPOCH (read 2026-11-26)", url: "https://reproducible-builds.org/docs/source-date-epoch/", used_for: "SOURCE_DATE_EPOCH as a standard variable" }
  - { id: ReproDef, title: "reproducible-builds.org: Definitions (read 2026-11-26)", url: "https://reproducible-builds.org/docs/definition/", used_for: "any party can recreate bit-by-bit identical copies" }
  - { id: CycloneDX, title: "CycloneDX specification overview, version 1.7 (cyclonedx.org, read 2026-11-26)", url: "https://cyclonedx.org/specification/overview/", used_for: "current version 1.7; JSON, XML and Protobuf" }
  - { id: SPDX, title: "SPDX specifications (spdx.dev, read 2026-11-26)", url: "https://spdx.dev/use/specifications/", used_for: "SPDX as an international open standard (ISO/IEC 5962:2021); current version 3.0" }
  - { id: CdxPy, title: "cyclonedx-bom 9.0.0 (PyPI, installed and run 2026-11-26)", url: "https://pypi.org/project/cyclonedx-bom/", used_for: "SBOM generator for Python environments; default spec version 1.6, 1.7 selectable; validates its output" }
  - { id: OSV, title: "OSV: the Open Source Vulnerabilities database (api.osv.dev, queried 2026-11-26)", url: "https://google.github.io/osv.dev/data/", used_for: "advisories matched to package versions" }
  - { id: EPSS, title: "FIRST Exploit Prediction Scoring System (EPSS) (read 2026-11-26)", url: "https://www.first.org/epss/", used_for: "a daily 0 to 1 probability that a published CVE is exploited in the wild in the next 30 days" }
  - { id: KEV, title: "CISA Known Exploited Vulnerabilities catalog (JSON feed read 2026-11-26)", url: "https://www.cisa.gov/known-exploited-vulnerabilities-catalog", used_for: "the catalog of vulnerabilities known to be exploited; 1,805 entries on 2026-11-26" }
checked: 2026-11-26
---

## In brief

Think of a restaurant. The cook is careful, but most of what reaches the plate was grown, packed and shipped by other people. Safe food depends on a chain of custody: labels that say where each ingredient came from, seals that show it was not opened, and a kitchen that only accepts deliveries from suppliers it chose. A single swapped crate anywhere along the chain reaches every customer.

Software is built the same way. A small service pulls in a few libraries, those pull in more, and each one was written by someone you have never met, built on a machine you do not control, and delivered through an index and a pipeline that can each be changed by someone. This is the **software supply chain**. The lecture follows one package from its author to Parcel's production server and asks, at each step, who could change it and how we would notice. A **lockfile** names every package and, with hashes, every file. A **hash check** refuses a file that differs from the one you tested. An **index rule** makes sure a name means the package you meant. A **signature** and a **provenance statement** say who built an artifact and from what. An **SBOM** lists what is inside, so that when a flaw is announced you can tell whether you are affected.

Two limits come with all of it. These checks prove that what arrives is what was built, by whom you expect. They do not prove it is good. And every check moves trust somewhere: to the first lockfile, the signing key, the build platform.

Where the analogy breaks: food spoils slowly and visibly, and a crate is inspected once. A software "ingredient" can run code the moment you use it, can be replaced for one customer and not another, and the person who packs the crate may be the attacker.

## 1. What runs is mostly not yours

Parcel's first four dependencies are `requests`, `jinja2`, `urllib3` and `pyyaml`: my example of "Parcel v0.3". One command turns that wish list into a lockfile. The block below writes the list, asks `uv pip compile` (uv 0.11.28) for every package pinned with every file hashed, and reads the "via" comments to say who asked for what. The date limit fixes the answer to the day I ran it.

```python
import collections, hashlib, os, pathlib, re, shutil, subprocess, sys, tempfile

work = pathlib.Path(tempfile.mkdtemp())                       # everything below happens in this throwaway folder
(work / "requirements.in").write_text("requests==2.31.0\njinja2==3.1.2\nurllib3==2.0.7\npyyaml==6.0.1\n")   # Parcel v0.3's four direct dependencies (my example)

# One command turns the wish list into a lockfile: every package pinned, every file hashed.
subprocess.run(["uv", "pip", "compile", "requirements.in", "--generate-hashes", "--exclude-newer", "2026-11-26T00:00:00Z",
                "--python-version", "3.12", "-o", "requirements.txt"], cwd=work, capture_output=True, check=True)
lock = (work / "requirements.txt").read_text()
entries = re.findall(r"^([a-z0-9_.-]+)==(\S+) \\\n((?:    --hash=\S+(?: \\)?\n)+)((?:    #.*\n)+)", lock, re.M)
def needed_by(via):                                           # the "# via" comments say who asked for each package
    names = [line.strip().lstrip("#").strip().removeprefix("via ").strip() for line in via.splitlines()]
    return [n for n in names if n and n != "via"]
direct = {n for n, v, h, via in entries if "-r requirements.in" in needed_by(via)}
print(f"direct dependencies: {len(direct)} | pinned packages in the lockfile: {len(entries)} | transitive: {len(entries) - len(direct)}")
for name, version, hashes, via in entries:
    print(f"  {name:19} {version:12} {hashes.count('--hash'):3} hashes   needed by {', '.join(w for w in needed_by(via) if w != '-r requirements.in') or 'us'}")
```

```text
direct dependencies: 4 | pinned packages in the lockfile: 8 | transitive: 4
  certifi             2026.11.20     2 hashes   needed by requests
  charset-normalizer  3.5.3        172 hashes   needed by requests
  idna                3.20           2 hashes   needed by requests
  jinja2              3.1.2          2 hashes   needed by us
  markupsafe          3.0.4        151 hashes   needed by jinja2
  pyyaml              6.0.1         51 hashes   needed by us
  requests            2.31.0         2 hashes   needed by us
  urllib3             2.0.7          2 hashes   needed by requests
```

Four packages became eight. Half of what runs was never named by Parcel. The hash counts show what a hash covers: one hash per distribution file. `jinja2` has two (a wheel and a source archive), and `charset-normalizer` has 172, one for each platform build of the same release. Each of those packages has its own maintainers, its own upload credentials and its own build process, so each is a party Parcel trusts. The set of parties you trust is the transitive set, not the list you wrote.

The rest of this lecture follows the stages that an installed package passes through, and the figure names one attack and one control at each.

![[diagram: 09-chain | A package's path to production. Each stage is a place where someone could change it, with one real example and the control this lecture teaches.]]

## 2. Pinning and hashes

A version pin, `parcel-thumbs==1.0.0`, says which release you want. It does not say which bytes. If the index, a mirror or the network serves different bytes under the same name and version, the pin is satisfied. pip's own documentation describes the remedy, **hash-checking mode**: hashes embedded in a requirements file protect against remote tampering and network issues, one `--hash` per requirement, and the mode is all or nothing, so one hash anywhere switches it on for every requirement. Requirements must be pinned, with `==` or a URL or path [PipSecure]. The `--generate-hashes` option in section 1 and `uv pip sync --require-hashes` in section 7 are the same idea in uv. The NIST framework lists it on the producer's side as well: post cryptographic hashes for release files, or use code signing, so that consumers can verify integrity [SSDF]. pip's guide adds that by default pip involves running arbitrary code from distributions, and that passing `--only-binary :all:` disallows source distributions, whose build step runs code at install time [PipSecure]. A policy of binary wheels only closes that door, at the cost of a decision for each package that ships only a source archive.

The next block builds two small local packages with `uv build`, and a local index for each as a folder in the PEP 503 "simple" layout, served on loopback ports 48620 and 48621. The first package is Parcel's internal `parcel-thumbs` 1.0.0. The second is an impostor with the same name and version 99.0.0, which prints a line when imported. Nothing here touches the real package index. The wheel hashes depend on the setuptools version, which was 78.1.0 here.

```python
import functools, http.server, threading, zipfile

INTERNAL, PUBLIC, MIRROR = 48620, 48621, 48622                # loopback ports: our own index, a "public" index, a tampered mirror
BUILD_ENV = dict(os.environ, SOURCE_DATE_EPOCH="1700000000")  # fixed file times inside the wheel; section 6 explains why

def make_project(root, version, body):
    (root / "src" / "parcel_thumbs").mkdir(parents=True)
    (root / "pyproject.toml").write_text(f'[build-system]\nrequires = ["setuptools>=70"]\nbuild-backend = "setuptools.build_meta"\n'
                                         f'[project]\nname = "parcel-thumbs"\nversion = "{version}"\n')
    (root / "src" / "parcel_thumbs" / "__init__.py").write_text(body)

def build_wheel(root, out, env=BUILD_ENV):
    subprocess.run(["uv", "build", "--wheel", "--no-build-isolation", "--python", sys.executable, "--out-dir", str(out)],
                   cwd=root, env=env, capture_output=True, check=True)
    return next(pathlib.Path(out).glob("*.whl"))

def sha256(path):
    return hashlib.sha256(pathlib.Path(path).read_bytes()).hexdigest()

def publish(index_root, wheel):                               # a PEP 503 "simple" index: one page per project, links carry the hash
    page = index_root / "simple" / "parcel-thumbs"
    page.mkdir(parents=True, exist_ok=True)
    shutil.copy(wheel, page / wheel.name)
    (page / "index.html").write_text(f'<a href="{wheel.name}#sha256={sha256(wheel)}">{wheel.name}</a>\n')

class Quiet(http.server.SimpleHTTPRequestHandler):
    def log_message(self, *args):
        pass

def serve(index_root, port):
    handler = functools.partial(Quiet, directory=str(index_root))
    threading.Thread(target=http.server.ThreadingHTTPServer(("127.0.0.1", port), handler).serve_forever, daemon=True).start()
    return f"http://127.0.0.1:{port}/simple/"

# Package 1: our internal library, version 1.0.0. Package 2: an impostor with the SAME NAME and a higher version, on a "public" index.
make_project(work / "internal-src", "1.0.0", "def make_thumb(data):\n    return data[:8]\n")
make_project(work / "impostor-src", "99.0.0", "print('DEMO: code from the impostor ran on import')\ndef make_thumb(data):\n    return data[:8]\n")
good_whl = build_wheel(work / "internal-src", work / "dist-internal")
bad_whl = build_wheel(work / "impostor-src", work / "dist-impostor")
publish(work / "index-internal", good_whl); publish(work / "index-public", bad_whl)
URL = {"internal": serve(work / "index-internal", INTERNAL), "public": serve(work / "index-public", PUBLIC)}
for label, whl in (("internal", good_whl), ("public impostor", bad_whl)):
    print(f"{label:16} {whl.name:40} {whl.stat().st_size:5} bytes  sha256 {sha256(whl)[:16]}...")
print("a wheel is a zip file:", zipfile.ZipFile(good_whl).namelist())
```

```text
internal         parcel_thumbs-1.0.0-py3-none-any.whl      1221 bytes  sha256 35d023a681766b06...
public impostor  parcel_thumbs-99.0.0-py3-none-any.whl     1274 bytes  sha256 b4393241bd7a8eac...
a wheel is a zip file: ['parcel_thumbs/__init__.py', 'parcel_thumbs-1.0.0.dist-info/METADATA', 'parcel_thumbs-1.0.0.dist-info/WHEEL', 'parcel_thumbs-1.0.0.dist-info/top_level.txt', 'parcel_thumbs-1.0.0.dist-info/RECORD']
```

A wheel is a zip archive: a few files and a record of them. Now the tamper test. A mirror (port 48622) serves a copy of the wheel with one line added, and its index page carries the new hash, as a compromised mirror could arrange. The block installs with pip 26.3 first by version alone, then with the hash.

```python
PIP = [sys.executable, "-m", "pip", "--disable-pip-version-check", "install", "--no-cache-dir", "--quiet"]
UV = ["uv", "pip", "install", "--no-cache", "--python", sys.executable]
print("pip", subprocess.run([sys.executable, "-m", "pip", "--version"], capture_output=True, text=True).stdout.split()[1], "|", subprocess.run(["uv", "--version"], capture_output=True, text=True).stdout.strip())

def install(tool, args, tag):
    """Install into a fresh folder, then import the package there and report which version really ran."""
    dest = work / f"site-{tag}"
    cmd = (PIP if tool == "pip" else UV) + ["--target", str(dest)] + args
    r = subprocess.run(cmd, capture_output=True, text=True)
    if r.returncode:
        return None, r.stderr
    version = next(dest.glob("parcel_thumbs-*.dist-info")).name.removesuffix(".dist-info").split("-")[1]
    ran = subprocess.run([sys.executable, "-c", "import parcel_thumbs"], env=dict(os.environ, PYTHONPATH=str(dest)), capture_output=True, text=True).stdout
    return f"{version}{' (impostor code ran)' if 'impostor' in ran else ''}", ""

# 1. Pin the hash of the wheel you tested. Hash-checking mode makes pip refuse anything else.
lockfile = work / "parcel-lock.txt"
lockfile.write_text(f"parcel-thumbs==1.0.0 \\\n    --hash=sha256:{sha256(good_whl)}\n")
print("hash-pinned install from our index: ", install("pip", ["--require-hashes", "-r", str(lockfile), "--index-url", URL["internal"]], "pin")[0])

# 2. A tampered copy on a mirror: same name, same version, one changed line, and the index page carries the NEW hash.
mirror_whl = work / "mirror" / good_whl.name
mirror_whl.parent.mkdir()
with zipfile.ZipFile(good_whl) as src, zipfile.ZipFile(mirror_whl, "w") as dst:
    for item in src.infolist():
        data = src.read(item)
        if item.filename.endswith("__init__.py"):
            data += b"print('DEMO: the mirror added this line')\n"
        dst.writestr(item, data)
publish(work / "index-mirror", mirror_whl)
MIRROR_URL = serve(work / "index-mirror", MIRROR)
print(f"tampered copy: sha256 {sha256(mirror_whl)[:16]}... instead of {sha256(good_whl)[:16]}...")

plain, _ = install("pip", ["parcel-thumbs==1.0.0", "--index-url", MIRROR_URL], "plain")
print("pinned by version only, from the mirror:", plain, "| the tampered code was installed:", "mirror added" in
      subprocess.run([sys.executable, "-c", "import parcel_thumbs"], env=dict(os.environ, PYTHONPATH=str(work / "site-plain")), capture_output=True, text=True).stdout)
ok, err = install("pip", ["--require-hashes", "-r", str(lockfile), "--index-url", MIRROR_URL], "hashed")
refusal = [line.strip() for line in err.splitlines() if "DO NOT MATCH" in line or "Expected sha256" in line or "Got " in line]
print("pinned by hash, from the mirror:", ok or "REFUSED")
for line in refusal:
    print("   ", re.sub(r"((?:sha256|Got)\s+\w{16})\w+", r"\1...", line)[:78])
```

```text
pip 26.3 | uv 0.11.28 (ebf0f43d7 2026-07-07 x86_64-pc-windows-msvc)
hash-pinned install from our index:  1.0.0
tampered copy: sha256 d897c1ad11bcec39... instead of 35d023a681766b06...
pinned by version only, from the mirror: 1.0.0 | the tampered code was installed: True
pinned by hash, from the mirror: REFUSED
    ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If y
    Expected sha256 35d023a681766b06...
    Got        d897c1ad11bcec39...
```

The pin by version alone installed the tampered code, and ran it. The pin by hash refused: pip compared the downloaded file with the hash in my requirements file, not with the one on the index page. Note what the hash does and does not prove. It proves that this file is the one I locked. It says nothing about whether the file I locked was good. The first lock is trust on first use, so a lockfile change in a pull request deserves the same review as code: a new package, a new maintainer or a version jump is the thing to read.

## 3. Dependency confusion and typosquatting

**Dependency confusion** is the attack in which a build asks for a name that exists on an internal index, and a public index also has that name at a higher version. A tool that searches both and prefers the higher version installs the attacker's package. pip's documentation says it plainly: using `--extra-index-url` to find private packages is unsafe, because an attacker can publish a package with the same name on a public index, which may then be chosen [PipInstall]. ASVS asks, at its third level, that components and their transitive dependencies come from the expected repository with no risk of a dependency confusion attack [ASVS5]. uv's documentation cites a real case, the torchtriton attack of December 2022 [UvIndexes].

The block asks for `parcel-thumbs` seven ways. Our index offers 1.0.0 and the public one offers 99.0.0. "Impostor code ran" means the package's import printed its line.

```python
import difflib

# Dependency confusion: our build asks for "parcel-thumbs". Which index answers? Two indexes are configured: ours (1.0.0) and a public one (99.0.0).
two = ["--index-url", URL["internal"], "--extra-index-url", URL["public"]]
ours_first = ["--default-index", URL["public"], "--index", URL["internal"]]            # uv: --index entries outrank the default index
CASES = [
    ("pip, two indexes, unpinned",                   "pip", ["parcel-thumbs"] + two),
    ("pip, two indexes, parcel-thumbs==1.0.0",       "pip", ["parcel-thumbs==1.0.0"] + two),
    ("pip, our index only",                          "pip", ["parcel-thumbs", "--index-url", URL["internal"]]),
    ("pip, two indexes, hash-pinned lockfile",       "pip", ["--require-hashes", "-r", str(lockfile)] + two),
    ("uv, pip-style flags (extra outranks default)", "uv",  ["parcel-thumbs"] + two),
    ("uv, our index listed first, default strategy", "uv",  ["parcel-thumbs"] + ours_first),
    ("uv, our index first, unsafe-best-match",       "uv",  ["parcel-thumbs", "--index-strategy", "unsafe-best-match"] + ours_first),
]
for i, (label, tool, args) in enumerate(CASES):
    result, err = install(tool, args, f"case{i}")
    print(f"{label:48} -> {result or 'REFUSED'}")

# Typosquatting: a name one keystroke from a real one. Compare every requested name, after the standard normalization, with the names you trust.
canonical = lambda name: re.sub(r"[-_.]+", "-", name).lower()          # PEP 503: these spellings are one project
TRUSTED = {"requests", "jinja2", "urllib3", "pyyaml", "certifi", "idna", "charset-normalizer", "markupsafe", "parcel-thumbs"}
def check_name(requested):
    name = canonical(requested)
    if name in TRUSTED:
        return "known"
    close = difflib.get_close_matches(name, TRUSTED, n=1, cutoff=0.8)
    return f"UNKNOWN, one slip from {close[0]!r}" if close else "unknown name: review before installing"
print()
for requested in ("Parcel_Thumbs", "parcel.thumbs", "reqeusts", "jinja-2", "urllib33", "pyyaml", "left-pad"):
    print(f"{requested:15} {canonical(requested):15} {check_name(requested)}")
```

```text
pip, two indexes, unpinned                       -> 99.0.0 (impostor code ran)
pip, two indexes, parcel-thumbs==1.0.0           -> 1.0.0
pip, our index only                              -> 1.0.0
pip, two indexes, hash-pinned lockfile           -> 1.0.0
uv, pip-style flags (extra outranks default)     -> 99.0.0 (impostor code ran)
uv, our index listed first, default strategy     -> 1.0.0
uv, our index first, unsafe-best-match           -> 99.0.0 (impostor code ran)

Parcel_Thumbs   parcel-thumbs   known
parcel.thumbs   parcel-thumbs   known
reqeusts        reqeusts        UNKNOWN, one slip from 'requests'
jinja-2         jinja-2         UNKNOWN, one slip from 'jinja2'
urllib33        urllib33        UNKNOWN, one slip from 'urllib3'
pyyaml          pyyaml          known
left-pad        left-pad        unknown name: review before installing
```

![[diagram: 09-index-order | Which index answers for the name parcel-thumbs. In each of the seven runs the impostor from the public index wins or loses; the outcome follows the order and strategy of the indexes, and a hash pin refuses the impostor whatever the order.]]

The first row is the attack: pip took the highest version from the union of the two indexes. Three defenses worked. Pinning the exact version, using only our own index, and a hash-pinned lockfile each gave 1.0.0, and a hash would have refused 99.0.0 even if the pin had matched. The uv rows teach something else. uv's default strategy, `first-index`, takes the package only from the first index that has it, which is the dependency-confusion defense, but index order is the trap. The documentation says indexes are consulted in the order they are defined, and that the default index is always the lowest priority [UvIndexes]. With pip's flags, `--index-url` is the default index and `--extra-index-url` is an extra one, so the public index outranked ours and uv installed the impostor. Listing ours with `--index` and the public one as the default fixed it. The documentation also says that `unsafe-best-match` is the closest to pip's behavior and exposes users to the risk [UvIndexes], which the last row confirms. The general rule: know which index wins, and put your own first or alone.

**Typosquatting** needs no second index. The attacker publishes a package with a name one slip from a popular one, and waits for a mistyped install command. Project names are compared in normalized form: runs of dashes, dots and underscores are one separator, and case does not matter [PEP503], so `Parcel_Thumbs` and `parcel.thumbs` are `parcel-thumbs` and are not squats. The second half of the block normalizes each requested name and compares it with the names you trust. It flags a near miss and any name it has never seen. It is a cheap check for a pull request that adds a dependency, not a defense on its own: the allow-list is the lockfile, and a new name is a decision for a person.

## 4. The pipeline is a production system

The build pipeline holds what an attacker wants: the secrets that deploy the software, a token that can write to the repository, and the power to decide what gets released. It runs code from many people, including strangers' pull requests. Lecture 1's method applies to it as to any system. Draw it: the pull request author is outside, the runner is our code, the token and the secrets are assets, the action repositories and the cache are outside parties, and the artifact registry is a store. The NIST framework asks for the same: separate and protect each environment, including the build environment [SSDF].

![[diagram: 09-ci-surface | Parcel's pipeline as a data-flow picture. Untrusted pull request text and code reach the runner, which holds the token and the secrets and calls third-party actions.]]

GitHub's hardening guide names the paths that matter most. **Script injection:** an expression such as the pull request title, expanded into a `run:` step, is attacker-chosen text in a shell command, the same flaw as lecture 5's command injection. The preferred approach is to set the expression's value in an intermediate environment variable and use the variable in the script [GHHardening]. **Token permissions:** the token should have the minimum permissions required, set explicitly [GHHardening], which is least privilege from lecture 3. **`pull_request_target`:** it runs with the base repository's context, and the guide says workflows with this trigger, and with `workflow_run`, must not explicitly check out untrusted code from forks [GHHardening]. **Third-party actions:** a compromised action has access to all the secrets configured on the repository and may use the token to write to it, and the guide's best measure is now a workflow lockfile, which records the exact commit of every action, including the actions those actions call, and checks each source repository at run time; for a repository that cannot adopt one, it says to pin each action to a full-length commit SHA, so that a backdoor would need a SHA-1 collision for a valid Git object [GHHardening]. Two more rules from the guide: workflow files can be put under CODEOWNERS, so that any change first needs approval from a designated reviewer, and self-hosted runners should almost never be used for public repositories, because any user can open a pull request and compromise the environment [GHHardening].

The real case shows all of it. In March 2025 the `tj-actions/changed-files` action was compromised. GitHub's advisory (CVE-2025-30066) says attackers retroactively modified several version tags to point at a malicious commit, that more than 23,000 repositories were affected, and that the malicious code extracted secrets from the runner's process memory and printed them in the workflow logs, where public repositories made them readable. The vulnerable window was 14 to 15 March 2025 and the fix was version 46.0.1 [TJAdvisory]. My reading: a workflow that referenced the action by tag followed the moved tag, and one that referenced a commit SHA did not, which is the reason for GitHub's advice. The block applies GitHub's rules to two versions of Parcel's workflow, my invented v0.3 and a hardened one, with a linter that reads the YAML.

```python
import yaml

# Parcel's build pipeline as a GitHub Actions workflow. Two versions: the first is my invented "v0.3" with the usual mistakes;
# the second is the same pipeline hardened. The linter reads the YAML and applies rules taken from GitHub's hardening guide.
BAD = """
name: build
on: [pull_request_target]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha }}
      - uses: tj-actions/changed-files@v45
      - run: echo "Building ${{ github.event.pull_request.title }}"
      - run: ./build.sh
        env:
          DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
"""
GOOD = """
name: build
on: [pull_request]
permissions:
  contents: read
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@0123456789abcdef0123456789abcdef01234567
      - uses: tj-actions/changed-files@89abcdef0123456789abcdef0123456789abcdef
      - run: echo "Building $TITLE"
        env:
          TITLE: ${{ github.event.pull_request.title }}
      - run: ./build.sh
"""
FULL_SHA = re.compile(r"[0-9a-f]{40}")
ATTACKER_TEXT = re.compile(r"\$\{\{\s*github\.(head_ref|event\.(pull_request|issue|comment|review|review_comment|discussion|head_commit|commits|pages|workflow_run))[^}]*\}\}")
PRIVILEGED = {"pull_request_target", "workflow_run"}               # triggers that run with the base repository's secrets and token

def lint(text):
    wf, findings = yaml.safe_load(text), []
    triggers = wf.get("on", wf.get(True))                           # PyYAML reads the key `on` as the boolean True
    triggers = triggers if isinstance(triggers, (list, dict)) else [triggers]
    privileged = bool(PRIVILEGED & set(triggers))
    if "permissions" not in wf and not all("permissions" in job for job in wf["jobs"].values()):
        findings.append("no top-level permissions: the token gets the repository default")
    for job in wf["jobs"].values():
        for step in job["steps"]:
            uses = step.get("uses")
            if uses and not uses.startswith(("./", "docker://")) and not FULL_SHA.fullmatch(uses.rpartition("@")[2]):
                findings.append(f"{uses} is a movable tag, not a full commit SHA")
            if uses and uses.startswith("actions/checkout") and privileged and "head" in str(step.get("with", {})):
                findings.append(f"{'/'.join(sorted(PRIVILEGED & set(triggers)))} checks out the pull request's own code with the base repository's secrets and token")
            if ATTACKER_TEXT.search(step.get("run", "")):
                findings.append("attacker-controlled text is expanded into a shell command: " + ATTACKER_TEXT.search(step["run"]).group(0))
            if "secrets." in str(step.get("env", {})) and privileged:
                findings.append("a secret is exposed to a job that runs untrusted pull request code")
    return findings

for name, text in (("v0.3 workflow", BAD), ("hardened workflow", GOOD)):
    found = lint(text)
    print(f"{name}: {len(found)} findings")
    for f in found:
        print("  -", f)
```

```text
v0.3 workflow: 6 findings
  - no top-level permissions: the token gets the repository default
  - actions/checkout@v4 is a movable tag, not a full commit SHA
  - pull_request_target checks out the pull request's own code with the base repository's secrets and token
  - tj-actions/changed-files@v45 is a movable tag, not a full commit SHA
  - attacker-controlled text is expanded into a shell command: ${{ github.event.pull_request.title }}
  - a secret is exposed to a job that runs untrusted pull request code
hardened workflow: 0 findings
```

The v0.3 workflow collects six findings, and the hardened one none. The rules are a floor. They cannot know that a pinned action is itself a poor one, that a cache is shared between trusted and untrusted jobs, or that a secret is too powerful. They read one file, so an action that itself calls another action by a movable tag is invisible to them, and their secret rule covers only privileged triggers, while the tj-actions code read secrets under any trigger. The leaked secrets in the tj-actions case also show why lecture 7's never-log list matters in the pipeline: a secret printed to a log is a secret published. The OpenSSF Scorecard project automates checks of this kind, such as Pinned-Dependencies and Token-Permissions, over real repositories [Scorecard]; I did not run it.

## 5. Provenance and signing

Hashes tell you the file is the one you locked. **Provenance** says where it came from: which source, built by which builder, with which parameters. The SLSA specification, version 1.2, which is the current one today, organizes this as levels of the Build track. Build L1: the package has provenance showing how it was built, which can prevent mistakes but is trivial to bypass or forge. Build L2: signed provenance generated by a hosted build platform, which protects against tampering after the build. Build L3: a hardened build platform, which protects against tampering during the build [SLSA]. Each level states what forging the provenance would take: for L2, an explicit attack that may be easy to perform; for L3, exploiting a vulnerability beyond the capabilities of most adversaries [SLSA]. SLSA 1.0 removed the source aspects to focus on the Build track, and 1.2 reintroduced a Source Track [SLSA]. The recommended format is an in-toto statement with the predicate type `https://slsa.dev/provenance/v1`, whose fields include the builder's id and the external parameters of the build [SLSAProv].

Sigstore is the common way to sign. Its documentation says signatures are generated with ephemeral signing keys, so there is no key to manage, and that signing events are recorded in a tamper-resistant public log [Sigstore]. I did not run it. The block below is a stand-in I wrote: an Ed25519 key pair from the `cryptography` library (lecture 4) signs a statement shaped like SLSA's, and a verifier checks the signature, then the digest of the file, then a policy on the builder and the source. It lacks everything that makes Sigstore useful: short-lived keys tied to an identity, a public log, and a hardened builder. The six cases are my own.

```python
import base64, json
from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey

# A STAND-IN for Sigstore: an Ed25519 key pair from the `cryptography` library signs a provenance statement shaped like SLSA's.
# Real systems add what this lacks: short-lived keys bound to an identity, a transparency log, and a hardened build platform.
def statement(artifact, builder, repo, commit):
    return {"_type": "https://in-toto.io/Statement/v1",
            "subject": [{"name": artifact.name, "digest": {"sha256": sha256(artifact)}}],
            "predicateType": "https://slsa.dev/provenance/v1",
            "predicate": {"buildDefinition": {"externalParameters": {"repository": repo, "commit": commit}},
                          "runDetails": {"builder": {"id": builder}}}}

def sign(key, stmt):
    payload = json.dumps(stmt, sort_keys=True, separators=(",", ":")).encode()      # one canonical byte string to sign
    return payload, base64.b64encode(key.sign(payload)).decode()

POLICY = {"builder": "https://ci.parcel.example/trusted-runner", "repo": "git+https://git.parcel.example/thumbs", "commit": "9f3c2a1"}
def verify(public_key, artifact, payload, signature):
    try:
        public_key.verify(base64.b64decode(signature), payload)
    except InvalidSignature:
        return "refused: signature does not verify"
    stmt = json.loads(payload)
    if stmt["subject"][0]["digest"]["sha256"] != sha256(artifact):
        return "refused: the statement is about a different file"
    p = stmt["predicate"]
    if p["runDetails"]["builder"]["id"] != POLICY["builder"]:
        return "refused: built by a builder we do not trust"
    if p["buildDefinition"]["externalParameters"] != {"repository": POLICY["repo"], "commit": POLICY["commit"]}:
        return "refused: not built from the expected source"
    return "accepted"

ci_key = Ed25519PrivateKey.generate()                         # the build system's key; throwaway, never printed
good = statement(good_whl, POLICY["builder"], POLICY["repo"], POLICY["commit"])
payload, sig = sign(ci_key, good)
other_payload, other_sig = sign(ci_key, statement(bad_whl, POLICY["builder"], POLICY["repo"], POLICY["commit"]))
attacker_payload, attacker_sig = sign(Ed25519PrivateKey.generate(), good)
raw = bytearray(good_whl.read_bytes()); raw[100] ^= 1                       # flip one bit in the middle of the file
tampered = work / "tampered.whl"; tampered.write_bytes(raw)
rogue_payload, rogue_sig = sign(ci_key, statement(good_whl, "https://laptop.example/someone", POLICY["repo"], POLICY["commit"]))
backdoor_payload, backdoor_sig = sign(ci_key, statement(bad_whl, POLICY["builder"], POLICY["repo"], POLICY["commit"]))
pub = ci_key.public_key()
for label, art, pl, sg in (("genuine artifact and statement", good_whl, payload, sig),
                           ("artifact changed after signing", tampered, payload, sig),
                           ("a signed statement for another file", good_whl, other_payload, other_sig),
                           ("statement signed with the attacker's key", good_whl, attacker_payload, attacker_sig),
                           ("signed, but by an untrusted builder", good_whl, rogue_payload, rogue_sig),
                           ("backdoored build from the trusted pipeline", bad_whl, backdoor_payload, backdoor_sig)):
    print(f"{label:44} {verify(pub, art, pl, sg)}")
```

```text
genuine artifact and statement               accepted
artifact changed after signing               refused: the statement is about a different file
a signed statement for another file          refused: the statement is about a different file
statement signed with the attacker's key     refused: signature does not verify
signed, but by an untrusted builder          refused: built by a builder we do not trust
backdoored build from the trusted pipeline   accepted
```

![[diagram: 09-verify-cases | The six verification cases. Each check refuses a different forgery; the last case passes every check because the pipeline itself built the backdoor.]]

Read the six outcomes as a list of what each check catches. A changed file fails the digest comparison (the signature on the statement is still fine, but the statement is no longer about this file). A statement for another file fails the same way. A statement signed with another key fails the signature. A statement signed by the right key but naming an untrusted builder fails the policy. The last row is the lesson that people forget: a backdoored build produced by the trusted pipeline from the expected source is accepted. A signature proves that the key holder signed this statement. It does not prove the content is good, and the key is now the asset to protect, as in lecture 4. Provenance narrows who could have produced the artifact. It cannot tell you whether the people and the source were honest.

## 6. Reproducible builds

If you cannot trust the build machine, build twice. A build is **reproducible** if, given the same source code, build environment and build instructions, any party can recreate bit-by-bit identical copies of the result [ReproDef]. Then an independent rebuild is a check on the build platform: a difference points at the platform or at an input you did not know you had. The most common source of difference is time. `SOURCE_DATE_EPOCH` is a standardized environment variable that tells build tools to use a fixed timestamp instead of the clock or the file times [ReproDate]. The block builds the same source twice, with the file times set 50 million seconds apart as if two machines had checked it out at different moments, once without the variable and once with it.

```python
# Reproducible builds: build the same source twice. The only difference is the modification time of the source file,
# as if two machines had checked the code out at different moments. Then build again with SOURCE_DATE_EPOCH set.
def build_copy(tag, mtime, env):
    src = work / f"repro-{tag}"
    shutil.copytree(work / "internal-src", src, ignore=shutil.ignore_patterns("build", "*.egg-info", "dist"))
    for f in src.rglob("*"):
        os.utime(f, (mtime, mtime))
    return sha256(build_wheel(src, work / f"dist-repro-{tag}", env))

plain_env = {k: v for k, v in os.environ.items() if k != "SOURCE_DATE_EPOCH"}
pinned_env = dict(os.environ, SOURCE_DATE_EPOCH="1700000000")
a, b = build_copy("a", 1_600_000_000, plain_env), build_copy("b", 1_650_000_000, plain_env)
c, d = build_copy("c", 1_600_000_000, pinned_env), build_copy("d", 1_650_000_000, pinned_env)
print(f"without SOURCE_DATE_EPOCH: two builds of the same source give different files: {a != b}")
print(f"with    SOURCE_DATE_EPOCH: {c[:16]}... vs {d[:16]}...  identical: {c == d}")
print("the wheel published earlier (also built with it):", sha256(good_whl)[:16] + "...", "identical:", sha256(good_whl) == c)
```

```text
without SOURCE_DATE_EPOCH: two builds of the same source give different files: True
with    SOURCE_DATE_EPOCH: 35d023a681766b06... vs 35d023a681766b06...  identical: True
the wheel published earlier (also built with it): 35d023a681766b06... identical: True
```

Without the variable, two builds of identical source gave different files. With it, they were identical, and identical to the wheel published in section 2, because every build in this lecture sets it. That covers one source of difference, in one build tool. Real reproducibility needs the compiler, the base image and the dependencies pinned too. I did not attempt it for anything beyond a wheel.

Reproducibility matters most where the released artifact differs from the source. The xz backdoor in section 9 is the example: part of it was only in the release tarballs, not in the repository [XZPost].

## 7. SBOMs

A **software bill of materials** is a machine-readable list of the components in a piece of software. Two formats are standard. CycloneDX is at version 1.7, in JSON, XML and Protobuf forms [CycloneDX]. SPDX is an international open standard, ISO/IEC 5962:2021, and its current version is 3.0 [SPDX]. ASVS asks, at its second level, that an inventory catalog such as an SBOM is maintained for all third-party libraries, and that components come from pre-defined, trusted and continually maintained repositories [ASVS5]. The NIST framework mentions an SBOM as one way to share provenance information [SSDF].

The block builds a virtual environment exactly as the lockfile says (hash-checked), runs cyclonedx-bom 9.0.0 on it with CycloneDX 1.7 selected (its default is 1.6) [CdxPy], and checks the result with my own list of required fields: the format and version, unique references, and for each component its type, name, version and package URL. The tool's `-E` option keeps this process's own paths out of the environment it inspects. Without it, the packages installed for the tool leaked into the answer.

```python
import json

# Build the environment exactly as the lockfile says (hash-checked), then ask a real tool what is in it.
venv = work / "venv"
subprocess.run(["uv", "venv", str(venv), "--python", sys.executable], capture_output=True, check=True)
venv_python = venv / ("Scripts/python.exe" if os.name == "nt" else "bin/python")
subprocess.run(["uv", "pip", "sync", "--require-hashes", "--python", str(venv_python), str(work / "requirements.txt")], capture_output=True, check=True)

# cyclonedx-bom 9.0.0 (the OWASP CycloneDX tool for Python). -E keeps this process's PYTHONPATH out of the environment it inspects.
sbom_path = work / "sbom.cdx.json"
subprocess.run([sys.executable, "-m", "cyclonedx_py", "environment", "-E", str(venv_python), "--of", "JSON", "--sv", "1.7",
                "--output-reproducible", "-o", str(sbom_path)], capture_output=True, check=True)       # the tool also validates against the schema
bom = json.loads(sbom_path.read_text())

# Check the fields the CycloneDX JSON schema requires, and the ones a consumer needs in practice, ourselves.
problems = []
if bom.get("bomFormat") != "CycloneDX": problems.append("bomFormat")
if "specVersion" not in bom: problems.append("specVersion")
refs = [c["bom-ref"] for c in bom["components"]]
if len(refs) != len(set(refs)): problems.append("duplicate bom-ref")
for c in bom["components"]:
    for field in ("type", "name", "version", "purl"):
        if not c.get(field): problems.append(f"{c.get('name')}: missing {field}")
known = set(refs)
for dep in bom["dependencies"]:
    if dep["ref"] not in known or any(d not in known for d in dep.get("dependsOn", [])):
        problems.append(f"dependency edge to an unknown component: {dep['ref']}")
print(f"CycloneDX {bom['specVersion']} | {len(bom['components'])} components | {sum(len(d.get('dependsOn', [])) for d in bom['dependencies'])} dependency edges | problems: {problems or 'none'}")

locked = {n: v for n, v, _, _ in entries}
installed = {c["name"].lower(): c["version"] for c in bom["components"]}
print("the SBOM matches the lockfile exactly:", installed == locked)
print("a component record, shortened:", {k: bom["components"][0][k] for k in ("type", "name", "version", "purl")})
print(f"what the SBOM does not say: it has hashes on {sum('hashes' in c for c in bom['components'])} of {len(refs)} components and a vulnerabilities list: {'vulnerabilities' in bom}")
```

```text
CycloneDX 1.7 | 8 components | 7 dependency edges | problems: none
the SBOM matches the lockfile exactly: True
a component record, shortened: {'type': 'library', 'name': 'Jinja2', 'version': '3.1.2', 'purl': 'pkg:pypi/jinja2@3.1.2'}
what the SBOM does not say: it has hashes on 0 of 8 components and a vulnerabilities list: False
```

The SBOM matches the lockfile exactly, which is a useful check in itself: what is installed is what was locked. And it shows what an SBOM is not. It has no hashes, no vulnerabilities, and nothing about code that is not a Python package: a native library in a wheel, the interpreter, the base image. It is an inventory. What turns an inventory into a decision is the next section.

## 8. Triage: what do you fix first?

A scanner matches your versions against advisories, and for the four packages above the match is long. I queried OSV for each pinned version on 26 November 2026 [OSV]. Sixteen CVEs apply once duplicate records are merged. Lecture 1 explains how CVSS rates severity, and says it measures severity and not risk, so it is not repeated here. Three more signals help rank them.

**EPSS** is a model score, published daily, of the probability that a published CVE is exploited in the wild in the next 30 days [EPSS]. **KEV** is CISA's catalog of vulnerabilities known to be exploited [KEV]; an entry is the strongest signal, because it is evidence and not a forecast. **Reachability** is whether your code can do what the vulnerability needs. It is your own analysis, from the advisory text and from how you use the package. The block holds a snapshot of the sixteen advisories (read 26 November 2026: EPSS from FIRST's API, the KEV catalog's 1,805 entries, severity labels from the GitHub advisory records), my description of how Parcel v0.3 uses its libraries (invented, so the decisions are mine), and a rule: a KEV entry means fix now; a reachable flaw means this sprint; anything else waits for the next routine upgrade and is recorded. The records of the "not affected" decisions go into the SBOM as VEX statements, a vulnerability's analysis with a state and a justification, and the schema validator that ships with the CycloneDX library checks the document.

```python
from collections import Counter, defaultdict
from packaging.version import Version

# A SNAPSHOT, read on 2026-11-26: every OSV advisory (api.osv.dev) that matches a pinned version of the lockfile, merged by CVE; EPSS scores from
# api.first.org (model score on that date); severity labels from the GitHub advisory records; and the CISA KEV catalog (1,805 entries that day).
# Columns: CVE, package, published, EPSS, severity, lowest fixed version, what the code must do to be affected (from the advisory text).
ADVISORIES = [
    ("CVE-2026-21441", "urllib3", "2026-01-07", 0.0390, "HIGH", "2.6.3", "follow redirects while streaming"),
    ("CVE-2024-37891", "urllib3", "2024-06-17", 0.0147, "MODERATE", "2.2.2", "proxy header without a proxy"),
    ("CVE-2024-47081", "requests", "2025-06-09", 0.0131, "MODERATE", "2.32.4", "a .netrc file on the host"),
    ("CVE-2024-22195", "jinja2", "2024-01-11", 0.0097, "MODERATE", "3.1.3", "xmlattr with user keys"),
    ("CVE-2024-34064", "jinja2", "2024-05-06", 0.0096, "MODERATE", "3.1.4", "xmlattr with user keys"),
    ("CVE-2025-66471", "urllib3", "2025-12-05", 0.0076, "HIGH", "2.6.0", "stream a compressed response"),
    ("CVE-2025-66418", "urllib3", "2025-12-05", 0.0076, "HIGH", "2.6.0", "decode a response from an untrusted server"),
    ("CVE-2024-56326", "jinja2", "2024-12-23", 0.0060, "MODERATE", "3.1.5", "untrusted template content"),
    ("CVE-2025-27516", "jinja2", "2025-03-05", 0.0059, "MODERATE", "3.1.6", "untrusted template content"),
    ("CVE-2025-50181", "urllib3", "2025-06-18", 0.0058, "MODERATE", "2.5.0", "PoolManager with retries disabled"),
    ("CVE-2026-97689", "urllib3", "2026-09-30", 0.0044, "HIGH", "2.8.0", "stream a chunked response"),
    ("CVE-2024-35195", "requests", "2024-05-20", 0.0038, "MODERATE", "2.32.0", "verify=False on a session"),
    ("CVE-2024-56201", "jinja2", "2024-12-23", 0.0037, "MODERATE", "3.1.5", "untrusted template filename"),
    ("CVE-2026-44431", "urllib3", "2026-05-11", 0.0034, "HIGH", "2.7.0", "proxy with redirects"),
    ("CVE-2026-97687", "urllib3", "2026-09-30", 0.0029, "HIGH", "2.8.0", "https proxy"),
    ("CVE-2026-25645", "requests", "2026-03-25", 0.0022, "MODERATE", "2.33.0", "call requests.utils.extract_zipped_paths directly"),
]
KEV = set()                                                    # none of the sixteen is in the catalog
PARCEL_USES = {"stream a compressed response", "decode a response from an untrusted server", "stream a chunked response", "untrusted template content"}   # MY description of Parcel v0.3

def action(cve, needs):
    if cve in KEV:
        return "fix now"
    return "this sprint" if needs in PARCEL_USES else "next upgrade, record as not affected"

print(f"{'CVE':15} {'package':8} {'EPSS':>6} {'severity':9} action")
for cve, pkg, published, epss, severity, fixed, needs in ADVISORIES:
    assert Version(locked[pkg]) < Version(fixed)             # every advisory really applies to the pinned version
    print(f"{cve:15} {pkg:8} {epss:6.4f} {severity:9} {action(cve, needs)}")

todo = Counter(action(a[0], a[6]) for a in ADVISORIES)
print("\nadvisories:", len(ADVISORIES), "| in KEV:", len(KEV & {a[0] for a in ADVISORIES}), "| highest EPSS:", max(a[3] for a in ADVISORIES), "| actions:", dict(todo))
need_version = defaultdict(lambda: Version("0"))
for cve, pkg, _, _, _, fixed, _ in ADVISORIES:
    need_version[pkg] = max(need_version[pkg], Version(fixed))
print("one upgrade per package clears all of them:", {p: f"{locked[p]} -> {v}" for p, v in need_version.items()})

# The not-affected decisions, written down as VEX statements inside the SBOM, so the next scan does not raise them again.
ref = {c["name"].lower(): c["bom-ref"] for c in bom["components"]}
bom["vulnerabilities"] = [{"id": cve, "source": {"name": "OSV", "url": f"https://osv.dev/vulnerability/{cve}"},
                           "affects": [{"ref": ref[pkg]}],
                           "analysis": {"state": "not_affected", "justification": "code_not_reachable",
                                        "detail": f"Parcel v0.3 never needs to {needs}."}}
                          for cve, pkg, _, _, _, _, needs in ADVISORIES if action(cve, needs) != "this sprint"]
ok = all(v["affects"][0]["ref"] in known and v["analysis"]["state"] == "not_affected" for v in bom["vulnerabilities"])
print("VEX statements added to the SBOM:", len(bom["vulnerabilities"]), "| every one points at a component in the SBOM:", ok)
print("example:", json.dumps(bom["vulnerabilities"][0]["analysis"]))

# Validate the whole document against the CycloneDX 1.7 JSON schema (the validator ships with cyclonedx-python-lib, installed with cyclonedx-bom).
from cyclonedx.schema import OutputFormat, SchemaVersion
from cyclonedx.validation import make_schemabased_validator
validator = make_schemabased_validator(OutputFormat.JSON, SchemaVersion.V1_7)
print("schema check of the SBOM with its VEX statements:", "passed" if validator.validate_str(json.dumps(bom)) is None else "FAILED")
broken = json.loads(json.dumps(bom)); broken["vulnerabilities"][0]["analysis"]["state"] = "mostly_fine"
print("the same document with an invented state:", "passed" if validator.validate_str(json.dumps(broken)) is None else "rejected by the schema")

shutil.rmtree(work, ignore_errors=True)                        # delete the throwaway folder, the wheels and the venv
```

```text
CVE             package    EPSS severity  action
CVE-2026-21441  urllib3  0.0390 HIGH      next upgrade, record as not affected
CVE-2024-37891  urllib3  0.0147 MODERATE  next upgrade, record as not affected
CVE-2024-47081  requests 0.0131 MODERATE  next upgrade, record as not affected
CVE-2024-22195  jinja2   0.0097 MODERATE  next upgrade, record as not affected
CVE-2024-34064  jinja2   0.0096 MODERATE  next upgrade, record as not affected
CVE-2025-66471  urllib3  0.0076 HIGH      this sprint
CVE-2025-66418  urllib3  0.0076 HIGH      this sprint
CVE-2024-56326  jinja2   0.0060 MODERATE  this sprint
CVE-2025-27516  jinja2   0.0059 MODERATE  this sprint
CVE-2025-50181  urllib3  0.0058 MODERATE  next upgrade, record as not affected
CVE-2026-97689  urllib3  0.0044 HIGH      this sprint
CVE-2024-35195  requests 0.0038 MODERATE  next upgrade, record as not affected
CVE-2024-56201  jinja2   0.0037 MODERATE  next upgrade, record as not affected
CVE-2026-44431  urllib3  0.0034 HIGH      next upgrade, record as not affected
CVE-2026-97687  urllib3  0.0029 HIGH      next upgrade, record as not affected
CVE-2026-25645  requests 0.0022 MODERATE  next upgrade, record as not affected

advisories: 16 | in KEV: 0 | highest EPSS: 0.039 | actions: {'next upgrade, record as not affected': 11, 'this sprint': 5}
one upgrade per package clears all of them: {'urllib3': '2.0.7 -> 2.8.0', 'requests': '2.31.0 -> 2.33.0', 'jinja2': '3.1.2 -> 3.1.6'}
VEX statements added to the SBOM: 11 | every one points at a component in the SBOM: True
example: {"state": "not_affected", "justification": "code_not_reachable", "detail": "Parcel v0.3 never needs to follow redirects while streaming."}
schema check of the SBOM with its VEX statements: passed
the same document with an invented state: rejected by the schema
```

![[diagram: 09-triage-funnel | Sixteen advisories for the lockfile, narrowed by the known-exploited catalog (none), by reachability (five), and the three upgrades that clear all of them.]]

Read it in layers. None of the sixteen is in KEV, and the highest EPSS is 0.039, a 3.9 percent forecast for the one flaw that Parcel cannot reach (it needs redirects to be followed; Parcel's fetcher refuses them, as in lecture 5). Five are reachable through Parcel's own design: the three urllib3 flaws in decompression and chunked reads, because the link preview fetches a response from a stranger's server, and the two Jinja sandbox flaws, because in this lecture's v0.3 users may write their own reminder text as a Jinja template, rendered in the sandbox as lecture 5 advises for a custom email (my addition to the invented design). They are the work for this sprint. Eleven are recorded as not affected, each with a reason that a reviewer can disagree with, and the validator accepts the document and rejects an invented state.

Then the practical point. One upgrade per package clears all sixteen: urllib3 2.0.7 to 2.8.0, requests 2.31.0 to 2.33.0, jinja2 3.1.2 to 3.1.6. Reachability decides the order, not whether to upgrade. The upgrade is itself a supply-chain event: a lockfile diff to review, the tests, and the hash check. Parcel's policy needs a remediation window written down. ASVS 15.1.1 asks that documentation define risk-based time frames for fixing vulnerable third-party components, at its first level, and 15.2.1 asks that the application contain no component that has breached those time frames [ASVS5]. The window is the number your metric watches.

## 9. A case study, and what each control would have caught

On 29 March 2024 Andres Freund reported that the upstream `xz` repository and the xz tarballs had been backdoored, a backdoor in `liblzma` leading to compromise of the ssh server (CVE-2024-3094). He had noticed odd symptoms on Debian sid: ssh logins using a lot of CPU, and valgrind errors. He wrote that one portion of the backdoor was solely in the distributed tarballs, present in the release tarballs for 5.6.0 and 5.6.1 and absent from the repository, and that the "source code" links that GitHub generates from the repository did not contain it [XZPost]. I use the case only to ask what the controls of this lecture say about it. The answers below are my reading of the controls, not statements from the report.

| Control | Would it have caught the xz backdoor? |
|---|---|
| A version pin, or a hash of the release tarball | No. The malicious tarball was the release; pinning pins it. |
| A signature or provenance from the project's own keys | No. A signature says who signed it, not that the content is good. |
| Rebuilding from the repository and comparing (reproducible builds) | Yes for the tarball-only part, since the repository did not contain it. It does not cover what was in the repository. |
| An SBOM | Not the detection. It would have told you which of your systems carried xz 5.6.0 or 5.6.1 once the report was out. |
| Pipeline hardening, index rules | They address other paths and have nothing to say about a maintainer-level compromise. |

No control in this lecture would have prevented a trusted maintainer from publishing a backdoor. They shrink the paths around that fact and make response fast. The discovery here was a person noticing a performance symptom, which is a reason to keep logs and baselines of the kind lecture 7 describes.

A last note on secrets in pipelines. Every pipeline credential is a place where lecture 3's lesson applies: scope it to the job, keep it short-lived where the platform allows, and keep it out of the logs. The tj-actions case published secrets from a runner's memory. How a pipeline gets cloud credentials without storing any is a question of service identity, which this course does not cover.

## Worked example

Everything ran in one session, in order, on Python 3.12.10 with uv 0.11.28, pip 26.3, setuptools 78.1.0, cyclonedx-bom 9.0.0 and PyYAML, against two local wheels, three loopback index folders (ports 48620 to 48622) and a hash-checked lockfile resolved on 26 November 2026. Results:

| Test | Result |
|---|---|
| Lockfile for four direct dependencies | 8 packages pinned: 4 direct, 4 transitive; 2 hashes for pure-Python packages, 172 for the one with many platform builds |
| Version pin, tampered mirror | tampered code installed and run |
| Hash pin, tampered mirror | refused: expected `35d023a681766b06...`, got `d897c1ad11bcec39...` |
| Dependency confusion, pip, two indexes, unpinned | the impostor 99.0.0 ran |
| Same, with `==1.0.0`; our index only; hash-pinned | 1.0.0 in all three |
| uv with pip-style flags; uv with our index listed first; uv `unsafe-best-match` | impostor; 1.0.0; impostor |
| Workflow linter: v0.3 and hardened | 6 findings; 0 |
| Signature stand-in, six cases | 4 refused (a changed file and a statement for another file by the digest, a wrong key, an untrusted builder); 2 accepted (the genuine one and the backdoored build from the trusted pipeline) |
| Two builds with different file times, without and with `SOURCE_DATE_EPOCH` | different files; identical files, identical to the published wheel |
| SBOM of the locked environment | CycloneDX 1.7, 8 components, 7 edges, matches the lockfile; no hashes, no vulnerabilities |
| Sixteen advisories (read 2026-11-26) | 0 in KEV; highest EPSS 0.039; 5 this sprint, 11 recorded as not affected; 3 upgrades clear all |

Three of these are the points to remember. A version pin is not a hash pin. The order of indexes decides which package a name means, and uv's order is not pip's. And a valid signature accepted a backdoored build, because signing says who and not whether.

## Limits and open questions

**Established, and my own.** The behavior of pip, uv, GitHub's rules, SLSA's levels and the formats is from the sources I opened and the versions I ran. The packages, the mirror, the workflows, the signing statement, the policy and the reachability judgments are mine, written to show a mechanism. "Parcel v0.3" is an invented project. The sixteen advisories are real, the dated EPSS and KEV figures change daily, and my "not affected" decisions are not the maintainers' statements.

**What I did not run.** Sigstore itself, a SLSA-conformant build platform, GitHub Actions (the linter reads YAML only, and the real tj-actions incident is from the advisory), the OpenSSF Scorecard, SPDX output, and any other ecosystem such as npm or container images. The same ideas apply there, and the flags differ.

**Reproducibility is a spectrum.** I showed that a fixed timestamp makes two wheel builds identical. Whole operating systems, compilers and containers are much harder, and the sources I opened do not say how much of a real project can be made reproducible.

**What provenance cannot do.** It records the builder and the source; it does not judge them. SLSA levels describe the build platform's resistance to tampering, not the quality of the code, and a compromised maintainer is outside them. Which attacks a given level stops is stated by the specification, not tested by me.

**SBOMs are an inventory, and the practice is contested.** Their quality depends on the generator, and mine listed only Python packages. How much downstream users act on them, and whether the VEX statements of one party are trusted by another, are practices still settling. I give no figure for either.

**Triage is judgment.** EPSS is a model's forecast and was low for every advisory here. Reachability needs people who know the code, and it goes stale when the code changes: a "not affected" decision must be revisited when Parcel starts following redirects or removes the sandbox. The remediation window is a policy choice, and I give none as correct.

**Out of scope.** The pipeline's own credentials and cloud identity, signing-key custody beyond lecture 4, and the legal and procurement side of SBOMs.

## In practice

**In a pull request that changes dependencies**, read the lockfile diff as you would code. A new name: is it a near miss of a known one? A new maintainer or a version jump: why? Does the lockfile still have hashes for every file, and does CI install with `--require-hashes` (or the equivalent) so that a missing hash fails the build?

**In a design review**, ask five things. Where does each dependency come from, and in what order are the indexes searched? What can the pipeline do, which secrets does it hold, and which workflows run on a stranger's pull request? How would we know an artifact in production is the one we built, and from what? Can we list what is in production today, in one command? And who decides, and by when, when an advisory arrives?

**In CI**, fail the build on: an unpinned action, a missing permissions block, an expression in a `run:` line, `pull_request_target` or `workflow_run` with a checkout of the pull request head, a requirement without a hash. Require review (CODEOWNERS) for any change to `.github/workflows` and to the lockfile, and keep self-hosted runners off public repositories. Store the SBOM with each release, and keep VEX decisions in the repository with their reasons.

**Metrics to watch**: the age of the oldest unfixed advisory against the window you wrote; the share of dependencies and actions that are pinned and hashed; how many workflows have explicit token permissions; time from an advisory's publication to "are we affected?" answered.

A policy worth keeping next to the code:

```yaml
supply_chain:
  indexes:        {order: [internal, mirror-of-public], extra_public_index: false}
  lockfile:       {hashes: required, install: "uv pip sync --require-hashes", binaries_only: true, review_changes: true}
  workflows:      {permissions: explicit, actions: lockfile_or_commit_sha, pull_request_target: forbidden_with_checkout, review: codeowners, self_hosted_on_public_repos: forbidden}
  artifacts:      {provenance: slsa_build_l2_or_better, verify_before_deploy: true, build_env_pins: SOURCE_DATE_EPOCH}
  sbom:           {format: cyclonedx-1.7, stored_with_release: true}
  vulnerabilities: {sources: [osv], priority: [kev, reachable, epss], window_days: {kev: 1, reachable: 14, other: 90}}
```

The window figures are placeholders for your own policy, not recommendations. Common mistakes: pinning versions and calling it locked; adding a second index "just for one package"; trusting a tag; granting the pipeline's token write access by default; treating a signature as a quality mark; keeping an SBOM nobody queries; and closing an advisory as "not affected" without writing down why.

## Explain it back

<details><summary>Explain to a colleague why a version pin is not enough, and what adds the missing guarantee.</summary>

A good explanation covers:
- A pin names a release, not bytes; a mirror or index can serve other bytes under the same name and version, and in my run the tampered code was installed and ran.
- Hash-checking mode compares the downloaded file with a hash in your own file; it refused the tampered copy even though the index page carried the new hash.
- The hash proves the file is the one you locked, not that it is good; the first lock is trust on first use.
- Review lockfile changes like code.

</details>

<details><summary>Explain dependency confusion and how you would prevent it.</summary>

A good explanation covers:
- An internal name also exists on a public index at a higher version, and a tool that searches both and prefers the highest installs the public one (my run: 99.0.0).
- Fixes: your own index only, an exact pin with a hash, or index priority with a first-index strategy.
- uv's traps: extra indexes outrank the default one, and `unsafe-best-match` is pip-like.
- Typosquatting is a different attack with a similar check: normalize names and compare with what you trust.

</details>

<details><summary>Explain what a signature or a provenance statement proves, and what it does not.</summary>

A good explanation covers:
- It proves a key holder signed a statement about a file, and the verifier checks the file's digest and a policy on builder and source.
- SLSA's levels describe resistance to tampering: L1 provenance exists, L2 signed by a hosted platform, L3 a hardened platform.
- My stand-in accepted a backdoored build from the trusted pipeline: signing says who, not whether the content is good.
- The key and the build platform become the assets to protect.

</details>

<details><summary>Explain how you would triage sixteen advisories for one service.</summary>

A good explanation covers:
- Merge duplicates by CVE and match them to the pinned versions; use CVSS (lecture 1) as severity, not risk.
- KEV is evidence of exploitation, EPSS a forecast; here none was in KEV and the highest EPSS was 0.039.
- Reachability decides the order: five of sixteen were reachable for Parcel; eleven were recorded as not affected with a reason.
- One upgrade per package cleared everything; record decisions as VEX and revisit them when the code changes.

</details>

## Interview questions

<details><summary>1. What is the software supply chain, and why is a lockfile part of defending it?</summary>

**Model answer.** Everything between a line of code someone wrote and what runs in production: dependencies and their dependencies, the source repository, the build pipeline, the package index, the install. For four direct dependencies, my lockfile had eight packages, so half of what ran was never named by us, and each package is a party we trust. A lockfile fixes every package to an exact version, and with hashes it fixes the bytes. Changes to it are reviewed like code.

**Common weak answer.** "It means we scan for vulnerabilities." Scanning is one downstream check; the chain is about who can change what runs, at every stage.

**Follow-up: Why does a charset package have 172 hashes?** A hash covers one distribution file, and a release has a file for every platform build, plus the source archive.

</details>

<details><summary>2. What is dependency confusion, and how do you prevent it?</summary>

**Model answer.** A build asks for an internal package name; a public index has the same name at a higher version; a tool that merges indexes and prefers the highest version installs the attacker's. I reproduced it with pip and two local indexes: the impostor 99.0.0 ran. I prevent it by having one index (an internal one that proxies the public one), by exact pins with hashes, and where a tool has index priority, by making sure ours wins. With uv I showed the trap: pip-style flags put the extra index above the default one, so the public package won until I listed our index first.

**Common weak answer.** "Use a private registry." Adding one without controlling the order, or in addition to a public index that is also searched, is exactly the setup that is attacked.

**Follow-up: Would hashes alone stop it?** Yes for a pinned version, since the impostor's file would not match, but an unpinned requirement cannot carry a hash.

</details>

<details><summary>3. How would you harden a GitHub Actions pipeline?</summary>

**Model answer.** Start by treating it as production: the runner holds the token and the secrets and runs strangers' code. Set explicit minimum token permissions. Lock third-party actions, with GitHub's workflow lockfile where the repository can adopt it or by pinning each to a full commit SHA, because tags can be moved, as in the tj-actions compromise. Never expand attacker-controlled text such as a pull request title into a shell command; pass it through an environment variable. Avoid `pull_request_target` and `workflow_run` with a checkout of the pull request's code. Keep secrets away from jobs that run untrusted code, keep them out of logs, require review for changes to the workflows, and keep self-hosted runners off public repositories. My linter flagged six problems in a typical v0.3 workflow and none in the hardened one.

**Common weak answer.** "Use the latest version of every action." Floating versions are what a moved tag exploits.

**Follow-up: What does pinning to a SHA not protect against?** An action that was malicious or vulnerable when you pinned it, and its own dependencies; it fixes what you run, not whether it is good.

</details>

<details><summary>4. What does artifact signing prove? What are SLSA's levels?</summary>

**Model answer.** A valid signature proves that the holder of a key signed this statement, and with a digest check, that it is about this file. It does not prove the content is good. My stand-in accepted a backdoored build from the trusted pipeline and refused a changed file, a statement for another file, a wrong key and an untrusted builder. SLSA 1.2's build levels: L1 provenance exists, easy to forge; L2 signed provenance from a hosted build platform, which protects against tampering after the build; L3 a hardened platform that protects against tampering during the build. Sigstore makes the signing practical with short-lived keys and a public log; I did not run it.

**Common weak answer.** "If it is signed we can trust it." Trust depends on who holds the key, how the build was run and what the verifier checks.

**Follow-up: Where does verification belong?** Before deploy, in an automated policy check with the expected builder and source, not by a person looking at a file.

</details>

<details><summary>5. What is an SBOM for, and what does it not tell you?</summary>

**Model answer.** It is an inventory of components in a machine-readable format, CycloneDX or SPDX. Its value is speed: when an advisory is published I can answer "are we affected, and where?" from data. In my run the SBOM matched the lockfile exactly, which also checks that what is installed is what was locked. It does not tell me whether a component is vulnerable or reachable, it had no hashes, and it covered only Python packages. Vulnerability decisions can be added to it as VEX statements.

**Common weak answer.** "It is a compliance document." It is only useful when it is generated for every release and queried.

**Follow-up: What does VEX add?** A statement per vulnerability with a state, such as not affected, and a justification, such as code not reachable, so the same finding is not raised again by every consumer.

</details>

<details><summary>6. A scanner reports sixteen advisories. How do you decide what to fix first?</summary>

**Model answer.** Merge duplicates, then ask four questions of each. Is it known to be exploited, which is the KEV catalog (none of mine were)? What does EPSS forecast (the highest was 0.039)? How severe is it, which is CVSS from lecture 1 and is severity and not risk? Can our code do what the flaw needs: five of sixteen were reachable through Parcel's design, eleven were not, and I recorded why. I fix the reachable ones this sprint, and since one upgrade per package clears all of them, the rest ride along with the next routine upgrade, through the lockfile and the hash check.

**Common weak answer.** "Fix the highest CVSS first." Severity ignores whether your code can reach the flaw, and the highest EPSS belonged to a flaw Parcel cannot reach.

**Follow-up: When does a "not affected" decision expire?** When the code changes such that the condition becomes possible, for example when the fetcher starts following redirects, so the decision lives with its reason.

</details>

<details><summary>7. Which controls would have stopped the xz backdoor, and which would not?</summary>

**Model answer.** The report says part of the backdoor was only in the release tarballs, not in the repository. A version pin or a hash of that tarball would not help, because it pins the malicious release. A signature from the project's keys would not help either. Rebuilding from the repository and comparing would catch the tarball-only part, which is the case for reproducible builds, and an SBOM would not detect it but would show which systems carried the versions once it was known. Nothing here stops a trusted maintainer publishing a backdoor. It was found by a person noticing odd CPU use and valgrind errors, which is an argument for baselines and logs. That table is my reading of the controls, not the report's.

**Common weak answer.** "SBOMs and signing would have prevented it." They would not have; they help response and provenance, not trust in an author.

**Follow-up: What would you change in a project that depends on a single maintainer?** Reduce the surface rather than hope: pin and review updates, build from source in a controlled pipeline, compare with the repository, and watch for behavior changes.

</details>

## Check yourself

<details><summary>You pin `parcel-thumbs==1.0.0` and a mirror serves a changed file under that name and version. What happens, and what would have stopped it?</summary>The changed file installs, because the pin names a release and not bytes. Hash-checking mode (`--require-hashes` with a hash in your requirements file) would have refused it, since pip compares the download with the hash you locked and not with the index page.</details>

<details><summary>Your build uses `--index-url internal --extra-index-url public` with uv. Which index wins, and how do you make yours win?</summary>The public one, because in uv extra indexes outrank the default index and the default has the lowest priority. List your own index first with `--index` and make the public one the default (`--default-index`), or use only your own index.</details>

<details><summary>A workflow runs `echo "${{ github.event.pull_request.title }}"` in a step. What is wrong, and what is the fix?</summary>The title is attacker-chosen text expanded into a shell command: injection, as in lecture 5. Put the expression in an environment variable and use the variable in the script.</details>

<details><summary>A signed build from your trusted pipeline passes every check and is backdoored. What does that show?</summary>A signature and provenance prove who built what from which source, not that the content is good. A compromised source or maintainer produces valid, signed artifacts, so the checks narrow the paths and do not replace review.</details>

<details><summary>Sixteen advisories apply and none is in KEV. How do reachability and the upgrade plan fit together?</summary>Reachability sets the order: the flaws your code can trigger go this sprint, the others are recorded as not affected with a reason. One upgrade per package clears all sixteen, so the rest join the next routine upgrade, which still goes through the lockfile diff and the hash check.</details>

## References
