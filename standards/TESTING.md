# Testing standard

> **Status:** v1.1.0 · applies to every application of mine, any language

| ID | Rule | Why | Enforced by |
|----|------|-----|-------------|
| TEST-1 | Tests are deterministic: no wall clock, randomness, network or shared state unless the test controls it. | A flaky test is ignored, and then so is a real failure. | review |
| TEST-2 | A unit test touches no external system (database, queue, HTTP); those are faked at the boundary, and the boundary itself has a small number of integration tests. | Unit tests stay fast and say which layer broke. | CI: tests run with no network |
| TEST-3 | Every bug fix adds a test that fails without the fix. | A bug that was fixed once and has no test returns. | review |
| TEST-4 | Test the failure path as well as the success path: bad input, a dependency that errors, a timeout. | Most production incidents are on the path nobody ran. | review |
| TEST-5 | A coverage floor is set in the repository (start at 80%) and the build fails below it. Never lower the floor to go green; add the test. | A number nothing reads protects nothing. | CI coverage gate |
| TEST-6 | The full test suite runs before a push, through a hook rather than a habit, and prints how long it took. | A change's own new tests going green says nothing about what it broke. | pre-push hook |
| TEST-7 | A gate that could not run counts as failed, and every gate prints how much it examined. | A check over zero files looks the same as a clean check. | the gates themselves |
| TEST-8 | A skipped or disabled test has a reason and an expiry written beside it. | A silently skipped test reads as a passing one. | review |
| TEST-9 | Test pyramid: many fast unit tests, fewer integration tests over real dependencies (a throwaway database or container), and a handful of end-to-end tests over the critical journeys. | Each level catches what the one below cannot, at ten times the cost. | review |
| TEST-10 | Tests read as specifications: a name that says the behaviour, one reason to fail, arrange-act-assert. Test data is built by small helpers, not copied fixtures. | A failing test must say what broke without opening it. | review |
| TEST-11 | Test the contract with every external service (recorded or schema-checked), and run it against the real one on a schedule. | A fake that drifts from the real service passes while production fails. | scheduled CI job |
| TEST-12 | Do not mock what you own; fake only the boundary. Tests that assert on internal calls break on every refactor. | Tests should pin behaviour, not structure. | review |
| TEST-13 | Time-boxed budget: the unit suite runs in under a minute locally; when it grows past that, split it or fix the slow tests. | A slow suite is run less, and then not at all. | CI timing report |

## Checklist
- [ ] Tests are deterministic and isolated (TEST-1, TEST-2)
- [ ] Failure paths covered (TEST-4)
- [ ] Coverage floor in the repo and enforced (TEST-5)
- [ ] Pre-push hook runs the suite and prints elapsed time (TEST-6)

## Change history
| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 1.1.0 | 2026-12-12 | TEST-9 to TEST-13 added (pyramid, readable tests, contracts, no mocking what you own, time budget). |
