# Personal standards

Short, general engineering standards for my own applications. Written from general practice;
nothing here is copied from an employer's documents.

Each rule has an ID (`PREFIX-n`, see the table), is stable once published, and says **why**.
A rule that cannot be checked by a tool says so, so nobody mistakes it for a gate.

Only I use these. Nothing here was copied from any employer's or workplace's documents.
The structure follows `standards/STANDARD_TEMPLATE.md`, a shortened personal version of a common standard template.

## Standards

Current release: **v2.0.0**.

| Standard | Version | ID prefix | Covers |
|----------|---------|-----------|--------|
| [TESTING_STANDARD](standards/TESTING_STANDARD.md) | 2.0.0 | `TEST` | what must be tested, determinism, coverage, running tests before a push |
| [LOGGING_STANDARD](standards/LOGGING_STANDARD.md) | 2.0.0 | `LOGG` | structured logs, levels, secrets and personal data, errors |
| [API_STANDARD](standards/API_STANDARD.md) | 2.0.0 | `APIS` | request validation, status codes, errors, idempotency, versioning |
| [SECURITY_STANDARD](standards/SECURITY_STANDARD.md) | 2.0.0 | `SECU` | secrets, authentication, input, dependencies |
| [DOCUMENTATION_STANDARD](standards/DOCUMENTATION_STANDARD.md) | 2.0.0 | `DOCS` | README, one home per fact, decisions, runbook, changelog |
| [GIT_WORKFLOW_STANDARD](standards/GIT_WORKFLOW_STANDARD.md) | 2.0.0 | `GITW` | branches, commits, protected main, releases as tags |
| [ERROR_HANDLING_STANDARD](standards/ERROR_HANDLING_STANDARD.md) | 2.0.0 | `ERRH` | no swallowed errors, context, timeouts, retries, cleanup |
| [CONFIGURATION_STANDARD](standards/CONFIGURATION_STANDARD.md) | 2.0.0 | `CONF` | environment config, validation at startup, safe defaults, flags |
| [DATABASE_STANDARD](standards/DATABASE_STANDARD.md) | 2.0.0 | `DBC` | migrations, constraints, indexes, transactions, backups, data retention |
| [CI_CD_STANDARD](standards/CI_CD_STANDARD.md) | 2.0.0 | `CICD` | pipeline on every push, one artefact, deploy and rollback |
| [CODE_QUALITY_STANDARD](standards/CODE_QUALITY_STANDARD.md) | 2.0.0 | `CODQ` | formatter and linter, naming, size, comments, review |
| [OBSERVABILITY_STANDARD](standards/OBSERVABILITY_STANDARD.md) | 2.0.0 | `OBSV` | health checks, metrics, correlation id, alerts, incidents |
| [STANDARD_TEMPLATE](standards/STANDARD_TEMPLATE.md) | 1.0.0 | `XXXX` | the format every standard here follows, and how to read it |

## Rules for these standards

- **Versioning:** `MAJOR.MINOR.PATCH`. A new obligation is MINOR. A removed or reversed one, or a changed ID, is MAJOR.
  A wording fix is PATCH. Each standard ends with its change history, oldest row first.
- **IDs:** a rule ID is stable once published. Add, never renumber, never reuse. A retired rule keeps its row
  and its ID with Status `retired`.
- **Format:** every rule table has the columns ID, Rule, Why, Source, Enforced by, Basis, Status. Source starts with
  `[industry]`, `[vendor]`, `[measured]` or `[team]`.

## ID mapping, v1.1.0 to v2.0.0

The rule numbers did not change; only the prefix did. `OLD-n` became `NEW-n` for every n of that standard.

| Old prefix | New prefix | Standard |
|------------|------------|----------|
| `TEST` | `TEST` (unchanged) | TESTING_STANDARD |
| `LOG` | `LOGG` | LOGGING_STANDARD |
| `API` | `APIS` | API_STANDARD |
| `SEC` | `SECU` | SECURITY_STANDARD |
| `DOC` | `DOCS` | DOCUMENTATION_STANDARD |
| `GIT` | `GITW` | GIT_WORKFLOW_STANDARD |
| `ERR` | `ERRH` | ERROR_HANDLING_STANDARD |
| `CFG` | `CONF` | CONFIGURATION_STANDARD |
| `DB` | `DBC` | DATABASE_STANDARD |
| `CI` | `CICD` | CI_CD_STANDARD |
| `CQ` | `CODQ` | CODE_QUALITY_STANDARD |
| `OBS` | `OBSV` | OBSERVABILITY_STANDARD |

## Not covered here

Larger setups have standards for these areas. None is written here; add one when a personal project needs it.

| Area | What it would cover |
|------|---------------------|
| DEPENDENCY | choosing, pinning, updating and removing third-party libraries |
| PRIVACY | personal data: what is collected, why, how long, and how it is deleted |
| MOBILE | native mobile applications: lifecycle, permissions, offline, store releases |
| UI | user interface: accessibility, consistency, states, copy |
| HEALTH_READINESS | liveness and readiness endpoints in depth (basics are in OBSERVABILITY_STANDARD) |
| ARCHITECTURE_DECISION | decision records in depth (basics are in DOCUMENTATION_STANDARD) |
| language coding standards | per-language style and tooling (Go, Java, Kotlin, Python, Rust) |
| DATABASE (per engine) | engine-specific rules on top of DATABASE_STANDARD |
| MESSAGING | consuming from a message queue: ordering, retries, poison messages |
