# Privacy Standard

> **Status:** v1.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every project of mine that processes personal data
> **Last updated:** 2027-01-01
> **Cites:** SECURITY_STANDARD v2.0.1, LOGGING_STANDARD v2.0.1, DATABASE_STANDARD v2.0.0

---

## 1. Purpose & scope

This standard governs personal data in my projects: what is collected, why, how long it is kept, how it is
deleted, and where it must not appear (logs, analytics, test data). It does not govern access control mechanics
(`SECURITY_STANDARD`), how the data is stored in the schema (`DATABASE_STANDARD`), or log hygiene itself
(`LOGGING_STANDARD`) — it says what those must protect.

Personal data here means any data that identifies a person or could reasonably identify one: name, contact,
device id, location, health data, identifiers linkable to a person.

## 2. Principles

1. Collect the least that does the job; a field without a purpose is a liability.
2. Every piece of personal data has a reason and an expiry date, written down.
3. Delete means delete: from the live store, the backups' reach, and the logs.
4. Development environments never see real personal data.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| PRIV-1 | A project that processes personal data keeps a `docs/privacy.md` listing every personal data field with its purpose and retention period. | Undocumented fields cannot be reviewed, minimised or deleted on time. | [industry] data-minimisation and purpose-limitation principles (GDPR Art. 5 as general practice) | CI checks the file exists when the project declares personal data | JDG | active |
| PRIV-2 | Personal data never appears in log output: no identifiers, names, locations or health fields, in any level. | Logs leak: they are shipped, stored long, and read by tools nobody vetted. | [industry] log-scrubbing practice; see LOGGING_STANDARD | a test that runs a representative flow and greps the log output for known sample values | JDG | active |
| PRIV-3 | Retention is enforced by code, not by intention: an expiry job or TTL deletes personal data past its documented period, and a test proves it. | Data kept past its reason is the breach that never made headlines. | [industry] storage-limitation principle (GDPR Art. 5 as general practice) | scheduled deletion job + test | JDG | active |
| PRIV-4 | The personal data file/db/test fixtures in the repo contain synthetic data only; a secret-scan-class check rejects realistic-looking real records. | Real data in a repo is unrecoverable once pushed. | [team] own practice | pre-commit/pre-push secret-style scan extended to fixture patterns | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| PRIV-5 | A third-party analytics, crash or tracking SDK is added only with a documented purpose, and the collection is disclosed where the app runs. | Every third party is a data processor I must be able to explain. | [team] own judgement | judgement | JDG | active |
| PRIV-6 | A deletion path exists for every collected personal data type: user-initiated deletion or expiry, and it is documented in `docs/privacy.md`. | "We'll delete it later" is how retention becomes permanent. | [industry] right-to-erasure practice (GDPR Art. 17 as general practice) | judgement | JDG | active |
| PRIV-7 | Backups containing personal data follow the same retention and deletion rules as the live store; a backup restore never resurrects expired data without a documented procedure. | Backups are the quietest data store there is. | [team] own judgement | judgement | JDG | active |
| PRIV-8 | Personal data on screen and in exports follows the same minimisation as storage: show what the current task needs, nothing else. | The screen is a copy of the database that users photograph. | [team] own judgement | judgement | JDG | active |

## 4. Anti-patterns (do not)

- Adding a field "we might need it later" without a purpose row (PRIV-1).
- Debug logging a user object and shipping it (PRIV-2).
- Deleting a row but keeping it in search index, cache and backup forever (PRIV-3, PRIV-7).
- Restoring a production dump into a developer machine (PRIV-4).

## 5. Compliance checklist

- [ ] `docs/privacy.md` present with field, purpose, retention per personal data item (PRIV-1).
- [ ] Log-scrub test passes for a representative flow (PRIV-2).
- [ ] Expiry/TTL job exists and is tested (PRIV-3).
- [ ] Fixtures synthetic; scan clean (PRIV-4).
- [ ] `docs/privacy.md` lists a deletion path per data type (PRIV-6).
- [ ] Backup retention/deletion documented (PRIV-7).

## 6. Sources, and judgement maturation

Read to their end: none in full. GDPR Article 5 and Article 17 text was read as summaries and used only as
general principle names; no employer or platform document was copied. Everything normative here is my own
tightening of general practice.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| PRIV-5 | no — SDK presence can be listed, the purpose call is human | none | none, permanent |
| PRIV-6 | partly — a test can prove a deletion endpoint/job exists, not that it covers every type | project test suite | 2027-06-30 |
| PRIV-7 | no — backup tooling differs per project | none | none, permanent |
| PRIV-8 | no — needs product judgement per screen | none | none, permanent |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR; a removed or reversed one, or a changed ID, is MAJOR; a wording fix
is PATCH. A new automated checker for an existing rule is MINOR; a raised enforcement level is MAJOR.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2027-01-01 | First version. |