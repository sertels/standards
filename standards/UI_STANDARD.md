# UI Standard

> **Status:** v1.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every user interface of mine (web and app screens)
> **Last updated:** 2027-01-01
> **Cites:** TESTING_STANDARD v2.0.0, PRIVACY_STANDARD v1.0.0

---

## 1. Purpose & scope

This standard governs user interfaces: accessibility, consistency, states, and copy. It does not govern what
the interface shows from the backend (`API_STANDARD`), how the interface is tested mechanically
(`TESTING_STANDARD`), or which personal data may appear on a screen (`PRIVACY_STANDARD` by citation).

## 2. Principles

1. Every screen has four states — loading, empty, error, content — and none of them is an accident.
2. Accessible by default is cheaper than accessible later.
3. The user reads sentences, not status codes; the copy owns the apology and the next step.
4. Consistency is a feature: one place defines how things look, one pattern per job.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| UIS-1 | Text meets WCAG AA contrast: 4.5:1 for normal text, 3:1 for large text; an automated audit runs in CI and fails below threshold. | Low contrast locks out users and fails store/accessibility review. | [industry] WCAG 2.1 AA (w3.org) | axe-core / Lighthouse CI audit | JDG | active |
| UIS-2 | Every interactive element is reachable and operable by keyboard (web) or has an accessible name and touch target of at least 44x44 dp (mobile). | A mouse and a sighted user are not the only users there will ever be. | [industry] WCAG 2.1 AA; platform HIG touch-target guidance | automated a11y audit (axe) + UI test that tabs through the main screen | JDG | active |
| UIS-3 | Colours, spacing and typography come from one token set (theme file or design-token module); no literal hex/px values in screen code where a token exists. | Ad-hoc values make redesigns archaeology. | [team] own practice | lint rule rejecting literals where a token exists | JDG | active |
| UIS-4 | Every async screen has a test for each of its four states: loading, empty, error, content. | The empty and error states are where real users spend real frustration. | [team] own practice | component/widget tests per state | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| UIS-5 | An error shown to the user says what happened in plain language and what to do next; raw codes and stack traces never appear on screen. | "Something went wrong (500)" transfers the engineer's panic to the user. | [team] own judgement | judgement | JDG | active |
| UIS-6 | A destructive action asks for confirmation, and where feasible is undoable or recoverable for a stated window. | One mis-tap should not delete a day of someone's work. | [team] own judgement | judgement | JDG | active |
| UIS-7 | The interface works at the smallest and largest supported size/text scale; nothing important is clipped or unreachable. | Phones grow, eyes change, and accessibility settings are not exotic. | [industry] WCAG 1.4.4 resize text | judgement | JDG | active |
| UIS-8 | One pattern per job: a similar action looks and behaves the same everywhere; a new pattern is a deliberate decision, noted in the CHANGELOG or an ADR. | Inconsistency makes every screen a re-learning cost. | [team] own judgement | judgement | JDG | active |
| UIS-9 | Forms preserve entered input across validation errors and navigation back; the user never retypes what they already wrote. | Retyped forms are the most common quit reason. | [team] own judgement | judgement | JDG | active |

## 4. Anti-patterns (do not)

- Shipping the content state and forgetting the other three (UIS-4).
- Showing `ERR_CONN_REFUSED` to a user (UIS-5).
- Deleting without confirmation or undo (UIS-6).
- A magic `#1A2B3C` in a screen when the theme has a token (UIS-3).

## 5. Compliance checklist

- [ ] CI contrast/a11y audit passes (UIS-1, UIS-2).
- [ ] Token lint clean (UIS-3).
- [ ] Four-state tests exist per async screen (UIS-4).
- [ ] Manual pass: keyboard/tab order, smallest size, largest text scale (UIS-2, UIS-7).
- [ ] Destructive actions confirmed and/or undoable (UIS-6).

## 6. Sources, and judgement maturation

Read to their end: WCAG 2.1 AA success criteria relevant to contrast, resizing and keyboard operation
(1.4.3, 1.4.4, 2.1.1) were read directly; the full WCAG specification was not. Platform HIG touch-target
guidance read as current documentation.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| UIS-5 | no — copy quality is human review | none | none, permanent |
| UIS-6 | no — product judgement per action | none | none, permanent |
| UIS-7 | partly — screenshot tests at two sizes can catch clipping | project-skeleton test suite | 2027-09-30 |
| UIS-8 | no — pattern consistency is review | none | none, permanent |
| UIS-9 | partly — a UI test can assert input survival for main forms | project test suite | 2027-06-30 |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR; a removed or reversed one, or a changed ID, is MAJOR; a wording fix
is PATCH. A new automated checker for an existing rule is MINOR; a raised enforcement level is MAJOR.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2027-01-01 | First version. |