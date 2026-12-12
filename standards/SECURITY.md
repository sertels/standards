# Security standard

> **Status:** v1.1.0 · applies to every application of mine

| ID | Rule | Why | Enforced by |
|----|------|-----|-------------|
| SEC-1 | No secret in source, an image, a config file in the repo, or a log. A secret found there is an incident: rotate it, then remove it. | Git history and images keep it forever. | a secret scanner in pre-commit and CI |
| SEC-2 | Secrets come from the environment or a secret store at runtime; the repo carries only an example file with placeholders. | The same code runs in every environment without edits. | review |
| SEC-3 | Every endpoint authenticates, or is declared public in the README with the reason. | An endpoint nobody listed is an endpoint nobody protects. | tests that call each route without credentials |
| SEC-4 | Authorisation is checked on the server for each object, not only on the screen. | A hidden button is not access control. | tests |
| SEC-5 | Treat all input as hostile: validate type and size, use parameterised queries, encode on output. | Injection is still the commonest hole. | tests, static analysis |
| SEC-6 | Dependencies are pinned by a lock file, scanned for known vulnerabilities, and updated on a schedule. | An unpatched library is the easiest way in. | CI dependency scan |
| SEC-7 | Traffic is encrypted in transit; personal data is encrypted at rest where the platform offers it. | A stolen disk or a sniffed link should yield nothing. | review |
| SEC-8 | Run as a non-root user with the minimum permissions the app needs. | A compromise is limited to what the account can do. | container config check |
| SEC-9 | Passwords are stored only as a slow salted hash (argon2id, bcrypt or scrypt); sessions and tokens expire and can be revoked. | A stolen table must not be a stolen account. | review, tests |
| SEC-10 | Login and other guessable endpoints are rate limited and lock or slow down after repeated failure. | Guessing must cost more than it earns. | tests |
| SEC-11 | Security headers and cookie flags are set (HSTS, Content-Security-Policy, `Secure`, `HttpOnly`, `SameSite`); cross-origin access is an explicit allow-list. | The browser enforces what the server declares. | tests |
| SEC-12 | Security-relevant events (login, failure, permission change, data export) are written to an audit log that the application cannot edit. | After an incident, "who did what" must be answerable. | review |
| SEC-13 | Do not roll your own cryptography or token format; use the platform's vetted library and current algorithms. | Home-made crypto is broken in ways you cannot see. | review |
| SEC-14 | Container images and base images are minimal, pinned, and rebuilt on a schedule. | Most image vulnerabilities live in what the app never uses. | CI image scan |

## Checklist
- [ ] Secret scanner runs before commit and in CI (SEC-1)
- [ ] Every route authenticated or declared public (SEC-3)
- [ ] Dependency scan in CI (SEC-6)

## Change history
| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 1.1.0 | 2026-12-12 | SEC-9 to SEC-14 added (password storage, rate limits, headers, audit log, no home-made crypto, image hygiene). |
