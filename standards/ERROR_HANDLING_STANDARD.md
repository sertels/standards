# Error Handling Standard

> **Status:** v2.0.1 · **Owner:** Sertel Sekerci · **Applies to:** every application of mine, any language
> **Last updated:** 2026-12-13
> **Cites:** none

---

## 1. Purpose & scope

This standard governs how an application raises, wraps, retries and recovers from errors, and how it behaves when
it cannot start.

It does not govern how an error is logged (`LOGGING_STANDARD`), how an API reports one to a caller
(`API_STANDARD`), or how a missing setting is detected (`CONFIG_DEPLOYMENT_STANDARD`).

## 2. Principles

1. A failure that is loud is cheaper than one that is quiet.
2. An error carries what was being attempted, so it can be traced.
3. The caller's mistake and our fault are different things and are treated differently.
4. A failed operation leaves a defined state behind.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| ERRH-1 | No empty catch and no catch-and-ignore. An error is handled (acted on), translated (wrapped with context), or allowed to propagate. | A swallowed error turns a loud failure into wrong data. | [team] own practice | linter rule for empty handlers | JDG | active |
| ERRH-4 | Distinguish errors the caller can fix (bad input, not found) from errors it cannot (our bug, a dependency down); only the second kind is retried or alerted on. | Retrying a bad request never succeeds; alerting on user typos buries real alerts. | [team] own practice | unit tests | JDG | active |
| ERRH-5 | Every call to a network or another process has a timeout. No default of "wait for ever". | One hung dependency otherwise exhausts every thread. | [industry] Nygard, Release It!, Timeouts | linter, unit tests | JDG | active |
| ERRH-6 | A retry has a maximum count, exponential backoff with jitter, and applies only to idempotent operations. | Unbounded retries turn a blip into an outage. | [industry] AWS Architecture Blog, Exponential Backoff and Jitter | unit tests | JDG | active |
| ERRH-7 | On failure the application ends in a defined state: a transaction is rolled back, a temp file removed, a lock released (finally / defer / context manager). | A half-finished operation is worse than a failed one. | [team] own practice | unit tests | JDG | active |
| ERRH-8 | A fatal startup error (missing config, unreachable required dependency) stops the process with a clear message and non-zero exit; it does not limp on. | A service that starts broken fails later and further from the cause. | [industry] Twelve-Factor App, IX Disposability | startup test | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| ERRH-2 | Catch the narrowest error type that you can act on; the broad catch lives only at the process or request boundary. | A broad catch in the middle hides bugs as "handled". | [team] own practice | judgement | JDG | active |
| ERRH-3 | An error that crosses a layer is wrapped with what was being attempted and keeps its cause. | "connection refused" with no context cannot be traced. | [team] own practice | judgement | JDG | active |

## 4. Anti-patterns (do not)

- `except: pass` or `catch (e) {}` (ERRH-1).
- `catch (Exception e)` deep inside a service (ERRH-2).
- Rethrowing a new error with the original dropped (ERRH-3).
- Retrying a 400 response (ERRH-4).
- An HTTP client with no timeout set (ERRH-5).
- A retry loop with no limit and no delay (ERRH-6).
- A lock or temp file left behind by a failed call (ERRH-7).
- A service that logs "config missing" and keeps running (ERRH-8).

## 5. Compliance checklist

- [ ] No swallowed errors (ERRH-1)
- [ ] Fixable and unfixable errors told apart (ERRH-4)
- [ ] Timeouts on every outbound call (ERRH-5)
- [ ] Retries bounded, backed off, idempotent only (ERRH-6)
- [ ] Cleanup guaranteed on failure (ERRH-7)
- [ ] Fatal startup error stops the process (ERRH-8)

## 6. Sources, and judgement maturation

No source named above was read to its end for this standard; each is a pointer to where the idea comes from, so
every Basis is JDG until one is read and the row says so.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| ERRH-2 | Partly: some linters flag a broad catch outside a boundary file. | none | none |
| ERRH-3 | No: whether the context is useful is read, not measured. | none | none, permanent |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR, a removed or reversed one or a changed ID is MAJOR, a wording fix is PATCH.

**ID mapping (2.0.0):** `ERR-n` became `ERRH-n`, same number for every n; no rule was renumbered.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 2.0.0 | 2026-12-13 | Aligned to the standard template format: file renamed `ERROR_HANDLING_STANDARD.md`, IDs `ERR-n` became `ERRH-n`, seven-column rule tables, header, purpose, principles, anti-patterns, maturation. Rule text unchanged. |
| 2.0.1 | 2026-12-13 | The reference to the renamed configuration standard now reads `CONFIG_DEPLOYMENT_STANDARD`. Rule text unchanged. |
