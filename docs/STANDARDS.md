# Standards for the new platform

Every change is held to these rules, whoever writes it. "Must" is a hard rule. "Should" can be broken with a written reason in the pull request.

Last reviewed: 2026-12-30. Review again every 12 months, and whenever a cipher or protocol below is weakened.

## 1. Security

1. The platform must meet OWASP ASVS Level 2. Any item not met is listed in `SECURITY.md` with a plan.
2. Customer separation must be enforced in the data layer. No query can run without saying who is asking. An item you may not see answers 404, the same as one that does not exist.
3. Every action on a customer's computer or data must be logged: who, what, when, and why where a reason is asked. Logs cannot be edited or deleted from the app.
4. Secrets must never be in code, in GitHub, in a log, or in a web address. They live in Kubernetes Secrets, with a copy in the vault.
5. All input must be checked on the server before it is used. Database queries always use parameters.
6. Two-factor must be on for every login. There are no shared accounts.
7. Each service must have its own account with only the access it needs. Network access is blocked unless a rule allows it.
8. Revealing a recovery key, moving a computer's backups and deleting a customer's data must ask for a reason. The last two also need a second person.

## 2. Code

1. Apps, services and jobs must be TypeScript in strict mode. The Windows agent, and the agent gateway, backup gateway and key service, are Go, so they can use its FIPS-validated module and share code. PowerShell is used only for small tasks on Windows, SQL only for the database.
2. Shared code must live in one library. Files are never copied between apps.
3. Each thing on screen must have one component: one button, one table, one set of status colors.
4. Words on screen must be plain English and say what happened and what to do next.
5. Screens must meet WCAG 2.2 AA: readable contrast, usable by keyboard, and never color alone to show a problem.
6. Error messages must not show internal details. Those go in the log.
7. A comment should explain why, not what.

## 3. Quality and releases

1. All changes must go through a pull request. Nobody pushes to the main branch.
2. A pull request must pass these checks before it can merge: types, code style, tests, known flaws in packages and images, and a scan for leaked secrets.
3. The customer separation test must run on every pull request. It signs in as one customer, tries to reach another's data on every page and address, and must fail to.
4. A bug fix must come with a test that would have caught it.
5. Database changes must be scripts that run in order. They are tested on a copy, and a backup is taken first.
6. Versions must be pinned exactly, for packages, images and tools. Downloads are checked against a known hash.
7. Every version in use must be compared with new security fixes at least weekly.

| Fix | Applied within |
|---|---|
| Being used by attackers now, on something reachable from the internet | 24 hours, or switch it off |
| Critical | 7 days |
| High | 30 days |
| Everything else | 90 days |

## 4. Encryption

### 4.0 The FIPS rule

**Anything that protects customer data must use a FIPS-approved algorithm, run by a module with an active FIPS 140-3 certificate, in its approved mode.** This covers data in the apps, backups, connections in and out, and connections between services.

- When we have a choice, we take the stricter one.
- A part that cannot meet this must be listed in 4.5 with what makes up for it. It is never left out quietly.
- We say "uses FIPS-validated modules". We never say the platform is "FIPS certified". Only modules get certificates.
- Certificates expire. Check them every 6 months at NIST's CMVP site.

| Where | Module |
|---|---|
| Go programs, including our Windows agent | Go Cryptographic Module v1.0.0, certificate 5247, built with `GOFIPS140=v1.0.0` |
| Node.js apps, Postgres, nginx | OpenSSL FIPS provider, certificate 5586 (or 4985), with the settings its security policy requires |
| Windows | The modules built into Windows, on versions where they hold a certificate |

A FIPS app must refuse to start if its module does not load or fails its self-test. A test in every build proves that a forbidden algorithm, such as MD5, is refused.

### 4.1 Connections (TLS)

| | Rule |
|---|---|
| Versions | TLS 1.3 only. TLS 1.2 needs a written exception. Everything older is off |
| Ciphers | `TLS_AES_256_GCM_SHA384` first, then `TLS_AES_128_GCM_SHA256` |
| Key exchange | SecP256r1MLKEM768, P-384, P-256 |
| Certificates | ECDSA P-256 or P-384. 90 days or less, renewed automatically |
| HTTP | Redirects to HTTPS. HSTS is set for two years |

If a TLS 1.2 exception is approved, it may use only `ECDHE-ECDSA-AES256-GCM-SHA384` and `ECDHE-RSA-AES256-GCM-SHA384`.

Never allowed: ChaCha20-Poly1305, plain X25519, CBC ciphers, RC4, DES, 3DES, export or anonymous ciphers, RSA key exchange, MD5, SHA-1 signatures. ChaCha20 and X25519 are strong, but they are not FIPS-approved for this use.

- Traffic that carries customer data must be decrypted only by a server using a validated module. The cluster's gateway passes it through still encrypted. These addresses must not overlap a name the gateway opens itself, because Cilium 1.20 then drops both.
- Connections inside the cluster that carry customer data must also use TLS under these rules.
- Traffic between workers must use IPsec with AES-256-GCM, not WireGuard. It is an extra layer on top of TLS.
- Certificate checks must never be turned off, in agents or in services.
- Addresses that carry customer data must not go through a proxy that can read them, unless that company has signed the agreements our customers need.

Supported computers: Windows 10 version 1809 or newer, Windows 11, and Windows Server 2019 or newer. Computers that no longer get security updates are not supported.

### 4.2 Stored data

| Data | Encryption |
|---|---|
| Recovery keys, backup file names and other sensitive fields | AES-256-GCM in the app, with a separate key per customer |
| Backups | AES-256-GCM on the customer's computer, one password per computer |
| Customers' Windows drives | BitLocker, XTS-AES-256 |
| Worker drives and app volumes | LUKS2, AES-256-XTS (see 4.5) |

### 4.3 Passwords, tokens and signatures

| Use | Rule |
|---|---|
| Passwords people choose, and keys made from passwords | PBKDF2 with HMAC-SHA-256 and at least 600,000 rounds. Argon2, bcrypt and scrypt are not FIPS-approved |
| Tokens and API keys | At least 256 random bits from the validated module. Only a SHA-256 hash is stored |
| Comparing secrets | Always in constant time |
| Hashes | SHA-256, SHA-384 or SHA-512 |
| Signatures | ECDSA P-256 or P-384, or RSA 3072 or larger |
| Agent installers and updates | Signed, and the signature checked before installing |

### 4.4 Keys

1. We never write our own encryption.
2. Each key must have one purpose. Customer keys are never shared between customers.
3. Every encrypted value must record which key made it, so keys can be changed without downtime.
4. Keys must be changed every 12 months, and right away if one may have leaked or someone with access leaves.
5. A key must never be stored next to the data it protects. A copy goes in the vault, with one printed copy.

### 4.5 Known gaps

These parts are not covered by a validated module today. Each must be closed or accepted in writing before real customers move over.

| Part | Gap | What makes up for it, or closes it |
|---|---|---|
| Worker drives (LUKS) | Done by the Linux kernel in Talos, which we have found no certificate for | Sensitive fields and backups are already encrypted by a validated module before they reach the drive |
| Kubernetes, Talos and the cluster's own traffic | The free builds do not turn on FIPS mode | Talos Enterprise is a paid option. Otherwise treat the cluster as untrusted for customer data: it is encrypted before it gets there |
| Remote control | MeshCentral's agent carries its own encryption library, with no certificate we have found | Run sessions through our own agent's connection, which uses the validated Go module. MeshCentral only as an accepted gap |
| Backup program | restic uses Poly1305 and scrypt, which are not approved | Test Kopia, built with the validated Go module and set to `AES256-GCM-HMAC-SHA256`, `HMAC-SHA256` hashing and `pbkdf2-sha256-600000` keys. Its defaults for the last two are not FIPS-approved |

## 5. Healthcare

These rules support HIPAA. They do not make anyone compliant. That also takes a risk analysis, written policies and signed agreements.

Points to settle with a compliance advisor:

- [ ] Review the gaps in 4.5 and say which ones can be accepted.
- [ ] How long audit logs and backups must be kept.
- [ ] Which outside companies need a signed agreement.

## 6. Where the current system falls short

Found while writing this. The current system stays as it is unless noted.

| Item | Today | New platform |
|---|---|---|
| BitLocker recovery keys | Encrypted with pgcrypto's default, AES-128, one key for all customers | AES-256-GCM, one key per customer |
| Agents | PowerShell, pinned to TLS 1.2 | One Go agent, TLS 1.3 only |
| TLS on the gateway | Handled by Cilium, which has no cipher setting in 1.20 and is not a FIPS build | Passed through to a server that uses a validated module |
| Backups | restic: AES-256-CTR with Poly1305 | AES-256-GCM from a validated module |
| Automated tests and code style checks | None for the apps | Section 3 |
| Shared code | Copied between the two apps | One library |
