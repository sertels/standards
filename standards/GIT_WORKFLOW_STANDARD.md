# Git Workflow Standard

> **Status:** v2.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every repository of mine
> **Last updated:** 2026-12-13
> **Cites:** none

---

## 1. Purpose & scope

This standard governs branches, commits, the protection of `main`, what is kept out of the repository, and how a
release is cut.

It does not govern the pipeline that runs on a push (`CI_CD_STANDARD`), the content of change-history rows
(`DOCUMENTATION_STANDARD`), or secrets in history (`SECURITY_STANDARD`).

## 2. Principles

1. `main` is always releasable.
2. History other people built on does not change under them.
3. A commit is a record of why, not only of what.
4. Git never forgets, so what must not be kept never goes in.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| GITW-1 | `main` always builds and passes its tests; work happens on a short-lived branch (`feat/…`, `fix/…`, `chore/…`) and merges back within days. | A long branch is a merge conflict with interest. | [industry] trunk-based development | CI on every push | JDG | active |
| GITW-2 | `main` is protected: no force-push, no direct push once the project has a second contributor or a deployment. | History other people built on must not change under them. | [vendor] GitHub documentation, protected branches | branch protection | JDG | active |
| GITW-3 | A commit does one thing and its message says why: a short imperative subject (≤ 72 characters), a blank line, then the reason. | `git log` is the cheapest design record there is. | [industry] Git documentation, SubmittingPatches | commit-msg hook | JDG | active |
| GITW-7 | A release is a tag (`vMAJOR.MINOR.PATCH`) on a commit that passed CI, with the changelog entry in the same commit. | A version number must point at exactly one tree. | [industry] Semantic Versioning 2.0.0 | CI release job | JDG | active |
| GITW-8 | A large binary or a dataset does not go into git; it lives in artefact storage and the repo holds a pointer. | Git never forgets, and a clone gets slower for ever. | [vendor] GitHub documentation, large files | pre-commit size check (`check-added-large-files`) | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| GITW-4 | Stage files by name; never `git add -A` or `git add .` without reading `git status`. | Blanket staging is how secrets and build output get committed. | [team] own practice | judgement | JDG | active |
| GITW-5 | Never rewrite a commit that has been pushed and shared (amend, rebase, force-push); fix forward with a new commit. | A rewritten shared commit forks everyone's history. | [industry] Pro Git, "The Perils of Rebasing" | judgement | JDG | active |
| GITW-6 | `.gitignore` covers build output, local config, logs and editor files before the first commit; generated files are not committed. | A file that is ignored late is already in history. | [team] own practice | judgement | JDG | active |

## 4. Anti-patterns (do not)

- A feature branch that lives for a month (GITW-1).
- A direct push to `main` after a second person joined (GITW-2).
- A commit titled "fix stuff" with no reason (GITW-3).
- `git add .` on an unread working tree (GITW-4).
- Force-pushing a branch someone else pulled (GITW-5).
- Committing `node_modules`, `.env` or a build folder (GITW-6).
- A release tag on a commit CI never ran (GITW-7).
- A database dump committed to the repo (GITW-8).

## 5. Compliance checklist

- [ ] CI green on `main` and on every branch before merge (GITW-1)
- [ ] `main` protected (GITW-2)
- [ ] commit-msg hook checks subject and body shape (GITW-3)
- [ ] Release is a tag with its changelog entry (GITW-7)
- [ ] Size check in pre-commit (GITW-8)

## 6. Sources, and judgement maturation

No source named above was read to its end for this standard; each is a pointer to where the idea comes from, so
every Basis is JDG until one is read and the row says so.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| GITW-4 | No: a command line cannot be inspected after the fact. | none | none, permanent |
| GITW-5 | Partly: branch protection refuses a force-push to a protected branch, and nothing else. | none | none |
| GITW-6 | Partly: a check that `.gitignore` exists and no ignored pattern is tracked. | none | none |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR, a removed or reversed one or a changed ID is MAJOR, a wording fix is PATCH.

**ID mapping (2.0.0):** `GIT-n` became `GITW-n`, same number for every n; no rule was renumbered.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 2.0.0 | 2026-12-13 | Aligned to the standard template format: file renamed `GIT_WORKFLOW_STANDARD.md`, IDs `GIT-n` became `GITW-n`, seven-column rule tables, header, purpose, principles, anti-patterns, maturation. Rule text unchanged. |
