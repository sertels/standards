# Personal standards

Short, general engineering standards for my own applications. Written from general practice;
nothing here is copied from an employer's documents.

Each rule has an ID (`AREA-n`), is stable once published (add, never renumber), and says **why**.
A rule that cannot be checked by a tool says so, so nobody mistakes it for a gate.

| Standard | Covers |
|----------|--------|
| [TESTING](standards/TESTING.md) | what must be tested, determinism, coverage, running tests before a push |
| [LOGGING](standards/LOGGING.md) | structured logs, levels, secrets and personal data, errors |
| [API](standards/API.md) | request validation, status codes, errors, idempotency, versioning |
| [SECURITY](standards/SECURITY.md) | secrets, authentication, input, dependencies |
| [DOCUMENTATION](standards/DOCUMENTATION.md) | README, one home per fact, decisions, changelog |

Versioning: `MAJOR.MINOR.PATCH`. A new obligation is MINOR, a removed or reversed one is MAJOR,
a wording fix is PATCH. Each standard ends with its change history.
