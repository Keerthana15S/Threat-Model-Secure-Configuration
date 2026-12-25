# Prioritized Hardening Checklist
## P0 — Before launch
- [ ] Enforce HTTPS and redirect HTTP to HTTPS.
- [ ] Enforce server-side authorization and task ownership checks for every endpoint.
- [ ] Use parameterized SQL / safe ORM queries.
- [ ] Hash passwords with Argon2id or bcrypt using appropriate parameters.
- [ ] Set session cookies to Secure, HttpOnly and SameSite.
- [ ] Keep secrets out of source code; use environment variables or a secret manager.
- [ ] Disable debug mode and remove default/test accounts in production.

## P1 — Strongly recommended
- [ ] Add MFA for administrators.
- [ ] Rate-limit login, password reset and API endpoints.
- [ ] Add CSRF protection for state-changing requests.
- [ ] Encode output and apply a restrictive Content Security Policy.
- [ ] Validate file uploads if the feature exists.
- [ ] Redact secrets and personal data from logs.
- [ ] Encrypt backups and test restoration.

## P2 — Ongoing
- [ ] Patch framework, libraries and server dependencies regularly.
- [ ] Run dependency and vulnerability scans before releases.
- [ ] Test authorization using two separate student accounts.
- [ ] Review admin access and audit logs periodically.
- [ ] Monitor unusual traffic and failed-login spikes.
- [ ] Document incident response and recovery steps.
