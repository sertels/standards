# Code Quality Standard

> **Status:** v2.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every application of mine, any language
> **Last updated:** 2026-12-13
> **Cites:** none

---

## 1. Purpose & scope

This standard governs the shape of the code itself: formatting and linting, naming, function size, duplication,
comments, constants, types, review, and dead code.

It does not govern what is tested (`TESTING_STANDARD`), how errors are handled (`ERROR_HANDLING_STANDARD`), or how
changes are committed (`GIT_WORKFLOW_STANDARD`).

## 2. Principles

1. Code is read ten times for each time it is written.
2. A tool decides style, so people decide logic.
3. Small units can be understood and tested alone.
4. What is kept must be maintained, so what is unused is deleted.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| CODQ-1 | One formatter and one linter per language, configured in the repo and run in CI; style is never discussed in review. | Time spent on style is time not spent on logic. | [team] own practice | CI format and lint check | JDG | active |
| CODQ-3 | A function does one thing and fits on a screen; nesting deeper than three levels is a sign to extract. | Small units can be tested and understood alone. | [industry] Clean Code (Martin), Functions | linter complexity limit | JDG | active |
| CODQ-6 | No magic numbers or strings: a named constant or a setting, with its unit in the name (`timeoutSeconds`). | A bare 30 does not say seconds or minutes. | [team] own practice | linter | JDG | active |
| CODQ-7 | Public interfaces have types; a `TODO` carries a reason and an owner or date, or becomes an issue. | An untracked TODO is a permanent one. | [team] own practice | linter | JDG | active |
| CODQ-9 | Dead code, unused dependencies and unused flags are deleted when found. | What is kept must be maintained. | [team] own practice | linter | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| CODQ-2 | Names say what a thing is or does; no abbreviations that need a legend; booleans read as questions (`isActive`). | Code is read ten times for each time it is written. | [industry] Clean Code (Martin), Meaningful Names | judgement | JDG | active |
| CODQ-4 | No duplicated logic past the second copy; extract on the third. | Premature sharing couples things that merely look alike. | [industry] Rule of Three (Fowler, Refactoring) | judgement | JDG | active |
| CODQ-5 | A comment explains why, never what; commented-out code is deleted (git remembers). | The code says what; only a person knows why. | [team] own practice | judgement | JDG | active |
| CODQ-8 | Every change is read by someone or something else before merge: a person, or for solo work, my own diff read once after a break. | The author is the worst reader of the author's code. | [team] own practice | judgement | JDG | active |

## 4. Anti-patterns (do not)

- A style argument in a review (CODQ-1).
- `tmp2`, `data1`, `flag` as names (CODQ-2).
- A 200-line function with six levels of nesting (CODQ-3).
- The same block copied a third time (CODQ-4).
- `// increment i` and commented-out code (CODQ-5).
- `sleep(30)` with no unit (CODQ-6).
- `TODO: fix` with no reason, owner or date (CODQ-7).
- Merging your own change unread (CODQ-8).
- A flag nothing reads (CODQ-9).

## 5. Compliance checklist

- [ ] Formatter and linter in the repo and in CI (CODQ-1)
- [ ] Complexity limit set in the linter (CODQ-3)
- [ ] Constants named, with units (CODQ-6)
- [ ] TODOs tracked and public interfaces typed (CODQ-7)
- [ ] Unused code and dependencies reported by the linter (CODQ-9)

## 6. Sources, and judgement maturation

No source named above was read to its end for this standard; each is a pointer to where the idea comes from, so
every Basis is JDG until one is read and the row says so.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| CODQ-2 | Partly: a linter can enforce a naming pattern, not a meaning. | none | none |
| CODQ-4 | Partly: a duplicate-code detector. | none | none |
| CODQ-5 | Partly: a linter can flag commented-out code. | none | none |
| CODQ-8 | No: whether a diff was read is not observable. | none | none, permanent |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR, a removed or reversed one or a changed ID is MAJOR, a wording fix is PATCH.

**ID mapping (2.0.0):** `CQ-n` became `CODQ-n`, same number for every n; no rule was renumbered.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 2.0.0 | 2026-12-13 | Aligned to the standard template format: file renamed `CODE_QUALITY_STANDARD.md`, IDs `CQ-n` became `CODQ-n`, seven-column rule tables, header, purpose, principles, anti-patterns, maturation. Rule text unchanged. |
