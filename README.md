# Personal standards

Short, general engineering standards for my own applications. Written from general practice;
nothing here is copied from an employer's documents.

Each rule has an ID (`PREFIX-n`, see the table), is stable once published, and says **why**.
A rule that cannot be checked by a tool says so, so nobody mistakes it for a gate.

Only I use these. Nothing here was copied from any employer's or workplace's documents.
The structure follows `standards/STANDARD_TEMPLATE.md`, a shortened personal version of a common standard template.

## Standards

Current release: **v3.1.0**.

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
| [DEPENDENCY_STANDARD](standards/DEPENDENCY_STANDARD.md) | 1.0.0 | `DEP` | choosing, pinning, updating and removing third-party libraries |
| [PRIVACY_STANDARD](standards/PRIVACY_STANDARD.md) | 1.0.0 | `PRIV` | personal data: purpose, retention, deletion, where it must not appear |
| [MOBILE_STANDARD](standards/MOBILE_STANDARD.md) | 1.0.0 | `MOB` | native mobile: permissions, offline, crashes, store releases |
| [UI_STANDARD](standards/UI_STANDARD.md) | 1.0.0 | `UIS` | accessibility, states, consistency, copy |
| [ARCHITECTURE_DECISION_STANDARD](standards/ARCHITECTURE_DECISION_STANDARD.md) | 1.0.0 | `ADR` | decision records in depth (basics are in DOCUMENTATION_STANDARD) |
| [LANGUAGE_STANDARD](standards/LANGUAGE_STANDARD.md) | 1.0.0 | `LANG` | per-language style and tooling (Kotlin, Python, Rust) |
| [POSTGRESQL_STANDARD](standards/POSTGRESQL_STANDARD.md) | 1.0.0 | `PSQL` | engine-specific rules on top of DATABASE_STANDARD |
| [SQLITE_STANDARD](standards/SQLITE_STANDARD.md) | 1.0.0 | `SQLT` | engine-specific rules on top of DATABASE_STANDARD |
| [ORACLE_STANDARD](standards/ORACLE_STANDARD.md) | 1.0.0 | `ORA` | engine-specific rules on top of DATABASE_STANDARD |
| [MESSAGING_STANDARD](standards/MESSAGING_STANDARD.md) | 1.0.0 | `MSG` | queues and streams: ordering, retries, poison messages, lag |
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

**Why four letters.** The template allows three to five. The v2.0.0 move to four-letter prefixes follows the
platform standards' prefix convention, so a personal rule is cited the same way in both places, and it removes
the ambiguity of short forms (`DB` next to the DATABASE standard itself, `CI`, `CQ`). New areas keep the
four-letter shape where it reads well and use three where the name is already an acronym (`ADR`, `MSG`).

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

Every area listed here used to be; all ten are now written (v3.1.0). What remains is on-demand:

- A language beyond Kotlin, Python and Rust gets a section in LANGUAGE_STANDARD before its first commit (LANG-6).
- A database engine beyond PostgreSQL, SQLite and Oracle gets its own `<ENGINE>_STANDARD.md` on top of
  DATABASE_STANDARD when the first project adopts it.
- A new area follows the same rule: written when a personal project needs it, in the template's shape.
- TOOLING_INTEGRATION (session panel/bridge placement, panel-to-project tab binding) is a candidate area:
  its mechanism rules live in the session-board skill and `~/.copilot`; a standard gets written there when
  the mechanisms stabilise.

## How compliance is checked

A rule with no way to be checked decayed silently, so every layer below exists:

1. **The template itself.** Every rule names an `Enforced by`: a tool that can fail a build, or an honest
   `judgement`. A named tool must exist and be able to fail on that rule; a judgement rule must have a row in
   the maturation table saying whether a checker is feasible, where its backlog item is and a target date.
   When a tool gets wired, the rule moves to §3.1 keeping its ID.
2. **The audit tool.** `~/.copilot/tools/audit_standards.py` (home: `sertels/copilot-config`, private; this
   repo stays text-only) checks every standard against the template: sections present, IDs unique, source
   classes tagged, judgement rows in the maturation table, cites resolvable and non-circular, header version
   matching the change history. Run it after any edit:
   `python ~/.copilot/tools/audit_standards.py [path-to-standards-dir]`.
3. **Process gates (machine-wide, live).** The `task_complete` gate (clean tree, pushed, board closed, handoff
   fresh), the pre-commit docs gate and the pre-push secret scan live in `~/.copilot` (private
   `sertels/copilot-config`) and run for every session on this machine.
4. **project-skeleton.** New projects start from a checklist that maps every standard to concrete artefacts
   (CI step, test, template), so compliance is per-project, not per-claim.
