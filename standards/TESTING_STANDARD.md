# Testing Standard

> **Status:** v2.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every application of mine, any language
> **Last updated:** 2026-12-13
> **Cites:** none

---

## 1. Purpose & scope

This standard governs what is tested, how tests behave, the coverage floor, and when the suite runs.

It does not govern the pipeline that runs the suite (`CI_CD_STANDARD`), the style of the code under test
(`CODE_QUALITY_STANDARD`), or how errors are handled in the code (`ERROR_HANDLING_STANDARD`).

## 2. Principles

1. A test that fails at random is worse than no test, because it teaches people to ignore failures.
2. A check that did not run counts as failed.
3. Tests pin behaviour, not structure.
4. Each level of the pyramid catches what the one below cannot, at ten times the cost.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| TEST-2 | A unit test touches no external system (database, queue, HTTP); those are faked at the boundary, and the boundary itself has a small number of integration tests. | Unit tests stay fast and say which layer broke. | [industry] test pyramid (Fowler, "TestPyramid") | CI job that runs the unit tests with no network | JDG | active |
| TEST-5 | A coverage floor is set in the repository (start at 80%) and the build fails below it. Never lower the floor to go green; add the test. | A number nothing reads protects nothing. | [team] own practice | CI coverage gate | JDG | active |
| TEST-6 | The full test suite runs before a push, through a hook rather than a habit, and prints how long it took. | A change's own new tests going green says nothing about what it broke. | [team] own practice | git pre-push hook | JDG | active |
| TEST-7 | A gate that could not run counts as failed, and every gate prints how much it examined. | A check over zero files looks the same as a clean check. | [team] own practice | the gates themselves | JDG | active |
| TEST-11 | Test the contract with every external service (recorded or schema-checked), and run it against the real one on a schedule. | A fake that drifts from the real service passes while production fails. | [industry] consumer-driven contract testing | scheduled CI job | JDG | active |
| TEST-13 | Time-boxed budget: the unit suite runs in under a minute locally; when it grows past that, split it or fix the slow tests. | A slow suite is run less, and then not at all. | [team] own practice | CI timing report | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| TEST-1 | Tests are deterministic: no wall clock, randomness, network or shared state unless the test controls it. | A flaky test is ignored, and then so is a real failure. | [team] own practice | judgement | JDG | active |
| TEST-3 | Every bug fix adds a test that fails without the fix. | A bug that was fixed once and has no test returns. | [team] own practice | judgement | JDG | active |
| TEST-4 | Test the failure path as well as the success path: bad input, a dependency that errors, a timeout. | Most production incidents are on the path nobody ran. | [team] own practice | judgement | JDG | active |
| TEST-8 | A skipped or disabled test has a reason and an expiry written beside it. | A silently skipped test reads as a passing one. | [team] own practice | judgement | JDG | active |
| TEST-9 | Test pyramid: many fast unit tests, fewer integration tests over real dependencies (a throwaway database or container), and a handful of end-to-end tests over the critical journeys. | Each level catches what the one below cannot, at ten times the cost. | [industry] test pyramid (Fowler, "TestPyramid") | judgement | JDG | active |
| TEST-10 | Tests read as specifications: a name that says the behaviour, one reason to fail, arrange-act-assert. Test data is built by small helpers, not copied fixtures. | A failing test must say what broke without opening it. | [team] own practice | judgement | JDG | active |
| TEST-12 | Do not mock what you own; fake only the boundary. Tests that assert on internal calls break on every refactor. | Tests should pin behaviour, not structure. | [team] own practice | judgement | JDG | active |

## 4. Anti-patterns (do not)

- Re-running a flaky test until it passes (TEST-1).
- Lowering the coverage floor to get a green build (TEST-5).
- A bug fixed with no test beside it (TEST-3).
- A test that asserts a mock was called with some arguments (TEST-12).
- A skipped test with no reason or date (TEST-8).
- A gate that exits green because it found nothing to check (TEST-7).
- A unit test that opens a real network connection (TEST-2).

## 5. Compliance checklist

- [ ] Unit tests isolated from external systems (TEST-2)
- [ ] Coverage floor in the repo and enforced (TEST-5)
- [ ] Pre-push hook runs the suite and prints elapsed time (TEST-6)
- [ ] Gates fail when they could not run and print their count (TEST-7)
- [ ] External contracts tested, real service on a schedule (TEST-11)
- [ ] Unit suite under the time budget (TEST-13)

## 6. Sources, and judgement maturation

No source named above was read to its end for this standard; each is a pointer to where the idea comes from, so
every Basis is JDG until one is read and the row says so.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| TEST-1 | Partly: run the suite several times in random order and compare. | none | none |
| TEST-3 | No: whether a test fails without the fix is only known by trying it. | none | none, permanent |
| TEST-4 | No: which failure paths matter is a decision. | none | none, permanent |
| TEST-8 | Yes: a linter can look for a skip marker with no reason. | none | none |
| TEST-9 | No: the right shape of the pyramid depends on the application. | none | none, permanent |
| TEST-10 | No: readability is read, not measured. | none | none, permanent |
| TEST-12 | No: what is "owned" is a decision. | none | none, permanent |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR, a removed or reversed one or a changed ID is MAJOR, a wording fix is PATCH.

**ID mapping (2.0.0):** the prefix stays `TEST`; `TEST-n` keeps its number for every n. Only the file name and the format changed.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 1.1.0 | 2026-12-12 | Rules 9 to 13 added (pyramid, readable tests, contracts, no mocking what you own, time budget). |
| 2.0.0 | 2026-12-13 | Aligned to the standard template format: file renamed `TESTING_STANDARD.md`, seven-column rule tables, header, purpose, principles, anti-patterns, maturation. Rule text and IDs unchanged. |
