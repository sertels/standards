# Standard Template

> **Status:** v1.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every NEW personal standard, and every existing one as it is next revised
> **Last updated:** 2026-12-13
> **Cites:** none
> A short personal version of the template the platform standards use. Copy this file to
> `<NAME>_STANDARD.md`, delete every line in `[brackets]`, and delete §0 once the copy is approved.

---

## 0. How to read a standard in this format (delete this section in a copy)

| Column | Meaning |
|---|---|
| **ID** | `<PREFIX>-<n>`, e.g. `TEST-3`. **Stable once published: add, never renumber, never reuse.** A retired rule keeps its row and its ID with *Status* `retired`. The prefix is three to five letters and is listed in the README. |
| **Rule** | One obligation, one sentence of requirement first, detail after. Names the artefact, never a person. |
| **Why** | The failure the rule prevents. A rule with no failure behind it is a preference and goes in *Judgement*. |
| **Source** | Where the idea comes from. **Starts with its class in brackets:** `[vendor]` the vendor's own documentation; `[industry]` an external standard or RFC; `[measured]` production or test evidence, with its date; `[team]` my own judgement, no outside source. A rule whose only source is `[team]` is JDG. |
| **Enforced by** | The exact tool, lint, test or CI step that fails the build, or `judgement`. **A named tool must exist and be able to fail on this rule.** |
| **Basis** | **SRC** = stated in a source that was read to its end. **JDG** = my judgement: a tightening, a choice between disagreeing sources, or a source not yet read to its end. |
| **Status** | `proposed` (written, not yet binding), `active` (binding), `deprecated` (still binding, scheduled to go; names its replacement and date) or `retired` (no longer binding; names its replacement or says `none`). A row moves only forward in that order; a `deprecated` row is not re-activated, a new ID is written instead. |

**Class.** Each normative section lists **Machine-checkable** rules (`x.1`) first, then **Judgement** rules (`x.2`).
A rule moves from `x.2` to `x.1` when a tool is wired; the move keeps the ID.

**Judgement does not become permanent by default.** Every judgement rule has a row in the *Judgement maturation*
table: whether a checker is feasible, where its backlog item is, and a target date. `no` is a legitimate answer,
written down with the reason.

**Cites.** A standard names the standards it cites in the `> **Cites:**` header line (`NAME vX.Y.Z`,
comma-separated). A standard does not cite one that cites it back. When a cited standard takes a MAJOR bump, the
citing standard is re-read for that change and its `Cites:` version moves.

## 1. Purpose & scope

[What this standard governs, what it does NOT govern, and which neighbouring standard covers the rest. Name the
neighbour instead of restating it.]

## 2. Principles

[Three to six numbered principles. Each one is a reason several rules share, not a rule.]

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| XXXX-1 | [rule] | [failure prevented] | [class] [source] | [tool or CI step] | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| XXXX-2 | [rule] | [failure prevented] | [class] [source] | judgement | JDG | active |

## 4. Anti-patterns (do not)

[One line each. Each names the rule ID it violates.]

## 5. Compliance checklist

[One line per machine-checkable rule or group, in the order of §3.]

## 6. Sources, and judgement maturation

[Say which sources were read to their end and which were not. Unread sources are listed as unread, never silently dropped.]

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| XXXX-2 | [yes / partly / no, and why] | [where the checker is tracked, or `none`] | [date, or `none, permanent`] |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR; a removed or reversed one, or a changed ID, is MAJOR; a wording fix
is PATCH. A new automated checker for an existing rule is MINOR; a raised enforcement level is MAJOR.

Changelog rows run oldest first, newest last. When IDs change, add an `ID mapping` line stating old to new.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-13 | First version. |
