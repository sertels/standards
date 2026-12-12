# Error handling standard

> **Status:** v1.0.0 · applies to every application of mine, any language

| ID | Rule | Why | Enforced by |
|----|------|-----|-------------|
| ERR-1 | No empty catch and no catch-and-ignore. An error is handled (acted on), translated (wrapped with context), or allowed to propagate. | A swallowed error turns a loud failure into wrong data. | linter rule |
| ERR-2 | Catch the narrowest error type that you can act on; the broad catch lives only at the process or request boundary. | A broad catch in the middle hides bugs as "handled". | linter, review |
| ERR-3 | An error that crosses a layer is wrapped with what was being attempted and keeps its cause. | "connection refused" with no context cannot be traced. | review |
| ERR-4 | Distinguish errors the caller can fix (bad input, not found) from errors it cannot (our bug, a dependency down); only the second kind is retried or alerted on. | Retrying a bad request never succeeds; alerting on user typos buries real alerts. | tests |
| ERR-5 | Every call to a network or another process has a timeout. No default of "wait for ever". | One hung dependency otherwise exhausts every thread. | linter, tests |
| ERR-6 | A retry has a maximum count, exponential backoff with jitter, and applies only to idempotent operations. | Unbounded retries turn a blip into an outage. | tests |
| ERR-7 | On failure the application ends in a defined state: a transaction is rolled back, a temp file removed, a lock released (finally / defer / context manager). | A half-finished operation is worse than a failed one. | tests |
| ERR-8 | A fatal startup error (missing config, unreachable required dependency) stops the process with a clear message and non-zero exit; it does not limp on. | A service that starts broken fails later and further from the cause. | startup test |

## Checklist
- [ ] No swallowed errors (ERR-1)
- [ ] Errors wrapped with context, cause kept (ERR-3)
- [ ] Timeouts on every outbound call (ERR-5)
- [ ] Retries bounded, backed off, idempotent only (ERR-6)
- [ ] Cleanup guaranteed on failure (ERR-7)

## Change history
| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
