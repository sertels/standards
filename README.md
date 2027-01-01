# Personal standards

Short, general engineering standards for my own applications. Written from general practice;
nothing here is copied from an employer's documents.

Each rule has an ID (`PREFIX-n`, see the table), is stable once published, and says **why**.
A rule that cannot be checked by a tool says so, so nobody mistakes it for a gate.

Only I use these. Nothing here was copied from any employer's or workplace's documents.
The structure follows `standards/STANDARD_TEMPLATE.md`, a shortened personal version of a common standard template.

## Standards

Current release: **v3.0.0**.

| Standard | Version | ID prefix | Covers |
|----------|---------|-----------|--------|
| [TESTING_STANDARD](standards/TESTING_STANDARD.md) | 2.0.0 | `TEST` | what must be tested, determinism, coverage, running tests before a push |
| [LOGGING_STANDARD](standards/LOGGING_STANDARD.md) | 2.0.1 | `LOGG` | structured logs, levels, secrets and personal data, errors |
| [API_STANDARD](standards/API_STANDARD.md) | 2.0.0 | `APIS` | request validation, status codes, errors, idempotency, versioning |
| [SECURITY_STANDARD](standards/SECURITY_STANDARD.md) | 2.0.1 | `SECU` | secrets, authentication, input, dependencies |
| [DOCUMENTATION_STANDARD](standards/DOCUMENTATION_STANDARD.md) | 2.0.1 | `DOCS` | README, one home per fact, decisions, runbook, changelog |
| [GIT_WORKFLOW_STANDARD](standards/GIT_WORKFLOW_STANDARD.md) | 2.0.0 | `GITW` | branches, commits, protected main, releases as tags |
| [ERROR_HANDLING_STANDARD](standards/ERROR_HANDLING_STANDARD.md) | 2.0.1 | `ERRH` | no swallowed errors, context, timeouts, retries, cleanup |
| [CONFIG_DEPLOYMENT_STANDARD](standards/CONFIG_DEPLOYMENT_STANDARD.md) | 3.0.0 | `CFGD` | environment config, validation at startup, safe defaults, flags |
| [DATABASE_STANDARD](standards/DATABASE_STANDARD.md) | 2.0.0 | `DBC` | migrations, constraints, indexes, transactions, backups, data retention |
| [CI_CD_STANDARD](standards/CI_CD_STANDARD.md) | 2.0.1 | `CICD` | pipeline on every push, one artefact, deploy and rollback |
| [CODE_QUALITY_STANDARD](standards/CODE_QUALITY_STANDARD.md) | 2.0.0 | `CODQ` | formatter and linter, naming, size, comments, review |
| [HEALTH_READINESS_STANDARD](standards/HEALTH_READINESS_STANDARD.md) | 3.0.0 | `HLTH` | health checks, metrics, correlation id, alerts, incidents |
| [STANDARD_TEMPLATE](standards/STANDARD_TEMPLATE.md) | 1.0.0 | `XXXX` | the format every standard here follows, and how to read it |

## Rules for these standards

- **Versioning:** `MAJOR.MINOR.PATCH`. A new obligation is MINOR. A removed or reversed one, or a changed ID, is MAJOR.
  A wording fix is PATCH. Each standard ends with its change history, oldest row first.
- **IDs:** a rule ID is stable once published. Add, never renumber, never reuse. A retired rule keeps its row
  and its ID with Status `retired`.
- **Format:** every rule table has the columns ID, Rule, Why, Source, Enforced by, Basis, Status. Source starts with
  `[industry]`, `[vendor]`, `[measured]` or `[team]`.

## ID mapping

The rule numbers never changed; only prefixes did. `OLD-n` became `NEW-n` for every n of that standard.

**v3.0.0** (two prefixes renamed, with their files):

| Old prefix | New prefix | Standard |
|------------|------------|----------|
| `CONF` | `CFGD` | CONFIG_DEPLOYMENT_STANDARD (was CONFIGURATION_STANDARD) |
| `OBSV` | `HLTH` | HEALTH_READINESS_STANDARD (was OBSERVABILITY_STANDARD) |

**v1.1.0 to v2.0.0:**

| Old prefix | New prefix | Standard |
|------------|------------|----------|
| `TEST` | `TEST` (unchanged) | TESTING_STANDARD |
| `LOG` | `LOGG` | LOGGING_STANDARD |
| `API` | `APIS` | API_STANDARD |
| `SEC` | `SECU` | SECURITY_STANDARD |
| `DOC` | `DOCS` | DOCUMENTATION_STANDARD |
| `GIT` | `GITW` | GIT_WORKFLOW_STANDARD |
| `ERR` | `ERRH` | ERROR_HANDLING_STANDARD |
| `CFG` | `CONF` (then `CFGD` in v3.0.0) | CONFIG_DEPLOYMENT_STANDARD |
| `DB` | `DBC` | DATABASE_STANDARD |
| `CI` | `CICD` | CI_CD_STANDARD |
| `CQ` | `CODQ` | CODE_QUALITY_STANDARD |
| `OBS` | `OBSV` (then `HLTH` in v3.0.0) | HEALTH_READINESS_STANDARD |

## Tooling and enforcement

These standards are not just text: every session on my machines follows them, and new projects
start from a compliant skeleton. The shared tooling ("tools") has one home per artefact:

| Repo | What it does for these standards |
|------|----------------------------------|
| [`sertels/session-board`](https://github.com/sertels/session-board) | session panel, bridge and board: every session reports tasks and open questions here |
| `~/.copilot` (`sertels/copilot-config`, private) | global instructions pointing all sessions at this repo; a task gate on `task_complete`; a pre-commit docs gate; auto-pull of this repo at every session start |
| [`sertels/project-skeleton`](https://github.com/sertels/project-skeleton) | standards-compliant starting point: README/CHANGELOG/ADR/runbook templates, CI skeleton, and a compliance checklist mapping every standard to concrete artefacts |

Personal engineering repos follow the `project-*` naming convention; only `project-skeleton` is a
GitHub template repo.

## Not covered here

Larger setups have standards for these areas. None is written here; add one when a personal project needs it.

| Area | What it would cover |
|------|---------------------|
| DEPENDENCY | choosing, pinning, updating and removing third-party libraries |
| PRIVACY | personal data: what is collected, why, how long, and how it is deleted |
| MOBILE | native mobile applications: lifecycle, permissions, offline, store releases |
| UI | user interface: accessibility, consistency, states, copy |
| ARCHITECTURE_DECISION | decision records in depth (basics are in DOCUMENTATION_STANDARD) |
| language coding standards | per-language style and tooling (Go, Java, Kotlin, Python, Rust) |
| DATABASE (per engine) | engine-specific rules on top of DATABASE_STANDARD |
| MESSAGING | consuming from a message queue: ordering, retries, poison messages |
