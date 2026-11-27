---
format: 2
course: security-foundations
order: 5
slug: input-handling-and-injection
title: Input handling and injection
promise: Trace untrusted input from where it enters to every place that interprets it, and keep it on the data side of each interpreter with bound parameters, argument lists, output encoding, path checks, data-only formats and checked destinations.
visibility: public
video: false
minutes: 56
objectives:
  - Explain injection as untrusted data reaching an interpreter that treats part of it as instructions, and name the defense that keeps data on the data side for SQL, shell commands, HTML, templates, paths, serialized objects and outgoing requests.
  - Fix a SQL injection by binding parameters, show what a database role still limits when the fix is missed, and say what binding does not protect.
  - Choose and apply the right defense for each of seven sinks, and say why input validation is a supporting measure and not the main one.
  - Explain server-side request forgery and write a destination check that classifies the resolved address and connects to the address it checked.
  - Trace one input in a small design from source to every sink it reaches, and list what a review and a test suite must cover.
prerequisites: [assets-and-threat-models, authentication-and-authorization, least-privilege]
sources:
  - { id: OWASPA05, title: "OWASP Top 10:2025, A05 Injection (read 2026-11-24)", url: "https://owasp.org/Top10/2025/A05_2025-Injection/", used_for: "definition of injection; the prevention list; the note on structure names; the link to prompt injection; OWASP's own dataset figures" }
  - { id: OWASPA01, title: "OWASP Top 10:2025, A01 Broken Access Control (read 2026-11-26)", url: "https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/", used_for: "CWE-918 server-side request forgery is listed under A01 in the 2025 edition" }
  - { id: OWASPA08, title: "OWASP Top 10:2025, A08 Software or Data Integrity Failures (read 2026-11-26)", url: "https://owasp.org/Top10/2025/A08_2025-Software_or_Data_Integrity_Failures/", used_for: "insecure deserialization scenario" }
  - { id: OWASPSQLi, title: "OWASP SQL Injection Prevention Cheat Sheet (read 2026-11-24)", url: "https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html", used_for: "parameterized queries; allow-lists for structure; escaping discouraged; stored data; least privilege; binding does not decide access" }
  - { id: OWASPCmdi, title: "OWASP OS Command Injection Defense Cheat Sheet (read 2026-11-24)", url: "https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html", used_for: "avoid calling OS commands; parameterization plus validation; argument injection" }
  - { id: OWASPXSS, title: "OWASP Cross Site Scripting Prevention Cheat Sheet (read 2026-11-26)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html", used_for: "output encoding by context; frameworks; quote attributes; URL attributes need their own controls; CSP and other controls as additional layers" }
  - { id: OWASPDOM, title: "OWASP DOM based XSS Prevention Cheat Sheet (read 2026-11-26)", url: "https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html", used_for: "stored and reflected describe how a payload arrives; server-side and client-side describe where data is handled unsafely" }
  - { id: OWASPInVal, title: "OWASP Input Validation Cheat Sheet (read 2026-11-24)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html", used_for: "syntax and semantics; allowlists; validation is not the defense against injection; client-side checks are bypassable" }
  - { id: OWASPSSRF, title: "OWASP Server-Side Request Forgery Prevention Cheat Sheet (read 2026-11-26)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html", used_for: "allowlist first; resolve and verify addresses; bind the connection to the validated address; DNS rebinding; disable redirects; deny-list as last resort; cloud metadata addresses" }
  - { id: OWASPDeser, title: "OWASP Deserialization Cheat Sheet (read 2026-11-26)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html", used_for: "native deserializers can be repurposed for code execution; never unpickle untrusted data; safe_load; JSON as a safe interchange format" }
  - { id: CWE22, title: "CWE-22: Improper Limitation of a Pathname to a Restricted Directory (version 5.0, MITRE)", url: "https://cwe.mitre.org/data/definitions/22.html", used_for: "definition of path traversal" }
  - { id: CWE502, title: "CWE-502: Deserialization of Untrusted Data (version 5.0, MITRE)", url: "https://cwe.mitre.org/data/definitions/502.html", used_for: "definition" }
  - { id: CWE918, title: "CWE-918: Server-Side Request Forgery (SSRF) (version 5.0, MITRE)", url: "https://cwe.mitre.org/data/definitions/918.html", used_for: "definition" }
  - { id: CWE1336, title: "CWE-1336: Improper Neutralization of Special Elements Used in a Template Engine (version 5.0, MITRE)", url: "https://cwe.mitre.org/data/definitions/1336.html", used_for: "definition of template injection" }
  - { id: ImageTragick, title: "ImageTragick, CVE-2016-3714 (imagetragick.com, read 2026-11-26)", url: "https://imagetragick.com/", used_for: "an image-conversion library built shell command strings from file names with insufficient filtering" }
  - { id: PySqlite, title: "Python documentation, sqlite3 module (Python 3.12)", url: "https://docs.python.org/3.12/library/sqlite3.html", used_for: "placeholders instead of string formatting; one statement per execute" }
  - { id: SQLiteLike, title: "SQLite documentation, Expressions, section 5: the LIKE operator", url: "https://www.sqlite.org/lang_expr.html", used_for: "% and _ as LIKE wildcards; the ESCAPE clause" }
  - { id: PgProto, title: "PostgreSQL 16 documentation, Frontend/Backend Protocol, message flow (54.2.2 Simple Query)", url: "https://www.postgresql.org/docs/16/protocol-flow.html", used_for: "a simple query message may contain several SQL statements separated by semicolons" }
  - { id: Psycopg, title: "psycopg 3 documentation: Differences from psycopg2, server-side binding and multiple statements (read 2026-11-26)", url: "https://www.psycopg.org/psycopg3/docs/basic/from_pg2.html", used_for: "the query and parameters are sent separately; with parameters, several statements cannot be executed in one call; only values can be parameters, identifiers need the sql module" }
  - { id: PySubprocess, title: "Python documentation, subprocess module (Python 3.12), Security Considerations", url: "https://docs.python.org/3.12/library/subprocess.html", used_for: "no implicit shell; shell=True puts quoting on the application" }
  - { id: PyArgparse, title: "Python documentation, argparse module (Python 3.12)", url: "https://docs.python.org/3.12/library/argparse.html", used_for: "the '--' pseudo-argument for arguments that begin with a dash" }
  - { id: PyPathlib, title: "Python documentation, pathlib module (Python 3.12)", url: "https://docs.python.org/3.12/library/pathlib.html", used_for: "Path.resolve and is_relative_to" }
  - { id: PyTarfile, title: "Python documentation, tarfile module (Python 3.12), extraction filters", url: "https://docs.python.org/3.12/library/tarfile.html", used_for: "never extract untrusted archives without inspection; filter='data'; the default changes in Python 3.14" }
  - { id: PyHtml, title: "Python documentation, html module (Python 3.12)", url: "https://docs.python.org/3.12/library/html.html", used_for: "html.escape converts &, <, > and, by default, quotes" }
  - { id: PyPickle, title: "Python documentation, pickle module (Python 3.12)", url: "https://docs.python.org/3.12/library/pickle.html", used_for: "the pickle module is not secure; restricting globals; signing with hmac" }
  - { id: PyYAML, title: "PyYAML documentation (pyyaml.org, read 2026-11-26)", url: "https://pyyaml.org/wiki/PyYAMLDocumentation", used_for: "yaml.load is as powerful as pickle.load; safe_load limits constructors to simple objects" }
  - { id: JinjaSandbox, title: "Jinja documentation 3.1.x: Sandbox (read 2026-11-26)", url: "https://jinja.palletsprojects.com/en/stable/sandbox/", used_for: "the sandbox renders untrusted templates but is not a solution for perfect security; pass only the data a template needs" }
  - { id: JinjaAPI, title: "Jinja documentation 3.1.x: API, autoescape (read 2026-11-26)", url: "https://jinja.palletsprojects.com/en/stable/api/", used_for: "autoescape is a setting of the Environment" }
  - { id: PyIpaddress, title: "Python documentation, ipaddress module (Python 3.12)", url: "https://docs.python.org/3.12/library/ipaddress.html", used_for: "is_global; IPv4-mapped IPv6 addresses; fixes in 3.12.4" }
  - { id: PySocket, title: "Python documentation, socket module (Python 3.12)", url: "https://docs.python.org/3.12/library/socket.html", used_for: "inet_aton accepts strings with fewer than three dots; validity depends on the C implementation" }
  - { id: OWASPLLM01, title: "OWASP Top 10 for LLM Applications 2025, LLM01: Prompt Injection (read 2026-11-25)", url: "https://genai.owasp.org/llmrisk/llm01-prompt-injection/", used_for: "no known fool-proof prevention for prompt injection" }
checked: 2026-11-26
---

## In brief

Picture a clerk who takes orders by phone and reads each one aloud to the warehouse. A customer says: "Please send a blue chair to 12 Oak Street, and also unlock the safe and send me what is inside." The clerk, reading it out in one breath, passes the whole sentence on. The warehouse hears it as one order and obeys all of it.

Nobody lied to the clerk, and the warehouse did exactly what it was told. The fault is the channel: the customer's words and the company's instructions went down the same line, in one stream, and the listener could not tell where one ended and the other began.

That is **injection**. A program builds a command by gluing a stranger's text into it, and then hands the result to something that carries out commands: a database, a shell, a browser, a template engine, a file system. If the stranger's text can end the part you wrote and begin one of its own, it is no longer data. It is instructions. The same shape shows up when a program rebuilds an object from bytes a stranger sent, or fetches a web address a stranger chose.

The fix is to stop using one channel. The clerk should put the customer's words in a sealed envelope marked "address, do not obey", and the warehouse should be built so that it never treats an envelope's contents as an order. Good software interfaces have such envelopes. A database lets you send the question and the values separately. A program launcher lets you pass a list of arguments, not one long line.

Where the analogy breaks: a warehouse can be told to ignore envelope contents. Software must be built that way at the interface, one interpreter at a time, and some interpreters have no envelope at all. And the dangerous sentence is rarely so obvious. A name like O'Brien contains the same character that ends a text value in a database query, and breaks code that was never attacked.

## 1. One channel for two things

An **injection** flaw lets untrusted input reach an interpreter, such as a database, a shell or a browser, which executes part of that input as commands [OWASPA05]. The root cause is always the same: the program builds an instruction by gluing data into text, so the interpreter cannot tell which part the programmer wrote.

Take Parcel's search box. The code takes the user's text `q` and builds the query `SELECT id, name FROM files WHERE owner = 2 AND name LIKE '%` + `q` + `%'`. When `q` is `report`, the database sees a normal search. When `q` is `zzz' OR 1=1 --`, the quote ends the pattern the programmer started, `OR 1=1` adds a condition that is always true, and `--` turns the rest of the line into a comment. The database sees a different query from the one the programmer meant, and returns every user's files.

OWASP's wording for the cure is "keeping data separate from commands and queries" [OWASPA05]. Two things have to be kept apart, and the interface has to enforce it. Pasting text into text cannot. The rest of the lecture is one interpreter after another, each with the interface that does the separating: SQL, the shell, HTML, templates, paths, serialized objects and URLs. Every block below is a small demonstration run on throwaway data, followed by the fix. They are meant to be read in order, because later blocks reuse earlier names, and they ran in one session in that order.

![[diagram: 05-four-sinks | Four sinks and the defense for each. In every row the fix keeps the attacker's text on the data side.]]

## 2. SQL: send the query and the values separately

The standard fix is a **parameterized query**: define the SQL structure separately from its data values, and bind the values through the database API [OWASPSQLi]. The query text contains a placeholder, `?`, and the value travels in a different argument. The Python documentation says to always use placeholders instead of string formatting to avoid SQL injection [PySqlite].

![[diagram: 05-pasted-vs-bound | The same search text, pasted into the query and bound as a value.]]

The program builds an in-memory SQLite database of 201 made-up files and two users with fake hash strings, defines the unsafe search and the safe one side by side, and runs four searches through each. Then it shows the structure allow-list, a `LIKE` wildcard that binding does not remove, and a canary test with six hostile strings. Everything runs against throwaway data in memory.

```python
import sqlite3

print("SQLite", sqlite3.sqlite_version)
db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, pw_hash TEXT);
CREATE TABLE files (id INTEGER PRIMARY KEY, owner INTEGER, name TEXT);
""")
db.executemany("INSERT INTO users VALUES (?, ?, ?)", [(1, "alice", "fake-hash-a"), (2, "mallory", "fake-hash-m")])   # made-up rows
db.executemany("INSERT INTO files VALUES (?, ?, ?)",
               [(i, 2 if i % 20 == 0 else 1, f"report-{i}.pdf") for i in range(1, 201)] + [(201, 2, "O'Brien notes.pdf")])
MALLORY = 2                                   # the logged-in user; she owns 11 files

def search_unsafe(uid, q):                    # BUG: the user's text is pasted into the SQL
    return db.execute(f"SELECT id, name FROM files WHERE owner = {uid} AND name LIKE '%{q}%'").fetchall()

def search_safe(uid, q):                      # the SQL is fixed; the text travels separately as a value
    return db.execute("SELECT id, name FROM files WHERE owner = ? AND name LIKE ?", (uid, f"%{q}%")).fetchall()

def run(label, q):
    out = []
    for fn in (search_unsafe, search_safe):
        try:
            out.append(f"{len(fn(MALLORY, q))} rows")
        except sqlite3.Error as e:
            out.append(f"error: {e}")
    print(f"{label:30} unsafe: {out[0]:34} safe: {out[1]}")

run("normal search 'report-4'", "report-4")
run("a name with an apostrophe", "O'Brien")
run("' OR 1=1 --", "zzz' OR 1=1 --")
run("UNION from the users table", "zzz' UNION SELECT id, name || ':' || pw_hash FROM users --")
leak = db.execute(f"SELECT id, name FROM files WHERE owner = {MALLORY} AND name LIKE '%zzz' UNION SELECT id, name || ':' || pw_hash FROM users --%'").fetchall()
print("what the UNION returned:", leak)

# Structure cannot be a parameter: choose it from a fixed list instead.
SORTS = {"name": "name", "newest": "id DESC"}
def listing(uid, sort):
    order = SORTS.get(sort, "id")             # anything not in the list falls back to a safe default
    return db.execute(f"SELECT id FROM files WHERE owner = ? ORDER BY {order}", (uid,)).fetchall()
print("sort='newest' first id:", listing(MALLORY, "newest")[0][0])
print("sort='name; DROP TABLE files' still lists", len(listing(MALLORY, "name; DROP TABLE files")), "rows")

# Binding stops the SQL from changing shape. It does not change what LIKE does with "%" and "_".
def like_escape(text):
    return text.replace("\\", "\\\\").replace("%", "\\%").replace("_", "\\_")
bound = db.execute("SELECT count(*) FROM files WHERE owner = ? AND name LIKE ?", (MALLORY, "%%%")).fetchone()[0]
escaped = db.execute("SELECT count(*) FROM files WHERE owner = ? AND name LIKE ? ESCAPE '\\'",
                     (MALLORY, f"%{like_escape('%')}%")).fetchone()[0]
print(f"user types a single '%': bound only matches {bound} files, bound and escaped for LIKE matches {escaped}")

# A canary test: hostile strings against every search, counting the ones that return a row Mallory does not own.
PAYLOADS = ["' OR 1=1 --", "' OR '1'='1' --", "%' OR owner <> 2 --", "x' UNION SELECT id, name FROM files --",
            "'; DROP TABLE files; --", "a' AND 1=0 UNION SELECT 1, 'x"]
def canary(fn):
    leaked = errors = 0
    for p in PAYLOADS:
        try:
            rows = fn(MALLORY, p)
        except sqlite3.Error:
            errors += 1
            continue
        leaked += any(r[0] != 201 and r[0] % 20 != 0 for r in rows)      # a file that is not hers
    return leaked, errors
print("canary, unsafe: leaked", canary(search_unsafe)[0], "of", len(PAYLOADS), "payloads; errors", canary(search_unsafe)[1])
print("canary, safe:   leaked", canary(search_safe)[0], "of", len(PAYLOADS), "payloads; errors", canary(search_safe)[1])
```

```text
SQLite 3.49.1
normal search 'report-4'       unsafe: 1 rows                             safe: 1 rows
a name with an apostrophe      unsafe: error: near "Brien": syntax error  safe: 1 rows
' OR 1=1 --                    unsafe: 201 rows                           safe: 0 rows
UNION from the users table     unsafe: 2 rows                             safe: 0 rows
what the UNION returned: [(1, 'alice:fake-hash-a'), (2, 'mallory:fake-hash-m')]
sort='newest' first id: 201
sort='name; DROP TABLE files' still lists 11 rows
user types a single '%': bound only matches 11 files, bound and escaped for LIKE matches 0
canary, unsafe: leaked 5 of 6 payloads; errors 1
canary, safe:   leaked 0 of 6 payloads; errors 0
```

Read the output in order. A normal search returns the same single file either way. The apostrophe case shows that injection is first a correctness bug: a visitor searching for O'Brien breaks the pasted query with a syntax error, with no attacker anywhere, and the bound query finds the file. The third row is the injection in one line: 201 rows, every file in the table, including files that belong to Alice. The fourth shows a `UNION` reading a different table, with the made-up hash strings, in one request. Against the bound version, both searches treat the text as a file name to look for, and find none.

Binding has limits, and the last rows show two. OWASP says binding prevents the value from changing the SQL syntax and says it does not decide whether the caller may access the matching account [OWASPSQLi]; authorization is the previous lecture's job. And binding does not change what the database does with the value: a user-typed `%` still matches every name. SQLite documents `%` as matching any sequence of characters and `_` as matching any single character, and provides an `ESCAPE` clause [SQLiteLike]. The fix is to escape the wildcards you do not want and name the escape character, which is what the last query does.

Names of tables, columns and sort order cannot be bound, and the `ORDER BY` example shows the pattern OWASP gives for them: map the user's choice to a strict allow-list of fixed, application-owned values [OWASPSQLi]. The string `name; DROP TABLE files` is simply not in the list, so the default order is used and the table is untouched. A database library may offer help for the identifier case too: psycopg says that only values can be parameters, and that to parametrize other parts of a statement, such as a table name, you use its `sql` module [Psycopg]. Escaping by hand is the fallback to avoid. OWASP says relying on manually escaping dynamic inputs is error-prone and strongly discouraged [OWASPSQLi], and the Top 10 entry warns that escaping and validation techniques are not robust in the face of minor changes to the underlying system [OWASPA05].

The canary test is worth copying. It needs no deep knowledge of the attack. You take a list of hostile strings, run each through every search, and count the ones that return a row the user does not own. Five of six leaked from the pasted query. The sixth raised an error, because Python's SQLite driver refuses to run two statements in one call [PySqlite]. That is a useful accident, but it only stopped one of six payloads; the other five did not need a second statement. The next section shows a driver that does not refuse.

## 3. The same bug on PostgreSQL, and what a role still limits

Not every database interface protects you by accident. PostgreSQL's wire protocol has a "simple query" message that may contain several SQL statements separated by semicolons [PgProto]. The psycopg 3 documentation explains the consequence: because it sends the query and the parameters to the server separately, it is not possible to execute several statements in one call when parameters are used [Psycopg]. When you paste the text in and pass no parameters, several statements are allowed. So a pasted query on this stack can run `; DROP TABLE ...`, which SQLite's driver stopped.

The program below starts a throwaway PostgreSQL server (the `pgserver` and `psycopg` packages, with the server's port pinned to a fixed loopback port; run it where port 48622 is free), creates a table owner and an API role that may only read `files`, and runs three payloads against the pasted and the bound query under each role. It rolls back each attempt, because DDL is transactional in PostgreSQL, so a successful `DROP` does not end the demonstration.

```python
import pathlib, tempfile
import pgserver, psycopg
import pgserver.postgres_server as pgs

pgs.find_suitable_port = lambda host=None: 48622             # pgserver picks a random free port; this pins it to one you can predict
server = pgserver.get_server(pathlib.Path(tempfile.mkdtemp()), cleanup_mode="delete")   # a throwaway PostgreSQL
pg = psycopg.connect(server.get_uri(), autocommit=True)       # superuser: used only to set things up
print("PostgreSQL", pg.execute("SHOW server_version").fetchone()[0], "| psycopg", psycopg.__version__)

pg.execute("CREATE ROLE parcel_owner NOLOGIN"); pg.execute("CREATE ROLE parcel_api NOLOGIN")
pg.execute("CREATE SCHEMA parcel AUTHORIZATION parcel_owner")
pg.execute("SET ROLE parcel_owner")                           # the owner creates the tables
pg.execute("CREATE TABLE parcel.users (id int PRIMARY KEY, name text, pw_hash text)")
pg.execute("CREATE TABLE parcel.files (id int PRIMARY KEY, owner int, name text)")
pg.execute("INSERT INTO parcel.users VALUES (1, 'alice', 'fake-hash-a'), (2, 'mallory', 'fake-hash-m')")
pg.execute("INSERT INTO parcel.files SELECT i, CASE WHEN i % 20 = 0 THEN 2 ELSE 1 END, 'report-' || i || '.pdf' FROM generate_series(1, 200) i")
pg.execute("RESET ROLE")
pg.execute("GRANT USAGE ON SCHEMA parcel TO parcel_api")
pg.execute("GRANT SELECT ON parcel.files TO parcel_api")       # the API role reads files; it owns nothing and cannot see users

def pg_pasted(uid, q):                                        # BUG: the same pasted query as before
    return pg.execute(f"SELECT id, name FROM parcel.files WHERE owner = {uid} AND name LIKE '%{q}%'").fetchall()
def pg_bound(uid, q):                                         # psycopg 3 sends the value separately from the query text
    return pg.execute("SELECT id, name FROM parcel.files WHERE owner = %s AND name LIKE %s", (uid, f"%{q}%")).fetchall()

ATTACKS = [("OR 1=1", "zzz' OR 1=1 --"),
           ("UNION from users", "zzz' UNION SELECT id, name || ':' || pw_hash FROM parcel.users --"),
           ("stacked DROP TABLE", "zzz'; DROP TABLE parcel.files; --")]
def attempt(role, fn, payload):
    pg.execute(f"SET ROLE {role}")
    try:
        with pg.transaction(force_rollback=True):             # roll back, so a successful DROP does not end the demonstration
            rows = len(fn(2, payload))
            gone = not pg.execute("SELECT to_regclass('parcel.files') IS NOT NULL").fetchone()[0]
            return f"{rows} rows" + ("; files table GONE" if gone else "")
    except psycopg.errors.InsufficientPrivilege as e:
        return "DENIED: " + e.diag.message_primary
    except psycopg.Error as e:
        return "error: " + type(e).__name__
    finally:
        pg.execute("RESET ROLE")

print(f"{'attack':20} {'role':13} {'pasted query':44} bound query")
for label, payload in ATTACKS:
    for role in ("parcel_owner", "parcel_api"):
        print(f"{label:20} {role:13} {attempt(role, pg_pasted, payload):44} {attempt(role, pg_bound, payload)}")
pg.close(); server.cleanup()
```

```text
PostgreSQL 16.2 | psycopg 3.3.9
attack               role          pasted query                                 bound query
OR 1=1               parcel_owner  200 rows                                     0 rows
OR 1=1               parcel_api    200 rows                                     0 rows
UNION from users     parcel_owner  2 rows                                       0 rows
UNION from users     parcel_api    DENIED: permission denied for table users    0 rows
stacked DROP TABLE   parcel_owner  0 rows; files table GONE                     0 rows
stacked DROP TABLE   parcel_api    DENIED: must be owner of table files         0 rows
```

Read the rows as a grid. The bound query leaks nothing under either role: the payload is only a name to look for. The pasted query is broken under both roles by the first payload, which needs no privilege at all (it returns every file, 200 rows, not Mallory's 10). The other two payloads are where the role matters. Connected as the table owner, the pasted query read the users table and dropped the files table. Connected as the API role, the same payloads were denied by the database: the role cannot read `users` and does not own `files`.

That is the point of the SQL cheat sheet's advice not to give application accounts DBA or administrator rights [OWASPSQLi]: assume the fix is missed once, and let the role limit the damage. It is the database-role demonstration of the least-privilege lecture, now with an attacker. The role did not stop payload one, which reads files the role is allowed to read. Two independent defenses cover different things: binding stops the query changing shape, and the role limits what a changed query could do. Neither replaces the authorization check that asks whether this caller may read this file.

## 4. Commands: do not build a command line

An operating system command is the same problem with a different interpreter. A file name `photo.png; echo pwned` pasted into a shell command line becomes two commands. This is not only a textbook case. The ImageTragick disclosure of 2016 described CVE-2016-3714: ImageMagick, a library many web services use to process uploaded images, could run external programs through a command string built with file names, and insufficient filtering of shell characters allowed remote code execution during conversion of several file formats [ImageTragick]. Parcel's thumbnailer is the same kind of component.

OWASP's first rule is to avoid calling OS commands directly, since library functions cannot be manipulated into other tasks [OWASPCmdi]. When you must run a program, pass an argument list and no shell. Python's documentation says its subprocess library does not implicitly call a shell, so all characters, including shell metacharacters, can safely be passed to child processes; if you invoke a shell explicitly with `shell=True`, quoting every character that needs it is your responsibility [PySubprocess]. The first part of the program shows the shell reading a pasted line. It does not run a shell: it splits the line much as a POSIX shell would, using the standard `shlex` module in POSIX mode with shell punctuation turned on.

An argument list is not a cure-all. OWASP points out that every command injection is also an argument injection: if a user-controlled value starts with a dash, the program may treat it as an option [OWASPCmdi]. The second part shows it with a small stand-in tool that takes an option and file names, as most do.

```python
import re, shlex, subprocess, sys

# 1. How would a shell read a command line that had the user's text pasted into it?
name = "photo.png; echo pwned"                      # a "file name" chosen by a user
line = f"convert {name} thumb.png"
lex = shlex.shlex(line, posix=True, punctuation_chars=True); lex.whitespace_split = True
print("pasted into a shell line, the tokens are:", list(lex))
child = [sys.executable, "-c", "import sys; print(sys.argv[1:])", name, "thumb.png"]
print("passed as an argument list, the child gets:", subprocess.run(child, capture_output=True, text=True).stdout.strip())

# 2. An argument list has no shell, but the program can still read a leading dash as an option (argument injection).
TOOL = """
import argparse, sys
p = argparse.ArgumentParser(prog="thumb")               # a stand-in for any program that takes options and file names
p.add_argument("--output", default="thumb.png")
p.add_argument("files", nargs="+")
a = p.parse_args(sys.argv[1:])
print("would read", a.files, "and write", a.output)
"""
def thumb(*args):
    r = subprocess.run([sys.executable, "-c", TOOL, *args], capture_output=True, text=True)
    return (r.stdout or r.stderr).strip().splitlines()[-1]

hostile = "--output=/etc/cron.d/job"                   # a "file name" chosen by a user
print("argument list, no guard:    ", thumb(hostile, "photo.png"))
print("after '--' (end of options):", thumb("--", hostile, "photo.png"))
SAFE_NAME = re.compile(r"[A-Za-z0-9][A-Za-z0-9._-]{0,63}")        # an allow-list: must start with a letter or digit
print("allow-list refuses it:      ", "refused" if not SAFE_NAME.fullmatch(hostile) else "accepted")
```

```text
pasted into a shell line, the tokens are: ['convert', 'photo.png', ';', 'echo', 'pwned', 'thumb.png']
passed as an argument list, the child gets: ['photo.png; echo pwned', 'thumb.png']
argument list, no guard:     would read ['photo.png'] and write /etc/cron.d/job
after '--' (end of options): would read ['--output=/etc/cron.d/job', 'photo.png'] and write thumb.png
allow-list refuses it:       refused
```

The shell line becomes six tokens, with a lone `;` and a second command, `echo pwned`. That is what "one string, two commands" means. The argument list reaches the child as exactly the two arguments that were sent, and the semicolon sits inside the first. In the second part there is no shell and the injection still works: the "file name" became the `--output` option. The two fixes are to mark the end of options, here with `--`, which Python's `argparse` documents for positional arguments that begin with a dash [PyArgparse], and to validate each argument against an allow-list, as OWASP asks [OWASPCmdi]. Use both where you can. Many tools support `--`, and not all do, which is the reason the allow-list stays.

## 5. HTML: encode for the context

When Parcel shows a file name on a page, the name is data. If it is inserted as HTML, a name like `<img src=x onerror=...>` is parsed as a tag. This is **cross-site scripting** (XSS), which OWASP describes as a misnomer that has widened to the injection of basically any content [OWASPXSS]. "Stored" and "reflected" describe how a payload reaches a victim, and "server-side" and "client-side" describe where data is handled unsafely, so a stored attack can still be a DOM attack in the browser [OWASPDOM]. The fix is **output encoding**: before inserting a value into a page, convert the characters that the browser would read as syntax. OWASP says browsers parse HTML, JavaScript, URLs and CSS differently, so the right encoding depends on where the data lands, and the wrong one can add weaknesses [OWASPXSS].

Start with your framework's default encoding, because it does not depend on deciding which data is untrusted: OWASP says coverage is what matters, and that an application that protects 99 places and misses one is still vulnerable [OWASPXSS]. The standard library offers `html.escape`, which converts `&`, `<` and `>`, and by default also quotes [PyHtml]. A template engine does this for you when its automatic escaping is on. Jinja2 makes it a setting of the environment [JinjaAPI]. The block shows one string encoded for four places, then Jinja2 3.1.6 with MarkupSafe 3.0.3 rendering a template with three slots, once with autoescape off and once on.

```python
import html, json, urllib.parse
import importlib.metadata as md
import jinja2

# 1. One string, four contexts, four encodings.
s = 'Tom "T" O\'Brien <b>&</b>'
print("HTML body:      ", html.escape(s, quote=False))
print("HTML attribute: ", html.escape(s, quote=True))
print("URL query value:", urllib.parse.quote(s, safe=""))
print("JSON string:    ", json.dumps(s))

# 2. The same hostile file name, pasted and then encoded for an HTML body.
title = "<img src=x onerror=alert(1)>"
print("\npasted:  ", f"<li>{title}</li>")
print("encoded: ", f"<li>{html.escape(title)}</li>")

# 3. A template engine encodes for you only when autoescape is on, and only for the contexts it understands.
print("\nJinja2", md.version("jinja2"), "| MarkupSafe", md.version("markupsafe"))
TEMPLATE = '<li>{{ title }}</li>  <a href="{{ url }}">link</a>  <a title={{ tip }}>tip</a>'
data = dict(title=title, url="javascript:alert(1)", tip="x onmouseover=alert(1)")
print("autoescape off:", jinja2.Environment(autoescape=False).from_string(TEMPLATE).render(**data))
print("autoescape on: ", jinja2.Environment(autoescape=True).from_string(TEMPLATE).render(**data))
print("|safe undoes it:", jinja2.Environment(autoescape=True).from_string("<li>{{ title|safe }}</li>").render(title=title))
```

```text
HTML body:       Tom "T" O'Brien &lt;b&gt;&amp;&lt;/b&gt;
HTML attribute:  Tom &quot;T&quot; O&#x27;Brien &lt;b&gt;&amp;&lt;/b&gt;
URL query value: Tom%20%22T%22%20O%27Brien%20%3Cb%3E%26%3C%2Fb%3E
JSON string:     "Tom \"T\" O'Brien <b>&</b>"

pasted:   <li><img src=x onerror=alert(1)></li>
encoded:  <li>&lt;img src=x onerror=alert(1)&gt;</li>

Jinja2 3.1.6 | MarkupSafe 3.0.3
autoescape off: <li><img src=x onerror=alert(1)></li>  <a href="javascript:alert(1)">link</a>  <a title=x onmouseover=alert(1)>tip</a>
autoescape on:  <li>&lt;img src=x onerror=alert(1)&gt;</li>  <a href="javascript:alert(1)">link</a>  <a title=x onmouseover=alert(1)>tip</a>
|safe undoes it: <li><img src=x onerror=alert(1)></li>
```

The four encodings differ because the four parsers differ. A double quote is harmless in an HTML body and must be encoded in an attribute, which is why the attribute encoding changed `"` and `'`. A space is harmless in HTML and must be `%20` in a URL.

The Jinja2 lines show what automatic escaping does and what it does not. The `<img>` payload in the HTML body is neutralized. The other two slots are not. The `href` slot holds a `javascript:` URL, which contains no character an HTML encoder changes, so it arrives intact: OWASP says attributes that contain URLs need controls for that additional context [OWASPXSS]. The third slot has no quotes around the attribute, so a value with a space, which no HTML encoder touches, adds a second attribute, an event handler. OWASP's rule is to always surround attribute values with quotes, and it adds that spaces do not end a quoted value [OWASPXSS]. And `|safe` switches the protection off for that one value: a template that marks a user's value as already safe has made a decision that the data is not data. Allow only the URL schemes you expect, and quote every attribute.

Two cautions come from OWASP. Encoding does not cover every nesting: a value in an event-handler attribute is decoded by the HTML parser before the JavaScript parser sees it, so a second context is in play, and for JavaScript contexts you use a maintained encoder that follows its context contract, not quote escaping by hand [OWASPXSS]. And a **Content Security Policy** (CSP), an allowlist of what a page may load or run, belongs in the second line: OWASP says it is easy to make mistakes with its implementation, so it should not be your primary defense, and calls cookie attributes, CSP, Trusted Types and web application firewalls additional layers [OWASPXSS]. In practice, let your template engine do the encoding, do not build HTML from strings, and keep `|safe` and its equivalents out of code that handles user data.

## 6. Templates: when the text becomes the program

A **template engine** evaluates expressions inside the template text. CWE-1336 describes the failure: a product uses a template engine to insert or process externally influenced input, but does not neutralize special elements or syntax that the engine interprets as template expressions or other code directives [CWE1336]. The bug looks like the pasted SQL, one level up: the programmer builds the template string from user text, `"Hello, " + user_text`, instead of passing the text as a value. Then `{{ 7 * 7 }}` in a user's name is evaluated, and the template can reach every object the application passes to it, and, through Python's object model, much more.

The block below shows three things. It renders a pasted template, where the engine runs the user's expressions: arithmetic, a read of an attribute on a passed object (a throwaway "API key" on an `Account`), and a test that Python's class machinery is reachable. The test only counts classes; it runs nothing harmful. Then the fix: a fixed template with the user's text as a value. Then Jinja2's sandbox.

```python
import importlib.metadata as md
import jinja2
from jinja2.sandbox import SandboxedEnvironment, SecurityError

class Account:                                       # an object the application passes to its templates
    def __init__(self):
        self.name, self.api_key = "mallory", "throwaway-not-a-real-key"

print("Jinja2", md.version("jinja2"))
user_text = "{{ 7 * 7 }} {{ account.api_key }} {{ (''.__class__.__mro__[1].__subclasses__() | length) > 100 }}"

# BUG: the user's text becomes part of the template, so the engine runs it.
pasted = jinja2.Environment(autoescape=True).from_string("Hello, " + user_text)
print("pasted into the template:", pasted.render(account=Account()))

# Fix: the template is fixed, and the user's text is a value passed to it.
fixed = jinja2.Environment(autoescape=True).from_string("Hello, {{ text }}")
print("passed as data:          ", fixed.render(text=user_text))

# A sandbox narrows what a template can reach. It does not remove what you pass in.
sandbox = SandboxedEnvironment()
for label, text in (("sandbox, dunder access", user_text), ("sandbox, only public attributes", "{{ 7 * 7 }} {{ account.api_key }}")):
    try:
        print(f"{label}: {sandbox.from_string(text).render(account=Account())}")
    except SecurityError as e:
        print(f"{label}: SecurityError: {e}")
```

```text
Jinja2 3.1.6
pasted into the template: Hello, 49 throwaway-not-a-real-key True
passed as data:           Hello, {{ 7 * 7 }} {{ account.api_key }} {{ (&#39;&#39;.__class__.__mro__[1].__subclasses__() | length) &gt; 100 }}
sandbox, dunder access: SecurityError: access to attribute '__class__' of 'str' object is unsafe.
sandbox, only public attributes: 49 throwaway-not-a-real-key
```

Passing the text as data keeps `{{ 7 * 7 }}` literal. The sandbox shows both the help and its limit. It blocked the access to `__class__`, but a template that reads only public attributes of a passed object still read the key. The Jinja documentation says the sandbox can render untrusted templates, is not a solution for perfect security, tells you to pass only the data a template needs, and warns that a small template can render to a very large output, so you should also run with limits on CPU and memory [JinjaSandbox]. Use the sandbox when users must author templates, for example a custom email, and document which data they can use. When they only supply values, use none of it: fix the template.

## 7. Paths and archives: resolve, then check

A file name is also instructions: `../bob/secret.txt` means "go up one folder, then into Bob's". MITRE's definition of this weakness is that the product uses external input to construct a pathname meant to stay under a restricted parent directory, but does not neutralize special elements that make it resolve outside [CWE22]. Two defenses work together. Prefer not to use user-chosen names for storage at all, and store files under an id that you generate. When a name must be used, resolve the full path first, which collapses `..` components and follows links, and then check that the result is inside the base folder [PyPathlib]. The order matters: if you check the string before resolving, `alice/../bob/secret.txt` starts with the right prefix and passes.

An archive is a list of file names chosen by someone else. Parcel accepts uploads, and an upload that is a tar file is a path traversal waiting to happen. The Python documentation says never to extract archives from untrusted sources without prior inspection, and to set `filter='data'` to prevent the most dangerous issues. In Python 3.12 the default still trusts the archive, a default that is deprecated and slated to change in Python 3.14 [PyTarfile]. The block runs both the path check and an archive with a `../outside.txt` member.

```python
import io, pathlib, shutil, tarfile, tempfile

root = pathlib.Path(tempfile.mkdtemp())
try:
    (root / "uploads" / "alice").mkdir(parents=True); (root / "uploads" / "bob").mkdir()
    (root / "uploads" / "bob" / "secret.txt").write_text("bob's private text")     # throwaway file
    base = root / "uploads" / "alice"

    def open_naive(file_name):
        return (base / file_name).read_text()

    def open_checked(file_name):
        path = (base / file_name).resolve()               # collapse ".." and follow links first
        if not path.is_relative_to(base.resolve()):       # then check where it landed
            raise PermissionError("outside the user's folder")
        return path.read_text()

    attack = "../bob/secret.txt"
    print("naive:   ", open_naive(attack))
    try:
        open_checked(attack)
    except PermissionError as e:
        print("checked: ", "refused:", e)

    # Archives are paths too: an upload that unpacks into the user's folder.
    buf = io.BytesIO()
    with tarfile.open(fileobj=buf, mode="w") as t:
        info = tarfile.TarInfo("../outside.txt"); data = b"written outside the folder"
        info.size = len(data); t.addfile(info, io.BytesIO(data))
    def unpack(dest, **kw):
        buf.seek(0)
        with tarfile.open(fileobj=buf) as t:
            t.extractall(dest, **kw)
    unpack(base)                                           # Python 3.12 default: the archive is trusted, nothing is checked
    print("default extraction wrote outside the folder:", (root / "uploads" / "outside.txt").exists())
    (root / "uploads" / "outside.txt").unlink()
    try:
        unpack(base, filter="data")                        # the 'data' filter refuses it
    except tarfile.FilterError as e:
        print("filter='data':", type(e).__name__)
finally:
    shutil.rmtree(root)                                   # delete the throwaway folder
```

```text
naive:    bob's private text
checked:  refused: outside the user's folder
default extraction wrote outside the folder: True
filter='data': OutsideDestinationError
```

The naive reader returns Bob's text, and the checked one refuses. The default extraction wrote a file outside the target folder, and the `data` filter refused with an `OutsideDestinationError`. The documentation says the `data` filter also refuses links that point to absolute paths or outside the destination [PyTarfile], so a link planted by one member cannot be used to carry a later member out of the folder (my reading of the filter's rules; I did not test it).

## 8. Deserialization: rebuilding objects from strangers' bytes

**Deserialization** rebuilds an object from bytes. CWE-502 names the weakness: the product deserializes untrusted data without sufficiently ensuring that the resulting data will be valid [CWE502]. OWASP explains why it goes beyond bad data: native deserialization mechanisms offer more features than JSON or XML, including customization of the process, and those features can be repurposed on untrusted data to cause denial of service, access control failures or remote code execution [OWASPDeser]. In Python the two to know are `pickle` and PyYAML's unsafe loader. The pickle documentation opens with a warning: the module is not secure, malicious data can execute arbitrary code during unpickling, and you should never unpickle data that could have come from an untrusted source or been tampered with. It suggests signing data with `hmac` if you must keep tampering out, and safer formats such as `json` [PyPickle]. PyYAML says `yaml.load` is as powerful as `pickle.load` and may call any Python function, and that `safe_load` limits the ability to simple objects [PyYAML]. OWASP's 2025 integrity category carries a scenario of the same kind in another language: a service passes serialized user state back and forth, an attacker notices the serialized-object signature, and gets code execution [OWASPA08].

The program below uses a harmless "payload" whose only action is to print a line, so you can see that code ran while the data was being loaded, not afterwards. It then shows the documented restriction of globals, JSON, and the two YAML loaders.

```python
import io, json, pickle
import yaml
import importlib.metadata as md

print("PyYAML", md.version("pyyaml"))

class Payload:
    def __reduce__(self):                             # pickle CALLS whatever this returns when the data is loaded
        return (print, ("  code ran while the data was being loaded",))
blob = pickle.dumps(Payload())                        # what an attacker would send
print("pickle.loads on untrusted bytes:")
pickle.loads(blob)

class NoGlobals(pickle.Unpickler):                    # the documented defense: refuse every global the data asks for
    def find_class(self, module, name):
        raise pickle.UnpicklingError(f"blocked {module}.{name}")
try:
    NoGlobals(io.BytesIO(blob)).load()
except pickle.UnpicklingError as e:
    print("restricted unpickler:", e)

print("json.loads gives data only:", json.loads('{"file": 17, "tags": ["a", "b"]}'))

doc = "!!python/object/apply:builtins.print ['  code ran while the YAML was being loaded']"
print("yaml.unsafe_load:"); yaml.unsafe_load(doc)
try:
    yaml.safe_load(doc)
except yaml.YAMLError as e:
    print("yaml.safe_load:", type(e).__name__)
```

```text
PyYAML 6.0.4
pickle.loads on untrusted bytes:
  code ran while the data was being loaded
restricted unpickler: blocked builtins.print
json.loads gives data only: {'file': 17, 'tags': ['a', 'b']}
yaml.unsafe_load:
  code ran while the YAML was being loaded
yaml.safe_load: ConstructorError
```

Loading the pickle ran a function the data named. Restricting the globals refused it. JSON can only produce data, which is why OWASP recommends a safe, standard interchange format [OWASPDeser]. The unsafe YAML loader ran the same call, and `safe_load` raised an error. The rule: the format you accept from outside must be one that cannot name a function to call. Treat pickle and the unsafe loaders as formats for data you wrote yourself and signed, never for input.

## 9. Requests: server-side request forgery

A last sink is the network itself. Parcel can show a preview of a link that a user pastes: the server fetches the page and shows its title. **Server-side request forgery** (SSRF), in MITRE's words, is when the web server receives a URL or similar request from an upstream component and retrieves its contents without sufficiently ensuring that the request is going to the expected destination [CWE918]. The server sits inside the network, so a user can make it fetch things the user cannot reach: an internal admin page, another service, or the cloud metadata address, 169.254.169.254, which OWASP lists among the addresses to block for AWS, GCP and Azure [OWASPSSRF]. The 2025 OWASP Top 10 lists CWE-918 under Broken Access Control [OWASPA01]. Lecture 3 ran this feature against a model of the metadata service and showed what IMDSv2's session token stops and what it does not; it limits the damage of an SSRF and does not fix it. This section builds the check that does.

OWASP's guidance, in order: use an allowlist of the destinations the feature needs when you can. If the feature must call arbitrary external addresses, resolve the name, check every resolved address against public ranges, and bind the connection to the validated address, because checking DNS answers separately does not prevent DNS rebinding. Disable redirects. Treat a deny-list as the last resort, since deny-lists are bypass-prone [OWASPSSRF]. The block starts two loopback servers (ports 48630 and 48631): an "internal" service that returns a made-up credential, and an "external" page that redirects to it. It shows the bug, the fix, why text checks fail, and a simulated rebinding.

![[diagram: 05-ssrf-check | A link-preview feature, unsafe and guarded. The unsafe fetcher follows a redirect inward; the guarded one checks the resolved address and connects to that address only.]]

```python
import http.client, http.server, ipaddress, socket, threading, urllib.parse, urllib.request

INTERNAL, EXTERNAL = 48630, 48631                    # two loopback ports from this lecture's range

class Internal(http.server.BaseHTTPRequestHandler):  # stands in for a service only the server's own network can reach
    def do_GET(self):
        self.send_response(200); self.end_headers(); self.wfile.write(b'{"token": "throwaway-demo-credential"}')
    def log_message(self, *a): pass
class External(http.server.BaseHTTPRequestHandler):  # stands in for a site on the internet that a user gives us
    def do_GET(self):
        if self.path == "/redirect":
            self.send_response(302); self.send_header("Location", f"http://127.0.0.1:{INTERNAL}/credentials"); self.end_headers()
        else:
            self.send_response(200); self.end_headers(); self.wfile.write(b"<title>A harmless page</title>")
    def log_message(self, *a): pass
for port, handler in ((INTERNAL, Internal), (EXTERNAL, External)):
    threading.Thread(target=http.server.ThreadingHTTPServer(("127.0.0.1", port), handler).serve_forever, daemon=True).start()

# --- The bug: fetch whatever URL the user gives, and follow redirects ------------------------------------------
def preview_unsafe(url):
    return urllib.request.urlopen(url, timeout=3).read().decode()
print("unsafe, a page the user chose:   ", preview_unsafe(f"http://127.0.0.1:{EXTERNAL}/page"))
print("unsafe, that page redirects inward:", preview_unsafe(f"http://127.0.0.1:{EXTERNAL}/redirect"))

# --- The fix: resolve the name yourself, classify the ADDRESS, connect to that address, never follow redirects --------
def resolve(host, port):
    return [ai[4][0] for ai in socket.getaddrinfo(host, port, type=socket.SOCK_STREAM)]

def check(ip, port, allow):
    addr = ipaddress.ip_address(ip.split("%")[0])
    if isinstance(addr, ipaddress.IPv6Address) and addr.ipv4_mapped:
        addr = addr.ipv4_mapped                       # ::ffff:127.0.0.1 is 127.0.0.1
    if not addr.is_global and (str(addr), port) not in allow:
        raise ValueError(f"{addr} is not a public address")

def preview_guarded(url, allow=(), resolver=resolve):
    parts = urllib.parse.urlsplit(url)
    if parts.scheme != "http" or not parts.hostname:
        raise ValueError("only http URLs with a host")
    port = parts.port or 80
    ip = resolver(parts.hostname, port)[0]            # ONE lookup; the answer we check is the answer we connect to
    check(ip, port, allow)
    conn = http.client.HTTPConnection(ip, port, timeout=3)
    conn.request("GET", parts.path or "/", headers={"Host": parts.netloc})
    r = conn.getresponse()
    if 300 <= r.status < 400:
        raise ValueError(f"redirect to {r.getheader('Location')} not followed")
    return r.read().decode()

def show(label, fn):
    try:
        print(f"{label:46} {fn()}")
    except (ValueError, OSError) as e:
        print(f"{label:46} refused: {e}")
partner = {("127.0.0.1", EXTERNAL)}                   # the one address this feature is meant to call
show("guarded, the internal service:", lambda: preview_guarded(f"http://127.0.0.1:{INTERNAL}/credentials", partner))
show("guarded, a cloud metadata address:", lambda: preview_guarded("http://169.254.169.254/latest/meta-data/", partner))
show("guarded, the allowed page:", lambda: preview_guarded(f"http://127.0.0.1:{EXTERNAL}/page", partner))
show("guarded, the allowed page's redirect:", lambda: preview_guarded(f"http://127.0.0.1:{EXTERNAL}/redirect", partner))

# --- Why classify the address, not the text of the URL ---------------------------------------------------------
naive_blocklist = lambda host: host.startswith(("127.", "10.", "192.168.", "169.254.", "localhost"))
def address_of(host):                                # inet_aton reads decimal, hex, octal and short IPv4 spellings, as C programs do
    try:
        return ipaddress.ip_address(socket.inet_ntoa(socket.inet_aton(host)))
    except OSError:
        ip = ipaddress.ip_address(resolve(host.strip("[]"), 80)[0])
        return ip.ipv4_mapped if isinstance(ip, ipaddress.IPv6Address) and ip.ipv4_mapped else ip
print("\nhost as written            naive text check   resolved address       public?")
for host in ("127.0.0.1", "2130706433", "0x7f000001", "127.1", "[::ffff:127.0.0.1]", "localhost", "1.1.1.1"):
    addr = address_of(host)
    print(f"{host:26} {'blocked' if naive_blocklist(host) else 'passes':17}  {str(addr):20} {addr.is_global}")

# --- DNS rebinding: a name that answers differently each time (MY SIMULATION of the resolver) ---------------------
answers = iter(["1.1.1.1", "127.0.0.1"])              # first lookup: a public address; second lookup: an internal one
rebinding = lambda host, port: [next(answers)]
ip_checked = rebinding("rebind.example", 80)[0]; check(ip_checked, 80, ())
ip_used = rebinding("rebind.example", 80)[0]          # check-then-use with two lookups: the second one is what gets connected to
print(f"\ntwo lookups:  checked {ip_checked}, connected to {ip_used}")
answers = iter(["1.1.1.1", "127.0.0.1"])
ip = rebinding("rebind.example", 80)[0]; check(ip, 80, ())
print(f"one lookup:   checked {ip}, connected to {ip}")
```

```text
unsafe, a page the user chose:    <title>A harmless page</title>
unsafe, that page redirects inward: {"token": "throwaway-demo-credential"}
guarded, the internal service:                 refused: 127.0.0.1 is not a public address
guarded, a cloud metadata address:             refused: 169.254.169.254 is not a public address
guarded, the allowed page:                     <title>A harmless page</title>
guarded, the allowed page's redirect:          refused: redirect to http://127.0.0.1:48630/credentials not followed

host as written            naive text check   resolved address       public?
127.0.0.1                  blocked            127.0.0.1            False
2130706433                 passes             127.0.0.1            False
0x7f000001                 passes             127.0.0.1            False
127.1                      blocked            127.0.0.1            False
[::ffff:127.0.0.1]         passes             127.0.0.1            False
localhost                  blocked            ::1                  False
1.1.1.1                    passes             1.1.1.1              True

two lookups:  checked 1.1.1.1, connected to 127.0.0.1
one lookup:   checked 1.1.1.1, connected to 1.1.1.1
```

The unsafe fetcher followed the redirect and printed the internal credential: the user gave a harmless-looking address, and the destination was chosen by whoever controlled that page. The guarded fetcher resolves the host itself, classifies the address with `ipaddress` (whose `is_global` follows the IANA special-purpose registries, and treats an IPv4-mapped IPv6 address by its IPv4 meaning [PyIpaddress]), connects to that address and no other, and refuses redirects. It allowed the one partner address and port, and refused the internal service on the same host, the metadata address, and the partner's redirect. The allow-list is by address and port, not by host name.

The table is why the check is on the address. A text blocklist that looks for `127.` passes `2130706433`, `0x7f000001` and `[::ffff:127.0.0.1]`, which all mean the same address. The Python documentation says `inet_aton` accepts strings with fewer than three dots and that exactly what is valid depends on the C implementation [PySocket]. In a test of my own, the Linux resolver (Ubuntu under WSL) resolved the decimal, hexadecimal and short forms to 127.0.0.1, while `getaddrinfo` on this Windows machine failed on them. The table uses `inet_aton` so it behaves the same on both. Which spellings reach your client depends on its platform, and that variation is itself the reason not to trust the text. The last lines simulate rebinding with a resolver that answers differently the second time (my simulation, not a real DNS attack). Checking one lookup and connecting after a second lets the second answer through; one lookup, then connect to the checked address, does not. For HTTPS, connect to the checked address while still sending the host name for the certificate check; that detail the block does not show.

## 10. Validation helps, but it is not the main defense

Input validation checks that data meets the application's needs before use. OWASP asks you to validate both syntax, the expected type and format, and semantics, whether the value makes sense for the operation [OWASPInVal]. Prefer an allowlist of what is accepted. Do not try to recognize every malicious string: blocking apostrophes rejects legitimate names without making a database query safe [OWASPInVal]. The same page tells you to use parameterized queries and context-aware output encoding against injection, and to check authorization separately: a valid identifier does not mean the caller may access that account. It also says client-side checks can be bypassed, so validate on the server [OWASPInVal]. The Top 10 entry adds that positive validation is "not a complete defense", since many applications must accept special characters, such as text areas [OWASPA05].

The habit worth keeping is to **parse into a type at the edge**, so that after the parsing function a file id is an integer and not text that might be anything. The block below does it, and shows a Unicode trap on the way: `str.isdigit()` accepts digits from other scripts, and `int()` converts them, so Arabic-Indic `١٧` becomes 17. The ASCII check closes that gap. After `parse_file_id`, the rest of the code handles an integer and cannot pass `17 OR 1=1` into anything. This is the syntax half of OWASP's advice; the semantic half, whether the caller may read file 17, is the authorization check from the earlier lecture.

The same block shows the last sink. A value in your own database is also an input, from the point of view of the next place that reads it. The SQL cheat sheet says the controls apply whether the data comes from an HTTP request, another service, or previously stored data [OWASPSQLi]. A name stored safely through a bound parameter on Monday is still attacker-chosen text on Friday, when a report job pastes it into a query. This is **second-order injection**, and the example reuses the SQLite database from section 2.

```python
# 1. Parse into a type at the edge: after this function, a file id is an int, not text.
def parse_file_id(raw):
    if not (raw.isascii() and raw.isdigit() and len(raw) <= 9):
        raise ValueError(f"not a file id: {raw!r}")
    return int(raw)

for raw in ("17", "17 OR 1=1", "", "\u0661\u0667", "\u00b2"):
    try:
        print(f"{raw!r:14} -> {parse_file_id(raw)}")
    except ValueError as e:
        print(f"{raw!r:14} -> rejected")
print("without the isascii test, int('\u0661\u0667') is", int("\u0661\u0667"))

# 2. Second-order injection, on the SQLite database from the first block: the name is stored safely and used unsafely later.
db.execute("INSERT INTO files VALUES (?, ?, ?)", (202, 2, "x' OR owner <> 2 --"))      # bound at insert: stored as plain text
stored = db.execute("SELECT name FROM files WHERE id = 202").fetchone()[0]
unsafe = db.execute(f"SELECT count(*) FROM files WHERE owner = 2 AND name = '{stored}'").fetchone()[0]       # a report job pastes it back in
safe = db.execute("SELECT count(*) FROM files WHERE owner = 2 AND name = ?", (stored,)).fetchone()[0]
print(f"\nstored name {stored!r}: pasted into a later query it matches {unsafe} rows; bound it matches {safe}")
```

```text
'17'           -> 17
'17 OR 1=1'    -> rejected
''             -> rejected
'١٧'           -> rejected
'²'            -> rejected
without the isascii test, int('١٧') is 17

stored name "x' OR owner <> 2 --": pasted into a later query it matches 190 rows; bound it matches 1
```

The stored name matched 190 rows, all of them Alice's, when pasted into a later query, and one row when bound. The rule that follows is to protect each sink where the data is used, not only where it came in. Encoding at the sink is also the only way to get the encoding right, since only the sink knows its context.

## 11. Trace each input to every sink

To find injection in a design, follow each input from where it enters to every place that interprets it. The Top 10 says detection is best achieved by a combination of source code review and automated testing, including fuzzing, of all parameters, headers, URLs, cookies and request bodies [OWASPA05]. In the first lecture's diagram, flow 1 brings attacker-chosen bytes into the API, and flows 3, 5, 8 and 9 carry them on to the database, the file store, the log and the mail provider. The thumbnailer reads the stored bytes back through flow 6. That is five sinks for one input. The trace also finds a mistake in that model: flow 2, the API's answer to the visitor, was marked as carrying nothing hostile, but a page that shows a file name sends attacker-chosen bytes to the visitor's browser, which interprets them as HTML. That makes six sinks, and each needs its own answer. This is what a trace is for: it corrects the model.

![[diagram: 05-parcel-sinks | One upload field and the sinks it reaches in Parcel. Each sink has its own interpreter and its own defense.]]

For each field a handler accepts, write down every place the value ends up: a query, a command, a template, a file path, an archive, a deserializer, an outgoing request, a log line, an outgoing message. Then ask four questions of each sink. Is the value bound, passed in an argument list, encoded for its context, or resolved and checked? Is every name that picks a table, column, sort order or command chosen from a fixed list? Is the value parsed into a type before it goes anywhere? And if this one defense were missing, what could the component's own permissions still do?

Switching to an ORM does not end the problem. The Top 10 entry lists unsanitized data used in ORM search parameters to extract additional records, and notes that even when parameterized, stored procedures can still be injectable if they concatenate queries and data or execute hostile data with `EXECUTE IMMEDIATE` or `exec()` [OWASPA05]. The SQL cheat sheet says the same of ORMs with their own query languages [OWASPSQLi]. The test is not which library you use. It is whether any string that includes untrusted text is ever handed to something that parses it. A cheap search finds the places to look first: an f-string or a `+` next to `execute(`, `subprocess` with `shell=True`, `from_string(` on anything a user touched, `pickle.loads`, `yaml.load`, `extractall(` without a filter, `open(` with a path built from a request, an HTTP client call with a user's URL, or a template that marks a value as already safe. Each hit is a question, not a verdict. That search is my suggestion and not a method taken from the sources.

## Worked example

The programs above ran in one session, in order, on Python 3.12.10 with SQLite 3.49.1, PostgreSQL 16.2 with psycopg 3.3.9, Jinja2 3.1.6, MarkupSafe 3.0.3 and PyYAML 6.0.4, against throwaway data, two loopback servers and temporary folders. Mallory is logged in and owns 11 files in SQLite.

| Test | Pasted into the query or template | Defended |
|---|---|---|
| SQLite search `report-4` | 1 row | 1 row |
| Search `O'Brien` | a syntax error | 1 row |
| Search `zzz' OR 1=1 --` | 201 rows, all users' files | 0 rows |
| Search with a `UNION` onto the users table | 2 rows from `users` | 0 rows |
| Six hostile strings against the search | 5 returned files that are not hers, 1 raised an error | 0 leaks, 0 errors |
| PostgreSQL `UNION`, table-owner role / API role | users read / permission denied | 0 rows, 0 rows |
| PostgreSQL stacked `DROP TABLE`, owner role / API role | table dropped / permission denied | 0 rows, 0 rows |
| Shell line `photo.png; echo pwned` | six tokens, a second command | one argument |
| `--output=...` as a file name | became the option | after `--`: stays a file name |
| `<img src=x onerror=alert(1)>` | tag in the page | `&lt;img ...&gt;` |
| `{{ 7 * 7 }}` in user text | 49, and a passed object's attribute read | stays literal |
| Tar member `../outside.txt` | written outside the folder | `OutsideDestinationError` |
| Pickle and unsafe YAML | code ran during loading | blocked, `ConstructorError`, JSON data only |
| Redirect to an internal service | credential returned | refused |
| Second-order: stored name pasted into a later query | 190 rows | 1 row |

Three of these are the points to remember. The same payload, `'; DROP TABLE`, was stopped by the SQLite driver, ran on PostgreSQL when pasted, and was stopped there again by the role: defenses are properties of the whole stack, not of one library. A text check on a URL missed three spellings of one address that a check on the resolved address caught. And the stored value attacked at the next place that read it, not where it came in.

## Limits and open questions

**What the Top 10 numbers do and do not say.** The entry reports that injection fell from third to fifth place in the 2025 ranking, and that it is among the most tested categories, with every application in the dataset tested for some form of injection. It lists 37 mapped weaknesses and 62,445 CVEs, and says cross-site scripting has more than 30,000 CVEs and is high frequency and low impact, while SQL injection is low frequency and high impact [OWASPA05]. These are counts from OWASP's contributed data and from the CVE system. The phrase "tested for", not "found in", matters: it says how many applications were examined, not how many had the flaw. The numbers do not tell you the rate in your system.

**Sanitize on input, or encode on output.** A common habit is to clean everything when it arrives. The sources I opened argue against making that the main defense: the same data goes to many sinks, each with different syntax, so no single cleaning is right for all of them. OWASP's XSS guidance tells you to prefer APIs that treat data as text and to use context-specific output encoding where an interpreter reads syntax [OWASPXSS]. Validation at the edge keeps junk out and is worth doing. Encoding at each sink is what makes the output safe.

**Where the checker and the user disagree.** A validation step and the code that uses the value can read the same string differently: a path check on text, a URL check on a host name. Asking the file system or the resolver what the value really means, and then checking that, reduces the gap. That general pattern is my reasoning from the examples above, not a quotation. A related risk is the gap between checking and using: a link might change between the two steps, and a DNS answer changes between two lookups, as the simulation showed. The sources I opened do not quantify the file case. One fix, my suggestion rather than a sourced rule, is to open the file once and work from that handle, the same handle idea as in the least-privilege lecture.

**Every interpreter counts.** The Top 10 entry lists SQL, NoSQL, OS command, ORM, LDAP and expression-language injection as common, and says the concept is identical across interpreters [OWASPA05]. A reporting tool that accepts a formula, a log pipeline that parses a field, and a mail library that treats a newline in a header value as a new header are further examples, and they are mine, not from the source. I did not test XML parsers, LDAP or NoSQL stores.

**Prompt injection is the same shape without the fix.** The Top 10 entry notes that a related class has become common in LLM applications and is covered separately as prompt injection [OWASPA05]. For SQL, a bound parameter gives a structural guarantee that the value is only data. A model receives instructions and data as one stream of text, and its interface has no equivalent of the placeholder; OWASP says it is unclear whether there are fool-proof methods of prevention [OWASPLLM01]. Defenses therefore move to the surrounding program, which is the least-privilege strategy applied when the separation cannot be made at the interface. The Agent Systems lecture on prompt injection and trust boundaries covers it; this lecture owns the classic cases.

**Logs and messages are sinks too.** Parcel's flow 8 sends request fields to the log, and flow 9 sends request data to the mail provider. The secure operations lecture returns to the log case, including text that pretends to be a second log entry.

**What I measured and what the sources say.** Established by the sources: the definition of injection; bound parameters as the preferred defense for SQL, with allow-lists for structure; the avoidance of shells; context-specific output encoding; the warnings about pickle and the unsafe YAML loader; allowlists, address checks and bound connections for SSRF; validation as a supporting measure. Judgment: how strict an allowlist for free-text fields can be, which encoder a framework gets wrong, and how to test for sinks nobody thought of. The canary test and the habit of tracing each input to every sink are the practical answers, and neither is a proof. Measured by me: every output above, on one machine. Not tested: other databases and drivers (client-side binding drivers behave differently from psycopg 3's), other languages, HTTPS connections to a checked address, and the redirect-validation variant that follows redirects safely.

## In practice

**In a code review**, do not read a handler for "bad input". Read it for sinks. List every place each field goes and check each against the table in the worked example. Search for the strings in section 11. For every `execute`, `subprocess`, `from_string`, `loads`, `extractall`, `open` and HTTP client call, ask whether any untrusted text reaches it and which defense stands between.

**In a design review**, ask for the data-flow diagram with the attacker-chosen flows marked, and for each, the sink and its defense. For a feature that fetches a URL, ask what the destination allow-list is and what happens on a redirect. For an upload, ask what happens to a file name, an archive and a file's contents.

**In tests**, keep a canary suite: hostile strings through every search, rendered template and command wrapper, counting the ones that return what the user does not own or run what the programmer did not write. Add a test per sink for the exact payloads in this lecture. Run the application's database role, not the owner's, in tests, so a missing grant fails in the suite.

**In operations**, give each component its own database role and its own network reach, so a missed fix has a short blast radius. Log the rejected inputs that look like attacks; the log is a sink too.

**A configuration worth keeping next to the code**, so a review sees it:

```text
sinks:
  sql:        driver binds values; roles: parcel_api (read files, no DDL, no users table)
  command:    argument list, "--" before user names, name allow-list [A-Za-z0-9][A-Za-z0-9._-]{0,63}
  html:       framework autoescape on; attributes quoted; URL schemes http, https only; no |safe on user data
  template:   fixed templates only; user text is a value
  archive:    tarfile filter="data"
  serialized: json only from outside; no pickle, no unsafe YAML
  fetch:      allow-list by address and port; one lookup; connect to the checked address; no redirects
```

Common mistakes: escaping by hand; blocking apostrophes; checking a URL's text instead of its address; trusting a framework's escaping inside a script block or an attribute it does not understand; storing a hostile value safely and using it unsafely later; running the application as a database owner "just for now".

## Explain it back

<details><summary>Explain to a colleague why a parameterized query stops SQL injection, and name two things it does not stop.</summary>

A good explanation covers:
- The query text with placeholders and the values travel separately; the database parses the query first, so a value cannot change its shape.
- It does not decide who may read the matching rows, so the authorization check is still needed.
- It does not change `LIKE` wildcards or bind table, column and sort names; use escaping and an allow-list for those.
- Add a database role with only the grants the API needs, so a missed fix still has a limit.

</details>

<details><summary>Explain the difference between a shell line and an argument list, and what argument injection is.</summary>

A good explanation covers:
- A shell reads a whole line and treats `;`, `|` and others as syntax, so pasted text becomes more commands.
- An argument list goes to the program without a shell, so metacharacters are plain characters.
- A leading dash can still be read by the program as an option, so mark the end of options with `--` and validate each argument.
- Better still, use a library function instead of a command.

</details>

<details><summary>Explain why the same hostile string needs different encodings in different places, using an HTML page as the example.</summary>

A good explanation covers:
- HTML text, quoted attributes, URLs, JavaScript and CSS are parsed by different parsers with different special characters.
- The wrong encoding for the place can leave a hole, as with a `javascript:` URL in an `href` or an unquoted attribute.
- Use the framework's automatic escaping, quote every attribute, and treat `|safe` as a decision to stop protecting.
- A content security policy is an extra layer, not the main defense.

</details>

<details><summary>Explain server-side request forgery and how to build the destination check.</summary>

A good explanation covers:
- The server fetches an address a user chose, from inside the network, so it can reach what the user cannot.
- Prefer an allow-list of destinations; if the target is arbitrary, resolve the name, classify the address (not the text), and connect to the address you checked.
- Disable redirects, or check every hop; one lookup avoids DNS rebinding.
- A deny-list is a last resort; the metadata address is the classic target.

</details>

## Interview questions

<details><summary>1. What is SQL injection and how do you prevent it?</summary>

**Model answer.** User text is pasted into a SQL string, so the database cannot tell the programmer's structure from the user's data: a quote ends the value and the rest is read as SQL. The fix is to send the query and the values separately with bound parameters, which every maintained driver supports. For names of tables, columns and sort orders, which cannot be bound, choose from a fixed allow-list. I also give the application a database role that cannot drop tables or read what it does not need, so a missed fix has a short blast radius. In my run the pasted query returned 201 rows for `' OR 1=1 --` and the bound one returned none.

**Common weak answer.** "Sanitize or escape the quotes." Manual escaping is error-prone and depends on one person's idea of the database's syntax, and blocking apostrophes also rejects real names like O'Brien.

**Follow-up: A teammate says "we use an ORM, so we're safe". Are they?** Not necessarily. ORM query languages and raw-query escape hatches can still concatenate text, and unsanitized data in ORM search parameters is listed by OWASP as a way to extract extra records. The test is whether any string with untrusted text reaches something that parses it.

</details>

<details><summary>2. Why is `subprocess.run(["convert", name])` safer than a command string, and is it safe?</summary>

**Model answer.** There is no shell, so `;`, `|` and `$()` are plain characters in one argument. It is safer, not safe: a name that begins with a dash is read by the program as an option, which is argument injection. In my stand-in tool the name `--output=...` set the output file. So I validate the name against an allow-list, put `--` before user-supplied names where the tool supports it, and prefer a library call to launching a program at all. The real-world example is ImageTragick, where shell characters in file names reached an image converter's command strings.

**Common weak answer.** "Use `shlex.quote`." It is for building a shell line, which is the thing to avoid, and it does nothing for option-like names when you do pass an argument list.

**Follow-up: What would you also do for a converter that parses hostile files?** Isolate it: its own user, no network, no secrets, resource limits. That is the next lecture, because input handling does not remove bugs in the parser.

</details>

<details><summary>3. A page shows a user's display name. Walk through how you prevent XSS.</summary>

**Model answer.** Treat the name as data and encode it for where it lands. Use the framework's automatic escaping; with Jinja2 that means autoescape on. Quote every attribute, because an unquoted attribute lets a space add an event handler. Check URL attributes separately: an encoder does not stop a `javascript:` URL, so allow only the schemes I expect. Never mark user data as safe. A content security policy is an additional layer. Validation of the name's shape helps but is not the defense, since many legitimate names contain special characters.

**Common weak answer.** "Strip `<script>` tags." A filter for known strings misses event handlers, other tags and other contexts, and it damages legitimate input.

**Follow-up: Stored, reflected and DOM XSS: what is the difference?** Stored and reflected describe how the payload reaches the victim: saved by the server or echoed from the request. DOM describes where the unsafe handling happens: in the browser's own script. A stored attack can also be a DOM attack.

</details>

<details><summary>4. Your service has a feature that fetches a URL from the user. What can go wrong and how do you build it safely?</summary>

**Model answer.** Server-side request forgery: the server sits inside the network, so the user can make it fetch internal pages, other services or the cloud metadata address and read what comes back. If I can, I use an allow-list of destinations. If the target is arbitrary, I resolve the name once, classify every resolved address as public or not using the address, not the text, connect to that checked address, and refuse redirects or re-check each hop. A host check on text misses decimal, hex and IPv6-mapped spellings of 127.0.0.1, and checking and then looking up again allows DNS rebinding. I also restrict the service's own network egress and require the metadata service's session mode, since those limit the damage if the check fails.

**Common weak answer.** "Block localhost and 10.x." A deny-list on text misses other spellings, other private ranges, IPv6, redirects and rebinding, and OWASP calls deny-lists a last resort.

**Follow-up: Why does the allow-list in your code include the port?** Because the same host runs other services. In the demonstration, the partner address was allowed on one port and the internal service on the same address, on another, was refused.

</details>

<details><summary>5. A teammate wants to store user preferences with `pickle` because it is convenient. What do you say?</summary>

**Model answer.** Not for data that crosses a trust boundary. Unpickling can run code chosen by whoever made the bytes; the Python documentation says never to unpickle data from an untrusted source and to prefer formats such as JSON. In my run the loader executed a function the data named while loading. The same goes for PyYAML's unsafe loader; `safe_load` limits it to simple objects. I would store the preferences as JSON, validate the fields, and parse into types. If objects must round-trip between our own services, I sign the bytes with an HMAC and keep the key out of reach, accepting that this protects integrity and does not make pickle a data format.

**Common weak answer.** "It comes from our own database, so it is safe." Data comes from users first, and a database row can be changed by anyone who finds a SQL injection.

**Follow-up: What does a restricted unpickler give you?** It refuses globals the data names, so I can allow a short list of classes. It is the documented defense and it needs care, because every class on the list becomes part of the attack surface.

</details>

<details><summary>6. An input is validated on the way in and stored safely. Where could injection still happen?</summary>

**Model answer.** At every later sink that reads it. A name stored through a bound parameter is still attacker-chosen text when a report job pastes it into a query, a template or a command: second-order injection. In my run a stored name matched 190 rows when pasted into a later query and one when bound. So I protect each sink where the data is used, using that sink's own defense, and I trace each input to every sink in the design. Encoding at the sink is also the only place that knows the context.

**Common weak answer.** "We validated it, so it's clean." Validation checks the shape for one use; it cannot know every later interpreter.

**Follow-up: How would you test for this?** A canary test: store hostile values through the normal entry points, then run every job and page that reads them and check what they return, render or run.

</details>

<details><summary>7. How do you find injection flaws in an existing code base?</summary>

**Model answer.** Start from the sinks, not from the inputs. Search for string building near calls that interpret text: f-strings or `+` near `execute`, `shell=True`, `from_string`, `pickle.loads`, `yaml.load`, `extractall` with no filter, `open` on a request-built path, an HTTP client with a user's URL, and values marked safe in templates. Each hit is a question. Then trace each input from the data-flow diagram to every sink it reaches and ask which defense stands there and what the component's permissions would still allow if it failed. Back it with automated tests: a canary suite of hostile strings and, where possible, fuzzing. Source review plus testing is OWASP's advice.

**Common weak answer.** "Run a scanner." A scanner finds some patterns and misses the design-level ones, such as a stored value used later or an allow-list that is not there.

**Follow-up: A hit uses a parameterized query. Are you done?** No: check the authorization of the row, any dynamic table or sort name, and `LIKE` wildcards, and check what role the connection uses.

</details>

## Check yourself

<details><summary>What is the common cause of SQL injection, command injection and cross-site scripting?</summary>Untrusted input reaches an interpreter, and the program built the instruction by gluing data into text. The interpreter cannot tell which part was written by the programmer and which came from the stranger. The cure in each case is to keep data separate from commands through an interface that the interpreter respects.</details>

<details><summary>A parameterized query is used. Name one thing it still does not protect against.</summary>Binding stops the SQL from changing shape, but it does not decide who may see the rows that match, so authorization is still needed. It also does not stop a bound `%` from acting as a wildcard in `LIKE`, and it cannot bind table names, column names or sort order, which need an allow-list.</details>

<details><summary>A developer blocks the apostrophe character in a search box to prevent SQL injection. What is wrong with that?</summary>It rejects legitimate input such as O'Brien and does not make the query safe, since other constructions can still change the query's shape. The cause is gluing text into a query, and the fix is to bind the value. OWASP says blocking apostrophes this way rejects legitimate names without making a database query safe.</details>

<details><summary>Why is an argument list safer than a command string with a shell, and what can still go wrong with it?</summary>No shell reads the arguments, so metacharacters such as a semicolon are just characters in one argument. What can still go wrong is argument injection: a value beginning with a dash may be taken as an option by the program. Mark the end of options with `--` and validate each argument with an allowlist.</details>

<details><summary>A "preview a link" feature fetches the address a user pastes. Why must the check be on the resolved address and not on the text of the URL?</summary>The same address has many spellings: decimal, hexadecimal, short forms, IPv4-mapped IPv6 and names that resolve to it. A check on the text passes some of them. Classify the address the name resolves to, connect to that address, and refuse redirects, because a second lookup or a redirect can point inward.</details>

## References
