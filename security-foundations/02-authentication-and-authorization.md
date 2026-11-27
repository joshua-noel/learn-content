---
format: 2
course: security-foundations
order: 2
slug: authentication-and-authorization
title: Authentication and authorization
promise: Tell who is acting apart from what they may do, and write a request path that checks both on every request, at the data, through sessions, tokens, delegated sign-in and cookies.
visibility: public
video: false
minutes: 55
objectives:
  - Separate authentication (who is acting) from authorization (what they may do), and say which HTTP status code each failure maps to.
  - Apply the NIST rules for password length, composition, expiry, blocklists and storage, and describe what a safe session identifier is and how it is created, sent, stored, renewed and destroyed.
  - Find and fix an insecure direct object reference by checking ownership at the data, with deny by default, and explain why an unknown user and a wrong password must cost the same and answer the same.
  - Choose between a server-side session and a signed token, name what the caller of a JWT library must still check, and walk through OAuth with PKCE and OpenID Connect.
  - Explain why a typed one-time code can be relayed by a phishing site and a passkey cannot, and defend a cookie-authenticated endpoint against cross-site request forgery.
prerequisites: [assets-and-threat-models]
sources:
  - { id: NIST63B, title: "NIST SP 800-63B-4: Digital Identity Guidelines, Authentication and Authenticator Management (page timestamp 26 Aug 2025; re-read 2026-11-26)", url: "https://pages.nist.gov/800-63-4/sp800-63b.html", used_for: "definition of authentication; password length, composition, expiry, blocklist, storage, rate limiting; phishing resistance; reauthentication and session timeouts; session secrets" }
  - { id: OWASPAuthn, title: "OWASP Authentication Cheat Sheet (read 2026-11-24)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html", used_for: "generic error messages; response-time and status-code differences; MFA; password strength figures" }
  - { id: OWASPSession, title: "OWASP Session Management Cheat Sheet (read 2026-11-24)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html", used_for: "session ID entropy and generation; verifier storage; cookie attributes; renewal; timeouts; server-side invalidation" }
  - { id: OWASPAuthz, title: "OWASP Authorization Cheat Sheet (read 2026-11-24)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html", used_for: "deny by default; validate permissions on every request; RBAC, ABAC and ReBAC; centralize failure handling" }
  - { id: OWASPIDOR, title: "OWASP Insecure Direct Object Reference Prevention Cheat Sheet (read 2026-11-24)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html", used_for: "definition of IDOR; per-object checks; random identifiers as defense in depth" }
  - { id: APIBOLA, title: "OWASP API Security Top 10, API1:2023 Broken Object Level Authorization (read 2026-11-26)", url: "https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/", used_for: "object-level checks in every function that takes an id; why comparing the session user id with an id parameter is not enough; BOLA versus function-level authorization; tests that block a deploy" }
  - { id: Top10A01, title: "OWASP Top 10:2025, A01 Broken Access Control (read 2026-11-24)", url: "https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/", used_for: "description, prevention list, and OWASP's own dataset figures" }
  - { id: RFC9110, title: "RFC 9110: HTTP Semantics, sections 11.6.1 and 15.5.2 to 15.5.5 (re-read 2026-11-26)", url: "https://www.rfc-editor.org/rfc/rfc9110.html", used_for: "401, 403 and 404 semantics, including hiding a forbidden resource with 404; a 401 must carry a WWW-Authenticate challenge" }
  - { id: OWASPTM, title: "OWASP Threat Modeling Cheat Sheet (read 2026-11-24)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html", used_for: "the STRIDE example of a lockout by failed logins" }
  - { id: SaltzerSchroeder, title: "The Protection of Information in Computer Systems (Saltzer and Schroeder, Proceedings of the IEEE, 1975)", url: "https://web.mit.edu/Saltzer/www/publications/protection/", used_for: "complete mediation; fail-safe defaults; the principal" }
  - { id: RFC7519, title: "RFC 7519: JSON Web Token (JWT), May 2015", url: "https://www.rfc-editor.org/rfc/rfc7519.html", used_for: "what a JWT is; the exp claim; signed versus encrypted claims" }
  - { id: RFC8725, title: "RFC 8725: JSON Web Token Best Current Practices, February 2020", url: "https://www.rfc-editor.org/rfc/rfc8725.html", used_for: "the alg=none and RS256-to-HS256 attacks; algorithm verification; validating audience and issuer" }
  - { id: PyJWT, title: "PyJWT 2.15.1 (PyPI release, installed and run 2026-11-26)", url: "https://pypi.org/project/PyJWT/", used_for: "jwt.encode and jwt.decode with an explicit algorithms list; the exceptions the demo prints" }
  - { id: RFC6749, title: "RFC 6749: The OAuth 2.0 Authorization Framework, October 2012", url: "https://www.rfc-editor.org/rfc/rfc6749.html", used_for: "the delegation example; the statement that authenticating resource owners to clients is out of scope" }
  - { id: RFC7636, title: "RFC 7636: Proof Key for Code Exchange by OAuth Public Clients, September 2015", url: "https://www.rfc-editor.org/rfc/rfc7636.html", used_for: "code verifier and S256 code challenge; the appendix B test vector used as a check" }
  - { id: RFC9700, title: "RFC 9700: Best Current Practice for OAuth 2.0 Security, January 2025", url: "https://www.rfc-editor.org/rfc/rfc9700.html", used_for: "exact redirect URI matching; PKCE required for public clients and recommended for confidential ones; the implicit grant; open redirectors" }
  - { id: OIDC, title: "OpenID Connect Core 1.0 (OpenID Foundation, read 2026-11-26)", url: "https://openid.net/specs/openid-connect-core-1_0.html", used_for: "an identity layer on top of OAuth 2.0; the ID Token as a JWT of claims about the authentication; ID Token validation (section 3.1.3.7: issuer, audience that must contain the client id, expiry, nonce)" }
  - { id: WebAuthn3, title: "Web Authentication: An API for accessing Public Key Credentials, Level 3 (W3C Recommendation, 25 August 2026)", url: "https://www.w3.org/TR/webauthn-3/", used_for: "credentials scoped to an RP ID; origin signed in every assertion; section 7.2 verification steps; authenticator data layout" }
  - { id: CSRFCheat, title: "OWASP Cross-Site Request Forgery Prevention Cheat Sheet (read 2026-11-26)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html", used_for: "what CSRF is; synchronizer tokens; Fetch Metadata and Sec-Fetch-Site; SameSite and its limits; Origin checks; no state change on GET" }
  - { id: Cookies, title: "draft-ietf-httpbis-rfc6265bis-22: Cookies: HTTP State Management Mechanism (Internet-Draft, 1 December 2025)", url: "https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-rfc6265bis", used_for: "SameSite Strict, Lax and None; HttpOnly; the __Host- prefix" }
checked: 2026-11-26
---
## In brief

Think of an office building with a front desk. You walk in, show your badge, and the guard looks at your face and your badge and decides you are who you say you are. That is the first question: who is this?

The second question is different, and it comes every time you try a door. The badge reader on the records room does not care how good your photo is. It cares whether this badge is allowed in this room. Being known to the building does not open every door in it.

Software has the same two questions. **Authentication** is proving who you are: a password, a code, a key. **Authorization** is the building's answer to "may this person do this to this thing?" Authorization must happen every single time, because each request names something new: this file, that account, this delete button. Authentication is not a one-time event either. A session is a standing claim that "this is still the same person", and it has to expire, and be proved again before something that matters.

Many serious access bugs are not a guard who was fooled. They are doors with no reader at all. The front desk was careful, the person is truly logged in, and then they change a number in a web address and read someone else's file, because nothing at the file asked whether they were allowed.

Where the analogy breaks: a guard watches one person walk through a few doors. A web service gets thousands of requests a second from people it cannot see, and an attacker can ask for a million different rooms in a loop. A session token is a badge that anyone who copies it can show, and a browser shows it automatically, even when a hostile page told it to. So the check cannot live in the lobby or on a sign saying "staff only". It has to sit at each room, written in code that cannot be skipped, and its default answer has to be no.

## 1. Two questions, in this order

A request carries a claim of identity, usually a session cookie. The service first runs **authentication**: it decides whether the claim is valid, and ends the request with a 401 if it is not. It then runs **authorization**: it decides whether this user may take this action on this object, and refuses if not. The two fail separately. Authentication is mostly about secrets: how passwords are stored and sessions issued. Authorization is mostly about policy: a rule per action, checked on every request, close to the data, denying by default. The lecture uses Parcel, from the last lecture, and keeps returning to its 200 file ids.

NIST defines authentication as determining the validity of one or more authenticators used to claim a digital identity, so that a service knows the subject controls what they used to prove it [NIST63B]. Saltzer and Schroeder give the identity a name: the **principal** is the entity accountable for what a process does [SaltzerSchroeder]. Authorization is the decision that follows: given a principal, an action and an object, permit or refuse.

Their design principle of **complete mediation** says every access to every object must be checked for authority [SaltzerSchroeder]. In a web service that means the check runs on every request, not once at login. The two questions have separate HTTP answers. A 401 means the request lacks valid authentication credentials. A 403 means the server understood the request and refuses it [RFC9110].

![[diagram: 02-two-questions | Each request passes two checks in order. Failing the first gives a 401. Failing the second gives a 403 or a 404.]]

One naming trap: the status text for 401 is "Unauthorized", but it means "not authenticated". Authorization failures are 403. Keep the two straight in your code and your logs, because they point to different fixes. A second detail catches people in review. RFC 9110 says a server that sends a 401 must send a `WWW-Authenticate` header with at least one challenge [RFC9110]. A cookie-session login has no HTTP challenge to offer, which is why many sites send a browser to the login page with a redirect and keep 401 for API clients that hold tokens. That is my observation of common practice, not a rule from the sources. Either way, what matters is that the same two questions get two separate, consistent answers.

## 2. Proving who you are: passwords

Most services start with passwords, so the rules matter. NIST's 2025 guidelines are concrete. A password used as the only factor must be at least 15 characters. One used as part of multi-factor authentication may be shorter, but at least 8. Verifiers should allow at least 64 characters. They must not impose composition rules such as "one capital and one symbol", and must not require periodic changes; they must force a change when there is evidence that the password is compromised. They must compare a new password against a blocklist of common, expected or compromised values, and they must rate-limit failed attempts, to no more than 100 consecutive failures on an account [NIST63B].

The reasoning is in the guideline's appendix. Users respond to composition rules predictably: someone who would have chosen "password" picks "Password1", and then "Password1!" when a symbol is required [NIST63B]. Length and a blocklist do more than complexity rules. Three more requirements are worth knowing.

First, the blocklist is compared against the entire password, not substrings, and a rejected user is told why and given guidance, so they do not just add a digit. Oversized blocklists add little, because online attacks are already throttled [NIST63B].

Second, the limit of 100 consecutive failures balances the chance of a correct guess, for example against a six-digit one-time code, with the cost of recovering a locked account; lowering it makes lockouts more likely [NIST63B]. That cost is the denial-of-service threat from the last lecture's STRIDE table: an attacker locks a user out by failing logins on purpose [OWASPTM]. NIST lists ways to reduce lockout risk without lifting the limit, such as a bot-detection challenge before an attempt [NIST63B].

Third, an optional extra: an additional keyed hash or encryption step, with a secret key held separately from the hashed passwords and preferably in an HSM or TPM, makes brute force against stolen hashes impractical [NIST63B]. Stealing the database alone then gives the attacker nothing to guess against.

Stored passwords must be salted and hashed with a scheme that has a cost factor, slow on purpose, so that each guess is expensive after a database theft [NIST63B]. Lecture 4 explains the parameters. Section 3 shows why the same reasoning does not apply to a session token.

Passwords have a limit that no rule fixes. NIST says passwords are not phishing-resistant. A fake login page collects them without any trick [NIST63B]. Section 10 returns to what does resist it.

## 3. Remembering who you are: sessions

Typing a password on every request is not practical, so after login the service gives the browser a **session identifier**: a random token it will present on each later request. Whoever holds the token is the user, so the token needs care. OWASP says session identifiers must have at least 64 bits of entropy, drawn from a cryptographically secure random generator, and recommends 128 bits or more if you build your own [OWASPSession]. NIST asks the same 64-bit minimum for session secrets [NIST63B].

OWASP's worked case: with 64 bits, an attacker making 10,000 guesses per second against 100,000 live sessions can expect to spend about 585 years to find a valid identifier [OWASPSession]. The arithmetic is expected guesses divided by guess rate; the program recomputes it and adds 128 bits.

```python
# OWASP's session-guessing example: 10,000 guesses per second against 100,000 live sessions.
GUESSES_PER_SECOND, LIVE_SESSIONS = 10_000, 100_000
YEAR = 365 * 24 * 3600
for bits in (64, 128):
    expected_guesses = 2**bits / LIVE_SESSIONS        # until one guess hits some live session
    years = expected_guesses / GUESSES_PER_SECOND / YEAR
    print(f"{bits} bits: {years:.4g} years")
```

Output:

```text
64 bits: 584.9 years
128 bits: 1.079e+22 years
```

The 585 reproduces under OWASP's assumptions, and they are the point: a larger attacker budget or fewer users shortens the time, which is why the cheat sheet recommends 128 bits when you generate your own, at no cost. Entropy is about randomness, not length: a 16-character hexadecimal identifier with half its characters fixed has only 32 bits [OWASPSession].

Four more rules complete it. The token travels in a cookie marked `Secure`, `HttpOnly` and `SameSite`, never in a URL. A new identifier is issued at login, and again after any privilege change, which stops an attacker from planting a known identifier. If someone who can read the session store is in your threat model, and for Parcel it is, the server stores only a hash of each token, so that a copy of the store yields no usable tokens. And logout destroys the session on the server, because deleting the cookie does not invalidate a stolen copy [OWASPSession].

![[diagram: 02-session-life | The six steps in a session's life. Each step closes a specific hole.]]

**Why a fast hash is enough here.** Lecture 4 will say that a password needs a slow, salted hash, yet a session token gets a plain SHA-256. A slow hash buys time against a guessable secret, and a 128-bit random token is not guessable: the cost to search it does not depend on the hash speed. The guess rate below is my assumption, a round figure for a fast hash on a rig of GPUs, and the word-list size is my choice; change them and the times change, not the ranking.

```python
# Why Parcel may store a plain SHA-256 of a session token, but must use a slow, salted hash for a password. Entropy decides, not hash speed.
RATE = 1e11                      # MY ASSUMPTION: guesses per second against a fast hash such as SHA-256 on a rig of GPUs
YEAR = 365 * 24 * 3600
cases = [("random session token, 128 bits", 2 ** 128),
         ("password: 8 lowercase letters", 26 ** 8),
         ("password: 4 words from a 2,048-word list", 2048 ** 4)]
for label, space in cases:
    seconds = space / 2 / RATE   # on average half the space is searched before a hit
    shown = f"{seconds / YEAR:.3g} years" if seconds > YEAR else f"{seconds:.3g} seconds"
    print(f"{label:42} {space:>9.3g} candidates, average time to find one: {shown}")
```

Output:

```text
random session token, 128 bits               3.4e+38 candidates, average time to find one: 5.4e+19 years
password: 8 lowercase letters               2.09e+11 candidates, average time to find one: 1.04 seconds
password: 4 words from a 2,048-word list    1.76e+13 candidates, average time to find one: 88 seconds
```

A password needs a slow hash because a person chose it, from a small set. A random token needs no salt and no cost factor; its stored hash only makes a copy of the store useless as a cookie.

Timeouts bound the damage, and NIST treats them as part of authentication: sessions are reauthenticated periodically, with an overall and an inactivity timeout, at the second assurance level an overall timeout that should be no more than 24 hours and an idle timeout that should be no more than 1 hour [NIST63B]. OWASP gives common idle timeouts of 2 to 5 minutes for high-value applications and 15 to 30 minutes for low-risk ones, and notes that an idle timeout does not stop a hijacker who keeps the session alive with activity; an absolute timeout does [OWASPSession]. They are advice for different threat models. For an action that matters more than the session, such as changing the email address or deleting the account, ask for the password or a second factor again. The cheat sheet also warns against storing tokens in `localStorage` or `sessionStorage`, because any script in the page can read them, so one cross-site scripting hole discloses every token [OWASPSession].

## 4. The whole path in code

This program is the one behind the worked example. It uses only the standard library and an in-memory SQLite database. Every value is made up at run time, so no password or token is stored in this file. Three details are worth reading before the output. Every query uses `?` placeholders; the lecture on injection explains why. The password hash is `scrypt` at OWASP's minimum cost, $N=2^{17}$, which needs `maxmem` raised; the cryptography lecture explains the settings. And `download` is the one place where authentication (is there a valid session?) and authorization (owner or grant?) both run. Every program in this lecture runs on its own, in any order. Programs after this one need extra packages, named where they appear.

```python
import hashlib, hmac, secrets, sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE users  (id INTEGER PRIMARY KEY, name TEXT UNIQUE, salt BLOB, pw_hash BLOB);
CREATE TABLE files  (id INTEGER PRIMARY KEY, owner INTEGER, name TEXT);
CREATE TABLE grants (file_id INTEGER, user_id INTEGER);
""")
SESSIONS = {}      # sha256(token) -> user id. The raw token exists only in the user's cookie.
HASH_CALLS = 0     # counts password-hash work, to compare the two login paths

def slow_hash(password, salt):
    global HASH_CALLS
    HASH_CALLS += 1
    return hashlib.scrypt(password.encode(), salt=salt, n=2**17, r=8, p=1, dklen=32, maxmem=2**28)   # OWASP's minimum cost

def register(name, password):
    salt = secrets.token_bytes(16)
    db.execute("INSERT INTO users (name, salt, pw_hash) VALUES (?, ?, ?)", (name, salt, slow_hash(password, salt)))

DUMMY_SALT = secrets.token_bytes(16)

def login(name, password, same_work=True):
    """AUTHENTICATION: who is this? Returns a session token or None."""
    row = db.execute("SELECT id, salt, pw_hash FROM users WHERE name = ?", (name,)).fetchone()
    if row is None:
        if same_work:
            slow_hash(password, DUMMY_SALT)          # an unknown name costs the same as a wrong password
        return None
    uid, salt, stored = row
    if not hmac.compare_digest(slow_hash(password, salt), stored):
        return None
    token = secrets.token_urlsafe(16)                # 128 random bits, a new one at every login
    SESSIONS[hashlib.sha256(token.encode()).hexdigest()] = uid
    return token

def download(token, file_id, check=True):
    """AUTHORIZATION: may this user read this file? Returns an HTTP-style status."""
    uid = SESSIONS.get(hashlib.sha256((token or "").encode()).hexdigest())
    if uid is None:
        return 401                                   # no valid credentials: we do not know who you are
    row = db.execute("SELECT owner FROM files WHERE id = ?", (file_id,)).fetchone()
    if row is None:
        return 404
    if check:
        granted = db.execute("SELECT 1 FROM grants WHERE file_id = ? AND user_id = ?", (file_id, uid)).fetchone()
        if row[0] != uid and not granted:
            return 404                               # forbidden, and we do not even confirm the file exists
    return 200

# Throwaway data, made up at run time: nothing secret is stored in this file.
register("alice", secrets.token_urlsafe(12)); register("mallory", secrets.token_urlsafe(12))
MALLORY = db.execute("SELECT id FROM users WHERE name = 'mallory'").fetchone()[0]
ALICE = db.execute("SELECT id FROM users WHERE name = 'alice'").fetchone()[0]
db.executemany("INSERT INTO files (id, owner, name) VALUES (?, ?, ?)",
               [(i, MALLORY if i % 20 == 0 else ALICE, f"file{i}.pdf") for i in range(1, 201)])
db.executemany("INSERT INTO grants VALUES (?, ?)", [(i, MALLORY) for i in (3, 7, 11, 15, 19)])
mallory_token = secrets.token_urlsafe(16)
SESSIONS[hashlib.sha256(mallory_token.encode()).hexdigest()] = MALLORY   # as if she had logged in

print("no cookie ->", download(None, 1))
print("wrong password ->", login("mallory", "wrong guess"))
SHARED = {3, 7, 11, 15, 19}
for check in (False, True):
    got = [i for i in range(1, 201) if download(mallory_token, i, check) == 200]
    own = [i for i in got if i % 20 == 0]
    shared = [i for i in got if i in SHARED]
    print(f"owner check {'on ' if check else 'off'}: {len(got)} of 200 ids readable: "
          f"{len(own)} own, {len(shared)} shared with her, {len(got) - len(own) - len(shared)} someone else's")
for same_work in (False, True):
    HASH_CALLS = 0; login("nobody", "x", same_work); unknown = HASH_CALLS
    HASH_CALLS = 0; login("mallory", "x", same_work); known = HASH_CALLS
    print(f"same_work={same_work}: password-hash calls, unknown name {unknown}, known name {known}")
```

Output:

```text
no cookie -> 401
wrong password -> None
owner check off: 200 of 200 ids readable: 10 own, 5 shared with her, 185 someone else's
owner check on : 15 of 200 ids readable: 10 own, 5 shared with her, 0 someone else's
same_work=False: password-hash calls, unknown name 0, known name 1
same_work=True: password-hash calls, unknown name 1, known name 1
```

The program creates two users with random throwaway passwords, 200 files with sequential ids, and Mallory, who owns 10 of them (ids that are multiples of 20) and has grants on 5 more (3, 7, 11, 15 and 19). She enumerates all 200 ids, the simplest attack: a count over sequential ids against throwaway data. With the owner check off, 200 of 200 are readable, 185 of them someone else's. With it on, 15 are readable and 0 are someone else's.

It also shows why an unguessable id is not enough on its own. With `check=False` a random 128-bit id would stop the loop, but the first leaked URL would still hand over a file.

The login lines show a second fix. The naive login skips the slow hash for an unknown name, so unknown names answer much faster and can be told apart. The program counts hash calls instead of timing them, which makes the result the same on every machine: 0 against 1 for the naive path, 1 against 1 with the dummy hash.

## 5. Deciding what you may do: one function

Authorization is policy, and the policy has four properties [OWASPAuthz] [Top10A01]:

- **Deny by default.** If no rule grants access, the answer is no. The OWASP cheat sheet adds that you should be able to justify why each permission was granted.
- **Every request.** Permission is checked on each request, whether it came from a script on a page, a mobile app or another server. One missed check is enough for an attacker.
- **On the object.** Being allowed to read some files does not mean being allowed to read every file. OWASP's access control guidance says to enforce record ownership rather than let users act on any record [Top10A01].
- **Central.** Write the rule once, and make every handler call it.

Parcel's rule is a relationship: a user may read a file if they own it or hold a grant. That is **relationship-based access control**. The other two common models are role-based (permissions attach to roles such as admin) and attribute-based (a policy over attributes of the user, the object and the situation). OWASP recommends attribute or relationship models over roles for application development, because roles do poorly at object-level decisions [OWASPAuthz]. Here is the rule as a function with a table of decisions. Every handler calls `can`; none of them decides on its own. An action that is not in the table is denied, which is "deny by default" written as code.

```python
# One function decides. Every handler calls it; none of them decides on its own.
RULES = {                       # action -> who, in terms of the relationship to the file
    "read":   {"owner", "grantee"},
    "share":  {"owner"},
    "delete": {"owner"},
}
def can(user, action, file):
    relationship = "owner" if file["owner"] == user else "grantee" if user in file["grants"] else "none"
    return relationship in RULES.get(action, set())      # an unknown action is denied

f = {"owner": "alice", "grants": {"bob"}}
print("user     read share delete")
for user in ("alice", "bob", "mallory"):
    print(f"{user:8}", *(f"{str(can(user, a, f)):5}" for a in ("read", "share", "delete")))
print("unknown action 'rename' for alice:", can("alice", "rename", f))
```

Output:

```text
user     read share delete
alice    True  True  True
bob      True  False False
mallory  False False False
unknown action 'rename' for alice: False
```

Three properties show in the table. A grantee reads but cannot share or delete, so a grant is not ownership. A stranger gets nothing, with no rule written for strangers. And an action nobody wrote a rule for is denied even to the owner, which is the safe failure: a forgotten rule locks someone out and is reported, instead of leaving a door open. Saltzer and Schroeder call this **fail-safe defaults**: base access decisions on permission rather than exclusion, so a mistake tends to fail by refusing [SaltzerSchroeder].

Why not roles? A role such as "admin" answers "may this user reach the admin screens?" well and "may this user read file 17?" badly, because the second depends on a relationship between a user and one object. OWASP notes that role-only logic does badly at object-level decisions and that "role explosion" appears when there are too many roles [OWASPAuthz]. Most real systems end up with roles for functions and relationships or attributes for objects. Policy engines and the permission-aware retrieval of an agent's data are the topic of the Agent Systems lecture on access brokers. Inheritance (a folder grants its files, a team its members, a link anyone who holds it) adds ways for the answer to change without anyone editing a rule; OWASP notes that relationship models can express "has relationship X but not Y", which is power you will want and a new surface to test [OWASPAuthz].

## 6. Put the check where the data is

Where the rule runs matters as much as what it says. A check in the web page, such as a hidden button, only stops people who use the page. OWASP is direct: access control is effective only in trusted server-side code, where the attacker cannot change the check or its metadata [Top10A01].

![[diagram: 02-check-at-the-data | The same attack against two designs. A check in the page is skipped by a script. A check beside the data stops every caller.]]

The classic failure is the **insecure direct object reference** (IDOR): a user changes an identifier in a URL or parameter and reaches an object that is not theirs, because the check for ownership is missing [OWASPIDOR]. Parcel's download URL, `/files/17`, is exactly that shape. The OWASP API Security Top 10 calls the same flaw broken object level authorization (BOLA): every endpoint that receives an object id and acts on the object must check that the logged-in user may take that action on that object. Comparing the session's user id with the id parameter is not a sufficient fix, because it addresses only a small subset of cases, and Parcel's grants are exactly what it misses. BOLA is also distinct from function-level authorization: in BOLA the user is meant to reach the endpoint and the violation is in the object id, while reaching an endpoint they should not reach at all, such as an admin function, is a different check [APIBOLA]. A complete access matrix has both: which functions, and which objects.

Random identifiers help, but only as depth. OWASP says that even with unguessable IDs the access checks are essential, since an attacker may obtain a URL some other way [OWASPIDOR]. The API list gives the same advice, to prefer random ids, and the same condition: write tests for the authorization mechanism, and do not deploy changes that make them fail [APIBOLA].

## 7. Refuse without telling, and test the refusals

How a service refuses can leak information. If "wrong password" and "no such user" read differently, or take different time, an attacker learns which names exist. OWASP says login, password reset and recovery must all return a generic message whatever the cause, and warns that even a different HTTP status code can leak which accounts are valid [OWASPAuthn]. The dummy hash in section 4 closes the time difference.

Authorization has a twin. A 403 for someone else's file confirms that the file exists. RFC 9110 allows a server that wants to hide a forbidden resource to answer 404 instead [RFC9110]. Parcel does that for files: a stranger gets the same 404 for a file that is not theirs as for one that does not exist. The log keeps the real reason (lecture 7 shows why).

Three details turn the policy into a service. Centralize the handling of refusals, so every denial has the same response shape and the same log line [OWASPAuthz]. Log access-control failures and alert on repeated ones, as the OWASP Top 10 lists under prevention [Top10A01]: the loop in section 4 got 185 refusals from one session, which a log keyed by user shows within seconds. And rate-limit the API, so that enumeration is slow even where a check is missing [Top10A01]. None of these replaces the check.

An access rule is easy to test and rarely is. The OWASP Top 10 says developers and QA should include functional access control in their unit and integration tests [Top10A01]. A useful shape is a matrix test: list every user type, object relationship and action, state the expected answer for each cell, and loop. For Parcel that is three relationships by three actions, nine cells, and the output of `can` above is already that table. Add the cases outside the policy function: no session, an expired session, another user's session, and an id that does not exist. The last two foreign cases must give the same 404, and a test can assert that the bodies are identical, which catches a "not yours" response that carries a different message. Write the negative cases first: a positive test, "the owner can read", passes on a system with no checks at all, and a negative test, "the stranger cannot read", fails when a check is missing. A new way to gain access, such as a team folder, costs a new row.

## 8. Tokens that need no lookup: the JWT

A session cookie is a pointer the server looks up. A **JSON Web Token (JWT)** is a value: a compact, URL-safe way of representing claims, signed or MACed so that a service can check them without a lookup [RFC7519]. Parcel's API could accept a token that says who the user is, who issued it, which service it is for and when it expires, and check the signature and the dates with no database. That is real value for a fleet of services that do not share a session store.

Two facts about the format matter before the code. A signed token protects integrity, not secrecy: claims can be signed or MACed and/or encrypted, which are different structures [RFC7519], so a token that is only signed can be read by anyone who holds it and must not carry a secret. And the header names the algorithm, which RFC 8725 lists as the source of two attacks: an attacker could change it to "none", and some libraries would "validate" the token without checking any signature; or change "RS256" to "HS256", so that a library checked an HMAC using the RSA public key as the shared secret. The rules that follow: the caller gives the library the set of algorithms it accepts, and the library uses no other; and the application validates the audience and the issuer [RFC8725].

The program uses PyJWT 2.15.1 [PyJWT] and the cryptography package. It makes a token, then tries seven ways to present it, and ends with the cost of revocation. Every token and key is made up at run time.

```python
# PyJWT (pip install pyjwt cryptography): what a signed token gives you, and what the caller must still ask.
import base64, hashlib, hmac, json, secrets, time
import jwt
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives.asymmetric import rsa

print("PyJWT", jwt.__version__)
KEY = secrets.token_bytes(32)                                   # the signing key, made up at run time
NOW = int(time.time())
claims = {"iss": "parcel-auth", "aud": "parcel-api", "sub": "mallory", "jti": "t-1", "iat": NOW, "exp": NOW + 900}
token = jwt.encode(claims, KEY, algorithm="HS256")
b64 = lambda raw: base64.urlsafe_b64encode(raw).rstrip(b"=").decode()
enc = lambda d: b64(json.dumps(d).encode())

def check(label, tok, key=KEY, **kw):
    kw = {"algorithms": ["HS256"], "audience": "parcel-api", "issuer": "parcel-auth", **kw}
    try:
        got = jwt.decode(tok, key, **kw); print(f"{label:34} accepted, sub={got['sub']}")
    except jwt.PyJWTError as e:
        print(f"{label:34} rejected: {type(e).__name__}")

head, body, sig = token.split(".")
check("good token", token)
check("payload edited (sub=alice)", f"{head}.{enc({**claims, 'sub': 'alice'})}.{sig}")
check("alg=none, no signature", f"{enc({'alg': 'none', 'typ': 'JWT'})}.{body}.")
check("expired", jwt.encode({**claims, "exp": NOW - 1}, KEY, algorithm="HS256"))
check("wrong audience", jwt.encode({**claims, "aud": "other-api"}, KEY, algorithm="HS256"))

# Algorithm confusion: the attacker signs with HMAC, using the server's RSA PUBLIC key (which is public) as the secret.
rsa_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_pem = rsa_key.public_key().public_bytes(serialization.Encoding.PEM, serialization.PublicFormat.SubjectPublicKeyInfo)
h, p = enc({"alg": "HS256", "typ": "JWT"}), enc(claims)
forged = f"{h}.{p}.{b64(hmac.new(public_pem, f'{h}.{p}'.encode(), hashlib.sha256).digest())}"
check("RS256 server, HS256 forgery", forged, key=public_pem, algorithms=["RS256", "HS256"])
check("RS256 server, algorithms pinned", forged, key=public_pem, algorithms=["RS256"])

# Revocation: a valid token stays valid until exp. A deny list is a lookup, which is what a session store already is.
DENY = set()
def accepted(tok, seconds_since_issue):                         # a simulated clock, so that the run is instant
    got = jwt.decode(tok, KEY, algorithms=["HS256"], audience="parcel-api", issuer="parcel-auth", options={"verify_exp": False})
    return seconds_since_issue < got["exp"] - got["iat"] and got["jti"] not in DENY
print("owner revokes at 60 s; at 300 s the token is accepted:", accepted(token, 300))
DENY.add("t-1")
print("with a deny list checked on every request:", accepted(token, 300), "| unchecked window:", 900 - 60, "seconds")
```

Output:

```text
PyJWT 2.15.1
good token                         accepted, sub=mallory
payload edited (sub=alice)         rejected: InvalidSignatureError
alg=none, no signature             rejected: InvalidAlgorithmError
expired                            rejected: ExpiredSignatureError
wrong audience                     rejected: InvalidAudienceError
RS256 server, HS256 forgery        rejected: InvalidKeyError
RS256 server, algorithms pinned    rejected: InvalidAlgorithmError
owner revokes at 60 s; at 300 s the token is accepted: True
with a deny list checked on every request: False | unchecked window: 840 seconds
```

Read the output as a list of checks that the caller must ask for. The edit fails because the signature covers the payload. The `none` token and the algorithm confusion fail because the call names the algorithms it accepts; the confusion fails twice here, as a key error when HS256 is allowed (this library refuses an RSA public key as an HMAC secret) and as a rejected algorithm when only RS256 is. That is one library version's behavior: RFC 8725 says older libraries did not guard this, and I did not run one. Expiry and audience fail only because the call passes `audience` and `issuer` and the library checks `exp` [RFC8725]; a caller that omits them accepts a token meant for another service.

The last two lines are the cost: a signed token is valid until it expires, so the owner's revocation at 60 seconds changes nothing for 840 more seconds. A deny list checked on every request fixes that, and it is a lookup, which is what the session store was. The Top 10 guidance says stateless tokens should be short-lived, with refresh tokens and OAuth revocation for longer sessions, and names tampering with a JWT as a metadata attack [Top10A01]. So the trade is narrow: a token saves a lookup per request and costs instant revocation, and a short lifetime is the control you can count on. For a single site with one database, a server-side session is simpler and has fewer ways to be misused. Lecture 8 meets the same trade in a signed share link that keeps working after the owner revokes the grant.

## 9. Signing in with someone else's account: OAuth 2.0 and OpenID Connect

"Log in with an identity provider" is how a user most often meets authentication today, and the vocabulary is mixed up in many interviews. **OAuth 2.0** is an authorization framework: a third-party application obtains limited access to an HTTP service on behalf of a resource owner, through an approval step between the owner and the service [RFC6749]. RFC 6749's own example is a user who lets a printing service read her photos at a photo-sharing service without giving it her password: she authenticates to an authorization server, which issues the printing service a delegation-specific token. The same document puts authenticating resource owners to clients out of scope [RFC6749]. An access token says "the holder may do this", not who the person is.

**OpenID Connect (OIDC)** adds the missing part: a simple identity layer on top of OAuth 2.0 that lets a client verify the user's identity from the authentication that the authorization server performed. Its extension is the ID Token, a JWT of claims about that authentication [OIDC]. So the rule of thumb: access token to call an API, ID token to learn who signed in, and the ID token has to be validated like any JWT, issuer, audience and expiry, by the checks of section 8.

The flow for a web or mobile app is the **authorization code flow with PKCE**. The client sends the user's browser to the authorization server; the user signs in and consents; the server sends the browser back to the client's registered redirect URI with a short-lived **code**; the client sends the code to the token endpoint and gets tokens. The code travels through the browser and the operating system, where something else can intercept it: RFC 7636 describes a malicious app that registers the same custom redirect URI on a device [RFC7636]. **PKCE** (Proof Key for Code Exchange) closes that hole. The client makes a random secret, the **code verifier**, sends only its SHA-256 hash, the **code challenge**, with the first request, and shows the verifier at the token endpoint. A thief who has the code lacks the verifier [RFC7636]. RFC 9700, the current security best practice, says public clients must use PKCE and confidential clients should, that authorization servers must compare redirect URIs by exact string matching, that clients should not use the implicit grant (which puts the access token in the redirect), and that open redirectors must be avoided because they leak codes [RFC9700].

![[diagram: 02-pkce-flow | The authorization code flow with PKCE. The client sends only the hash of its secret verifier. The code travels through the browser, where a thief can copy it. At the token endpoint the verifier is checked against the hash, so the thief's copy fails.]]

The program is the flow with the authorization server as my own 20-line model. The S256 transform is checked against the test vector in RFC 7636's appendix B before anything else. Then four cases.

```python
# The OAuth 2.0 authorization code flow with PKCE (RFC 6749, RFC 7636, RFC 9700). The authorization server is MY MODEL, in 20 lines.
import base64, hashlib, secrets

b64 = lambda raw: base64.urlsafe_b64encode(raw).rstrip(b"=").decode()
challenge_of = lambda verifier: b64(hashlib.sha256(verifier.encode()).digest())          # code_challenge_method=S256
assert challenge_of("dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk") == "E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM"   # RFC 7636 appendix B

REGISTERED = "https://app.example/callback"
CODES = {}                                                       # authorization server: code -> code_challenge

def authorize(code_challenge, redirect_uri, exact=True):         # the user signs in and consents; the server redirects with a code
    ok = redirect_uri == REGISTERED if exact else redirect_uri.startswith("https://app.example")
    if not ok: return "refused: redirect_uri does not match"
    code = secrets.token_urlsafe(16); CODES[code] = code_challenge
    return code

def token(code, code_verifier):                                  # the client (or a thief) trades the code for a token
    challenge = CODES.pop(code, None)                            # a code works once
    if challenge is None: return "refused: unknown or used code"
    if challenge_of(code_verifier) != challenge: return "refused: code_verifier does not match code_challenge"
    return "access token issued"

verifier = secrets.token_urlsafe(32)                             # kept inside the client; only its hash travels in the redirect
print("verifier length:", len(verifier))
code = authorize(challenge_of(verifier), REGISTERED)
print("1. thief with the code, no verifier:", token(code, secrets.token_urlsafe(32)))
code = authorize(challenge_of(verifier), REGISTERED)
print("2. the client with its verifier    :", token(code, verifier))
print("3. the same code used again        :", token(code, verifier))
for uri in (REGISTERED, "https://app.example.evil.test/callback", "https://app.example/callback/../../x"):
    loose, strict = (not authorize("c", uri, exact=e).startswith("refused") for e in (False, True))
    print(f"4. redirect_uri {uri:40} prefix match: {'accepted' if loose else 'refused':9} exact match: {'accepted' if strict else 'refused'}")
```

Output:

```text
verifier length: 43
1. thief with the code, no verifier: refused: code_verifier does not match code_challenge
2. the client with its verifier    : access token issued
3. the same code used again        : refused: unknown or used code
4. redirect_uri https://app.example/callback             prefix match: accepted  exact match: accepted
4. redirect_uri https://app.example.evil.test/callback   prefix match: accepted  exact match: refused
4. redirect_uri https://app.example/callback/../../x     prefix match: accepted  exact match: refused
```

Case 1 is PKCE at work: the code is useless without the verifier, and it is spent. Case 3 shows a code works once. Case 4 is why RFC 9700 says exact string matching: a prefix check accepts a lookalike host and a path that climbs out of the callback, and either sends the code to the attacker [RFC9700]. The model leaves out client authentication, consent, `state` and `nonce`, token lifetimes and signing; RFC 9700 notes that PKCE can also provide the CSRF protection that `state` gives, when the server supports it [RFC9700]. I did not run a real authorization server. The Agent Systems lecture on access brokers covers audience, scope, lifetime and token exchange, where an agent acts for a user; this is the plain case of a person signing in.

## 10. Phishing-resistant sign-in: binding to the origin

Sections 2 and 3 protect the password and the session, and a fake login page defeats both, because the user types the secret into it. NIST says passwords are not phishing-resistant, and neither are codes typed by hand, whether sent out of band or read from a one-time-password app: typing a code does not bind it to the session, so an impostor can relay it [NIST63B]. A phishing page that passes six digits to the real site a second later gets a valid login, because nothing in the code says where it was typed. NIST requires verifiers to offer at least one phishing-resistant option at its second assurance level, and recognizes two bindings. **Channel binding** ties the authentication to the specific connection; **verifier name binding** ties it to the name of the service it was made for. Channel binding is considered stronger because it is not vulnerable to a misissued or misappropriated certificate for the verifier [NIST63B].

**WebAuthn**, the W3C standard behind passkeys, builds verifier name binding into the browser and the authenticator. Its security properties come from the client and the authenticator working together. The authenticator, which holds the credentials, ensures that all operations are scoped to a particular origin and cannot be replayed against a different origin, by including the full origin of the requester in what it signs. Each credential is also scoped to a relying party identifier, the RP ID, and the authenticator will only use a credential for the RP ID it was created for. By default the RP ID is the origin's effective domain, and a page may choose another RP ID only if it is a registrable domain suffix of that domain [WebAuthn3]. The server's check on an assertion includes that the signed client data names the right type, challenge and origin, that the hash of the RP ID is the expected one, and that the signature, made with the credential's public key, is valid over the authenticator data joined to the SHA-256 hash of the client data [WebAuthn3].

![[diagram: 02-origin-binding | Two second factors meet a phishing site that relays in real time. A typed code carries no origin and is accepted. A passkey assertion is made for the origin and RP ID the browser reports, so the lookalike site gets nothing to relay. The diagram follows the specification's steps; the author did not run a browser.]]

My reading is that the check a person cannot be trusted to make by eye, whether this domain is the real one, is made by the browser and the authenticator instead. Registration, attestation formats, the user verification flag, backup eligibility and the signature counter that may signal a cloned authenticator are specialist detail (section 7.2 of the specification lists them) and deserve a lecture of their own. The weak point that remains is recovery, in section 12.


## 11. Cookies are ambient authority: cross-site request forgery

A browser attaches the session cookie to every request to the site, whichever page caused it. That is convenient, and it is the reason **cross-site request forgery (CSRF)** exists: a malicious page, email or program tricks an authenticated user's browser into an unwanted action on a trusted site, and the target cannot tell the forged request from a legitimate one [CSRFCheat]. The request is authenticated, and the user may do the action; they did not intend it. The two questions of this lecture do not cover this case, so it needs its own item in the threat model. As the cheat sheet describes it, the attacker gets the target to perform functions of the attacker's choosing with the victim's privileges, using only what the application exposes [CSRFCheat]: CSRF is about actions, and stealing the response is a different problem.

The cheat sheet's defenses, in the order it gives them. A **synchronizer token**: the server generates a secret, unpredictable value per session, sends it to the page, and requires it back in each state-changing request, as a hidden field or custom header. Without the token an attacker cannot create valid requests to the backend. **Fetch Metadata**: modern browsers send a `Sec-Fetch-Site` header saying whether a request is same-origin, same-site, cross-site or user-initiated; the server can reject unsafe cross-site methods. This takes a few lines of server code and no client changes, and Go's standard library has a built-in version since Go 1.25. **Origin checking**: compare the `Origin` header (or the `Referer` hostname) with the target origin, and reject when neither establishes a trusted source. And as depth, **SameSite** cookies [CSRFCheat].

The SameSite attribute is where most of the confusion is. `Strict` withholds the cookie on all cross-site requests, including top-level navigations from links. `Lax` sends it on cross-site top-level navigations that use safe methods, such as following a link, and withholds it otherwise. `None` sends it everywhere and requires `Secure` [Cookies] [CSRFCheat]. The cheat sheet calls SameSite a defense in depth that does not replace a CSRF defense in most deployments, and lists gaps. Lax lets through any state change reachable by GET: "the single most common way SameSite-based defenses fail". SameSite is scoped to the registrable domain, not the origin, so a vulnerable sibling subdomain issues requests that count as same-site. Browser defaults differ, and some send Lax-by-default cookies on cross-site top-level POSTs for about two minutes after they are set. And it does nothing about client-side CSRF [CSRFCheat]. A name with the `__Host-` prefix is set with `Secure`, `Path=/` and no `Domain`, so the cookie is locked to one host and a subdomain or plain-HTTP page cannot overwrite it [Cookies]. `HttpOnly` stops scripts from reading the cookie but not from causing requests that carry it [OWASPSession].

The program runs Parcel's delete endpoint as a real HTTP server on 127.0.0.1, port 48600, and tests five server policies with three requests each. Server and client speak real HTTP over loopback. The browser is my model: its cookie handling follows the SameSite rules of the draft cookie specification, and `Sec-Fetch-Site` is set the way a browser sets it, which a page's script cannot change. I did not run a real browser, so the model is as good as my reading of the specification.

```python
# A real HTTP server on loopback (port 48600) and my model of what a browser sends. Everything runs inside this one process.
import http.client, http.server, secrets, threading

PORT = 48600
SESSIONS, FILES, CFG = {}, set(), {}          # session id -> CSRF token; the file ids that still exist; the server's policy

class Parcel(http.server.BaseHTTPRequestHandler):
    def log_message(self, *args): pass
    def reply(self, code, headers=(), body=""):
        self.send_response(code)
        for k, v in headers: self.send_header(k, v)
        self.end_headers(); self.wfile.write(body.encode())
    def route(self):
        path, _, query = self.path.partition("?")
        cookies = dict(p.split("=", 1) for p in self.headers.get("Cookie", "").split("; ") if "=" in p)
        if path == "/login":
            sid, csrf = secrets.token_urlsafe(16), secrets.token_urlsafe(16)
            SESSIONS[sid] = csrf
            return self.reply(200, [("Set-Cookie", f"sid={sid}; HttpOnly; SameSite={CFG['samesite']}")], csrf)
        if CFG["post_only"] and self.command != "POST": return self.reply(405)
        csrf = SESSIONS.get(cookies.get("sid"))
        if csrf is None: return self.reply(401)                                   # authentication: no valid session
        if CFG["fetch_metadata"] and self.headers.get("Sec-Fetch-Site") == "cross-site" and self.command == "POST":
            return self.reply(403)                                                # reject unsafe cross-site methods
        if CFG["token"] and self.headers.get("X-CSRF-Token") != csrf: return self.reply(403)
        FILES.discard(int(query.split("=")[1])); return self.reply(200, body="deleted")
    do_GET = do_POST = route

server = http.server.ThreadingHTTPServer(("127.0.0.1", PORT), Parcel)
threading.Thread(target=server.serve_forever, daemon=True).start()

def call(method, path, headers):
    c = http.client.HTTPConnection("127.0.0.1", PORT); c.request(method, path, headers=headers)
    r = c.getresponse(); out = (r.status, r.getheader("Set-Cookie"), r.read().decode()); c.close(); return out

def attempt(samesite, kind, sid, csrf):
    """My model of a browser (cookie rules of RFC 6265bis, Fetch Metadata headers). A page on another site cannot read csrf."""
    if kind == "own page":
        method, headers = "POST", {"Sec-Fetch-Site": "same-origin", "X-CSRF-Token": csrf, "Cookie": f"sid={sid}"}
    elif kind == "forged form":                                                   # another site submits a form to Parcel
        method, headers = "POST", {"Sec-Fetch-Site": "cross-site", "Sec-Fetch-Mode": "navigate"}
        if samesite == "None": headers["Cookie"] = f"sid={sid}"                   # Lax and Strict withhold it on a cross-site POST
    else:                                                                         # another site links to Parcel: a top-level GET
        method, headers = "GET", {"Sec-Fetch-Site": "cross-site", "Sec-Fetch-Mode": "navigate"}
        if samesite != "Strict": headers["Cookie"] = f"sid={sid}"                 # Lax sends it on a top-level GET
    FILES.add(17)
    status = call(method, "/delete?file=17", headers)[0]
    return f"{status} {'FILE DELETED' if 17 not in FILES else 'kept'}"

ROWS = [("SameSite=None, nothing else", dict(samesite="None", fetch_metadata=0, post_only=0, token=0)),
        ("SameSite=Lax, nothing else", dict(samesite="Lax", fetch_metadata=0, post_only=0, token=0)),
        ("None + Fetch Metadata check", dict(samesite="None", fetch_metadata=1, post_only=0, token=0)),
        ("None + Fetch Metadata + POST only", dict(samesite="None", fetch_metadata=1, post_only=1, token=0)),
        ("None + CSRF token", dict(samesite="None", fetch_metadata=0, post_only=0, token=1))]
print(f"{'defense':34}{'own page (POST)':22}{'forged form (POST)':22}forged link (GET)")
for name, cfg in ROWS:
    CFG.clear(); CFG.update(cfg)
    status, set_cookie, csrf = call("POST", "/login", {})
    sid = set_cookie.split(";")[0].split("=", 1)[1]
    print(f"{name:34}" + "".join(f"{attempt(cfg['samesite'], k, sid, csrf):22}" for k in ("own page", "forged form", "forged link")))
server.shutdown()
```

Output:

```text
defense                           own page (POST)       forged form (POST)    forged link (GET)
SameSite=None, nothing else       200 FILE DELETED      200 FILE DELETED      200 FILE DELETED
SameSite=Lax, nothing else        200 FILE DELETED      401 kept              200 FILE DELETED
None + Fetch Metadata check       200 FILE DELETED      403 kept              200 FILE DELETED
None + Fetch Metadata + POST only 200 FILE DELETED      403 kept              405 kept
None + CSRF token                 200 FILE DELETED      403 kept              403 kept
```

![[diagram: 02-csrf-matrix | Five server policies against three requests, from the program's output. A file deleted by a forged request is drawn in the alert color; a refusal by a check is drawn in the control color; the user's own request is plain. The browser is the author's model.]]

Row 1 is the old web: both forgeries delete the file, because the server sees the cookie it would see from the real page. In row 2 the forged form fails with a 401, because the Lax cookie was never sent, and the forged link still works, because `/delete` accepts GET and Lax sends the cookie on a top-level GET: the gap the cheat sheet calls the most common. Row 3 shows that Fetch Metadata works without help from the cookie, and shows its limit: it lets safe-method navigations through, so a state change on GET passes. Row 4 makes the change POST-only, and the link gets a 405. Row 5, the synchronizer token, stops both without trusting any header.

## 12. The other ways in: recovery and machines

Every account has two paths to a session: the password and the recovery flow. OWASP says login, password reset and recovery must all respond generically, and that registration should be considered too [OWASPAuthn]. NIST says email must not be used as an out-of-band authenticator, since it can be reached with only a password, intercepted, or rerouted, and in the next breath that confirmation codes sent to validate an address, or issued as recovery codes, are not authentication processes and not covered by that prohibition [NIST63B]. So recovery may legitimately use means that login may not, which is why it is often the easiest way into an account. My reading, not a quotation, is that a recovery path is as strong as an attacker's cheapest way through it: a passkey that protects login while "send a link to the email address" resets everything has the strength of the email account. Threat model recovery as its own flow.

Everything above is about people at browsers. The same two questions apply to a service calling another service, a scheduled job, or an agent acting for a user. Authentication is then a key or a token, not a password, and authorization is a scope or role granted to a machine identity. The mistakes carry over: a credential that works everywhere, a missing check at the object, a log that cannot say who acted. The Agent Systems lectures on prompt injection and access brokers treat the case where the acting party can be talked into doing things, which makes the object-level check more important and not less.

A decision can also age after it is made. Saltzer and Schroeder warn that proposals to gain performance by remembering the result of an authority check should be examined skeptically, and that if authority changes, remembered results must be updated [SaltzerSchroeder]. Every cache of a decision, in a session, a token's claims or a front-end, is such a remembered result: if Alice revokes Bob's grant while Bob has a cached page, what the policy says and what Bob can do differ for as long as the old decision lives. The sources I opened give no number for an acceptable window. Choose one, write it down and make it visible, for example "grants take effect within 60 seconds" if the cache expires at 60 seconds.

## Worked example

Section 4's program plays Mallory against Parcel. Computed results:

| Case | Result |
|---|---|
| Download with no cookie | 401 |
| Owner check off, Mallory tries ids 1 to 200 | 200 readable: 10 her own, 5 shared with her, 185 someone else's |
| Owner check on | 15 readable: 10 her own, 5 shared with her, 0 someone else's |
| Password-hash calls, unknown name versus known name, naive login | 0 versus 1 |
| Same, with the dummy hash | 1 versus 1 |
| Session token guessing, 64 bits and 128 bits (OWASP's assumptions) | 584.9 years and $1.079 \times 10^{22}$ years |
| JWT after the owner revokes at 60 s, no deny list | accepted for 840 more seconds |
| Forged requests, five server policies (one forged form, one forged link each) | the forged form deletes only in row 1; the forged link deletes in rows 1 to 3; both fail only with POST-only plus Fetch Metadata, or with a token |

The first fix removes 185 of 185 foreign reads. The second removes a difference an attacker could measure: the naive login skips the slow hash for an unknown name, so unknown names answer much faster. The program counts hash calls instead of timing them, so the result is the same on every machine. Each later row is a way in that the first two checks do not cover: a signed token that outlives a revocation, and a cookie that the browser sends for a page the user did not mean to visit.

## Limits and open questions

**Required, recommended, and community advice.** NIST SP 800-63B-4 uses SHALL for requirements in a document that applies to digital authentication of subjects to systems over a network, and is written for government systems [NIST63B]. Outside government nothing makes those SHALLs binding on you; they are the best-reasoned public baseline. The OWASP cheat sheets are community guidance. They mostly agree with NIST. On session secrets both ask for at least 64 bits [NIST63B], and OWASP adds "at least 128 bits" when you roll your own; both numbers are advice outside government, and you should know which one you are following [OWASPSession]. The cookie specification is still an Internet-Draft, and browsers differ on SameSite defaults [Cookies] [CSRFCheat].

**Numbers from vendors and datasets.** The Top 10 page for broken access control says that 100% of the applications tested had some form of it [Top10A01]. That is a statement about OWASP's contributed dataset of tested applications, with its selection effects, not about all software. It supports "this is common and you should look for it", not an estimate of how likely any given system is to have it. The OWASP authentication cheat sheet says that MFA is by far the best defense against most password attacks, and cites an analysis by Microsoft suggesting that it would have stopped 99.9% of account compromises [OWASPAuthn]. I did not open that analysis. It is one vendor's figure about its own accounts, and I would not quote it as a general rate. What I can say from the sources I opened is narrower: NIST requires at least one phishing-resistant option at its second assurance level, and does not call a typed code phishing-resistant [NIST63B]. The claim you can build a design on is the mechanism, relay-resistance, not the percentage.

**What I modeled and what I ran.** The PyJWT block ran a real library at one version; I did not run an old, vulnerable library, so the claim that older libraries accepted the forgery rests on RFC 8725. The authorization server is my model of the specifications, in a few lines. The CSRF server is real HTTP, and the browser is my model of the specification, not a measured browser. I did not run OpenID Connect token validation, a WebAuthn library or the cookie behavior in Chrome, Firefox and Safari, which the cheat sheet says differs [CSRFCheat].

**What is established and what is not.** Established: the two-question split; complete mediation and fail-safe defaults as design principles from 1975 [SaltzerSchroeder]; NIST's password requirements as a published baseline; the HTTP semantics of 401, 403 and 404 [RFC9110]; the failure mode of IDOR [OWASPIDOR]; the JWT and OAuth rules in the RFCs. Not established by the sources I opened: how much each control reduces real-world compromise, the right idle timeout for your service, how long a cached authorization decision may safely live, and whether a passkey changes real phishing losses. Those are decisions, and a threat model is where to record them.

## In practice

**Decisions it informs.** Session cookie or token: for one site with one database, a server-side session, with a hashed token in the store; for several services that cannot share a store, short-lived signed tokens with a deny list for the actions where instant revocation matters. Whether to build sign-in yourself: prefer an identity provider with OpenID Connect and PKCE, and spend your effort on the object-level checks, which no provider can write for you. Which second factor to offer: a passkey if you can, because it cannot be relayed.

**What to look for in a code review.** Every handler that takes an id also calls the one decision function, with the user, the action and the object. No route decides on its own. A `jwt.decode` call that passes `algorithms`, `audience` and `issuer`. A redirect URI compared with `==`, not `startswith`. State changes only on POST, PUT, PATCH and DELETE, with a CSRF defense. A login that does equal work for an unknown name. Cookies with `Secure`, `HttpOnly` and an explicit `SameSite`, and `__Host-` where you can.

**What to put in a test.** The matrix of section 7, with the negative rows first. A test that two foreign requests, a missing file and another user's file, return the same status and body. A forged cross-site POST that must fail.

**A metric to watch.** Access-control refusals per session per minute, alerted on a burst. The enumeration of section 4 is 185 refusals in a few seconds from one session.

**Common mistakes at work.**

> **Common mistake.** Checking authorization in the page or the gateway only. The check has to run at the data, on every request, in server code the caller cannot skip.

> **Common mistake.** Treating a decoded JWT as trusted. A library that decodes without verifying, or verifies without an `algorithms` list, an audience and an issuer, gives a signature check and not an authorization decision.

> **Common mistake.** Using the OAuth access token as proof of who the user is. Use the OpenID Connect ID token for that, and validate it.

A concrete example, in Parcel: the share link that lecture 4 signs and lecture 8 reviews skips the grants table, so a revoked grant still opens the file until the link expires. It is the token trade of section 8 in a file link, and the fix is the same: one lookup, which completes mediation.

## Explain it back

<details><summary>Prompt: Explain to a colleague the difference between authentication and authorization, and what happens at the HTTP level when each fails.</summary>

A good explanation covers:

- Authentication decides who is acting (a password, a session token, a key); authorization decides whether that principal may take this action on this object.
- Authentication mostly depends on secrets; authorization on policy checked at the data on every request (complete mediation).
- 401 means the request lacks valid credentials and needs a challenge; 403 means refused; 404 can hide that a forbidden object exists.
- Why neither is a one-time event (sessions expire and are reauthenticated; each request names a new object), and the status text trap: "Unauthorized" means "not authenticated".

</details>

<details><summary>Prompt: Walk through the enumeration attack on /files/17 and say which fixes stop it and which only slow it.</summary>

A good explanation covers:

- The loop over ids 1 to 200: with no owner check, 200 are readable and 185 belong to others.
- The fix at the data: one decision function, called by every handler, denying by default; with it, 15 readable and 0 foreign.
- Random ids and rate limits as depth only: a leaked URL still works, and the check is still required.
- Why the refusal is 404 and the log keeps the reason, why 185 refusals from one session is an alert, and why a hidden button or a gateway-only check does not protect the file.

</details>

<details><summary>Prompt: Explain what a signed token gives you, what it does not, and what the caller must check.</summary>

A good explanation covers:

- A JWT is claims plus a signature, checked without a lookup; signed is not encrypted, so the claims are readable.
- The header names an algorithm, so the caller must give an explicit algorithms list (alg=none and RS256 to HS256 attacks, RFC 8725).
- The caller must also check audience, issuer and expiry.
- The cost: valid until it expires, so a revocation at 60 seconds left an 840 second window, and a deny list brings back a lookup; so a server-side session is often the simpler choice.

</details>

<details><summary>Prompt: Explain how a phishing site defeats a one-time code but not a passkey, and what CSRF has in common with it.</summary>

A good explanation covers:

- A typed code is relayed in real time and the real site cannot tell; NIST says typed codes are not phishing-resistant.
- A passkey signs the origin and is scoped to an RP ID, so nothing exists to relay at a lookalike domain, and the browser refuses a false RP ID.
- That the check moves from the user's eye to the browser and authenticator, and CSRF as the cookie analogue: the browser attaches ambient authority to a request the user did not intend.
- The defenses: a token or Fetch Metadata, no state change on GET, SameSite as depth only.

</details>

## Interview questions

<details><summary>Question: What is the difference between authentication and authorization, and what does a 401 versus a 403 mean?</summary>

**Model answer.** Authentication establishes who is acting; authorization decides whether that principal may take this action on this object. They fail separately. A 401 means the request lacks valid credentials, and by RFC 9110 it must carry a challenge; a 403 means the server understood and refuses. A server that wants to hide that an object exists may answer 404 for a forbidden one, which Parcel does for files. The check must run on every request at the data, which is complete mediation.

**Common weak answer.** "Authentication is login and authorization is permissions, and the check happens when you log in." Weak because authorization at login cannot name the objects of later requests, and it forgets that 401 is a missing authentication and not an authorization failure.

**Follow-up: A user is logged in and asks for someone else's file. Which status, and why?** Authorization fails. 403 confirms the file exists; 404 does not, so Parcel returns 404 and keeps the real reason in its log.

</details>

<details><summary>Question: How would you find and fix an IDOR, and why are random ids not the fix?</summary>

**Model answer.** I would enumerate: as a normal user, request every id in a range and count what comes back. In Parcel's run, 200 of 200 were readable with no owner check, 185 of them someone else's. The fix is one decision function that takes the user, the action and the object, called by every handler, denying by default, so 15 of 200 are readable and 0 are foreign. Random ids help only as depth, because a leaked URL still hands over the file. I would add a test matrix with negative rows first, and a log that alerts on a burst of refusals.

**Common weak answer.** "Use GUIDs instead of integers." Weak because the check is still missing, and an attacker may obtain a URL some other way; OWASP says the checks are essential even with unguessable ids.

**Follow-up: Is comparing the session user id with the id in the URL enough?** No. It covers only cases where the object id is the user's own, and misses grants, teams and links. The API list says it addresses a small subset of cases.

</details>

<details><summary>Question: How should a server store session tokens, and why can it use a plain SHA-256 for them but not for passwords?</summary>

**Model answer.** The token is random, from a cryptographically secure source, at least 64 bits and preferably 128, sent in a `Secure`, `HttpOnly`, `SameSite` cookie, renewed at login and after privilege changes, destroyed on the server at logout. If a reader of the session store is in the threat model, the store keeps a hash of the token, so a copy is not usable as a cookie. A plain SHA-256 is enough because a 128-bit random value cannot be searched whatever the hash speed: at my assumed $10^{11}$ guesses a second it is about $5 \times 10^{19}$ years, while an 8-letter password falls in about a second. A password comes from a small set a person chose, so it needs a slow, salted hash.

**Common weak answer.** "Hash everything with bcrypt." Weak because it misses that entropy, not hash cost, protects a random token, and it adds a slow hash on every request for no gain.

**Follow-up: What do timeouts add?** An idle timeout limits an unattended session, and an absolute timeout limits a hijacked session kept alive by an attacker. NIST requires reauthentication with an overall limit, which it says should be no more than 24 hours at AAL2.

</details>

<details><summary>Question: Session cookies or JWTs: how do you choose, and what must the code check when it decodes a JWT?</summary>

**Model answer.** A session is a pointer with a server lookup, which gives instant revocation. A JWT is a signed value that needs no lookup, which suits several services without a shared store. The price is revocation: valid until `exp`, so a revocation at 60 seconds left an 840 second window in my run, and a deny list brings back the lookup. When decoding, pass an explicit `algorithms` list and check audience, issuer and expiry; otherwise the `alg=none` and RS256-to-HS256 attacks of RFC 8725 apply, and a token meant for another service is accepted. Signed is not encrypted, so no secrets in claims. For one site with one database I would pick a server-side session.

**Common weak answer.** "JWTs are more secure because they are signed." Weak because the signature gives integrity only, and the trade is about revocation and about what the caller verifies.

**Follow-up: How would you revoke a JWT?** Keep lifetimes short, and for instant revocation check a deny list on the `jti` or a per-user version on each request. That is a lookup, so you give up part of the benefit.

</details>

<details><summary>Question: Explain the OAuth 2.0 authorization code flow with PKCE, and the difference between OAuth and OpenID Connect.</summary>

**Model answer.** OAuth 2.0 is delegation: a client gets limited access to a resource on behalf of a user, through an authorization server, and the access token says what the holder may do. It does not say who the user is; RFC 6749 puts authenticating the owner to the client out of scope. OpenID Connect adds an ID token, a JWT of claims about the authentication, validated for issuer, audience and expiry. In the code flow the user signs in at the authorization server, which redirects with a short-lived code; the client trades it for tokens. PKCE stops a stolen code: the client sends a hash of a random verifier and shows the verifier at the token endpoint, so a thief with the code fails. RFC 9700 adds exact redirect URI matching and no implicit grant.

**Common weak answer.** "OAuth logs you in." Weak because the access token is not proof of identity, and treating it as one is the classic mistake.

**Follow-up: Why exact string matching on the redirect URI?** A prefix check accepts a lookalike host or a path that climbs out, and the code goes to the attacker: in the model, `app.example.evil.test` passed a prefix check and failed the exact one.

</details>

<details><summary>Question: Why can a phishing site relay a TOTP code but not a passkey, and what is CSRF?</summary>

**Model answer.** A typed code carries nothing about where it was typed, so a phishing page relays it in real time; NIST says typed codes are not phishing-resistant. WebAuthn signs the origin and scopes each credential to an RP ID, so the authenticator will not use a credential for a lookalike domain, and the server verifies the challenge, origin, RP ID hash and signature. CSRF is the cookie-side cousin: the browser attaches the session cookie to a request that another site caused, so the server sees an authenticated request the user did not intend. Defenses: a synchronizer token or Fetch Metadata (`Sec-Fetch-Site`), no state change on GET, SameSite as depth only. In my loopback run, a Lax cookie stopped the forged POST but not a forged GET link.

**Common weak answer.** "SameSite=Lax solves CSRF." Weak because Lax still sends the cookie on top-level GET, is scoped to the site and not the origin, differs between browsers, and the cheat sheet calls it defense in depth.

**Follow-up: Why is a CSRF token in a custom header better than one in a hidden form field?** The cheat sheet says requests with custom headers are automatically subject to the same-origin policy, and for that reason calls the custom header the more secure place for the token [CSRFCheat].

</details>

## Check yourself

<details><summary>A user is logged in and requests a file that belongs to someone else. Which check fails, what status codes are reasonable, and which is better for hiding the file's existence?</summary>Authorization fails, because the user is authenticated but not permitted. 403 is the direct answer, and RFC 9110 allows 404 for a server that wants to hide that the resource exists. 404 reveals nothing; 403 confirms the file is there. Parcel returns 404 for files the user may not see.</details>

<details><summary>Parcel hides the "Delete" button from users who do not own the file. Is the file protected? Why or why not?</summary>No. The button only changes what the page shows. An attacker can send the delete request directly, without the page. The check must run on the server, on each request, against the object, and deny by default. The hidden button is a convenience for honest users.</details>

<details><summary>Why does the login code hash the password with a dummy salt when the user name does not exist?</summary>So that an unknown name costs the same work as a wrong password. Without it, unknown names return much faster, and an attacker can tell by timing which names have accounts. The generic error message hides the difference in text, and the dummy hash hides the difference in time.</details>

<details><summary>Why does the server store only a hash of each session token, and why is a plain SHA-256 enough for it?</summary>It protects against someone who can read the session store, by a database leak or backup. A raw token in the store can be copied into a cookie and used until it expires. A hash cannot be used as a cookie. A plain hash is enough because the token is random with 128 bits, so no hash speed makes it searchable, unlike a password chosen from a small set.</details>

<details><summary>Parcel sets its session cookie to SameSite=Lax and has a /delete route that accepts GET. Is it protected from a forged link? What would you change?</summary>No. Lax sends the cookie on a cross-site top-level navigation that uses a safe method, and a link is one, so a GET that deletes a file passes. Make state changes POST-only, and add a CSRF defense: a synchronizer token or a Fetch Metadata check of `Sec-Fetch-Site`. SameSite stays as depth.</details>

## References
