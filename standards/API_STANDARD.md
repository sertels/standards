# API Standard

> **Status:** v2.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every HTTP API of mine
> **Last updated:** 2026-12-13
> **Cites:** none

---

## 1. Purpose & scope

This standard governs the HTTP interface an application of mine exposes: validation, status codes, error bodies,
idempotency, the published contract, versioning, limits and what a response may reveal.

It does not govern how errors are raised or retried inside the code (`ERROR_HANDLING_STANDARD`), who may call
an endpoint (`SECURITY_STANDARD`), or how the database is shaped (`DATABASE_STANDARD`).

## 2. Principles

1. A request is accepted whole or rejected whole.
2. A client can only act on what the response tells it, so status codes and error bodies are part of the contract.
3. The contract is generated from the code or tested against it; a hand-kept copy drifts.
4. A change that breaks a client is versioned; one that does not breaks nothing.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| APIS-1 | Validate the whole request before acting on any of it; a request is accepted whole or rejected whole. | A half-applied request leaves state nobody can reason about. | [team] own practice | unit tests | JDG | active |
| APIS-2 | Status codes mean what they say: 400 malformed, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict, 422 valid shape but refused, 5xx only for our fault. | Clients branch on the code; a wrong one breaks their retry logic. | [industry] RFC 9110 §15 | unit tests | JDG | active |
| APIS-3 | An error body names the field and the problem and carries a stable machine code, never a stack trace or internal detail. | A caller can fix a request it can understand, and a stack trace is a leak. | [industry] RFC 9457 (problem details) | unit tests | JDG | active |
| APIS-4 | A write that a client may retry is idempotent: it takes an idempotency key, or the operation is naturally repeatable. | Networks retry; a double charge is a bug. | [industry] RFC 9110 §9.2.2 | unit tests | JDG | active |
| APIS-5 | The contract is published (OpenAPI) and generated from the code or tested against it, never hand-kept beside it. | A contract that can drift will. | [industry] OpenAPI Specification | CI contract check | JDG | active |
| APIS-7 | A list endpoint paginates, with a default and a maximum page size. | An unbounded list is an outage waiting for a big customer. | [team] own practice | unit tests | JDG | active |
| APIS-8 | Names are consistent: plural nouns for collections, one casing for fields, ISO 8601 for dates, ISO 4217 for currency, money as integer minor units. | Every inconsistency is a bug in some client. | [industry] ISO 8601, ISO 4217 | contract linter (e.g. Spectral) | JDG | active |
| APIS-9 | A request has a size limit and a rate limit; an exceeded limit returns 413 or 429 with a `Retry-After`. | One client must not be able to take the service down. | [industry] RFC 6585 §4 | unit tests | JDG | active |
| APIS-11 | Responses never reveal more than the caller may see: fields are chosen, not the whole database row serialised. | Adding a column must not leak it. | [industry] OWASP API Security Top 10 | unit tests | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| APIS-6 | A breaking change gets a new version path or header; additive changes do not. | Clients upgrade on their schedule, not ours. | [team] own practice | judgement | JDG | active |
| APIS-10 | Deprecation is announced in a header and in the changelog, with a removal date, and the old version stays until then. | A client can plan only against a date. | [industry] RFC 8594 (Sunset header) | judgement | JDG | active |
| APIS-12 | Long work returns 202 with a status resource instead of holding the connection open. | Proxies and clients time out on their own schedule. | [industry] RFC 9110 §15.3.3 | judgement | JDG | active |

## 4. Anti-patterns (do not)

- A 200 with an error inside the body (APIS-2).
- Serialising the database row as the response (APIS-11).
- An OpenAPI file written by hand and never compared with the code (APIS-5).
- An endpoint that returns every row (APIS-7).
- A POST that charges twice when the client retries (APIS-4).
- Removing an old version without announcing the date (APIS-10).

## 5. Compliance checklist

- [ ] Whole-request validation (APIS-1)
- [ ] Status codes as defined (APIS-2)
- [ ] Error bodies leak nothing (APIS-3)
- [ ] Retried writes are idempotent (APIS-4)
- [ ] Contract generated and checked (APIS-5)
- [ ] Lists paginated (APIS-7)
- [ ] Naming and formats consistent (APIS-8)
- [ ] Size and rate limits (APIS-9)
- [ ] Responses choose their fields (APIS-11)

## 6. Sources, and judgement maturation

No source named above was read to its end for this standard; each is a pointer to where the idea comes from, so
every Basis is JDG until one is read and the row says so.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| APIS-6 | Partly: a contract diff tool can flag a breaking change. | none | none |
| APIS-10 | Partly: a test can look for the deprecation header. | none | none |
| APIS-12 | No: whether work is "long" is a decision. | none | none, permanent |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR, a removed or reversed one or a changed ID is MAJOR, a wording fix is PATCH.

**ID mapping (2.0.0):** `API-n` became `APIS-n`, same number for every n; no rule was renumbered.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 1.1.0 | 2026-12-12 | Rules 8 to 12 added (naming, limits, deprecation, no over-sharing, long work). |
| 2.0.0 | 2026-12-13 | Aligned to the standard template format: file renamed `API_STANDARD.md`, IDs `API-n` became `APIS-n`, seven-column rule tables, header, purpose, principles, anti-patterns, maturation. Rule text unchanged. |
