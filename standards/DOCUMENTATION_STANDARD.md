# Documentation Standard

> **Status:** v2.0.1 · **Owner:** Sertel Sekerci · **Applies to:** every application of mine
> **Last updated:** 2026-12-13
> **Cites:** API_STANDARD v2.0.0, CONFIG_DEPLOYMENT_STANDARD v3.0.0

---

## 1. Purpose & scope

This standard governs the README, where each fact lives, decision records, change history, the runbook, and how
documentation is kept true.

It does not govern what an API or a setting must contain (`API_STANDARD`, `CONFIG_DEPLOYMENT_STANDARD`), how a commit
message is written (`GIT_WORKFLOW_STANDARD`), or code comments (`CODE_QUALITY_STANDARD`).

## 2. Principles

1. The first reader is me in six months, so documents are written for one named reader.
2. A fact has one home; every other place links to it.
3. A document that is not changed with the behaviour is already wrong.
4. A claim that can rot is tested, or carries the date it was checked.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| DOCS-3 | A rule or requirement with an id (`V-1`, `B-2`) is written in full only in the spec; other documents cite the id. | The copy nobody edits keeps reading as current. | [team] own practice | a unit test that fails on a rule id defined outside the spec | JDG | active |
| DOCS-8 | The README's run and test commands are executed in CI or by a script, so they cannot rot. | The first command a reader tries must work. | [team] own practice | CI job | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| DOCS-1 | Every repository has a README of one screen: what it is, how to run it, how to test it, where the rest lives. | The first reader is you in six months. | [industry] Make a README | judgement | JDG | active |
| DOCS-2 | A fact has one home; everywhere else links to it and does not restate it. | A second copy is a second place to forget to edit. | [industry] DRY, The Pragmatic Programmer | judgement | JDG | active |
| DOCS-4 | Docs change in the same commit as the behaviour. | Docs written later are written wrong, or never. | [team] own practice | judgement | JDG | active |
| DOCS-5 | A decision that costs something to reverse gets a short record (context, decision, consequences), one file each, and an accepted record is replaced, not edited. | The reason is the part that gets lost. | [industry] Nygard, Documenting Architecture Decisions | judgement | JDG | active |
| DOCS-6 | A "cannot" or "does not" claim carries the date it was checked. | Capabilities change; an undated claim ages silently. | [team] own practice | judgement | JDG | active |
| DOCS-7 | Every standard and public document keeps a change history with a version, a date, and what changed. | A reader can tell what moved since they last read it. | [industry] Keep a Changelog | judgement | JDG | active |
| DOCS-9 | Every setting, endpoint and exit code a user can meet is documented where they will look for it (see CFGD-2, APIS-5). | Undocumented behaviour is behaviour nobody can rely on. | [team] own practice | judgement | JDG | active |
| DOCS-10 | A runbook per service: how to start, stop, roll back, and the first three things to check when it fails. | The person on call at 3 a.m. is not the person who wrote it. | [industry] Google SRE Book, Being On-Call | judgement | JDG | active |
| DOCS-11 | Write for one named reader in plain sentences; define a term at first use; a diagram is kept as text (Mermaid) in the repo. | A picture that cannot be diffed goes stale. | [team] own practice | judgement | JDG | active |

## 4. Anti-patterns (do not)

- A README that runs to ten screens (DOCS-1).
- The same table copied into three documents (DOCS-2).
- "Docs in a follow-up" (DOCS-4).
- Editing an accepted decision record instead of writing a new one (DOCS-5).
- "X is not supported" with no date (DOCS-6).
- A README command nobody has run since it was written (DOCS-8).
- A diagram that exists only as an image (DOCS-11).

## 5. Compliance checklist

- [ ] No rule id defined outside the spec (DOCS-3)
- [ ] README commands executed in CI or by a script (DOCS-8)

## 6. Sources, and judgement maturation

No source named above was read to its end for this standard; each is a pointer to where the idea comes from, so
every Basis is JDG until one is read and the row says so.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| DOCS-1 | Partly: a line-count check on the README. | none | none |
| DOCS-2 | No: duplication across prose is read, not measured. | none | none, permanent |
| DOCS-4 | Partly: a hook can warn when code changes and no document does. | none | none |
| DOCS-5 | No: whether a decision is costly to reverse is a decision. | none | none, permanent |
| DOCS-6 | Partly: a search for "cannot" and "does not" without a date. | none | none |
| DOCS-7 | Yes: a script can check that the last changelog row matches the status version. | none | none |
| DOCS-9 | No: where a user will look is judged by reading. | none | none, permanent |
| DOCS-10 | Partly: a check that the runbook file exists. | none | none |
| DOCS-11 | No: plain writing is read, not measured. | none | none, permanent |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR, a removed or reversed one or a changed ID is MAJOR, a wording fix is PATCH.

**ID mapping (2.0.0):** `DOC-n` became `DOCS-n`, same number for every n; no rule was renumbered. The references inside DOCS-9 moved with their targets (`CFG-n` to `CONF-n`, `API-n` to `APIS-n`).

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 1.1.0 | 2026-12-12 | Rules 8 to 11 added (README commands tested, user-facing facts, runbook, plain writing). |
| 2.0.0 | 2026-12-13 | Aligned to the standard template format: file renamed `DOCUMENTATION_STANDARD.md`, IDs `DOC-n` became `DOCS-n`, seven-column rule tables, header, `Cites:` line, purpose, principles, anti-patterns, maturation. Rule text unchanged. |
| 2.0.1 | 2026-12-13 | References follow two renames: the `Cites:` line and the scope text name `CONFIG_DEPLOYMENT_STANDARD` v3.0.0, and DOCS-9 points to CFGD-2 (was CONF-2). Rule text otherwise unchanged. |
