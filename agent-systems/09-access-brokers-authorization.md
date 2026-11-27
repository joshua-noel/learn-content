---
format: 2
course: agent-systems
order: 9
slug: access-brokers-authorization
title: Access brokers and authorization
promise: Design the path from a user's approval to one narrow, short-lived, audience-bound token, keep real credentials out of the agent's reach, and make retrieval, policy and unattended runs respect what each user may see and do.
visibility: public
video: false
minutes: 44
objectives:
  - Distinguish authentication from authorization, and say which identities are involved when an agent acts for a user.
  - "Name the four properties that narrow a token: audience, scope, lifetime and holder, and show a token exchange request that produces one."
  - Trace the MCP authorization flow from a 401 response to a validated token, and say what each step prevents.
  - Explain how permission-aware retrieval keeps documents a user may not see out of the model's context, and what deletion must reach.
  - Choose between role, attribute and relationship-based policy, and say how an agent authenticates when no user is present.
prerequisites: [tool-contracts, mcp, prompt-injection-trust-boundaries, sandboxing-execution]
sources:
  - { id: MCPAuth, title: "MCP Authorization specification, version 2026-07-28", url: "https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization", used_for: "roles, flow, resource parameter, token validation, scope selection and step-up, refresh tokens" }
  - { id: MCPAuthSec, title: "MCP Authorization Security Considerations, version 2026-07-28", url: "https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations", used_for: "audience binding, token theft, PKCE, mix-up, redirects, privilege restriction" }
  - { id: MCPSec, title: "MCP Security Best Practices, version 2026-07-28", url: "https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices", used_for: "confused deputy, token passthrough, scope minimization, consent requirements, correlation IDs" }
  - { id: RFC6749, title: "RFC 6749: The OAuth 2.0 Authorization Framework, section 4.4 (client credentials grant)", url: "https://www.rfc-editor.org/rfc/rfc6749.html#section-4.4", used_for: "a client acting for itself, confidential clients only" }
  - { id: RFC9700, title: "RFC 9700: Best Current Practice for OAuth 2.0 Security", url: "https://www.rfc-editor.org/rfc/rfc9700.html", used_for: "privilege restriction, audience-restricted and sender-constrained tokens" }
  - { id: RFC9728, title: "RFC 9728: OAuth 2.0 Protected Resource Metadata", url: "https://www.rfc-editor.org/rfc/rfc9728.html", used_for: "resource_metadata, well-known document, validation of the resource value" }
  - { id: RFC8707, title: "RFC 8707: Resource Indicators for OAuth 2.0", url: "https://www.rfc-editor.org/rfc/rfc8707.html", used_for: "the resource parameter and audience restriction" }
  - { id: RFC8693, title: "RFC 8693: OAuth 2.0 Token Exchange, sections 2.1 and 2.2", url: "https://www.rfc-editor.org/rfc/rfc8693.html", used_for: "exchange request parameters and response; delegation versus impersonation; the act claim; client authentication" }
  - { id: RFC9396, title: "RFC 9396: OAuth 2.0 Rich Authorization Requests", url: "https://www.rfc-editor.org/rfc/rfc9396.html", used_for: "fine-grained authorization_details" }
  - { id: RFC9449, title: "RFC 9449: OAuth 2.0 Demonstrating Proof of Possession (DPoP)", url: "https://www.rfc-editor.org/rfc/rfc9449.html", used_for: "sender-constraining tokens with a proof JWT" }
  - { id: RFC7636, title: "RFC 7636: Proof Key for Code Exchange (PKCE)", url: "https://www.rfc-editor.org/rfc/rfc7636.html", used_for: "the S256 code challenge" }
  - { id: Zanzibar, title: "Zanzibar: Google's Consistent, Global Authorization System (Pang et al., USENIX ATC 2019)", url: "https://www.usenix.org/conference/atc19/presentation/pang", used_for: "relation tuples, usersets, the new enemy problem, zookies, checks inside search" }
  - { id: NISTABAC, title: "NIST SP 800-162: Guide to Attribute Based Access Control (ABAC) Definition and Considerations", url: "https://csrc.nist.gov/pubs/sp/800/162/upd2/final", used_for: "definition of ABAC" }
  - { id: Cedar, title: "Cedar documentation: terminology and authorization (docs.cedarpolicy.com, read 2026-11-25)", url: "https://docs.cedarpolicy.com/overview/terminology.html", used_for: "policy, principal, action, resource, context; default deny; forbid overrides permit; determining policies" }
  - { id: OPA, title: "Open Policy Agent documentation (openpolicyagent.org, read 2026-11-25)", url: "https://www.openpolicyagent.org/docs", used_for: "decision decoupled from enforcement; structured input; Rego" }
  - { id: AzureTrimming, title: "Security filters for trimming results, Azure AI Search (Microsoft Learn, read 2026-11-25)", url: "https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search", used_for: "application-managed security filter pattern and what the application must do" }
  - { id: SPIFFE, title: "SPIFFE: Secure Production Identity Framework for Everyone (spiffe/standards, main branch, read 2026-11-25)", url: "https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE.md", used_for: "SPIFFE ID, SVID, the Workload API" }
  - { id: CIBA, title: "OpenID Connect Client-Initiated Backchannel Authentication Flow, Core 1.0", url: "https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html", used_for: "out-of-band user authentication; consumption and authentication devices; poll, ping, push; auth_req_id; binding_message" }
  - { id: NISTZTA, title: "NIST SP 800-207: Zero Trust Architecture", url: "https://csrc.nist.gov/pubs/sp/800/207/final", used_for: "tenets; policy engine, policy administrator, policy enforcement point" }
  - { id: CCSandbox, title: "Beyond permission prompts: making Claude Code more secure and autonomous (Anthropic Engineering, 2025-10-20)", url: "https://www.anthropic.com/engineering/claude-code-sandboxing", used_for: "credentials kept outside the sandbox; a git proxy with a scoped credential" }
  - { id: Contain, title: "How we contain Claude across products (Anthropic Engineering, 2026-05-25)", url: "https://www.anthropic.com/engineering/how-we-contain-claude", used_for: "credentials in the host keychain; per-session scoped token; the agent identity question; approval rate" }
  - { id: OpenAIAgents, title: "Human-in-the-loop, OpenAI Agents SDK documentation", url: "https://openai.github.io/openai-agents-python/human_in_the_loop/", used_for: "serialized run state can carry secrets in application context" }
checked: 2026-11-25
---
## In brief

Think of a hotel. When you check in, you do not get a master key. The front desk gives you a key card. It opens your room and no other. It works tonight and tomorrow, and then it stops. If you lose it, someone else can walk into your room until it expires, so the hotel makes the card cheap to replace and short-lived.

An agent that acts for you should get the same kind of card. Not your password. Not a key that opens everything in your account forever. A card made for one door, for a short time, issued after you said yes to that one thing.

In software the front desk is an **authorization server**, and the key card is an **access token**. The door lock is the service that checks the token. A helper called an **access broker** can stand between the agent and the secrets, so the agent never holds anything that works everywhere.

The pattern has four parts. Who said yes (you). What they said yes to (a scope, such as "read issues"). Which door it is for (one named service). How long it lasts (minutes).

Where the analogy breaks: a hotel card is checked by a lock bolted to one door, and the hotel believes the card once you are inside. A software token travels over the network and is checked on every single request, by whoever receives it. A service that accepts any token it is handed, without asking whether the token was meant for it, is a lock that opens for every key card in the hotel. And a card limits which doors you can open, not what you do once inside, nor which documents on the desk you may read. Choosing the scope well is still your job, and so is deciding what each user may see.

## 1. Two questions, three parties

**Authentication** asks who is acting. **Authorization** asks what that party may do. An agent adds a complication: there are at least three parties. The user whose data it is. The agent (software acting for them). The service that holds the data. A good design keeps the identities separate, so that the service can tell "the user, through this agent" from "the user directly" and a log can say which.

The modern security model, called zero trust, makes the same demands. NIST's zero trust architecture lists tenets that fit agents well: access to individual resources is granted per session, with the least privilege needed for the task; authentication and authorization to one resource do not automatically grant access to another; and access is decided by a dynamic policy, not by where the request came from [NISTZTA].

## 2. Why not give the agent your key

Credentials in the agent's environment are **ambient authority**: anything the agent can run can use them. Everything in the earlier lectures says to expect a fooled agent, and a fooled agent with your key can do anything you can. The MCP specification draws the line plainly for local servers: implementations that use the `stdio` transport should not follow the HTTP authorization flow and instead retrieve credentials from the environment [MCPAuth]. That is a sensible default for a local server you trust, and it is exactly the ambient setup you must not give to an agent running untrusted code. A harness that launches such a server decides which environment variables it receives, so treat that list as a permission grant.

One vendor's design shows the alternative. In its cloud sandbox, git credentials and signing keys are never inside the sandbox. The sandbox's git client authenticates to a proxy with a scoped credential. The proxy verifies that credential and the contents of the request, for example that it only pushes to the configured branch, and only then attaches the real token and sends the request to GitHub [CCSandbox]. In its desktop design, credentials stay in the host keychain and the sandbox gets a per-session, scoped-down token that can be revoked independently of the user's own [Contain].

## 3. Four ways to narrow a token

Best current practice for OAuth says the privileges of an access token should be restricted to the minimum required. In particular, tokens should be audience-restricted to a specific resource server, and every resource server must verify, for each request, whether the token was meant for it [RFC9700]. The same document recommends sender-constraining tokens so a stolen token is not enough.

| Axis | Question | How it is expressed |
|---|---|---|
| Audience | Which service may accept it? | The `resource` request parameter [RFC8707]; an `aud` claim |
| Scope | Which operations? | A `scope` string such as `issues:read` |
| Lifetime | For how long? | An expiry time; short-lived tokens limit the damage of a leak [MCPAuthSec] |
| Holder | Who may present it? | Sender-constraining, for example by proving possession of a key [RFC9449] |

![[diagram: 09-token-checks | A resource server runs these checks on every request. Each failure has a fixed status code.]]

**Audience** needs a canonical name. RFC 8707 says the client should give the most specific URI it can for the API it intends to use, and that the authorization server should audience-restrict the tokens it issues to the named resources [RFC8707]. The MCP specification requires the `resource` parameter in both authorization and token requests, requires clients to send it whether or not the authorization server supports it, and defines the value as the server's canonical URI. Valid: `https://mcp.example.com/mcp`, `https://mcp.example.com`, `https://mcp.example.com:8443`. Invalid: `mcp.example.com` (no scheme) and a URI with a fragment [MCPAuth]. Pick one form, since `https://host` and `https://host/` can be compared as different strings by a strict audience check. On the discovery side, RFC 9728 gives the well-known path `/.well-known/oauth-protected-resource`, lists `authorization_servers` and `scopes_supported` in the metadata, and says explicitly that `scopes_supported` is not an instruction to request every listed scope [RFC9728].

**Holder.** A bearer token works for whoever presents it. Sender-constraining ties it to a key. Best current practice names two methods in use: certificate-bound tokens over mutual TLS and DPoP [RFC9700]. In DPoP, the client signs a small proof JWT with its private key on each request. The proof carries the HTTP method (`htm`), the target URI (`htu`), a timestamp (`iat`), a unique ID (`jti`), and, at a resource, a hash of the access token (`ath`). The access token carries the hash of the client's public key in a confirmation claim (`cnf.jkt`), so the resource server can check that the proof was signed by the key the token was issued to [RFC9449]. A stolen token without the private key fails. For agents this has an architectural consequence: the key must live where the agent's code cannot reach it, which is the broker, not the sandbox. A DPoP-bound token inside a sandbox whose code can also read the key is bound to nothing.

## 4. What a resource server does

The six requests in the worked example come from a small, complete resource-server check. It uses only the Python standard library. A real authorization server signs with an asymmetric key, so resource servers cannot mint tokens. The shared HMAC key here is a simplification to keep the demo short, and a reader who copies it builds a resource server that can mint tokens. Checking the signature first is standard practice. The MCP specification requires the audience check, a 401 for invalid or expired tokens and a 403 for insufficient scope [MCPAuth].

```python
import base64, hashlib, hmac, json, secrets

KEY = secrets.token_bytes(32)             # the authorization server's signing key (demo only)

def b64(b):   return base64.urlsafe_b64encode(b).rstrip(b"=").decode()
def unb64(s): return base64.urlsafe_b64decode(s + "=" * (-len(s) % 4))
def sign(body): return b64(hmac.new(KEY, body.encode(), hashlib.sha256).digest())

def mint(sub, actor, aud, scope, ttl, now):
    claims = {"sub": sub, "act": {"sub": actor}, "aud": aud, "scope": scope, "exp": now + ttl}
    body = b64(json.dumps(claims, separators=(",", ":")).encode())
    return body + "." + sign(body)

def check(token, my_aud, need_scope, now):
    """What a resource server does on every request."""
    body, sig = token.split(".")
    if not hmac.compare_digest(sig, sign(body)):   return 401, "bad signature"
    c = json.loads(unb64(body))
    if c["aud"] != my_aud:                         return 401, "wrong audience"
    if now >= c["exp"]:                            return 401, "expired"
    if need_scope not in c["scope"].split():       return 403, "insufficient_scope: " + need_scope
    return 200, "ok"

T0 = 1_000_000                                    # a fake clock, in seconds
ISSUES, BILLING = "https://issues.example/mcp", "https://billing.example/mcp"
tok = mint("user-1", "agent-7", ISSUES, "issues:read", ttl=300, now=T0)

forged_claims = json.loads(unb64(tok.split(".")[0])); forged_claims["scope"] = "issues:read issues:write"
forged_body = b64(json.dumps(forged_claims, separators=(",", ":")).encode())
forged = forged_body + "." + tok.split(".")[1]    # edited claims, old signature

cases = [
    ("read issues, 10 s after approval",           tok,    ISSUES,  "issues:read",  T0 + 10),
    ("same token sent to the billing server",      tok,    BILLING, "issues:read",  T0 + 10),
    ("write an issue with a read-only token",      tok,    ISSUES,  "issues:write", T0 + 10),
    ("read issues at 299 s",                       tok,    ISSUES,  "issues:read",  T0 + 299),
    ("read issues at 300 s",                       tok,    ISSUES,  "issues:read",  T0 + 300),
    ("token with edited scope, old signature",     forged, ISSUES,  "issues:read",  T0 + 10),
]
for name, t, aud, need, now in cases:
    print(check(t, aud, need, now), "-", name)
```

Output:

```text
(200, 'ok') - read issues, 10 s after approval
(401, 'wrong audience') - same token sent to the billing server
(403, 'insufficient_scope: issues:write') - write an issue with a read-only token
(200, 'ok') - read issues at 299 s
(401, 'expired') - read issues at 300 s
(401, 'bad signature') - token with edited scope, old signature
```

Three points about the choices. The check order puts the signature first, because nothing in an unsigned token can be trusted, including its audience. The `403` for scope, unlike the `401` for the others, tells the client that more privilege might fix the problem. And the comparison uses `hmac.compare_digest`, a constant-time compare, so response timing does not leak how many characters of a signature matched.

When a request fails for scope, the MCP specification says the server should answer `403` with a `WWW-Authenticate` header carrying `error="insufficient_scope"`, the scopes needed for this operation and the resource metadata URL. The client should then compute the union of its previous scopes and the newly challenged ones, re-authorize, and retry no more than a few times before treating the failure as permanent [MCPAuth]. That keeps tokens narrow by default and widens them one operation at a time. The security guidance says to start with a minimal scope set of low-risk operations and elevate through targeted challenges, and warns against publishing every scope in `scopes_supported`, wildcard scopes such as `*` or `all`, and bundling unrelated privileges [MCPSec].

## 5. The flow, step by step

The MCP authorization specification (revision 2026-07-28, current as of November 2026) builds on OAuth. A protected MCP server acts as an OAuth **resource server**, the service that holds the data and checks tokens. The MCP client acts as an OAuth client; a **public client** is one that cannot keep a secret, such as an app on the user's machine. The authorization server issues tokens [MCPAuth]. The sequence:

1. The client sends a request with no token. The server replies **401** with a `WWW-Authenticate` header carrying a `resource_metadata` URL [RFC9728].
2. The client fetches that **protected resource metadata**, a JSON document that names the authorization servers for this resource. The client must check that the `resource` value in the document matches the URL it used, and discard the data if not [RFC9728].
3. The client discovers the authorization server's endpoints from its metadata.
4. The client opens the user's browser to the authorization server, with a PKCE code challenge, the `resource` parameter and the requested scope.
5. The user approves. The authorization server returns a code. The client exchanges the code, with the PKCE verifier and `resource`, for an access token.
6. The client sends the token in the `Authorization: Bearer` header on every request. The spec forbids putting a token in the URL query [MCPAuth].
7. The server validates the token on each request: it must have been issued for this server as its audience.

![[diagram: 09-consent-to-token | One grant, end to end: from an unauthenticated request to a validated token.]]

Two details defend against specific attacks. The **`resource` parameter** is required in both the authorization and the token request, so the issued token is bound to the intended server [MCPAuth]. **PKCE** binds the authorization code to the client that started the flow, so an intercepted code is useless [MCPAuthSec]. It has the client invent a one-time secret, the verifier, and send only its hash, the challenge, in the first request. The code exchange must include the verifier. The `S256` method is the hash $\text{BASE64URL}(\text{SHA256}(\text{verifier}))$, and a verifier should come from 32 random bytes encoded to a 43-character string [RFC7636]. The MCP specification requires clients to use `S256` when capable, and to refuse to proceed if the authorization server metadata does not list `code_challenge_methods_supported` [MCPAuthSec].

```python
import base64, hashlib, secrets

verifier  = base64.urlsafe_b64encode(secrets.token_bytes(32)).rstrip(b"=").decode()
challenge = base64.urlsafe_b64encode(hashlib.sha256(verifier.encode()).digest()).rstrip(b"=").decode()
print(len(verifier), len(challenge))
```

```text
43 43
```

The two strings differ on every run because the verifier is random; the lengths do not.

## 6. Two mistakes the spec forbids by name

**Token passthrough.** An MCP server accepts a token without checking that it was issued to that server, and forwards it to another service. The specification says servers must not accept any token not issued for them, and that if a server calls an upstream API it acts as an OAuth client there, using a separate token [MCPAuthSec]. Passthrough defeats rate limits and audit trails, because the downstream sees a different identity than the real caller [MCPSec].

**Confused deputy at the consent step.** An MCP proxy that uses one static client ID with a third-party authorization server, lets clients register dynamically and relies on a consent cookie can be tricked into skipping the user's consent, so an attacker's client receives an authorization code. The fix is per-client consent on the proxy's own page, before forwarding to the third party. The consent page must name the client, show the scopes and show the redirect URI, and resist forgery and framing [MCPSec].

Registration and redirects are the other family of attacks, and they are about who a client is. Client ID metadata documents prove control of a domain, but cannot prove which local process listens on a `localhost` redirect: an attacker can present a legitimate client's metadata URL and bind a local port, and the user sees the legitimate client's name. The countermeasures expected of authorization servers are warnings for localhost-only redirects and clearly displaying the redirect hostname [MCPAuthSec] [MCPSec]. Mix-up attacks, where a malicious authorization server induces a client to send a code to the wrong place, are addressed by recording the issuer before redirecting and checking the `iss` parameter on the response. The guidance notes that PKCE alone does not prevent this attack, and that resource indicators do not help when the attacker's server is the one intercepting [MCPSec]. Discovery URLs fetched from a server are themselves an SSRF vector: clients should block private and link-local address ranges, and avoid writing the IP validation themselves [MCPSec]. None of this is about models. All of it affects an agent that onboards new tool servers on a user's behalf, where a user may click through an unfamiliar consent screen. In the 2026-07-28 revision, dynamic client registration is described as deprecated, retained for compatibility, with client ID metadata documents preferred [MCPAuth].

## 7. The broker: proxy and mint

The flow above gets a token to the client. If the client is the agent's runtime and the agent runs untrusted code, the token is back in the dangerous place. An **access broker** is a separate process that sits outside the agent's sandbox. It holds the real secrets and applies policy. It works in one of two modes.

- **Proxy mode.** The agent calls the broker. The broker checks policy, records the decision, attaches the real credential and forwards the request. The agent never sees the secret. This also lets the broker inspect the request, as in the git example, where it checks the branch.
- **Mint mode.** The agent asks the broker for access. The broker checks policy and returns a narrow, short-lived token, for example by exchanging a broader credential for one limited to one audience and scope. The agent calls the resource directly.

![[diagram: 09-broker | The broker is outside the sandbox. In proxy mode it adds the secret. In mint mode it hands out a narrow token.]]

In zero trust vocabulary, the broker plays the roles of policy engine (decides, and logs the decision), policy administrator (establishes the path and generates the session credential) and policy enforcement point (enables, monitors and terminates the connection) [NISTZTA]. In proxy mode all three are in the broker. In mint mode the enforcement point moves to the resource server, which must check tokens as in section 4. The NIST tenet that access is granted per session, with trust evaluated before access, matches the per-task, short-lived grant.

### Token exchange as a request

In mint mode the exchange is a standard request. RFC 8693 defines a token endpoint request in which a client presents one token and asks for another. The parameters: `grant_type` set to `urn:ietf:params:oauth:grant-type:token-exchange`; `subject_token` and its type, the token for the party on whose behalf the request is made; optionally `actor_token`, the party that will act; the target as `resource` or `audience`; and `scope`. The response is an ordinary token response with `access_token`, `issued_token_type`, `token_type` and `expires_in` [RFC8693]. Two points matter for brokers. **Delegation is not impersonation.** With impersonation the new token makes the actor indistinguishable from the subject. With delegation the actor keeps its own identity and the token records that it acts for the subject, through the `act` claim [RFC8693]. For agents, delegation is nearly always what you want: a log that says "user-1, via agent-7" is accountable, and one that says "user-1" is not. And **the broker must authenticate itself**: the RFC warns that omitting client authentication would let anyone holding a compromised token exchange it for other tokens [RFC8693]. It also advises discretion in the breadth requested, since an authorization server is more likely to refuse a very broad request.

The code below is a small authorization server's token endpoint, signing with the demo HMAC key as before (the caveat of section 4 applies: a real server signs with an asymmetric key). The broker holds the user's broad token from the consent step and the agent's own identity token, and asks for one scope at one audience.

```python
import base64, hashlib, hmac, json, secrets, urllib.parse

KEY = secrets.token_bytes(32)                       # demo only: a real authorization server signs with an asymmetric key
def b64(b):   return base64.urlsafe_b64encode(b).rstrip(b"=").decode()
def unb64(s): return base64.urlsafe_b64decode(s + "=" * (-len(s) % 4))
def sig(body): return b64(hmac.new(KEY, body.encode(), hashlib.sha256).digest())
def issue(claims):
    body = b64(json.dumps(claims, separators=(",", ":")).encode()); return body + "." + sig(body)
def read(token):                                    # returns the claims, or None if the signature is bad
    body, s = token.split(".")
    return json.loads(unb64(body)) if hmac.compare_digest(s, sig(body)) else None

CLIENTS = {"broker-1": "broker-demo-secret"}        # the broker authenticates to the token endpoint
T0 = 1_000_000
GRANT = "urn:ietf:params:oauth:grant-type:token-exchange"
ACCESS = "urn:ietf:params:oauth:token-type:access_token"

def token_endpoint(body, client_id, client_secret, now):
    form = dict(urllib.parse.parse_qsl(body))
    if CLIENTS.get(client_id) != client_secret:   return 401, {"error": "invalid_client"}
    if form["grant_type"] != GRANT:               return 400, {"error": "unsupported_grant_type"}
    subject, actor = read(form["subject_token"]), read(form["actor_token"])
    if not subject or subject["exp"] <= now:      return 400, {"error": "invalid_request", "error_description": "bad subject_token"}
    if not set(form["scope"].split()) <= set(subject["scope"].split()):
        return 400, {"error": "invalid_scope", "error_description": "more than the subject token allows"}
    claims = {"iss": "https://as.example", "sub": subject["sub"], "act": {"sub": actor["sub"]},
              "aud": form["resource"], "scope": form["scope"], "exp": now + 300}
    return 200, {"access_token": issue(claims), "issued_token_type": ACCESS, "token_type": "Bearer", "expires_in": 300}

# What the broker holds: the user's broad token from the consent step, and the agent's own identity token.
user_token  = issue({"iss": "https://as.example", "sub": "user-1", "aud": "https://broker.example",
                     "scope": "issues:read issues:write billing:read", "exp": T0 + 3600})
agent_token = issue({"iss": "https://as.example", "sub": "agent-7", "aud": "https://broker.example", "scope": "", "exp": T0 + 3600})

def exchange(scope, secret="broker-demo-secret"):
    body = urllib.parse.urlencode({"grant_type": GRANT, "resource": "https://issues.example/mcp", "scope": scope,
                                   "subject_token": user_token, "subject_token_type": ACCESS,
                                   "actor_token": agent_token, "actor_token_type": ACCESS})
    return body, token_endpoint(body, "broker-1", secret, T0 + 10)

body, (status, resp) = exchange("issues:read")
print("request fields:", [p.split("=")[0] for p in body.split("&")])
print("response:", status, {k: v for k, v in resp.items() if k != "access_token"})
print("claims:", read(resp["access_token"]))
print("ask for more than the user token has:", exchange("issues:read admin:all")[1])
print("wrong client secret:", exchange("issues:read", secret="guess")[1])
```

```text
request fields: ['grant_type', 'resource', 'scope', 'subject_token', 'subject_token_type', 'actor_token', 'actor_token_type']
response: 200 {'issued_token_type': 'urn:ietf:params:oauth:token-type:access_token', 'token_type': 'Bearer', 'expires_in': 300}
claims: {'iss': 'https://as.example', 'sub': 'user-1', 'act': {'sub': 'agent-7'}, 'aud': 'https://issues.example/mcp', 'scope': 'issues:read', 'exp': 1000310}
ask for more than the user token has: (400, {'error': 'invalid_scope', 'error_description': 'more than the subject token allows'})
wrong client secret: (401, {'error': 'invalid_client'})
```

![[diagram: 09-exchange | The broker trades the user's broad token for a narrow one. Asking for more than the user holds, or presenting a wrong client secret, fails.]]

The new token has one audience, one scope, five minutes, the user as `sub` and the agent in `act`. The endpoint refuses a scope that the user's token lacks, so the broker cannot invent privilege, and it refuses an unauthenticated client. The token then passes the resource-server check of section 4 for `https://issues.example/mcp` and fails it for the billing server.

## 8. Authorization of the data itself

A token says what the agent may call. It does not say which rows, files or documents the user behind it may see. For an agent that searches company documents this is the larger risk: the retrieval step builds the model's context, and the model will use, summarize and may repeat anything placed in it. The rule is the one from the injection lecture applied to data: the model cannot be the access control. A prompt that says "do not reveal salaries" is a request to a component that can be talked out of it. Retrieval must not return what the user may not see.

### Relationships, not just lists

Per-document access lists do not scale and do not handle groups. Google's Zanzibar paper describes the model behind many systems. Access control lists are collections of **relation tuples**, written `object#relation@user`, where the user can itself be a userset, `object#relation`, so groups nest. Its examples: `doc:readme#owner@10`, `group:eng#member@11` and `doc:readme#viewer@group:eng#member`, which says members of `group:eng` are viewers of `doc:readme` [Zanzibar]. A check asks whether a user has a relation to an object and follows the usersets. The paper reports a system serving trillions of access control lists and millions of authorization requests per second, with 95th-percentile latency under 10 milliseconds, as Google's own figures from three years of production use, and notes that search results often require tens to hundreds of checks [Zanzibar].

### Filter inside the search

There are three places to apply the check. The code below builds a tiny index of six documents with a toy embedding (a hashed bag of words, which is only a stand-in for a real model), stores the permissions as tuples, and compares them. The query is "engineering salary and bonus pool" from Ana, who is in engineering and not in HR. It is a model of the pattern and not of any product: the embedding is crude, so read the rank order as an illustration.

```python
import re, zlib
import numpy as np

DOCS = {
    "handbook-1": "vacation policy employees get 25 days of paid vacation per year",
    "handbook-2": "expense policy meals are reimbursed up to 40 dollars per day",
    "eng-1":      "engineering vacation freeze for the release starts on 1 december",
    "payroll-1":  "payroll the engineering director salary is 210000 dollars per year",
    "payroll-2":  "payroll the engineering bonus pool is 90000 dollars this quarter",
    "legal-1":    "legal hold the vendor dispute with acme must not be discussed outside legal",
}
# Relation tuples in Zanzibar's notation: object # relation @ user-or-userset.
TUPLES = [("doc:handbook-1", "viewer", "group:all#member"), ("doc:handbook-2", "viewer", "group:all#member"),
          ("doc:eng-1", "viewer", "group:eng#member"), ("doc:payroll-1", "viewer", "group:hr#member"),
          ("doc:payroll-2", "viewer", "group:hr#member"), ("doc:legal-1", "viewer", "group:legal#member"),
          ("group:all", "member", "group:eng#member"), ("group:all", "member", "group:hr#member"),
          ("group:all", "member", "group:legal#member"),
          ("group:eng", "member", "user:ana"), ("group:hr", "member", "user:hal"), ("group:legal", "member", "user:lee")]

def check(user, relation, obj):                      # may this user have this relation to this object?
    for o, r, u in TUPLES:
        if (o, r) == (obj, relation) and (u == "user:" + user or ("#" in u and check(user, u.split("#")[1], u.split("#")[0]))):
            return True
    return False

def embed(text, dim=64):                             # a toy embedding: hashed bag of words, unit length
    v = np.zeros(dim)
    for w in re.findall(r"\w+", text): v[zlib.crc32(w.encode()) % dim] += 1
    return v / np.linalg.norm(v)
VEC = {d: embed(t) for d, t in DOCS.items()}

def search(query, k, allowed=None):                  # allowed=None: no filter; else only these ids are even scored
    q = embed(query); pool = DOCS if allowed is None else allowed
    return sorted(pool, key=lambda d: -float(q @ VEC[d]))[:k]

def allowed_for(user): return {d for d in DOCS if check(user, "viewer", "doc:" + d)}

query = "engineering salary and bonus pool"
print("no filter           :", search(query, 3))
print("post-filter (ana)   :", [d for d in search(query, 3) if d in allowed_for("ana")])
print("pre-filter  (ana)   :", search(query, 3, allowed_for("ana")))
print("pre-filter  (hal)   :", search(query, 3, allowed_for("hal")))

queries = [query, "vacation", "legal dispute with acme", "expense meals", "salary"]
def leaks(fn): return [(u, q, d) for u in ("ana", "hal", "lee") for q in queries for d in fn(u, q) if not check(u, "viewer", "doc:" + d)]
print("leak test over 3 users x %d queries, no filter :" % len(queries), len(leaks(lambda u, q: search(q, 4))), "leaked results")
print("leak test over 3 users x %d queries, pre-filter:" % len(queries), len(leaks(lambda u, q: search(q, 4, allowed_for(u)))), "leaked results")

# Deletion has to reach what was derived from the document: a summary, a memory, a trace.
DERIVED = {"summary-7": ["payroll-1", "handbook-1"], "memory-3": ["payroll-2"], "memory-4": ["eng-1"]}
TRACES = [{"run": "r1", "retrieved": ["payroll-1", "eng-1"]}, {"run": "r2", "retrieved": ["handbook-2"]}]
def delete_doc(doc):
    DOCS.pop(doc); VEC.pop(doc)
    gone = [k for k, src in DERIVED.items() if doc in src]
    for k in gone: DERIVED.pop(k)                        # drop (or queue for regeneration) everything built from it
    for t in TRACES: t["retrieved"] = [d if d != doc else "[deleted]" for d in t["retrieved"]]
    return gone
print("delete payroll-1 ->", delete_doc("payroll-1"), "| derived left:", sorted(DERIVED), "| traces:", TRACES[0]["retrieved"])
```

```text
no filter           : ['payroll-2', 'payroll-1', 'handbook-1']
post-filter (ana)   : ['handbook-1']
pre-filter  (ana)   : ['handbook-1', 'eng-1', 'handbook-2']
pre-filter  (hal)   : ['payroll-2', 'payroll-1', 'handbook-1']
leak test over 3 users x 5 queries, no filter : 24 leaked results
leak test over 3 users x 5 queries, pre-filter: 0 leaked results
delete payroll-1 -> ['summary-7'] | derived left: ['memory-3', 'memory-4'] | traces: ['[deleted]', 'eng-1']
```

![[diagram: 09-retrieval-filter | Where the access filter runs in retrieval, with the three results from the example.]]

Read the four lines. With no filter, the top three include both payroll documents, so the model would be handed Hal's data on Ana's request, and any instruction to withhold it is the only barrier. Filtering after the search is safe, but only one result survives: the search spent its slots on documents Ana cannot see, and good allowed documents that ranked just below were never considered. Filtering inside the search scores only allowed documents and returns the full top three, with no payroll document in them. That is the pattern to build: compute the set of documents the user may see (or push an equivalent filter into the index query) and apply it before ranking. The leak test turns the design into something a machine checks: for each user and a set of queries, assert that every returned document passes the check, and see 24 leaks without the filter and none with it. Keep that test in the suite for every change to the index or the permissions.

The filter is only as good as its inputs. Microsoft's documentation for security trimming in Azure AI Search is explicit about the application-managed pattern: the application must authenticate users, obtain trusted principal and grant values, apply the filter to every query and prevent bypasses [AzureTrimming]. In an agent that means the user's identity for the filter comes from the broker's verified token, never from text the model produced, and a tool that searches takes no "user" argument from the model. The second hazard is staleness. Zanzibar names the "new enemy" problem: if you remove someone from a folder and then add new documents to it, a check against a stale copy of the permissions may still let them in, so checks must be evaluated at least as fresh as the content they protect, which the paper does with an opaque consistency token called a zookie [Zanzibar]. If your permissions are copied into the search index, expect that window and bound it, and recheck on read for sensitive documents.

### Deletion has to follow the data

When a document is deleted, or a user's access is removed, the original is the easy part. The agent system has made copies: embeddings in the index, chunks, summaries that mention it, memories extracted from it, and traces that recorded what was retrieved. The last lines of the example show the shape of the answer: keep **lineage**, a record of which stored items were derived from which source, so deletion can find the summary and the memories and drop or regenerate them, and redact the trace entries. Without lineage you cannot answer "where did this document go?". Run the same step for revoked access: a summary written from a document the user could see yesterday is not something they may keep seeing today. The memory lecture covers forgetting policies in general. The authorization view is that every derived item inherits the access rule of its most restricted source.

## 9. Policy: models and engines

A policy answers one question: can this principal take this action on this resource, in this context? Three models give three ways to write the answer.

- **Role-based (RBAC).** Permissions attach to roles and roles to users. Simple to audit, coarse: it cannot say "refunds up to 50".
- **Attribute-based (ABAC).** NIST defines it as authorization determined by evaluating attributes of the subject, the object, the requested operation and sometimes the environment against policy [NISTABAC]. It can say "same department" or "only while a user is present".
- **Relationship-based (ReBAC).** Access follows relations in a graph, as in the tuples above: viewer of this folder, member of this group. Natural for documents, sharing and hierarchies.

Real systems mix them. The practical question is where the decision lives. Scattered `if` statements are hard to audit, so engines separate the decision from the enforcement. Open Policy Agent decouples policy decision-making from enforcement: the software queries the engine with structured data, such as JSON, as input, and policies are written in a declarative language called Rego [OPA]. Cedar describes policies as statements that permit or forbid which principals may perform which actions on which resources, with optional conditions on attributes and context, and it fixes the combining rules: the default is deny, a request is allowed only if some permit policy is satisfied, and any satisfied forbid policy overrides every permit [Cedar]. The Cedar documentation adds that the response lists the determining policies, so every decision can be explained.

The code below is a toy engine with Cedar's decision rules, written by me to show the rules and not to replace a real engine. It encodes the three models in four policies: a role with a limit (RBAC), a department match (ABAC), a forbid for spending when no user is present, and a forbid for a tag.

```python
"""A toy policy engine with Cedar's decision rules: default deny, a satisfied forbid always wins, permits are the only way in."""
POLICIES = [
    ("P1", "permit", lambda p, a, r, c: "support" in p["roles"] and a == "refund" and r["amount"] <= 50),            # RBAC plus a limit
    ("P2", "permit", lambda p, a, r, c: a == "read" and r["dept"] == p["dept"]),                                    # ABAC: same department
    ("P3", "forbid", lambda p, a, r, c: a == "refund" and not c["user_present"] and c["actor"] == "agent"),         # no spending while headless
    ("P4", "forbid", lambda p, a, r, c: r.get("tag") == "legal-hold" and "legal" not in p["roles"]),                # a tag blocks everyone else
]

def decide(principal, action, resource, context):
    hits = [(pid, effect) for pid, effect, test in POLICIES if test(principal, action, resource, context)]
    forbids = [pid for pid, e in hits if e == "forbid"]
    if forbids: return "Deny", forbids                                  # a forbid overrides any permit
    permits = [pid for pid, e in hits if e == "permit"]
    return ("Allow", permits) if permits else ("Deny", [])              # no permit: default deny

ana = {"id": "ana", "roles": ["support"], "dept": "support"}
live, headless = {"user_present": True, "actor": "agent"}, {"user_present": False, "actor": "agent"}
cases = [("refund 30, user present",       ana, "refund", {"amount": 30},  live),
         ("refund 30, nobody present",     ana, "refund", {"amount": 30},  headless),
         ("refund 80, user present",       ana, "refund", {"amount": 80},  live),
         ("read a support doc",            ana, "read",   {"dept": "support"}, live),
         ("read a legal-hold support doc", ana, "read",   {"dept": "support", "tag": "legal-hold"}, live),
         ("delete anything",               ana, "delete", {"dept": "support"}, live)]
for name, p, a, r, c in cases:
    print("%-30s -> %s" % (name, decide(p, a, r, c)))
```

```text
refund 30, user present        -> ('Allow', ['P1'])
refund 30, nobody present      -> ('Deny', ['P3'])
refund 80, user present        -> ('Deny', [])
read a support doc             -> ('Allow', ['P2'])
read a legal-hold support doc  -> ('Deny', ['P4'])
delete anything                -> ('Deny', [])
```

Three properties make a policy useful, and the engine shows them. Default deny: a new tool or action gets nothing until someone writes a permit (the last line). Explainable: each answer names its determining policies, which is what an audit record needs. And context counts: the same refund is allowed with a user present and denied without, so the policy, not the prompt, decides when an unattended agent may spend. The decision is the dynamic, per-request one that zero trust describes, and it is where the broker consults policy before it mints or forwards [NISTZTA]. Log each decision with a correlation ID that ties the grant to the tool call that caused it [MCPSec].

A last distinction: **authorization of the call** (may this agent invoke the refund tool?) and **authorization of the data** (may this user see this document?) are different checks with different inputs. The first is usually a small policy over actions; the second is a relationship or attribute check over many objects, at search time. An agent platform needs both.

## 10. Agents with no user present

A scheduled agent runs at 3 a.m. Nobody is there to click a consent page. How does it authenticate, and for whom does it act? There are three cases, and mixing them up is the common mistake. The design below is mine, built on the standards cited.

**It acts as itself.** Some work belongs to the agent's own service: reading its own queue, writing its own report. The OAuth **client credentials grant** fits: the client authenticates to the authorization server and receives a token for resources under its own control, or those of another owner previously arranged. It may be used only by confidential clients, those that can keep a secret [RFC6749]. For the client to authenticate without a stored password, **workload identity** helps. SPIFFE gives each workload a name, a SPIFFE ID, carried in a verifiable document, an SVID (an X.509 certificate or a JWT), which the standard likens to a passport. Workloads fetch their SVIDs from a local Workload API, typically over a Unix socket, without carrying a secret of their own [SPIFFE]. The agent's token should carry the agent's identity as `sub`, with no user.

**It acts for a user, from earlier consent.** A nightly digest of one user's issues needs that user's data. The user consented once, to a narrow scope. The broker holds the grant, as a refresh token that rotates, and mints short access tokens from it. That is only acceptable when the grant is narrow, revocable and logged, and when policy limits what a headless run may do. The policy of section 9 does this: reads yes, spending no, whenever `user_present` is false.

**It needs a person for one action.** The 3 a.m. run finds an invoice to pay. Do not widen its standing grant. Ask the user out of band. OpenID Connect **Client-Initiated Backchannel Authentication (CIBA)** is built for this: the client starts an authentication of a user it can identify, with no interaction on the device where the client runs, and the authorization server asks the user on a separate authentication device, such as a phone. The client then gets the tokens by polling, by a ping notification, or by a push to a registered callback. The request returns an `auth_req_id` that needs at least 128 bits of entropy, and an optional `binding_message` is shown on both devices so the user can tie the prompt to the action [CIBA]. This is the same shape as the pause-for-approval state of the next lecture, with the standard supplying the channel, and the approval can be a rich, specific request (section 11).

![[diagram: 09-headless | An agent with no user present: three ways it can hold authority.]]

What not to do is store a user's session token or password for the job. It has none of the narrowing of the previous sections, and it works for far longer than the task.

## 11. Consent: granularity, fatigue, and asking later

Two forces pull apart. Narrow grants limit damage, but each new grant needs a human decision. The MCP guidance describes the tension: lists of excessive scopes cause users to decline, while broad grants raise the cost of a leak and make revocation disruptive [MCPSec]. It recommends progressive elevation: a minimal initial set, and step-up on first use of a privileged operation, with the elevation logged with correlation IDs [MCPSec]. Per-action prompts decay with volume, as Anthropic's own approval data shows (lecture 07 gives the figure) [Contain].

A scope string such as `files:write` is coarse. RFC 9396 adds an `authorization_details` parameter that carries structured, fine-grained requests, with motivating examples such as "transfer 45 Euros to Merchant A" [RFC9396]. The authorization server and resource server enforce the detail together, and the consent screen can show the real action. For an agent that proposes a specific, consequential action, this is the right shape, and it is what a CIBA `binding_message` can display on the user's phone: ask for one action and approve one action. There is no settled answer on whether users read these screens; the sources here do not measure it. The MCP guidance also lists what the consent page of a proxy must show: the client's name, the specific third-party scopes and the registered redirect URI [MCPSec].

## 12. Lifetimes, refresh and revocation

A short lifetime is the dependable control. Revocation depends on the resource server finding out. A token that is validated locally, by signature and expiry alone, stays valid until it expires, even if the grant was withdrawn. To act sooner, a resource server must ask the authorization server. Token introspection, which RFC 9449 refers to, is the standard way for a protected resource to query the active state of a token [RFC9449]. That costs a network call per request, or a cache with a staleness window, which is the same trade as the permission cache of section 8.

Refresh tokens add a second asset: the MCP specification says clients must keep them confidential and authorization servers must rotate them for public clients, and that servers should not advertise `offline_access` in their scope challenges or metadata, because refresh tokens are not a resource requirement [MCPAuth] [MCPAuthSec]. For an agent that runs for a long time, the choice between re-issuing short tokens through the broker and holding a refresh token somewhere is a real design decision. Keep refresh tokens in the broker.

## 13. Where secrets leak, and the broker as a target

Agents produce transcripts, logs, traces and saved run state. The MCP guidance names log leakage and memory scraping as ways broad tokens are stolen [MCPSec]. One agent SDK warns that serialized run state contains the application context, and that secrets should not be placed there unless you intend them to travel with the state [OpenAIAgents]. The rule that follows: a token that the model can read can end up in a tool call, a log and a memory. Keep credentials out of the model's context, and where possible out of the agent process. Store the broker's own secrets in a secrets manager and prefer dynamic, short-lived credentials to long-lived keys; that advice is my judgment and is not drawn from the sources here. Review for the usual red flags: personal access tokens in environment variables, tokens in traces or memory, and wildcard scopes.

A broker concentrates secrets. If it is compromised, the attacker holds every credential it manages. Four mitigations follow from the sources and from the principle of the smallest trusted component. Keep the broker small and separate from the agent process. Give it narrow upstream credentials too. Log every decision, since the accountability benefit is the main thing the broker adds [MCPSec]. And do not let the agent talk to the broker in free text: the request format should be a typed, validated schema, so that an injected instruction cannot persuade it. That last point is a design inference, not a quotation from a source.

The log needs a shape. A record per decision that can be joined to the tool call is enough to answer "who did what, on whose behalf, and why was it allowed". This is my suggested schema, not a standard:

```json
{
  "time": "2026-11-25T03:00:04Z",
  "correlation_id": "call-8841",
  "subject": "user-1",
  "actor": "agent-7",
  "operation": "issues.read",
  "audience": "https://issues.example/mcp",
  "scope": "issues:read",
  "decision": "Allow",
  "determining_policies": ["P2"],
  "grant_id": "grant-319",
  "token_id": "jti-5d2f",
  "user_present": false
}
```

Record the token's identifier and never the token. Keep the correlation ID the same as the tool call's span in the trace of lecture 10, and treat the log itself as sensitive.

## Worked example

A user approves an agent to read issues from one tracker. The authorization server mints a token for audience `https://issues.example/mcp`, scope `issues:read`, lifetime 300 seconds, subject `user-1`, with `agent-7` in the `act` claim (the delegation marker defined in RFC 8693 [RFC8693]). The broker obtains it by the exchange of section 7. A resource server then handles six requests on a fake clock, with $T_0$ the issue time. The code is in section 4. Computed results:

| Request | Result |
|---|---|
| Read issues at $T_0 + 10$ s | 200 ok |
| Same token sent to `https://billing.example/mcp` | 401 wrong audience |
| Write an issue with the read-only token | 403 `insufficient_scope: issues:write` |
| Read issues at $T_0 + 299$ s | 200 ok |
| Read issues at $T_0 + 300$ s | 401 expired |
| Token body edited to add `issues:write`, old signature | 401 bad signature |

Now the size of what a leak exposes. Define exposure as scope-minutes: the number of operations the token allows times the minutes it works. This token: $1 \times 5 = 5$. A broad token with 40 scopes valid for an hour: $40 \times 60 = 2400$. The narrow token exposes $2400 / 5 = 480$ times less. This is a rough illustration and not a standard metric, and it treats all scopes as equal, which they are not: one broad write scope can be worse than forty read scopes. The direction is real, since each axis multiplies, but weigh a token by what its scopes can do, not by how many there are.

## Limits and open questions

**What is required, and what is only recommended.** Read the verbs. The MCP specification says authorization is optional. For HTTP transports implementations should follow it. For `stdio` they should not, and credentials come from the environment. Servers must implement protected resource metadata and must validate that a token was issued for them. Clients must use PKCE and the `resource` parameter [MCPAuth]. Anything not in a MUST is a design choice you own, and agent systems often sit in the gaps. The biggest gap for agents is the environment-credential path: it is explicitly sanctioned for local `stdio` servers and it is ambient authority.

**Agent identity.** The vendor report's closing thoughts on identity are an admission of an open question: should an agent be a principal with its own identity, or an extension of the user that inherits their permissions? They suggest the answer may be a blend, and that cross-platform agent identity needs shared standards [Contain]. The token's `sub` and `act` claims are the current vocabulary for the blend. Whether services actually log or enforce on `act` is up to each service.

**What this lecture models and what it does not.** The HMAC resource server and token endpoint are demos with a shared key and must not be copied into a real system. The retrieval example uses a toy embedding and six documents, so it shows the pattern and not the quality of any search. The policy engine imitates Cedar's rules and is not Cedar. The headless design and the audit schema are mine. The figures about Zanzibar are the authors' own, from Google's production use.

**Open.** How well permission checks scale to retrieval over millions of documents, whether filtering inside an approximate nearest-neighbor index costs recall, and how fresh a permission cache must be are engineering questions the sources here do not answer. Measure them on your index. And whether users read rich authorization requests is an empirical question not settled here.

## In practice

**The test that matters most for retrieval.** For every user in a fixture and a set of queries, assert that every returned document passes the permission check. Run it for each index or permission change. A single leak fails the build.

**Code review: where does the user identity come from?** In a search or data tool, the identity must come from the verified token the broker holds, not from a model-supplied argument. A tool with a `user_id` parameter that the model fills is a finding.

**Review red flags.** Personal access tokens in environment variables. Tokens in traces, logs, memory or run state. Wildcard scopes. A refresh token outside the broker. A scheduled job running as a person's session. A policy with no default deny.

**Checks to write.** Send each token to the wrong server, with the wrong scope, and after expiry, and assert the status codes. Ask the exchange for more scope than the subject token has and assert `invalid_scope`. Run the policy cases of section 9 as a table test, including the no-user-present case.

**Metrics.** Denials by policy and by reason, grants by scope, token lifetimes at issue, exchange failures, step-up challenges per run, and retrieval filter hit rate (how often the filter removed candidates). A sudden rise in denials is either an attack or a broken policy.

**Common mistakes.** Putting the access rule in the prompt. Filtering after the top-k and calling it safe. Deleting the document and keeping the summary. Using impersonation so logs lose the agent. Storing a user's session for a nightly job. Widening a standing grant instead of asking out of band. Using the HMAC demo as a server.

**A short checklist.**

1. The agent never holds a credential that works outside one audience and a few operations.
2. Every token has an audience, a scope and an expiry of minutes.
3. Resource servers check signature, audience, expiry and scope in that order, and never forward a token they received.
4. Elevate scope one operation at a time, and log each elevation.
5. Real secrets and refresh tokens live in a component the agent cannot read.
6. Use delegation, not impersonation, so logs show both user and agent.
7. Filter retrieval by the user's access inside the search, and make deletion follow lineage.
8. Keep policy default-deny and explainable, and let context such as user presence decide.
9. For unattended runs: its own identity, a narrow earlier grant, or an out-of-band approval, never a stored session.
10. Test it: wrong server, wrong scope, expiry, a leak test, and the policy table.

## Explain it back

<details><summary>Explain to a colleague what the four properties of a narrow token are, and why a resource server must check the audience on every request.</summary>A good explanation covers:
- audience, scope, lifetime and holder, with how each is expressed
- the hotel-card analogy and where it breaks: the token is checked on every request by whoever receives it
- the six requests of the worked example and which check each one fails
- token passthrough and what it defeats: audit trails and rate limits
- DPoP and why the key must live in the broker and not in the sandbox</details>

<details><summary>Explain how a broker gives an agent narrow access, in both modes, and what a token exchange request contains.</summary>A good explanation covers:
- proxy mode, where the agent never sees the secret and the broker can inspect the request
- mint mode, where the broker returns a narrow, short-lived token for one audience
- the exchange request: grant type, subject token, actor token, resource or audience, scope, and client authentication
- delegation with the `act` claim, and why impersonation loses accountability
- the token endpoint refusing more scope than the subject token holds</details>

<details><summary>Explain how you stop an agent that searches company documents from retrieving what the user may not see, and what deletion must reach.</summary>A good explanation covers:
- the model is not the access control, so withholding by prompt is not a defense
- relation tuples and usersets, and a check against the user's verified identity
- filter inside the search, not after the top-k, with the example's three results
- the leak test across users and queries, and the stale-permissions window from the new enemy problem
- deletion by lineage across embeddings, summaries, memories and traces</details>

<details><summary>Explain how an agent authenticates and acts at 3 a.m. with no user present.</summary>A good explanation covers:
- the three cases: its own authority, a narrow earlier grant, and a person asked out of band
- client credentials and workload identity for the first
- a stored narrow grant, rotated refresh tokens in the broker, and policy that forbids spending without a user, for the second
- CIBA: authentication on a separate device, polling or notification, the `auth_req_id` and the binding message, for the third
- what not to do: store a user's session or password</details>

## Interview questions

<details><summary>Warm-up: what is the difference between authentication and authorization when an agent acts for a user?</summary>

**Model answer.** Authentication asks who is acting, and authorization asks what that party may do. With an agent there are three parties: the user whose data it is, the agent acting for them, and the service that holds the data. The identities must stay separate so the service can tell "the user, through this agent" from "the user directly" and a log can say which. In tokens that is `sub` for the user and `act` for the agent. Zero trust adds that access is granted per session with least privilege, and that authorization to one resource does not carry to another.

**Common weak answer.** "The agent logs in as the user." That is impersonation. It makes the agent indistinguishable from the user, so nothing can be audited or limited separately.

**Follow-up.** *Why does it matter that the service can tell them apart?* So that policy can treat an agent differently, for example forbidding spending when no user is present, and so that logs say who did what.</details>

<details><summary>Walk through the MCP authorization flow starting from a 401.</summary>

**Model answer.** The client calls with no token and gets a 401 with a `WWW-Authenticate` header that carries a `resource_metadata` URL. It fetches the protected resource metadata, checks that the `resource` value matches the URL it used, and reads the authorization server from it. It discovers that server's endpoints, then sends the user's browser to authorize with a PKCE challenge, the `resource` parameter and the scope. The user approves and the server returns a code. The client exchanges the code with the PKCE verifier and `resource` for an access token, and sends it as a bearer token on every request, never in the URL. The resource server validates audience, expiry and scope each time. PKCE protects the code, and `resource` binds the token to the server.

**Common weak answer.** "Redirect to the login page and store the token." It skips discovery, the audience binding and PKCE, which are what make the flow safe.

**Follow-up.** *What does the server return when the scope is too narrow?* A 403 with `insufficient_scope`, the needed scopes and the metadata URL, and the client re-authorizes with the union of scopes and retries a few times at most.</details>

<details><summary>Why must a resource server check the audience, and what is token passthrough?</summary>

**Model answer.** A token is meant for one service. If a server accepts any validly signed token, a token issued for the issues server works at billing, so one leak opens everything. RFC 9700 says every resource server is obliged to verify, for each request, that the token was meant for it. Token passthrough is an MCP server accepting a token not issued to it and forwarding it to another service. The specification forbids it: a server that calls an upstream API acts as an OAuth client there with its own token. Passthrough also defeats audit trails and rate limits, because the downstream sees the wrong identity. In the demo, the same token sent to billing returned 401 wrong audience.

**Common weak answer.** "The signature is valid, so the token is fine." A valid signature says who issued it, not who it is for.

**Follow-up.** *Where in the check order does the audience go?* After the signature, because nothing in an unsigned token can be trusted, and before expiry and scope.</details>

<details><summary>Delegation versus impersonation: what is the act claim, and what does a token exchange request look like?</summary>

**Model answer.** With impersonation the new token makes the actor look like the subject. With delegation the actor keeps its own identity and the token records that it acts for the subject, through the `act` claim, so a log says "user-1, via agent-7". A token exchange is a POST to the token endpoint with `grant_type` set to the token-exchange URN, a `subject_token` with its type, optionally an `actor_token`, the target as `resource` or `audience`, and `scope`. The response is a normal token response with `access_token`, `issued_token_type`, `token_type` and `expires_in`. The broker must authenticate itself, because without client authentication anyone with a compromised token could exchange it. In my demo the endpoint refused a scope the user's token lacked with `invalid_scope`.

**Common weak answer.** "The agent uses the user's token directly." It is a bearer token with the user's full reach, and nothing in it names the agent.

**Follow-up.** *What stops the broker from inventing privilege?* The authorization server checks that the requested scope is within the subject token's scope and the client is authenticated.</details>

<details><summary>Design least-privilege access for an agent that uses GitHub and Slack on a user's behalf.</summary>

**Model answer.** Keep real credentials in a broker outside the agent's sandbox. For GitHub, proxy mode fits: the agent calls the broker, which checks policy, for example that a push goes to the configured branch, attaches the real token and forwards, so the agent never sees it. For a service the agent must call directly, use mint mode: exchange the user's grant for a token with one audience, one scope and a few minutes, with the agent in the `act` claim. Policy is a default-deny table per operation, with a human step-up for writes. Narrow upstream credentials, typed requests to the broker, a decision log with correlation IDs, and refresh tokens that never leave the broker. Test with the wrong server, wrong scope and expiry.

**Common weak answer.** "Give the agent an OAuth token with the scopes it might need." Scopes it might need is wildcard thinking, and a token in the agent's environment is ambient authority.

**Follow-up.** *What can proxy mode do that mint mode cannot?* Inspect the actual request before it is sent, such as the branch or the amount, at the cost of being in the data path.</details>

<details><summary>The agent searches company documents. How do you stop it from retrieving documents the user may not see?</summary>

**Model answer.** Never rely on the model to withhold. Enforce the access check in retrieval, with the user's identity taken from the verified token, not from a model argument. Represent permissions as relations, as in Zanzibar's tuples with groups as usersets, compute the set of documents the user may see, and apply it inside the search so only allowed documents are ranked. Filtering after the top-k is safe but wastes slots: in my example only one result survived against three. Write a leak test that runs many users and queries and asserts every result passes the check, and keep it in the suite. Watch permission staleness, since a stale copy can show new content to someone just removed, and make deletion follow lineage into summaries, memories and traces.

**Common weak answer.** "Tell the model not to reveal restricted documents." Hostile or confused input can talk it out of that, and the document is already in its context.

**Follow-up.** *What is the new enemy problem?* Applying an old permission state to new content, so someone removed from a folder can still see documents added afterward, which Zanzibar prevents by making checks at least as fresh as the content.</details>

<details><summary>RBAC, ABAC or relationship-based access? Where does a policy engine fit?</summary>

**Model answer.** RBAC attaches permissions to roles: simple to audit, coarse. ABAC evaluates attributes of the subject, resource, action and environment, so it can express "same department" or "only with a user present". ReBAC follows relations in a graph, which suits documents, folders and groups. Real systems combine them. A policy engine separates the decision from the enforcement point: the application sends structured input such as principal, action, resource and context, and the engine answers using policy as data. Cedar's rules are good defaults: deny unless a permit matches, and any matching forbid overrides every permit, and the response names the determining policies. The broker is the enforcement point, and every decision is logged with a correlation ID.

**Common weak answer.** "Use RBAC, it is simplest." It cannot express limits or context, which is exactly what agents need.

**Follow-up.** *Why does default deny matter for agents?* New tools and actions appear often, and a missing rule should mean no access, not access.</details>

<details><summary>A scheduled agent runs at 3 a.m. with no user present. How does it authenticate?</summary>

**Model answer.** Separate three cases. If it acts as itself, it uses its own identity: the client credentials grant, with workload identity such as a SPIFFE SVID so no stored password is needed, and a token whose subject is the agent. If it acts for a user, it uses a narrow grant the user gave earlier, held in the broker as a rotated refresh token, with short access tokens, and a policy that forbids spending or destructive actions while no user is present. If it needs a sensitive action, it asks the user out of band with CIBA: the authorization server prompts the user on another device, the agent polls or is notified, and the binding message shows what is being approved. Never store a user's session or password for the job.

**Common weak answer.** "Use a long-lived API key for the job." It has no audience, scope or lifetime narrowing, and it is ambient authority in a place nobody is watching.

**Follow-up.** *Why is CIBA a good fit here?* The agent can identify the user but cannot interact with them on its own device, and CIBA authenticates the user on a separate device.</details>

## Check yourself

<details><summary>Why is giving the agent the user's API key worse than giving it a token from an authorization server?</summary>The key has no audience, scope or lifetime limits and works wherever the user's account works. A fooled agent can use it for anything, indefinitely. A token can be limited to one service, a few operations and a few minutes, and can be revoked without changing the user's own credentials.</details>

<details><summary>A client gets a token for server A. Server B receives that token. What must B do?</summary>Reject it. A resource server must check that the token was issued specifically for it as the audience. Accepting tokens meant for other services breaks a basic OAuth boundary, and forwarding them downstream is the token passthrough anti-pattern the specification forbids.</details>

<details><summary>What does PKCE protect against, and what does the `resource` parameter protect against?</summary>PKCE protects the authorization code. Only the client holding the secret verifier can exchange the code, so an intercepted code is useless. The `resource` parameter binds the issued token to the target server, so a token requested for one service cannot be used successfully at another.</details>

<details><summary>In proxy mode, what can the broker do that mint mode cannot?</summary>It can inspect the actual request before it is sent: the destination, the operation, the branch or amount. In mint mode the agent calls the resource directly, so the resource's own checks and the token's claims are the only limits. Proxy mode puts the broker in the data path, which adds latency and a component that must be trusted and kept small.</details>

<details><summary>A token has a 300-second lifetime. An attacker steals it at second 120. How long can it be used, if nothing else is done?</summary>For another 180 seconds, until it expires, and only for its audience and scope. Short lifetimes bound the exposure without needing the revocation to be instant. Sender-constraining would make a stolen token useless to the attacker unless they also hold the key.</details>

## References
