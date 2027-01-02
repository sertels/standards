# Dependency Standard

> **Status:** v1.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every project of mine that uses third-party libraries
> **Last updated:** 2027-01-01
> **Cites:** SECURITY_STANDARD v2.0.1, CI_CD_STANDARD v2.0.1

---

## 1. Purpose & scope

This standard governs how third-party libraries are chosen, declared, pinned, updated and removed.
It does not govern how vulnerabilities are triaged once found (`SECURITY_STANDARD`), which pipeline step
runs the checks (`CI_CD_STANDARD`), or the code that uses a library (`CODE_QUALITY_STANDARD`).

## 2. Principles

1. A dependency is code I do not own; its failures become mine at 03:00.
2. Fewer dependencies is a feature: every one is an update, a licence and an attack surface.
3. An update is a decision, made on purpose and alone, never a side effect of other work.
4. Removing a dependency is maintenance too, not just adding.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| DEP-1 | Every dependency is declared in the project manifest with an explicit version constraint; nothing is installed by hand into a shared environment. | An undeclared dependency makes a clean build impossible and the project unreproducible. | [industry] reproducible build practice (docs.github.com, keeping dependencies declared) | CI build from a clean environment fails when an import is undeclared | JDG | active |
| DEP-2 | The lock file (or fully resolved constraint set) is committed and the build resolves from it, not from "latest". | Two machines building different versions is a bug factory. | [industry] lockfile practice per ecosystem (pip-tools, Gradle lockfiles, cargo) | CI compares resolved versions with the committed lock file | JDG | active |
| DEP-3 | A dependency vulnerability scan runs in CI on every push and fails on a known high or critical advisory; on repos without the scanner available the run is recorded, not skipped silently. | Known-vulnerable code shipped is a choice, not an accident. | [industry] OWASP Dependency-Check / ecosystem audit tools (pip-audit, govulncheck, gradle dependency-check) | CI scan step | JDG | active |
| DEP-4 | A dependency update is its own commit touching only the manifest and the lock file; no feature change shares it. | A mixed diff makes bisecting a broken update impossible. | [team] own practice | review; CI can flag commits mixing manifest and source changes | JDG | active |
| DEP-5 | A dependency added or major-version updated gets one line in the CHANGELOG saying what it is for. | Future-me cannot guess why a library is there. | [team] own practice | review against CHANGELOG diff | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| DEP-6 | A new library is chosen on: active maintenance in the last 12 months, a compatible licence, one clear purpose, and a smaller alternative checked first. | An abandoned library is a future rewrite with a deadline nobody set. | [team] own judgement | judgement | JDG | active |
| DEP-7 | The standard library or an existing dependency covers the need before a new one is added. | Each dependency multiplies updates, licences and attack surface. | [team] own judgement | judgement | JDG | active |
| DEP-8 | Dependencies are reviewed at least quarterly: unused ones are removed, stale ones get an update or a replacement decision. | Dependency lists grow one-way without a review habit. | [team] own judgement | judgement | JDG | active |
| DEP-9 | A dependency whose licence is copyleft (GPL family) is not used in anything I distribute, unless the whole project accepts that licence deliberately. | Licence obligations attach at distribution, and surprises there are expensive. | [industry] licence FAQ practice (choosealicense.com summaries) | judgement | JDG | active |

## 4. Anti-patterns (do not)

- Installing into the environment by hand to make a build pass (DEP-1).
- `"latest"` or unpinned ranges in the manifest that CI resolves freely (DEP-2).
- Bumping a library "while I'm in there" inside a feature commit (DEP-4).
- Keeping a library because removing it "seems risky" without checking usage (DEP-8).

## 5. Compliance checklist

- [ ] Clean-environment CI build succeeds (DEP-1).
- [ ] Lock file committed; CI resolves from it (DEP-2).
- [ ] Vulnerability scan step in CI, fails on high/critical (DEP-3).
- [ ] Update commits touch only manifest + lock file (DEP-4).
- [ ] CHANGELOG line for each added/updated dependency (DEP-5).
- [ ] Quarterly dependency review noted in the board or CHANGELOG (DEP-8).

## 6. Sources, and judgement maturation

Read to their end: OWASP Dependency-Check project documentation (summary), GitHub dependency
management overview (summary). Ecosystem-specific lockfile docs were skimmed, not read to their end.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| DEP-6 | partly — a manifest lint can flag unused imports, not maintenance age | project-skeleton CI | 2027-06-30 |
| DEP-7 | no — needs human judgement on "covers the need" | none | none, permanent |
| DEP-8 | no — a calendar habit, not a tool | none | none, permanent |
| DEP-9 | partly — a licence scanner (e.g. pip-licenses, gradle licence plugin) can list licences; the accept/reject call stays human | project-skeleton CI | 2027-06-30 |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR; a removed or reversed one, or a changed ID, is MAJOR; a wording fix
is PATCH. A new automated checker for an existing rule is MINOR; a raised enforcement level is MAJOR.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2027-01-01 | First version. |