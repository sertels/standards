# SQLite Standard

> **Status:** v1.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every project of mine embedding SQLite
> **Last updated:** 2027-01-01
> **Cites:** DATABASE_STANDARD v2.0.0, PRIVACY_STANDARD v1.0.0, CONFIG_DEPLOYMENT_STANDARD v3.0.0

---

## 1. Purpose & scope

This standard governs engine-specific SQLite rules on top of `DATABASE_STANDARD`, which still applies in
full. SQLite is embedded, single-file and single-writer: this standard is mostly about treating those
facts as design constraints instead of surprises.

## 2. Principles

1. One file, one writer: concurrency is designed around, not fought.
2. The file is the whole system: backup, corruption and deletion are file-level events.
3. Safety defaults are off by default in SQLite; the app turns them on for every connection.
4. Embedded does not mean unimportant: the same migration and retention rules apply.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| SQLT-1 | Every connection sets `PRAGMA foreign_keys=ON` and `PRAGMA busy_timeout` (>= 5000 ms) at open time; a test asserts both per connection. | Foreign keys are off by default in SQLite; silently ignored FKs are silent data rot. | [vendor] SQLite "Foreign Keys" and "When To Call" pragma docs (sqlite.org) | connection-open test asserting pragma values | JDG | active |
| SQLT-2 | WAL mode is set for any database opened by more than one connection or written while read. | Default journal mode blocks readers on every writer. | [vendor] SQLite WAL docs | pragma check at open + test | JDG | active |
| SQLT-3 | The database file is never committed to git, never copied while open, and its path comes from configuration (see CONFIG_DEPLOYMENT_STANDARD). | A copied-open file is a corrupt file; a committed db is a merge conflict with data. | [team] own practice | `.gitignore` check in CI; backup uses the backup API or `VACUUM INTO` | JDG | active |
| SQLT-4 | Schema changes go through the same forward-only versioned migrations as any engine (see DBC-1), tracked by `user_version` or a migrations table. | Embedded databases still drift when "it's just a file". | [industry] see DBC-1 | migration runner + test applying migrations to an empty file | JDG | active |
| SQLT-7 | Backups use the online backup API or `VACUUM INTO`, on a schedule, and a restore is tested (see DBC-7). | File-copy backups of a live db capture a torn state. | [vendor] SQLite backup API / VACUUM INTO docs | scheduled restore test | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| SQLT-5 | Writes are serialised through one writer path (single connection or a write queue); readers may be many. | SQLITE_BUSY under concurrent writers is a design smell, not a retry puzzle. | [vendor] SQLite concurrency model docs | judgement | JDG | active |
| SQLT-6 | A database holding personal data is encrypted at rest (SQLCipher or platform keystore-backed storage), and the key never sits next to the file. | The file is portable; an unencrypted personal-data file on a lost device is a breach. | [team] own judgement; see PRIVACY_STANDARD | judgement | JDG | active |
| SQLT-8 | Size and growth are watched: a query plan or a size check flags when the file grows past an expected bound, because SQLite degrades slowly and then suddenly. | Embedded failures announce themselves as "the app got slow" months early. | [team] own judgement | judgement | JDG | active |

## 4. Anti-patterns (do not)

- Relying on FKs without the per-connection pragma (SQLT-1).
- Copying the `.db` file as "backup" while the app runs (SQLT-3, SQLT-7).
- Retrying SQLITE_BUSY in a loop instead of serialising writers (SQLT-5).
- Committing a test/dev database "so the fixture is ready" (SQLT-3, PRIVACY_STANDARD).

## 5. Compliance checklist

- [ ] Pragma test asserts foreign_keys + busy_timeout per connection (SQLT-1).
- [ ] WAL set where multi-connection (SQLT-2).
- [ ] db file gitignored; path from config (SQLT-3).
- [ ] Migrations apply cleanly to an empty file (SQLT-4).
- [ ] Restore test for the backup path (SQLT-7).

## 6. Sources, and judgement maturation

Read to their end: SQLite documentation pages "Foreign Keys", "When To Call" pragma notes, "Write Ahead
Logging", and the online backup API page. The full SQL language reference was not read. No employer
document was consulted.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| SQLT-5 | partly — a concurrency smoke test with parallel writers can prove serialisation | project test suite | 2027-06-30 |
| SQLT-6 | no — encryption choice is per-project judgement | none | none, permanent |
| SQLT-8 | partly — a size-threshold check in a maintenance job | ops runbook | 2027-09-30 |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR; a removed or reversed one, or a changed ID, is MAJOR; a wording fix
is PATCH. A new automated checker for an existing rule is MINOR; a raised enforcement level is MAJOR.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2027-01-01 | First version. |