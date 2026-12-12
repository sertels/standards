# Security standard

> **Status:** v1.0.0 · applies to every application of mine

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

## Checklist
- [ ] Secret scanner runs before commit and in CI (SEC-1)
- [ ] Every route authenticated or declared public (SEC-3)
- [ ] Dependency scan in CI (SEC-6)

## Change history
| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
