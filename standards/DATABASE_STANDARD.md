# Database Standard

> **Status:** v2.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every application of mine that stores data
> **Last updated:** 2026-12-13
> **Cites:** none

---

## 1. Purpose & scope

This standard governs how a schema changes, what the database enforces, how queries and transactions are written,
backups and restore, retention of personal data, and how time and money are stored.

It does not govern the code that calls the database beyond the query itself (`CODE_QUALITY_STANDARD`), who may
read the data (`SECURITY_STANDARD`), or how a migration is run by the pipeline (`CI_CD_STANDARD`).

## 2. Principles

1. The schema is code: versioned, reviewed and rebuildable.
2. The database is the last line of defence, so it enforces what it can.
3. Two versions of the application run at once during a deploy.
4. A backup that has not been restored is a hope.
5. Data kept without a reason is a liability.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| DBC-1 | The schema changes only through versioned, forward-only migrations kept in the repo and applied by the deploy; nobody edits a live schema by hand. | A schema nobody can rebuild cannot be tested or restored. | [industry] Evolutionary Database Design (Fowler and Sadalage) | CI applies migrations to an empty database | JDG | active |
| DBC-4 | Queries are parameterised; no SQL built by string concatenation. | Injection, and a plan cache that works. | [industry] OWASP SQL Injection Prevention Cheat Sheet | static analysis | JDG | active |
| DBC-7 | Backups are automatic, and a restore is tried on a schedule; an untried backup is a hope. | The first restore must not be during the incident. | [team] own practice | scheduled restore test | JDG | active |
| DBC-9 | Timestamps are stored in UTC; money is stored as integer minor units or a decimal type, never a float. | Zone and rounding bugs are permanent once stored. | [team] own practice | unit tests | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| DBC-2 | A migration is backward compatible with the previous release of the code (add, backfill, switch, then remove in a later release). | Deploys are not instantaneous; two versions run at once. | [industry] expand and contract migration pattern | judgement | JDG | active |
| DBC-3 | Constraints live in the database as well as the code: primary key, foreign key, NOT NULL, unique, check. | Code has bugs and other writers; the database is the last defence. | [team] own practice | judgement | JDG | active |
| DBC-5 | Every query that runs on a request path has an index that serves it, checked with the query plan. | A table scan passes in test and fails at 10x data. | [team] own practice | judgement | JDG | active |
| DBC-6 | A transaction is short and wraps one unit of work; no network call to a third party inside it. | A long transaction holds locks and stalls everyone. | [team] own practice | judgement | JDG | active |
| DBC-8 | Personal data has a retention period and a deletion path; test and development data is synthetic or anonymised. | Data kept without a reason is a liability. | [industry] GDPR Art. 5(1)(e), storage limitation | judgement | JDG | active |

## 4. Anti-patterns (do not)

- `ALTER TABLE` typed into the live database (DBC-1).
- A migration that drops a column the running release still reads (DBC-2).
- A rule enforced only in the application, with no constraint (DBC-3).
- `"SELECT ... WHERE id = " + id` (DBC-4).
- A new query on the request path with no index (DBC-5).
- An HTTP call to a payment provider inside an open transaction (DBC-6).
- A backup job that has never been restored (DBC-7).
- A production dump loaded into a test database (DBC-8).
- A price stored as a float (DBC-9).

## 5. Compliance checklist

- [ ] Migrations versioned and applied to an empty database in CI (DBC-1)
- [ ] Queries parameterised, checked by static analysis (DBC-4)
- [ ] Restore tested on a schedule (DBC-7)
- [ ] Timestamps in UTC, money as integers or decimals (DBC-9)

## 6. Sources, and judgement maturation

No source named above was read to its end for this standard; each is a pointer to where the idea comes from, so
every Basis is JDG until one is read and the row says so.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| DBC-2 | Partly: a migration linter can flag a drop or rename. | none | none |
| DBC-3 | Partly: a schema check can list tables without a primary key. | none | none |
| DBC-5 | Partly: a test can assert the query plan uses an index. | none | none |
| DBC-6 | No: which calls are inside a transaction is read from the code. | none | none, permanent |
| DBC-8 | No: whether a retention period is justified is a decision. | none | none, permanent |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR, a removed or reversed one or a changed ID is MAJOR, a wording fix is PATCH.

**ID mapping (2.0.0):** `DB-n` became `DBC-n`, same number for every n; no rule was renumbered.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 2.0.0 | 2026-12-13 | Aligned to the standard template format: file renamed `DATABASE_STANDARD.md`, IDs `DB-n` became `DBC-n`, seven-column rule tables, header, purpose, principles, anti-patterns, maturation. Rule text unchanged. |
