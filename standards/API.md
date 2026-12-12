# API standard

> **Status:** v1.1.0 · applies to every HTTP API of mine

| ID | Rule | Why | Enforced by |
|----|------|-----|-------------|
| API-1 | Validate the whole request before acting on any of it; a request is accepted whole or rejected whole. | A half-applied request leaves state nobody can reason about. | tests |
| API-2 | Status codes mean what they say: 400 malformed, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict, 422 valid shape but refused, 5xx only for our fault. | Clients branch on the code; a wrong one breaks their retry logic. | tests |
| API-3 | An error body names the field and the problem and carries a stable machine code, never a stack trace or internal detail. | A caller can fix a request it can understand, and a stack trace is a leak. | tests |
| API-4 | A write that a client may retry is idempotent: it takes an idempotency key, or the operation is naturally repeatable. | Networks retry; a double charge is a bug. | tests |
| API-5 | The contract is published (OpenAPI) and generated from the code or tested against it, never hand-kept beside it. | A contract that can drift will. | CI contract check |
| API-6 | A breaking change gets a new version path or header; additive changes do not. | Clients upgrade on their schedule, not ours. | review |
| API-7 | A list endpoint paginates, with a default and a maximum page size. | An unbounded list is an outage waiting for a big customer. | tests |
| API-8 | Names are consistent: plural nouns for collections, one casing for fields, ISO 8601 for dates, ISO 4217 for currency, money as integer minor units. | Every inconsistency is a bug in some client. | contract lint |
| API-9 | A request has a size limit and a rate limit; an exceeded limit returns 413 or 429 with a `Retry-After`. | One client must not be able to take the service down. | tests |
| API-10 | Deprecation is announced in a header and in the changelog, with a removal date, and the old version stays until then. | A client can plan only against a date. | review |
| API-11 | Responses never reveal more than the caller may see: fields are chosen, not the whole database row serialised. | Adding a column must not leak it. | tests |
| API-12 | Long work returns 202 with a status resource instead of holding the connection open. | Proxies and clients time out on their own schedule. | review |

## Checklist
- [ ] Whole-request validation (API-1)
- [ ] Error bodies leak nothing (API-3)
- [ ] Retried writes are idempotent (API-4)
- [ ] Contract generated and checked (API-5)

## Change history
| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 1.1.0 | 2026-12-12 | API-8 to API-12 added (naming, limits, deprecation, no over-sharing, long work). |
