# Logging standard

> **Status:** v1.0.0 · applies to every application of mine, any language

| ID | Rule | Why | Enforced by |
|----|------|-----|-------------|
| LOG-1 | Logs are structured (one JSON object per line) with at least: timestamp, level, message, service name, and a correlation id when there is a request. | A search over fields beats a regex over prose. | review |
| LOG-2 | Timestamps are ISO 8601 with an explicit offset; one timezone for the whole application. | Mixed zones make an incident timeline unreadable. | review |
| LOG-3 | Levels mean one thing each: ERROR needs a person to act, WARN is unexpected but handled, INFO is a business event, DEBUG is off in production. | If everything is ERROR, nothing is. | review |
| LOG-4 | Never log a secret, token, password or full card number; log personal data only as far as the purpose needs, and mask the rest. | A log is copied to more places than the database is. | a test that scans sample output for known patterns |
| LOG-5 | An error is logged once, where it is handled, with its stack and the input that caused it. Do not log and rethrow at every layer. | Duplicate entries hide the real count. | review |
| LOG-6 | A log call costs nothing when its level is off: no string building before the level check. | Debug logging must not slow the hot path. | review |

## Checklist
- [ ] Structured, with correlation id (LOG-1)
- [ ] No secret or unmasked personal data in sample output (LOG-4)
- [ ] Each error is logged once (LOG-5)

## Change history
| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
