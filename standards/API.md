# API standard

> **Status:** v1.0.0 · applies to every HTTP API of mine

| ID | Rule | Why | Enforced by |
|----|------|-----|-------------|
| API-1 | Validate the whole request before acting on any of it; a request is accepted whole or rejected whole. | A half-applied request leaves state nobody can reason about. | tests |
| API-2 | Status codes mean what they say: 400 malformed, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict, 422 valid shape but refused, 5xx only for our fault. | Clients branch on the code; a wrong one breaks their retry logic. | tests |
| API-3 | An error body names the field and the problem and carries a stable machine code, never a stack trace or internal detail. | A caller can fix a request it can understand, and a stack trace is a leak. | tests |
| API-4 | A write that a client may retry is idempotent: it takes an idempotency key, or the operation is naturally repeatable. | Networks retry; a double charge is a bug. | tests |
| API-5 | The contract is published (OpenAPI) and generated from the code or tested against it, never hand-kept beside it. | A contract that can drift will. | CI contract check |
| API-6 | A breaking change gets a new version path or header; additive changes do not. | Clients upgrade on their schedule, not ours. | review |
| API-7 | A list endpoint paginates, with a default and a maximum page size. | An unbounded list is an outage waiting for a big customer. | tests |

## Checklist
- [ ] Whole-request validation (API-1)
- [ ] Error bodies leak nothing (API-3)
- [ ] Retried writes are idempotent (API-4)
- [ ] Contract generated and checked (API-5)

## Change history
| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
