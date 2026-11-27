---
format: 2
course: security-foundations
order: 8
slug: security-review
title: Security review
promise: Review a small design against its own threat model with a reusable rubric, find where claims lack evidence, and turn findings into checks that keep failing until they are fixed.
visibility: public
video: false
minutes: 50
objectives:
  - Explain what a security review checks, what it needs as input, and how it differs from threat modeling, testing and verification.
  - Apply a rubric with one row per lesson of this course to a design, and score each row as missing, claimed or evidenced.
  - "Find the gaps in a worked review of a small design: a stale model, a revocation bypass, an oversized role, a weak hash parameter, an unguarded sink, a weak wall and a log that leaks."
  - Rank findings by exposure first and asset second, and write each one so that it has an observable fact, a response, an owner and a date.
  - Turn each fixed finding into a check that can fail, and say when a design must be reviewed again.
prerequisites: [assets-and-threat-models, authentication-and-authorization, least-privilege, cryptography-in-software, input-handling-and-injection, isolation-and-sandboxing, secure-operations]
sources:
  - { id: Manifesto, title: "Threat Modeling Manifesto (current version, read 2026-11-25)", url: "https://www.threatmodelingmanifesto.org/", used_for: "the four key questions; values; the anti-patterns Hero Threat Modeler and Perfect Representation" }
  - { id: OWASPTM, title: "OWASP Threat Modeling Cheat Sheet (read 2026-11-25)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html", used_for: "the four responses; the review and validation questions; keeping decisions current" }
  - { id: SaltzerSchroeder, title: "The Protection of Information in Computer Systems (Saltzer and Schroeder, Proceedings of the IEEE, 1975)", url: "https://web.mit.edu/Saltzer/www/publications/protection/Basic.html", used_for: "complete mediation; fail-safe defaults; no one knows how to build a flawless system" }
  - { id: ASVS5, title: "OWASP Application Security Verification Standard 5.0.0 (May 2025)", url: "https://github.com/OWASP/ASVS/tree/v5.0.0/5.0/en", used_for: "levels; documentation and implementation as two activities; verification reports; automation; requirements 1.2.4, 1.2.5, 5.3.2, 8.2.2, 8.3.1, 8.3.2, 11.4.2, 11.5.1, 13.2.2, 13.4.2, 15.1.5, 15.2.5, 16.1.1, 16.2.5, 16.4.1, 16.4.3" }
  - { id: SSDF, title: "NIST SP 800-218, Secure Software Development Framework (SSDF) Version 1.1 (February 2022)", url: "https://csrc.nist.gov/pubs/sp/800/218/final", used_for: "PW.1.1 and PW.2.1: risk modeling, and design review by someone not involved in the design or by automated processes" }
  - { id: SSDF12, title: "NIST SP 800-218 Rev. 1, SSDF Version 1.2 (initial public draft, 17 December 2025; comment period closed)", url: "https://csrc.nist.gov/pubs/sp/800/218/r1/ipd", used_for: "PW.2.1 carries the same text in the draft" }
  - { id: OWASPCR, title: "OWASP Secure Code Review Cheat Sheet (read 2026-11-25)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html", used_for: "preparation for a review; baseline and diff-based reviews; checklists and metrics as best practice" }
  - { id: RFC7914, title: "RFC 7914: The scrypt Password-Based Key Derivation Function (August 2016)", url: "https://www.rfc-editor.org/rfc/rfc7914.html", used_for: "the structure of scrypt: p independent mixing passes, each with parameter N over blocks of 128 r bytes" }
  - { id: OWASPPw, title: "OWASP Password Storage Cheat Sheet (read 2026-11-25)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html", used_for: "the five listed scrypt settings" }
checked: 2026-11-25
---

## In brief

A building inspector arrives with two things: the plans, and the building code. She does not redesign the building. She asks, for each claim on the plans, "show me." The fire doors are on the plan, so she walks to one and pushes it. The wiring is rated for the load, so she asks for the test certificate. At the end she writes down what does not match, who must fix it, and by when. A claim with a certificate counts for more than a claim with a promise.

A **security review** is that inspection for a software design. The plans are the threat model you built in the first lecture: what is worth protecting, how data moves, where trust changes, and what you decided to do about each threat. The code is the rest of this course: who is acting and what they may do, how little power each part has, what cryptography can promise, where data turns into instructions, what contains a part that fails, and what the logs say. The reviewer walks the design, row by row, and asks for evidence.

This lecture does one review, out loud, on a small design of Parcel, the file-sharing service that has run through the course. It gives you the rubric to reuse, a way to score each row as missing, claimed or evidenced, and a way to turn each finding into a check that keeps failing until it is fixed.

Where the analogy breaks: a building changes slowly, and an inspection stays true for years. Software changes every week. A reviewed design is a snapshot, and the first new component, flow or dependency makes the plans wrong. The inspector can also see the fire door. A reviewer reading a design sees only what the documents and the people in the room reveal, and a risk nobody thought of looks the same as a risk that is not there.

## 1. What a review is for

The Threat Modeling Manifesto puts the whole practice into four questions: what are we working on, what can go wrong, what are we going to do about it, and did we do a good enough job [Manifesto]. Threat modeling answers the first three. A **security review** answers the fourth, on purpose and in public: it takes a design, or a change to one, and checks it against its threat model and against a set of requirements, and it produces findings that someone owns.

NIST's Secure Software Development Framework says it in one practice, PW.2.1. It asks for a qualified person, or people, who were not involved with the design, or automated processes in the toolchain, to review the software design "to confirm and enforce that it meets all of the security requirements and satisfactorily addresses the identified risk information." Its first four examples are the tasks of this lecture: review the design to confirm it addresses the requirements; review the risk models themselves to see whether they appear to identify the risks adequately; review the design to confirm it addresses the risks the models identified; and have the designer correct failures [SSDF]. The same text appears in the December 2025 draft of version 1.2 [SSDF12]. The practice before it, PW.1.1, asks for risk modeling such as threat modeling, attack modeling or attack surface mapping, and suggests more rigorous assessment of high-risk areas such as protecting sensitive data and safeguarding identification, authentication and access control [SSDF].

Two phrases matter. "Not involved with the design" is about independence: the author of a design reads it as the author meant it, and sees what is intended, not what is written. And the review checks the model as well as the design. A threat model that leaves out a component makes every later conclusion weaker.

It helps to separate four activities that are often blurred.

| Activity | Input | Output | Asks |
|---|---|---|---|
| Threat modeling | A system and its context | A model: assets, flows, boundaries, threats, responses | What can go wrong, and what will we do? |
| Security review | A design (or a change) and its model | Findings, each with an owner | Does the design deliver what the model says? |
| Testing | A running system | Pass or fail on specific behaviors | Does it behave this way, now? |
| Verification against a standard | A system and a list of requirements | A report of requirements checked, with exceptions | Does it meet each requirement at this level? |

They feed each other. A review often ends in a new test, and a test failure often ends in a changed model. This lecture is about the second row, and it borrows from the others.

## 2. What you need on the table

You cannot review what you cannot see. OWASP's secure code review guidance lists the preparation for any review: understand the architecture and the business requirements, gather the threat models and previous security findings, identify the critical assets and high-risk functions, and review the security requirements and documentation. A baseline review of a whole system adds mapping the boundaries and dependencies and analyzing the security architecture. A diff-based review of a change adds identifying the modified components, assessing the impact on existing controls, and understanding the purpose of the change [OWASPCR].

For Parcel, lecture 1 ended with what one page should hold, and the review wants exactly that page:

- the data-flow diagram with numbered flows and trust boundaries;
- the asset table;
- the capability list, the attackers described by what they can do;
- the decisions: for each threat that mattered, the response (mitigate, eliminate, transfer or accept), an owner and a date;
- the checks that show a mitigation is working.

To that, a reviewer adds the design description, an inventory of what is deployed, and access to the tests and the build. The inventory is what lets the reviewer compare the model with the system, and not with the author's memory.

ASVS draws a line that a reviewer should keep. Its documentation requirements record the decisions an organization took, such as which file types are allowed or what the permission rules are. Each has a related implementation requirement, and ASVS says that verifying that the documentation is in place and verifying the actual implementation are "two separate activities" [ASVS5]. A reviewer who reads the design and ticks "access control: done" has done the first activity only. The rubric below keeps the two apart.

![[diagram: 08-review-loop | The review loop. A review compares the model with the deployed system, asks the rubric questions, records findings, decides a response, adds a check, and starts again when the system changes.]]

## 3. The method: four questions and a walk

Turn the Manifesto's four questions into steps for a reviewer.

1. **What are we reviewing?** Reconcile the model with the deployed system. If a component is deployed and not drawn, stop and fix the picture first, because every later answer is about the wrong system.
2. **What can go wrong that the model does not say?** Walk the flows, top flows first. Lecture 1 gave a way to order them in two passes: by exposure (crossing a trust boundary, carrying attacker-chosen bytes into something that interprets them), then, inside the top group, by the asset at the end of the path. Write the order and the reason, so a colleague can disagree with the reason.
3. **Is the response real?** For each decision in the model, ask for the evidence: a test, a configuration check, a measured result. A response with no evidence is a hope.
4. **Did we do a good enough job?** Say what you reviewed, what you did not, and what you could not see.

OWASP's list of questions for the review and validation of a threat model is the same walk in a different order: does the diagram accurately reflect the system, have all threats been identified, has a response strategy been agreed for each threat, do the mitigations reduce risk to an acceptable level, has the model been documented, and can the agreed mitigations be tested [OWASPTM]. It adds that the model must be reviewed by all stakeholders, not only the development or security teams [OWASPTM]. Parcel's reminder job, which the worked review finds, is the kind of thing that the product owner knows about and the security team has not seen.

## 4. The rubric

A rubric is a list of questions you ask every time, so that the review does not depend on what the reviewer happens to remember. Parcel's has one row for each lesson of this course, and one more for the decisions. It is my own construction, built from the lectures. The last column points to ASVS 5.0.0 requirements that cover the same ground, as pointers and not as a claim that the rubric equals the standard [ASVS5].

| Row | Lecture | The question | Evidence that counts | ASVS |
|---|---|---|---|---|
| Model | 1 | Does the diagram match what is deployed? | A deployed-versus-drawn comparison, run in the build | the OWASP model-review questions above |
| Access | 2 | Is there one decision function, at the data, denying by default, applied on every request and every route, links and tokens included? | An enumeration test that tries every id and every route as a stranger | 8.2.2, 8.3.1, 8.3.2 |
| Reach | 3 | What can each component reach if compromised, and is that what its job needs? | A test of the role's grants: the allowed operations pass and the others fail | 13.2.2 |
| Crypto | 4 | Are primitives approved, parameters from current guidance, tags checked first and randomness secure? | A configuration test of the parameters; tampered-input tests | 11.4.2, 11.5.1 |
| Sinks | 5 | For each input, which interpreters does it reach, and what defends each? | A hostile-input corpus run against each sink | 1.2.4, 1.2.5, 5.3.2, 16.4.1 |
| Containment | 6 | Is each parser of hostile input inside walls, and what stays open? | An ability matrix run on the deployment's kind of host | 15.1.5, 15.2.5 |
| Logging | 7 | Is there an inventory of what is logged, a never-log list, a retention period and a separate store? | A canary-secret test; a schema test | 16.1.1, 16.2.5, 16.4.3, 13.4.2 |
| Responses | 1 | Does every top flow have a response, an owner and a review date? | The decision table | the OWASP review questions above |

ASVS itself says which level of verification is appropriate is for the organization to decide from its own risks: level 1 is the minimum and holds around 20% of the requirements, level 2 is where most applications should be and holds around 50% more, and level 3 is the final 30%, mostly defense in depth [ASVS5]. The rubric does not replace that. It is a short, threat-model-driven list for one design, and the ASVS list is the long one you can check against it.

## 5. Scoring: missing, claimed, evidenced

Each row gets one of three scores.

- **0, missing or violated.** The design lacks the control, or a fact in it breaks the requirement.
- **1, claimed.** The design says the right thing and nobody has shown it. The document is the only evidence.
- **2, evidenced.** A check exists that can fail, and it passes.

The middle score is the one that matters. It is ASVS's distinction between documenting a decision and implementing it [ASVS5], applied to a single row. ASVS adds two points about evidence that a reviewer should hold on to. A verification report should list the requirements checked, the exceptions found and the requirements that do not apply, so that the reader knows the scope. And "testable using automation" does not mean "running an off the shelf tool": automated tools cannot fully verify access control and business logic, and for those, application-specific tests, like the unit and integration tests a team already has, are needed [ASVS5].

The words "can fail" carry weight. Lecture 7 showed a canary test that looked only for a raw token and reported no leaks while a base64 copy sat in the log. A test you have never seen fail is a claim in a different form. So a score of 2 asks for the check and for a known failure: the reviewer reverts the fix, or plants the fault, and watches the check fail.

Two cautions about the numbers. The 0, 1, 2 scale is mine. ASVS gives pass or fail per requirement, and the scale here is a way to see where a design's claims stop and its evidence begins. And the total is not a security level. Read the rows. A design with seven 2s and one 0 has a hole in one row, and the hole is what an attacker uses.

## 6. Review the model first: the reminder job

The design under review is **Parcel v0.3**. I invented it for this lecture, with one finding for each lesson of the course, so it scores low by construction. Nothing in it describes a real product, and real designs rarely fail in every row at once. Its one new feature is a reminder job: a process that reads the grants table and emails the owner "your link to *file name* expires tomorrow."

Start where the method says: reconcile the model with what is deployed. The diagram from lecture 1 has seven elements and nine flows. The reminder job is deployed, and the diagram does not show it.

![[diagram: 08-parcel-findings | Parcel as deployed in v0.3, with the numbered findings of the review marked where they sit. The reminder job and its two flows are new and are not on the model the team has.]]

The program below holds the diagram as data, as lecture 1 did, adds the reminder job and its two flows, and asks four things: how many STRIDE prompts the model has before and after, which flows reach the top group, which of those have a recorded response, and whether any recorded response is contradicted by the new feature.

```python
# Parcel's data-flow diagram as data (lecture 1), then the change that design v0.3 makes to it. v0.3 is my invented example.
ELEMENTS = {"visitor": ("interactor", "internet"), "email": ("interactor", "provider"),
            "api": ("process", "parcel"), "thumb": ("process", "parcel"),
            "db": ("store", "parcel"), "files": ("store", "parcel"), "logs": ("store", "parcel")}
FLOWS = [("visitor", "api", True), ("api", "visitor", True), ("api", "db", True), ("db", "api", False),
         ("api", "files", True), ("files", "thumb", True), ("thumb", "files", False), ("api", "logs", True),
         ("api", "email", True)]                                  # (from, to, carries attacker-chosen bytes?)
PROMPTS = {"interactor": 2, "process": 6, "store": 3, "flow": 3}      # STRIDE per element, lecture 1
RESPONSES = {1: ("mitigate: authenticate and rate-limit", "api owner", "2027-02-01"),     # flow -> (response, owner, review date)
             2: ("mitigate: encode output for its context", "api owner", "2027-02-01"),
             9: ("transfer: provider sends mail, no file names in it", None, None)}

def prompts(elements, flows):
    kinds = [kind for kind, _ in elements.values()]
    return sum(PROMPTS[k] * kinds.count(k) for k in ("interactor", "process", "store")) + PROMPTS["flow"] * len(flows)

def top_flows(elements, flows):          # lecture 1's rule of thumb: one point for crossing a boundary, one for attacker-chosen bytes
    return [i for i, (a, b, hostile) in enumerate(flows, 1) if (elements[a][1] != elements[b][1]) + hostile == 2]

# v0.3 adds a reminder job: it reads grants and mails the owner "your link to <file name> expires tomorrow".
E3 = dict(ELEMENTS, reminder=("process", "parcel"))
F3 = FLOWS + [("db", "reminder", True), ("reminder", "email", True)]     # file names are user-chosen, so both flows carry hostile bytes

print("STRIDE prompts: drawn", prompts(ELEMENTS, FLOWS), "| deployed", prompts(E3, F3))
before, after = top_flows(ELEMENTS, FLOWS), top_flows(E3, F3)
print("flows to look at first: drawn", before, "| deployed", after)
print("deployed top flows with no recorded response:", [i for i in after if i not in RESPONSES])
print("recorded responses with no named owner:", [i for i, (_, owner, _) in RESPONSES.items() if owner is None])
to_email = [i for i, f in enumerate(F3, 1) if f[1] == "email"]
print("flows into the email provider:", to_email, "| flow 9 promises:", RESPONSES[9][0].split(", ")[1])
```

Output:

```text
STRIDE prompts: drawn 52 | deployed 64
flows to look at first: drawn [1, 2, 9] | deployed [1, 2, 9, 11]
deployed top flows with no recorded response: [11]
recorded responses with no named owner: [9]
flows into the email provider: [9, 11] | flow 9 promises: no file names in it
```

The model had 52 prompts, and the deployed system has 64. Twelve prompts nobody has answered come from one feature: six for the new process, and six for its two flows. The new flow from the reminder job to the email provider reaches the top group: it crosses a trust boundary and carries bytes the users chose, because file names are user-chosen. It is flow 11, and it has no recorded response.

There is a second problem, and it is the kind a reader of the diagram would not see. The recorded response for flow 9, the API's mail to the provider, is "transfer: provider sends mail, no file names in it." Flow 11 goes to the same provider and, by design, puts file names in the mail. The new feature breaks the promise on which a decision rested. Lecture 1 warned that a transfer does not reduce the likelihood of harm, and that someone must still own the residual risk [OWASPTM]. The recorded response for flow 9 has no named owner either.

So finding F1 is that the model is stale, and the stale model hides a contradiction. The fix has two parts: add the element and flows to the model, and choose a response for flow 11. The cheapest is elimination: the reminder mail carries the file id and a count, not the name, so the promise holds and the flow carries no user-chosen text.

## 7. Access: the link that outlives its grant

Lecture 2 gave Parcel one rule: a user may read a file if they own it or hold a grant, checked at the data, on every request, denying by default. Lecture 4 added a share link, a signed string that the owner sends to a friend. In v0.3 the two do not meet: the link carries a file id and an expiry, the tag proves they were not edited, and the server opens the file when the tag and the expiry are good. Nothing asks whether the owner has since revoked the share.

Saltzer and Schroeder's principle of **complete mediation** says every access to every object must be checked for authority [SaltzerSchroeder]. A signed link that skips the grants table is an access path with no mediation after the first day. ASVS has the requirement in the general form: changes to the values that authorization decisions rest on must be applied immediately, and where they cannot be, as with self-contained tokens, there must be mitigating controls. ASVS adds that this alternative would not mitigate information leakage, which is what a file download is (8.3.2, level 3) [ASVS5].

This finding would not appear in a review of the access check alone. The check in lecture 2 is right. The link is a second route to the same file, built in a different lecture, and a rubric row for access has to say "every route."

The program rebuilds lecture 4's link with a grant id in it, and opens it two ways: with the tag and expiry only, and with the grant row checked as well. The owner revokes 60 seconds after sharing. The key is generated at run time and never printed.

```python
import base64, hashlib, hmac, secrets

KEY = secrets.token_bytes(32)                       # the signing key, made up at run time and never printed
GRANTS = {("g-17", 17)}                             # grant rows that exist: (grant id, file id)

def tag(text):
    return base64.urlsafe_b64encode(hmac.new(KEY, text.encode(), hashlib.sha256).digest()).rstrip(b"=").decode()

def make_link(grant_id, file_id, expires):
    body = f"{grant_id}.{file_id}.{expires}"
    return f"{body}.{tag(body)}"

def open_link(link, now, check_grant):
    try:
        grant_id, file_id, expires, mac = link.split(".")
    except ValueError:
        return "rejected: malformed"
    if not hmac.compare_digest(mac, tag(f"{grant_id}.{file_id}.{expires}")):
        return "rejected: bad tag"                  # the tag is checked first: nothing else in the link can be trusted
    if now >= int(expires):
        return "rejected: expired"
    if check_grant and (grant_id, int(file_id)) not in GRANTS:
        return "rejected: revoked"                  # complete mediation: the grant row decides, the tag only proves integrity
    return f"ok: file {file_id}"

NOW, WEEK = 1_000_000, 7 * 24 * 3600
link = make_link("g-17", 17, NOW + WEEK)
print(f"{'time':>22}  {'tag and expiry only':22}  grant row checked too")
for label, t in (("10 s after sharing", NOW + 10),):
    print(f"{label:>22}  {open_link(link, t, False):22}  {open_link(link, t, True)}")
GRANTS.clear()                                      # at NOW + 60 the owner revokes the share
for label, t in (("1 hour after revoke", NOW + 60 + 3600), ("6 days after revoke", NOW + 60 + 6 * 86400), ("at expiry", NOW + WEEK)):
    print(f"{label:>22}  {open_link(link, t, False):22}  {open_link(link, t, True)}")
print(f"seconds the revoked link still worked without the grant check: {WEEK - 60:,} ({(WEEK - 60) / 86400:.2f} days)")
```

Output:

```text
                  time  tag and expiry only     grant row checked too
    10 s after sharing  ok: file 17             ok: file 17
   1 hour after revoke  ok: file 17             rejected: revoked
   6 days after revoke  ok: file 17             rejected: revoked
             at expiry  rejected: expired       rejected: expired
seconds the revoked link still worked without the grant check: 604,740 (7.00 days)
```

Without the grant check the revoked link kept working for 604,740 seconds, 7.00 days, until it expired. With the check it stopped at the revocation. The tag still has its job: it proves that nobody edited the grant id or the expiry, and it is checked first. But integrity is not authorization, and the grant row decides.

![[diagram: 08-link-revoke | One signed link for seven days. The owner revokes the share 60 seconds in. Without a grant check the link keeps working until it expires; with one it stops at the revocation.]]

The fix has a cost, and a review should name it: one lookup in the grants table for each use of a link, where the stateless link needed none. The alternatives are shorter expiries, which narrow the window but do not close it, or a revocation list, which is the same lookup in another shape. The review records the choice. It is not free, and it is the choice that completes mediation.

## 8. Reach and secrets: the owner role and the weak parameter

Two findings sit in configuration, where reviews of code alone do not look.

**F3: the API connects as the owner of the tables.** Lecture 3 explained why: in PostgreSQL the creator of a table owns it, and ownership carries the right to modify or destroy it. If the API is compromised, a connection with those rights can drop the tables. ASVS asks that communication between backend components uses accounts with the least necessary privileges [ASVS5]. The count below uses lecture 3's measure, pairs of action and object, with Parcel's four tables as the objects and five actions, where the fifth is schema changes such as ALTER, DROP and TRUNCATE. The "scoped" role is what the API's code actually does.

**F4: the password hash uses a speed-test value.** Lecture 4 timed the guess rate for Argon2id at OWASP's minimum (19 to 23 per second in six runs on my busy machine) and for scrypt at N = 2^17 with p = 1 (1.2 to 1.8 per second), and lecture 2's login uses scrypt at 2^17. v0.3 ships a faster setting chosen from a speed test, N = 2^14 with p = 1, which neither lecture lists as a setting to use. The reviewer's check is a comparison with current guidance. OWASP lists five equivalent scrypt settings with block size 8, trading memory against parallelism: N = 2^17 with p = 1 (128 MiB), 2^16 with p = 2 (64 MiB), 2^15 with p = 3 (32 MiB), 2^14 with p = 5 (16 MiB), and 2^13 with p = 10 (8 MiB) [OWASPPw]. The check is therefore not "is N at least 2^17" but "is this combination of N, r and p one of the five". ASVS 11.4.2 asks for a computationally intensive password hash with parameters "based on current guidance," which is why a review must name the guidance and its date [ASVS5].

```python
# Reach of the API's database role, counted as (table, action) pairs, as in lecture 3.
ACTIONS = ("SELECT", "INSERT", "UPDATE", "DELETE", "DDL")          # DDL: ALTER, DROP, TRUNCATE
OWNER = {t: set(ACTIONS) for t in ("users", "files", "grants", "sessions")}          # v0.3: the API connects as the table owner
API = {"users": {"SELECT", "INSERT", "UPDATE"}, "files": {"SELECT", "INSERT", "UPDATE", "DELETE"},
       "grants": {"SELECT", "INSERT", "DELETE"}, "sessions": {"SELECT", "INSERT", "DELETE"}}   # what the code actually does
pairs = lambda role: sum(len(a) for a in role.values())
destroy = lambda role: sum(len(a & {"DELETE", "DDL"}) for a in role.values())
for name, role in (("owner role", OWNER), ("scoped role", API)):
    print(f"{name:12} {pairs(role):>2} pairs, {destroy(role)} of them destroy data")

# Password hashing parameters against the five scrypt settings OWASP lists (log2 of N, r, p) and the memory it gives for each.
OWASP_SCRYPT = {(17, 8, 1): 128, (16, 8, 2): 64, (15, 8, 3): 32, (14, 8, 5): 16, (13, 8, 10): 8}     # MiB
for setting in ((14, 8, 1), (17, 8, 1), (14, 8, 5)):
    verdict = f"listed, {OWASP_SCRYPT[setting]} MiB" if setting in OWASP_SCRYPT else "NOT one of the five"
    work = 2 ** setting[0] * setting[1] * setting[2]               # a cost model: N * r * p
    print(f"scrypt N=2^{setting[0]}, r={setting[1]}, p={setting[2]}: {verdict}; work N*r*p = {work:,}")
```

Output:

```text
owner role   20 pairs, 8 of them destroy data
scoped role  13 pairs, 3 of them destroy data
scrypt N=2^14, r=8, p=1: NOT one of the five; work N*r*p = 131,072
scrypt N=2^17, r=8, p=1: listed, 128 MiB; work N*r*p = 1,048,576
scrypt N=2^14, r=8, p=5: listed, 16 MiB; work N*r*p = 655,360
```

The owner role reaches 20 pairs, 8 of them destroying data. (Counting only DELETE and schema changes as destructive is my own choice; UPDATE also overwrites data and is not counted.) The scoped role reaches 13, and 3 destroy data: deleting files, grants and sessions, which Parcel's code does need. The count is as crude as lecture 3 said, since it weighs all pairs alike. It does turn "the API has too much access" into a number you can lower and test. The scrypt line shows the parameter check: N = 2^14, r = 8, p = 1 is in none of the five. The last column of the output is a cost model from the structure of scrypt: it runs p independent mixing passes, each with parameter N over a block of 128 r bytes [RFC7914], so for a given block size the work grows with N times p. By that count N = 2^17 with p = 1 does 1,048,576 units of work, N = 2^14 with p = 5 does 655,360, and the shipped N = 2^14 with p = 1 does 131,072. The count is a model and not a timing. Two fixes pass: raise N to 2^17 and keep p = 1, or keep N = 2^14 and raise p to 5. OWASP calls the five settings a similar minimal level of defense, trading memory against parallelism [OWASPPw]: the first needs 128 MiB for each hash, the second 16 MiB and five times the work of the shipped setting. A reviewer should ask how much memory the host can give each login.

Both findings share a shape: the code is right, and the configuration around it is not. That is why the rubric asks for a test of the configuration, in the build, which fails if someone changes a role or a parameter.

## 9. Sinks and walls: the file name and the thumbnailer

**F5: a file name reaches sinks with no defense.** Lecture 5's habit is to follow one input to every place that interprets it. The input is a file name, chosen by the user. It reaches the database, the page, the file path, a command line and a log. In v0.3 the thumbnailer builds `convert NAME thumb.png` for a shell, and the logs are plain text. Lecture 5 showed what the first allows. It named the log as a sink too and left its defense to lecture 7, which showed what a plain-text log allows. ASVS lists the same defenses as separate requirements: parameterized queries (1.2.4), protection against OS command injection (1.2.5), file paths built from internal data, or else from strictly validated user file names (5.3.2) and encoding in logging components (16.4.1) [ASVS5].

**F6: the thumbnailer is not contained.** It parses files that strangers upload, so it is the component you assume will be taken over. In v0.3 it runs as the service user, with the service's secrets in its environment, and no other wall. Lecture 6 measured what that leaves open. The table is copied here as data. I did not re-run it for this lecture, and its numbers come from lecture 6's run on one kernel.

```python
# Lecture 5: one input, a file name, and every place it is interpreted. v0.3: the worker builds "convert NAME thumb.png" for a shell, and logs are plain text.
SINKS = {"SQL query": "bound parameter", "shell command": None, "HTML page": "output encoding", "file path": "resolve, then check", "log line": None}
print("sinks of one file name:", len(SINKS), "| with no defense:", [s for s, d in SINKS.items() if d is None])

# Lecture 6's measured table, copied as data (not re-run here): which abilities each layer leaves open to a compromised thumbnailer.
ALL = {"env secret", "parent environment", "private file", "shared file", "loopback", "other processes", "signal", "fork flood", "kernel call"}
OPEN = {"A same user and environment":   set(ALL),
        "B + scrubbed environment":      ALL - {"env secret"},
        "C + namespaces":                {"private file", "shared file", "fork flood", "kernel call"},
        "D + Landlock file rule":        {"fork flood", "kernel call"},
        "E + 32-task cgroup limit":      {"kernel call"}}
for layer, abilities in OPEN.items():
    print(f"{layer:30} {len(abilities)} open")
print("still open at E:", sorted(OPEN["E + 32-task cgroup limit"]), "- every layer runs on the host's kernel")
```

Output:

```text
sinks of one file name: 5 | with no defense: ['shell command', 'log line']
A same user and environment    9 open
B + scrubbed environment       8 open
C + namespaces                 4 open
D + Landlock file rule         2 open
E + 32-task cgroup limit       1 open
still open at E: ['kernel call'] - every layer runs on the host's kernel
```

Two sinks in five have no defense. And the thumbnailer as deployed leaves 9 abilities open to a compromised parser, where the layer-E design leaves 1.

![[diagram: 08-open-abilities | What a compromised thumbnailer can still do under each layer, from lecture 6's measured table. Bars count open abilities and are drawn in the alert color.]]

The ability that stays open at layer E is asking the kernel a question, a system call, because every layer in lecture 6's run shares the host's kernel. Lecture 6 named the missing kind of wall, a second kernel or a user-space kernel, and did not run one. A review should say so: the rubric row can reach a 2 for the abilities that were tested and should record the one that no layer here removes. ASVS's version is documentation first: the documentation highlights the parts of the application that use dangerous functionality (15.1.5), and the application adds protections around them, such as sandboxing, containerization or network isolation (15.2.5) [ASVS5].

## 10. Operations and decisions: the log and the owner

**F7: the log leaks and has no retention.** In v0.3 debug logging is on in production and logs full request headers, and nobody has written down how long logs are kept. Each is a finding by lecture 7's standard. Debug modes should be off in production (ASVS 13.4.2). Credentials may not be logged, and session tokens only hashed or masked (16.2.5). And an inventory of what is logged, where, who can read it and for how long is a requirement of its own (16.1.1) [ASVS5]. The fix is mostly deletion: remove the header dump, turn debug off, write the retention in the inventory, and add the canary test from lecture 7.

**F8: a decision with no owner.** The last row is the one that connects the review to the model. A response is complete when it has an owner and a date. The response for flow 9 has neither. OWASP is explicit that after a transfer the team must still document who owns the remaining controls and the residual risk, and that decisions must be kept current as the system changes [OWASPTM]. Lecture 1 gave the test of a real acceptance: a name and a date.

## 11. Reviewing what you did not write

A review that stops at the code the team wrote misses much of what runs. Parcel's thumbnailer calls an image library, its mail job calls a mail client, and its logs go through a logging library. NIST's SSDF asks three things about such components. PW.4.1: acquire and maintain well-secured third-party components, with the example of reviewing each in the context of its expected use and repeating the review if the use changes substantially. PW.4.4: verify that acquired components comply with the organization's requirements throughout their life cycles, for example by regularly checking for publicly known unfixed vulnerabilities and building automatic detection into the toolchain. PS.3.2: collect and maintain provenance data for all components of a release, for example in a software bill of materials [SSDF]. Lecture 9 goes beyond this manifest check: it follows a package from its author through the index, the build pipeline and the install, and runs the checks.

ASVS 5.0.0 turns these into checks a reviewer can make [ASVS5]. Requirement 15.1.1 (level 1) asks that the documentation define risk-based time frames for fixing vulnerable components, and 15.2.1 (level 1) that the application contain no component that has breached them. Requirement 15.1.2 (level 2) asks for an inventory, such as an SBOM, with components coming from pre-defined, trusted repositories. Requirement 15.2.4 (level 3) asks that third-party components and all their transitive dependencies come from the expected repository, with no risk of a dependency confusion attack. Requirements 15.1.4 and 15.1.5 (level 3) ask that the documentation highlight risky components and dangerous functionality, which is the link to lecture 6: a component that parses hostile input is the component you assume will be taken over. The question for each entry is therefore not only "is it patched" but "does it parse what strangers send, and is it inside a wall?"

The program reviews an invented manifest for Parcel v0.3 against four questions taken from those requirements. The 30-day window and the manifest are my own example.

```python
# name, version pinned?, from the expected repository?, direct dependency?, parses hostile input?, days a fix has been available (None: no known issue)
DEPS = [("web-framework", True, True, True, False, None), ("image-library", True, True, True, True, 41),
        ("mail-client", False, True, True, False, None), ("json-logger", True, True, True, False, None),
        ("pdf-preview", True, False, True, True, None), ("tiny-utils", False, True, False, False, 5)]
WINDOW = 30            # the documented remediation window in days (ASVS 15.1.1 asks the documentation to define one)

def flags(pinned, expected, direct, parses, fix_days):
    out = []
    if not pinned: out.append("version not pinned")
    if not expected: out.append("not from the expected repository")
    if fix_days is not None and fix_days > WINDOW: out.append(f"fix available {fix_days} days, window {WINDOW}")
    if parses: out.append("parses hostile input: needs a wall")
    return out

review = {name: flags(*rest) for name, *rest in DEPS}
for name, f in review.items():
    print(f"{name:14}", "; ".join(f) or "-")
print(len([f for f in review.values() if f]), "of", len(DEPS), "components have a flag;",
      sum(any("wall" in x for x in f) for f in review.values()), "parse hostile input;",
      sum(not d[3] for d in DEPS), "is transitive")
```

Output:

```text
web-framework  -
image-library  fix available 41 days, window 30; parses hostile input: needs a wall
mail-client    version not pinned
json-logger    -
pdf-preview    not from the expected repository; parses hostile input: needs a wall
tiny-utils     version not pinned
4 of 6 components have a flag; 2 parse hostile input; 1 is transitive
```

Four of six components carry a flag, and the two that parse hostile input are the two that deserve the most attention: the image library has a fix that has been available for 41 days against a 30-day window, and the PDF previewer comes from outside the expected repository. As with the other findings, each flag becomes a finding with an owner, a date and a check, and the checks are cheap to put in the build: fail it if a manifest entry is unpinned, if a source is not on the list, or if a known fix has been available longer than the window. The model has gaps that a reviewer should name. A manifest lists what the team declared, and the transitive entries are the ones a team forgets. A flag-free manifest says the declared components are in order, not that the components are safe.

## 12. Ranking, writing up, and closing the loop

You cannot fix eight findings at once. Lecture 1's two-pass ranking applies unchanged: order by exposure, then, inside the top group, by the asset at the end of the path. My ranking of Parcel v0.3 is a judgment, and I give the reason with each.

1. **F2, the revoked link.** Anyone holding a link, which may have been forwarded, reads a file the owner thought was private, for up to a week. It touches the product's main asset, the files, through an exposed route.
2. **F5 and F6 together, the shell and the weak wall.** A file name that reaches a shell, in a process that runs as the service user with its secrets in the environment, is a short path from an upload to the service's credentials. Either fix helps, and the pair is worse than the sum.
3. **F3, the owner role.** A compromise of the API can destroy tables. It is one step behind the others because it needs a compromise first.
4. **F1, the stale model and the broken promise.** A prerequisite for trust in the rest, and cheap to fix.
5. **F7, the log.** A leak of credentials to whoever reads the logs.
6. **F4 and F8.** A weak hash parameter that matters only if the database is stolen, and an unowned decision.

Reasonable reviewers would order these differently. The point of writing the reason down is that a colleague can argue with it.

Write each finding so that it can be checked. A useful shape has these fields: an id; the rubric row; the element or flow; the observable fact, stated so that a second person can see it; the asset affected; the response (mitigate, eliminate, transfer or accept); an owner; a date; and the check that will show it is fixed. "Access control is weak" fails the test of the fourth field. "Opening a link 60 seconds after revoking the share returns the file" passes.

Then close the loop. For every fixed finding, add a check that fails if the fix is undone, and watch it fail once. Add the check to the build. The OWASP review guidance recommends standardized checklists and templates and tracking metrics on review effectiveness [OWASPCR]. The worked example below runs the whole rubric as code, so that the checks are the checklist.

## Worked example

The reviewer below is the rubric as code. A design is a dictionary of facts. Each row is a function that returns a score and, when the score is 0 or 1 because of a fact, a note. The program reviews three states of the same design: v0.3 as found, v0.4 with every finding fixed, and v0.5 with a check added for each row. It reuses the data from the earlier blocks. Everything in it is my own model of Parcel; the scores describe the rules I wrote.

```python
# The rubric as code. A design is a dict of facts; each row returns 0 (missing or violated), 1 (claimed, no check) or 2 (evidenced by a check that can fail).
def row1(d):    # lecture 1: does the model match the system, and does a check keep it so?
    if not d["diagram_matches_deployment"]:
        return 0, f"a deployed component and its flows are not in the diagram ({prompts(E3, F3) - prompts(ELEMENTS, FLOWS)} STRIDE prompts and a new top flow unreviewed)"
    return (2 if d["ci_compares_diagram"] else 1), ""
def row2(d):    # lecture 2: one decision function, at the data, deny by default, every request
    if not (d["one_decision_function"] and d["deny_by_default"] and d["link_checks_grant_row"]):
        return 0, "a revoked share keeps working through its signed link until the link expires"
    return (2 if d["enumeration_test"] else 1), ""
def row3(d):    # lecture 3: reach no larger than the job
    if d["api_db_role"] == "owner":
        return 0, f"the API connects as the table owner: {pairs(OWNER)} pairs, {destroy(OWNER)} destructive, where its code needs {pairs(API)} and {destroy(API)}"
    return (2 if d["privilege_test"] else 1), ""
def row4(d):    # lecture 4: parameters from the list, tags first, keys from a CSPRNG
    if d["scrypt"] not in {(17, 8, 1), (16, 8, 2), (15, 8, 3), (14, 8, 5), (13, 8, 10)}:
        return 0, "scrypt N=2^14, r=8, p=1 is not one of OWASP's five settings (a speed-test value shipped)"
    return (2 if d["config_test_params"] else 1), ""
def row5(d):    # lecture 5: every sink of every input has a defense
    bad = [s for s, defense in d["sinks"].items() if defense is None]
    if bad:
        return 0, f"a file name reaches {len(bad)} sinks with no defense: {', '.join(bad)}"
    return (2 if d["canary_tests"] else 1), ""
def row6(d):    # lecture 6: the parser of hostile files is contained
    if d["thumb_layer"] == "A":
        return 0, f"the thumbnailer runs as the service user with its secret in the environment: {len(OPEN['A same user and environment'])} abilities open"
    return (2 if d["ability_test"] else 1), ""
def row7(d):    # lecture 7: what is logged, what never is, for how long, and where
    if d["debug_in_prod"] or d["logs_headers"] or not d["retention_documented"]:
        return 0, "debug logging of full headers is on, and no retention period is written down"
    return (2 if d["log_canary_test"] else 1), ""
def row8(d):    # lecture 1, section 7: every top flow has a response, an owner and a date
    recorded = d["responses"]
    if any(i not in recorded for i in d["top_flows"]):
        return 0, "a top flow has no recorded response"
    if any(owner is None or date is None for _, owner, date in (recorded[i] for i in d["top_flows"])):
        return 1, "the response for flow 9 names no owner for the residual risk"
    return 2, ""
ROWS = [row1, row2, row3, row4, row5, row6, row7, row8]
NAMES = ["model", "access", "reach", "crypto", "sinks", "contain", "logging", "responses"]
LECTURE = [1, 2, 3, 4, 5, 6, 7, 1]

V03 = dict(diagram_matches_deployment=False, ci_compares_diagram=False,
           one_decision_function=True, deny_by_default=True, link_checks_grant_row=False, enumeration_test=True,
           api_db_role="owner", privilege_test=False, scrypt=(14, 8, 1), config_test_params=False,
           sinks=dict(SINKS), canary_tests=False, thumb_layer="A", ability_test=False,
           debug_in_prod=True, logs_headers=True, retention_documented=False, log_canary_test=False,
           top_flows=[1, 2, 9], responses=dict(RESPONSES))
V04 = dict(V03, diagram_matches_deployment=True, link_checks_grant_row=True, api_db_role="scoped", scrypt=(17, 8, 1),
           sinks={s: d or {"shell command": "argument list", "log line": "structured JSON"}[s] for s, d in SINKS.items()},
           thumb_layer="E", debug_in_prod=False, logs_headers=False, retention_documented=True,
           top_flows=[1, 2, 9, 11], responses={**RESPONSES, 9: ("transfer: provider sends mail, no file names in it", "api owner", "2027-02-01"),
                                            11: ("eliminate: reminder mail carries the file id only", "api owner", "2027-02-01")})
V05 = dict(V04, ci_compares_diagram=True, privilege_test=True, config_test_params=True, canary_tests=True, ability_test=True, log_canary_test=True)

def review(d):
    results = [row(d) for row in ROWS]
    return [score for score, _ in results], [note for _, note in results if note]

print(f"{'row':10}{'lecture':>8}  {'v0.3':>5}{'v0.4':>6}{'v0.5':>6}")
scored = {name: review(d) for name, d in (("v0.3", V03), ("v0.4", V04), ("v0.5", V05))}
for i, name in enumerate(NAMES):
    print(f"{name:10}{LECTURE[i]:>8}  " + "".join(f"{scored[v][0][i]:>{w}}" for v, w in (("v0.3", 5), ("v0.4", 6), ("v0.5", 6))))
print(f"{'total':10}{'':>8}  " + "".join(f"{sum(scored[v][0]):>{w}}" for v, w in (("v0.3", 5), ("v0.4", 6), ("v0.5", 6))) + "  of 16")
print()
for n, note in enumerate(scored["v0.3"][1], 1):
    print(f"F{n}: {note}")
```

Output:

```text
row        lecture   v0.3  v0.4  v0.5
model            1      0     1     2
access           2      0     2     2
reach            3      0     1     2
crypto           4      0     1     2
sinks            5      0     1     2
contain          6      0     1     2
logging          7      0     1     2
responses        1      1     2     2
total                   1    10    16  of 16

F1: a deployed component and its flows are not in the diagram (12 STRIDE prompts and a new top flow unreviewed)
F2: a revoked share keeps working through its signed link until the link expires
F3: the API connects as the table owner: 20 pairs, 8 destructive, where its code needs 13 and 3
F4: scrypt N=2^14, r=8, p=1 is not one of OWASP's five settings (a speed-test value shipped)
F5: a file name reaches 2 sinks with no defense: shell command, log line
F6: the thumbnailer runs as the service user with its secret in the environment: 9 abilities open
F7: debug logging of full headers is on, and no retention period is written down
F8: the response for flow 9 names no owner for the residual risk
```

Read the table by column. v0.3 scores 1 of 16: only the decision row gets a 1, because the responses exist, though flow 9 has no owner. Each of the other rows is a 0, a violation with a fact behind it, and the eight lines under the table say what each fact is. v0.4 fixes the findings and scores 10 of 16. The access row is already a 2, because the enumeration test from lecture 2 existed and now passes, and the decision row is a 2 because both new responses have owners and dates. Every other row is a 1: the fix is made and nothing yet shows it holds. v0.5 adds a check for each, and reaches 16 of 16.

![[diagram: 08-score-states | The eight rubric rows for three states of Parcel's design. Alert color: missing or violated. Neutral outline: claimed. Control color: evidenced by a check. Each cell also carries its score as a number.]]

Three things the table does not say. It does not say Parcel v0.5 is secure: 16 of 16 means every row has a check that passes, and the rubric has eight rows. It does not say the checks are good; each is only as strong as its ability to fail, which is why the lecture asked you to watch one fail. And it says nothing about the threats nobody thought of. The next section is about that.

## Limits and open questions

**What is established.** The practice has a standing in the sources: NIST asks for design review by people who were not involved in the design, or by automation [SSDF] [SSDF12]; OWASP lists the questions a model review should ask [OWASPTM]; ASVS separates documentation from implementation and says that automation is not the same as running a tool [ASVS5]. Those are the working agreements this lecture rests on.

**The rubric is mine.** The eight rows follow this course. They are not a standard, and a different course would produce different rows. The 0, 1, 2 scale is also mine; ASVS uses pass and fail. The worked review is an invented design, and its findings, scores and ranking are a worked example, not facts about any real product.

**The rubric has no row of its own for third-party components.** Section 11 shows the pass, and a longer rubric would add it as a ninth row.

**A review sees what the model and the reviewer can see.** Lecture 1 made the point that the absence of findings in an area is weak evidence, because an area nobody thought of looks the same as an area that is safe. Saltzer and Schroeder wrote in 1975 that no one knows how to build a system without flaws, and that the alternative is to rely on design principles that reduce their number and seriousness [SaltzerSchroeder]. A review inherits that limit. The Manifesto lists the "Hero Threat Modeler" among its anti-patterns, the belief that the practice depends on one person's ability, and recommends multiple representations because no single view is ideal [Manifesto]. In practice that means more than one reviewer and more than one picture.

**Independence has a cost and an unmeasured benefit.** NIST asks for reviewers not involved in the design [SSDF]. The sources I opened do not measure how much that improves the findings. It is a reasonable practice; I cannot give you a number for what it buys.

**The effectiveness of reviews is not measured in the sources I opened.** The OWASP review guidance lists "track metrics on review effectiveness" as a best practice [OWASPCR], and gives no figures. I make no claim about how many defects a review of this kind finds.

**Checklists are a risk as well as a tool.** The Manifesto values a culture of finding and fixing design issues over checkbox compliance [Manifesto]. A rubric used as a form to fill in can pass a design that a thoughtful reader would stop. Use it to start the conversation and keep the free-form question, "what else could go wrong here?"

**Evidence decays.** A test that passed last year says nothing about this release, and a diagram that matched last quarter does not match now. Section 6's reminder job is how models rot: the change was reasonable and the model was not updated.

**Open question.** How a team should decide which changes need a review is a judgment. OWASP distinguishes baseline and diff-based reviews [OWASPCR], and my triggers in the next section are suggestions, not findings from a source.

## In practice

**Keep the model beside the code and review the change, not only the system.** A pull request that adds a component, a flow, a data type, a dependency, a new route to an existing object or a new place where user-chosen text is interpreted should update the one-page model in the same change. That is a diff-based review in OWASP's sense [OWASPCR]. These triggers are my own list.

**Make the rubric a checklist in the pull request template**, with the eight questions and a place to link the evidence. Reviewers then ask "where is the test?" and not "does this look right?"

**Write the checks that stay.** Four are worth having in almost any service. A deployed-versus-drawn comparison that fails when a component exists and the model lacks it. An enumeration test that opens every route and every id as a stranger. A test that the database role can do what the code needs and nothing more. And a hostile-input corpus per sink.

**A finding, written so it can be checked:**

```yaml
id: F2
row: access (lecture 2)
where: GET /s/<link>, the signed share link
fact: opening a link 60 seconds after the owner revokes the share returns the file
asset: uploaded files (confidentiality)
response: mitigate: look up the grant row on every use of a link
owner: api owner
date: 2027-02-01
check: test_link_rejected_after_revoke, run in CI; fails if the lookup is removed
```

**In a review meeting**, ask for evidence on each claim. "We check authorization everywhere" gets the answer "show me the test that tries every route as a stranger." Bring someone who did not design the system, and someone from the product side, who knows what is being added.

Common mistakes: reviewing the document and not the deployment; accepting a claim because the author is sure; fixing a finding without adding a check; scoring a row 2 for a test nobody has seen fail; letting a decision stay "accepted" without a name and a date; and reviewing once, at launch, and never again.

## Explain it back

<details><summary>Explain to a colleague what a security review is and how it differs from threat modeling and from a penetration test.</summary>

A good explanation covers:
- Threat modeling builds the model: assets, flows, boundaries, threats and responses. A review answers the fourth question, "did we do a good enough job?", by checking the design against that model.
- A review checks the model too: does the diagram match what is deployed, and are responses real?
- A penetration test attacks a running system; a review reads and questions a design and its evidence, and can happen before the code exists.
- The output is findings with owners and dates, and checks that keep them fixed.

</details>

<details><summary>Explain the 0, 1, 2 scoring and why "claimed" is its own score.</summary>

A good explanation covers:
- 0 is missing or violated; 1 is claimed with no check; 2 is evidenced by a check that can fail.
- ASVS treats documenting a decision and implementing it as two separate activities, so a design document alone cannot earn the top score.
- A check you have never seen fail is a claim in another form, as the canary test showed in lecture 7.
- The total is not a security level; read the rows, and note the scale is the lecturer's own.

</details>

<details><summary>Explain how a signed share link can bypass an otherwise correct access check.</summary>

A good explanation covers:
- Complete mediation: every access to every object must be checked for authority, and the link is a second route to the same file.
- The tag proves integrity (nobody edited the id or the expiry), not authorization (the owner still wants this share to exist).
- In the worked run the revoked link worked for 604,740 seconds, 7.00 days, until it expired.
- The fix is a grant lookup on each use; the cost is one lookup, and the alternatives are shorter expiry or a revocation list.

</details>

<details><summary>Explain how you would rank the findings of a review and what you write down besides the rank.</summary>

A good explanation covers:
- Two passes: exposure first (crossing a boundary, carrying attacker-chosen bytes into an interpreter), then the asset at the end of the path.
- Write the reason for the order, so others can disagree with the reason.
- Each finding gets an observable fact, a response among the four, an owner, a date and a check.
- Fixing means adding a check that fails if the fix is undone.

</details>

## Interview questions

<details><summary>1. What is a security design review, and what do you need before you start?</summary>

**Model answer.** A review checks a design, or a change to one, against its threat model and against requirements, ideally by someone who did not design it, and produces findings with owners. I need the model: data-flow diagram, assets, attacker capabilities and the decisions with owners and dates. I also need the design description, an inventory of what is actually deployed, and access to the tests and build, so I can ask for evidence and not rely on what people tell me. First step: compare the model with the deployment.

**Common weak answer.** "I read the design and look for vulnerabilities." It has no input beyond the document, no output beyond opinion, and no check of the model itself.

**Follow-up: Why check the model first?** Every later conclusion is about the system the model describes. If a component is deployed and not drawn, the review is about the wrong system.

</details>

<details><summary>2. A design document says "all endpoints check authorization." How do you review that claim?</summary>

**Model answer.** I treat it as a claim and ask for evidence. Is there one decision function, called on every route, at the data, denying by default? Then I ask for a test that tries every route and every object id as a user who owns nothing, and I look for routes that reach the same objects another way: signed links, exports, background jobs, admin tools. I want to see that test fail when a check is removed.

**Common weak answer.** "Check that each handler calls the permission function." It reads the code for the intended routes and misses the second route, such as a link that skips the grants table.

**Follow-up: What principle is the signed-link example breaking?** Complete mediation: every access to every object must be checked for authority.

</details>

<details><summary>3. How do you prioritize findings from a review?</summary>

**Model answer.** In two passes. First by exposure: does the path cross a trust boundary, and does it carry attacker-chosen bytes into something that interprets them. Then, inside the top group, by the asset at the end of the path. I write the reason for the order with each item. The ranking is a judgment and a heuristic, and I say so.

**Common weak answer.** "By severity score." A single score hides the reasoning, and likelihood and impact are hard to calculate; the fix cost is ignored.

**Follow-up: Give an example of two findings that are worse together.** An unguarded shell command in a process that runs as the service user with the secrets in its environment: either fix helps, and the pair is a short path from an upload to the credentials.

</details>

<details><summary>4. What is the difference between a claim and evidence, and why does it matter in a review?</summary>

**Model answer.** A claim is a statement in a document or from a person. Evidence is a check that can fail, and passes: a test, a configuration check, a measured result. ASVS separates documenting a decision from implementing it. A review that accepts claims reports what the team intends, not what the system does. I score a row as evidenced only when I have seen the check fail once.

**Common weak answer.** "A scanner passed, so it is evidenced." ASVS says testable using automation does not mean running an off-the-shelf tool, and scanners cannot fully verify access control and business logic.

**Follow-up: How do you watch a check fail?** Revert the fix or plant the fault, run the check, and see it fail. For a leak test, plant a canary secret and see the test find it.

</details>

<details><summary>5. When should a design be reviewed again?</summary>

**Model answer.** When it changes in ways that alter the model: a new component or flow, a new data type, a new dependency, a new route to an existing object, a new place where user-chosen text is interpreted. The review is then a diff-based one: what changed, what controls does it touch, what do the responses assume. I also want the model updated in the same change, and a check in the build that fails when what is deployed differs from what is drawn.

**Common weak answer.** "Once a year," or "at launch." The reminder job in the worked example broke a recorded promise with one reasonable feature.

**Follow-up: How would you make the check cheap?** Keep the diagram as data beside the code and compare its elements with the deployment inventory in the build.

</details>

<details><summary>6. Who should review a design, and what are the risks of the author reviewing it alone?</summary>

**Model answer.** A qualified person who was not involved in the design, or automated checks, as NIST's SSDF asks, with the product side in the room too. The author reads what is intended; a fresh reader reads what is written. One person alone is also a risk in itself: the Manifesto names the hero modeler as an anti-pattern and recommends more than one representation.

**Common weak answer.** "The security team." It leaves out the people who know what is being added, and it puts the whole practice on one team.

**Follow-up: Does independence guarantee better findings?** Nothing I opened measures that. It is a reasonable practice, and the benefit is unquantified.

</details>

## Check yourself

<details><summary>What does a security review check that threat modeling does not?</summary>It checks the design against the model: whether the diagram matches what is deployed, whether each recorded response is real and has an owner, and whether the evidence exists. It answers "did we do a good enough job?"</details>

<details><summary>In the rubric, what is the difference between a row scored 1 and a row scored 2?</summary>A 1 means the design claims the control and nothing shows it holds. A 2 means a check exists that can fail, and passes. The difference is the one ASVS draws between documenting a decision and implementing it.</details>

<details><summary>Why did the revoked share link keep working for 7.00 days, and what fixes it?</summary>The link's tag and expiry were checked, but not the grant row, so integrity was checked and authorization was not. Looking up the grant on each use completes mediation, at the cost of one lookup.</details>

<details><summary>scrypt with N = 2^14, r = 8, p = 1 is flagged. Name one setting that would pass and what it trades.</summary>N = 2^17 with p = 1 (128 MiB) passes, or N = 2^14 with p = 5 (16 MiB). OWASP calls them similar in strength; the first trades memory for the second's parallelism, and by the N times r times p count the second does less work (655,360 against 1,048,576). The check is that the combination is one of OWASP's five listed settings.</details>

<details><summary>Why does a score of 16 of 16 not mean the design is secure?</summary>It means every row of an eight-row rubric has a check that passes. Threats nobody thought of are not in the rubric, the checks are only as good as their ability to fail, and the design changes after the review.</details>

## References
