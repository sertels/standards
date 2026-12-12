# Logging standard

> **Status:** v1.1.0 · applies to every application of mine, any language

| ID | Rule | Why | Enforced by |
|----|------|-----|-------------|
| LOG-1 | Logs are structured (one JSON object per line) with at least: timestamp, level, message, service name, and a correlation id when there is a request. | A search over fields beats a regex over prose. | review |
| LOG-2 | Timestamps are ISO 8601 with an explicit offset; one timezone for the whole application. | Mixed zones make an incident timeline unreadable. | review |
| LOG-3 | Levels mean one thing each: ERROR needs a person to act, WARN is unexpected but handled, INFO is a business event, DEBUG is off in production. | If everything is ERROR, nothing is. | review |
| LOG-4 | Never log a secret, token, password or full card number; log personal data only as far as the purpose needs, and mask the rest. | A log is copied to more places than the database is. | a test that scans sample output for known patterns |
| LOG-5 | An error is logged once, where it is handled, with its stack and the input that caused it. Do not log and rethrow at every layer. | Duplicate entries hide the real count. | review |
| LOG-6 | A log call costs nothing when its level is off: no string building before the level check. | Debug logging must not slow the hot path. | review |
| LOG-7 | Log to standard output; the platform collects and ships it. The application does not rotate or manage log files. | One less thing to configure per environment. | review |
| LOG-8 | Log events with a stable name or code plus fields, not sentences with values baked in (`order_rejected`, `reason=stock`). | Stable names can be counted and alerted on. | review |
| LOG-9 | Log each request once on completion: route, status, duration, correlation id, caller id (not the body). | The access line is the first thing read in an incident. | tests |
| LOG-10 | Sampling or rate limits cover high-volume repeats (the same error a thousand times a second), with a counter of what was dropped. | A log flood costs money and buries the cause. | review |
| LOG-11 | Logs have a retention period; personal data in logs expires with it. | Logs are data too and fall under the same duty. | platform config |

## Checklist
- [ ] Structured, with correlation id (LOG-1)
- [ ] No secret or unmasked personal data in sample output (LOG-4)
- [ ] Each error is logged once (LOG-5)

## Change history
| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 1.1.0 | 2026-12-12 | LOG-7 to LOG-11 added (stdout, stable event names, request line, sampling, retention). |
