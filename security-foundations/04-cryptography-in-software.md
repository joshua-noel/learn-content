---
format: 2
course: security-foundations
order: 4
slug: cryptography-in-software
title: Cryptography in software
promise: Choose the right tool among hashes, MACs, encryption, signatures and TLS by asking who can verify or decrypt what, use each one through a maintained library, and recognize the classic misuses before they ship.
visibility: public
video: false
minutes: 58
objectives:
  - State what a hash, a MAC, authenticated encryption and a signature each promise, and who can check or open each one.
  - Store passwords with Argon2id at the OWASP minimum settings, and explain with measured numbers why a fast hash is the wrong tool.
  - Build a link that cannot be edited using an HMAC, check the tag before anything else, and explain why hash(key + message) is not a MAC.
  - "Explain why a nonce must never repeat under one key, and design record encryption so that a repeat cannot happen: a data key per record, a master key held elsewhere, associated data and a way to rotate."
  - List what a TLS client verifies, and say what is lost when certificate and hostname verification are switched off.
prerequisites: [assets-and-threat-models, authentication-and-authorization, least-privilege]
sources:
  - { id: RFC9846, title: "RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3 (July 2026; obsoletes RFC 8446)", url: "https://www.rfc-editor.org/rfc/rfc9846.html", used_for: "goals; the handshake messages; CertificateVerify as a signature and Finished as a MAC; forward secrecy with respect to long-term keys; 0-RTT weaker properties" }
  - { id: RFC9525, title: "RFC 9525: Service Identity in TLS (November 2023)", url: "https://www.rfc-editor.org/rfc/rfc9525.html", used_for: "verifying the identity of a service against a presented identifier such as a subjectAltName DNS name" }
  - { id: RFC5116, title: "RFC 5116: An Interface and Algorithms for Authenticated Encryption (January 2008)", url: "https://www.rfc-editor.org/rfc/rfc5116.html", used_for: "AEAD inputs; nonce distinctness requirement; consequences of GCM nonce reuse" }
  - { id: RFC8439, title: "RFC 8439: ChaCha20 and Poly1305 for IETF Protocols (June 2018)", url: "https://www.rfc-editor.org/rfc/rfc8439.html", used_for: "ChaCha20-Poly1305 as an AEAD algorithm; consequence of a repeated nonce" }
  - { id: RFC2104, title: "RFC 2104: HMAC: Keyed-Hashing for Message Authentication (February 1997)", url: "https://www.rfc-editor.org/rfc/rfc2104.html", used_for: "HMAC as a message authentication mechanism built from a hash function and a shared secret key" }
  - { id: RFC8032, title: "RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA) (January 2017)", url: "https://www.rfc-editor.org/rfc/rfc8032.html", used_for: "Ed25519 key and signature sizes" }
  - { id: RFC9106, title: "RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications (September 2021)", url: "https://www.rfc-editor.org/rfc/rfc9106.html", used_for: "Argon2id as the variant to use; the RFC's own recommended settings; informational status" }
  - { id: FIPS180, title: "FIPS 180-4: Secure Hash Standard (NIST, August 2015)", url: "https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf", used_for: "SHA-256 padding (5.1.1), initial hash value and constants (4.2.2, 5.3.3), and the digest as the final hash value H(N) (6.2.2)" }
  - { id: NIST38D, title: "NIST SP 800-38D: Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC (November 2007)", url: "https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf", used_for: "IV uniqueness requirement (section 8); at most 2^32 invocations per key with random IVs (section 8.3)" }
  - { id: CABF, title: "CA/Browser Forum Ballot SC-081v3: Introduce Schedule of Reducing Validity and Data Reuse Periods (voting April-May 2025)", url: "https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods", used_for: "public TLS certificate maximum validity falling from 398 days to 47 days, March 2026 to March 2029; the bylaw requirements for adoption were met" }
  - { id: OWASPPw, title: "OWASP Password Storage Cheat Sheet (read 2026-11-26)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html", used_for: "minimum Argon2id, scrypt, bcrypt and PBKDF2 settings; fast hashes unsuitable; salting; peppering; upgrading the work factor at the next login" }
  - { id: OWASPCrypto, title: "OWASP Cryptographic Storage Cheat Sheet (read 2026-11-26)", url: "https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html", used_for: "custom algorithms; AES with authenticated modes; secure random; DEK and KEK; key storage and rotation" }
  - { id: NIST63B, title: "NIST SP 800-63B-4: Digital Identity Guidelines (page timestamp 26 Aug 2025; read 2026-11-24)", url: "https://pages.nist.gov/800-63-4/sp800-63b.html", used_for: "salted, hashed passwords with a cost factor stored with a reference to the scheme" }
  - { id: CryptoKDF, title: "cryptography 50.0.2 documentation: Key derivation functions (read 2026-11-26)", url: "https://cryptography.io/en/latest/hazmat/primitives/key-derivation-functions/", used_for: "Argon2id class, its parameters, and derive_phc_encoded and verify_phc_encoded (added in 45.0.0)" }
  - { id: CryptoAEAD, title: "cryptography 50.0.2 documentation: Authenticated encryption (read 2026-11-26)", url: "https://cryptography.io/en/latest/hazmat/primitives/aead/", used_for: "AESGCM and ChaCha20Poly1305 interfaces; the warning that reusing a nonce compromises every message with that key and nonce" }
  - { id: CryptoSym, title: "cryptography 50.0.2 documentation: Symmetric encryption (read 2026-11-26)", url: "https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/", used_for: "encryption alone does not give authenticity; ECB leaves patterns" }
  - { id: CryptoFernet, title: "cryptography 50.0.2 documentation: Fernet (read 2026-11-26)", url: "https://cryptography.io/en/latest/fernet/", used_for: "Fernet as an authenticated recipe; ttl; MultiFernet rotation" }
  - { id: CryptoX25519, title: "cryptography 50.0.2 documentation: X25519 key exchange (read 2026-11-26)", url: "https://cryptography.io/en/latest/hazmat/primitives/asymmetric/x25519/", used_for: "the library's example passes the shared secret through HKDF before use" }
  - { id: PySecrets, title: "Python documentation, secrets module (Python 3.12)", url: "https://docs.python.org/3.12/library/secrets.html", used_for: "secrets versus random; the 32-byte guidance; defaults can change" }
  - { id: PyRandom, title: "Python documentation, random module (Python 3.12)", url: "https://docs.python.org/3.12/library/random.html", used_for: "random uses the Mersenne Twister, which is deterministic and unsuitable for cryptographic purposes" }
  - { id: PyHmac, title: "Python documentation, hmac module (Python 3.12)", url: "https://docs.python.org/3.12/library/hmac.html", used_for: "compare_digest to reduce timing attacks; str arguments must be ASCII" }
  - { id: PySSL, title: "Python documentation, ssl module (Python 3.12)", url: "https://docs.python.org/3.12/library/ssl.html", used_for: "create_default_context and what it enables" }
  - { id: NISTSHA1, title: "NIST Retires SHA-1 Cryptographic Algorithm (NIST news, 2022-12-15)", url: "https://www.nist.gov/news-events/news/2022/12/nist-retires-sha-1-cryptographic-algorithm", used_for: "the SHA-1 retirement date and the collision-attack rationale" }
  - { id: NISTPQC, title: "NIST Post-Quantum Cryptography project page (read 2026-11-24)", url: "https://csrc.nist.gov/projects/post-quantum-cryptography", used_for: "FIPS 203, 204 and 205, published August 13, 2024; deprecation by 2035; HQC" }
  - { id: SaltzerSchroeder, title: "The Protection of Information in Computer Systems (Saltzer and Schroeder, Proceedings of the IEEE, 1975)", url: "https://web.mit.edu/Saltzer/www/publications/protection/", used_for: "open design" }
checked: 2026-11-26
---

## In brief

Think of a letter with a wax seal. The seal does two jobs. It shows that the letter has not been opened. And it shows who sent it, because only the sender has the stamp.

Cryptography in software gives you a few such tricks, and each does one job. A **hash** is a fingerprint of a document: it changes completely if one letter changes, so you can tell whether two copies are the same, but anyone can compute it, so it says nothing about who wrote the document. A **message authentication code** (MAC) is a tag made with a secret that two parties share. It shows that the message came from a holder of the secret and was not edited on the way. **Authenticated encryption** is a lock that hides the contents from anyone without the key and also shows any attempt to change them. A **signature** can be checked by anyone, but only the owner of the pen could have made it. A secure web connection, TLS, combines all of these: it checks who you are talking to, then locks the conversation.

The most useful question is not "which algorithm?" It is "who can check this, and who can open it?" Pick the trick by the question you need answered.

Two rules save most people from disaster. Never invent your own method; use a maintained library, and use its high-level interface when it has one. And never leave the key where an attacker can read it, because every one of these tricks is only as strong as its secret.

Where the analogy breaks: a wax seal is hard to forge by hand, and a broken seal is visible to anyone. A software "seal" is perfect when the rules are followed exactly and worthless when one is missed, with no visible sign. Reuse a number that should be used once, or compare two tags the convenient way, and the lock can fall off without anything looking wrong. Most of this lecture is those rules, each shown working and then shown failing.

## 1. Four tools, four promises

The useful way to tell the tools apart is to ask who can check or open the result.

![[diagram: 04-who-can-check | Four tools. The column that matters is who can check or open the result.]]

A hash needs no key, so anyone can recompute it and compare. It tells you the content matches, and nothing about who made it. A MAC and authenticated encryption both use one shared secret key, so only key holders can make or check them. HMAC, defined in RFC 2104, builds a MAC from a hash function and a shared key [RFC2104]. A signature splits the key in two: the private key signs, and the public key checks, so anyone can verify and only one party can sign.

Two cautions come before any code. **Encoding is not encryption:** base64 turns bytes into text and back with no key at all, so a base64 string hides nothing. And **encryption alone is not integrity.** The documentation of the `cryptography` package says that symmetric encryption provides secrecy but not authenticity: an attacker who cannot read a message can still create bogus ones and force the application to decrypt them, and in many contexts the missing authentication also costs secrecy [CryptoSym]. Section 6 shows an edit going through.

Here is the whole lecture as a lookup table. The rest of it explains each row, and shows the failure the row exists to prevent. The library names are those of `cryptography` 50.0.2 and the Python 3.12 standard library, the versions every block below ran on.

| The job | The right tool | In code |
|---|---|---|
| Store a password | Argon2id, salted, parameters stored with the hash | `Argon2id(...).derive_phc_encoded` |
| Make a token nobody can guess | A secure random source, 32 bytes | `secrets.token_urlsafe(32)` |
| Stop a link or cookie being edited | HMAC-SHA-256, tag checked first, constant-time compare | `hmac.new`, `hmac.compare_digest` |
| Encrypt a stored record | AEAD with a fresh nonce and associated data | `AESGCM`, `ChaCha20Poly1305`, or `Fernet` |
| Let anyone verify what you published | A signature | `Ed25519PrivateKey.sign` |
| Agree on a key with a stranger | Key agreement, then a key derivation function | `X25519PrivateKey.exchange`, `HKDF` |
| Talk to a server | TLS with verification on | `ssl.create_default_context()` |

One rule covers the whole lecture. OWASP's section on custom algorithms is two words: "Don't do this" [OWASPCrypto]. Saltzer and Schroeder said why in 1975: the design should not be secret, and protection should depend on keys, which are easier to protect, not on attackers' ignorance of the mechanism [SaltzerSchroeder]. A published, reviewed algorithm in a maintained library has had many more eyes on it than yours. The same applies one level up: a recipe such as Fernet, which makes the choices for you, is safer than assembling the parts yourself, and the library's own documentation says to evaluate it first [CryptoSym].

## 2. Hashes: a fingerprint anyone can compute

A hash maps any input to a fixed-size fingerprint. Changing one bit of the input changes about half the output bits. It is the one tool here with no key, and the code shows what follows from that.

```python
import base64, hashlib

# A hash is a fixed-size fingerprint. Change one input bit and about half the output bits change (the avalanche effect).
msg = b"parcel invoice 2026-11"
flipped = bytes([msg[0] ^ 1]) + msg[1:]                         # flip one bit of the first byte
h1, h2 = hashlib.sha256(msg).digest(), hashlib.sha256(flipped).digest()
differ = sum(bin(a ^ b).count("1") for a, b in zip(h1, h2))
print(f"1 input bit changed: {differ} of {8 * len(h1)} output bits differ")

# Anyone can compute it, so it says nothing about who wrote the message: no key is involved.
print("anyone gets the same digest:", hashlib.sha256(msg).hexdigest() == hashlib.sha256(b"parcel invoice 2026-11").hexdigest())
print("digest sizes in bytes:", {name: hashlib.new(name, msg).digest_size for name in ("md5", "sha1", "sha256", "sha3_256")})

# Encoding is not encryption: base64 reverses with no key at all.
print("base64 round trip with no key:", base64.b64decode(base64.b64encode(msg)) == msg)
```

```text
1 input bit changed: 140 of 256 output bits differ
anyone gets the same digest: True
digest sizes in bytes: {'md5': 16, 'sha1': 20, 'sha256': 32, 'sha3_256': 32}
base64 round trip with no key: True
```

Flipping one bit of a 22-byte message changed 140 of SHA-256's 256 output bits, near the 128 you would expect from unrelated outputs. A hash is the right tool when you hold a trusted copy of the fingerprint and want to know whether a file matches it. It is the wrong tool when the fingerprint travels with the file, because whoever can alter the file can recompute the fingerprint.

Hash functions also age. NIST announced in December 2022 that it would stop using SHA-1 in its last remaining specified protocols by December 31, 2030, because **collision** attacks, in which an attacker produces two different messages with the same hash, had been used to undermine it [NISTSHA1]. With a collision, an attacker can prepare two different documents with the same hash, get one of them signed, and show the same signature on the other. NIST told federal agencies to stop using SHA-1 where collisions are a critical threat, such as for digital signatures [NISTSHA1]. SHA-256 and SHA3-256 are current. MD5 and SHA-1 belong only in legacy checksums.

## 3. Passwords: make each guess expensive

SHA-256 is built to be fast, which is exactly wrong for passwords. If the database leaks, the attacker guesses offline, and speed is their friend. OWASP says that fast hashes such as SHA-256 are not suitable for password storage because they allow large numbers of guesses, and asks for Argon2id, bcrypt or PBKDF2 with a unique salt per password [OWASPPw]. NIST says the same: salt and hash with a scheme that has a cost factor set as high as practical, and store a reference to the scheme and the cost factor with each password [NIST63B]. A **salt** is a random value stored beside the hash. It makes every stored hash unique, so a stolen database must be attacked one account at a time and no precomputed table helps [OWASPPw].

OWASP's current minimum for Argon2id is 19 MiB of memory, 2 iterations and 1 degree of parallelism. If Argon2id is not available it accepts scrypt with one of five settings that it calls a similar minimal level of defense, trading memory for parallelism: $N=2^{17}$ (128 MiB) with $p=1$, $2^{16}$ with $p=2$, $2^{15}$ with $p=3$, $2^{14}$ with $p=5$, or $2^{13}$ (8 MiB) with $p=10$, all with block size $r=8$. It lists bcrypt, for legacy systems, with a work factor of at least 10 and a 72-byte password limit, and PBKDF2 with HMAC-SHA-256 and at least 600,000 iterations where FIPS-140 compliance is required [OWASPPw]. Argon2 is described in RFC 9106, an informational RFC from the CFRG, which calls Argon2id its primary variant [RFC9106]; the `cryptography` documentation says most users should use Argon2id [CryptoKDF]. The RFC's own recommended settings are higher than OWASP's minimum: 2 GiB of memory with one pass, or 64 MiB with three passes, each with four lanes [RFC9106]. A real service should benchmark on its own hardware, as OWASP advises [OWASPPw].

The `cryptography` package has had an `Argon2id` class since version 44, and since 45.0.0 it can write and check the standard PHC string, which carries the algorithm, parameters, salt and hash in one value [CryptoKDF]. That string is what makes the stored scheme replaceable: the parameters travel with the hash, so the check reads them back and the policy can change later. OWASP's advice for raising the cost is to re-hash at the next successful login, accepting that accounts that never log in again keep the old hash [OWASPPw]. The code below wraps the library in three small functions, tests them, and then measures guesses per second.

```python
import hashlib, os, re, time
from cryptography.exceptions import InvalidKey
from cryptography.hazmat.primitives.kdf.argon2 import Argon2id

POLICY = dict(iterations=2, lanes=1, memory_cost=19 * 1024)       # OWASP's minimum for Argon2id: 19 MiB, t=2, p=1

def hash_password(pw: bytes, **params) -> str:
    # a new random 16-byte salt for every password; the result is one PHC string holding algorithm, parameters, salt and hash
    return Argon2id(salt=os.urandom(16), length=32, **(params or POLICY)).derive_phc_encoded(pw)

def check_password(pw: bytes, stored: str) -> bool:
    try:
        Argon2id.verify_phc_encoded(pw, stored)                    # reads the parameters from the string, recomputes, compares
        return True
    except InvalidKey:
        return False

def needs_rehash(stored: str) -> bool:                              # re-hash at the next login if the stored cost is below today's policy
    m, t, p = map(int, re.search(r"m=(\d+),t=(\d+),p=(\d+)", stored).groups())
    return m < POLICY["memory_cost"] or t < POLICY["iterations"] or p < POLICY["lanes"]

pw = b"correct horse battery"
a, b = hash_password(pw), hash_password(pw)
print(a.split("$")[1:4], "| salt and hash text lengths:", [len(x) for x in a.split("$")[4:]])
print("same password, two users, same string?", a == b)
print("right password:", check_password(pw, a), "| wrong password:", check_password(b"wrong", a))
old = hash_password(pw, iterations=1, lanes=1, memory_cost=8 * 1024)    # an older, weaker setting
print("needs rehash: old", needs_rehash(old), "| current", needs_rehash(a))

def rate(fn, seconds=0.5):
    n, start = 0, time.perf_counter()
    while time.perf_counter() - start < seconds or n < 2:
        fn(); n += 1
    return n / (time.perf_counter() - start)

fast = rate(lambda: hashlib.sha256(pw).digest())
argon = rate(lambda: hash_password(pw))
scry = rate(lambda: hashlib.scrypt(pw, salt=b"0123456789abcdef", n=2**17, r=8, p=1, dklen=32, maxmem=2**28))
print(f"SHA-256:                  {fast:>12,.0f} per second")
print(f"Argon2id (OWASP minimum): {argon:>12,.1f} per second  ({fast / argon:,.0f} times slower)")
print(f"scrypt n=2**17, r=8, p=1: {scry:>12,.1f} per second  ({fast / scry:,.0f} times slower)")
```

```text
['argon2id', 'v=19', 'm=19456,t=2,p=1'] | salt and hash text lengths: [22, 43]
same password, two users, same string? False
right password: True | wrong password: False
needs rehash: old True | current False
SHA-256:                       767,781 per second
Argon2id (OWASP minimum):         30.6 per second  (25,111 times slower)
scrypt n=2**17, r=8, p=1:          1.8 per second  (420,063 times slower)
```

Read the output in order. The stored string names the algorithm and its parameters, and the 16-byte salt and the 32-byte hash appear as 22 and 43 characters of unpadded base64. The same password for two users gives two different strings, because each has its own salt. The wrong password fails, and a string written under an older, weaker setting is flagged for a re-hash.

![[diagram: 04-guess-cost | Guesses per second on one CPU, in six runs on the author's busy machine. A password hash is tens of thousands of times slower than a fast hash.]]

The timing lines differ on every run and every machine; the shape does not. In six runs on one machine that was busy with other work (my own measurement, not a benchmark), SHA-256 made 0.6 to 1.05 million guesses per second, Argon2id at the OWASP minimum made 19 to 23, and scrypt at $N=2^{17}$ made 1.2 to 1.8. That is a ratio of 27,000 to 50,000 for Argon2id and 335,000 to 773,000 for scrypt. The run printed above is one more run, and its numbers can fall outside those ranges, because the machine's other work changes from minute to minute. A password hash is not meant to make guessing impossible. It is meant to make each guess cost enough that a weak password survives a stolen database for longer and a strong one for practically ever. Notice what the table cannot say: a GPU or custom hardware changes the attacker's rate, so a ratio on a CPU is not the attacker's ratio. Memory-hard schemes such as Argon2 and scrypt exist to narrow that gap by making each guess need memory as well as time.

OWASP also describes a **pepper**: a secret shared by all passwords and stored apart from the database, in a vault or an HSM, so that a stolen database alone cannot be attacked. It says that on its own a pepper adds no secure characteristics, that it cannot be changed without each user's password (a changed pepper forces resets), and that it is defense in depth [OWASPPw]. The `Argon2id` class accepts a `secret` parameter for it [CryptoKDF]. The authentication lecture's login code uses scrypt at $N=2^{17}$, $p=1$, one of OWASP's listed settings; the code here uses Argon2id, OWASP's first choice.

## 4. Randomness: tokens, salts and nonces

Every key, nonce, token and salt must come from a cryptographically secure source. The Python documentation says `secrets` should be used in preference to the `random` module, whose generator is designed for modeling and simulation, not security [PySecrets]. The `random` documentation is blunter: the Mersenne Twister it uses is deterministic, and "completely unsuitable for cryptographic purposes" [PyRandom]. OWASP says that ordinary pseudo-random generators must not be used for anything security critical, because attackers can often predict the output [OWASPCrypto]. The two failures below are the ones that actually happen.

```python
import math, random, secrets

# 1. Seeding a token from the clock: an attacker who knows roughly when it was made tries every second in the window.
def reset_token(now):                                   # BUG: random is not for secrets, and the seed is guessable
    return random.Random(now).getrandbits(64)
issued = 1_790_000_123                                  # a fake clock, in seconds
token = reset_token(issued)
window = range(issued - 3600, issued + 1)               # "sometime in the last hour"
hits = [t for t in window if reset_token(t) == token]
print(f"clock-seeded token: {len(window):,} seeds to try, {len(hits)} match, seed recovered: {hits == [issued]}")

# 2. Even with a secret seed, the Mersenne Twister behind `random` is fully predictable from 624 outputs.
def undo_xor_shift(y, shift, left, mask=0xFFFFFFFF):
    t = y
    for _ in range(32 // shift + 1):
        t = y ^ (((t << shift) if left else (t >> shift)) & mask)
    return t & 0xFFFFFFFF
def untemper(y):
    y = undo_xor_shift(y, 18, False)
    y = undo_xor_shift(y, 15, True, 0xEFC60000)
    y = undo_xor_shift(y, 7, True, 0x9D2C5680)
    return undo_xor_shift(y, 11, False)

victim = random.Random(secrets.randbits(64))            # the server's generator, seeded with something nobody can guess
seen = [victim.getrandbits(32) for _ in range(624)]     # 624 outputs observed, for example from 624 issued tokens
clone = random.Random(); clone.setstate((3, tuple(untemper(v) for v in seen) + (624,), None))
print("next 5 outputs predicted from the observed ones:", all(clone.getrandbits(32) == victim.getrandbits(32) for _ in range(5)))

# 3. The fix, and what "enough randomness" means.
print("secrets.token_urlsafe(32):", len(secrets.token_urlsafe(32)), "characters, 256 bits")
seconds = 2**128 / 1e12                                 # 128 bits of randomness against a trillion guesses a second
print(f"guessing a 128-bit token at 10^12 guesses a second: about {seconds / (365.25 * 86400):.1e} years")
```

```text
clock-seeded token: 3,601 seeds to try, 1 match, seed recovered: True
next 5 outputs predicted from the observed ones: True
secrets.token_urlsafe(32): 43 characters, 256 bits
guessing a 128-bit token at 10^12 guesses a second: about 1.1e+19 years
```

The first is a token seeded with the clock. The attacker needs only a rough idea of when it was issued: an hour is 3,601 seeds, and exactly one reproduces the token. The second shows that a secret seed does not rescue `random`. Anyone who sees 624 consecutive 32-bit outputs, for example from 624 tokens or ids, can rebuild the generator's whole state and predict everything that follows. Both are my demonstrations of the documented fact that the generator is deterministic. They are why a predictable session id is an authentication bug, and a predictable salt or nonce is a cryptography bug. The fix is the same for both: `secrets`, or the library's own generator.

How much randomness? The `secrets` documentation says it is believed that 32 bytes (256 bits) is sufficient for the typical use the module expects, and warns that the default length of its `token_*` functions can change at any time, even in maintenance releases [PySecrets]. Passing the length yourself is therefore not pedantry. The last line shows why 128 bits is already out of reach for guessing, at a rate no attacker has.

## 5. MACs: a link nobody can edit

Parcel emails share links such as `17.1003600.<tag>`, meaning file 17 until time 1,003,600. If the server just parsed those numbers, anyone could edit them. Instead the server appends a **tag**: an HMAC-SHA-256 of the text `17.1003600` under a secret key only the server holds. On each request the server recomputes the tag and compares. Any change to the id or the expiry makes the tag wrong, and an attacker without the key cannot make a new one.

Two details matter. The server checks the tag first, because nothing in an unauthenticated link can be trusted, including its expiry. And it compares with a constant-time function: Python's documentation says to use `hmac.compare_digest` instead of `==` to reduce the vulnerability to timing attacks [PyHmac]. The tag is base64-encoded, 43 characters for 256 bits.

```python
import base64, hashlib, hmac, secrets

KEY = secrets.token_bytes(32)                  # the server's secret, made up at run time and never printed
OTHER_KEY = secrets.token_bytes(32)

def tag(key, text):
    return base64.urlsafe_b64encode(hmac.new(key, text.encode(), hashlib.sha256).digest()).rstrip(b"=").decode()

def make_link(file_id, expires, key=KEY):
    body = f"{file_id}.{expires}"
    return f"{body}.{tag(key, body)}"

def check_link(link, now):
    try:
        file_id, expires, mac = link.split(".")
    except ValueError:
        return "rejected: malformed"
    if not hmac.compare_digest(mac.encode(), tag(KEY, f"{file_id}.{expires}").encode()):
        return "rejected: bad tag"             # checked first: nothing in an unauthenticated link can be trusted
    if now >= int(expires):
        return "rejected: expired"
    return f"ok: file {file_id}"

NOW = 1_000_000                                # a fake clock, in seconds
good = make_link(17, NOW + 3600)
f, e, m = good.split(".")
cases = [
    ("untouched link, 10 s later",           good,                           NOW + 10),
    ("file id changed 17 -> 18",             f"18.{e}.{m}",                  NOW + 10),
    ("expiry pushed out by a day",           f"{f}.{int(e) + 86400}.{m}",    NOW + 10),
    ("untouched link, after expiry",         good,                           NOW + 3600),
    ("tag cut short",                        f"{f}.{e}.{m[:-4]}",            NOW + 10),
    ("tag made with another key",            make_link(17, NOW + 3600, OTHER_KEY), NOW + 10),
    ("tag with a non-ASCII character",       f"{f}.{e}.{m[:-1]}\u00e9",      NOW + 10),
    ("not a link at all",                    "17",                           NOW + 10),
]
print("link length:", len(good), "characters; tag is", len(m), "characters (256 bits)")
for name, link, now in cases:
    print(f"{name:32} {check_link(link, now)}")
```

```text
link length: 54 characters; tag is 43 characters (256 bits)
untouched link, 10 s later       ok: file 17
file id changed 17 -> 18         rejected: bad tag
expiry pushed out by a day       rejected: bad tag
untouched link, after expiry     rejected: expired
tag cut short                    rejected: bad tag
tag made with another key        rejected: bad tag
tag with a non-ASCII character   rejected: bad tag
not a link at all                rejected: malformed
```

The check order matters twice. The tag comparison comes before the expiry is parsed as a number, so malformed or hostile fields are never acted on. And `hmac.compare_digest` runs in time that does not depend on how many leading characters match; the Python documentation says it reduces the vulnerability to timing attacks, and does not claim to remove every side channel [PyHmac]. The comparison is on bytes, because `compare_digest` accepts `str` only if it is ASCII, and the tag in a link is attacker-chosen: the non-ASCII row above is rejected instead of crashing the handler [PyHmac].

The "tag cut short" row deserves attention. A system that accepted a truncated tag would be much easier to forge. If only the first four base64 characters were checked, the tag would carry 24 bits, so an attacker would need at most $2^{24}$, about 17 million, guesses, a number a script can reach. If you shorten tags for URL length, do it deliberately and know what security level the shorter tag gives.

### Two ways the tempting version fails

The next block shows both failures. The first is the comparison. An `==` on strings stops at the first differing character, so the work done depends on how much of the guess was right. The model below counts comparison steps, which stands in for time; the tag is a fixed demo value, and this is my model of the leak, not a measurement of real timing. Real attacks must measure time through noise, and how well that works depends on the system. The recommendation costs nothing, so it is followed anyway. With the count visible, the attacker recovers the tag one character at a time, in at most 64 tries per position, which is 2,752 queries instead of $2^{256}$.

The second is the design that looks like a MAC and is not: `SHA-256(key + message)`. SHA-256 pads the message and ends with the length, and its digest is its internal state after the last block; FIPS 180-4 defines the padding in section 5.1.1 and the digest as the final hash value $H^{(N)}$ in section 6.2.2 [FIPS180]. So anyone holding a valid tag can load it as the state, append more data, and continue hashing, without the key. This is a **length-extension attack**. HMAC is built to prevent it [RFC2104]. To show it I wrote a short SHA-256 from FIPS 180-4's definitions (the constants come from the square and cube roots of the first primes, section 4.2.2 and 5.3.3) and check it against `hashlib` before using it. The attacker below knows the message, the tag and the key's length, and never the key.

```python
import hashlib, hmac, math, random, struct
from urllib.parse import parse_qsl

# --- 1. Why compare_digest: an early-exit comparison leaks how many leading characters were right ---------------
ALPHABET = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-_"
secret_tag = "".join(random.Random(7).choice(ALPHABET) for _ in range(43))   # MY MODEL: a fixed demo tag, not a real key
steps = 0
def naive_equal(a, b):                      # stops at the first difference, so the work done depends on the secret
    global steps
    for x, y in zip(a, b):
        steps += 1
        if x != y:
            return False
    return len(a) == len(b)

guess, queries = "", 0
for pos in range(43):                        # the attacker sees how much work each guess caused (here: counted steps)
    best = None
    for ch in ALPHABET:
        candidate = guess + ch + "A" * (42 - pos)
        steps = 0; accepted = naive_equal(candidate, secret_tag); queries += 1
        if accepted or best is None or steps > best[0]:      # the last character is told apart by the accept, not by the count
            best = (steps, ch)
            if accepted: break
    guess += best[1]
print(f"early-exit comparison: tag recovered {guess == secret_tag} in {queries:,} queries (worst case {43 * 64:,}); "
      f"blind guessing has 2^256 tags to try")

# --- 2. Why HMAC and not hash(key + message): SHA-256 length extension, with a SHA-256 I wrote for this (checked below) ---
def primes(n):
    out, c = [], 2
    while len(out) < n:
        if all(c % p for p in out): out.append(c)
        c += 1
    return out
def icbrt(n):
    lo, hi = 0, 1 << (n.bit_length() // 3 + 1)
    while lo < hi:
        mid = (lo + hi + 1) // 2
        lo, hi = (mid, hi) if mid ** 3 <= n else (lo, mid - 1)
    return lo
K = [icbrt(p << 96) & 0xFFFFFFFF for p in primes(64)]          # first 32 bits of the fractional parts of the cube roots of the primes
H0 = [math.isqrt(p << 64) & 0xFFFFFFFF for p in primes(8)]     # ... and of the square roots (FIPS 180-4, 4.2.2 and 5.3.3)
rotr = lambda x, n: ((x >> n) | (x << (32 - n))) & 0xFFFFFFFF
def compress(h, block):
    w = list(struct.unpack(">16I", block))
    for i in range(16, 64):
        s0 = rotr(w[i-15], 7) ^ rotr(w[i-15], 18) ^ (w[i-15] >> 3)
        s1 = rotr(w[i-2], 17) ^ rotr(w[i-2], 19) ^ (w[i-2] >> 10)
        w.append((w[i-16] + s0 + w[i-7] + s1) & 0xFFFFFFFF)
    a, b, c, d, e, f, g, hh = h
    for i in range(64):
        t1 = (hh + (rotr(e, 6) ^ rotr(e, 11) ^ rotr(e, 25)) + ((e & f) ^ (~e & g)) + K[i] + w[i]) & 0xFFFFFFFF
        t2 = ((rotr(a, 2) ^ rotr(a, 13) ^ rotr(a, 22)) + ((a & b) ^ (a & c) ^ (b & c))) & 0xFFFFFFFF
        hh, g, f, e, d, c, b, a = g, f, e, (d + t1) & 0xFFFFFFFF, c, b, a, (t1 + t2) & 0xFFFFFFFF
    return [(x + y) & 0xFFFFFFFF for x, y in zip(h, [a, b, c, d, e, f, g, hh])]
def pad(total_len):                                            # what SHA-256 appends to a message of total_len bytes
    return b"\x80" + b"\x00" * ((55 - total_len) % 64) + struct.pack(">Q", total_len * 8)
def sha256_from(state, data, already):                         # continue from a saved state after `already` bytes
    data += pad(already + len(data))
    for i in range(0, len(data), 64):
        state = compress(state, data[i:i + 64])
    return state
digest = lambda state: struct.pack(">8I", *state)
print("my SHA-256 matches hashlib:", digest(sha256_from(H0, b"abc" * 50, 0)) == hashlib.sha256(b"abc" * 50).digest())

key = random.Random(11).randbytes(16)                          # MY MODEL: a demo key of 16 bytes, not printed
bad_mac = lambda msg: hashlib.sha256(key + msg).digest()       # the tempting design: tag = hash(key + message)
msg = b"id=17&exp=1003600"
t = bad_mac(msg)
suffix = b"&exp=9999999999"
forged = msg + pad(len(key) + len(msg)) + suffix               # the attacker knows msg, t and the key LENGTH, never the key
forged_tag = digest(sha256_from(list(struct.unpack(">8I", t)), suffix, len(key) + len(msg) + len(pad(len(key) + len(msg)))))
print("server accepts the forged message under hash(key + message):", bad_mac(forged) == forged_tag)
print("what the server then reads as the expiry:", dict(parse_qsl(forged.decode("latin-1")))["exp"])
good_mac = lambda m: hmac.new(key, m, hashlib.sha256).digest()
print("same trick against HMAC-SHA-256:", hmac.compare_digest(good_mac(forged), forged_tag))
```

```text
early-exit comparison: tag recovered True in 2,730 queries (worst case 2,752); blind guessing has 2^256 tags to try
my SHA-256 matches hashlib: True
server accepts the forged message under hash(key + message): True
what the server then reads as the expiry: 9999999999
same trick against HMAC-SHA-256: False
```

The forged message carries the old text, SHA-256's padding bytes, and a second `exp` field. A parser that keeps the last value of a repeated field reads the expiry the attacker chose, under a tag the server accepts. The same forged message under HMAC-SHA-256 does not verify. The lesson is general: do not build a MAC from a bare hash. Use HMAC, which is in the standard library, or a library's keyed-hash functions.

## 6. Authenticated encryption: lock and detect

Encryption hides the data. Alone it does not stop someone changing the ciphertext. **Authenticated encryption with associated data** (AEAD) does both. RFC 5116 gives its inputs: a secret key, a nonce, the plaintext, and associated data that is authenticated but not encrypted, such as a record id. The output is a ciphertext that decrypts only if nothing was changed [RFC5116]. OWASP prefers AES with a key of at least 128 bits, ideally 256, in an authenticated mode, and says GCM or CCM should be used where available [OWASPCrypto]. ChaCha20-Poly1305, defined in RFC 8439, is another AEAD algorithm [RFC8439].

The **nonce** is a number that must differ for each message under one key. RFC 5116 says each nonce given to distinct encryptions must be distinct for any particular key [RFC5116]. If you reuse one with AES-GCM, the RFC says confidentiality of both plaintexts is undermined, along with all the authenticity and integrity protection the key provides [RFC5116]. RFC 8439 says the same of ChaCha20-Poly1305: a repeated nonce repeats the keystream and the one-time Poly1305 key, and reveals the XOR of the plaintexts [RFC8439]. The `cryptography` documentation puts it in capitals on every method: never reuse a nonce with a key [CryptoAEAD].

The block below does the right thing first, then four wrong things. The correct use encrypts with a fresh 96-bit random nonce, binds the record id as associated data, and shows that a flipped bit or a blob moved to another record is refused. Then it reuses a nonce under both AEADs the lecture names, encrypts a repetitive message in ECB mode, edits a message encrypted in CTR mode without the key, and finally does the arithmetic on random nonces. The last lines use Fernet, the library's recipe.

```python
import math, secrets
from cryptography.exceptions import InvalidTag
from cryptography.fernet import Fernet, InvalidToken
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives.ciphers.aead import AESGCM, ChaCha20Poly1305

xor = lambda a, b: bytes(x ^ y for x, y in zip(a, b))
def attempt(label, fn):
    try:
        fn(); print(f"{label:44} accepted")
    except (InvalidTag, InvalidToken):
        print(f"{label:44} REJECTED")

# --- 1. The right way: AEAD, a fresh nonce for every message, the record id as associated data -----------------
aes = AESGCM(AESGCM.generate_key(bit_length=256))          # a throwaway key, never printed
plain = b"contents of invoice.pdf"
nonce = secrets.token_bytes(12)                            # 96 bits, fresh for every message
box = aes.encrypt(nonce, plain, b"file:17")                # "file:17" is authenticated but not encrypted
print(f"plaintext {len(plain)} bytes -> ciphertext+tag {len(box)} bytes")
attempt("untouched", lambda: aes.decrypt(nonce, box, b"file:17"))
attempt("one ciphertext bit flipped", lambda: aes.decrypt(nonce, bytes([box[0] ^ 1]) + box[1:], b"file:17"))
attempt("moved to another record (file:18)", lambda: aes.decrypt(nonce, box, b"file:18"))

# --- 2. Misuse: the same nonce twice. Both AEADs the lecture names leak the XOR of the plaintexts -------------------
p1, p2 = b"attack at dawn, bring the keys", b"retreat to the harbor at night"
for name, aead in (("AES-GCM", aes), ("ChaCha20-Poly1305", ChaCha20Poly1305(ChaCha20Poly1305.generate_key()))):
    c1, c2 = aead.encrypt(nonce, p1, None), aead.encrypt(nonce, p2, None)
    leaks = xor(c1[:-16], c2[:-16]) == xor(p1, p2)
    print(f"{name:18} same nonce twice: c1 xor c2 equals p1 xor p2: {leaks}; knowing p1 gives p2: {xor(xor(c1[:-16], c2[:-16]), p1) == p2}")

# --- 3. Misuse: ECB mode. Equal plaintext blocks become equal ciphertext blocks --------------------------------
key = secrets.token_bytes(32)
rows = b"status=ok;amt=10" * 3 + b"status=ok;amt=99" + b"status=ok;amt=10" * 2     # six 16-byte blocks, five of them equal
blocks = lambda data: [data[i:i + 16] for i in range(0, len(data), 16)]
ecb = Cipher(algorithms.AES(key), modes.ECB()).encryptor().update(rows)
gcm = AESGCM(key).encrypt(secrets.token_bytes(12), rows, None)[:-16]
print(f"{len(blocks(rows))} blocks; distinct ciphertext blocks: ECB {len(set(blocks(ecb)))}, GCM {len(set(blocks(gcm)))}")

# --- 4. Misuse: encryption without authentication. A stream mode lets an attacker edit the plaintext blindly ------
order = b"transfer 100 to account 7"
ctr_nonce = secrets.token_bytes(16)
enc = Cipher(algorithms.AES(key), modes.CTR(ctr_nonce)).encryptor().update(order)
edit = xor(b"100", b"900") ; pos = order.index(b"100")      # the attacker knows the message format, not the key
tampered = enc[:pos] + xor(enc[pos:pos + 3], edit) + enc[pos + 3:]
dec = Cipher(algorithms.AES(key), modes.CTR(ctr_nonce)).decryptor().update(tampered)
print("CTR without a tag, ciphertext edited without the key, decrypts to:", dec.decode())
gcm_nonce = secrets.token_bytes(12)
sealed = AESGCM(key).encrypt(gcm_nonce, order, None)
bad = sealed[:pos] + xor(sealed[pos:pos + 3], edit) + sealed[pos + 3:]
attempt("same edit against AES-GCM", lambda: AESGCM(key).decrypt(gcm_nonce, bad, None))

# --- 5. How many messages may one key carry with random 96-bit nonces? -----------------------------------------
for k in (24, 32, 40):
    n = 2**k
    print(f"2^{k} messages: chance that some nonce repeats is about 2^{math.log2(n * (n - 1) / 2) - 96:.0f}")

# --- 6. A recipe that makes most of these choices for you: Fernet (AES-128-CBC plus HMAC-SHA-256, with a timestamp) ---
f = Fernet(Fernet.generate_key())
token = f.encrypt(b"reset password for user 9")
print("Fernet round trip:", f.decrypt(token).decode())
attempt("Fernet, one character of the token changed", lambda: f.decrypt(token[:-2] + (b"A" if token[-2:-1] != b"A" else b"B") + token[-1:]))
attempt("Fernet, older than a 60-second limit", lambda: f.decrypt_at_time(token, ttl=60, current_time=2_000_000_000))
```

```text
plaintext 23 bytes -> ciphertext+tag 39 bytes
untouched                                    accepted
one ciphertext bit flipped                   REJECTED
moved to another record (file:18)            REJECTED
AES-GCM            same nonce twice: c1 xor c2 equals p1 xor p2: True; knowing p1 gives p2: True
ChaCha20-Poly1305  same nonce twice: c1 xor c2 equals p1 xor p2: True; knowing p1 gives p2: True
6 blocks; distinct ciphertext blocks: ECB 2, GCM 6
CTR without a tag, ciphertext edited without the key, decrypts to: transfer 900 to account 7
same edit against AES-GCM                    REJECTED
2^24 messages: chance that some nonce repeats is about 2^-49
2^32 messages: chance that some nonce repeats is about 2^-33
2^40 messages: chance that some nonce repeats is about 2^-17
Fernet round trip: reset password for user 9
Fernet, one character of the token changed   REJECTED
Fernet, older than a 60-second limit         REJECTED
```

Read the output in order. The plaintext was 23 bytes and the output is 39: the extra 16 bytes are the authentication tag. The associated-data line is the defense against an attacker who copies a valid encrypted blob from one record to another: the blob is genuine, the pairing with the record is not.

The nonce-reuse lines show the simplest consequence. With the same key and nonce, the cipher produces the same keystream for both messages, so the XOR of the two ciphertexts equals the XOR of the two plaintexts, and knowing one message gives the other. The RFCs also say reuse undermines authenticity [RFC5116] [RFC8439], which this demonstration does not show. ECB shows the other classic: five of six plaintext blocks were equal and only two distinct ciphertext blocks appeared, which the library documents as leaving significant patterns in the output [CryptoSym]. The CTR line is the loss of integrity made concrete. The attacker did not know the key or read the message. Knowing only the message format, they turned `100` into `900`, and the receiver decrypted the edited order without complaint. The same edit against AES-GCM is refused.

**How many messages can one key carry?** With random 96-bit nonces, the chance that some pair collides is about $n(n-1)/2$ divided by $2^{96}$ after $n$ messages. NIST SP 800-38D requires the probability that a nonce repeats to be no greater than $2^{-32}$, and, for random nonces, no more than $2^{32}$ invocations in total under one key [NIST38D]. The arithmetic agrees: at $2^{32}$ messages the chance is about $2^{-33}$, and at $2^{40}$ it has grown to $2^{-17}$. Two ways to stay far from that edge: use a new key for every record, so each key encrypts one message and a collision cannot arise, or rotate the key well before the limit. OWASP names enforcing the mode's limits on invocations and IV uniqueness across all instances sharing a key as part of key rotation [OWASPCrypto].

If you cannot or do not want to make these choices, use **Fernet**. The documentation says a Fernet message cannot be manipulated or read without the key; it is AES in CBC mode with a 128-bit key plus an HMAC-SHA-256, includes a timestamp so that you can set a maximum age, and supports rotation through `MultiFernet` [CryptoFernet]. Its trade-offs are that it needs the whole message in memory and fixes the algorithm choice for you, which is what you want for tokens and small records [CryptoFernet].

## 7. Keys: where they live and how they rotate

Every tool above is only as good as its secret. OWASP's list is short and plain: do not hard-code keys, do not check them into version control, restrict permissions on files that hold them, and avoid environment variables, which can be exposed in places such as a process's environment file; rotation needs triggers (a suspected compromise, the end of a cryptoperiod, reaching the mode's usage limits, a new attack on the algorithm), and the code and processes for rotation must exist before the day they are needed [OWASPCrypto].

Two ideas turn that list into a design. The first is **envelope encryption**. OWASP calls the key that encrypts the data the Data Encryption Key (DEK) and the key that encrypts the DEK the Key Encryption Key (KEK). The KEK is stored separately from the DEK; the encrypted DEK can sit with the data, but is usable only to an attacker who also obtains the KEK from another system. It lists key vaults, HSMs and secrets-management services as places to hold keys, and notes that the approach has limited value where KEK and DEK cannot be stored apart [OWASPCrypto]. The second is a **narrow wrapper**: most failures are in the glue, so wrap the library once, in one small function, and make everyone else call that.

![[diagram: 04-envelope | Envelope encryption. The master key stays in the key service. Each record has its own data key, stored wrapped beside the record.]]

The block below is my design for Parcel's stored records, using only `AESGCM` from the library. `seal` takes the record id and the plaintext and returns one value. Inside it picks a fresh data key, a fresh random nonce, authenticates the version byte and the record id as associated data, and wraps the data key under the current master key, recording the master key's id. The caller never sees a nonce, so cannot reuse one, which follows OWASP's advice that initialization vectors should be handled automatically by the library or wrapper [OWASPCrypto]. The record id is bound in, so a blob cannot be moved; the version byte lets the format change without guessing what an old blob holds. `unseal` raises one error whatever went wrong, so the failure carries no detail an attacker could use. Rotation re-wraps only the small data keys. The same tests as before apply, plus a count of nonces.

```python
import os
from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

class SealError(Exception):
    """The one failure the caller ever sees, whatever went wrong."""

class KeyService:
    """MY DESIGN: stands in for a KMS or HSM. Master keys (KEKs) stay inside; callers only wrap and unwrap data keys."""
    def __init__(self):
        self._keks, self.current = {}, None
    def new_kek(self, kid):
        self._keks[kid] = AESGCM.generate_key(bit_length=256); self.current = kid
    def retire(self, kid):
        del self._keks[kid]
    def wrap(self, dek):
        nonce = os.urandom(12)
        return self.current, nonce + AESGCM(self._keks[self.current]).encrypt(nonce, dek, self.current.encode())
    def unwrap(self, kid, wrapped):
        return AESGCM(self._keks[kid]).decrypt(wrapped[:12], wrapped[12:], kid.encode())

VERSION = b"\x01"
def seal(ks, record_id, plaintext):
    dek = AESGCM.generate_key(bit_length=256)                       # a fresh data key for every record
    nonce = os.urandom(12)
    ct = AESGCM(dek).encrypt(nonce, plaintext, VERSION + record_id.encode())    # version and record id are authenticated
    kid, wrapped = ks.wrap(dek)
    return {"v": VERSION, "kek": kid, "wrapped": wrapped, "nonce": nonce, "ct": ct}

def unseal(ks, record_id, rec):
    try:
        dek = ks.unwrap(rec["kek"], rec["wrapped"])
        return AESGCM(dek).decrypt(rec["nonce"], rec["ct"], rec["v"] + record_id.encode())
    except (InvalidTag, KeyError):
        raise SealError("cannot open record") from None             # one error for every cause

def rewrap(ks, rec):                                                # rotation: touch only the small wrapped key
    dek = ks.unwrap(rec["kek"], rec["wrapped"])
    kid, wrapped = ks.wrap(dek)
    return {**rec, "kek": kid, "wrapped": wrapped}

def outcome(label, fn):
    try:
        fn(); print(f"{label:42} opened")
    except SealError as e:
        print(f"{label:42} refused: {e}")

ks = KeyService(); ks.new_kek("kek-1")
recs = {f"file:{i}": seal(ks, f"file:{i}", f"contents of file {i}".encode()) for i in range(1, 4)}
outcome("untouched", lambda: unseal(ks, "file:1", recs["file:1"]))
outcome("moved to another record id", lambda: unseal(ks, "file:2", recs["file:1"]))
outcome("one ciphertext bit flipped", lambda: unseal(ks, "file:1", {**recs["file:1"], "ct": bytes([recs["file:1"]["ct"][0] ^ 1]) + recs["file:1"]["ct"][1:]}))
outcome("version byte changed", lambda: unseal(ks, "file:1", {**recs["file:1"], "v": b"\x02"}))

many = {seal(ks, "file:9", b"same input")["nonce"] for _ in range(1000)}
print("1,000 seals of the same input, distinct nonces:", len(many))

ks.new_kek("kek-2")                                                 # rotate: new records use kek-2, old ones still open
recs["file:4"] = seal(ks, "file:4", b"contents of file 4")
print("keys in use:", sorted({r["kek"] for r in recs.values()}))
old_ct = {k: r["ct"] for k, r in recs.items()}
stale = recs["file:1"]                                              # a copy that is never re-wrapped
recs = {k: rewrap(ks, r) if r["kek"] == "kek-1" else r for k, r in recs.items()}
print("after rewrap, keys in use:", sorted({r["kek"] for r in recs.values()}), "| data ciphertext unchanged:", all(old_ct[k] == r["ct"] for k, r in recs.items()))
ks.retire("kek-1")
outcome("kek-1 retired, record that was re-wrapped", lambda: unseal(ks, "file:1", recs["file:1"]))
outcome("kek-1 retired, stale copy not re-wrapped", lambda: unseal(ks, "file:1", stale))
```

```text
untouched                                  opened
moved to another record id                 refused: cannot open record
one ciphertext bit flipped                 refused: cannot open record
version byte changed                       refused: cannot open record
1,000 seals of the same input, distinct nonces: 1000
keys in use: ['kek-1', 'kek-2']
after rewrap, keys in use: ['kek-2'] | data ciphertext unchanged: True
kek-1 retired, record that was re-wrapped  opened
kek-1 retired, stale copy not re-wrapped   refused: cannot open record
```

Rotation here touched three small wrapped keys and none of the data ciphertext, which is the reason to use the structure: the master key can change in minutes however much data there is. The last two lines are the part teams forget. After the old master key is retired, a record that was re-wrapped still opens and a stale copy that was not does not, including copies in backups. The wrapper has no cryptography of its own. It is where the rules in this lecture are written down once, and where the test suite checks them. OWASP also describes a variant in which a key-derivation function builds the KEK from a passphrase, so changing the passphrase changes only the wrapping [OWASPCrypto].

## 8. Signatures and key agreement

A **signature** lets many parties check what one party made. Parcel can sign its release manifest with a private key kept on the build machine; every customer holds only the public key. With Ed25519, a public key is 32 bytes and a signature is 64 bytes [RFC8032]. Change one byte of the manifest and the check fails, and a check with another key fails too. Which algorithm? TLS 1.3 itself lists RSA (PKCS#1 and PSS), ECDSA and EdDSA (Ed25519 and Ed448) among its signature schemes [RFC9846], so certificates in the wild use all of them and a client must accept what servers present. For signatures you create yourself in a new design, a modern curve such as Ed25519 gives small keys and signatures, as the sizes above show, through a library with one obvious call.

**Key agreement** lets two parties who have never met compute the same secret by swapping public values, so the secret itself never crosses the network. TLS uses it to get the keys for fast symmetric encryption. The raw shared secret is not used as a key directly: the library's own X25519 example passes it through a key derivation function, here HKDF, to get a key of the right shape [CryptoX25519]. Key agreement alone does not say who is on the other end. The last line of the block shows why: an attacker who substitutes their own public value gets a different secret with each side, and neither side can tell. In TLS the signature in the server's certificate chain is what ties the exchange to a name. Nor does key agreement encrypt data. To encrypt to someone's public key, OWASP says to use a maintained library that implements an established hybrid scheme such as HPKE, which combines key establishment, key derivation and authenticated symmetric encryption, and notes that X25519 does not encrypt stored data by itself [OWASPCrypto].

```python
from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives.serialization import Encoding, PublicFormat

def verdict(label, fn):
    try:
        fn(); print(f"{label:38} accepted")
    except InvalidSignature:
        print(f"{label:38} REJECTED")

# A signature: anyone with the public key can verify; only the private key can sign.
sk = Ed25519PrivateKey.generate()
pk = sk.public_key()
manifest = b"release 1.4.2 sha256=" + b"ab" * 32
sig = sk.sign(manifest)
print("public key", len(pk.public_bytes(Encoding.Raw, PublicFormat.Raw)), "bytes; signature", len(sig), "bytes")
verdict("signature on the manifest", lambda: pk.verify(sig, manifest))
verdict("signature, manifest changed", lambda: pk.verify(sig, manifest.replace(b"1.4.2", b"1.4.3")))
verdict("signature checked with another key", lambda: Ed25519PrivateKey.generate().public_key().verify(sig, manifest))

# Key agreement: two parties swap public keys and each computes the same secret, which never crosses the wire.
a, b = X25519PrivateKey.generate(), X25519PrivateKey.generate()
s1, s2 = a.exchange(b.public_key()), b.exchange(a.public_key())
key = HKDF(algorithm=hashes.SHA256(), length=32, salt=None, info=b"parcel demo").derive(s1)   # never use the raw secret as a key
print("both sides computed the same secret:", s1 == s2, "| derived key:", len(key), "bytes")
# A man in the middle who swaps in his own public key gets a different secret on each side; the exchange alone does not authenticate.
m = X25519PrivateKey.generate()
print("with a swapped-in key the two sides now disagree:", a.exchange(m.public_key()) != b.exchange(m.public_key()))
```

```text
public key 32 bytes; signature 64 bytes
signature on the manifest              accepted
signature, manifest changed            REJECTED
signature checked with another key     REJECTED
both sides computed the same secret: True | derived key: 32 bytes
with a swapped-in key the two sides now disagree: True
```

Why use fresh ephemeral keys for agreement and a long-lived key only for signing? RFC 9846 defines the property: a handshake is **forward secret** with respect to long-term keys if compromising the signature keys after the handshake does not compromise the session key, as long as the session key and everything needed to recreate it have been erased [RFC9846]. A thief who steals the server's certificate key next year cannot read the traffic recorded last year.

## 9. TLS puts them together

TLS 1.3 is designed to prevent eavesdropping, tampering and message forgery [RFC9846]. The handshake uses every tool above. The two sides send key shares and compute shared keys. After that exchange everything is encrypted. The server then sends its certificate, a signature over the entire handshake made with the key in that certificate, and a MAC over the entire handshake [RFC9846].

![[diagram: 04-tls-handshake | A TLS 1.3 handshake. After the key exchange, every message is protected. The client's own checks decide whether it trusts the server.]]

What the client does with those messages is where the security lives. It must check that the certificate chains to a root it trusts, that the signature and MAC are valid, that the certificate is within its validity dates, and that it names the host the client meant to reach. RFC 9525 specifies how a client matches the name it meant to reach against the identifiers in the certificate, such as a DNS name in the subjectAltName field [RFC9525]. Python's default client context requires a certificate, and a client context enables hostname checking by default [PySSL].

The block makes a throwaway certificate authority and two certificates for `parcel.test` at run time, one valid and one that expired an hour ago, starts TLS 1.3 servers on the loopback address (ports 48620 and 48621), and connects five times with different client settings. The servers' keys are written only to a temporary folder, which the program deletes at the end, and no key is printed. Run it on a machine where those two ports are free.

```python
import datetime, os, shutil, socket, ssl, tempfile, threading
from cryptography import x509
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import ec
from cryptography.x509.oid import NameOID

def make(subject, issuer_name, issuer_key, san=None, ca=False, valid=(-1, 60)):    # valid: minutes before and after now
    key = ec.generate_private_key(ec.SECP256R1())            # throwaway keys, made up at run time
    now = datetime.datetime.now(datetime.timezone.utc)
    b = (x509.CertificateBuilder().subject_name(x509.Name([x509.NameAttribute(NameOID.COMMON_NAME, subject)]))
         .issuer_name(x509.Name([x509.NameAttribute(NameOID.COMMON_NAME, issuer_name)])).public_key(key.public_key())
         .serial_number(x509.random_serial_number()).not_valid_before(now + datetime.timedelta(minutes=valid[0]))
         .not_valid_after(now + datetime.timedelta(minutes=valid[1]))
         .add_extension(x509.BasicConstraints(ca=ca, path_length=None), critical=True))
    if san:
        b = b.add_extension(x509.SubjectAlternativeName([x509.DNSName(san)]), critical=False)
    return key, b.sign(issuer_key or key, hashes.SHA256())

def pem(cert): return cert.public_bytes(serialization.Encoding.PEM)
ca_key, ca_cert = make("Parcel demo CA", "Parcel demo CA", None, ca=True, valid=(-180, 180))
good_key, good_cert = make("parcel.test", "Parcel demo CA", ca_key, san="parcel.test")
old_key, old_cert = make("parcel.test", "Parcel demo CA", ca_key, san="parcel.test", valid=(-120, -60))   # expired an hour ago
d = tempfile.mkdtemp()
try:
    def write(name, data):
        path = os.path.join(d, name); open(path, "wb").write(data); return path
    ca_path = write("ca.pem", pem(ca_cert))
    def serve(cert, key, port, n):
        ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER); ctx.minimum_version = ssl.TLSVersion.TLSv1_3
        ctx.load_cert_chain(write(f"{port}.pem", pem(cert)),
                            write(f"{port}.key", key.private_bytes(serialization.Encoding.PEM, serialization.PrivateFormat.PKCS8, serialization.NoEncryption())))
        listener = socket.socket(); listener.bind(("127.0.0.1", port)); listener.listen(4)
        def run():
            for _ in range(n):
                conn, _ = listener.accept()
                try:
                    with ctx.wrap_socket(conn, server_side=True) as tls:
                        tls.sendall(tls.recv(100).upper())
                except (ssl.SSLError, OSError):
                    pass                                              # the client refused the handshake
        threading.Thread(target=run, daemon=True).start()
    GOOD, EXPIRED = 48620, 48621                                      # loopback ports from this lecture's range
    serve(good_cert, good_key, GOOD, 4); serve(old_cert, old_key, EXPIRED, 1)

    def connect(label, ctx, name, port=GOOD):
        try:
            with socket.create_connection(("127.0.0.1", port)) as raw, ctx.wrap_socket(raw, server_hostname=name) as tls:
                tls.sendall(b"hello"); reply = tls.recv(100)
                print(f"{label:38} connected {tls.version()} {tls.cipher()[0]}, reply {reply.decode()}")
        except ssl.SSLCertVerificationError as e:
            print(f"{label:38} REFUSED: {e.verify_message}")

    default = ssl.create_default_context()                        # verifies against the system's trusted roots
    trusting = ssl.create_default_context(cafile=ca_path)         # also trusts our demo CA, and nothing else
    unchecked = ssl.create_default_context(); unchecked.check_hostname = False; unchecked.verify_mode = ssl.CERT_NONE

    connect("default roots, parcel.test", default, "parcel.test")
    connect("demo CA trusted, parcel.test", trusting, "parcel.test")
    connect("demo CA trusted, evil.test", trusting, "evil.test")
    connect("verification switched off, evil.test", unchecked, "evil.test")
    connect("demo CA trusted, expired certificate", trusting, "parcel.test", EXPIRED)
finally:
    shutil.rmtree(d)                                              # delete the throwaway key files, even after an error
```

```text
default roots, parcel.test             REFUSED: unable to get local issuer certificate
demo CA trusted, parcel.test           connected TLSv1.3 TLS_AES_256_GCM_SHA384, reply HELLO
demo CA trusted, evil.test             REFUSED: Hostname mismatch, certificate is not valid for 'evil.test'.
verification switched off, evil.test   connected TLSv1.3 TLS_AES_256_GCM_SHA384, reply HELLO
demo CA trusted, expired certificate   REFUSED: certificate has expired
```

The first line is the default client refusing a certificate it cannot chain to a trusted root. The second passes because I told the client to trust the demo authority and nothing else. Trust is a list you control: a client trusts whichever roots its store holds, and nothing in the protocol says which roots are right. The third fails on a name mismatch. The fifth fails on the dates. The fourth line is the bug to remember. With `check_hostname` off and `CERT_NONE`, the client connected to a server whose certificate does not name `evil.test`, and said nothing. The reply came back, the traffic was encrypted, and the cipher was as strong as in the other lines. Nothing was verified.

The expired row is not a toy either, because certificate lifetimes are getting shorter. A CA/Browser Forum ballot adopted in 2025 sets a schedule that reduces the maximum validity of public TLS certificates from 398 days to 47 days, starting in March 2026 and ending in March 2029 [CABF]. The consequence for an engineer is operational: certificates will be renewed far more often, so renewal must be automatic and an expiry date is a monitored metric, because the failure above, a refused handshake, is exactly what an expired certificate produces for every client at once.

## Worked example

The programs above ran in one session, in order, on Python 3.12.10 with `cryptography` 50.0.2 and OpenSSL 3.0.16. All keys are generated at run time and never printed. The diagram collects the misuses that failed in them, and the table gives the results.

![[diagram: 04-misuse | The misuses shown failing in this lecture, what each gives an attacker, and the tool that replaces it.]]

| Test | Result |
|---|---|
| One input bit flipped in SHA-256 | 140 of 256 output bits differ |
| Argon2id at the OWASP minimum: two users, same password | two different strings; wrong password refused; old setting flagged for re-hash |
| Guesses per second, six runs: SHA-256, Argon2id (19 MiB, t=2, p=1), scrypt $2^{17}$ | 0.6 to 1.05 million, 19 to 23, 1.2 to 1.8 |
| Token seeded with the clock; Mersenne Twister after 624 outputs | seed recovered from 3,601 candidates; next outputs predicted |
| Share links: untouched; id edited; expiry edited; after expiry; tag cut; tag from another key; non-ASCII tag; not a link | 1 accepted; 5 rejected for a bad tag; 1 expired; 1 malformed |
| Early-exit comparison, my step-count model | tag recovered in 2,730 queries instead of $2^{256}$ |
| SHA-256(key + message) forged by length extension; the same against HMAC | accepted; rejected |
| AES-GCM: untouched; one bit flipped; moved to another record | accepted; rejected; rejected |
| Same nonce twice, AES-GCM and ChaCha20-Poly1305 | the XOR of the two ciphertexts equals the XOR of the two plaintexts, both |
| ECB, six blocks of which five are equal; CTR edit without the key | 2 distinct blocks; `100` became `900`; AES-GCM refuses the same edit |
| Sealed records: untouched; moved; bit flipped; version changed | opened; refused; refused; refused |
| Master-key rotation across 3 records | 3 wrapped keys re-written, data ciphertext unchanged; stale copy refused after retirement |
| Ed25519 on a manifest: genuine; changed; another key | accepted; rejected; rejected |
| TLS client: system roots; demo CA; wrong name; verification off with wrong name; expired certificate | refused; connected; refused; connected; refused |

Three of these are the points to remember. The speed gap is the reason password hashes exist, and it is large. A tag with a changed id or expiry is rejected, so the link cannot be edited, but only because HMAC and a full-length constant-time check were used. And the fourth TLS row connects to a server whose name does not match, with nothing checked: encryption without verification protects you from eavesdroppers and not from the person you are talking to.

## Limits and open questions

**Algorithms age.** A system that cannot swap its hash cannot follow a retirement schedule, and SHA-1's is the worked case in section 2. Keep the algorithm replaceable: store an identifier with each hash and each ciphertext, which NIST (for passwords) and OWASP (for encrypted data) recommend as a stored scheme and cost factor or a key id [NIST63B] [OWASPCrypto]. The next generation is already standardized. NIST published FIPS 203, 204 and 205, a key-encapsulation mechanism and two signature schemes derived from CRYSTALS-Kyber, CRYSTALS-Dilithium and SPHINCS+, on August 13, 2024, and says they can and should be put into use now [NISTPQC]. NIST's project page, as read on November 24, 2026, says quantum machines that could break today's public-key systems "may be years or decades away", that NIST will deprecate and remove quantum-vulnerable algorithms from its standards by 2035, and that it selected a further key-encapsulation mechanism, HQC, on March 11, 2025 [NISTPQC]. One reason to plan now is that traffic recorded today can be attacked later. That last reason is my inference, not a quotation.

**What was run, and what was proved.** The demonstrations show behavior, not security. They show that a flipped bit is detected, that a repeated nonce leaks a XOR, that a wrong name is refused. They do not show that AES-GCM is secure, which rests on analysis by cryptographers and years of attempted attacks. Treat the maintained library as a boundary you cannot inspect in an afternoon: you rely on it, keep it updated and do not modify it. OWASP adds that you need processes to change the algorithm or the library if a vulnerability is found [OWASPCrypto]. My SHA-256 and my step-counting model exist to teach a failure; neither belongs in production code.

**Side channels.** A correct algorithm can still leak through its timing, its memory use or its error messages. The Python documentation says `compare_digest` reduces the vulnerability to timing attacks; the wording is "reduce", not "eliminate" [PyHmac]. A decryption routine that reports different failures for different causes tells an attacker which part of a forgery was accepted. That is my reasoning, not a point from the sources. The wrapper in section 7 raises one error for every failure for that reason.

**0-RTT and the cost of speed.** TLS 1.3 lets a returning client send application data in its first flight. RFC 9846 states that its security properties are weaker: the protocol gives no forward-secrecy guarantee for this data, so a client should assume it is not forward secret, and there are no guarantees of non-replay between connections [RFC9846]. My reading is that a server should accept early data only for requests that are safe to repeat, and should apply the replay-limiting mechanisms the RFC describes in its section 8 [RFC9846].

**Trust is a list, and the list is policy.** Anything that sets the trust list, such as the operating system's store, a bundled certificate file or a corporate proxy that installs its own root, decides which servers a client accepts. Our demonstration worked because we added a root. Revocation, certificate transparency and pinning are all ways to deal with a root or certificate that should no longer be trusted; I did not open sources on them for this lecture and do not describe them here. The question to carry to your threat model is: who can change what this client trusts?

**Encryption moves the problem to the key.** Encrypting a file store with a key kept next to it protects against a lost disk and not against the host. This is the lesson of the least-privilege lecture again: the component that holds the key is a high-value target, and the smaller and more separate it is, the better. A signature proves that the key holder signed, not that what was signed is good. A certificate proves a name, not honesty. A MAC proves the sender held the key, so if the key is stolen, forgeries are indistinguishable from genuine messages. Cryptography turns a large problem, trust in the data, into a smaller one, trust in the key. That is a great trade, and the smaller problem is still yours.

**Established, and what I measured.** Established by the sources: the definitions of the tools and their inputs; the nonce rule, its consequence and the invocation limit [RFC5116] [NIST38D]; the handshake's messages and the roles of signature and MAC [RFC9846]; the password settings OWASP recommends [OWASPPw]; the dates NIST gives for SHA-1 and the post-quantum standards [NISTSHA1] [NISTPQC]. Measured by me: the guess rates, six runs on one busy machine; the ratios and direction should hold elsewhere, the absolute numbers will not. Not covered and not verified by me: revocation, certificate transparency, pinning, hardware security modules, and how modern password-cracking hardware changes the attacker's rate.

## In practice

**In a design review**, ask three questions of every box that holds a key: who can read it, how is it rotated, and what is the plan when it leaks. Ask of every token or link: who can forge it, and what does the server check first. Ask of every stored secret: is it hashed (a password), encrypted (data the service must read back), or not stored at all.

**In a code review**, search for these. `hashlib.md5`, `hashlib.sha1`, or `sha256` near the word password. `random.` anywhere near a token, salt, nonce or key. `==` on a tag, signature or token. `verify=False`, `CERT_NONE`, `check_hostname = False`, `rejectUnauthorized: false`. Any call that constructs an AEAD with a nonce chosen by the caller rather than the library or a wrapper. `ECB`, or `CBC` and `CTR` with no MAC. Keys, tokens or passwords as string literals, in environment files that are committed, or in logs. A hand-written cipher, MAC or random generator.

**In your tests**, keep the table from section 7: untouched, flipped bit, wrong record, wrong key, and the nonce-uniqueness count. Test that your TLS configuration refuses a certificate for the wrong name. Test password verification and the re-hash path.

**Metrics to watch**: days until the earliest certificate expiry; how many accounts still hold an old password-hash setting; how many records still use a retired master key; the number of failed authentications per second on tags and signatures, since a spike is somebody probing.

A configuration worth keeping next to the code, so a change to it is reviewed:

```yaml
crypto_policy:
  passwords:    {algorithm: argon2id, memory_kib: 19456, iterations: 2, lanes: 1, rehash_at_login: true}
  tokens:       {source: secrets, bytes: 32}
  links:        {mac: hmac-sha256, tag_bytes: 32, check_order: [tag, expiry], compare: constant_time}
  records:      {aead: aes-256-gcm, data_key: per_record, kek: key_service, associated_data: [version, record_id]}
  tls:          {min_version: "1.3", verify_certificates: true, verify_hostname: true, expiry_alert_days: 21}
  rotation:     {kek_days: 365, on_suspected_compromise: immediate, process_tested_quarterly: true}
```

Common mistakes at work: encrypting without authenticating; hashing passwords with a general-purpose hash and a salt, which is better than nothing and still fast; truncating tags for shorter URLs; one key for every purpose; keeping the key beside the data; switching off certificate checks "for the test environment" and shipping the flag; and treating encryption as the finish line when the design question was who holds the key.

## Explain it back

<details><summary>Explain to a colleague why a hash, a MAC and a signature are three different tools.</summary>

A good explanation covers:
- Ask who can check and who can make: a hash needs no key, so anyone can make it and it proves nothing about the author.
- A MAC uses a shared key, so only holders can make or check a tag; it proves a holder made it, but not which one.
- A signature splits the key: only the private key holder can sign, anyone with the public key can check, so it fits publishing to many parties.
- Pick by the question: same content (hash), edited in transit by an outsider (MAC), published to the world (signature).

</details>

<details><summary>Explain why SHA-256 is wrong for passwords even with a salt, and what you use instead.</summary>

A good explanation covers:
- The attacker has the stolen database and guesses offline, so speed helps them; SHA-256 allowed about a million guesses a second in my runs.
- A salt stops precomputed tables and forces per-account work, but does not slow each guess.
- Argon2id at 19 MiB, 2 iterations, 1 lane was about 20 to 30 guesses a second on the same machine: tens of thousands of times slower, and memory-hard so special hardware helps less.
- The parameters are stored in the PHC string, so cost can rise and hashes are upgraded at the next login.

</details>

<details><summary>Explain what a nonce is, what happens when it repeats, and how a design makes a repeat impossible.</summary>

A good explanation covers:
- A number used once per message under one key; the AEAD needs it to make a fresh keystream.
- A repeat makes the XOR of two ciphertexts equal the XOR of the plaintexts, and the RFCs say it also breaks authenticity.
- Random 96-bit nonces are safe up to a limit (NIST: at most $2^{32}$ messages per key), so rotate keys or use a key per record.
- A wrapper that generates the nonce and never shows it removes the caller's chance to reuse one.

</details>

<details><summary>Explain what TLS verifies and what you lose if you switch verification off.</summary>

A good explanation covers:
- The chain of the certificate to a trusted root, the dates, the name against the host you meant to reach, and the signature and MAC over the handshake.
- Without those checks the traffic is still encrypted, but the other end may be an attacker; encryption stops eavesdroppers, verification ties the channel to the right server.
- The trust list is policy: whoever can add a root decides who the client accepts.
- Expiry is a failure mode too, and certificate lifetimes are shrinking toward 47 days.

</details>

## Interview questions

<details><summary>1. What is the difference between a hash, a MAC, encryption and a signature? When do you use each?</summary>

**Model answer.** I ask who can check and who can make. A hash has no key: anyone can compute it, so it tells me content matches a fingerprint I already trust and nothing about the author. A MAC uses a shared secret: only holders can make or check a tag, so it detects edits by outsiders, for example on a link or a cookie. Authenticated encryption uses a shared secret to hide the data and to detect changes. A signature uses a key pair: one party signs, anyone verifies, which is right for releases and certificates. Encoding such as base64 is none of these.

**Common weak answer.** "A hash is one-way encryption." It is not encryption at all, has no key, and the answer misses the question that decides the tool.

**Follow-up: A download page lists the SHA-256 of a file next to the file. What does that protect against?** Corruption in transit. It does not protect against an attacker who can change the page, since they can change both. A signature checked against a public key obtained separately does.

</details>

<details><summary>2. How should a service store passwords?</summary>

**Model answer.** Not in the clear and not with a fast hash. Use Argon2id, with a unique random salt per password, at least OWASP's minimum of 19 MiB, 2 iterations and 1 lane, tuned by benchmarking on my own hardware. Store the full PHC string so the parameters travel with the hash. At each successful login check whether the stored cost is below policy and re-hash if so. Optionally add a pepper kept in a vault, as defense in depth, knowing it cannot be rotated without resets. Fast hashes fail because the attacker guesses offline at about a million a second; my measurement was tens of thousands of times faster than Argon2id.

**Common weak answer.** "Hash it with SHA-256 and a salt." The salt stops lookup tables but each guess is still cheap, which is the whole problem.

**Follow-up: A year from now you want to double the cost. How?** Change the policy; each login that verifies against an older string is re-hashed with the new one. Accounts that do not log in keep the old hash until they do, so a forced reset is the fallback for long-dormant accounts.

</details>

<details><summary>3. Why do we use HMAC instead of SHA-256(key + message) for a signed link?</summary>

**Model answer.** SHA-256 ends with the message length and its digest is its internal state, so anyone with a valid tag can continue hashing from it and append data without the key: a length-extension attack. I showed a forged link with a later `exp` field accepted under hash(key + message) and rejected under HMAC, which RFC 2104 designs to avoid this. I also check the tag before parsing the fields, compare with `hmac.compare_digest` on bytes, and keep the tag full length.

**Common weak answer.** "HMAC is just more secure." It does not name the attack, so it cannot tell when a construction is also unsafe.

**Follow-up: What if I use SHA3-256(key + message)?** I did not test it, and I would not build on a property of one hash's internals when a standard construction exists. HMAC is the construction with a library function, an RFC and a long record of analysis, so I use it whatever the hash underneath.

</details>

<details><summary>4. What happens if an AES-GCM nonce is reused, and how do you prevent it?</summary>

**Model answer.** Both messages use the same keystream, so the XOR of the ciphertexts is the XOR of the plaintexts, and a known plaintext reveals the other; I showed it for AES-GCM and ChaCha20-Poly1305. RFC 5116 adds that authenticity and integrity protection under that key are undermined too. Prevent it by never choosing nonces by hand: a wrapper generates a fresh random 96-bit nonce per message, and I use a new data key per record or rotate keys, since NIST bounds random-nonce GCM at $2^{32}$ messages per key, where the collision chance is about $2^{-33}$.

**Common weak answer.** "Use a counter and increment it." NIST describes a counter-based (deterministic) construction, in which a fixed field identifies the device or context and the rest counts [NIST38D], but it needs the counter state kept safe. A restored backup or two writers sharing one key can repeat a value (my reasoning), and a random nonce with a key per record avoids the state altogether.

**Follow-up: What does associated data add?** It is authenticated but not encrypted, so binding the record id makes a valid ciphertext refuse to decrypt under another record: a blob copied from one row to another fails.

</details>

<details><summary>5. A teammate sets verify=False so the staging test passes. What is lost, and what would you do instead?</summary>

**Model answer.** The client no longer checks who it is talking to. Traffic stays encrypted, and my demo connected to a server that did not name the host, with the same cipher as the verified connection, so an attacker in the path can terminate the connection. I would find why verification failed: usually a private CA, a name mismatch or an expired certificate. Then trust the staging CA in a dedicated trust store, as in my block, fix the name, and keep the check on everywhere. I would also add a test that the client refuses a wrong-name certificate, and alert on certificate expiry.

**Common weak answer.** "It is only staging, and the traffic is still encrypted." The flag has a habit of reaching production, and encryption without verification protects against the wrong attacker.

**Follow-up: Who decides which CAs your client trusts?** Whoever controls its trust store: the operating system, a bundled file, or a proxy that installs its own root. That is why the trust list belongs in the threat model.

</details>

<details><summary>6. Design encryption at rest for Parcel's stored files. How do the keys work and how do you rotate?</summary>

**Model answer.** Envelope encryption. Each file gets its own data key; AES-256-GCM encrypts it with a fresh nonce and the record id and a version as associated data. The data key is wrapped under a master key held in a separate key service, and stored beside the file with the master key's id. The caller sees one `seal` and one `unseal`, and one error type. Rotation re-wraps data keys under a new master key, touches no file data, and is quick however large the store; then I retire the old key and re-wrap or re-create copies, including backups. Threat: the key service now holds the high-value secret, so it is small, separate and logged.

**Common weak answer.** "Encrypt the disk with AES." It protects a lost disk, not the host, and does not give per-record binding, rotation or detection of edits.

**Follow-up: Why a key per record rather than one key for everything?** It bounds the damage of one leaked data key, and means no key encrypts enough messages for random-nonce collisions to matter.

</details>

<details><summary>7. A reset-token generator uses Python's `random` module. What is the attack and the fix?</summary>

**Model answer.** `random` is a deterministic Mersenne Twister, documented as unsuitable for cryptographic purposes. If it is seeded from the clock, an attacker tries every second in a window: an hour was 3,601 candidates and one match. Even with a secret seed, 624 observed 32-bit outputs let the attacker rebuild the state and predict the rest. The fix is `secrets.token_urlsafe(32)`, passing the length explicitly because the default can change. Treat predictable ids as an authentication bug.

**Common weak answer.** "Make the token longer." A long token from a predictable generator is still predictable.

**Follow-up: How would you check an existing system?** Search for `random.` near tokens, and test whether outputs can be predicted from a sample. A token that must be unguessable should also be single-use and expire, so a guess has a short life.

</details>

## Check yourself

<details><summary>You need to know that a downloaded file matches what the publisher released, and you want any customer to be able to check it. Hash, MAC or signature?</summary>A signature. A hash alone proves the content matches only if you get the hash from a trusted source. A MAC needs a shared secret, so every customer would hold a key that could also forge releases. A signature is made with the publisher's private key and checked with a public key anyone can hold.</details>

<details><summary>Why is SHA-256 a poor choice for storing passwords, even with a salt?</summary>It is fast, and speed helps an attacker who steals the hashes and guesses offline. In my runs it made hundreds of thousands to a million guesses a second, against about 20 for Argon2id at OWASP's minimum. A slow, memory-hard password hash with a unique salt per password makes each guess expensive.</details>

<details><summary>In the share-link code the tag is checked before the expiry. Why that order?</summary>Because nothing in a link can be trusted until its tag is valid, including the expiry. An attacker can edit the expiry freely. If the code read the expiry first, it would be acting on attacker-chosen data. Checking the tag first means every field that follows has been authenticated.</details>

<details><summary>Two messages are encrypted with the same AES-GCM key and the same nonce. What can an attacker who sees both ciphertexts learn?</summary>The XOR of the two plaintexts: the ciphertext bodies XOR to the same value as the plaintexts do. If the attacker knows or guesses one message, the other follows. RFC 5116 also says nonce reuse undermines the authenticity and integrity protection the key provides.</details>

<details><summary>A developer sets the TLS client to skip certificate and hostname verification so that a test works. Traffic is still encrypted. What is lost?</summary>The client no longer checks who it is talking to. An attacker who sits in the path can present any certificate and the client accepts it, so the encrypted channel may end at the attacker. Encryption stops eavesdroppers on the wire, and verification is what ties the channel to the intended server.</details>

## References
