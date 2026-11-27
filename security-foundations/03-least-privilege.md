---
format: 2
course: security-foundations
order: 3
slug: least-privilege
title: Least privilege
promise: Give each part of a system only the actions, objects and time it needs for one job, measure how much a compromise of that part can then reach, and use handles, narrow roles and row-level rules to enforce it.
visibility: public
video: false
minutes: 55
objectives:
  - "State the principle of least privilege and name its four dials: actions, objects, time and holder."
  - Count what a compromised component can reach under three permission designs and compare them.
  - Explain the confused deputy problem, show it in a server-side request forgery against a metadata service, and say why passing a handle is safer than passing a name.
  - Split a large power, such as root or a database owner, into the pieces a component actually uses, and enforce a per-object rule in the database with row-level security.
  - Propose a smaller policy from a log of granted versus used permissions, and name what the log cannot tell you.
prerequisites: [assets-and-threat-models, authentication-and-authorization]
sources:
  - { id: SaltzerSchroeder, title: "The Protection of Information in Computer Systems (Saltzer and Schroeder, Proceedings of the IEEE, 1975)", url: "https://web.mit.edu/Saltzer/www/publications/protection/", used_for: "least privilege, separation of privilege and least common mechanism, as design principles" }
  - { id: NIST80053, title: "NIST SP 800-53 Rev. 5.2.0, control AC-6 Least Privilege (OSCAL catalog of the controls, last modified 2026-10-22; read 2026-11-24)", url: "https://github.com/usnistgov/oscal-content/blob/main/nist.gov/SP800-53/rev5/json/NIST_SP-800-53_rev5_catalog.json", used_for: "the control statement for AC-6 and the titles of enhancements AC-6(2), (9) and (10)" }
  - { id: Hardy, title: "The Confused Deputy, or why capabilities might have been invented (Norm Hardy, Operating Systems Review 22(4), 1988), as reproduced at cap-lore.com and read from the Internet Archive copy", url: "http://www.cap-lore.com/CapTheory/ConfusedDeputy.html", used_for: "the compiler story, the two sources of authority, the capability solution" }
  - { id: LinuxCaps, title: "capabilities(7), Linux man-pages 6.19 (2026-02-08)", url: "https://man7.org/linux/man-pages/man7/capabilities.7.html", used_for: "capabilities as units of superuser power; bounding and ambient sets; CAP_NET_BIND_SERVICE; CAP_SYS_ADMIN as overloaded" }
  - { id: AWSIAM, title: "Security best practices in IAM, AWS documentation (read 2026-11-24)", url: "https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html", used_for: "start broad and reduce; policy generation from access activity; review of unused permissions; temporary credentials" }
  - { id: AWSEval, title: "Policy evaluation logic, AWS IAM User Guide (read 2026-11-26)", url: "https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html", used_for: "identity and resource policies combine as a union within an account; a permissions boundary intersects; an explicit deny overrides an allow" }
  - { id: PGPriv, title: "PostgreSQL 19 documentation, section 5.9 Privileges", url: "https://www.postgresql.org/docs/19/ddl-priv.html", used_for: "owner rights, the list of privileges, the default that only the owner can act, and PUBLIC" }
  - { id: PGRLS, title: "PostgreSQL 19 documentation, section 5.10 Row Security Policies (read 2026-11-26; the demo ran on 16.2)", url: "https://www.postgresql.org/docs/19/ddl-rowsecurity.html", used_for: "default-deny when no policy exists; owner, superuser and BYPASSRLS exemptions; FORCE ROW LEVEL SECURITY; referential integrity checks bypass row security" }
  - { id: OWASPAuthz, title: "OWASP Authorization Cheat Sheet (read 2026-11-24)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html", used_for: "least privilege applied horizontally and vertically; granting later is easier than revoking" }
  - { id: IMDS, title: "Use the Instance Metadata Service to access instance metadata, Amazon EC2 User Guide (read 2026-11-26)", url: "https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html", used_for: "IMDSv2 as a session-oriented method with a PUT for a token; instances can be set to accept IMDSv2 only" }
  - { id: IMDSBlog, title: "Add defense in depth against open firewalls, reverse proxies, and SSRF vulnerabilities with enhancements to the EC2 Instance Metadata Service (Colm MacCarthaigh, AWS Security Blog, 19 November 2019)", url: "https://aws.amazon.com/blogs/security/defense-in-depth-open-firewalls-reverse-proxies-ssrf-vulnerabilities-ec2-instance-metadata-service/", used_for: "why a PUT plus a session token beats a static header; AWS's analysis of SSRF vulnerabilities that set arbitrary headers" }
  - { id: OWASPSSRF, title: "OWASP Server-Side Request Forgery Prevention Cheat Sheet (read 2026-11-26)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html", used_for: "allowlist where possible; deny-list as a last resort; disable redirects; validate resolved addresses against DNS rebinding" }
  - { id: S3Presign, title: "Sharing objects with presigned URLs, Amazon S3 User Guide (read 2026-11-26)", url: "https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html", used_for: "presigned URLs as bearer tokens limited by the creator's permissions; expiry rules; creation is local, so S3 records no issuance event" }
  - { id: Botocore, title: "boto3 and botocore 1.44.12 (PyPI releases; installed and run 2026-11-26)", url: "https://pypi.org/project/boto3/", used_for: "generate_presigned_url and the S3SigV4QueryAuth signer used by the demo" }
  - { id: DockerRun, title: "Docker Engine documentation: Running containers, runtime privilege and Linux capabilities (docs.docker.com, read 2026-11-26), and Docker Engine 20.10 release notes", url: "https://docs.docker.com/engine/containers/run/", used_for: "the 14 default capabilities; since Engine 20.10 a default sysctl lets processes bind privileged ports with no capability" }
checked: 2026-11-26
---
## In brief

Imagine a building with one master key that opens every door, and a cleaner who carries it. For a year nothing goes wrong. Then the cleaner loses the key on a bus.

Now imagine the same building where the cleaner has a card that opens only the cleaning cupboard and the corridors, and only between six and nine in the evening. Losing that card is an annoyance. Nobody reaches the records room, the safe, or the server closet.

The key and the card do the same work on an ordinary day. The only difference is what happens on a bad day. The idea of **least privilege** is to design for the bad day: give each person, and each part of a program, the smallest set of powers that lets it do its job, and nothing more.

The question to ask of any part of a system is not "will this be attacked?" It is "if this part is taken over, what can the attacker do from there?" A part that only needs to read one file should not hold a key that can delete every file. A part that must run for ten seconds should not hold a key that works for a year.

This does not mean giving people too little. A cleaner who cannot enter the cupboard cannot clean. And nobody sizes the card right the first time: the real size of the job is found by watching, and least privilege is a direction a system moves in, not a state it reaches.

Where the analogy breaks: a cleaner's card is checked by a lock that cannot be talked into anything. Software parts are often asked to do things by other parts, and a part with a big key can be tricked into using it on someone else's behalf, without anyone stealing anything. So the size of the key matters even when no key is ever lost.

## 1. What the principle is for

The **principle of least privilege** says every program and every user should operate with the least set of privileges necessary to complete the job [SaltzerSchroeder]. Saltzer and Schroeder, in 1975, give two reasons. It limits the damage that can result from an accident or error. And it reduces the number of potential interactions among privileged programs to the minimum, so that if a question arises about misuse of a privilege, the number of programs to audit is small. They add a useful way to read it: if a mechanism can provide firewalls, least privilege tells you where to install them [SaltzerSchroeder]. NIST's control AC-6 states the same thing for modern systems: allow only authorized accesses, for users and for processes acting on their behalf, that are necessary to accomplish assigned organizational tasks [NIST80053].

Notice what is not in either statement: a promise that the part will not be attacked. Least privilege is a containment principle. It assumes some parts will fail, and it sizes the failure. Its payoff is not on the normal day but on the day something is compromised: the attacker inherits exactly what the compromised part could do, and no more.

Three neighbors are easy to confuse with it. **Separation of privilege** says a mechanism that needs two keys is more robust than one that opens for a single key, because then no single accident, deception or breach of trust is enough [SaltzerSchroeder]. **Defense in depth** puts several independent walls in the way. And NIST's AC-6 enhancements add logging the execution of privileged functions and preventing non-privileged users from executing them [NIST80053]. Least privilege makes each wall smaller; the others add walls and eyes.

The principle gives no stopping rule. AWS describes the path as starting broad while you learn what a workload needs and working toward least privilege as the use case matures [AWSIAM]. The honest reading is that every real system is somewhere on the way, and the useful questions are about direction: is the reach of each component shrinking, and does a new feature start narrow? NIST's AC-6 says "necessary to accomplish assigned organizational tasks" [NIST80053], and the necessary set depends on a definition of the task that someone must write down.

## 2. Four dials

A grant of power is not one thing. It has four dials, and each can be turned down.

| Dial | The question | Parcel's thumbnailer, tightened |
|---|---|---|
| Actions | What operations? | read and write, not delete or list |
| Objects | On which things? | one upload and one thumbnail, not the store |
| Time | For how long? | 60 seconds, not a year |
| Holder | Who or what may use it? | this job's process, not any process on the host |

The Agent Systems lecture on access brokers uses almost the same four axes, called audience, scope, lifetime and holder, for tokens that an agent carries. The idea is the same one. Here it is applied to any component and any kind of credential.

Of the four, time is the one that costs the least to turn. AWS's guidance recommends that human users reach the platform with temporary credentials through federation, and that workloads use temporary credentials through roles instead of long-term access keys [AWSIAM]. A short-lived credential limits the damage of a leak without anyone having to decide which actions are necessary. The price is the machinery to issue and renew them, and the discipline that the code which renews them is itself small and protected. Nothing here says how short is short enough; 60 seconds in the thumbnailer example is a choice that fits a job lasting a few seconds.

## 3. Ask what a compromise reaches

The first lecture ended with a finding: if the thumbnailer is compromised, it reaches the file store, which holds every user's files. Least privilege is the answer to that finding. For each component, write down what it must do, and then what it must not be able to do. Parcel's list:

| Component | Must be able to | Must not be able to |
|---|---|---|
| API | read and write rows of files and grants; add objects to the file store; append to the log | change the schema; read old log entries |
| Thumbnailer | read one upload; write one thumbnail | touch the database; reach other files; send mail |
| Backup job | read the database | change or delete anything |
| Migration job | change the schema, when deploying | run at any other time |
| Log writer | append events | read or edit earlier events |

Two rows deserve a second look. The log writer can append but not edit, which keeps the audit trail trustworthy even if the writer is taken over. And the migration job is a separate identity from the API, so that the account the web app uses all day cannot also drop tables.

## 4. Counting reach

A vague worry ("the thumbnailer has too much access") becomes a number you can lower and test. The model is Parcel with 10,000 files and 10,000 thumbnails: 20,002 objects counting two folders, and four actions (read, write, delete, list), so 80,008 possible pairs. A design is a function that answers "may this holder do this action to this object at this time?" The **reach** is the number of pairs for which it says yes at time zero. The seven attempts are what a compromised thumbnailer might try; the table shows which design stops each. The program uses only the standard library. Every program in this lecture runs on its own, in any order; the later ones need packages named where they appear.

```python
# What can a compromised thumbnailer do? Count the (action, object) pairs each design lets it use.
N_FILES = 10_000
ACTIONS = ("read", "write", "delete", "list")
OBJECTS = [f"files/{i}" for i in range(N_FILES)] + [f"thumbs/{i}.png" for i in range(N_FILES)] + ["files/", "thumbs/"]

def design1(action, obj, t):           # one credential for the whole store
    return True

def design2(action, obj, t):           # read the uploads, write the thumbnails
    return (action == "read" and obj.startswith("files/") and obj != "files/") or \
           (action == "write" and obj.startswith("thumbs/") and obj != "thumbs/")

def design3(action, obj, t):           # a grant made for job 17: two objects, 60 seconds
    return t < 60 and (action, obj) in {("read", "files/17"), ("write", "thumbs/17.png")}

DESIGNS = (design1, design2, design3)
reach = [sum(d(a, o, 0) for a in ACTIONS for o in OBJECTS) for d in DESIGNS]
print("reach (pairs):", *reach)
print(f"design 1 over design 3: {reach[0] // reach[2]:,} times")

attempts = [                           # what a compromised thumbnailer tries; t = seconds since the job began
    ("read the file it was asked to resize", "read",   "files/17",      5),
    ("write the thumbnail",                  "write",  "thumbs/17.png", 5),
    ("read a neighbor's file",               "read",   "files/18",      5),
    ("overwrite the original",               "write",  "files/17",      5),
    ("delete the original",                  "delete", "files/17",      5),
    ("list the whole store",                 "list",   "files/",        5),
    ("read its file again after the job",    "read",   "files/17",      61),
]
print()
for name, a, o, t in attempts:
    print(f"{name:38}", *(f"design {i}: {'yes' if d(a, o, t) else 'no ':3}" for i, d in enumerate(DESIGNS, 1)))
print("allowed:", *(sum(d(a, o, t) for _, a, o, t in attempts) for d in DESIGNS), "of", len(attempts))
```

Output:

```text
reach (pairs): 80008 20000 2
design 1 over design 3: 40,004 times

read the file it was asked to resize   design 1: yes design 2: yes design 3: yes
write the thumbnail                    design 1: yes design 2: yes design 3: yes
read a neighbor's file                 design 1: yes design 2: yes design 3: no 
overwrite the original                 design 1: yes design 2: no  design 3: no 
delete the original                    design 1: yes design 2: no  design 3: no 
list the whole store                   design 1: yes design 2: no  design 3: no 
read its file again after the job      design 1: yes design 2: yes design 3: no 
allowed: 7 4 2 of 7
```

![[diagram: 03-reach | What a compromised thumbnailer may use under three designs. The count falls by a factor of 40,004 from the first design to the third.]]

Design 1, one credential for the whole store, offers 80,008 pairs. Design 2, read the uploads folder and write the thumbnails folder, offers 20,000. Design 3, a grant for one job (read file 17, write thumbnail 17, 60 seconds), offers 2. Design 1 offers 40,004 times the reach of design 3. A compromised thumbnailer then tries seven things. Under design 1 all seven succeed. Under design 2, four succeed. Under design 3, two succeed: the read and the write the job needed. The tries that fail under design 3 include reading a neighbor's file, overwriting the original, deleting it, listing the store, and reading the same file again 61 seconds after the job began.

Design 2 is still too much. The thumbnailer can read every upload, and reading is the confidentiality property for the file store: a compromised thumbnailer can send every user's files wherever it can reach. Design 2 removes the ability to damage files, but not the ability to disclose them. Design 3 removes both by tying the grant to one object.

One property of this model needs care. The function that says "no" must not run inside the thumbnailer. A compromised thumbnailer cannot be trusted to check its own grant. In design 3 the check lives in whatever hands out the file: a broker, the file service, or the operating system. The Agent Systems lecture on access brokers builds that component for an agent's credentials, with a token that carries audience, scope and lifetime and a service that validates it on every request; the same shape works here.

The reach metric is crude: it treats a read of one object and a delete of another as equal. A better weighting would score each pair by the harm of misuse, and the count says nothing about how likely a compromise is, what the attacker could do with the pairs that remain, or what the data is worth. These counts come from my own model of Parcel. Even so, the count has done its job, which is to make a vague worry into a number you can lower, test and watch.

## 5. Why big powers are dangerous even without theft

A part with broad authority can be talked into using it for someone else. Norm Hardy told the classic story in 1988. A compiler at a timesharing company wrote usage statistics to a file in its own directory, and the system let it do so because the compiler held a license for that directory. A user asked the compiler to write its debugging output to a file name the user supplied, and supplied the name of the billing file. The compiler opened it with its own license, and the billing information was lost [Hardy]. Nobody had broken a lock.

Hardy calls the compiler a **confused deputy**: it runs with authority from two sources, its invoker and its own license, and has no way to keep them apart. When it wrote statistics it meant to use its own authority, and when it wrote the user's output it meant to use the user's [Hardy]. Parcel has the same shape. The API passes the thumbnailer a file name. If the thumbnailer opens that name with a store-wide credential, a name chosen by a user is resolved with the thumbnailer's power.

![[diagram: 03-deputy | Left: a name passed to a deputy with broad authority. Right: a handle that both names one file and carries permission to use it.]]

Hardy's fix is to pass a **capability**, a handle that both identifies an object and authorizes using it. The deputy is given a handle for the statistics file and uses it for statistics. It uses a handle supplied by the invoker for the invoker's output. It needs no file names at all [Hardy]. For Parcel this means the API checks that the user may read file 18, opens it, and gives the thumbnailer the open handle. The thumbnailer never sees a name it could resolve to anything else.

What the story shows is narrower than the slogans around it. The compiler misused authority it held for its own job, its home files license, while serving someone else's request, and a design that passes the authority along with the request avoids that [Hardy]. Hardy argues that access lists do not solve the confused deputy problem, and leaves the proof as an exercise for the reader. He also writes that capabilities must be the foundation of a system and that bolting them onto traditional mechanisms can suffer the disadvantages of both [Hardy]. These are claims by one designer of a capability system, based on one story and his experience building such systems, and the sources I opened do not settle them for modern systems. Linux capabilities, in section 8, are a different thing from Hardy's capabilities: they split one process's privileges into units and do not name objects. The shared word hides a real difference.

## 6. A deputy in the cloud: server-side request forgery

The compiler story has a modern, common form. A feature such as "paste a URL and Parcel shows a preview" makes the server fetch an address that a stranger chose. The server's network position is its authority: it can reach things the stranger cannot, such as internal services. This is **server-side request forgery (SSRF)**, and it is a confused deputy: the fetch runs with the server's reach to serve someone else's request. OWASP's cheat sheet describes the defenses: where the destinations are known, allowlist them; a deny-list of bad addresses is a last resort; do not follow redirects, which can bypass the input check; and validate the addresses that a name resolves to, because an allowed domain name alone does not prevent DNS rebinding [OWASPSSRF].

The target in the cloud is the instance metadata service. A cloud server can ask a service at a fixed local address for the temporary credentials of the role it runs as. With the first version of the AWS service, a plain request returns them. The second version, IMDSv2, is session-oriented: software first sends an HTTP PUT with a header naming a lifetime to get a token, and then sends the token in a header with each request [IMDS]. AWS's 2019 post explains the design. Requiring a static header stops only an SSRF that lets the attacker control just the URL, and AWS's analysis found many SSRF flaws that let the attacker set arbitrary headers. A PUT to start a session, then the token on later requests, is always strictly more effective than a static header, and in AWS's analysis it protects against the vast majority of SSRF vulnerabilities [IMDSBlog]. An instance can be set to accept IMDSv2 only [IMDS].

The program models all of this on loopback, with three small servers on ports 48601, 48602 and 48603: a metadata service in either mode, Parcel's preview route, and a stand-in for an image host that Parcel is allowed to fetch from. The keys are made up at run time. The attacker only talks to the preview route. This is my model of the pattern, and it is not AWS's code.

```python
# A confused deputy in the cloud, on loopback. Ports 48601 (a metadata service) and 48602 (Parcel's "preview a URL" route) belong to this lecture;
# 48603 stands in for an image host that Parcel is allowed to fetch from. All of it is MY MODEL of the pattern described in AWS's IMDSv2 post.
import http.client, http.server, json, secrets, threading, urllib.parse as up

META, PREVIEW, IMAGES = 48601, 48602, 48603
ROLE_KEYS = {"AccessKeyId": "ASIA" + secrets.token_hex(6).upper(), "SecretAccessKey": secrets.token_hex(20)}   # made up at run time
STATE = {"imds": "v1", "fetcher": "any URL"}
TOKENS = set()

class Base(http.server.BaseHTTPRequestHandler):
    def log_message(self, *a): pass
    def reply(self, code, body=""):
        self.send_response(code); self.end_headers(); self.wfile.write(body.encode())

class Metadata(Base):                                           # the instance metadata service: reachable only from this machine
    def do_PUT(self):
        token = secrets.token_hex(8); TOKENS.add(token); self.reply(200, token)
    def do_GET(self):
        if STATE["imds"] == "v2" and self.headers.get("X-aws-ec2-metadata-token") not in TOKENS:
            return self.reply(401)                              # IMDSv2: every request needs the session token
        self.reply(200, json.dumps(ROLE_KEYS))

class Images(Base):                                             # the allowlisted image host
    def do_GET(self): self.reply(200, "image bytes")

class Preview(Base):                                            # Parcel: "paste a URL, we fetch it and show it"
    def do_GET(self): self.preview()
    do_POST = do_GET
    def preview(self):
        q = dict(up.parse_qsl(up.urlsplit(self.path).query)); target = up.urlsplit(q["url"])
        if STATE["fetcher"] == "allowlist" and (target.hostname, target.port) != ("127.0.0.1", IMAGES):
            return self.reply(403, "destination not allowed")
        headers = {k: v for k, v in self.headers.items() if k.lower().startswith("x-aws")} if STATE["fetcher"] == "forwards" else {}
        method = q.get("method", "GET") if STATE["fetcher"] == "forwards" else "GET"
        c = http.client.HTTPConnection(target.hostname, target.port)
        c.request(method, target.path, headers=headers); r = c.getresponse(); self.reply(r.status, r.read().decode())

for port, handler in ((META, Metadata), (PREVIEW, Preview), (IMAGES, Images)):
    threading.Thread(target=http.server.ThreadingHTTPServer(("127.0.0.1", port), handler).serve_forever, daemon=True).start()

def attacker(path, **headers):                                  # a stranger who can only talk to Parcel's public route
    c = http.client.HTTPConnection("127.0.0.1", PREVIEW)
    c.request("POST" if "method=" in path else "GET", path, headers=headers); r = c.getresponse(); return r.status, r.read().decode()

def steal():
    target = up.quote(f"http://127.0.0.1:{META}/latest/meta-data/iam/security-credentials/parcel-role", safe="")
    status, body = attacker(f"/preview?url={target}")
    if STATE["fetcher"] == "forwards":                          # this fetcher lets the caller choose the method and the headers
        put = up.quote(f"http://127.0.0.1:{META}/latest/api/token", safe="")
        token = attacker(f"/preview?method=PUT&url={put}")[1]
        status, body = attacker(f"/preview?method=GET&url={target}", **{"X-aws-ec2-metadata-token": token})
    return status, ROLE_KEYS["SecretAccessKey"] in body

print(f"{'metadata service':18}{'preview route':36}attacker's request  got the role's keys?")
for imds, fetcher, label in (("v1", "any URL", "fetches any URL"), ("v2", "any URL", "fetches any URL, GET only"),
                             ("v2", "forwards", "forwards method and headers"), ("v1", "allowlist", "allowlist of destinations")):
    STATE.update(imds=imds, fetcher=fetcher)
    status, leaked = steal()
    print(f"{'IMDS ' + imds:18}{label:36}answered {status}          {'YES' if leaked else 'no'}")
```

Output:

```text
metadata service  preview route                       attacker's request  got the role's keys?
IMDS v1           fetches any URL                     answered 200          YES
IMDS v2           fetches any URL, GET only           answered 401          no
IMDS v2           forwards method and headers         answered 200          YES
IMDS v1           allowlist of destinations           answered 403          no
```

![[diagram: 03-ssrf-matrix | Four combinations of a metadata service and a preview route, from the program's output. An outcome where the role's keys leaked is drawn in the alert color; an outcome stopped by a check is drawn in the control color. The servers are the author's model.]]

Row 1 is the confused deputy: Parcel fetches an address a stranger chose and returns what is there, so the role's keys leave through a public route. Row 2 is IMDSv2 doing its job against an SSRF that controls only the URL: a GET with no token gets a 401. Row 3 is AWS's caveat, run: when the fetcher forwards the caller's method and headers, the attacker makes the PUT, gets a token and uses it, so the session design does not help. Row 4 is the fix that does not depend on the metadata service at all: an allowlist of destinations, so the request never leaves for the metadata address. The lessons for least privilege are two. First, the role behind the metadata service should itself be narrow: keys that can read one bucket prefix are a smaller prize than keys that can do everything. Second, a defense on the far side of a deputy is depth; the deputy's own check is the fix. I modeled the fetcher and the service in a few lines and did not test a real cloud instance, a DNS-rebinding attack or redirects. Lecture 5 builds the destination check itself, with redirects and a simulated rebinding.

## 7. Capabilities you can hand over: the presigned URL

Section 5 said that a capability is a handle that names an object and carries the right to use it. Cloud storage has a widely used one: the **presigned URL**. The server signs a URL for one object and one method with its own credentials, with an expiry, and hands it to someone else, who then needs no account. Amazon S3's documentation describes it as granting time-limited access to an object, and says plainly that presigned URLs are bearer tokens that grant access to those who possess them, and that their capabilities are limited by the permissions of the user who created them [S3Presign]. That is design 3 of section 4 as a product: one object, one action, 60 seconds.

The program signs a URL with boto3 and botocore 1.44.12 [Botocore], with made-up credentials, no network and a fixed clock for a repeatable output. The `verify` function is my model of what the storage service does: it checks the clock, signs the same request with the secret using botocore's own signer, and compares. Then it asks which of twelve (method, object) pairs the one URL opens.

```python
# A presigned URL is a capability: one object, one method, a short life. botocore 1.44.12 signs it locally; no network, no real account.
import datetime, urllib.parse as up
import boto3, botocore, botocore.auth
from botocore.auth import S3SigV4QueryAuth
from botocore.awsrequest import AWSRequest
from botocore.config import Config
from botocore.credentials import Credentials

UTC = datetime.timezone.utc
T0 = datetime.datetime(2026, 11, 26, 12, 0, 0, tzinfo=UTC)
botocore.auth.get_current_datetime = lambda: T0                 # a fixed clock (test only), so that the output is the same on every run
CREDS = Credentials("MADE-UP-KEY-ID", "made-up-secret-for-this-demo")
s3 = boto3.client("s3", region_name="us-east-1", aws_access_key_id=CREDS.access_key, aws_secret_access_key=CREDS.secret_key,
                  config=Config(signature_version="s3v4"))
url = s3.generate_presigned_url("get_object", Params={"Bucket": "parcel-uploads", "Key": "files/17"}, ExpiresIn=60)
q = dict(up.parse_qsl(up.urlsplit(url).query))
print("host and path:", up.urlsplit(url).netloc, up.urlsplit(url).path)
print("signed parameters:", {k: v for k, v in q.items() if k not in ("X-Amz-Signature", "X-Amz-Credential")})

def verify(url, method, now):
    """What the storage service does: check the clock, then sign the same request with the secret and compare."""
    p = up.urlsplit(url); q = dict(up.parse_qsl(p.query)); presented = q.pop("X-Amz-Signature")
    issued = datetime.datetime.strptime(q["X-Amz-Date"], "%Y%m%dT%H%M%SZ").replace(tzinfo=UTC)
    if now > issued + datetime.timedelta(seconds=int(q["X-Amz-Expires"])):
        return "refused: expired"
    botocore.auth.get_current_datetime = lambda: issued
    req = AWSRequest(method=method, url=f"{p.scheme}://{p.netloc}{p.path}")
    S3SigV4QueryAuth(CREDS, "s3", "us-east-1", expires=int(q["X-Amz-Expires"])).add_auth(req)
    ok = dict(up.parse_qsl(up.urlsplit(req.url).query))["X-Amz-Signature"] == presented
    return "accepted" if ok else "refused: signature does not match"

sec = datetime.timedelta(seconds=1)
cases = [("holder, GET, 30 s later", url, "GET", 30),
         ("holder, GET, 61 s later", url, "GET", 61),
         ("holder, PUT with the same URL", url, "PUT", 30),
         ("holder edits the key to files/18", url.replace("files/17", "files/18"), "GET", 30),
         ("holder edits the expiry to 3600 s", url.replace("X-Amz-Expires=60", "X-Amz-Expires=3600"), "GET", 30),
         ("another person with the same URL", url, "GET", 30)]
for label, u, method, t in cases:
    print(f"{label:36} {verify(u, method, T0 + t * sec)}")
pairs = [(m, k) for m in ("GET", "PUT", "DELETE", "HEAD") for k in ("files/17", "files/18", "thumbs/17.png")]
usable = [(m, k) for m, k in pairs if verify(url.replace("files/17", k), m, T0 + 30 * sec) == "accepted"]
print("(method, object) pairs the URL opens, of", len(pairs), "tried:", usable)
```

Output:

```text
host and path: parcel-uploads.s3.amazonaws.com /files/17
signed parameters: {'X-Amz-Algorithm': 'AWS4-HMAC-SHA256', 'X-Amz-Date': '20261126T120000Z', 'X-Amz-Expires': '60', 'X-Amz-SignedHeaders': 'host'}
holder, GET, 30 s later              accepted
holder, GET, 61 s later              refused: expired
holder, PUT with the same URL        refused: signature does not match
holder edits the key to files/18     refused: signature does not match
holder edits the expiry to 3600 s    refused: signature does not match
another person with the same URL     accepted
(method, object) pairs the URL opens, of 12 tried: [('GET', 'files/17')]
```

![[diagram: 03-capability-url | The anatomy of a presigned URL. The object, the method, the expiry and the signer are all covered by the signature, so the holder can use the URL but cannot widen it. Whoever holds it can use it.]]

One URL opens one pair of twelve tried, for 60 seconds: the method and the path are covered by the signature, and so is the expiry, so editing any of them fails. That is what a capability gives. Two limits come with it. The last case is the bearer property: nothing asks who is holding the URL, so a leaked URL is as good as the file until it expires. And the URL cannot carry more authority than the credentials that signed it. The documentation says so, and it adds two operational points I did not run: a URL signed with role credentials expires when the role session expires, even if a longer expiry was requested, and creating a URL happens locally, so S3 records no issuance event. Its advice is to record who a URL was issued for, with the bucket, key, operation and expiry, and to use one role session per issuance [S3Presign].

That last point is the least-privilege habit to keep. A capability makes the grant small and removes the need for the thumbnailer to hold anything; it also moves the audit trail to the issuer, which must write it down. And what the issuer's credentials can do still bounds what any URL can do, which is why the signing role in a real deployment should itself be narrow. Cloud policies combine in ways worth knowing: AWS evaluates identity-based and resource-based policies in the same account as a union, a permissions boundary as an intersection, and in all of them an explicit deny overrides an allow [AWSEval]. So a boundary is a ceiling, like the reach limit of section 4, that no later grant can raise.

## 8. Split the big powers: Linux capabilities

Some systems ship with one huge power. Linux root is the best-known. Since Linux 2.2 the kernel has divided superuser privileges into units called **capabilities**, which can be independently enabled and disabled, per thread [LinuxCaps]. A web server that only needs to listen on port 80 can hold one capability, `CAP_NET_BIND_SERVICE`, which allows binding to ports below 1024, instead of all of root [LinuxCaps].

The man page describes several sets. The **bounding set** limits the capabilities that can be gained during an `execve`. The **ambient set** holds capabilities that are preserved across an `execve` of a program that is not privileged, and the invariant is that no capability can be ambient unless it is both permitted and inheritable [LinuxCaps]. That is why starting an unprivileged child with one capability needs three settings. The command `setpriv` sets them from the command line. The program below runs on Linux as root, outside a container. (Inside a default Docker container, root starts with only 14 capabilities, and since Engine 20.10 Docker sets a default that lets processes bind ports below 1024 without any capability, so the port test would show nothing [DockerRun].) It probes two operations, first as root with every capability, then in a child that keeps one, then in a child that keeps none.

```python
# Linux only; run as root outside a container. Tries two privileged operations with full root power,
# then again in a child that keeps one capability, and in a child that keeps none.
import os, socket, subprocess, sys, tempfile

def effective_caps():
    for line in open("/proc/self/status"):
        if line.startswith("CapEff:"):
            return bin(int(line.split()[1], 16)).count("1")

def probe():
    results = []
    try:
        socket.socket().bind(("127.0.0.1", 80)); results.append("bind port 80: allowed")
    except PermissionError:
        results.append("bind port 80: denied")
    except OSError as e:
        results.append(f"bind port 80: {e.strerror}")
    with tempfile.NamedTemporaryFile() as f:
        try:
            os.chown(f.name, 12345, 12345); results.append("chown a file: allowed")
        except PermissionError:
            results.append("chown a file: denied")
    print(f"uid {os.getuid()}, effective capabilities {effective_caps()} |", " | ".join(results), flush=True)

if sys.argv[1:] == ["probe"]:
    probe()
else:
    probe()                                     # as root: every capability
    source = open(__file__).read()              # the child gets the code on its command line, so the file need not be readable by it
    drop = ["setpriv", "--reuid=65534", "--regid=65534", "--clear-groups"]
    for keep in ("+net_bind_service", ""):
        caps = [f"--inh-caps=-all{',' + keep if keep else ''}", f"--ambient-caps={keep or '-all'}", f"--bounding-set=-all{',' + keep if keep else ''}"]
        subprocess.run(drop + caps + [sys.executable, "-c", source, "probe"], check=True)
```

Output recorded on the author's machine (Ubuntu under WSL2, kernel 6.6.114). This block needs root and was not re-run in the 26 November revision of this lecture; an independent check ran it three times earlier on the same machine and got the same lines:

```text
uid 0, effective capabilities 41 | bind port 80: allowed | chown a file: allowed
uid 65534, effective capabilities 1 | bind port 80: allowed | chown a file: denied
uid 65534, effective capabilities 0 | bind port 80: denied | chown a file: denied
```

A root process on that kernel holds 41 capabilities. A child started with one binds port 80 and fails to change a file's owner, so the reach shrinks from 41 to 1. The 41 is the number of capabilities on that kernel; another kernel, or a container that starts with fewer, shows another number. The third line is the control: a child with no capability is refused port 80 on this machine, so the second line really does show what one capability buys. The child runs as the unprivileged user `nobody` (uid 65534), and it still binds a port below 1024, the one thing it was given the power to do.

![[diagram: 03-capabilities | The 41 capabilities of a root process on that kernel, numbered. The web server keeps number 10, net_bind_service.]]

A warning from the man page itself applies when you choose which capability to keep. `CAP_SYS_ADMIN` covers a vast proportion of the existing capability checks, and the page says it "can plausibly be called 'the new root'" and advises not to choose it if you can possibly avoid it [LinuxCaps]. A container configured with it has given back most of what the split was meant to take away. A short permission list that includes one broad permission is a long list in disguise. The same reasoning applies to a wildcard over actions or resources; that extension is mine, not a quotation from the sources. The check is to ask of each permission, "what is the most I could do with this if I were hostile?", and not to read its name. NIST's AC-6(2), non-privileged access for nonsecurity functions, and AC-6(10), preventing non-privileged users from executing privileged functions, name the direction of the fix: people and programs use ordinary accounts for ordinary work [NIST80053].

## 9. Database roles, and the rule in the table

The same split applies to a database. In PostgreSQL the creator of a table owns it, the right to modify or destroy an object is inherent in being its owner, and anyone else starts with no access until privileges are granted [PGPriv]. So Parcel's API should connect as a role that does not own the tables. This program starts a throwaway PostgreSQL server (it uses the `pgserver` and `psycopg` packages) and creates four roles: an owner for the tables, an API role, a backup role and a stranger with nothing. It grants only what each needs, and then tries nine operations. It uses `SET ROLE` from the setup session to act as each role in turn, which is enough to test grants. An application would instead log in as its own role.

```python
import pathlib, tempfile
import pgserver, psycopg

server = pgserver.get_server(pathlib.Path(tempfile.mkdtemp()), cleanup_mode="delete")   # a throwaway PostgreSQL
db = psycopg.connect(server.get_uri(), autocommit=True)         # superuser: used only to set things up
print("server", db.execute("SHOW server_version").fetchone()[0])

for role in ("parcel_owner", "parcel_api", "parcel_backup", "parcel_stranger"):
    db.execute(f"CREATE ROLE {role} NOLOGIN")
db.execute("CREATE SCHEMA parcel AUTHORIZATION parcel_owner")
db.execute("SET ROLE parcel_owner")                             # the owner creates the tables
db.execute("CREATE TABLE parcel.files (id int PRIMARY KEY, name text)")
db.execute("CREATE TABLE parcel.audit (id int, event text)")
db.execute("RESET ROLE")
db.execute("GRANT USAGE ON SCHEMA parcel TO parcel_api, parcel_backup")
db.execute("GRANT SELECT, INSERT, UPDATE, DELETE ON parcel.files TO parcel_api")
db.execute("GRANT INSERT ON parcel.audit TO parcel_api")        # append-only: no SELECT, UPDATE or DELETE
db.execute("GRANT SELECT ON ALL TABLES IN SCHEMA parcel TO parcel_backup")

TESTS = [
    ("parcel_api",      "INSERT INTO parcel.files VALUES (1, 'a.pdf')"),
    ("parcel_api",      "INSERT INTO parcel.audit VALUES (1, 'upload')"),
    ("parcel_api",      "SELECT * FROM parcel.audit"),
    ("parcel_api",      "TRUNCATE parcel.files"),
    ("parcel_api",      "DROP TABLE parcel.files"),
    ("parcel_backup",   "SELECT count(*) FROM parcel.files"),
    ("parcel_backup",   "DELETE FROM parcel.files"),
    ("parcel_stranger", "SELECT * FROM parcel.files"),
    ("parcel_owner",    "ALTER TABLE parcel.files ADD COLUMN size bigint"),
]
for role, sql in TESTS:
    db.execute(f"SET ROLE {role}")
    try:
        db.execute(sql)
        result = "ok"
    except psycopg.Error as e:
        result = "DENIED: " + e.diag.message_primary
    db.execute("RESET ROLE")
    print(f"{role:16} {sql:52} {result}")
db.close(); server.cleanup()
```

Output (PostgreSQL 16.2, as installed in the shared environment):

```text
server 16.2
parcel_api       INSERT INTO parcel.files VALUES (1, 'a.pdf')         ok
parcel_api       INSERT INTO parcel.audit VALUES (1, 'upload')        ok
parcel_api       SELECT * FROM parcel.audit                           DENIED: permission denied for table audit
parcel_api       TRUNCATE parcel.files                                DENIED: permission denied for table files
parcel_api       DROP TABLE parcel.files                              DENIED: must be owner of table files
parcel_backup    SELECT count(*) FROM parcel.files                    ok
parcel_backup    DELETE FROM parcel.files                             DENIED: permission denied for table files
parcel_stranger  SELECT * FROM parcel.files                           DENIED: permission denied for schema parcel
parcel_owner     ALTER TABLE parcel.files ADD COLUMN size bigint      ok
```

Read it against the component table of section 3. The API can write files but cannot truncate or drop them. It can append to the audit table but cannot read it back, so a compromised API cannot learn from or edit the trail. The backup role reads and nothing else. The stranger, who was never granted anything, cannot even see into the schema: deny by default, as PostgreSQL documents for new objects [PGPriv]. The list of privileges PostgreSQL offers is longer than this lecture uses: SELECT, INSERT, UPDATE, DELETE, TRUNCATE, REFERENCES, TRIGGER, CREATE, CONNECT, TEMPORARY, EXECUTE, USAGE, SET, ALTER SYSTEM and, since version 17, MAINTAIN [PGPriv]. Granting one of them is a decision, not a default.

Grants are per table and per action. Lecture 2's rule is per row: a user may read a file they own or hold a grant on. PostgreSQL can enforce that rule inside the database, with **row-level security**. When it is enabled on a table, all normal access must be allowed by a policy, and if there is none, a default-deny policy applies. Three exemptions matter: superusers and roles with the BYPASSRLS attribute always bypass it, and the table's owner normally does too, unless the owner runs `ALTER TABLE ... FORCE ROW LEVEL SECURITY` [PGRLS]. The program below puts lecture 2's data in the table (Mallory owns every twentieth id and holds five grants) and writes the rule as three policies. The application passes the user for each request in a setting, which the policies read. It runs on the same throwaway server and takes about 15 seconds, mostly for the server to start.

```python
# Row-level security: the check at the data, inside PostgreSQL (needs the pgserver and psycopg packages, as in the previous program).
import pathlib, tempfile
import pgserver, psycopg

server = pgserver.get_server(pathlib.Path(tempfile.mkdtemp()), cleanup_mode="delete")   # a throwaway PostgreSQL
admin = psycopg.connect(server.get_uri(), autocommit=True)       # superuser: used only to set things up
print("server", admin.execute("SHOW server_version").fetchone()[0])
admin.execute("CREATE ROLE parcel_owner NOLOGIN"); admin.execute("CREATE ROLE parcel_api NOLOGIN")
admin.execute("CREATE SCHEMA parcel AUTHORIZATION parcel_owner"); admin.execute("GRANT USAGE ON SCHEMA parcel TO parcel_api")
admin.execute("SET ROLE parcel_owner")
admin.execute("CREATE TABLE parcel.files (id int PRIMARY KEY, owner_id int, name text)")
admin.execute("CREATE TABLE parcel.grants (file_id int, user_id int)")
admin.execute("RESET ROLE")
admin.execute("GRANT SELECT, UPDATE, DELETE ON parcel.files TO parcel_api"); admin.execute("GRANT SELECT ON parcel.grants TO parcel_api")
MALLORY = 2                                                      # lecture 2's data: she owns every 20th id and holds five grants
admin.cursor().executemany("INSERT INTO parcel.files VALUES (%s, %s, %s)", [(i, MALLORY if i % 20 == 0 else 1, f"file{i}.pdf") for i in range(1, 201)])
admin.cursor().executemany("INSERT INTO parcel.grants VALUES (%s, %s)", [(i, MALLORY) for i in (3, 7, 11, 15, 19)])
ME = "nullif(current_setting('app.user_id', true), '')::int"     # the user for this transaction; NULL if nobody set it
admin.execute("SET ROLE parcel_owner")
admin.execute("ALTER TABLE parcel.files ENABLE ROW LEVEL SECURITY")
admin.execute(f"CREATE POLICY read_own_or_granted ON parcel.files FOR SELECT USING (owner_id = {ME} OR EXISTS "
              f"(SELECT 1 FROM parcel.grants g WHERE g.file_id = files.id AND g.user_id = {ME}))")
admin.execute(f"CREATE POLICY change_own ON parcel.files FOR UPDATE USING (owner_id = {ME})")
admin.execute(f"CREATE POLICY delete_own ON parcel.files FOR DELETE USING (owner_id = {ME})")
admin.execute("RESET ROLE")

def as_role(role, user, sql):
    """One request: its own transaction, running as `role`, with the application user set for that transaction."""
    with psycopg.connect(server.get_uri()) as c:
        c.execute(f"SET ROLE {role}")
        if user is not None: c.execute("SELECT set_config('app.user_id', %s, true)", (str(user),))
        cur = c.execute(sql); n = cur.fetchone()[0] if cur.description else cur.rowcount
        c.rollback(); return n

print("Mallory reads all files        :", as_role("parcel_api", MALLORY, "SELECT count(*) FROM parcel.files"), "of 200 visible")
print("nobody set app.user_id         :", as_role("parcel_api", None, "SELECT count(*) FROM parcel.files"), "visible (deny by default)")
print("Mallory updates every file     :", as_role("parcel_api", MALLORY, "UPDATE parcel.files SET name = 'x'"), "rows changed (own files only)")
print("Mallory deletes every file     :", as_role("parcel_api", MALLORY, "DELETE FROM parcel.files"), "rows deleted (own files only)")
print("table owner, policy not forced :", as_role("parcel_owner", None, "SELECT count(*) FROM parcel.files"), "visible (the owner bypasses it)")
admin.execute("ALTER TABLE parcel.files FORCE ROW LEVEL SECURITY")
print("table owner, FORCE ROW LEVEL...:", as_role("parcel_owner", None, "SELECT count(*) FROM parcel.files"), "visible")
print("superuser                      :", admin.execute("SELECT count(*) FROM parcel.files").fetchone()[0], "visible (always bypasses)")
# A pooled connection that is reused: a session-level SET survives the request, a transaction-level one does not.
with psycopg.connect(server.get_uri(), autocommit=True) as pooled:
    pooled.execute("SET ROLE parcel_api")
    pooled.execute("SELECT set_config('app.user_id', '2', false)")           # request 1, session level: a bug
    print("next request, same connection :", pooled.execute("SELECT count(*) FROM parcel.files").fetchone()[0], "visible after SET (leaks Mallory's context)")
    pooled.execute("RESET app.user_id")
    pooled.execute("BEGIN"); pooled.execute("SELECT set_config('app.user_id', '2', true)"); pooled.execute("COMMIT")   # transaction level
    print("next request, same connection :", pooled.execute("SELECT count(*) FROM parcel.files").fetchone()[0], "visible after SET LOCAL")
admin.close(); server.cleanup()
```

Output (PostgreSQL 16.2):

```text
server 16.2
Mallory reads all files        : 15 of 200 visible
nobody set app.user_id         : 0 visible (deny by default)
Mallory updates every file     : 10 rows changed (own files only)
Mallory deletes every file     : 10 rows deleted (own files only)
table owner, policy not forced : 200 visible (the owner bypasses it)
table owner, FORCE ROW LEVEL...: 0 visible
superuser                      : 200 visible (always bypasses)
next request, same connection : 15 visible after SET (leaks Mallory's context)
next request, same connection : 0 visible after SET LOCAL
```

The first four lines are lecture 2's rule enforced in the database, so even a handler that forgets to check cannot read or change another user's file: Mallory sees 15 of 200 (10 of her own and 5 shared, as in lecture 2), and her mass update and mass delete touch only her 10. If the application forgets to set the user, no rows are visible, which is fail-safe. The owner line is the trap: the role that owns the table sees all 200, so an API that connects as the owner has no row-level protection at all, and this is the same finding as the owner role of section 3. `FORCE ROW LEVEL SECURITY` brings the owner under the policy, and a superuser still sees everything. The last two lines show the pooling mistake. A session-level `SET` stays on the connection when it goes back to the pool, so the next request starts as Mallory; a transaction-level setting ends with the transaction. The PostgreSQL manual also warns that referential integrity checks always bypass row security, so a unique or foreign key can reveal that a hidden row exists [PGRLS]. Row-level security is the check at the data as lecture 2 asked, and also a second mechanism to test: write the matrix of section 6 of that lecture against it, including the roles that bypass.

## 10. Policy as data, with a list of what must never be held

A permission model is easiest to review when it is data, not scattered code. The program below writes Parcel's component policies as lists of patterns, adds a second list of patterns each component must never hold, and expands every wildcard against the real list of permissions before comparing. That last step matters. A wildcard is a way to hold permissions you have not named, so the check has to expand it. The policies, the permission names and the forbidden lists are made up for Parcel.

```python
# Policy as data, with a list of things each component must never hold. Wildcards are expanded
# against the real list of permissions, so "*" cannot hide a forbidden one.
from fnmatch import fnmatch

ALL = ["db:files:read", "db:files:write", "db:audit:insert", "db:audit:read", "db:ddl", "db:users:read",
       "fs:uploads:read", "fs:thumbs:write", "fs:uploads:delete", "net:egress", "mail:send"]
POLICY = {
    "api":     ["db:files:*", "db:audit:insert", "db:users:read", "fs:uploads:*", "fs:thumbs:write", "mail:send", "db:ddl"],
    "thumb":   ["fs:*"],
    "backup":  ["db:*:read", "fs:uploads:read"],
}
MUST_NOT = {                          # component -> patterns it may never hold
    "api":    ["db:ddl", "db:audit:read"],
    "thumb":  ["db:*", "net:*", "mail:*", "fs:uploads:delete"],
    "backup": ["*:write", "*:delete", "*:insert", "db:ddl"],
}

def expand(patterns):
    return {p for p in ALL for pat in patterns if fnmatch(p, pat)}

problems = 0
for comp, patterns in POLICY.items():
    held = expand(patterns)
    bad = sorted(held & expand(MUST_NOT[comp]))
    problems += len(bad)
    print(f"{comp:7} holds {len(held):2} of {len(ALL)} permissions; forbidden held: {bad or 'none'}")
print("violations:", problems)
```

Output:

```text
api     holds  9 of 11 permissions; forbidden held: ['db:ddl']
thumb   holds  3 of 11 permissions; forbidden held: ['fs:uploads:delete']
backup  holds  4 of 11 permissions; forbidden held: none
violations: 2
```

Two findings, both realistic. The API still holds the schema-changing permission, which belongs to the migration job. And the thumbnailer's single line `fs:*` looks small but includes deleting uploads, which nobody meant to grant. The line "holds 3 of 11" is a count of what it can do, which is the number to watch; the length of the policy is not. Run this check in the same pipeline that deploys the policy, so a change that widens a component fails before it ships. The forbidden list is also documentation: it says in one place what you decided each component must never do.

## 11. Shrinking from logs, and starting on a system that exists

Nobody gets the sizes right the first time. AWS's own guidance says you may start with broad permissions while you learn what a workload needs, and reduce them as the use case matures. It recommends generating a policy from logged access activity, testing it, and regularly reviewing and removing unused permissions [AWSIAM]. OWASP points out why to be strict early: it is easier to grant a user additional permissions than to take away ones they previously enjoyed [OWASPAuthz]. The two fit together: start narrow where you can, and measure where you cannot. The program below is a toy of what policy-generation tools do: it takes a list of granted permissions and a log of the ones that were used, and proposes a smaller set. The log is made up, from a seeded generator, and stands for 30 days. Real tools read real logs.

```python
# Granted versus used: the idea behind tools that propose a smaller policy from access logs.
# The log is MADE UP here (seed 7, 18,000 entries standing for 30 days). Real tools read real logs.
import random
from collections import Counter

GRANTED = ["files:read", "files:write", "files:delete", "files:list", "db:select", "db:insert",
           "db:update", "db:delete", "db:ddl", "mail:send", "logs:read", "files:restore"]
WEIGHTS = {"files:read": 50, "files:write": 12, "files:delete": 0.03, "db:select": 90,
           "db:insert": 20, "db:update": 8, "mail:send": 3}
random.seed(7)
log = random.choices(list(WEIGHTS), weights=list(WEIGHTS.values()), k=18_000)
used = Counter(log)

print("granted:", len(GRANTED))
for perm in GRANTED:
    print(f"  {perm:14} used {used[perm]:5} times")
unused = [p for p in GRANTED if used[p] == 0]
rare = [p for p in GRANTED if 0 < used[p] < 10]
print("never used in 30 days:", unused)
print("used fewer than 10 times:", rare)
print("proposed policy keeps", len(GRANTED) - len(unused), "of", len(GRANTED))
```

Output:

```text
granted: 12
  files:read     used  4978 times
  files:write    used  1186 times
  files:delete   used     4 times
  files:list     used     0 times
  db:select      used  8818 times
  db:insert      used  1935 times
  db:update      used   791 times
  db:delete      used     0 times
  db:ddl         used     0 times
  mail:send      used   288 times
  logs:read      used     0 times
  files:restore  used     0 times
never used in 30 days: ['files:list', 'db:delete', 'db:ddl', 'logs:read', 'files:restore']
used fewer than 10 times: ['files:delete']
proposed policy keeps 7 of 12
```

The proposal removes `db:ddl`, which a running API should not hold, and `logs:read`, which an API that only appends should not hold. Those are good cuts. It also removes `files:restore`, which exists for the day a disaster-recovery run needs it, and which will not appear in 30 days of normal traffic. The log cannot tell the two kinds of unused permission apart. The tool proposes, a person decides. A sensible rule is to mark permissions with a recovery purpose in the policy itself, so that the proposal skips them or flags them.

A practical order for a system that already runs, which is most systems. List every identity that can act: service accounts, API keys, database roles, cloud roles and human accounts. For each, write down what it can actually do, from its policy, and not what its name suggests. Find the widest ones first: owners, administrators, root, wildcards, and anything that can grant itself more. Split the identity that does everything into the one that runs all day and the one that runs rarely, as in the migration job. Add logging of privileged operations, which NIST's AC-6(9) names as logging the execution of privileged functions [NIST80053]. Then shrink in rounds, using the logs, and review unused permissions on a schedule [AWSIAM]. Do the widest identity first: a single owner credential removed from a web process is worth more than a hundred small cuts elsewhere.

Expect the objection "but what if we need it later?" The answer is the cost asymmetry that OWASP notes: granting a permission later is easy, and taking one away after people depend on it is hard [OWASPAuthz]. Agree on a standing rule that a missing permission is a ticket with a log line behind it, and not a reason to widen the policy by habit. Expect the first failure to be an outage, not a breach: a job that needs a permission nobody listed. That is the right kind of failure to find early. Plan for it with a way to see exactly which permission was denied and a way to grant it temporarily with a log entry, so that the pressure to widen everything permanently has an outlet. The Agent Systems lecture on access brokers describes how a step-up request can widen a token one operation at a time; for services, an audited, time-limited elevation does the same job.

## 12. The costs: complexity, two keys, and people

The cost of least privilege is complexity, and complexity is a security cost too. Hardy's account of the file-opening rules is a warning. He says that the last time he wrote down the requirements for a program to open a file, it needed fourteen boolean operators, and that every clause added to enable a case introduced security problems in programs that had been secure, while every restriction added broke legitimate programs [Hardy]. Fine-grained permission systems can reach the same condition. OWASP lists "role explosion", a system with too many roles, as a problem of role-based control, and notes that as roles multiply, testing and auditing get harder [OWASPAuthz]. Saltzer and Schroeder name the counterweight, economy of mechanism: protection mechanisms must be small and simple, because errors in them will not be noticed in normal use and must be found by inspection [SaltzerSchroeder]. A permission model nobody can read does not deliver least privilege. It delivers a feeling of it.

Separation of privilege pulls against it in one respect: two approvers means two people hold some power over the system, and each approver's power is itself a grant. Put the approvals on the actions whose misuse would hurt most, such as deploying to production or deleting a backup, not on every change. Otherwise the second key becomes a rubber stamp, and the principle of psychological acceptability applies: the interface to a protection must be easy to use, or people will apply it incorrectly [SaltzerSchroeder].

People are components too. AWS's guidance asks that human users reach the platform through an identity provider with temporary credentials, and that the root user's credentials be safeguarded with their own best practices [AWSIAM]. NIST's AC-6(2) says that people with privileged accounts use non-privileged ones when doing nonsecurity work [NIST80053]. The threat model from the first lecture covers these cases once you draw them: an engineer's laptop with a standing production key is an element in the diagram, and its compromise reaches whatever the key reaches. The sources here do not prescribe how short an engineer's session should be, or how to run emergency access without making it routine. Those are choices, and the review lecture later in this course asks for them to be written down.

Libraries are components too, by my reasoning and not a quotation: a dependency runs with the privileges of the process that loads it, so a flaw in an image library inside the thumbnailer is a compromise of the thumbnailer, with the thumbnailer's reach. That is the argument for sizing the reach of the part that loads third-party code. Lecture 8 reviews third-party components as a class, and lecture 9 follows them from their authors through the build to the install.

## Worked example

The model is Parcel with 10,000 files and 10,000 thumbnails: 20,002 objects counting two folders, and four actions (read, write, delete, list), so 80,008 possible pairs. Computed results:

| Design for the thumbnailer | Pairs it may use |
|---|---|
| 1. One credential for the whole store | 80,008 |
| 2. Read the uploads folder, write the thumbnails folder | 20,000 |
| 3. A grant for one job: read file 17, write thumbnail 17, 60 seconds | 2 |
| A presigned URL for file 17, 60 seconds (12 pairs tried) | 1 |

Design 1 offers 40,004 times the reach of design 3. A compromised thumbnailer tries seven things: under design 1 all seven succeed, under design 2 four succeed, under design 3 two succeed. The presigned URL is design 3 with the part the thumbnailer needs least, the write, left out: one pair. On a real operating system, a root process on the author's Linux kernel (6.6, WSL2) holds 41 capabilities, and a child started with one binds port 80 and fails to change a file's owner: the reach shrinks from 41 to 1. In the database, the row-level rule shows Mallory 15 of 200 files and lets her change 10, while the table owner sees all 200 until `FORCE ROW LEVEL SECURITY` is set. And the SSRF model shows the other side of the same idea: a fetcher that can reach the metadata service hands out the role's keys unless something stops the request, and the role's own size decides what those keys are worth.

The counts come from my own model of Parcel. The kernel result is one run on one kernel; other kernels have a different number of capabilities.

## Limits and open questions

**A direction, not a state.** Nobody reaches least privilege and stays there, and the principle gives no stopping rule. The sources I opened say what to move toward, not when to stop: AWS describes starting broad and reducing as use matures [AWSIAM], and NIST's "necessary" depends on a task definition someone must write [NIST80053].

**What the numbers do and do not show.** The reach counts are from my own model of Parcel. They show how much a design takes away, in pairs of action and object, and they say nothing about how likely a compromise is, what the attacker could do with the pairs that remain, or what the data is worth. Counting pairs treats all pairs as equal. The capability count of 41 is a property of one kernel and was not re-run in this revision, and the policy trim is a toy on a made-up log. Their value is that you can rerun them and see the direction.

**What I modeled.** The SSRF servers and the presigned-URL verifier are my models of documented behavior, in a few lines each. I did not test a real instance, a real bucket, DNS rebinding or redirects; the claim that IMDSv2 protects against most SSRF flaws is AWS's analysis of its own findings in 2019 [IMDSBlog], and I did not reproduce it. The row-level security demo is real PostgreSQL 16.2, while the documentation I cite is version 19.

**Contested.** Hardy's claims that access lists cannot solve the confused deputy and that capabilities must be the foundation are one designer's, from one story [Hardy]. Capability-style handles, such as presigned URLs, are bearer tokens: a leak is a grant, which Hardy's design accepts and which the S3 documentation warns about [S3Presign].

**Privilege hides in other places.** A process's privilege is not only its capability set. A broad grant such as a wildcard, or `CAP_SYS_ADMIN`, hides a long list behind a short one. A bypass attribute on a database role, an owner that is exempt from row security, and a signing role whose credentials outrank every URL it signs are all privilege that the visible grant list does not show.

## In practice

**Decisions it informs.** Which identity each component runs as. Which component gets isolated first (the one that parses hostile bytes and reaches the most). Whether a worker gets a name, a handle or a presigned URL. Which database role the API connects as.

**What to look for in a review.** Any role that owns tables used by a web process. Any `*` in an action or resource. Any component that fetches a URL on a user's behalf, with no allowlist of destinations. Any long-lived key where a short-lived one would do. Any row-level security policy tested only as the application role, and not as the owner and the superuser. A signing identity with more rights than the URLs it signs need.

**A check to put in the build.** The forbidden-list program of section 10, expanding wildcards, run where the policy is deployed. A test that the API role cannot `DROP`, `TRUNCATE` or read the audit table. For row-level security, the matrix of lecture 2, run as every role.

**A metric to watch.** For each component, the count of permissions it holds against the count it used in the last 30 days, and the number of identities with wildcard or owner rights. Both should fall over time.

**Common mistakes at work.**

> **Common mistake.** Reading an unused permission as an unneeded one. A log shows one window: the restore role that never ran in 30 days is the one you need on the bad day.

> **Common mistake.** Letting the API connect as the table owner and trusting row-level security. The owner bypasses it unless it is forced.

> **Common mistake.** Putting a defense only beyond the deputy. A metadata service that needs a token helps against a URL-only SSRF; an allowlist in the fetcher is the fix.

A concrete example, in Parcel: the API connects as a role that does not own the tables, with `INSERT` but not `SELECT` on the audit table, row-level policies on the files table, and no `DDL`; the migration job holds the owner role for the minutes it runs. The thumbnailer gets one handle per job, not a name, and nothing else.

## Explain it back

<details><summary>Prompt: Explain least privilege to a colleague, with the four dials, and say why its payoff comes on the day of a compromise.</summary>

A good explanation covers:

- The principle: the least set of powers necessary for the job; a containment principle, not a prediction that the part will be attacked.
- The four dials (actions, objects, time, holder) and an example of tightening each for the thumbnailer.
- The reach count: 80,008, 20,000 and 2 pairs for three designs, and why the check must run outside the component.
- That time is the cheapest dial, and what it costs (machinery to issue and renew).
- That it is a direction: nobody sizes it right the first time, and the first failure is usually an outage.

</details>

<details><summary>Prompt: Explain the confused deputy with the compiler story and with an SSRF against a metadata service. What is the common fix?</summary>

A good explanation covers:

- Hardy's compiler: authority from two sources, its own license and its invoker's, and no way to tell which a write was meant to use.
- The SSRF form: the server's network position is its authority; a fetch of a stranger's URL runs with it.
- The common fix: carry the authority with the request (a handle) or check the request against an allowlist, at the deputy.
- What IMDSv2 adds and its limit: a PUT and a token defeat a URL-only SSRF, not one that sets the method and headers.
- Why the role behind the metadata service should also be narrow.

</details>

<details><summary>Prompt: Explain a presigned URL as a capability, and what it does and does not give you.</summary>

A good explanation covers:

- One object, one method, an expiry, all covered by the signature, so the holder cannot widen it (one pair of twelve tried).
- That it is a bearer token: whoever holds it can use it until it expires.
- That it cannot exceed the permissions of the credentials that signed it, and that a role-signed URL ends with the role session.
- That creating it is local, so the audit trail is the issuer's to write.
- How it maps to design 3 of the reach count.

</details>

<details><summary>Prompt: Walk through the database side: roles, ownership and row-level security, and the three ways row-level security is bypassed or defeated.</summary>

A good explanation covers:

- The API must not own the tables; owners can modify or destroy them. Grants per table and per action, and append-only audit.
- Row-level security: default-deny with no policy; per-command policies; the setting for the current user.
- Bypass: superusers and BYPASSRLS roles always, the owner unless FORCE ROW LEVEL SECURITY.
- The pooled-connection mistake: session-level setting versus transaction-level.
- That RLS is a mechanism to test with the matrix, including the bypassing roles.

</details>

## Interview questions

<details><summary>Question: What is the principle of least privilege, and how would you apply it to a service with a worker that parses uploaded files?</summary>

**Model answer.** Every program and user should operate with the least set of privileges necessary for the job. It is a containment principle: it sizes the damage when a part is compromised. I would ask what the compromised worker can reach, using four dials: actions, objects, time and holder. For the thumbnailer, I would count pairs of action and object. In Parcel's model one store-wide credential offers 80,008 pairs, a read-uploads and write-thumbnails role 20,000, and a grant for one job, read file 17, write thumbnail 17, for 60 seconds, 2. The check that enforces the grant must live outside the worker, in a broker or the file service. And I would say it is a direction, because nobody gets the sizes right the first time.

**Common weak answer.** "Do not run as root and use strong passwords." Weak because it names one large power and misses objects, time and holder, and says nothing about measuring what a compromise reaches.

**Follow-up: Design 2 cannot write or delete. Why is it still too much?** It can read every upload, and a compromised worker can disclose every user's files. Design 3 ties the grant to one object.

</details>

<details><summary>Question: What is a confused deputy? Give a modern example and the fix.</summary>

**Model answer.** A program that holds authority from two sources, its own and its invoker's, and cannot tell which a given action should use. Hardy's compiler wrote to a billing file because the user supplied that name and the compiler's own license allowed it. The modern form is SSRF: a "preview this URL" feature fetches an address a stranger chose with the server's network position, so it can reach the cloud metadata service and return the role's keys. In my loopback model it leaked on the first metadata service version, and an allowlist of destinations stopped it. The fix is to carry authority with the request, as a handle, or to check the request at the deputy, with an allowlist; defenses beyond the deputy, such as IMDSv2's token, are depth.

**Common weak answer.** "It is when a program is tricked by a bug." Weak because nothing was buggy in Hardy's compiler; the design lacked a way to say whose authority is in use.

**Follow-up: Does IMDSv2 end the problem?** No. AWS's analysis says a PUT plus a token protects against most SSRF flaws, but an SSRF that lets the attacker set the method and headers defeats it, which row 3 of my model shows.

</details>

<details><summary>Question: A worker needs to read one file for one minute. How would you grant that?</summary>

**Model answer.** Pass a capability, not a name and not a broad credential. For object storage, a presigned URL: one object, one method, an expiry, covered by a signature, so the holder cannot widen it. In my run one URL opened 1 of 12 (method, object) pairs tried and failed after 61 seconds; editing the key, the method or the expiry broke the signature. The limits: it is a bearer token, so a leaked URL works until it expires, and it cannot exceed the permissions of the credentials that signed it. Creating one is local, so the storage service records no issuance, and the issuer must log who got which URL.

**Common weak answer.** "Give it read access to the bucket." Weak because it grants every object and every second, which is design 2 at best.

**Follow-up: What bounds the URL's authority?** The signing identity's own permissions, so that role should be narrow, and a role-signed URL ends when the role session ends.

</details>

<details><summary>Question: How should an API connect to its database, and what does row-level security add?</summary>

**Model answer.** As a role that does not own the tables, because owning carries the right to modify or destroy. Grant per table and per action: the API can insert into the audit table but not read, update or delete it. Row-level security adds a per-row rule inside the database: with it enabled, access must be allowed by a policy, and with none, nothing is visible. In my run on PostgreSQL 16.2 Mallory saw 15 of 200 files, and her mass update and delete touched only her 10. Pitfalls: the table owner and superusers bypass it unless the owner is forced; the current user comes from a setting, which must be transaction-scoped or a pooled connection leaks the previous user; and referential integrity checks bypass it.

**Common weak answer.** "Check ownership in the application code." Weak because one forgotten handler, or a connection as the owner, leaves no second line, and the check should also exist where the data is.

**Follow-up: What happens if the application forgets to set the user?** No rows are visible, which is fail-safe.

</details>

<details><summary>Question: You inherit a system where everything runs with broad permissions. How do you shrink it without causing outages?</summary>

**Model answer.** List every identity and what it can really do, widest first: owners, administrators, wildcards, anything that can grant itself more. Split the one that does everything into a daily and a rare identity, as the migration job. Log privileged operations. Then shrink in rounds from logs, which AWS recommends, and review unused permissions on a schedule. A log shows one window, so a never-used permission may be a recovery permission: in my toy log, `files:restore` looked unused. Mark those in the policy and decide by hand. Expect the first failure to be an outage, so provide a view of denied permissions and an audited, time-limited elevation. Granting later is easy and revoking later is hard, so start narrow.

**Common weak answer.** "Remove everything unused for 30 days." Weak because it removes the permission you need for a disaster and gives no way back when a job breaks.

**Follow-up: Which identity first?** The widest: one owner credential removed from a web process is worth more than a hundred small cuts elsewhere.

</details>

<details><summary>Question: Root versus Linux capabilities: what do capabilities buy, and where do they fall short?</summary>

**Model answer.** Since Linux 2.2 the kernel divides superuser power into units that can be enabled per thread. A web server needing port 80 can hold `CAP_NET_BIND_SERVICE` alone. In the recorded run, root held 41 capabilities and a child started with one could bind port 80 but not change a file's owner; a child with none could not bind. Setting it up takes three settings, because the ambient set requires both permitted and inheritable. They fall short where one capability is broad: `CAP_SYS_ADMIN` covers a vast proportion of checks and the man page calls it plausibly the new root, so a container given it has returned most of what the split took away. Also, they split a process's power and do not name objects, unlike Hardy's capabilities.

**Common weak answer.** "Just run it as a non-root user." Weak because a non-root user still binds nothing below 1024 without a capability, and the question is which powers remain, not which uid.

**Follow-up: In a default Docker container, would the port test show anything?** No. Root starts with 14 capabilities, and since Engine 20.10 Docker lets processes bind low ports without a capability, so the test would show nothing [DockerRun].

</details>

## Check yourself

<details><summary>What are the four dials of a grant, and which one does a short token lifetime turn?</summary>Actions, objects, time and holder. A short lifetime turns the time dial. The other dials still need their own limits: a token that lasts 60 seconds but may delete every file is still large.</details>

<details><summary>Under design 2 the thumbnailer can read every upload. Why is that still too much, if it cannot write or delete them?</summary>Because reading is the confidentiality property for the file store. A compromised thumbnailer can read every user's files and send the bytes wherever it can reach. Design 2 removes the ability to damage files, but not the ability to disclose them. Design 3 removes both by tying the grant to one object.</details>

<details><summary>In Hardy's story, why was the compiler "confused"? Who was at fault?</summary>It used authority from two sources, its own license and its invoker's, and could not tell which one a given file write was meant to use. Nobody wrote wrong code: the file-writing code was correct until the license was added. The design lacked a way to say whose authority is being used, which a capability supplies by naming the object and carrying the permission together.</details>

<details><summary>Parcel's API connects to the database as the role that created the tables. What is wrong with that, and what is the fix?</summary>The creator owns the tables, and owning an object carries the right to modify or destroy it, and the owner also bypasses row-level security unless it is forced. If the API is compromised, the attacker can drop tables. The fix is a separate owner role used only by migrations, and an API role granted exactly the privileges it needs on each table.</details>

<details><summary>A policy generated from 30 days of logs proposes dropping a permission that was never used. What might go wrong?</summary>The permission might be needed rarely, for example a restore after a disaster or a quarterly job, and then not be there when it matters. A log only shows what happened in its window. Mark rarely used permissions for a human decision, and keep a documented, audited way to get temporary elevation.</details>

## References
