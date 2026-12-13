# CI/CD Standard

> **Status:** v2.0.1 · **Owner:** Sertel Sekerci · **Applies to:** every application of mine that is built and deployed
> **Last updated:** 2026-12-13
> **Cites:** SECURITY_STANDARD v2.0.1, TESTING_STANDARD v2.0.0

---

## 1. Purpose & scope

This standard governs the pipeline that runs on every push, how artefacts are built and promoted, how a deploy is
run, and how it is rolled back.

It does not govern what the tests contain (`TESTING_STANDARD`), how secrets are kept out of source
(`SECURITY_STANDARD`; this standard only covers the secrets the pipeline holds), how branches and tags are managed
(`GIT_WORKFLOW_STANDARD`), or how settings differ between environments (`CONFIG_DEPLOYMENT_STANDARD`).

## 2. Principles

1. The pipeline is the only way a change reaches production.
2. The artefact that was tested is the artefact that ships.
3. A manual step is a script waiting to be written.
4. A rollback that has never been tried is a guess.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| CICD-1 | Every push runs the pipeline: install from the lock file, lint, test, build. A red pipeline blocks the merge. | A check that can be skipped will be. | [industry] Continuous Integration (Fowler) | branch protection with required status checks | JDG | active |
| CICD-4 | Artefacts are versioned and traceable to a commit; the running version is visible (`/version` or a log line at startup). | "What is deployed?" must have a one-second answer. | [team] own practice | unit tests | JDG | active |
| CICD-8 | Pipeline secrets are held by the CI system, scoped to the job that needs them, and never printed. | CI logs are readable by more people than the vault. | [industry] OWASP CI/CD Security Risks | secret scanner (e.g. gitleaks) | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| CICD-2 | The pipeline is code in the repo and runs the same commands a developer runs locally (one script or make target each). | "Works on my machine" cannot be reproduced otherwise. | [team] own practice | judgement | JDG | active |
| CICD-3 | Build once, promote the same artefact through every environment; never rebuild for production. | The tested artefact is the shipped artefact. | [industry] Continuous Delivery (Humble and Farley) | judgement | JDG | active |
| CICD-5 | Deployment is automated and repeatable; a manual step is written as a script before it is done twice. | A runbook of clicks is a runbook of mistakes. | [industry] Continuous Delivery (Humble and Farley) | judgement | JDG | active |
| CICD-6 | Every deploy has a rollback that is tried at least once before it is needed (previous artefact, or a feature flag). | A rollback never exercised is a guess. | [team] own practice | judgement | JDG | active |
| CICD-7 | A failing pipeline is fixed or reverted first; a flaky step is repaired or removed, not retried until green. | A red build nobody trusts stops being a signal. | [industry] Continuous Integration (Fowler) | judgement | JDG | active |

## 4. Anti-patterns (do not)

- Merging while the pipeline is red (CICD-1).
- A pipeline that does things no developer can run locally (CICD-2).
- Rebuilding the image for production (CICD-3).
- A running service nobody can identify by version (CICD-4).
- A deploy that needs six clicks in a console (CICD-5).
- A rollback written down but never run (CICD-6).
- "Re-run until green" (CICD-7).
- `echo $TOKEN` in a pipeline step (CICD-8).

## 5. Compliance checklist

- [ ] Lint, test, build on every push; merge blocked when red (CICD-1)
- [ ] Deployed version visible (CICD-4)
- [ ] Pipeline secrets scoped and never printed (CICD-8)

## 6. Sources, and judgement maturation

No source named above was read to its end for this standard; each is a pointer to where the idea comes from, so
every Basis is JDG until one is read and the row says so.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| CICD-2 | No: comparing the pipeline with local commands is read, not measured. | none | none, permanent |
| CICD-3 | Partly: the pipeline can compare artefact digests between stages. | none | none |
| CICD-5 | No: spotting a manual step is a reading task. | none | none, permanent |
| CICD-6 | Partly: a scheduled job can run the rollback in a test environment. | none | none |
| CICD-7 | Partly: a report of re-run counts per step. | none | none |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR, a removed or reversed one or a changed ID is MAJOR, a wording fix is PATCH.

**ID mapping (2.0.0):** `CI-n` became `CICD-n`, same number for every n; no rule was renumbered.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 2.0.0 | 2026-12-13 | Aligned to the standard template format: file renamed `CI_CD_STANDARD.md`, IDs `CI-n` became `CICD-n`, seven-column rule tables, header, `Cites:` line, purpose, principles, anti-patterns, maturation. Rule text unchanged. |
| 2.0.1 | 2026-12-13 | The reference to the renamed configuration standard now reads `CONFIG_DEPLOYMENT_STANDARD`; `Cites:` follows `SECURITY_STANDARD` v2.0.1. Rule text unchanged. |
