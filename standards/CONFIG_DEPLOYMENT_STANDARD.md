# Config & Deployment Standard

> **Status:** v3.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every application of mine
> **Last updated:** 2026-12-13
> **Cites:** ERROR_HANDLING_STANDARD v2.0.1

---

## 1. Purpose & scope

This standard governs where an application's settings come from, how they are documented and validated, what the
defaults are, and how feature flags are managed.

It does not govern how secrets are stored or rotated (`SECURITY_STANDARD`), how the build is promoted between
environments (`CI_CD_STANDARD`), or how a startup failure is reported (`ERROR_HANDLING_STANDARD`).

## 2. Principles

1. One build runs everywhere; only configuration differs.
2. A wrong setting is found at startup, not at the first request that needs it.
3. A forgotten setting should fail closed.
4. A setting that nobody documented is a production surprise.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| CFGD-2 | Every setting is documented in one place with name, type, default, and whether it is required; an `.env.example` carries placeholders only. | An undocumented setting is a production surprise. | [team] own practice | a unit test that compares the example file to the code | JDG | active |
| CFGD-3 | Configuration is read and validated once at startup into a typed object; the rest of the code never reads the environment directly. | A typo is found at start, not at the first request that needs it. | [team] own practice | startup test | JDG | active |
| CFGD-4 | A missing required setting or an out-of-range value stops startup with a message naming the setting. | Silent defaults hide a misconfigured deploy. | [team] own practice | startup test | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| CFGD-1 | Configuration comes from the environment (or one config file named in the README); the same build runs in every environment. | A build per environment is a different thing tested from the one shipped. | [industry] Twelve-Factor App, III Config | judgement | JDG | active |
| CFGD-5 | Defaults are safe: debug off, auth on, the smallest permission. A dangerous setting must be turned on explicitly. | A forgotten setting should fail closed. | [industry] OWASP Top 10, Security Misconfiguration | judgement | JDG | active |
| CFGD-6 | Feature flags have an owner and a removal date; a flag that has been on everywhere for a release is deleted. | Dead flags multiply the paths nobody tests. | [industry] Fowler, FeatureToggle | judgement | JDG | active |
| CFGD-7 | The effective configuration is logged at startup with secrets masked. | "What was it running with?" is the first incident question. | [team] own practice | judgement | JDG | active |

## 4. Anti-patterns (do not)

- A separate build for production (CFGD-1).
- A setting that exists in the code and nowhere in the example file (CFGD-2).
- `os.getenv` scattered through business code (CFGD-3).
- A missing required value replaced by a silent default (CFGD-4).
- `DEBUG=true` as the default (CFGD-5).
- A feature flag that has been on for six months (CFGD-6).
- Printing the whole environment, secrets included, at startup (CFGD-7).

## 5. Compliance checklist

- [ ] Settings documented, example file kept in sync (CFGD-2)
- [ ] Validated once at startup into a typed object (CFGD-3)
- [ ] A missing or invalid setting stops startup and names it (CFGD-4)

## 6. Sources, and judgement maturation

No source named above was read to its end for this standard; each is a pointer to where the idea comes from, so
every Basis is JDG until one is read and the row says so.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| CFGD-1 | Partly: a search for environment names in the code. | none | none |
| CFGD-5 | Partly: a test can start with no configuration and check the result. | none | none |
| CFGD-6 | Partly: a script can list flags with no removal date. | none | none |
| CFGD-7 | Partly: a startup test can check the first log lines. | none | none |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR, a removed or reversed one or a changed ID is MAJOR, a wording fix is PATCH.

**ID mapping (3.0.0):** `CONF-n` became `CFGD-n`, same number for every n; no rule was renumbered.

**ID mapping (2.0.0):** `CFG-n` became `CONF-n`, same number for every n; no rule was renumbered.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 2.0.0 | 2026-12-13 | Aligned to the standard template format: file renamed `CONFIGURATION_STANDARD.md`, IDs `CFG-n` became `CONF-n`, seven-column rule tables, header, `Cites:` line, purpose, principles, anti-patterns, maturation. Rule text unchanged. |
| 3.0.0 | 2026-12-13 | File renamed from `CONFIGURATION_STANDARD.md` to `CONFIG_DEPLOYMENT_STANDARD.md` and IDs `CONF-n` became `CFGD-n` (a changed ID is MAJOR). Rule text and numbers unchanged. |
