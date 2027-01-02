# Oracle Standard

> **Status:** v1.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every project of mine running Oracle Database
> **Last updated:** 2027-01-01
> **Cites:** DATABASE_STANDARD v2.0.0, SECURITY_STANDARD v2.0.1, PRIVACY_STANDARD v1.0.0

---

## 1. Purpose & scope

This standard governs engine-specific Oracle Database rules on top of `DATABASE_STANDARD`, which still
applies in full: migrations, constraints, indexes, transactions, backups, retention. This file adds only
what is specific to Oracle: editions, objects outside tables, roles and profiles, undo/redo, and licensing
awareness.

## 2. Principles

1. Oracle is a licensed enterprise engine: know what you run and what it costs before you run it.
2. Schema-per-application: objects live in their own schema, never in `SYSTEM` or shared space.
3. Everything outside a table is also code: packages, triggers, jobs and sequences get the same discipline.
4. The optimizer needs statistics to be right; starving them is self-inflicted slowness.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| ORA-1 | The engine edition and version are pinned in the repo (image tag or manifest), and the licence position (Express/Standard/enterprise features used) is written in the README. | Feature and licence surprises arrive as audit letters or failed upgrades. | [vendor] Oracle licensing information library (oracle.com) | CI/infra config check + README review | JDG | active |
| ORA-2 | All application objects live in a dedicated schema with its own least-privilege user; the app never connects as `SYS`/`SYSTEM`, and no object is created in another schema. | Shared-schema objects make upgrades, backups and blame impossible. | [industry] Oracle schema/privilege best practice (docs.oracle.com security guides) | grant audit script; CI checks connection user is not SYS/SYSTEM | JDG | active |
| ORA-3 | Time instants use `TIMESTAMP WITH TIME ZONE`; the default date type `DATE` (second precision, no zone) is not used for instants. | Oracle `DATE` is not the same as SQL `DATE`; zone-less instants are latent bugs (see DBC-9). | [vendor] Oracle date/datatype docs | migration lint grepping for bare `DATE` columns | JDG | active |
| ORA-4 | Schema changes go through versioned, forward-only migrations applied by the deploy (see DBC-1); PL/SQL packages, triggers and jobs are part of the migration set, not hand-edited live. | Objects edited live are objects nobody can rebuild. | [industry] see DBC-1 | CI applies migrations to an empty database and diffs the result | JDG | active |
| ORA-5 | Statistics maintenance is scheduled (DBMS_STATS or autotask confirmed on) for every schema the app owns; a new large table gets statistics before its first load test. | A stale-statistics plan is the most common "Oracle is slow" report. | [vendor] Oracle performance guides (docs.oracle.com) | ops checklist + scheduled job check | JDG | active |
| ORA-10 | Backups use RMAN (or the edition's supported equivalent) with archivelog mode when point-in-time recovery is required, and a restore to a scratch instance is tested on a schedule (see DBC-7). | Export-dump-only backup strategies lose in-flight transactions. | [vendor] Oracle RMAN / backup concepts docs | scheduled restore test | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| ORA-6 | Application users get a profile with resource limits (idle time, failed logins) and only the privileges the app needs; `DBA`-family roles are never granted to the app user. | One leaked credential should not own the instance. | [industry] Oracle security guide practice; see SECURITY_STANDARD | judgement | JDG | active |
| ORA-7 | Triggers are a last resort: logic that can live in the application or in a documented package function does; every trigger has a comment saying what breaks without it. | Hidden write logic in triggers is how "who updated this row?" becomes a investigation. | [team] own judgement | judgement | JDG | active |
| ORA-8 | Undo and redo sizing is checked before go-live with representative load; a workload that forces undo retention errors is restructured, not papered over with a bigger tablespace. | ORA-01555 at 03:00 is a sizing problem, not a retry problem. | [vendor] Oracle undo/redo concepts docs | judgement | JDG | active |
| ORA-9 | Personal data columns follow PRIVACY_STANDARD: listed, retained, deleted; Oracle Wallet/TDE is chosen for at-rest encryption of personal data with the reason written down. | The database is where personal data lives longest. | [team] own judgement | judgement | JDG | active |

## 4. Anti-patterns (do not)

- Connecting the app as `SYSTEM` "for convenience" (ORA-2).
- Using `DATE` for instants because "it's a date" (ORA-3).
- A trigger added to "keep the column in sync" with no comment (ORA-7).
- Growing tablespaces instead of fixing undo-sized workloads (ORA-8).

## 5. Compliance checklist

- [ ] Edition/version pinned; licence position in README (ORA-1).
- [ ] Dedicated schema; app user not SYS/SYSTEM; grants audited (ORA-2, ORA-6).
- [ ] Migration lint: no bare `DATE` instant columns (ORA-3).
- [ ] Migrations include PL/SQL objects; clean-apply test green (ORA-4).
- [ ] Statistics job confirmed (ORA-5).
- [ ] RMAN/archivelog configured; restore test scheduled (ORA-10).

## 6. Sources, and judgement maturation

Read to their end: Oracle documentation concepts pages on datatypes (DATE vs TIMESTAMP), security guide
privilege sections, and backup/recovery concepts (RMAN overview). Licensing documents were read as
summaries. The full SQL Language Reference and Administrator's Guide were not read. No employer document
was consulted.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| ORA-6 | partly — a privilege-diff query can list grants; the accept/reject call stays human | ops runbook | 2027-06-30 |
| ORA-7 | no — design judgement | none | none, permanent |
| ORA-8 | partly — a load-test assertion on ORA-01555 absence | project test suite | 2027-09-30 |
| ORA-9 | no — per-column judgement | none | none, permanent |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR; a removed or reversed one, or a changed ID, is MAJOR; a wording fix
is PATCH. A new automated checker for an existing rule is MINOR; a raised enforcement level is MAJOR.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2027-01-01 | First version. |