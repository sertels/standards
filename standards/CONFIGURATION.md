# Configuration standard

> **Status:** v1.0.0 · applies to every application of mine

| ID | Rule | Why | Enforced by |
|----|------|-----|-------------|
| CFG-1 | Configuration comes from the environment (or one config file named in the README); the same build runs in every environment. | A build per environment is a different thing tested from the one shipped. | review |
| CFG-2 | Every setting is documented in one place with name, type, default, and whether it is required; an `.env.example` carries placeholders only. | An undocumented setting is a production surprise. | a test that compares the example file to the code |
| CFG-3 | Configuration is read and validated once at startup into a typed object; the rest of the code never reads the environment directly. | A typo is found at start, not at the first request that needs it. | startup test |
| CFG-4 | A missing required setting or an out-of-range value stops startup with a message naming the setting. | Silent defaults hide a misconfigured deploy. | startup test |
| CFG-5 | Defaults are safe: debug off, auth on, the smallest permission. A dangerous setting must be turned on explicitly. | A forgotten setting should fail closed. | review |
| CFG-6 | Feature flags have an owner and a removal date; a flag that has been on everywhere for a release is deleted. | Dead flags multiply the paths nobody tests. | review |
| CFG-7 | The effective configuration is logged at startup with secrets masked. | "What was it running with?" is the first incident question. | review |

## Checklist
- [ ] One build, configured by environment (CFG-1)
- [ ] Settings documented, example file kept in sync (CFG-2)
- [ ] Validated once at startup; failure stops the process (CFG-3, CFG-4)
- [ ] Safe defaults (CFG-5)

## Change history
| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
