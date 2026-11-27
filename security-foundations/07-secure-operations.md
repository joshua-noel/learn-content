---
format: 2
course: security-foundations
order: 7
slug: secure-operations
title: Secure operations
promise: Write log events that let you reconstruct an incident, keep secrets and attacker-chosen bytes from corrupting them, and decide what to keep and for how long.
visibility: public
video: false
minutes: 55
objectives:
  - Design a structured security log event that answers when, where, who and what, say which of its fields an attacker can choose, and list what must never be written to a log.
  - Layer redaction (by key, by known value, by pattern), say what each layer misses, and test for leaks with a canary that checks several spellings.
  - Explain log injection, and show why a structured format closes it for most readers but not all.
  - Decide which events an investigator needs to reconstruct an incident, and read an incident back from them.
  - Choose a retention period from the sources' method (legal floor, time to detect, privacy ceiling), and protect the log as an asset.
prerequisites: [assets-and-threat-models, authentication-and-authorization, least-privilege, input-handling-and-injection]
sources:
  - { id: NIST80092, title: "NIST SP 800-92, Guide to Computer Security Log Management (Kent and Souppaya, September 2006; the current final version)", url: "https://csrc.nist.gov/pubs/sp/800/92/final", used_for: "log management policy; Table 4-1 example retention values and the note that they are a starting point; retention versus preservation; why storage requirements matter to forensics; archiving and integrity of archived logs" }
  - { id: NIST80092r1, title: "NIST SP 800-92 Rev. 1, Cybersecurity Log Management Planning Guide (initial public draft, 11 October 2023; comment period closed, no final version)", url: "https://csrc.nist.gov/pubs/sp/800/92/r1/ipd", used_for: "definition of a log and of log management; the plays on what must not be logged and on sensitive data in logs; the open question on retention guidance" }
  - { id: NIST80061, title: "NIST SP 800-61 Rev. 3, Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile (April 2025)", url: "https://csrc.nist.gov/pubs/sp/800/61/r3/final", used_for: "PR.PS-04 on log records; RS.AN-07 on retaining evidence; DE.AE-03 on collecting logs in few places" }
  - { id: OWASPLog, title: "OWASP Logging Cheat Sheet (read 2026-11-25; the page carries no version date)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html", used_for: "events to log; when, where, who and what; data to exclude; sanitizing; structured formats; protection; disposal; failure handling; attacks on logs" }
  - { id: OWASPSess, title: "OWASP Session Management Cheat Sheet (read 2026-11-25)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html", used_for: "do not log raw session IDs; log a salted hash for correlation; session IDs in URLs leak into logs" }
  - { id: ASVS5, title: "OWASP Application Security Verification Standard 5.0.0 (May 2025), chapters V16, V14, V13 and V15", url: "https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x25-V16-Security-Logging-and-Error-Handling.md", used_for: "requirements 16.1.1 to 16.5.4, 14.1.2, 14.2.1, 14.2.4, 14.2.7, 13.4.2 and 15.3.4" }
  - { id: CWE532, title: "CWE-532: Insertion of Sensitive Information into Log File (MITRE, CWE 5.0, page updated 2026-10-28)", url: "https://cwe.mitre.org/data/definitions/532.html", used_for: "definition and mitigations" }
  - { id: CWE117, title: "CWE-117: Improper Output Neutralization for Logs (MITRE, CWE 5.0, page updated 2026-10-28)", url: "https://cwe.mitre.org/data/definitions/117.html", used_for: "definition; the alternate term log forging" }
  - { id: CWE778, title: "CWE-778: Insufficient Logging (MITRE, CWE 5.0, page updated 2026-10-28)", url: "https://cwe.mitre.org/data/definitions/778.html", used_for: "definition" }
  - { id: CWE779, title: "CWE-779: Logging of Excessive Data (MITRE, CWE 5.0, page updated 2026-10-28)", url: "https://cwe.mitre.org/data/definitions/779.html", used_for: "definition" }
  - { id: Top10A09, title: "OWASP Top 10:2025, A09 Security Logging and Alerting Failures (read 2026-11-25)", url: "https://owasp.org/Top10/2025/A09_2025-Security_Logging_and_Alerting_Failures/", used_for: "the failures that make up the category; prevention list; OWASP's own dataset figures and the caveat about them" }
  - { id: OMB2131, title: "OMB Memorandum M-21-31, Improving the Federal Government's Investigative and Remediation Capabilities Related to Cybersecurity Incidents (27 August 2021)", url: "https://www.whitehouse.gov/wp-content/uploads/2021/08/M-21-31-Improving-the-Federal-Governments-Investigative-and-Remediation-Capabilities-Related-to-Cybersecurity-Incidents.pdf", used_for: "Appendix C retention periods, which are minimums for US federal agencies; log integrity checks" }
  - { id: MTrends25, title: "Mandiant M-Trends 2025 (Google Cloud, April 2025; a vendor report on its own 2024 investigations)", url: "https://services.google.com/fh/files/misc/m-trends-2025-en.pdf", used_for: "global median dwell time and the median by who detected the intrusion" }
  - { id: MTrends26, title: "Mandiant M-Trends 2026, blog post of 23 March 2026 and Executive Edition (Google Cloud; a vendor report on its own 2025 investigations)", url: "https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026", used_for: "2025 global median dwell time; dwell time of espionage and North Korean IT worker cases; the statement that 90-day retention is insufficient for scoping some intrusions; log clearing by attackers" }
  - { id: SchneierKelsey, title: "Secure Audit Logs to Support Computer Forensics (Schneier and Kelsey, ACM Transactions on Information and System Security 1(3), 1999; abstract read at schneier.com)", url: "https://www.schneier.com/academic/archives/1999/05/secure_audit_logs_to.html", used_for: "the problem of logs on a machine an attacker may capture: entries made before the compromise should not be undetectably modified or destroyed" }
  - { id: TraceContext, title: "W3C Trace Context (W3C Recommendation, 23 November 2021)", url: "https://www.w3.org/TR/trace-context/", used_for: "the traceparent header; trace-id and parent-id; rules for invalid values; the security consideration for public services" }
  - { id: GDPR, title: "Regulation (EU) 2016/679, Article 5(1)(e), storage limitation", url: "https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679", used_for: "personal data kept no longer than necessary for its purposes" }
  - { id: RFC9110, title: "RFC 9110: HTTP Semantics, section 17.9 (June 2022)", url: "https://www.rfc-editor.org/rfc/rfc9110.html", used_for: "target URIs are often logged or displayed; sensitive data does not belong in a URI" }
  - { id: RFC8259, title: "RFC 8259: The JSON Data Interchange Format, section 7 (December 2017)", url: "https://www.rfc-editor.org/rfc/rfc8259.html", used_for: "which characters must be escaped in a JSON string" }
  - { id: PyLogging, title: "Python 3.12 documentation, logging module", url: "https://docs.python.org/3.12/library/logging.html", used_for: "filters on loggers and handlers; LogRecord attributes; handleError and raiseExceptions" }
  - { id: PyJson, title: "Python 3.12 documentation, json module", url: "https://docs.python.org/3.12/library/json.html", used_for: "ensure_ascii" }
  - { id: PyStr, title: "Python 3.12 documentation, built-in types, str.splitlines", url: "https://docs.python.org/3.12/library/stdtypes.html", used_for: "the line boundaries splitlines recognizes" }
  - { id: PySecrets, title: "Python 3.12 documentation, secrets module", url: "https://docs.python.org/3.12/library/secrets.html", used_for: "token_urlsafe" }
checked: 2026-11-25
---

## In brief

Think of a ship's logbook. The officer of the watch writes what happened, when, and who did it, in a fixed format, in ink. The book is kept in a locked cabinet. After an accident, an inquiry reads it. It is worth something only if it was written honestly at the time, has the facts the inquiry will ask about, and was not altered afterward.

Two things spoil a logbook. The first is writing the wrong things in it. If the officer copies the safe's combination into the book "for reference," then everyone who can read the book can open the safe. The second is letting strangers dictate the lines. If a visitor can say "write this sentence down" and the officer writes it word for word, the visitor can invent an entry that looks like it came from the officer.

A **log** in software is that logbook: a record of events written by a program as it runs. This lecture is about writing one that you can trust in an emergency. You decide which facts go into each entry, and you keep passwords, tokens and other secrets out. You make sure that text a stranger chose cannot pass for an entry you wrote. You decide which events an investigator needs and how long to keep them, and you protect the log itself, because it is both evidence and a target.

Where the analogy breaks: a paper logbook has one writer and a few readers. A program's log is written thousands of times a second, partly out of text that strangers chose, and it is copied to tools and screens that you do not control. A secret that lands in it can be copied to many places before anyone notices. And a log has two clocks running against it: the one that decides when an attacker is detected, and the one that decides when the law, or your own privacy promises, say the data must be gone.

## 1. A log is evidence, an asset and an attack surface

NIST's draft guide on log management defines a log as a record of events that occur within an organization's computing assets, and log management as the process of generating, transmitting, storing, accessing and disposing of log data. It says logs serve many purposes: investigating cybersecurity incidents, finding operational problems, and keeping records for the required period [NIST80092r1]. NIST's incident response profile makes the security point: logs are particularly important for recording and preserving information that is vital to incident detection, response and recovery [NIST80061].

Lecture 1 gave the log three roles in Parcel's threat model. It is an **asset**: the audit trail is on the asset table, and the property that matters most is integrity, because a log that has been edited cannot prove what happened. It is a **destination for attacker-chosen bytes**: in the data-flow diagram, flow 8 carries request data from the API to the log store. And reading it is a **capability**: "a log reader" was one of the five attackers on the list, an insider or someone who found a mistake. Those three roles give three families of failure, and MITRE names each.

| Weakness | What MITRE says | What goes wrong |
|---|---|---|
| CWE-778, insufficient logging | When a security-critical event occurs, the product does not record it or omits important details [CWE778] | The incident cannot be reconstructed |
| CWE-532, sensitive information in a log file | The product writes sensitive information to a log file [CWE532] | The log reader becomes an attacker with your secrets |
| CWE-117, improper output neutralization for logs | The product builds a log message from external input and does not neutralize special elements [CWE117] | A stranger forges or hides entries |
| CWE-779, logging of excessive data | The product logs too much, making files hard to process and possibly hindering recovery or forensic analysis [CWE779] | The signal drowns, and every extra field is a leak waiting to happen |

OWASP's Top 10:2025 groups the first three into category A09, Security Logging and Alerting Failures, and adds that without alerting it is very difficult to respond quickly during an incident [Top10A09]. OWASP's logging guidance also says there is no one-size-fits-all solution, and that a blind checklist leads to "alarm fog" in which real problems go undetected [OWASPLog].

![[diagram: 07-log-path | Where the logging path meets Parcel's trust boundaries. Requester bytes and secrets both reach the logging code; the filter is the control; the log store lives in its own zone.]]

A **security log** records security-relevant events: authentication, access decisions, bypassed or failed controls. ASVS says these are distinct from error or performance logs and exist to give detection, response and investigation high-signal, structured data [ASVS5]. OWASP adds that audit and transaction logs are collected for different purposes and often should be kept separate [OWASPLog]. This lecture is about the security log, but most of it applies to any log that leaves your process.

## 2. One event, field by field

OWASP's rule for a log entry is that it must record "when, where, who and what" [OWASPLog]. ASVS 16.2.1 asks the same: each entry has the metadata needed to rebuild a timeline in detail [ASVS5]. Here is one event from Parcel, the kind that lecture 2's authorization check produces when a user asks for a file that is not theirs. It is printed by the program in section 4 and is spread over lines here only for reading. The program writes one line.

```json
{
  "ts": "2026-11-24T16:00:00Z",
  "level": "INFO",
  "event": "file.download",
  "request_id": "r-5d1f",
  "actor": "u-2",
  "session_ref": "s-1043",
  "src_ip": "203.0.113.9",
  "method": "GET",
  "path": "/files/17",
  "file_id": 17,
  "outcome": "denied",
  "reason": "not_owner",
  "status": 404
}
```

Read it field by field.

| Field | Answers | Who decides the value | Why it is there |
|---|---|---|---|
| `ts` | when | our code | UTC, with the clock synchronized across components; ASVS 16.2.2 asks for UTC or an explicit offset [ASVS5] |
| `level`, `event` | what | our code | `event` is a constant name, `file.download`, so it can be searched and counted. The variable facts go in fields, never into the name |
| `request_id` | which interaction | our code | OWASP calls this an interaction identifier: it links every event of one request, so a later investigator does not have to reconstruct the link [OWASPLog] |
| `actor` | who | our code, looked up from the session | A user id such as `u-2`, not an email address. OWASP suggests pseudonymization of identifiers where the identity itself is not needed [OWASPLog] |
| `session_ref` | which session | our code | A record id for the session. The raw session token never appears (section 3) |
| `src_ip` | where from | the connection | Taken from the connection or from a proxy header that the proxy overwrites. ASVS 15.3.4 asks that proxies pass the original address in fields the user cannot manipulate [ASVS5] |
| `method`, `path` | what was asked | **the requester** | Bytes the requester chose |
| `file_id` | which object | the requester, parsed | The id inside the path, parsed into an integer at the edge as in lecture 5 |
| `outcome`, `reason`, `status` | result and why | our code | `outcome` and `reason` are what the system decided and why. `status` is what the client was told. They differ on purpose (section 7) |

The column that matters for security is who decides the value. A field our code chose is as trustworthy as our code. A field copied from the request is attacker-chosen text, and needs the care lecture 5 gave to every place where such text meets an interpreter. The log is one more sink.

![[diagram: 07-event-fields | The fields of one event. Fields whose value our code decides are in the color for our own code. Fields copied from the request are in the alert color: an attacker chose their bytes.]]

Two design rules follow. Keep the event name constant and put variable data in fields; OWASP's Java example shows that building a message by concatenating a user name lets the user's text act on the message template [OWASPLog]. And keep the fields few and chosen: each is something an investigator can ask about, and something that might one day hold a secret.

## 3. What must never be in a log

The most useful rule is short: **log the reference, never the thing.** Write the id of the file, not its contents or, usually, its name. Write the id of the session record, not the session token. Write that a password check failed, never the password.

OWASP's list of data that "should usually not be recorded directly in the logs, but instead … removed, masked, sanitized, hashed, or encrypted" includes source code, session identification values, access tokens, sensitive personal data, passwords, database connection strings, encryption keys and other primary secrets, payment card data, data of a higher security classification than the logging system may store, and information that is illegal to collect or that a user has not consented to [OWASPLog]. The NIST draft guide makes it a planning step: decide whether a log source might capture sensitive data, including personal information, passwords, private keys and access tokens [NIST80092r1]. ASVS 16.2.5 asks that logging follow each data type's protection level; its examples are that credentials and payment details may not be logged at all, and session tokens only hashed or masked, in full or in part [ASVS5].

The table is Parcel's never-log list. The last two rows are my own judgments from Parcel's design.

| Never write | Why | Write instead |
|---|---|---|
| Passwords, including failed attempts | A wrong password is often a right one with a typo | The user id and `outcome=failed` |
| The session token | Whoever reads the log holds the session. OWASP says not to log raw session IDs and to log a salted hash for correlation [OWASPSess] | `session_ref`, a record id in the session table (my choice; section 4) |
| Authorization headers, API keys, connection strings, signing keys | They are credentials | Nothing, or a key name and version |
| The share-link tag | See below | The file id and the grant id |
| File names and contents | Names are user-chosen and can reveal who they are or what the file is | The file id; look up the name during an investigation |
| Debug dumps of whole requests or objects | They contain all of the above | Nothing; debug is off in production |

The share-link row needs a reason. Lecture 4 built Parcel's share link as a signed string in the URL path. RFC 9110 says many servers, proxies and user agents log or display the target URI where third parties might see it, so it is unwise to put sensitive information in one [RFC9110]. ASVS 14.2.1 asks the same of the application [ASVS5]. A share link is a bearer credential by design, so Parcel cannot move it out of the URL. My conclusion: any access-log line holding a full link is as powerful as the link until it expires. The fix is in the logging code: record the file id and grant id, and cut the tag from any path before it is written.

Debug logging gets its own rule. MITRE's mitigations for CWE-532 include removing debug log files before deploying to production and adjusting the configuration when software moves from a debug state to production [CWE532]; ASVS 13.4.2 requires debug modes to be disabled in production [ASVS5]. If you turn it on during an incident, do it for a short, recorded window and treat its output as sensitive. Last, a legal condition: OWASP says never to log data unless it is legally sanctioned [OWASPLog].

## 4. Redaction: three layers, and where each stops

You will still make mistakes: someone logs a header dictionary "just this once," or a library puts a token in an error message. **Redaction** is code in the logging path that finds secrets in an event and replaces them before it is written. It is a backstop, not the control.

Three layers can work together, and each catches what the others miss.

- **By key.** If a field is named `authorization`, `password`, `token` or `cookie`, mask its value whatever it contains. It is cheap and certain, but it only sees names.
- **By known value.** The process keeps a registry of the secrets it holds: the session tokens it issued, the keys it loaded. Any string in an event that contains a registered value gets that part replaced. It does not care where the value appears, but it only knows the secrets that were registered.
- **By pattern.** A regular expression for things that look like credentials, such as `Bearer` followed by a long string. It catches secrets the process never registered, but only in shapes someone thought of.

Where to put the code matters in Python. The `logging` documentation says that a filter attached to a logger is consulted only for events logged directly to that logger, so events from descendant loggers are not filtered by it unless the filter is applied there too. A filter on a handler sees every record that handler emits. It also says that from Python 3.12 a filter may return a replacement record, so a handler's filter can change what it writes without changing what other handlers see [PyLogging]. The program below sidesteps the question by doing the work in the **formatter**, the last step before the event becomes text. There is no way around the formatter. It also serializes the event as JSON, one line per event.

The program makes a throwaway session token at run time with `secrets.token_urlsafe` [PySecrets] and never prints it. It tries five ways the token could reach the logger, against each layer alone and all three together. It then runs a **canary test**: plant a known secret, run the code, and search everything written for it, in five spellings, because secrets get re-encoded on their way into logs.

```python
import base64, io, json, logging, re, secrets, urllib.parse

STANDARD = set(vars(logging.makeLogRecord({}))) | {"message", "asctime"}     # attributes every LogRecord has
SENSITIVE_KEY = re.compile(r"(?i)pass|secret|token|cookie|authorization|api[-_]?key")
BEARER = re.compile(r"(?i)\b(bearer|basic)\s+[A-Za-z0-9._~+/=-]{8,}")
KNOWN_SECRETS = set()          # secret values this process holds, registered when it creates or loads them
MAX_LEN = 200

def scrub(value, layers, key=""):
    if "key" in layers and SENSITIVE_KEY.search(key):
        return "[redacted]"
    if isinstance(value, dict):
        return {k: scrub(v, layers, str(k)) for k, v in value.items()}
    if isinstance(value, str):
        if "value" in layers:
            for secret in KNOWN_SECRETS:
                value = value.replace(secret, "[redacted]")
        if "pattern" in layers:
            value = BEARER.sub(r"\1 [redacted]", value)
        return value if len(value) <= MAX_LEN else value[:MAX_LEN] + f"...[{len(value) - MAX_LEN} more]"
    return value

class JsonFormatter(logging.Formatter):
    def __init__(self, clock, layers=("key", "value", "pattern")):
        super().__init__()
        self.clock, self.layers = clock, set(layers)
    def format(self, record):
        event = {"ts": self.clock(), "level": record.levelname, "event": record.getMessage()}
        event.update({k: v for k, v in vars(record).items() if k not in STANDARD})    # the fields passed in extra=
        if record.exc_info:                                  # type and message only; the stack trace belongs in a separate store
            event["error"] = f"{record.exc_info[0].__name__}: {record.exc_info[1]}"
        return json.dumps(scrub(event, self.layers), ensure_ascii=True, separators=(",", ":"))

def make_logger(layers=("key", "value", "pattern")):
    stream, log = io.StringIO(), logging.Logger("parcel.api", logging.INFO)    # a private logger: nothing else shares it
    handler = logging.StreamHandler(stream)
    handler.setFormatter(JsonFormatter(lambda: "2026-11-24T16:00:00Z", layers))   # a fixed clock keeps the output the same on every run
    log.addHandler(handler)
    return log, stream

TOKEN = secrets.token_urlsafe(24)       # a throwaway session token, made up now and never printed
KNOWN_SECRETS.add(TOKEN)

# 1. One ordinary event: when, where, who, what. The session is named by a record id, never by the token.
log, out = make_logger()
log.info("file.download", extra={"request_id": "r-5d1f", "actor": "u-2", "session_ref": "s-1043", "src_ip": "203.0.113.9",
         "method": "GET", "path": "/files/17", "file_id": 17, "outcome": "denied", "reason": "not_owner", "status": 404})
print(json.dumps(json.loads(out.getvalue()), indent=2))

# 2. Five ways the token could reach the logger, against three layers of redaction.
def routes(tok):                         # tok is the token as a plain string, or (below) wrapped in a Secret
    def upstream_failure(log):
        try:
            raise ValueError(f"bad session {tok}")
        except ValueError:
            log.exception("upstream.error")
    return {
        "header dict":      lambda log: log.info("req", extra={"headers": {"Authorization": f"Bearer {tok}"}}),
        "f-string message": lambda log: log.info(f"download by session {tok}"),
        "URL query":        lambda log: log.info("req", extra={"path": f"/files/17?session={tok}"}),
        "exception text":   upstream_failure,
        "encoded copy":     lambda log: log.info("req", extra={"debug_blob": base64.b64encode(tok.encode()).decode()}),
    }
ROUTES = routes(TOKEN)

def variants(secret):                    # the canary test looks for the secret and for common re-spellings of it
    raw = secret.encode()
    return {secret, base64.b64encode(raw).decode(), base64.urlsafe_b64encode(raw).decode(), raw.hex(), urllib.parse.quote(secret, safe="")}

def leaked(route, layers, forms):
    log, out = make_logger(layers)
    route(log)
    return any(form in out.getvalue() for form in forms)

print()
print(f"{'route':18}{'key':>7}{'value':>7}{'pattern':>9}{'all three':>11}")
for name, route in ROUTES.items():
    cells = [leaked(route, L, variants(TOKEN)) for L in (("key",), ("value",), ("pattern",), ("key", "value", "pattern"))]
    print(f"{name:18}" + "".join(f"{'LEAK' if c else 'ok':>{w}}" for c, w in zip(cells, (7, 7, 9, 11))))

full = ("key", "value", "pattern")
print("routes that leak with all three layers, canary looks for the raw token only:", sum(leaked(r, full, {TOKEN}) for r in ROUTES.values()), "of", len(ROUTES))
print("routes that leak with all three layers, canary looks for five spellings:    ", sum(leaked(r, full, variants(TOKEN)) for r in ROUTES.values()), "of", len(ROUTES))
log, out = make_logger()
ROUTES["header dict"](log)
print("the header event as stored:", out.getvalue().strip())
print("token length", len(TOKEN), "| any spelling of it in that line:", any(f in out.getvalue() for f in variants(TOKEN)))
```

Output:

```text
{
  "ts": "2026-11-24T16:00:00Z",
  "level": "INFO",
  "event": "file.download",
  "request_id": "r-5d1f",
  "actor": "u-2",
  "session_ref": "s-1043",
  "src_ip": "203.0.113.9",
  "method": "GET",
  "path": "/files/17",
  "file_id": 17,
  "outcome": "denied",
  "reason": "not_owner",
  "status": 404
}

route                 key  value  pattern  all three
header dict            ok     ok       ok         ok
f-string message     LEAK     ok     LEAK         ok
URL query            LEAK     ok     LEAK         ok
exception text       LEAK     ok     LEAK         ok
encoded copy         LEAK   LEAK     LEAK       LEAK
routes that leak with all three layers, canary looks for the raw token only: 0 of 5
routes that leak with all three layers, canary looks for five spellings:     1 of 5
the header event as stored: {"ts":"2026-11-24T16:00:00Z","level":"INFO","event":"req","headers":{"Authorization":"[redacted]"}}
token length 32 | any spelling of it in that line: False
```

The header route is caught by every layer: the key is `Authorization`, the value contains the token, and the text looks like a bearer credential. The f-string, URL and exception routes are caught only by the known-value layer, because their keys are innocent and the text does not look like a credential. The last route is caught by nothing: the token was re-encoded as base64, the registry holds the raw string, and the pattern does not know the shape. With all three layers on, one route of five leaks.

A canary that looks only for the raw token reports 0 of 5 leaks, a pass. One that looks for five spellings reports 1 of 5. The first test is green and wrong. Your test must be able to find what your redaction cannot.

![[diagram: 07-redaction-matrix | Five ways a token can reach the logger against each redaction layer, and against the unprintable-secret type of the next section. The last route is the one every layer misses.]]

Two choices in the code are mine. The `session_ref` is a record id in Parcel's session table, assigned by the server, with no link to the token. OWASP recommends logging a salted hash of the session id [OWASPSess]; a surrogate id gives the same correlation without deriving anything from the secret. And the exception-text route logs only the exception's type and message, in line with OWASP's suggestion to consider separate files or tables for stack traces [OWASPLog].

## 5. Make the secret unprintable

Redaction has to guess where secrets are. A better design makes the secret hard to print at all. Wrap it in a type whose printing, formatting and serialization refuse to show it.

```python
class Secret:
    """Holds a secret so that printing, formatting and JSON all refuse to show it."""
    __slots__ = ("_value",)
    def __init__(self, value): self._value = value
    def __repr__(self): return "Secret([redacted])"
    def __str__(self): return "[redacted]"
    def __format__(self, spec): return "[redacted]"
    def reveal(self): return self._value             # the only way out: search for it in code review

tok = Secret(TOKEN)
print("f-string:", f"session {tok}", "| str:", str(tok), "| repr:", repr(tok))
try:
    json.dumps({"session": tok})
except TypeError as error:
    print("json.dumps:", error)

print(f"{'route':18}{'plain string, no redaction':>28}{'Secret, no redaction':>24}")
for name in ROUTES:
    plain_leak = leaked(routes(TOKEN)[name], (), variants(TOKEN))
    try:
        safe = "LEAK" if leaked(routes(tok)[name], (), variants(TOKEN)) else "ok"
    except AttributeError as error:
        safe = "raises AttributeError"
    print(f"{name:18}{'LEAK' if plain_leak else 'ok':>28}{safe:>24}")
```

Output:

```text
f-string: session [redacted] | str: [redacted] | repr: Secret([redacted])
json.dumps: Object of type Secret is not JSON serializable
route               plain string, no redaction    Secret, no redaction
header dict                               LEAK                      ok
f-string message                          LEAK                      ok
URL query                                 LEAK                      ok
exception text                            LEAK                      ok
encoded copy                              LEAK   raises AttributeError
```

With the token wrapped, the four routes that format it into a string print `[redacted]`, with no redaction layer switched on. The fifth route fails differently: `Secret` has no `encode` method, so the code that wanted to base64 the token raises an error, in a test, on the developer's machine, before the code ships. A loud failure in development is better than a quiet leak in production. Passing a `Secret` straight to `json.dumps` raises `TypeError` for the same reason.

What this does is move the problem to one place, the `reveal()` call. Code that unwraps the secret and then formats the plain string is back to the first design. In review, `reveal` is the word to search for, and each hit should be where the secret is sent to the service that needs it, never into a message. It is lecture 3's idea applied to a variable: give the secret the smallest reach you can.

> **Common mistake.** Treating redaction as the control. If the design relies on a filter to remove secrets, then every new field, library and encoding is a possible hole, and the only protection is a test that someone must keep up to date. Redaction catches mistakes. It should not be the plan.

## 6. Attacker-chosen bytes: log injection

Section 2 said that some fields hold bytes the requester chose. CWE-117 describes what can go wrong when such bytes are written to a log without neutralizing special characters; its alternate name is **log forging**, adding entries or changing how an entry is parsed [CWE117]. The classic form: a login form sends the user name `alice` followed by a line break and the text `INFO login.ok user=admin`. A plain-text log writes two lines, and the second looks like the system's own record that the administrator logged in.

OWASP's defenses: sanitize CR, LF and delimiter characters, encode data for the output format, limit the size of user input, and avoid unstructured text formats, which in many frameworks are open to line-break injection that some frameworks do not treat as a vulnerability, so it will not be fixed. Use a structured format such as JSON. It also warns that parameterized logging alone does not prevent CR/LF injection [OWASPLog]. ASVS 16.4.1 requires that all logging components encode data to prevent log injection [ASVS5].

Why does JSON help? RFC 8259 says a string may contain any Unicode character except those that must be escaped: the quotation mark, the backslash and the control characters U+0000 through U+001F [RFC8259]. Python's `json` module, with `ensure_ascii` true (the default), also escapes every non-ASCII character [PyJson]. The line break, the carriage return and the escape character cannot appear raw inside a JSON string, so one event is one line for a reader that splits on line feeds. U+0085 and U+2028 are not on the RFC's list: an encoder that writes non-ASCII characters raw (in Python, `ensure_ascii=False`) leaves them in, and a reader that splits with `str.splitlines` sees a second line. The next program shows both ways of counting, with Python's default encoder. Python's `str.splitlines` splits on more than `\n`: its boundaries include the next-line control `\x85` and the Unicode line separator `\u2028` [PyStr]. A log reader written with `splitlines` sees a forged line that a reader splitting on `\n` does not.

![[diagram: 07-forged-line | The same hostile user name in a plain-text log and in a JSON log. The plain log gains a second line that looks like a system entry. The JSON log keeps one line and escapes the line break.]]

```python
# Hostile values for one field, "the user name tried at login". Each goes through a plain-text log and through the JSON formatter.
FORGED = "INFO login.ok user=admin"
HOSTILE = [
    ("ordinary name",             "alice"),
    ("line feed",                 "alice\n" + FORGED),
    ("carriage return + feed",    "alice\r\n" + FORGED),
    ("Unicode line separator",    "alice\u2028" + FORGED),
    ("next-line control (U+0085)", "alice\x85" + FORGED),
    ("terminal escape",           "alice\x1b[2K\x1b[1A" + FORGED),
    ("5,000 characters",          "a" * 5000),
]

def emit(formatter, user):
    stream, log = io.StringIO(), logging.Logger("parcel.auth", logging.INFO)
    handler = logging.StreamHandler(stream); handler.setFormatter(formatter); handler.terminator = "\n"
    log.addHandler(handler)
    log.info("login.failed", extra={"user": user})
    return stream.getvalue()

plain = logging.Formatter("%(levelname)s %(message)s user=%(user)s")
structured = JsonFormatter(lambda: "2026-11-24T16:00:00Z")

print("lines are counted two ways: split on \\n, and str.splitlines()")
print(f"{'hostile value':28}{'plain log':30}JSON log")
tally = {"plain": [0, 0], "json": [0, 0]}
for label, user in HOSTILE:
    cells = []
    for name, fmt in (("plain", plain), ("json", structured)):
        text = emit(fmt, user)
        body = text[:-1]                                  # drop the one terminator the logger added
        a, b = len(body.split("\n")), len(body.splitlines())
        tally[name][0] += a > 1; tally[name][1] += b > 1
        cells.append(f"lines {a}/{b}, ESC {'yes' if chr(27) in text else 'no'}, {len(text.encode())} B")
    print(f"{label:28}{cells[0]:30}{cells[1]}")
print("values that forged a second line (split on \\n, splitlines): plain", tuple(tally["plain"]), "| JSON", tuple(tally["json"]))
```

Output:

```text
lines are counted two ways: split on \n, and str.splitlines()
hostile value               plain log                     JSON log
ordinary name               lines 1/1, ESC no, 29 B       lines 1/1, ESC no, 83 B
line feed                   lines 2/2, ESC no, 54 B       lines 1/1, ESC no, 109 B
carriage return + feed      lines 2/2, ESC no, 55 B       lines 1/1, ESC no, 111 B
Unicode line separator      lines 1/2, ESC no, 56 B       lines 1/1, ESC no, 113 B
next-line control (U+0085)  lines 1/2, ESC no, 55 B       lines 1/1, ESC no, 113 B
terminal escape             lines 1/1, ESC yes, 61 B      lines 1/1, ESC no, 125 B
5,000 characters            lines 1/1, ESC no, 5024 B     lines 1/1, ESC no, 292 B
values that forged a second line (split on \n, splitlines): plain (2, 4) | JSON (0, 0)
```

The plain-text format let a hostile value forge a line in 2 of 7 cases when split on `\n`, and in 4 of 7 when the reader uses `splitlines`: the two Unicode line boundaries only show up there. One value carried a raw terminal escape, which a terminal acts on instead of showing: this one erases the line and moves the cursor up, so the hostile text can overwrite what is on screen. The JSON format produced one line each time, because the default encoder escapes every control character and every non-ASCII character, and, because the code truncates long strings, held a 5,000-character value to 292 bytes where the plain log wrote 5,024.

Notice what JSON does not do. It does not make the field values safe for whatever reads them. A log viewer that shows a field as HTML is a cross-site scripting sink, and a tool that writes log fields into a spreadsheet is a formula-injection sink. Lecture 5's rule applies unchanged: encode for the place where the data lands. OWASP's guidance says sanitization can also happen after collection and before display [OWASPLog].

## 7. What to log so an incident can be reconstructed

Choose events by working backwards from the questions an investigator will ask, then check that the log can answer each one: who did it (actor, session, source address); what they touched (object ids, not contents); whether it was allowed, and why (decision and reason); when and in what order (UTC time and a request id); what else the same actor, session or address did (the same fields on every event); and what the system did about it (status returned, any block).

OWASP's list of events to log "where possible, always" includes authentication successes and failures, authorization failures, session management failures, application errors, startups and shutdowns, higher-risk functions such as administration, access to sensitive data and file uploads, and failed backend TLS verification [OWASPLog]. ASVS at level 2 asks for all authentication operations, failed authorization attempts, attempts to bypass controls such as input validation, and unexpected errors and control failures; level 3 adds all authorization decisions, including when sensitive data is accessed, without logging the data [ASVS5]. For Parcel:

| Event | When it is written | Fields beyond the common ones |
|---|---|---|
| `auth.login` | every attempt | `outcome`, `reason` (`bad_password`, `unknown_user`: the log keeps the difference the client must not see) |
| `session.create`, `session.destroy` | login, logout, expiry, rotation | `session_ref`, why it ended |
| `file.upload` | every upload | `file_id`, size, `outcome`, whether the thumbnailer succeeded |
| `file.download` | every download, ok or denied | `file_id`, `outcome`, `reason`, `status` |
| `share.create`, `share.revoke` | every grant change | `file_id`, `grant_id`, expiry |
| `link.use` | every use of a signed link | `grant_id`, `outcome` (`ok`, `bad_tag`, `expired`, `revoked`) |
| `worker.fail` | the thumbnailer crashes or hits a limit | `file_id`, which limit |
| `config.change`, `log.start`, `log.stop` | deploys and logging changes | who and what |

Look at `reason` on `file.download`. Lecture 2 made Parcel answer **404** for a file the user may not read, the same as for a file that does not exist, so the client cannot learn which ids exist. That is right for the client and wrong for the log. The log is where the real reason must survive: `not_owner` and `not_found` look identical on the wire and mean different things to an investigator. A user with 185 of one and 3 of the other is probing; a user with three of the other made typos. The same goes for `unknown_user` against `bad_password`.

This is also where **too much** matters. CWE-779 names excessive logging as a weakness [CWE779]: every event costs storage, search time and attention, and every field is a place a secret can appear. OWASP's advice is to let the intended purposes decide what, when and how much [OWASPLog]. ASVS 16.1.1 gives a discipline: an inventory of the logging at each layer, with what is logged, the format, where it is stored, how it is used, how access is controlled, and how long logs are kept [ASVS5].

## 8. How long to keep logs

This is where the sources are quietest and habit does the most damage. "Keep 90 days" and "keep everything" are both habits. Here is what the sources say.

| Source | What it says about how long |
|---|---|
| SP 800-92 (2006) | Policy should say how long each type of log data must or should be preserved. Table 4-1 gives example values, 1 to 2 weeks for low-impact systems, 1 to 3 months for moderate and 3 to 12 months for high, and says not to adopt them as-is but to use them as a starting point; a footnote says there is no consensus in the security community on how long. Another footnote warns that data about an event may be needed weeks or months afterward [NIST80092] |
| SP 800-92 Rev. 1 (draft, 2023) | Its request for comments asks whether guidance for determining retention periods should be included. Still a draft [NIST80092r1] |
| SP 800-61 Rev. 3 (2025) | Retain incident evidence per your preservation procedures and retention policies, weighing possible prosecution against the cost of keeping the data and the means to read it later [NIST80061] |
| ASVS 5.0.0 | Document how long logs are kept (16.1.1). Sensitive data in logs brings stricter retention; sensitive information needs a retention classification (14.2.7, level 3) [ASVS5] |
| OWASP Logging Cheat Sheet | Do not destroy logs and backups before the required period, and do not keep them beyond it. Legal, regulatory and contractual duties may set it [OWASPLog] |
| OMB M-21-31 (US federal agencies, 2021) | Minimums. In its Appendix C table nearly every category says 12 months active and 18 months cold; one row says 6 and 18; full packet capture is 72 hours [OMB2131] |
| GDPR Article 5(1)(e) | Personal data in identifiable form no longer than necessary for its purposes [GDPR] |

No source gives a general number for a small service. They give a method with two ends.

The **floor** is the longest of: any legal or contractual minimum; the time to notice an intrusion; and the time to investigate once noticed. The OMB memo is the highest figure here, but it is a federal rule, not a standard for Parcel. For the middle item the best public numbers I could open are a vendor's. Mandiant's M-Trends 2025 reported a global median **dwell time**, the days an attacker is present before being detected, of 11 days across its 2024 investigations: 5 days when the attacker announced it, 10 when the victim found it, 26 when an outside party notified the victim [MTrends25]. Its 2026 edition, on 2025 investigations, reports a median of 14 days, and 122 days for cyber espionage and North Korean IT worker cases. In 2025 cases organizations first detected malicious activity themselves 52% of the time, were notified from outside 34% of the time, and were told by the adversary 14% of the time. The report also says that, with cases of one backdoor averaging 393 days of dwell time, standard 90-day log retention leaves organizations unable to identify the initial access vector, and that standard 90-day retention policies are insufficient for scoping intrusions [MTrends26]. These are medians and averages from one firm's caseload, which skews toward serious incidents. Take them as scale, and as a warning about the tail: a period chosen from the median can miss the cases that matter most. A median of 26 days for outside notification means a 30-day window would miss a large share of that kind of case; the median cannot say how large.

The **ceiling** is what you may and should hold. Logs hold personal data and, despite your efforts, sometimes more. GDPR's storage limitation pushes the ceiling down [GDPR]; so does ASVS, which says sensitive data in a log makes the log a classified asset with stricter retention [ASVS5].

NIST adds a distinction. **Log retention** is archiving logs regularly as normal operations; **log preservation** is keeping logs that would normally be discarded because they record activity of particular interest, usually for an investigation [NIST80092]. A good policy has a default period and a way to place a hold. For archives, NIST says to choose a format you can still read in years and to compare message digests with the originals [NIST80092].

Parcel's plan is my own example and follows from the method, not from a source's number.

| Class | Online | Cold | Reason |
|---|---|---|---|
| Security events (section 7) | 90 days | 275 more (365 in all) | Several times the 2025 report's median outside-notification time (26 days), and a full year for later review. It still misses the longest intrusions in the 2026 report; a small service must accept that or pay for longer. Less than the federal 12 + 18 months, which Parcel is not bound by |
| Access log (path, address, status) | 30 days | none | Useful for operations and recent investigation; carries addresses and paths |
| Debug log | none | none | Off in production |

![[diagram: 07-retention | Retention for each class of Parcel's logs, with two medians from the M-Trends 2025 report marked. Bars are filled with the color of the thing they count: logs. Dashed bars are cold storage.]]

The worked example prices this plan in gigabytes, because a plan with no cost is half a plan.

## 9. Protect the log itself

A log is an asset, and lecture 1 named its integrity as the property to protect. Four controls follow.

**Keep it somewhere the application cannot rewrite.** ASVS 16.4.3 asks that logs be sent to a logically separate system, so that if the application is breached the logs are not compromised, and 16.4.2 asks that logs be protected from unauthorized access and cannot be modified [ASVS5]. In the diagram of section 1 the log store is in its own zone for this reason. NIST's incident profile recommends constantly transferring log data to a small number of log servers [NIST80061].

**Give the writer only the right to append.** Lecture 3's database demo already did this: the API role could insert into the audit table and could not read, change or delete it. OWASP's version is a separate database account used only for writing log data, with restrictive permissions, and for files, strict permissions on the directories and the files [OWASPLog].

**Make edits detectable.** Schneier and Kelsey framed the problem in 1999: a log on a machine an attacker may capture should have its earlier entries made impossible to modify or destroy undetectably [SchneierKelsey]. NIST's example settings list integrity checking of rotated logs as optional for low-impact systems and yes for moderate and high [NIST80092]. The simplest form is a **hash chain**, in which each entry's hash covers the entry and the hash before it. Step 4 of the worked example builds one, and shows its limit: whoever can write the whole log can write a new chain, so the last hash must be kept on another system.

**Restrict and record reading.** The log reader is one of the five attackers. OWASP says all access to the logs must be recorded and monitored, and that the privileges to read log data should be restricted and reviewed periodically [OWASPLog].

**Detect tampering and silence.** OWASP asks for tamper detection that shows whether a record was modified or deleted, for copies on read-only media as soon as possible, and for processes that detect whether logging has stopped [OWASPLog]. The OMB memo asks for integrity checks against hashes of log files through the retention period, and for alerts in near real time when logging stops unexpectedly [OMB2131]. A quiet log is a symptom to alert on. Attackers do clear logs: Mandiant's 2026 report says sophisticated actors have been observed clearing system logs to make it nearly impossible to reconstruct a timeline [MTrends26]. It means either nothing happened or nothing is being recorded, and from inside the log you cannot tell which.

Two cautions. If log data drives actions such as lock-out, an attacker must not be able to use that to deny service to others [OWASPLog]. And OWASP calls non-repudiation hard to achieve for logs, because their trustworthiness often rests on the logging party being audited properly [OWASPLog]. A log is good evidence, not proof.

## 10. When logging fails, and how to know it works

Logging must not become the way to take the service down, and it must not leak when it fails. OWASP says failures in logging must not prevent the application from running or allow information leakage, and that logging must not be usable to exhaust resources such as disk space [OWASPLog]. Python's `logging` hands errors inside a handler to `handleError`; its documentation says ignoring them silently, with `raiseExceptions` false, is mostly what is wanted for a logging system, and that the default of true is more useful during development [PyLogging]. Either way, a lost event can pass unnoticed unless you watch for it. Count logging errors and alert on them.

How do you know any of this works? Not by reading the code. Write tests for the properties above, run them in your build, and keep a test only if you have seen it fail. The worked example does this with four checks and one deliberately bad event. ASVS makes the same point: checking that documentation exists and checking that the code matches it are separate activities, and "testable using automation" does not mean running an off-the-shelf tool [ASVS5].

## 11. Following one request across services

Parcel has one API and a few workers, so the log of one request is spread over several processes. The investigator's question, "what happened to this request, and in what order?", needs two things the single-service event did not have: an identifier that every service puts in its events, and a way to order events that does not trust every clock. The `request_id` of section 2 is the start of the first.

W3C Trace Context standardizes how to carry such an identifier in HTTP. A `traceparent` header holds a trace id, a parent id and flags. The trace id names the whole request; each service gives its own work a new span id and records the caller's span as its parent. A service that receives an invalid trace id must ignore the header and start a new trace [TraceContext]. That rule is also a logging rule: the header comes from the requester, so it is attacker-chosen text. The same document warns that a public service that naively continues any incoming trace can be overwhelmed or fed forged identifiers [TraceContext]. Check the format before you write the value into an event, and treat an inbound id as a hint, not a fact.

Ordering is the second problem. ASVS 16.2.2 asks that time sources for all logging components be synchronized [ASVS5]. In practice clocks drift and disagree, so a log merged by timestamp can show an effect before its cause. The parent ids give causal order whatever the clocks say. The program below makes up one request across three services whose clocks are off by assumed amounts. The ids are made-up and deterministic, in the widths of the W3C format; real ones are random.

```python
import hashlib

def ident(text, nbytes):                                   # made-up, deterministic ids in the W3C widths
    return hashlib.sha256(text.encode()).hexdigest()[: nbytes * 2]

TRACE = ident("one upload request", 16)                    # trace-id: 16 bytes as 32 lowercase hex digits
CLOCK_ERROR = {"api": 0.0, "thumbnailer": 2.5, "mailer": -1.8}      # seconds each host's clock is off (assumed)
STEPS = [("api", "upload received", 0.000, None), ("thumbnailer", "thumbnail made", 0.050, "upload received"),
         ("api", "thumbnail stored", 0.120, "thumbnail made"), ("mailer", "share mail sent", 0.210, "thumbnail stored")]
events = [{"service": svc, "ts": round(t + CLOCK_ERROR[svc], 3), "event": what, "trace_id": TRACE,
           "span_id": ident(what, 8), "parent_id": ident(parent, 8) if parent else None} for svc, what, t, parent in STEPS]
spans = {e["span_id"]: e for e in events}
depth = lambda e: 0 if e["parent_id"] is None else 1 + depth(spans[e["parent_id"]])
print("trace-id:", len(TRACE), "hex digits | span ids:", len(events[0]["span_id"]), "hex digits")
print("clocks disagree by up to", max(CLOCK_ERROR.values()) - min(CLOCK_ERROR.values()), "seconds")
print("by timestamp:   ", [e["event"] for e in sorted(events, key=lambda e: e["ts"])])
print("by parent chain:", [e["event"] for e in sorted(events, key=depth)])
```

Output:

```text
trace-id: 32 hex digits | span ids: 16 hex digits
clocks disagree by up to 4.3 seconds
by timestamp:    ['share mail sent', 'upload received', 'thumbnail stored', 'thumbnail made']
by parent chain: ['upload received', 'thumbnail made', 'thumbnail stored', 'share mail sent']
```

Sorted by timestamp, the mail appears before the upload it was sent for, because the mailer's clock is 1.8 seconds behind, and the thumbnail appears last because its clock is 2.5 seconds ahead. Following parent ids gives the true order. The chain has limits. It works only where every service propagates and logs the ids, and a service that drops the header starts a second trace that nothing links to the first. And a missing parent is a finding in itself, not noise.

## Worked example

This replays lecture 2's enumeration through the logger from section 4, reads the log back as an investigator would, writes the checks, and prices the retention plan. It uses throwaway data and a fixed clock, so the output is the same on every run.

Step 1 is the replay and the investigation. Alice downloads 30 of her files, one every 20 seconds, and mistypes three ids that do not exist. From second 300, Mallory asks for ids 1 to 200 at ten per second. Lecture 2's rules apply: she owns every twentieth id and holds grants on 3, 7, 11, 15 and 19, so 15 requests succeed and 185 are denied.

```python
from collections import Counter
from datetime import datetime, timedelta, timezone

# Replay lecture 2's enumeration through the logger above, then read it back like an investigator.
T0 = datetime(2026, 11, 24, 16, 0, tzinfo=timezone.utc)
seconds = [0.0]
stamp = lambda: (T0 + timedelta(seconds=seconds[0])).isoformat(timespec="milliseconds").replace("+00:00", "Z")
stream, log = io.StringIO(), logging.Logger("parcel.api", logging.INFO)
handler = logging.StreamHandler(stream); handler.setFormatter(JsonFormatter(stamp)); log.addHandler(handler)

def download(t, actor, session, file_id, outcome, reason):
    seconds[0] = t
    log.info("file.download", extra={"actor": actor, "session_ref": session, "src_ip": "203.0.113.9" if actor == "u-2" else "198.51.100.4",
                                     "file_id": file_id, "outcome": outcome, "reason": reason, "status": 200 if outcome == "ok" else 404})

SHARED = {3, 7, 11, 15, 19}                           # lecture 2: Mallory owns every 20th id and holds grants on these five
alices = [i for i in range(21, 200) if i % 20 and i not in SHARED][:30]
for n, file_id in enumerate(alices):                  # Alice: 30 ordinary downloads, one every 20 seconds
    download(n * 20, "u-1", "s-1001", file_id, "ok", "owner")
for i in range(3):                                    # Alice mistypes three ids that do not exist
    download(30 * 20 + i, "u-1", "s-1001", 9001 + i, "denied", "not_found")
for file_id in range(1, 201):                         # Mallory, from second 300: ids 1 to 200, ten per second
    mine = file_id % 20 == 0 or file_id in SHARED
    download(300 + (file_id - 1) / 10, "u-2", "s-1043", file_id, "ok" if mine else "denied", "owner_or_grant" if mine else "not_owner")

lines = stream.getvalue().splitlines()
events = [json.loads(line) for line in lines]
print(len(events), "events;", sum(e["status"] == 404 for e in events), "answered 404:",
      Counter(e["reason"] for e in events if e["status"] == 404).most_common())
hms = lambda d: f"{d:%H:%M:%S}.{d.microsecond // 1000:03d}"
when = lambda e: datetime.fromisoformat(e["ts"])
denials = [e for e in events if e["reason"] == "not_owner"]       # a rule over the fields: 20 or more denials by one actor in a minute
per_minute = Counter((e["actor"], e["session_ref"], when(e).replace(second=0, microsecond=0)) for e in denials)
for (actor, session, minute), n in per_minute.items():
    if n >= 20:
        mine = [when(e) for e in denials if e["actor"] == actor]
        span = (max(mine) - min(mine)).total_seconds()
        print(f"ALERT {actor} {session}: {n} not_owner denials in the minute from {minute:%H:%M}Z, {hms(min(mine))} to {hms(max(mine))} "
              f"({span:.1f} s, {n / span:.1f} a second)")
without = [{k: v for k, v in e.items() if k not in ("actor", "session_ref", "reason")} for e in events]
print("the same events without actor, session_ref and reason:", Counter(e["status"] for e in without).most_common(), "- no way to say who, or why")
```

Output:

```text
233 events; 188 answered 404: [('not_owner', 185), ('not_found', 3)]
ALERT u-2 s-1043: 185 not_owner denials in the minute from 16:05Z, 16:05:00.000 to 16:05:19.800 (19.8 s, 9.3 a second)
the same events without actor, session_ref and reason: [(404, 188), (200, 45)] - no way to say who, or why
```

There are 233 events and 188 of them answered 404, which is what the client saw. The log splits the 188 into 185 `not_owner` and 3 `not_found`. A rule over the fields, 20 or more `not_owner` denials by one actor in a minute, raises one alert: actor `u-2`, session `s-1043`, 185 denials in 19.8 seconds, 9.3 a second. The last line removes the three fields and asks the same question: 188 rows with status 404 and 45 with status 200. That is the same data with no way to say who made the requests or why they were refused. Everything useful in the investigation came from fields chosen in section 2 and section 7.

Step 2 turns the properties into checks and shows that one of them can fail.

```python
REQUIRED = {"ts", "level", "event", "actor", "session_ref", "src_ip", "file_id", "outcome", "reason", "status"}

def checks(lines):
    events = [json.loads(line) for line in lines]                     # a line that is not JSON fails here, loudly
    return {
        "every event has the required fields": all(REQUIRED <= set(e) for e in events),
        "every timestamp is UTC":              all(e["ts"].endswith("Z") for e in events),
        "one event, one line":                 all("\n" not in l and "\r" not in l for l in lines),
        "no spelling of the canary token":     not any(form in l for l in lines for form in variants(TOKEN)),
    }

bad_log, bad_out = make_logger(())                                    # a logger with every redaction layer switched off
bad_log.info("file.download", extra={"actor": "u-2", "session_ref": "s-1043", "src_ip": "203.0.113.9", "file_id": 17,
             "outcome": "ok", "reason": "owner", "status": 200, "path": f"/files/17?session={TOKEN}"})
good, broken = checks(lines), checks(lines + bad_out.getvalue().splitlines())
print(f"{'check':40}{'replay':>8}{'replay + one bad event':>26}")
for name in good:
    print(f"{name:40}{'pass' if good[name] else 'FAIL':>8}{'pass' if broken[name] else 'FAIL':>26}")
```

Output:

```text
check                                     replay    replay + one bad event
every event has the required fields         pass                      pass
every timestamp is UTC                      pass                      pass
one event, one line                         pass                      pass
no spelling of the canary token             pass                      FAIL
```

The replay passes all four. Add one event from a logger with redaction switched off, with the canary token in the URL, and the fourth check fails while the other three still pass. That is the point of keeping the canary test: it fails for the one thing the others do not see.

Step 3 prices the retention plan. The bytes per event come from step 1; the daily volumes and the days are the assumptions of the plan in section 8, and they are mine.

```python
# What each class of log costs to keep. Bytes per event are measured above; the daily volumes and the day counts are assumptions.
event_bytes = sum(len(line) + 1 for line in lines) / len(lines)
print(f"measured: {event_bytes:.0f} bytes per security event")
PLAN = [  # class, events a day (assumed), bytes per event, days online, days in cold storage
    ("security events",                 60_000, event_bytes, 90, 275),
    ("access log (path, address, status)", 200_000, 200,     30,   0),
    ("debug log",                            0, 0,            0,   0),     # off in production (ASVS 13.4.2)
]
print(f"{'class':38}{'MB a day':>9}{'online':>8}{'cold':>6}{'GB kept':>9}")
total = 0
for name, per_day, size, online, cold in PLAN:
    mb_day = per_day * size / 1e6
    kept = mb_day * (online + cold) / 1000
    total += kept
    print(f"{name:38}{mb_day:>9.1f}{online:>8}{cold:>6}{kept:>9.2f}")
print(f"total kept at any time: {total:.2f} GB")
omb = 60_000 * event_bytes / 1e9 * (365 + 548)            # 12 months online and 18 months cold, a federal minimum for its own log categories
print(f"security events kept 12 + 18 months (365 + 548 days): {omb:.2f} GB")
```

Output:

```text
measured: 199 bytes per security event
class                                  MB a day  online  cold  GB kept
security events                            11.9      90   275     4.35
access log (path, address, status)         40.0      30     0     1.20
debug log                                   0.0       0     0     0.00
total kept at any time: 5.55 GB
security events kept 12 + 18 months (365 + 548 days): 10.88 GB
```

At 60,000 security events a day and 199 bytes each, security events cost 11.9 MB a day, and keeping them for 365 days is 4.35 GB. The access log adds 1.20 GB. Keeping the security events for the federal minimum of 12 plus 18 months, which I take as 365 plus 548 days, would be 10.88 GB. Storage does not separate these plans. At these volumes the difference is exposure: the longer the data lives, the longer a leak in it stays useful.

Step 4 makes the log's edits visible, with the hash chain of section 9. Each entry's hash covers the entry and the hash before it, so changing or removing an entry breaks every hash after it. The program chains the 233 events of step 1, damages the chain four ways, and verifies each, with and without a head hash that was stored somewhere else.

```python
import hashlib

def entry_hash(previous, body):
    return hashlib.sha256((previous + body).encode()).hexdigest()

def build_chain(bodies):
    previous, chain = "0" * 64, []
    for body in bodies:
        previous = entry_hash(previous, body)
        chain.append((body, previous))
    return chain

def verify(chain, head=None):
    previous = "0" * 64
    for i, (body, digest) in enumerate(chain):
        if entry_hash(previous, body) != digest:
            return f"broken at {i}"
        previous = digest
    return "head differs" if head is not None and previous != head else "intact"

chain = build_chain(lines)
head = chain[-1][1]                                      # stored on another system, never beside the log
edited = list(chain); edited[100] = (edited[100][0].replace("not_owner", "owner"), edited[100][1])
cases = [("untouched", chain), ("entry 100 edited", edited), ("entry 50 deleted", chain[:50] + chain[51:]),
         ("last 10 entries cut", chain[:-10]), ("edited, then rechained", build_chain([b for b, _ in edited]))]
print(len(chain), "entries; the head hash is", len(head), "hex digits")
print(f"{'case':24}{'chain alone':>14}{'with stored head':>20}")
for label, c in cases:
    print(f"{label:24}{verify(c):>14}{verify(c, head):>20}")
```

Output:

```text
233 entries; the head hash is 64 hex digits
case                       chain alone    with stored head
untouched                       intact              intact
entry 100 edited         broken at 100       broken at 100
entry 50 deleted          broken at 50        broken at 50
last 10 entries cut             intact        head differs
edited, then rechained          intact        head differs
```

An edit or a deletion in the middle breaks the chain at the first changed entry, and the check names it. A cut from the end passes on its own, because a shorter chain is still a valid chain. And an attacker who can write the whole log can edit an entry and recompute every later hash, which also passes. Only the stored head catches those two. That is why ASVS 16.4.3 asks for logs on a logically separate system [ASVS5]: the chain gives you detection, and the separate system gives you something the attacker cannot rewrite to compare against.

## Limits and open questions

**Established.** The definitions and lists here are working agreement among the sources: what a log is, which events to record, which data to keep out, why unstructured text is risky, and that the log needs its own protection. The behavior of the code in sections 4 to 6 I ran.

**The evidence is thin.** OWASP's Top 10 says this category will always be underrepresented in its data, is incredibly difficult to test for, and has minimal representation in the CVE data, only 723 CVEs [Top10A09]. That suggests the weaknesses are common and hard to measure, and it is a reason to be careful with a quoted frequency. The sources I opened show no measurement that a particular logging practice reduces the cost of an incident.

**The standards are old or unfinished.** SP 800-92 is from September 2006. Its revision is a draft from October 2023 with the comment period closed, and the 2025 incident profile still cites the draft [NIST80092] [NIST80092r1] [NIST80061]. The draft asks whether retention guidance belongs in it, and the 2006 guide offers only example values with a note that there is no consensus, so the main US guide gives no settled number.

**Retention is a contest between duties.** A longer period helps forensics; a shorter one helps privacy and cost; a preservation hold overrides the default [NIST80092]. How the right to erasure applies to a log meant to be tamper-evident is something the sources I opened do not settle, and I will not guess.

**The dwell-time numbers are a vendor's.** The 2025 edition gives medians from one firm's 2024 investigations and says little about the long tail, whose buckets run to five years or more [MTrends25]. The 2026 edition, on 2025 investigations, reports a global median of 14 days, 122 days for espionage and North Korean IT worker cases, and calls 90-day retention insufficient for scoping intrusions [MTrends26]. I could open only its Executive Edition and blog post, which do not give the medians by who detected the intrusion, so section 8 keeps the 2025 breakdown. The numbers move from year to year.

**A hash chain proves less than it seems.** It detects edits and cuts only against a head hash that the attacker cannot rewrite, and the sources I opened describe the goal and not a standard design [SchneierKelsey]. **Correlation depends on instrumentation:** a trace id groups events, and parent ids order them, only where every service propagates and logs them.

**Redaction cannot be complete,** as section 4 showed, and **a structured format does not make fields safe for every reader** (section 6). **Detection is out of scope:** the ASVS chapter leaves alerting and correlation to operational systems [ASVS5], and the alert in the worked example is one rule on a count. Real detection needs tuning, and OWASP lists too many false alerts as a failure of its own [Top10A09].

**Not measured:** the performance cost of logging, other languages, and cloud services whose log sources you do not control. The volumes in the worked example are assumptions.

## In practice

**In a design review**, ask for the log inventory of ASVS 16.1.1. If nobody can fill it in, that is the first finding.

**In a code review**, search for four things. Any call that logs a whole object, request, headers or an exception with its arguments. Any f-string or `+` that builds a log message. Any `reveal(` or equivalent that unwraps a secret. Any new field added to a security event, and for each one ask whether it could ever hold a secret or a personal identifier.

**In your logging configuration**, check that the format is structured, that the formatter or handler does the redaction (not a logger filter that descendants bypass), that debug is off in production, that the writer role can only append, and that the logs leave the host.

**In your tests**, keep a canary test. Plant a throwaway secret, run a request through the whole stack, and search every log, trace and error report for its several spellings. Run a hostile-input corpus through the log and assert one event per line. Count how often logging itself fails.

**In operations**, alert on silence as well as on events. Write down who may place a preservation hold. Review retention when a new data type, law or contract appears.

A configuration sketch for the events your detection depends on, kept beside the code so that a change to it is reviewed:

```yaml
# logging inventory (ASVS 16.1.1), one row per class
security_events:
  events: [auth.login, session.*, file.upload, file.download, share.*, link.use, worker.fail, config.change]
  format: json, one line per event, UTC
  store: separate log service, append-only writer role
  readers: security on-call only; reads are logged
  online_days: 90
  cold_days: 275
  never_logged: [password, session token, authorization header, share-link tag, file name, file contents]
```

Common mistakes: logging the whole request "just this once" and leaving it in; adding a redaction regex and calling the problem solved; logging `status` and not `reason`, so all denials look alike; keeping whatever retention the logging vendor defaults to; and giving everyone read access to production logs without a record of who read what.

## Explain it back

<details><summary>Explain why Parcel logs "reason: not_owner" although the user is told "404 not found".</summary>

A good explanation covers:
- The client and the investigator are different audiences. The client must not learn which ids exist; the investigator must tell probing from a typo.
- The rule that found the enumeration counts `not_owner` denials per actor per minute. With only the status, 188 identical 404 answers say nothing.
- The log is the one place where the real decision is kept, so it must be protected as an asset.

</details>

<details><summary>Explain why a redaction filter is a backstop and not a control.</summary>

A good explanation covers:
- Each layer (key, known value, pattern) sees one kind of leak; the table shows each missing routes the others catch.
- One route, the base64 copy, was missed by all three. No list of the forms a secret can take is complete.
- A canary that looked for the raw secret reported zero leaks; five spellings found one.
- The real controls: do not hand secrets to the logger, and make them hard to print.

</details>

<details><summary>Explain log injection to a colleague who writes only JSON logs and thinks they are immune.</summary>

A good explanation covers:
- What it is: a requester-chosen field that makes a reader see extra or altered entries (CWE-117, log forging).
- Why JSON helps: control characters must be escaped, so one event is one line.
- What it does not cover: a viewer that renders HTML, a spreadsheet export, a terminal. Encode for where the data lands.
- Truncate long values, and count lines the way your reader does.

</details>

<details><summary>Explain how you would choose a retention period for Parcel's security events.</summary>

A good explanation covers:
- The sources give a method, not a number: a floor and a ceiling.
- Floor: legal or contractual minimums, plus time to detect and investigate (a vendor's medians are inputs, with caveats).
- Ceiling: privacy duties and the risk of holding sensitive data.
- Separate classes, online and cold tiers, a preservation hold, and the choice written in the inventory.

</details>

## Interview questions

<details><summary>1. What should never appear in an application log, and what do you write instead?</summary>

**Model answer.** Credentials and anything that works as one: passwords, session tokens, API keys, authorization headers, connection strings, signing keys. Also sensitive personal data and anything I have no legal basis to record. I write a reference instead: a user id, a session record id, a file id, a key name and version. Debug dumps of whole requests are off in production. Log the reference, never the thing.

**Common weak answer.** "Don't log passwords." It stops short. Session tokens, share links in URLs and authorization headers leak more often than passwords.

**Follow-up: Why not log a hash of the session token?** OWASP suggests a salted hash for correlation, and it works. A server-assigned record id gives the same correlation without deriving anything from the secret.

</details>

<details><summary>2. A developer logs full request headers "for debugging." What is the risk and the fix?</summary>

**Model answer.** The headers hold the Authorization header and cookies, so every reader of the log gets working credentials (CWE-532). Short term: remove the field and rotate credentials logged in the window. Then log only chosen header fields, add redaction by key and by value as a backstop, and add a canary test that fails the build if a planted secret reaches the logs.

**Common weak answer.** "Add a regex to strip tokens." A pattern catches only the shapes someone thought of and does nothing about credentials already stored.

**Follow-up: Why rotate?** Logs are copied to central services, backups and screens. You cannot know who has a copy, so the credential must stop working.

</details>

<details><summary>3. What is log injection and how do you prevent it?</summary>

**Model answer.** A requester-chosen value written to a log adds or alters entries, such as a user name containing a line break and a fake "login ok" line (CWE-117). Prevent it with structured events, one JSON object per line, so control characters are escaped; constant event names with variable data in fields; a size limit; and encoding for any viewer that renders the data.

**Common weak answer.** "Strip newlines from input." It misses carriage returns, the Unicode line separators, terminal escapes and other formats, and it treats the symptom instead of encoding for the format.

**Follow-up: Does parameterized logging prevent it?** Not by itself, says OWASP. A structured encoder that escapes values is the control.

</details>

<details><summary>4. How long should you keep security logs?</summary>

**Model answer.** The standards give no universal number. I start from any legal or contractual minimum, then from how long it takes to notice and investigate an intrusion, using my own detection data and, for scale, a vendor's public medians (14 days overall in its 2026 report, 26 when an outside party notified in 2025) with the warning that some intrusions run for a year or more. NIST's 2006 example values (1 to 2 weeks up to 3 to 12 months by system impact) are a starting point, not a rule. That is the floor. The ceiling is privacy. Then I split by class, use online and cold tiers, add a preservation hold, and write the periods in the logging inventory.

**Common weak answer.** "90 days," or "as long as possible." Both are habits: the first is the period a vendor report calls insufficient for scoping some intrusions, and the second keeps risk for no reason.

**Follow-up: What do the federal numbers tell you?** US agencies must keep most required categories at least 12 months online and 18 cold. That is a minimum for them, not a rule for other systems.

</details>

<details><summary>5. How do you know that your redaction works?</summary>

**Model answer.** By testing it against what it cannot see. I plant a throwaway canary secret in the test environment, run the real flows, and search every output, logs, traces and error reports, for the secret and its common re-encodings: base64, URL encoding, hex. I run it for each redaction layer separately so I know what each layer catches. I treat a green canary as evidence only if I have seen it fail on a known leak.

**Common weak answer.** "We have a unit test for the regex." It tests the regex against the examples its author thought of, which is the same blind spot as the regex itself.

**Follow-up: What catches the leaks that redaction misses?** Design: do not give the logger secrets at all. Wrap secrets in a type that refuses to be printed, so that a mistake fails loudly in development.

</details>

<details><summary>6. An attacker with a foothold on the API host wants to hide. What can they do to the logs, and what limits it?</summary>

**Model answer.** If logs are only local files, they can edit or delete entries, stop the logger, or flood the disk. The limits are structural: ship events at once to a logically separate system that the application cannot rewrite (ASVS 16.4.3), give the application's writer role append-only rights, keep tamper-detection hashes with the latest hash stored elsewhere, and alert when logging stops. Events sent before the compromise are still intact.

**Common weak answer.** "Sign each log line." A key stored on the compromised host signs whatever the attacker writes, and a signature does not stop deletion, so a signature alone does not protect the evidence.

**Follow-up: What is the limit of these controls?** An attacker who controls the host can stop new events being truthful from that point on. The controls protect what was already sent and make silence visible.

</details>

## Check yourself

<details><summary>Parcel shows a 404 for a file the user does not own and for one that does not exist. What does the log record, and why?</summary>The true decision: `reason` is `not_owner` or `not_found`. The client must not learn which ids exist, but an investigator needs to tell probing from a typo, and a rule that counts `not_owner` denials per actor depends on the difference.</details>

<details><summary>Three redaction layers are on and a canary for the raw token finds nothing. Why can a leak remain?</summary>A secret can be re-encoded, for example as base64, before it is logged, and the layers know only key names, registered raw values and a few patterns. In the worked run the raw-only canary reported 0 of 5 leaking routes and the five-spelling canary reported 1.</details>

<details><summary>Why does a JSON log stop line-break forging, and what does it not stop?</summary>JSON requires control characters in a string to be escaped, so each event stays on one line. It does not make values safe for an HTML viewer, a spreadsheet or a terminal, which need their own encoding.</details>

<details><summary>What are the two ends of the method for choosing a retention period?</summary>The floor is legal or contractual minimums plus the time to detect and investigate an intrusion. The ceiling is privacy duties and the risk of holding sensitive data. The sources give the method, not a number.</details>

<details><summary>Which fields let you reconstruct an incident, and which question does each answer?</summary>Who: actor, session reference, source address. What: event name and object id. Allowed, and why: outcome and reason. When and in what order: UTC time and request id. The same fields on every event let you follow one actor, session or address.</details>

## References
