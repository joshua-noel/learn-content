---
format: 2
course: security-foundations
order: 1
slug: assets-and-threat-models
title: Assets and threat models
promise: Draw a small system's data flows and trust boundaries, list what is worth protecting and from whom, decide which flows to review first, and keep the result as a model you can test.
visibility: public
video: false
minutes: 55
objectives:
  - Separate an asset, a threat and a vulnerability, and say which property of an asset (confidentiality, integrity, availability) a threat would break.
  - Draw a data-flow diagram with the five element types, mark where it crosses a trust boundary, and say why a flow inside a zone can still need review.
  - Describe an attacker by capability instead of by name, count a service's entry points, and use both to decide what to defend.
  - Apply STRIDE per element to a diagram, count the prompts it produces, and turn a prompt into one of the four responses with an owner.
  - Use an attack tree to find the cheapest attack and predict where it moves after a fix; rate a threat with a published method and say what the rating cannot tell you; keep a model as code with checks that fail when it goes stale.
prerequisites: []
sources:
  - { id: Manifesto, title: "Threat Modeling Manifesto (current version, read 2026-11-24)", url: "https://www.threatmodelingmanifesto.org/", used_for: "definition of threat modeling; the four key questions; values, principles and anti-patterns" }
  - { id: OWASPTM, title: "OWASP Threat Modeling Cheat Sheet (read 2026-11-24)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html", used_for: "process phases; STRIDE table with the violated property; ranking caveat; Shostack's four responses; method table; review questions" }
  - { id: STRIDE06, title: "Uncover Security Design Flaws Using the STRIDE Approach (Hernan, Lambert, Ostwald and Shostack, MSDN Magazine, November 2006; re-read 2026-11-26)", url: "https://learn.microsoft.com/en-us/archive/msdn-magazine/2006/november/uncover-security-design-flaws-using-the-stride-approach", used_for: "the five DFD element types; trust boundaries; STRIDE per element; the rules for a sensible DFD (sinks, collapsing, context and breakout diagrams); threats inside a boundary; mitigation by technology; threat trees as prompts" }
  - { id: NISTAsset, title: "NIST CSRC Glossary: asset, threat, vulnerability (read 2026-11-24)", url: "https://csrc.nist.gov/glossary/term/asset", used_for: "definitions of asset (SP 800-160), threat (FIPS 200, SP 800-128) and vulnerability (FIPS 200). The threat and vulnerability entries are at /glossary/term/threat and /glossary/term/vulnerability" }
  - { id: SchneierTrees, title: "Attack Trees (Bruce Schneier, Dr. Dobb's Journal, December 1999)", url: "https://www.schneier.com/academic/archives/1999/12/attack_trees.html", used_for: "AND and OR nodes; propagation of cost; attackers and their characteristics; creating and using trees" }
  - { id: SaltzerSchroeder, title: "The Protection of Information in Computer Systems (Saltzer and Schroeder, Proceedings of the IEEE, 1975)", url: "https://web.mit.edu/Saltzer/www/publications/protection/", used_for: "the eight design principles and the statement that no one knows how to build a flawless system" }
  - { id: OWASPRisk, title: "OWASP Risk Rating Methodology (Jeff Williams; community.owasp.org page, read 2026-11-26)", url: "https://community.owasp.org/OWASP_Risk_Rating_Methodology", used_for: "risk as likelihood times impact; the eight likelihood factors and four technical impact factors with their 0 to 9 options; the averaging rule, the LOW/MEDIUM/HIGH bands, the severity matrix; the worked example (4.375, 7.25, 2.25); the page's own disclaimer about debate and other methods" }
  - { id: CVSS4, title: "Common Vulnerability Scoring System v4.0: User Guide (FIRST, document version 1.2, read 2026-11-26)", url: "https://www.first.org/cvss/v4.0/user-guide", used_for: "the statement that a CVSS Base score measures severity and should not be used alone to assess risk; the CVSS-B, BE, BT and BTE nomenclature" }
  - { id: OWASPSurface, title: "OWASP Attack Surface Analysis Cheat Sheet (read 2026-11-26)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Attack_Surface_Analysis_Cheat_Sheet.html", used_for: "the definition of an attack surface; counting entry points by type; the link between surface changes and threat modeling" }
  - { id: PyTM, title: "OWASP pytm 1.4.1 (PyPI release; README and source as installed, 2026-11-26)", url: "https://github.com/OWASP/pytm", used_for: "threat modeling as Python code; the element classes and their controls; the threat library of 114 rules; --list and resolve()" }
checked: 2026-11-26
---
## In brief

Before you lock up a house, you ask three questions without noticing. What is in here that I would hate to lose? Who might try to get it, and what could they do? Where are the ways in?

The answers change what you do. The family photographs and the passport get the best hiding place. The shed full of old paint gets nothing special. The back door with the weak latch gets fixed before you buy a better front door. Spending the same effort on everything protects nothing well.

A **threat model** is those questions written down for a piece of software, plus a fourth: did we do a good enough job? You list the things worth protecting. You draw how information moves through the system, and you mark the lines where trust changes. You think of what could go wrong at each of those lines. Then you decide what to do about each problem: fix it, remove the feature, hand the risk to someone else, or accept it on purpose.

One correction to the house picture. In a house, trust is a place: inside is yours. In software, trust follows the data. A file a stranger uploaded stays the stranger's bytes after it is stored deep inside your system, and the program that opens it is the one attacked. So a good map marks where data came from, and not only which wall it crossed.

The result is not a certificate that the system is safe. It is a map. With a map you review the doors that matter first, and you can see which problems you have chosen to live with.

Where the analogy breaks: a house has a few doors, and a burglar must stand outside one to try it. Software has a door wherever data comes in, and a visitor can try a thousand doors a second from the other side of the world, at no risk. Worse, something you accept through one door can open another door from the inside, because what looked like data may later be run as instructions.

## 1. Four questions, and what a model is for

Threat modeling is analyzing representations of a system, such as a diagram, to find concerns about its security and privacy [Manifesto]. The Threat Modeling Manifesto, written by a working group of practitioners, puts the whole practice into four questions: what are we working on, what can go wrong, what are we going to do about it, and did we do a good enough job [Manifesto]. The OWASP cheat sheet turns them into four steps: model the system, identify and rank threats, choose responses, and review. It adds that there is "no universally accepted industry standard" for the process, only common parts [OWASPTM]. It is a design tool. It costs the least before the code exists, and it is meant to be kept up to date, not done once [OWASPTM].

This course follows one example. **Parcel** lets people upload files and share them by link. It has a browser, an API, a database, a file store, a worker that makes thumbnails of uploads, a log store and an outside email provider that sends "someone shared a file with you" messages. It is small enough to draw on one page, and it has the same shape as many real services.

A threat model sits among four neighboring activities, and people mix them up in interviews.

- **Threat modeling** works on a design. It asks what could go wrong and what to do, before or while you build.
- **Attack surface analysis** maps what parts of the system need to be reviewed and tested. OWASP defines the attack surface as the sum of all paths for data and commands into and out of the application, the code that protects those paths, all valuable data, and the code that protects that data. It says that changes to the surface should trigger threat modeling, and that threat modeling in turn helps you understand the surface [OWASPSurface]. Section 4 uses it.
- **Risk assessment** ranks what you found by how much it matters to the business. Section 9 runs one method.
- **Penetration testing** tries the running system. It finds what the model missed and what the code gets wrong, and it cannot find a flaw in a design nobody drew.

Each one feeds the others. The model says where to test; the test finds what the model missed.

## 2. Name the assets

NIST defines an **asset** as an item of value to stakeholders. An asset may be tangible or intangible: hardware, but also data, software, a service, or a reputation [NISTAsset]. A **threat** is any circumstance or event with the potential to harm an organization or its assets through a system, by unauthorized access, destruction, disclosure, modification or denial of service. A **vulnerability** is a weakness that a threat could exploit or trigger [NISTAsset]. In short: the asset is what you lose, the threat is what might happen, and the vulnerability is the weak spot that lets it.

For each asset, ask which property would hurt to lose. **Confidentiality** means only the right people can read it. **Integrity** means only the right changes can be made. **Availability** means it works when needed. Parcel's list:

| Asset | Where it lives | The property that matters most |
|---|---|---|
| Uploaded files | file store | Confidentiality: someone else reads them |
| Password hashes | database | Confidentiality: stolen, then guessed offline |
| Share grants (who may read what) | database | Integrity: a grant exists that the owner never made |
| Session records | database | Confidentiality: a stolen session is the user |
| Audit trail | log store | Integrity: edited, so nobody can prove what happened |
| The service itself | all of it | Availability: it is up when people need it |

Be honest about the list's limits. It names value to the people who run Parcel and use it. An asset nobody wrote down gets no protection by accident.

## 3. Draw the flows and the boundaries

The classic picture is a **data-flow diagram**. Hernan and colleagues at Microsoft give it four element types: data flows (data in motion), data stores (files, databases), processes (programs that compute) and external interactors (people and systems outside your design). For threat modeling they add a fifth thing: **trust boundaries**, which "represent the border between trusted and untrusted elements" and are "perhaps the most subjective" part of the picture [STRIDE06]. Two of their rules keep the diagram honest. Data is not created out of thin air, so every data store needs a reader or writer. And data does not go straight from a person to a disk, so a process always reads and writes it [STRIDE06].

Two more rules from the same article answer "how detailed?". Collapse similar elements: if several pieces are built with the same technology and sit inside the same trust boundary, model them as one. And do not draw both sides of a boundary in full at once. Keep a context diagram for the whole system, and break out one part into its own diagram when it needs detail [STRIDE06]. Parcel's diagram is a context diagram. If the thumbnailer grew a queue and three worker types, they would be one element here and a breakout diagram of their own.

![[diagram: 01-parcel-dfd | Parcel as a data-flow diagram. Dashed outlines are trust boundaries. Flows drawn in the alert color carry bytes that an attacker chose. Flows 1, 2 and 9 cross a boundary.]]

Look at flows 5 and 6. The upload arrives through flow 1, is stored by flow 5, and is read back by the thumbnailer in flow 6. Flow 6 never leaves the Parcel zone. But the bytes still came from whoever uploaded them, so the thumbnailer is a program that parses attacker-chosen input. Trust follows the data, not just the network. That is why the diagram marks which flows carry attacker-chosen bytes, and not only which cross a boundary.

### A boundary is a hypothesis

A purist might say a flow entirely inside a trust boundary needs no analysis, since you trust everything in there. Hernan and colleagues argue against that with a concrete case: the model may assume the database is on the same machine as the process, when it is actually remote. They add that even when the boundary holds today, "situations change", and defense in depth may be worth the cost [STRIDE06]. They call trust boundaries "perhaps the most subjective" element, and illustrate it with a person who trusts a mechanic with a car and a dentist with teeth, but not the dentist with spark plugs [STRIDE06]. Trust is relative to a task. The same diagram can put the thumbnailer inside the Parcel zone, because we run it, or outside, because it handles attacker-chosen bytes. Neither is wrong. They answer different questions: who operates it, and what could it be made to do.

So the diagram's boundary is a hypothesis about trust, and each prompt inside the boundary is a way to test it. When you later add isolation, a process boundary, a container or a virtual machine turns a modeling boundary into an enforced one. Until you enforce it, a dashed line on a drawing is only a claim (lecture 6 covers the walls).

## 4. Describe attackers by what they can do, and count the entry points

"Secure" means little until you ask "secure from whom?" and "for how long?" [SchneierTrees]. Schneier's point is that the attacker's skill, access and money decide which attacks are worth worrying about. For a small service, a list of capabilities beats a list of villains:

- **Anyone.** Can send any bytes to the public API.
- **A user.** Has a normal account, so can upload files and choose their names and contents.
- **A link holder.** Has a share link, perhaps forwarded or leaked.
- **Code inside one process.** Has run code in the thumbnailer or another part, through a bug or a dependency.
- **A log reader.** Can read the logs, as an insider or through a mistake.

The last two do not say how the attacker got there. That is deliberate. You cannot list every bug, so you ask what an attacker gets if one part falls. Hernan and colleagues make a related point: the attackers may be insiders, not outsiders [STRIDE06].

The attack surface gives the same list from the other side. OWASP's advice is to find the points of entry and exit (forms, headers and cookies, APIs, files, databases, messages), group them into types, count the points of each type, choose some cases per type, and review those. Then you do not need to know every endpoint to know the risk profile, and you can tell when it changes. It says to focus on two extremes: anonymous users, and highly privileged ones [OWASPSurface]. Parcel's entry points, in my own grouping:

| Type | Entry points | Who can reach it |
|---|---|---|
| Login and sessions | log in, log out, password reset | anyone |
| Data entry | upload a file (name, bytes), share a file | a user |
| Object access | download by id, download by link | a user, a link holder |
| Interfaces to other systems | mail to the provider | the API only |
| Files and stores read by our own code | the thumbnailer's read of an upload | a user, through the stored bytes |

Seven HTTP entry points in three types, one outbound interface, and one entry point that is not an HTTP route at all: the stored upload that the thumbnailer opens. OWASP's advice for a change is to ask whether it fits an existing type. A new route that behaves like the upload route is more of the same. A new "preview any URL" route is a new type, and it needs its own model [OWASPSurface]. An agent that reads documents adds another kind of entry, text that works as instructions; lecture 7 of the Agent Systems course takes that case apart.

## 5. Ask what can go wrong: STRIDE per element

**STRIDE** is a mnemonic from Microsoft for six kinds of threat. Each one violates a desirable property [OWASPTM]:

| Threat | Violates | In Parcel |
|---|---|---|
| **S**poofing | Authentication | Someone logs in as another user with a stolen session |
| **T**ampering | Integrity | A share grant is edited in the database |
| **R**epudiation | Accounting | A user denies deleting a file and no log shows it |
| **I**nformation disclosure | Confidentiality | Another user's file is downloaded |
| **D**enial of service | Availability | Huge uploads fill the file store |
| **E**levation of privilege | Authorization | A normal user reaches an admin action |

The 2006 Microsoft article names the property for repudiation "non-repudiation" [STRIDE06]; OWASP calls it accounting. Both mean that actions can be tied to whoever took them.

Do not apply all six to everything. STRIDE per element says which threats make sense for which part. Tampering, information disclosure and denial of service apply to every data flow and data store. All six apply to every process. Spoofing and repudiation apply to every external interactor. The analysis is done when each applicable pair has been considered, together with any threats unique to the trust boundaries [STRIDE06].

![[diagram: 01-stride-grid | Which STRIDE threats apply to which element type, and how many prompts Parcel's seven elements and nine flows produce.]]

Processes get all six, and that includes information disclosure, because a process holds valuable data in memory. The article points out that learning even the layout of a program can help an attacker take the next step [STRIDE06]. An interactor is outside your design, so only spoofing and repudiation are yours to consider.

Each cell is a question, not a finding. "Can the logs be tampered with?" may take thirty seconds to answer "only the API can append". But writing the answer down is the point. The count is not a target either. A prompt answered in one line, "append-only by construction", is a good outcome.

## 6. The diagram as data

A diagram that lives in a drawing tool cannot be counted, diffed or checked by a script. The same diagram as a few lines of data can. This program is the one behind Parcel's numbers. It uses only the standard library. The flow numbers it prints are the numbers on the diagram. The rule of "attacker bytes" and the asset-to-store map are my own modeling choices; change them and the output changes. Every program in this lecture runs on its own, in any order: later sections refer to earlier results, never to earlier variables.

```python
# Parcel, a small file-sharing service, as a data-flow diagram written as data.
ELEMENTS = {                  # name: (kind, trust zone)
    "visitor": ("interactor", "internet"), "email": ("interactor", "provider"),
    "api":     ("process", "parcel"),      "thumb": ("process", "parcel"),
    "db":      ("store", "parcel"),        "files": ("store", "parcel"),
    "logs":    ("store", "parcel"),
}
FLOWS = [                     # (from, to, carries attacker-chosen bytes?)
    ("visitor", "api", True),  ("api", "visitor", True),
    ("api", "db", True),       ("db", "api", False),
    ("api", "files", True),    ("files", "thumb", True),
    ("thumb", "files", False), ("api", "logs", True),
    ("api", "email", True),
]
PROMPTS = {"interactor": 2, "process": 6, "store": 3, "flow": 3}   # STRIDE per element
ASSETS = {"password hashes": "db", "share grants": "db", "session records": "db",
          "uploaded files": "files", "audit trail": "logs"}

zone = lambda n: ELEMENTS[n][1]
crosses = lambda f: zone(f[0]) != zone(f[1])
score = lambda f: crosses(f) + f[2]            # 1 point for each reason to look first

kinds = [v[0] for v in ELEMENTS.values()]
total = sum(PROMPTS[k] * kinds.count(k) for k in PROMPTS if k != "flow") + PROMPTS["flow"] * len(FLOWS)
print("STRIDE prompts:", total)
for i, f in enumerate(FLOWS, 1):
    print(i, f"{f[0]}->{f[1]}".ljust(14), "crosses a boundary" if crosses(f) else "-", "| attacker bytes" if f[2] else "")
top = [i for i, f in enumerate(FLOWS, 1) if score(f) == 2]
print("flows scoring 2:", top, "=", len(top) * PROMPTS["flow"], "of", total, "prompts")
RESPONSES = {1: "mitigate: authenticate and rate-limit", 2: "mitigate: encode output for its context", 9: "transfer: provider sends mail, no file names in it"}
print("scoring 2 with no recorded response:", [i for i in top if i not in RESPONSES])
print()
for name in (n for n, v in ELEMENTS.items() if v[0] != "store"):
    touches = {f[1] for f in FLOWS if f[0] == name} | {f[0] for f in FLOWS if f[1] == name}
    held = [a for a, store in ASSETS.items() if store in touches]
    print(f"{name:8} touches {len(touches)} neighbors, reaches {len(held)} assets")
```

Output:

```text
STRIDE prompts: 52
1 visitor->api   crosses a boundary | attacker bytes
2 api->visitor   crosses a boundary | attacker bytes
3 api->db        - | attacker bytes
4 db->api        - 
5 api->files     - | attacker bytes
6 files->thumb   - | attacker bytes
7 thumb->files   - 
8 api->logs      - | attacker bytes
9 api->email     crosses a boundary | attacker bytes
flows scoring 2: [1, 2, 9] = 9 of 52 prompts
scoring 2 with no recorded response: []

visitor  touches 1 neighbors, reaches 0 assets
email    touches 1 neighbors, reaches 0 assets
api      touches 5 neighbors, reaches 5 assets
thumb    touches 1 neighbors, reaches 1 assets
```

The elements are 2 interactors (the visitor and the email provider), 2 processes (the API and the thumbnailer), 3 stores and 9 flows, so STRIDE per element gives $2 \times 2 + 2 \times 6 + 3 \times 3 + 9 \times 3 = 52$ prompts. Three of the nine flows cross a trust boundary (1, 2 and 9). Seven carry attacker-chosen bytes (1, 2, 3, 5, 6, 8 and 9).

Notice flow 3, from the API to the database. It crosses no boundary, but I marked it as carrying attacker-chosen bytes, because a query is built from request fields. If the query is built unsafely, those bytes become part of the instruction the database runs. The lecture on injection takes that flow apart. A diagram that counted only boundary crossings would rank it at zero.

Flow 2, from the API back to the visitor, is the same case from the other side, and an earlier version of this model marked it clean. A page that shows a file name or a search term sends attacker-chosen bytes to the visitor's browser, which interprets them as HTML. The injection lecture found this by tracing one input to every sink. Flow 2 joins the top group and needs a recorded response of its own: output encoding for the context.

The last four lines of output ask a different question: if one element is compromised, what can it touch directly? The visitor and the email provider reach 0 assets. The API reaches 5, which is every asset in the asset table except availability. The thumbnailer reaches 1: the file store. That is the finding. The thumbnailer parses attacker-chosen files, and as drawn it can reach every user's files. A bug in an image library would hand an attacker all of them, not just the one being processed. The lectures on least privilege and on isolation show how to shrink that reach.

## 7. From a prompt to a decision

A prompt that turns into a threat needs a response. For each threat you keep, OWASP lists four, credited to Adam Shostack. **Mitigate**: reduce the likelihood. **Eliminate**: remove the feature or component that causes the threat. **Transfer**: give contractual or financial responsibility to another party, which does not reduce the likelihood itself. **Accept**: do nothing, on purpose, and write down why [OWASPTM]. Parcel could eliminate a "preview any URL" feature, transfer mail delivery to a provider, and accept that a user who forwards a link has shared the file.

STRIDE also tells you what kind of mitigation to look for. Hernan and colleagues say that recasting the table of threats and properties in terms of available technologies gives you an idea of what mitigations are necessary, and that choosing a technology means asking whether it can mitigate the threat and whether it would actually be used in your scenario [STRIDE06]. Here is that recasting for this course. The right-hand column is my own mapping to the lectures, not a quotation.

![[diagram: 01-stride-controls | Each STRIDE threat, the property it breaks, the family of control that answers it, and the lecture of this course that teaches it. The threat column is the alert color; the control column is the control color. This mapping is the author's own.]]

The article adds a habit worth copying. Prebuilt threat trees for each element type serve as leading questions. Their example question for a data flow: is it defended, by hash, MAC or signature, with anti-replay protection such as time stamps or counters? That question surfaces an attack, replaying a valid message, that the problem statement never mentioned. The authors then say the point is to find out whether it is mitigated, and that the result may be a business decision about whether you are comfortable with the risk [STRIDE06].

The fourth response, accept, is the easiest to abuse. "Accepted" can mean "we thought about it and chose", or it can mean "nobody wanted to look at it". OWASP says to record how each mitigation will be implemented and why the team accepts any remaining risk, and that after a transfer someone must still be named as the owner of the remaining controls and residual risk, since transferring the risk does not by itself reduce the likelihood or the harm of an event [OWASPTM]. In practice the test of a real acceptance is a name and a date: who decided, and when will they look again. The sources do not say who should decide in a given organization. For a small team, a sensible default is that the person who would be paged when it happens owns the decision, but that is a suggestion and not a rule from the sources.

The last question closes the loop. OWASP's review list asks whether the diagram matches the system, whether each threat has an agreed response, and whether the agreed mitigations can be tested [OWASPTM]. A mitigation nobody can test is a hope.

## 8. Attack trees: the cheapest path moves

STRIDE starts from the system and asks what can go wrong at each part. An **attack tree** starts from an attacker's goal and asks what ways reach it. Schneier's formulation puts the goal at the root, with alternatives below it. An OR node is satisfied by any child. An AND node needs all its children. Give each leaf a value and the tree computes: an OR node takes the cheapest child, an AND node takes the sum of its children [SchneierTrees]. The value can be anything that propagates the same way, such as cost, skill, or whether special equipment is needed.

Here is a tree for one goal against Parcel: read another user's file. The costs are in attacker-days and are my own illustrative guesses. They are not measured. Schneier makes the same caveat about his own example figures, and says real values need research and change over time [SchneierTrees]. The program applies four rounds of fixes and recomputes the cheapest attack each time.

```python
# An attack tree (Schneier 1999): an OR node costs its cheapest child, an AND node the sum of its children.
# The leaf costs are my own illustrative guesses, in attacker-days. They are not measured data.
INF = float("inf")

def cost(node):
    kind, _, body = node
    if kind == "leaf":
        return body
    costs = [cost(c) for c in body]
    return min(costs) if kind == "or" else sum(costs)

def cheapest(node):
    kind, name, body = node
    if kind == "leaf":
        return [name]
    if kind == "and":
        return [leaf for c in body for leaf in cheapest(c)]
    return cheapest(min(body, key=cost))

def parcel(guess, phish, parser_bug=60, script=20):
    return ("or", "read another user's file", [
        ("leaf", "guess a share link", guess),
        ("leaf", "get a link from someone who has it", phish),
        ("and", "break out of the thumbnailer", [
            ("leaf", "upload a crafted file", 1),
            ("leaf", "find a parser bug that runs code", parser_bug)]),
        ("and", "steal a session", [
            ("leaf", "inject script into a page", script),
            ("leaf", "victim opens the page", 1)]),
    ])

rounds = [
    ("1. sequential link ids",               parcel(guess=2,   phish=5)),
    ("2. random 128-bit link ids",            parcel(guess=INF, phish=5)),
    ("3. links tied to a login",              parcel(guess=INF, phish=INF)),
    ("4. output escaping (no script)",        parcel(guess=INF, phish=INF, script=INF)),
]
for label, t in rounds:
    print(f"{label:34} cheapest attack costs {cost(t):>4}: {' + '.join(cheapest(t))}")
```

Output:

```text
1. sequential link ids             cheapest attack costs    2: guess a share link
2. random 128-bit link ids         cheapest attack costs    5: get a link from someone who has it
3. links tied to a login           cheapest attack costs   21: inject script into a page + victim opens the page
4. output escaping (no script)     cheapest attack costs   61: upload a crafted file + find a parser bug that runs code
```

![[diagram: 01-attack-rounds | The same tree, then the cheapest attack after each of four fixes. Costs are my own illustrative guesses in attacker-days.]]

Two lessons. First, the weakest leaf decides the whole tree. Round 1 spent nothing on the parser bug, because guessing a link cost 2. Hardening the thumbnailer before fixing the link ids would have left the cheapest attack at 2. Second, each fix moves the cheapest path somewhere else, so the tree shows what to fix next. Schneier compares bumping RSA from 1024 to 2048 bits in an attack tree against PGP with putting "an enormous stake into the ground" while the attacker walks around it, because easier attacks exist elsewhere [SchneierTrees]. The tree also lists your assumptions: round 4 assumes that finding a parser bug that runs code takes 60 days of work, and the lectures on least privilege and isolation limit what such a bug is worth.

The two methods ask different questions of the same system. For Parcel, STRIDE found the structure (52 prompts over 7 elements and 9 flows), and the attack tree answered a sharper question: what is the cheapest way to the one asset that is the product? The tree is also easier to explain to someone who was not in the room.

## 9. Ranking: exposure, asset, and a real rating method

You cannot fix everything first. OWASP says that ranking "in theory" is the product of a threat's likelihood and its impact, and then names two problems. Likelihood and impact are both hard to calculate, and the product ignores the work needed to fix the problem. Some people therefore fold the cost of the fix into a single ranking [OWASPTM]. The score in section 6 avoids false precision by counting reasons to look first, but it is a heuristic with an obvious hole: it knows nothing about how valuable the asset behind a flow is.

A workable practice is to rank in two passes. First, order by exposure, as in section 6: boundary crossings, and flows that carry attacker-chosen bytes into something that interprets them. Second, within the top group, order by the asset at the end of the path. Flow 5 leads to the file store, whose contents are the product. Flow 8 leads to the logs, whose integrity matters for an investigation but whose contents are less valuable. Write the order down with the reason, so a reviewer can disagree with the reason and not just the order.

When a team needs a number, there are published methods. The OWASP Risk Rating Methodology starts from "Risk = Likelihood * Impact" and breaks each side into factors. Likelihood has eight, four about the threat agent (skill, motive, opportunity, size) and four about the vulnerability (ease of discovery, ease of exploit, awareness, intrusion detection). Impact has technical factors (loss of confidentiality, integrity, availability and accountability) and business factors (financial damage, reputation, non-compliance, privacy). Each factor has options scored 0 to 9. You take the average of the likelihood factors and the average of the impact factors, call 0 to under 3 LOW, 3 to under 6 MEDIUM and 6 to 9 HIGH, and look the pair up in a three-by-three matrix. OWASP says to use the business impact when you know it, and that the technical impact is the next best thing [OWASPRisk]. The same page opens with a disclaimer: there has been much debate about the method and the weighting of threat agent skill, and it points to NIST SP 800-30, the Government of Canada's TRA methodology and Mozilla's guides as more mature alternatives [OWASPRisk].

The program below is that method in a dozen lines. It first reproduces OWASP's own worked example, as a check that the code is right: likelihood 4.375 (MEDIUM), technical impact 7.25 (HIGH), business impact 2.25 (LOW). Then it rates three of Parcel's threats. The factor values for Parcel are my choices, to show the mechanics. They are not measurements.

```python
# The OWASP Risk Rating Methodology as code: average the factors, bucket 0-9 into LOW / MEDIUM / HIGH, look up the matrix.
LEVEL = lambda x: "LOW" if x < 3 else "MEDIUM" if x < 6 else "HIGH"
MATRIX = {("HIGH", "LOW"): "Medium", ("HIGH", "MEDIUM"): "High", ("HIGH", "HIGH"): "Critical",       # (impact, likelihood)
          ("MEDIUM", "LOW"): "Low", ("MEDIUM", "MEDIUM"): "Medium", ("MEDIUM", "HIGH"): "High",
          ("LOW", "LOW"): "Note", ("LOW", "MEDIUM"): "Low", ("LOW", "HIGH"): "Medium"}
avg = lambda xs: sum(xs) / len(xs)

def rate(name, likelihood, technical, business=None):
    lik, tech = avg(likelihood), avg(technical)
    impact = avg(business) if business else tech          # OWASP: use the business impact when you know it
    sev = MATRIX[(LEVEL(impact), LEVEL(lik))]
    print(f"{name:34} likelihood {lik:5.3f} {LEVEL(lik):6}  impact {impact:5.3f} {LEVEL(impact):6}  -> {sev}")

# 1. Self-check: the worked example on OWASP's page (likelihood 4.375 MEDIUM, technical impact 7.25 HIGH, business impact 2.25 LOW).
rate("OWASP page example, technical", [5, 2, 7, 1, 3, 6, 9, 2], [9, 7, 5, 8])
rate("OWASP page example, business", [5, 2, 7, 1, 3, 6, 9, 2], [9, 7, 5, 8], [1, 2, 1, 5])

# 2. Three of Parcel's threats. The factor values are MY choices, to show the method; they are not measurements.
#    likelihood: skill, motive, opportunity, size, ease of discovery, ease of exploit, awareness, intrusion detection
#    impact: loss of confidentiality, integrity, availability, accountability
rate("guess a sequential share link", [1, 4, 9, 9, 7, 9, 6, 9], [7, 1, 1, 9])
rate("parser bug in the thumbnailer", [9, 4, 7, 6, 3, 3, 4, 8], [7, 7, 5, 7])
rate("parser bug, if it were isolated", [9, 4, 7, 6, 3, 3, 4, 8], [2, 1, 1, 7])      # confidentiality loss: one job's file only
```

Output:

```text
OWASP page example, technical      likelihood 4.375 MEDIUM  impact 7.250 HIGH    -> High
OWASP page example, business       likelihood 4.375 MEDIUM  impact 2.250 LOW     -> Low
guess a sequential share link      likelihood 6.750 HIGH    impact 4.500 MEDIUM  -> High
parser bug in the thumbnailer      likelihood 5.500 MEDIUM  impact 6.500 HIGH    -> High
parser bug, if it were isolated    likelihood 5.500 MEDIUM  impact 2.750 LOW     -> Low
```

Read the output as a user of such a method would. The first two lines match the page: the same threat is High on technical impact and Low on business impact, which is why OWASP says to know the business. The Parcel lines show two things. Two very different threats both land on "High" in the three-by-three matrix, so the method cannot order them; the attack tree of section 8, which put one at 2 days and the other at 61, can. And the third line shows what a control does to a rating: if a compromised thumbnailer could reach one job's file and not the store, the same parser bug drops from High to Low, because the impact factors fall and the likelihood factors do not.

![[diagram: 01-risk-matrix | OWASP's severity matrix with three of Parcel's threats placed in it from the program's output. The arrow shows the parser bug moving to Low when the thumbnailer is isolated. All factor values are the author's own.]]

Two warnings about numbers from tools. The FIRST CVSS v4.0 guide says a CVSS Base score is designed to measure the severity of a vulnerability and should not be used alone to assess risk. The Base score leaves out the environment and the threat, and a score built with Environmental and Threat metrics can be considered much closer to risk. It also asks that a score always say which metrics it used, with names such as CVSS-B for Base only and CVSS-BTE for all three groups [CVSS4]. The score on a vulnerability database entry answers "how bad is this flaw in general", and your threat model answers "how bad is it here". And whichever method you use, the value of the number is the conversation about the factors: a disagreement over "ease of exploit, 3 or 9?" is the useful part.

## 10. Choosing a method, and a tool

STRIDE is one technique. OWASP's advice is to start with STRIDE for a technical design and pick another when the question differs [OWASPTM]. Attack trees suit a high-value attacker goal or a multi-step attack. Misuse or abuse cases suit a valid workflow used out of order, repeatedly or concurrently. LINDDUN covers privacy properties STRIDE does not. PASTA, OCTAVE and VAST connect threats to business objectives, to organization-wide risk and to many teams' workflows [OWASPTM]. The same source warns not to add techniques only to make the model look thorough: state why each fits, and record what it does not cover [OWASPTM].

Tools mostly differ in where the model lives. A drawing tool keeps it as a picture. **pytm**, an OWASP project, keeps it as Python: you declare boundaries, actors, servers, datastores and data flows as objects, set properties of each, and a library of threat rules (114 of them in version 1.4.1) is matched against the model to list the threats that apply [PyTM]. Its README says the aim is to move threat modeling "to the left" and make it developer-centric. The model is code, so it can be reviewed in a pull request and run in a build.

The program below models Parcel in pytm 1.4.1 twice. The first model is bare, with only the elements, boundaries and flows. The second adds the controls that Parcel's own lectures claim: encrypted visitor and mail flows, an authentication scheme and authorization on the API, access control and least privilege on both processes, input sanitizing and validation, parameterized queries, output encoding, and resource-consumption handling. Install it with `pip install pytm==1.4.1` (version 1.4.1 requires Python 3.11 or later and pydantic). Drawing the diagram needs Graphviz, which this program does not use.

```python
# OWASP pytm 1.4.1 (pip install pytm==1.4.1): Parcel as code, then the same model with the controls Parcel claims.
from collections import Counter
from pytm import TM, Actor, Boundary, Dataflow, Datastore, Process, Server

def build(claims):
    TM.reset()
    tm = TM("Parcel")
    internet, parcel, provider = Boundary("Internet"), Boundary("Parcel"), Boundary("Third party")
    visitor = Actor("Visitor", inBoundary=internet)
    email = Actor("Email provider", inBoundary=provider)
    api = Server("API", inBoundary=parcel)
    thumb = Process("Thumbnailer", inBoundary=parcel)
    db, files, logs = (Datastore(n, inBoundary=parcel) for n in ("Database", "File store", "Log store"))
    for a, b, name in [(visitor, api, "1"), (api, visitor, "2"), (api, db, "3"), (db, api, "4"), (api, files, "5"),
                       (files, thumb, "6"), (thumb, files, "7"), (api, logs, "8"), (api, email, "9")]:
        flow = Dataflow(a, b, name, protocol="HTTPS" if "Visitor" in (a.name, b.name) or b is email else "")
        if claims and flow.protocol:
            flow.controls.isEncrypted = True
    if claims:                                   # the claims lectures 2, 3 and 5 make, written as controls
        for e in (api, thumb):
            e.controls.implementsAuthenticationScheme = e is api
            e.controls.authorizesSource = e is api
            e.controls.hasAccessControl = True
            e.controls.implementsPOLP = True
            e.controls.sanitizesInput = True
            e.controls.validatesInput = True
            e.controls.usesParameterizedInput = True
            e.controls.encodesOutput = True
            e.controls.handlesResourceConsumption = True
    tm.resolve()
    return tm

for claims in (False, True):
    tm = build(claims)
    kinds = Counter(type(f.element).__name__ for f in tm.findings)
    print("claims" if claims else "bare  ", len(tm.findings), "findings;", dict(sorted(kinds.items())))
print("threat rules in the library:", len(__import__("json").load(open(__import__("pytm").__file__.replace("__init__.py", "threatlib/threats.json")))))
print("Thumbnailer, with claims:", *[f.threat_id for f in tm.findings if f.element.name == "Thumbnailer"])
```

Output:

```text
bare   135 findings; {'Dataflow': 45, 'Datastore': 12, 'Process': 34, 'Server': 44}
claims 86 findings; {'Dataflow': 42, 'Datastore': 12, 'Process': 12, 'Server': 20}
threat rules in the library: 114
Thumbnailer, with claims: INP02 AA01 AC01 INP07 DO01 CR03 AA02 INP20 INP24 AC18 AC20 AC21
```

Three things to take from it, all from this one run. First, the tool's number is not my number. My 52 are prompts, one per applicable element and threat. pytm's 135 are matches of specific rules, such as "Overflow Buffers", against properties of an element, and its count depends on what you tell it: stating the controls took the findings from 135 to 86, and the biggest drops were on the API and the thumbnailer (44 to 20 and 34 to 12). The two numbers answer different questions and should never be compared. Second, the model's value moves from the diagram to its properties. A control set to `True` is a claim, and the next lectures are about turning each such claim into a check. Third, a rule library is generic. After the claims, the thumbnailer still gets "iFrame Overlay" (INP20), "Dictionary-based Password Attack" (CR03) and "Cross Site Request Forgery" (AC21), which a worker that serves no pages does not face, and it still gets the buffer rules (INP02, INP07 and INP24), which for a program parsing image formats are the point. Someone has to read the list and mark what does not apply, and write down why. I ran only the rules engine; I did not try its diagram, report or sequence-diagram output.

## 11. Keeping the model alive

A response that lives only in a document does not survive the next refactor. The last lines of the program in section 6 show the cheapest version of the habit: a table of decisions beside the diagram, and a check that every flow in the top group has one. Add a flow that scores 2 without a response and the list is no longer empty, so a test can fail the build. That is a prompt to think, not a proof of safety, but it makes the decision visible at the moment someone changes the system.

Each response can also become a check of its own kind. A mitigation becomes a test of the mechanism: for the random link ids of round 2, assert that every id is 16 bytes and that a thousand generated ids do not repeat. An elimination becomes a test that the removed thing is absent: the route for "preview any URL" answers 404. A transfer becomes a line in a dependency list that names the provider and what it is trusted with. An acceptance becomes a dated entry with a named owner, so that someone looks at it again. OWASP's review question, "can the agreed upon mitigations be tested", is this idea stated as a rule [OWASPTM].

```python
import base64, secrets

ids = [secrets.token_urlsafe(16) for _ in range(1000)]        # how Parcel makes a link id
assert len(set(ids)) == 1000, "link ids repeat"
assert all(len(base64.urlsafe_b64decode(i + "==")) == 16 for i in ids), "a link id is not 16 bytes"
print("1000 link ids: all distinct, each 16 bytes")
```

Output:

```text
1000 link ids: all distinct, each 16 bytes
```

This test checks the length and that nothing repeats. It cannot check that `secrets` is the source, which is a review point: grep for `random.` near anything that makes an id or a token. Resist the urge to turn every prompt into a test. Most prompts are answered in a line and need no check. Keep checks for the decisions that would hurt to undo by accident, such as the rule that the thumbnailer must not see more than one file.

OWASP says a threat model "should be maintained, updated and refined alongside the system" [OWASPTM], and the Manifesto lists "continuous refinement over a single delivery" among its values [Manifesto]. In practice models rot because the diagram is cheap to write once and expensive to keep in step with the code. The data-as-code form of sections 6 and 10 is one answer, since it can sit beside the code, be diffed in review, and fail a test when a flow is added without a response. That is my suggestion, not a quotation from the sources. pytm also has a `--stale_days` option that compares the model script's date with the code it describes, as a measure of how fresh the model is [PyTM]; I did not run it.

A quieter source of rot is the capability list. When Parcel adds a feature that fetches a URL on behalf of a user, a new capability appears: the attacker can make Parcel's network position do work for them. No flow in the old diagram describes it. The check is to re-ask question one, what are we working on, whenever the answer changes.

What to keep is small. For Parcel, a page is enough: the diagram with its numbered flows and boundaries; the asset table; the capability list; the prompts that produced a decision, with the response (mitigate, eliminate, transfer, accept) and who owns it; and the tests or checks that would show a mitigation is working. The review lecture, lecture 8, turns that page into a rubric. Treat the page as the thing you argue with, and the thing you update in the same pull request that changes the system.

## Worked example

Take everything above as one pass over Parcel, with the numbers the programs printed.

- **Assets** (section 2): six, five of them held in three stores.
- **Elements and prompts** (section 6): 2 interactors, 2 processes, 3 stores and 9 flows give $2 \times 2 + 2 \times 6 + 3 \times 3 + 9 \times 3 = 52$ prompts.
- **Where to look first:** 3 of the 9 flows cross a trust boundary (1, 2 and 9). 7 of the 9 carry attacker-chosen bytes (1, 2, 3, 5, 6, 8 and 9). Flows 1 (visitor to API), 2 (API to visitor) and 9 (API to email) do both and score 2 on my rule of thumb. Their 9 prompts are 9 of 52, a place to start. All three have a recorded response: flow 1 mitigate, flow 2 mitigate (encode output) and flow 9 transfer.
- **Reach on compromise:** the visitor and the email provider reach 0 assets. The API reaches 5. The thumbnailer reaches 1, the file store, which holds every user's files.
- **Cheapest attack** (section 8, my illustrative costs): 2 days with sequential link ids, then 5, 21 and 61 after each of four fixes.
- **Rating** (section 9, my factor values): both the link guess and the thumbnailer parser bug are High, and the parser bug becomes Low if the thumbnailer reaches one file.
- **As code** (section 10): pytm lists 135 rule matches for the bare model and 86 once Parcel's claimed controls are written down.

The finding that matters is the thumbnailer's reach. As drawn it parses attacker-chosen files and can reach every user's files, so a bug in an image library would hand an attacker all of them. The lectures on least privilege and on isolation show how to shrink that reach. The scoring rule is a teaching device and not a standard: it ranks where to look, not how bad a flaw is.

## Limits and open questions

**What is established, and what is only claimed.** Established, in the sense that the sources agree and the method is concrete: the four-question frame, the five element types, STRIDE per element, the OR-is-min and AND-is-sum rule of attack trees, and the four responses. They are working definitions that practitioners share [Manifesto] [OWASPTM] [STRIDE06] [SchneierTrees]. Claimed but not measured, in the sources I opened: that doing threat modeling early finds problems more cheaply, and that the practice improves a system's security. The OWASP cheat sheet says identifying problems at design time is "far more efficient" than fixing them in production, and the Manifesto says the best use of threat modeling is to improve security "through early and frequent analysis" [OWASPTM] [Manifesto]. Both are statements of principle by practitioners. None of the pages I read reports a measured result, such as defects found per hour or incidents avoided. That does not show the claim is false. It means you are adopting a practice on the strength of experience and argument. Say so when you ask your team for an hour.

**Completeness cannot be reached.** Saltzer and Schroeder wrote in 1975 that "no one knows how to build a system without flaws", and that the alternative is to rely on design principles that reduce the number and seriousness of flaws [SaltzerSchroeder]. A threat model has the same limit. Schneier says there is "always the chance that you forgot about an attack", and recommends giving the tree to someone else to extend, repeated over months [SchneierTrees]. The Manifesto lists "Hero Threat Modeler" among its anti-patterns: the practice should not depend on one person's innate ability [Manifesto]. The practical consequence is a rule for yourself: a threat model's absence of findings in an area is weak evidence. An area nobody thought of looks identical to an area that is safe. The Manifesto names three more anti-patterns that fit. "Admiration for the Problem" is analyzing without reaching a practical solution. "Tendency to Overfocus" is losing sight of the whole because the parts are interdependent. "Perfect Representation" is the belief that one diagram is the right one; the Manifesto says multiple representations are better, since each may show a different problem [Manifesto]. The tree and the DFD in this lecture are an example: neither shows what the other does.

**Where STRIDE per element is thin.** It has nothing to say about a valid workflow used in an invalid way, which is why OWASP lists abuse cases as a separate method for "actions performed out of order, repeatedly, concurrently, or for an unintended outcome" [OWASPTM]. It has no privacy properties, which LINDDUN adds [OWASPTM]. And it checks parts one at a time: its authors concede that they cannot show that components which each resist a threat still resist it when composed into a system [STRIDE06]. The authors also say plainly that none of this "will guarantee that the system is secure" [STRIDE06]. OWASP notes that STRIDE and DFDs "often need adaptation" for cloud systems, with shared responsibility, managed services, identity federation and ephemeral infrastructure [OWASPTM]. In those systems much of the boundary is configuration, such as an IAM role or a network rule, and a diagram of processes and stores hides it. Draw the configuration as elements if it decides who can reach what. Parcel's diagram also leaves out the way code reaches production: developers, the build pipeline, package registries and deploy credentials are elements and flows too, and an attacker who controls one of them controls every box on this page. Lecture 9 models them.

**Rating is contested.** OWASP's own page carries a disclaimer about debate over its method [OWASPRisk]. My factor values in section 9 are one person's guesses; a second rater would likely differ on the same threats, and the 0 to 9 options are coarse. I did not measure how much raters disagree, and the sources I opened do not report it. The three-by-three matrix also loses information: two threats can tie at High.

**Tools carry a library's idea of risk.** pytm's rules match properties you declare. If you leave a property at its default, the tool treats the control as absent, and if you set it to true without it being true, the tool believes you. I tested neither a second tool nor pytm's report output, so this lecture makes no claim about how tools compare.

**Models are not measured.** The attack-tree costs, the rating factors and the scoring rule are teaching devices. The sources do not give a way to validate them against real attackers.

## In practice

**Decisions it informs.** Which flows get design review before code. Whether a new feature is more of the same or a new entry-point type. Whether to eliminate a feature (cheapest, and it costs the feature) or mitigate it. Which component to isolate first: the one that parses attacker-chosen bytes and reaches the most.

**What to look for in a design review.** A diagram with numbered flows and boundaries that matches what is deployed. Every flow that crosses a boundary or carries attacker bytes has a response, an owner and a date. Every "transfer" names the provider and says what it is trusted with. Every "accept" has a name and a review date. Components that parse hostile input are marked, with what each can reach.

**What to put in the pull request.** When a change adds a route, a job, a queue, a third-party call or a new kind of user, update the model in the same pull request. A cheap check is the test from section 6: a flow with a score of 2 and no recorded response fails the build.

**A metric to watch.** The count of top-group flows with no response, and the count of "accept" entries past their review date. Both should be zero. Neither says the system is secure; both say the model is being kept.

**Common mistakes at work.**

> **Common mistake.** Drawing the model once for an audit and never updating it. A stale model with a confident look is worse than none, because reviewers trust it.

> **Common mistake.** Ranking by severity score alone. A CVSS-B score says how bad a flaw is in general; it says nothing about whether the flaw is reachable from your boundary, or what the component can touch.

> **Common mistake.** Treating the tool's list as the model. A rule library lists what matches, and it cannot see an asset or a boundary you did not declare.

A concrete example, in Parcel: the team adds a reminder feature that emails owners the name of a file whose link is about to expire. The model says flow 9's response is "transfer: provider sends mail, no file names in it". The new job breaks that promise. A diff of the model beside the code, and a review question "does any response depend on a property this change alters", would catch it in the pull request. Lecture 8 shows this finding in full.

## Explain it back

<details><summary>Prompt: Explain to a colleague who writes code but not security what a threat model is, and why you would draw a diagram for it.</summary>

A good explanation covers:

- The four questions: what are we working on, what can go wrong, what are we going to do about it, did we do a good enough job.
- That it analyzes a representation of the system, and a data-flow diagram is the usual one, with trust boundaries drawn on it.
- That the output is a map and a list of decisions, not a certificate of safety.
- That it is cheapest before the code exists and must be kept up to date alongside it.
- Where the house analogy fails: trust follows the data, and a door exists wherever data enters.

</details>

<details><summary>Prompt: Explain why flow 6 in Parcel, from the file store to the thumbnailer, needs review even though it never leaves the Parcel zone.</summary>

A good explanation covers:

- That the bytes were chosen by whoever uploaded the file, so they stay attacker-chosen after storage.
- That the thumbnailer is a program that parses those bytes, so it is the one an attacker would aim at.
- That a boundary is a hypothesis about trust, and each prompt inside the zone tests it.
- What the thumbnailer reaches if it falls (the file store, and so every user's files), and which later lectures shrink that reach.
- Why the diagram marks attacker-chosen flows separately from boundary crossings.

</details>

<details><summary>Prompt: Walk through how you would apply STRIDE to a diagram without producing a hundred meaningless questions, and what you do with a prompt once you have it.</summary>

A good explanation covers:

- The per-element rule: all six threats for a process, three for a store or a flow, two for an interactor.
- The count for Parcel (52) and why it is not a target: most prompts take a line to answer.
- Ordering by exposure first, then by the asset at the end of the path.
- The four responses: mitigate, eliminate, transfer, accept, and what makes an acceptance real (an owner and a date).
- That each response should become a check where undoing it by accident would hurt.

</details>

<details><summary>Prompt: Explain what an attack tree tells you that a STRIDE list does not, using the four rounds of fixes.</summary>

A good explanation covers:

- AND and OR nodes, and the propagation rule: an OR node takes its cheapest child, an AND node the sum.
- That the weakest leaf decides the whole tree, so hardening the thumbnailer first would have left the cheapest attack at 2.
- That each fix moves the cheapest path (2, 5, 21, 61), so the tree shows what to fix next.
- That the costs here are the author's guesses and the tree's value is in listing assumptions.
- Schneier's stake-in-the-ground image for fixing a strong place while an easy path remains.

</details>

## Interview questions

<details><summary>Question: What is threat modeling, and when do you do it?</summary>

**Model answer.** It is analyzing a representation of a system, usually a data-flow diagram, to find security and privacy concerns, organized around four questions: what are we working on, what can go wrong, what are we going to do about it, and did we do a good enough job. It is a design tool, cheapest before the code exists, and it must be maintained as the system changes. The output is a map of assets, boundaries, threats and decisions, not a proof of safety. I would also say that the claim "early is cheaper" is a principle from practitioners and not a measured result in the sources I read.

**Common weak answer.** "It is a list of everything that could go wrong, done once before launch." That is weak because it treats the model as a deliverable and not a practice, and because a list of everything cannot be completed.

**Follow-up: How does it differ from a penetration test?** A model works on a design and finds flaws no code shows yet; a test runs against the running system and finds what the model missed and what the code gets wrong. A design flaw nobody drew cannot be found by testing the parts that were drawn. Each tells you where the other should look.

</details>

<details><summary>Question: You are handed a file-sharing service with a browser, an API, a database, a file store and a thumbnail worker. What do you draw first, and where do the trust boundaries go?</summary>

**Model answer.** First the assets and the data-flow diagram: external interactors, processes, stores and numbered flows, kept to one page with similar elements collapsed. Then the trust boundaries: the internet side, our own zone, and any third party such as an email provider. Three flows cross a boundary in Parcel. Then I mark which flows carry attacker-chosen bytes, because trust follows the data: the thumbnailer reads uploads from inside the zone, and it is still parsing a stranger's bytes. I would say that the boundary is a hypothesis about trust, and I would test it by asking prompts inside the zone as well.

**Common weak answer.** "Put one boundary around the internet." Weak because it misses the third party and the attacker-chosen data that moves inside the zone, which is where the thumbnailer's exposure sits.

**Follow-up: What do you do when the diagram gets too big?** Use a context diagram for the system and break out one part into a diagram of its own. Collapse elements built with the same technology and inside the same boundary into one.

</details>

<details><summary>Question: What is STRIDE, and how do you apply it without drowning?</summary>

**Model answer.** A mnemonic for six threat kinds: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege, each violating a property (authentication, integrity, accounting, confidentiality, availability, authorization). You apply it per element: all six to a process, tampering, disclosure and denial of service to a store or a flow, spoofing and repudiation to an interactor. For Parcel that is 52 prompts, and most are answered in a line. I rank flows by exposure, meaning boundary crossings and attacker-chosen bytes, then by the asset at the end of the path, and start with the top group, flows 1, 2 and 9, nine prompts. A prompt turns into a response: mitigate, eliminate, transfer or accept.

**Common weak answer.** "Go through all six on every box." Weak because it produces far more prompts than anyone will answer, and the per-element rule is what makes it tractable.

**Follow-up: What does STRIDE not cover?** Valid workflows used in an invalid way (abuse cases), privacy properties (LINDDUN), and the composition of components that each resist a threat. For cloud systems, much of the boundary is configuration that a process-and-store diagram hides.

</details>

<details><summary>Question: How do you prioritize threats? What is wrong with "likelihood times impact"?</summary>

**Model answer.** In theory risk is likelihood times impact, and OWASP names two problems: both are hard to estimate, and the product ignores the cost of the fix. I use two passes: exposure first (boundary crossings, flows carrying attacker bytes into something that interprets them), then the asset at the end of the path. When a number is needed I use a published method, for example OWASP's risk rating, which averages eight likelihood factors and the impact factors and looks up a three-by-three matrix. In my run, a link-guessing threat and a thumbnailer parser bug both rated High, so the matrix could not order them, but an attack tree did, at 2 and 61 attacker-days. I would also say that a CVSS Base score measures severity, and FIRST says it should not be used alone to assess risk.

**Common weak answer.** "Use the CVSS score." Weak because a Base score ignores the environment and the threat: it says how bad a flaw is in general and nothing about whether it is reachable here.

**Follow-up: How would a control change the rating?** It moves the factors it affects. In my run, isolating the thumbnailer so that a compromise reaches one job's file dropped the parser bug's impact from 6.5 to 2.75 and its severity from High to Low, with the likelihood unchanged.

</details>

<details><summary>Question: What does an attack tree add, and how do you read one?</summary>

**Model answer.** A tree starts from an attacker's goal and lists ways to reach it, with OR nodes (any child is enough) and AND nodes (all needed). With a value on each leaf, an OR node takes the cheapest child and an AND node the sum. The goal's value is then the cheapest attack. The lesson is that the weakest leaf decides the tree, and each fix moves the cheapest path: in my illustrative costs, 2 days with sequential ids, 5 after random ids, 21 after tying links to a login, 61 after output escaping. The costs are guesses and the tree's value is that it lists your assumptions.

**Common weak answer.** "It tells you the probability of an attack." Weak because the leaf values here are costs, not probabilities, and they are guesses, not measurements.

**Follow-up: Why not just fix the strongest-looking leaf?** Schneier's picture is a stake in the ground: hardening something already strong while an easier path exists elsewhere buys nothing.

</details>

<details><summary>Question: Mitigate, eliminate, transfer, accept: give an example of each in Parcel, and say when "accept" is legitimate.</summary>

**Model answer.** Mitigate: authenticate and rate-limit flow 1. Eliminate: remove a "preview any URL" feature. Transfer: let the email provider send mail, with no file names in it. Accept: a user who forwards a link has shared the file. Transfer does not reduce the likelihood of harm, and someone must still own the residual risk. Accept is legitimate when it is deliberate and recorded, with the reason, a named owner and a review date. Without those it means nobody wanted to look. Each response should become a check where reversing it by accident would hurt: a test of the mechanism, a test that the route returns 404, a line in the dependency list, a dated entry.

**Common weak answer.** "Accept means we have no budget." Weak because a real acceptance is a decision with an owner and a date, not a silence.

**Follow-up: Who should own an acceptance?** The sources do not say. A reasonable default for a small team is the person who would be paged when the risk materializes; that is a suggestion, not a rule.

</details>

<details><summary>Question: How do you keep a threat model from rotting, and could you automate any of it?</summary>

**Model answer.** Keep it small and next to the code: the diagram, the asset table, the capability list, the decisions with owners, and the checks. Update it in the pull request that changes the system, and re-ask "what are we working on" when the answer changes, for example when a feature fetches a URL on a user's behalf. Automate what can fail a build: a flow scoring 2 with no recorded response, tests of mitigations (link ids are distinct and 16 bytes), and a model as code, for example in pytm, where a control is a property you set. I would add that a tool's finding count depends on what you declare and its rule list is generic, so someone must still read it and record what does not apply.

**Common weak answer.** "Redo it every year." Weak because a model goes stale with the next feature, not the next calendar date.

**Follow-up: Does a pytm run with no findings mean the design is safe?** No. A rule library only matches what you declared, and an area nobody modeled looks the same as a safe one.

</details>

## Check yourself

<details><summary>Parcel stores password hashes in the database. Which of these is the asset, the threat and the vulnerability: the hashes, an attacker guessing them offline, a fast hash function?</summary>The hashes are the asset. The attacker guessing them offline after stealing the database is the threat. The fast hash function is the vulnerability, a weakness that lets the threat succeed cheaply. The lecture on cryptography shows how a slow hash removes that weakness.</details>

<details><summary>Flow 6 carries file bytes from the file store to the thumbnailer, inside one trust zone. Why does it still deserve review?</summary>Because trust follows the data. The bytes were chosen by whoever uploaded the file, so the thumbnailer is a program that parses attacker-chosen input. A boundary drawn only around the network would miss that. The diagram marks flows that carry attacker-chosen bytes for this reason.</details>

<details><summary>Why describe an attacker by capability, such as "has run code in the thumbnailer", instead of by name or motive?</summary>You cannot list every bug or every attacker, but you can ask what an attacker gets if one part is compromised. A capability fixes the starting point without guessing how it was reached, and the same defenses (smaller reach, isolation) work whatever the cause. A named villain tells you little about what to build.</details>

<details><summary>How many STRIDE prompts apply to one process, one data store, one data flow and one external interactor, and why is a process's number the largest?</summary>Six, three, three and two. A process can be spoofed, tampered with, deny actions, leak what is in its memory, be starved, and be tricked into running with more privilege, so all six apply. Stores and flows are passive, so tampering, information disclosure and denial of service are what apply. An interactor is outside your design, so only spoofing and repudiation are yours to consider.</details>

<details><summary>A CVSS Base score and an OWASP risk rating disagree about a flaw in your service. Which one answers "how bad is it here", and why?</summary>Neither alone, but the risk rating comes closer, because it takes your likelihood and impact factors into account. FIRST says a CVSS Base score measures the severity of a vulnerability in general and should not be used alone to assess risk, since it leaves out the environment and the threat. A score built with Environmental and Threat metrics is closer to risk. The threat model supplies the rest: whether the flaw is reachable across your boundaries and what the component can touch.</details>

## References
