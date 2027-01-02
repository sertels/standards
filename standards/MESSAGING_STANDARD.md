# Messaging Standard

> **Status:** v1.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every project of mine that produces or consumes from a message queue or stream
> **Last updated:** 2027-01-01
> **Cites:** ERROR_HANDLING_STANDARD v2.0.1, LOGGING_STANDARD v2.0.1, HEALTH_READINESS_STANDARD v3.0.0, DATABASE_STANDARD v2.0.0, PRIVACY_STANDARD v1.0.0

---

## 1. Purpose & scope

This standard governs consuming from (and publishing to) message queues and streams: ordering, retries,
poison messages, schema evolution and lag. It is technology-neutral (RabbitMQ, Kafka, or any broker); it
does not govern the API that triggers a publish (`API_STANDARD`) or error-handling mechanics in general
(`ERROR_HANDLING_STANDARD`, which still applies in full).

## 2. Principles

1. Delivery is at-least-once by default; design for duplicates, not against them.
2. A message that fails forever must leave the hot path, not loop on it.
3. The consumer owns its idempotency: the broker cannot know what "applied" means for my side effect.
4. Lag is the truth about a consumer; everything else is opinion.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| MSG-1 | Every consumer is idempotent: it deduplicates by message id or a natural key, and a test delivers the same message twice and asserts one effect. | At-least-once means the same message arrives twice; without dedup the side effect happens twice. | [industry] at-least-once delivery semantics (broker docs generally) | duplicate-delivery test per consumer | JDG | active |
| MSG-2 | The message is acknowledged only after the side effect is committed, never before. | Ack-before-commit turns every crash into a lost message. | [industry] see ERRH retry/ack guidance | code review + a crash-injection test on the main consumer | JDG | active |
| MSG-3 | Retries are bounded with backoff; after the bound the message goes to a dead-letter queue, and the DLQ depth is an alerting metric (see HEALTH_READINESS_STANDARD). | An unbounded retry loop is a distributed outage generator. | [industry] DLQ pattern (broker docs generally) | DLQ alert configured; test that a permanently failing message lands in the DLQ | JDG | active |
| MSG-4 | Consumer lag (or unacked depth) is exported as a metric and alerts above a documented threshold. | A silently stuck consumer is invisible until the backlog is the incident. | [team] own practice; see HEALTH_READINESS_STANDARD | metric + alert rule | JDG | active |
| MSG-5 | Message payloads and headers carry no secrets and no personal data beyond what the consuming feature documents (see PRIVACY chain via LOGGING_STANDARD); a scan covers published samples. | Queues are copied, logged and debugged by more people than the database. | [team] own practice | payload sample scan in CI | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| MSG-6 | Message schemas are versioned: consumers ignore unknown fields, and a producer and consumer of different versions run at the same time during every deploy. | Deploys are not instantaneous; two versions share one queue (see DBC-2 reasoning). | [industry] schema evolution practice (Avro/Protobuf guidance generally) | judgement | JDG | active |
| MSG-7 | Where order matters, order is guaranteed by a partition/queue key and the consumer tolerates or documents out-of-order arrival; "we assumed order" is not a design. | Brokers guarantee order only within a partition, and rebalances break it anyway. | [vendor] partition-ordering semantics (Kafka/RabbitMQ docs) | judgement | JDG | active |
| MSG-8 | A poison-message replay procedure exists in the runbook: how the DLQ is inspected, fixed-forward or requeued, and who is allowed to run it. | A DLQ without a procedure is a graveyard. | [team] own judgement | judgement | JDG | active |
| MSG-9 | Consumer side effects are recorded with the message id (processed table or log) so duplicates and replays are traceable after the fact. | Without a trace, "did we process this?" is answered by hope. | [team] own judgement | judgement | JDG | active |

## 4. Anti-patterns (do not)

- Acking on receive, processing after (MSG-2).
- `while True: retry()` on a message that will never succeed (MSG-3).
- Assuming global order across partitions (MSG-7).
- Shipping a credential "in the headers, it's internal anyway" (MSG-5).

## 5. Compliance checklist

- [ ] Duplicate-delivery test per consumer (MSG-1).
- [ ] Ack-after-commit verified by crash injection (MSG-2).
- [ ] Bounded retries + DLQ + DLQ alert (MSG-3).
- [ ] Lag metric + threshold alert (MSG-4).
- [ ] Payload scan clean (MSG-5).
- [ ] DLQ replay procedure in the runbook (MSG-8).

## 6. Sources, and judgement maturation

Read to their end: none in full — broker-specific docs (RabbitMQ, Kafka) were read as current guidance for
the patterns named, not to their last line. All rules are my own tightening of general queue practice; no
employer document was consulted.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| MSG-6 | partly — a contract test with old/new payload fixtures | project-skeleton test suite | 2027-06-30 |
| MSG-7 | no — ordering design is per-flow judgement | none | none, permanent |
| MSG-8 | no — a runbook page, checked by review | project runbook template | 2027-03-31 |
| MSG-9 | partly — a test can assert the trace row is written | project test suite | 2027-06-30 |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR; a removed or reversed one, or a changed ID, is MAJOR; a wording fix
is PATCH. A new automated checker for an existing rule is MINOR; a raised enforcement level is MAJOR.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2027-01-01 | First version. |