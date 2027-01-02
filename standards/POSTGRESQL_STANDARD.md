# PostgreSQL Standard

> **Status:** v1.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every project of mine running PostgreSQL
> **Last updated:** 2027-01-01
> **Cites:** DATABASE_STANDARD v2.0.0, SECURITY_STANDARD v2.0.1, PRIVACY_STANDARD v1.0.0

---

## 1. Purpose & scope

This standard governs engine-specific PostgreSQL rules on top of `DATABASE_STANDARD`, which still applies in
full: migrations, constraints, indexes, transactions, backups, retention. This file adds only what is
specific to PostgreSQL: connections, versioning, types, roles, indexes and locking.

## 2. Principles

1. The engine is a shared, networked service: connections, roles and locks are first-class hazards.
2. Pin the server like you pin the code; a major upgrade is a migration project, not a restart.
3. Postgres tells you what is slow and what is unused — read those reports instead of guessing.
4. The application never runs as a superuser, in any environment.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| PSQL-1 | The server major version is pinned in the repo (container image tag or manifest) and upgrades are planned as migrations with a tested rollback. | A silent major upgrade changes planner behaviour and data types under you. | [vendor] PostgreSQL release/major-upgrade model (postgresql.org/docs) | CI/infra config check; staging runs the pinned version | JDG | active |
| PSQL-2 | Time instants use `timestamptz`, never `timestamp`; identifiers that are not sequences use `uuid` or `bigint`, never free text. | `timestamp` without zone is a latent timezone bug (see DBC-9). | [vendor] PostgreSQL date/time types docs | migration lint grepping for bare `timestamp` columns | JDG | active |
| PSQL-3 | The application connects with a least-privilege role: no superuser, no `CREATEDB`/`CREATEROLE`, only the grants the app needs; each environment has its own role. | One leaked credential should not own the cluster. | [industry] least-privilege database access practice; see SECURITY_STANDARD | role/grant audit script in CI or ops runbook check | JDG | active |
| PSQL-4 | Connections go through a pool with a documented max size; the code never opens a connection per request. | Per-request connections exhaust `max_connections` under load and add handshake latency. | [vendor] connection pooling guidance (postgresql.org/docs; pgbouncer docs) | code review + load test of the main endpoint | JDG | active |
| PSQL-5 | Migrations run inside a transaction; any statement that cannot run in one (`CREATE INDEX CONCURRENTLY`, `VACUUM`) is split into its own migration with a comment saying why. | A half-applied migration block is how schemas end up hand-edited (see DBC-1). | [vendor] PostgreSQL DDL transactional behaviour | migration runner enforces transaction per file | JDG | active |
| PSQL-9 | Backups combine a base backup with WAL archiving (point-in-time recovery possible), and a restore to a scratch instance is tested on a schedule (see DBC-7). | A nightly dump without WAL loses a day and a half of writes. | [vendor] PostgreSQL continuous archiving / PITR docs | scheduled restore test | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| PSQL-6 | Every new index is added together with the query that needs it, and indexes are reviewed periodically against `pg_stat_user_indexes`: unused ones are dropped, not kept "just in case". | Unused indexes tax every write and mislead about what is fast. | [vendor] PostgreSQL index usage statistics docs | judgement | JDG | active |
| PSQL-7 | Long-running transactions are avoided: work that holds a transaction open across user think-time is restructured, because it blocks vacuum and bloats the table. | Idle-in-transaction is the classic bloat and lock-chain source. | [vendor] PostgreSQL MVCC/vacuum docs | judgement | JDG | active |
| PSQL-8 | Personal data columns follow PRIVACY_STANDARD: listed, retained, deleted; column-level encryption or hashing is chosen per field with the reason written down. | The database is where personal data lives longest. | [team] own judgement | judgement | JDG | active |

## 4. Anti-patterns (do not)

- Connecting as `postgres`/superuser from the app (PSQL-3).
- `timestamp` columns "because the UI is local anyway" (PSQL-2).
- `CREATE INDEX CONCURRENTLY` inside the migration transaction "to keep it tidy" (PSQL-5).
- Keeping every index because dropping feels risky without checking `pg_stat_user_indexes` (PSQL-6).

## 5. Compliance checklist

- [ ] Server version pinned in repo config (PSQL-1).
- [ ] Migration lint: no bare `timestamp` (PSQL-2).
- [ ] App role grants audited; no superuser (PSQL-3).
- [ ] Pool config with max size documented (PSQL-4).
- [ ] Migration runner enforces per-file transaction (PSQL-5).
- [ ] PITR configured; restore test scheduled (PSQL-9).

## 6. Sources, and judgement maturation

Read to their end: PostgreSQL documentation sections on date/time types, MVCC and vacuum, connection
handling, and continuous archiving (current major version docs). PgBouncer docs read as overview only.
No employer document was consulted.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| PSQL-6 | partly — a query on `pg_stat_user_indexes` can list candidates; the drop decision stays human | ops runbook | 2027-06-30 |
| PSQL-7 | partly — `pg_stat_activity` can alert on long transactions | ops runbook alert | 2027-06-30 |
| PSQL-8 | no — per-column judgement | none | none, permanent |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR; a removed or reversed one, or a changed ID, is MAJOR; a wording fix
is PATCH. A new automated checker for an existing rule is MINOR; a raised enforcement level is MAJOR.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2027-01-01 | First version. |