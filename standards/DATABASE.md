# Database standard

> **Status:** v1.0.0 · applies to every application of mine that stores data

| ID | Rule | Why | Enforced by |
|----|------|-----|-------------|
| DB-1 | The schema changes only through versioned, forward-only migrations kept in the repo and applied by the deploy; nobody edits a live schema by hand. | A schema nobody can rebuild cannot be tested or restored. | CI applies migrations to an empty database |
| DB-2 | A migration is backward compatible with the previous release of the code (add, backfill, switch, then remove in a later release). | Deploys are not instantaneous; two versions run at once. | review |
| DB-3 | Constraints live in the database as well as the code: primary key, foreign key, NOT NULL, unique, check. | Code has bugs and other writers; the database is the last defence. | migration review |
| DB-4 | Queries are parameterised; no SQL built by string concatenation. | Injection, and a plan cache that works. | static analysis |
| DB-5 | Every query that runs on a request path has an index that serves it, checked with the query plan. | A table scan passes in test and fails at 10x data. | review, slow-query log |
| DB-6 | A transaction is short and wraps one unit of work; no network call to a third party inside it. | A long transaction holds locks and stalls everyone. | review |
| DB-7 | Backups are automatic, and a restore is tried on a schedule; an untried backup is a hope. | The first restore must not be during the incident. | scheduled restore test |
| DB-8 | Personal data has a retention period and a deletion path; test and development data is synthetic or anonymised. | Data kept without a reason is a liability. | review |
| DB-9 | Timestamps are stored in UTC; money is stored as integer minor units or a decimal type, never a float. | Zone and rounding bugs are permanent once stored. | review, tests |

## Checklist
- [ ] Migrations versioned and applied from the repo (DB-1, DB-2)
- [ ] Constraints in the database (DB-3)
- [ ] Queries parameterised and indexed (DB-4, DB-5)
- [ ] Restore tested (DB-7)

## Change history
| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
