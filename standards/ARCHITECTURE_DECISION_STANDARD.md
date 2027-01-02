# Architecture Decision Standard

> **Status:** v1.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every project of mine where an architectural choice is made
> **Last updated:** 2027-01-01
> **Cites:** DOCUMENTATION_STANDARD v2.0.1

---

## 1. Purpose & scope

This standard governs architecture decision records (ADRs) in depth: when one is written, what it contains,
how it is numbered and how its status moves. `DOCUMENTATION_STANDARD` says a decision gets written down at
all; this standard says what "written down" means when the decision is architectural.

## 2. Principles

1. An ADR exists for future-me, who will otherwise reconstruct the reasoning from code and guess wrong.
2. A decision without recorded consequences is marketing, not a decision.
3. Numbers and history are permanent; wrong decisions get superseded, never deleted.
4. The record is written when the decision is made, because the reasoning evaporates first.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| ADR-1 | Every architectural decision is recorded as `docs/adr/NNNN-short-title.md`, numbered sequentially from 0001, never renumbered. | Unnumbered decisions cannot be cited ("see ADR-7") and duplicates appear. | [industry] Michael Nygard's ADR format (cognitect.com/blog/2011/11/15/documenting-architecture-decisions) | review; CI can check the directory exists and numbering is gap-free | JDG | active |
| ADR-2 | An ADR file contains exactly these sections: Status, Context, Decision, Consequences. | A record missing consequences cannot be re-evaluated when the world changes. | [industry] Nygard ADR format; arc42 ADR guidance | review; a template in project-skeleton | JDG | active |
| ADR-3 | An ADR is never deleted; a reversed decision gets a new ADR that supersedes it, and both link to each other. | Deleting history is how the same bad decision gets made twice. | [team] own practice | review | JDG | active |
| ADR-4 | The Status of an ADR is one of `proposed`, `accepted`, `deprecated`, `superseded by ADR-N`, and moves only forward. | A decision in limbo is no decision at all. | [industry] ADR status practice (MADR and Nygard variants) | review | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| ADR-5 | An ADR is required when a choice is hard to reverse, carries long-term cost, or would be questioned by an outsider: data model, storage engine, sync strategy, auth model, public API shape, dependency with licence or runtime consequences. | Not every choice deserves a record; every expensive one does. | [team] own judgement | judgement | JDG | active |
| ADR-6 | The Context section states the forces and constraints as they were known at decision time, including what was rejected and why. | Only the consequences survive in code; the rejected options vanish first. | [team] own judgement | judgement | JDG | active |
| ADR-7 | The Consequences section is honest about the negative side: what gets harder, what it costs, what would make me revisit. | An ADR that only celebrates the decision is a press release. | [team] own judgement | judgement | JDG | active |
| ADR-8 | A change that alters an accepted decision updates the ADR set in the same change: supersede or amend-with-new-ADR, never edit the accepted text in place. | Silent edits destroy the audit trail of why the system looks like this. | [team] own judgement | judgement | JDG | active |

## 4. Anti-patterns (do not)

- "We decided X" in a commit message and nowhere else (ADR-1).
- An ADR with a Decision and no Consequences (ADR-2).
- Deleting ADR-3 because the decision was wrong (ADR-3).
- Editing an accepted ADR to match what the code now does (ADR-8).

## 5. Compliance checklist

- [ ] `docs/adr/` exists with sequential numbering (ADR-1).
- [ ] Every ADR has Status/Context/Decision/Consequences (ADR-2).
- [ ] Superseded ADRs link both ways (ADR-3, ADR-4).
- [ ] Architectural PRs reference or add an ADR (ADR-5, review).

## 6. Sources, and judgement maturation

Read to their end: Michael Nygard, "Documenting Architecture Decisions" (cognitect.com, 2011).
MADR template README read as current guidance. Everything about when an ADR is required (ADR-5) is my own
tightening; no employer document was consulted.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| ADR-5 | no — the threshold is a judgement call | none | none, permanent |
| ADR-6 | partly — a template with required headings can be lint-checked for presence | project-skeleton template lint | 2027-03-31 |
| ADR-7 | no — honesty is not lintable | none | none, permanent |
| ADR-8 | no — needs review discipline | none | none, permanent |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR; a removed or reversed one, or a changed ID, is MAJOR; a wording fix
is PATCH. A new automated checker for an existing rule is MINOR; a raised enforcement level is MAJOR.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2027-01-01 | First version. |