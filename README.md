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
| [DOCUMENTATION](standards/DOCUMENTATION.md) | README, one home per fact, decisions, runbook, changelog |
| [GIT_WORKFLOW](standards/GIT_WORKFLOW.md) | branches, commits, protected main, releases as tags |
| [ERROR_HANDLING](standards/ERROR_HANDLING.md) | no swallowed errors, context, timeouts, retries, cleanup |
| [CONFIGURATION](standards/CONFIGURATION.md) | environment config, validation at startup, safe defaults, flags |
| [DATABASE](standards/DATABASE.md) | migrations, constraints, indexes, transactions, backups, data retention |
| [CI_CD](standards/CI_CD.md) | pipeline on every push, one artefact, deploy and rollback |
| [CODE_QUALITY](standards/CODE_QUALITY.md) | formatter and linter, naming, size, comments, review |
| [OBSERVABILITY](standards/OBSERVABILITY.md) | health checks, metrics, correlation id, alerts, incidents |

Versioning: `MAJOR.MINOR.PATCH`. A new obligation is MINOR, a removed or reversed one is MAJOR,
a wording fix is PATCH. Each standard ends with its change history.
