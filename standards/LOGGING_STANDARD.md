# Logging Standard

> **Status:** v2.0.1 · **Owner:** Sertel Sekerci · **Applies to:** every application of mine, any language
> **Last updated:** 2026-12-13
> **Cites:** none

---

## 1. Purpose & scope

This standard governs what an application writes to its log: format, timestamps, levels, what must never appear,
how often, and how long it is kept.

It does not govern metrics, health checks or alerts (`HEALTH_READINESS_STANDARD`), how an error is raised or wrapped
(`ERROR_HANDLING_STANDARD`), or which secrets exist (`SECURITY_STANDARD`).

## 2. Principles

1. A log is read during an incident, so it is written for search, not for prose.
2. A log is copied to more places than the database is, so it holds nothing that must stay private.
3. One fact is logged once, where it is handled.
4. A log call must not slow the code it describes.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| LOGG-4 | Never log a secret, token, password or full card number; log personal data only as far as the purpose needs, and mask the rest. | A log is copied to more places than the database is. | [industry] OWASP Logging Cheat Sheet | a unit test that scans sample output for known patterns | JDG | active |
| LOGG-9 | Log each request once on completion: route, status, duration, correlation id, caller id (not the body). | The access line is the first thing read in an incident. | [team] own practice | unit tests | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| LOGG-1 | Logs are structured (one JSON object per line) with at least: timestamp, level, message, service name, and a correlation id when there is a request. | A search over fields beats a regex over prose. | [industry] OWASP Logging Cheat Sheet | judgement | JDG | active |
| LOGG-2 | Timestamps are ISO 8601 with an explicit offset; one timezone for the whole application. | Mixed zones make an incident timeline unreadable. | [industry] ISO 8601 | judgement | JDG | active |
| LOGG-3 | Levels mean one thing each: ERROR needs a person to act, WARN is unexpected but handled, INFO is a business event, DEBUG is off in production. | If everything is ERROR, nothing is. | [team] own practice | judgement | JDG | active |
| LOGG-5 | An error is logged once, where it is handled, with its stack and the input that caused it. Do not log and rethrow at every layer. | Duplicate entries hide the real count. | [team] own practice | judgement | JDG | active |
| LOGG-6 | A log call costs nothing when its level is off: no string building before the level check. | Debug logging must not slow the hot path. | [team] own practice | judgement | JDG | active |
| LOGG-7 | Log to standard output; the platform collects and ships it. The application does not rotate or manage log files. | One less thing to configure per environment. | [industry] Twelve-Factor App, XI Logs | judgement | JDG | active |
| LOGG-8 | Log events with a stable name or code plus fields, not sentences with values baked in (`order_rejected`, `reason=stock`). | Stable names can be counted and alerted on. | [team] own practice | judgement | JDG | active |
| LOGG-10 | Sampling or rate limits cover high-volume repeats (the same error a thousand times a second), with a counter of what was dropped. | A log flood costs money and buries the cause. | [team] own practice | judgement | JDG | active |
| LOGG-11 | Logs have a retention period; personal data in logs expires with it. | Logs are data too and fall under the same duty. | [team] own practice | judgement | JDG | active |

## 4. Anti-patterns (do not)

- Logging a request body, which may hold a token or card number (LOGG-4, LOGG-9).
- `ERROR` for a user's typo (LOGG-3).
- Log, rethrow, and log again at every layer (LOGG-5).
- `"order 17 rejected for stock"` as a sentence instead of `order_rejected` with fields (LOGG-8).
- Building a debug string before checking the level (LOGG-6).
- An application that rotates its own log files (LOGG-7).
- Logs kept for ever by default (LOGG-11).

## 5. Compliance checklist

- [ ] No secret or unmasked personal data in sample output (LOGG-4)
- [ ] One completion line per request with the listed fields (LOGG-9)

## 6. Sources, and judgement maturation

No source named above was read to its end for this standard; each is a pointer to where the idea comes from, so
every Basis is JDG until one is read and the row says so.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| LOGG-1 | Yes: a test can parse sample output as JSON and check the fields. | none | none |
| LOGG-2 | Yes: a test can match timestamps in sample output. | none | none |
| LOGG-3 | No: what needs a person is a decision. | none | none, permanent |
| LOGG-5 | No: duplicates across layers are found by reading. | none | none, permanent |
| LOGG-6 | Partly: some linters flag eager string formatting in log calls. | none | none |
| LOGG-7 | Partly: a search for file handlers in the logging setup. | none | none |
| LOGG-8 | No: whether a name is stable is read, not measured. | none | none, permanent |
| LOGG-10 | No: what counts as high volume depends on the application. | none | none, permanent |
| LOGG-11 | Partly: the platform's retention setting can be read. | none | none |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR, a removed or reversed one or a changed ID is MAJOR, a wording fix is PATCH.

**ID mapping (2.0.0):** `LOG-n` became `LOGG-n`, same number for every n; no rule was renumbered.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 1.1.0 | 2026-12-12 | Rules 7 to 11 added (stdout, stable event names, request line, sampling, retention). |
| 2.0.0 | 2026-12-13 | Aligned to the standard template format: file renamed `LOGGING_STANDARD.md`, IDs `LOG-n` became `LOGG-n`, seven-column rule tables, header, purpose, principles, anti-patterns, maturation. Rule text unchanged. |
| 2.0.1 | 2026-12-13 | The reference to the renamed observability standard now reads `HEALTH_READINESS_STANDARD`. Rule text unchanged. |
