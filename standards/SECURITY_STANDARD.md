# Security Standard

> **Status:** v2.0.1 · **Owner:** Sertel Sekerci · **Applies to:** every application of mine
> **Last updated:** 2026-12-13
> **Cites:** none

---

## 1. Purpose & scope

This standard governs secrets, authentication and authorisation, input handling, dependencies, transport and
storage protection, container hygiene, and the audit trail.

It does not govern what is written to logs (`LOGGING_STANDARD`), how configuration is loaded
(`CONFIG_DEPLOYMENT_STANDARD`), or the build and deploy pipeline (`CI_CD_STANDARD`); it names the checks those
standards run.

## 2. Principles

1. A secret in source is already leaked; prevention beats rotation.
2. The server decides who may do what; the screen only reflects it.
3. All input is hostile until validated.
4. What the application never uses should not be in it.
5. After an incident, "who did what" must be answerable.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| SECU-1 | No secret in source, an image, a config file in the repo, or a log. A secret found there is an incident: rotate it, then remove it. | Git history and images keep it forever. | [industry] OWASP Secrets Management Cheat Sheet | secret scanner (e.g. gitleaks) in pre-commit and CI | JDG | active |
| SECU-3 | Every endpoint authenticates, or is declared public in the README with the reason. | An endpoint nobody listed is an endpoint nobody protects. | [industry] OWASP ASVS V2 | unit tests that call each route without credentials | JDG | active |
| SECU-4 | Authorisation is checked on the server for each object, not only on the screen. | A hidden button is not access control. | [industry] OWASP Top 10, Broken Access Control | unit tests | JDG | active |
| SECU-5 | Treat all input as hostile: validate type and size, use parameterised queries, encode on output. | Injection is still the commonest hole. | [industry] OWASP Top 10, Injection | unit tests, static analysis | JDG | active |
| SECU-6 | Dependencies are pinned by a lock file, scanned for known vulnerabilities, and updated on a schedule. | An unpatched library is the easiest way in. | [industry] OWASP Top 10, Vulnerable and Outdated Components | CI dependency scan | JDG | active |
| SECU-8 | Run as a non-root user with the minimum permissions the app needs. | A compromise is limited to what the account can do. | [industry] Docker documentation, USER instruction | Dockerfile linter (e.g. hadolint) | JDG | active |
| SECU-10 | Login and other guessable endpoints are rate limited and lock or slow down after repeated failure. | Guessing must cost more than it earns. | [industry] OWASP ASVS V2 | unit tests | JDG | active |
| SECU-11 | Security headers and cookie flags are set (HSTS, Content-Security-Policy, `Secure`, `HttpOnly`, `SameSite`); cross-origin access is an explicit allow-list. | The browser enforces what the server declares. | [industry] OWASP Secure Headers Project | unit tests | JDG | active |
| SECU-14 | Container images and base images are minimal, pinned, and rebuilt on a schedule. | Most image vulnerabilities live in what the app never uses. | [industry] CIS Docker Benchmark | CI image scan (e.g. Trivy) | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| SECU-2 | Secrets come from the environment or a secret store at runtime; the repo carries only an example file with placeholders. | The same code runs in every environment without edits. | [industry] Twelve-Factor App, III Config | judgement | JDG | active |
| SECU-7 | Traffic is encrypted in transit; personal data is encrypted at rest where the platform offers it. | A stolen disk or a sniffed link should yield nothing. | [industry] OWASP Top 10, Cryptographic Failures | judgement | JDG | active |
| SECU-9 | Passwords are stored only as a slow salted hash (argon2id, bcrypt or scrypt); sessions and tokens expire and can be revoked. | A stolen table must not be a stolen account. | [industry] OWASP Password Storage Cheat Sheet | judgement | JDG | active |
| SECU-12 | Security-relevant events (login, failure, permission change, data export) are written to an audit log that the application cannot edit. | After an incident, "who did what" must be answerable. | [industry] OWASP Logging Cheat Sheet | judgement | JDG | active |
| SECU-13 | Do not roll your own cryptography or token format; use the platform's vetted library and current algorithms. | Home-made crypto is broken in ways you cannot see. | [industry] OWASP Cryptographic Storage Cheat Sheet | judgement | JDG | active |

## 4. Anti-patterns (do not)

- A password or token committed "just for now" (SECU-1).
- Hiding the admin button instead of checking the role on the server (SECU-4).
- SQL built by concatenating a request value (SECU-5).
- A route added with no authentication and no entry in the README (SECU-3).
- An unpinned `latest` base image (SECU-14).
- A container that runs as root (SECU-8).
- Passwords stored with a fast hash such as plain SHA-256 (SECU-9).

## 5. Compliance checklist

- [ ] Secret scanner runs before commit and in CI (SECU-1)
- [ ] Every route authenticated or declared public (SECU-3)
- [ ] Object-level authorisation tested (SECU-4)
- [ ] Input validated, queries parameterised (SECU-5)
- [ ] Dependency scan in CI (SECU-6)
- [ ] Non-root container (SECU-8)
- [ ] Login rate limited (SECU-10)
- [ ] Headers and cookie flags tested (SECU-11)
- [ ] Image scan in CI (SECU-14)

## 6. Sources, and judgement maturation

No source named above was read to its end for this standard; each is a pointer to where the idea comes from, so
every Basis is JDG until one is read and the row says so.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| SECU-2 | Partly: the secret scanner already catches the failure case. | none | none |
| SECU-7 | Partly: a scan can check that plain HTTP is refused. | none | none |
| SECU-9 | Partly: a test can check the hash format stored for a test user. | none | none |
| SECU-12 | No: which events are security-relevant is a decision. | none | none, permanent |
| SECU-13 | No: finding home-made cryptography is a reading task. | none | none, permanent |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR, a removed or reversed one or a changed ID is MAJOR, a wording fix is PATCH.

**ID mapping (2.0.0):** `SEC-n` became `SECU-n`, same number for every n; no rule was renumbered.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 1.1.0 | 2026-12-12 | Rules 9 to 14 added (password storage, rate limits, headers, audit log, no home-made crypto, image hygiene). |
| 2.0.0 | 2026-12-13 | Aligned to the standard template format: file renamed `SECURITY_STANDARD.md`, IDs `SEC-n` became `SECU-n`, seven-column rule tables, header, purpose, principles, anti-patterns, maturation. Rule text unchanged. |
| 2.0.1 | 2026-12-13 | The reference to the renamed configuration standard now reads `CONFIG_DEPLOYMENT_STANDARD`. Rule text unchanged. |
