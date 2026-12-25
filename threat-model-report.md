# Threat Model and Secure Configuration
## Project: Student Task Manager Web Application

**Scope:** A small web application where students register/sign in and create, view, update and delete personal tasks. Administrators can manage accounts and review audit logs. Password-reset and notification emails are sent through an external email provider.

## 1. Objective
Identify realistic threats to the application's assets and recommend proportionate defensive controls.

## 2. Assumptions and assets
- Users access the application through a browser over HTTPS.
- Each student should access only their own tasks.
- Administrators have separate privileged accounts.
- Passwords are stored as salted, slow password hashes (never plaintext).
- The database and email provider are separate dependencies.

**Important assets:** account credentials, personal details, task content, session cookies/tokens, password-reset tokens, database backups and audit logs.

## 3. Architecture and trust boundaries
See `threat-model-diagram.png`.
- User/browser to application: untrusted internet traffic; enforce HTTPS and validate all input.
- Application to database: private service connection; use least-privilege database credentials and parameterized queries.
- Application to email provider: external dependency; protect API keys and handle provider failures safely.
- Administrator access: privileged path; require MFA and record administrative actions.

## 4. STRIDE threat analysis
| STRIDE category | Example threat | Main control |
|---|---|---|
| Spoofing | Attacker uses a stolen password or session | MFA, secure password hashing, session rotation and expiry |
| Tampering | User changes another user's task ID and edits their task | Server-side ownership checks on every task operation |
| Repudiation | User denies deleting a task | Timestamped, access-controlled audit logs |
| Information disclosure | SQL injection or exposed backup reveals task data | Parameterized queries, encryption, restricted backups |
| Denial of service | Repeated login or task requests overload service | Rate limits, request size limits, monitoring and backups |
| Elevation of privilege | Student accesses administrator functions | Role-based access control and server-side authorization |

## 5. Risk register
Scoring: Likelihood (L) and Impact (I) are each 1–5. Risk score = L × I. Priority: Critical 20–25, High 12–19, Medium 6–11, Low 1–5.

| ID | Risk / abuse case | L | I | Score | Priority | Mitigation |
|---|---|---:|---:|---:|---|---|
| R1 | SQL injection exposes or changes records | 3 | 5 | 15 | High | Parameterized queries; safe ORM use; input validation |
| R2 | Broken access control exposes another student's tasks | 4 | 5 | 20 | Critical | Check ownership on server for every read/write; deny by default |
| R3 | Account takeover through weak/reused passwords | 4 | 4 | 16 | High | Strong password policy, MFA, login rate limiting, secure password hashing |
| R4 | Cross-site scripting steals session or changes page content | 3 | 4 | 12 | High | Context-aware output encoding, sanitization where needed, Content Security Policy |
| R5 | CSRF triggers unwanted task/account changes | 3 | 3 | 9 | Medium | CSRF tokens, SameSite cookies, origin checks |
| R6 | Session token theft or fixation | 3 | 4 | 12 | High | Secure, HttpOnly, SameSite cookies; rotate on login; idle and absolute expiry |
| R7 | Password-reset token is guessed or reused | 2 | 4 | 8 | Medium | Random single-use short-lived tokens; store token hash; rate limit |
| R8 | DoS from automated requests | 3 | 3 | 9 | Medium | Rate limiting, payload limits, monitoring and recovery plan |
| R9 | Secrets or personal data leak through logs/backups | 2 | 5 | 10 | Medium | Secret manager, log redaction, encrypted and access-controlled backups |
| R10 | Admin account abused to alter users | 2 | 5 | 10 | Medium | MFA, least privilege, separate admin role, audit alerts |

## 6. Prioritized hardening checklist
### P0 — Before launch
- [ ] Enforce HTTPS and redirect HTTP to HTTPS.
- [ ] Enforce server-side authorization and task ownership checks for every endpoint.
- [ ] Use parameterized SQL / safe ORM queries.
- [ ] Hash passwords with Argon2id or bcrypt using appropriate parameters.
- [ ] Store session cookies with Secure, HttpOnly and SameSite attributes.
- [ ] Keep secrets out of source code; use environment variables or a secret manager.
- [ ] Disable debug mode and remove default/test accounts in production.

### P1 — Strongly recommended
- [ ] Add MFA for administrators (and users where practical).
- [ ] Add login, password-reset and API rate limits.
- [ ] Add CSRF protection for state-changing requests.
- [ ] Encode output and apply a restrictive Content Security Policy.
- [ ] Validate file uploads (if enabled): type, size, storage location and malware scanning.
- [ ] Log security events without recording passwords, tokens or sensitive task content.
- [ ] Encrypt backups and restrict access; test restoration.

### P2 — Ongoing security
- [ ] Patch framework, libraries and server dependencies regularly.
- [ ] Run dependency and vulnerability scans before releases.
- [ ] Test authorization with two separate student accounts.
- [ ] Review admin access and audit logs periodically.
- [ ] Monitor unusual traffic and failed login spikes.
- [ ] Document incident response and backup recovery steps.

## 7. Verification / evidence
1. Create two student accounts; confirm Student A cannot view, edit or delete Student B's tasks by changing task IDs.
2. Submit common SQL injection strings in login/search fields; confirm they are treated as data and do not change query behavior.
3. Submit harmless script-like input in task titles; confirm it is displayed as text, not executed.
4. Confirm unauthenticated users cannot access task or admin endpoints.
5. Confirm session cookies have Secure, HttpOnly and SameSite attributes in production.
6. Confirm repeated login attempts are rate-limited.
7. Confirm secrets and tokens do not appear in application logs.

## 8. Limitations
This is a beginner-friendly design assessment based on the stated assumptions, not a penetration test or certification. Reassess the model if file uploads, payments, third-party login, public sharing or additional roles are introduced.
