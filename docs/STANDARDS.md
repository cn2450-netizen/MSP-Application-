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

1. Apps, services and jobs must be TypeScript in strict mode. PowerShell is used only on Windows computers, SQL only for the database.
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

### 4.1 Connections (TLS)

| | Rule |
|---|---|
| Versions | TLS 1.3 preferred, TLS 1.2 allowed. SSL, TLS 1.0 and TLS 1.1 are off |
| Key exchange | X25519MLKEM768, X25519, P-256, P-384, in that order |
| Certificates | ECDSA P-256 preferred, RSA 2048 or larger allowed. 90 days or less, renewed automatically |
| HTTP | Redirects to HTTPS. HSTS is set for two years |

Allowed ciphers:

| TLS 1.3 | TLS 1.2 |
|---|---|
| `TLS_AES_256_GCM_SHA384` | `ECDHE-ECDSA-AES256-GCM-SHA384` |
| `TLS_AES_128_GCM_SHA256` | `ECDHE-RSA-AES256-GCM-SHA384` |
| `TLS_CHACHA20_POLY1305_SHA256` | `ECDHE-ECDSA-AES128-GCM-SHA256` |
| | `ECDHE-RSA-AES128-GCM-SHA256` |

Never allowed: CBC ciphers, RC4, DES, 3DES, export or anonymous ciphers, RSA key exchange, MD5, SHA-1.

- ChaCha20 is allowed in TLS 1.3 because the gateway cannot turn it off there. It is left out of TLS 1.2 so those connections use only NIST-approved ciphers.
- Connections inside the cluster that carry customer data must also use TLS. Encryption between workers is an extra layer, not a replacement.
- Certificate checks must never be turned off, in agents or in services.
- Agents must not pin a single TLS version. They set 1.2 as the minimum and use the newest the computer supports.
- Addresses that carry customer data must not go through a proxy that can read them, unless that company has signed the agreements our customers need.

Supported computers: Windows 10 version 1809 or newer, Windows 11, and Windows Server 2019 or newer. Older ones are handled case by case and written down as an exception.

### 4.2 Stored data

| Data | Encryption |
|---|---|
| Worker drives and app volumes | LUKS2, AES-256-XTS (512-bit key) |
| Customers' Windows drives | BitLocker, XTS-AES-256 |
| Backups | restic (AES-256-CTR with Poly1305), encrypted on the customer's computer, one password per computer |
| BitLocker recovery keys, backup file names | AES-256-GCM in the app, with a separate key per customer |
| MeshCentral saved passwords and two-factor secrets | AES-256-GCM (`dbRecordsEncryptKey`) |

### 4.3 Passwords, tokens and signatures

| Use | Rule |
|---|---|
| Passwords people choose | Argon2id. Where a product does not offer it, that product's strongest setting |
| Tokens and API keys | At least 256 random bits. Only a SHA-256 hash is stored |
| Comparing secrets | Always in constant time |
| Hashes | SHA-256 or stronger |
| Signatures and SSH keys | Ed25519 or ECDSA P-256. RSA 3072 or larger if neither works |
| Agent installers and updates | Signed, and the signature checked before installing |

### 4.4 Keys

1. Encryption must use well-known libraries. We never write our own.
2. Each key must have one purpose. Customer keys are never shared between customers.
3. Every encrypted value must record which key made it, so keys can be changed without downtime.
4. Keys must be changed every 12 months, and right away if one may have leaked or someone with access leaves.
5. A key must never be stored next to the data it protects. A copy goes in the vault, with one printed copy.

## 5. Healthcare

These rules support HIPAA. They do not make anyone compliant. That also takes a risk analysis, written policies and signed agreements.

Points to settle with a compliance advisor:

- [ ] **FIPS 140 validated encryption.** The algorithms above are strong, but most of the software used here is not a FIPS-validated build, and restic and WireGuard use ciphers that are not on NIST's approved list. Is that acceptable for our customers?
- [ ] **How long** audit logs and backups must be kept.
- [ ] **Which outside companies** need a signed agreement.

## 6. Where the current system falls short

Found while writing this. The current system stays as it is unless noted.

| Item | Today | New platform |
|---|---|---|
| BitLocker recovery keys | Encrypted with pgcrypto's default, AES-128, one key for all customers | AES-256-GCM, one key per customer |
| Agent PowerShell | Pinned to TLS 1.2 only | 1.2 as the minimum, 1.3 where available |
| Ciphers on the gateway | Cilium 1.20 has no setting for them, so its defaults apply | Scan the defaults, then set the list above when Cilium supports it |
| Automated tests and code style checks | None for the apps | Section 3 |
| Shared code | Copied between the two apps | One library |
