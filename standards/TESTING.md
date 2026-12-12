# Testing standard

> **Status:** v1.0.0 · applies to every application of mine, any language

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

## Checklist
- [ ] Tests are deterministic and isolated (TEST-1, TEST-2)
- [ ] Failure paths covered (TEST-4)
- [ ] Coverage floor in the repo and enforced (TEST-5)
- [ ] Pre-push hook runs the suite and prints elapsed time (TEST-6)

## Change history
| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
