# Observability Standard

> **Status:** v2.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every application of mine that runs as a service
> **Last updated:** 2026-12-13
> **Cites:** LOGGING_STANDARD v2.0.0

---

## 1. Purpose & scope

This standard governs how a running service shows its health and behaviour: liveness and readiness checks, metrics,
the correlation id, alerts, objectives, and the review after an incident.

It does not govern what a log line contains (`LOGGING_STANDARD`), how errors are handled in the code
(`ERROR_HANDLING_STANDARD`), or how a deploy is rolled back (`CI_CD_STANDARD`).

## 2. Principles

1. A service says whether it is alive, and separately whether it can serve.
2. An alert is about what a user would feel, and always says what to do next.
3. One request must be followable across services.
4. After an incident the cause is fixed, not the person.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| OBSV-1 | A service exposes a liveness check (process is up) and a readiness check (it can serve: dependencies reachable). They are separate endpoints. | Restarting a service because a dependency is down makes it worse. | [vendor] Kubernetes documentation, probes | unit tests | JDG | active |
| OBSV-2 | Readiness reports each dependency's state, not only an overall yes or no. | "Not ready" without a reason sends you to the logs first. | [team] own practice | unit tests | JDG | active |
| OBSV-4 | A correlation id is accepted or generated at the edge, passed to every downstream call, and present in every log line. | One request must be followable across services. | [industry] W3C Trace Context | unit tests | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| OBSV-3 | Every service emits request count, error rate and latency (percentiles, not only the average) per route. | These three answer "is it working and is it fast". | [industry] Google SRE Book, Monitoring Distributed Systems | judgement | JDG | active |
| OBSV-5 | An alert fires on a symptom a user would feel (errors, latency, nothing arriving), not on a cause (CPU 80%), and each alert links to what to do. | An alert nobody can act on is noise. | [industry] Google SRE Book, Monitoring Distributed Systems | judgement | JDG | active |
| OBSV-6 | Every alert that fired and needed no action is fixed or removed within the week. | Alert fatigue hides the real one. | [industry] Google SRE Book, Monitoring Distributed Systems | judgement | JDG | active |
| OBSV-7 | Each service states an objective (for example 99.5% of requests succeed in 500 ms) in its README, and the dashboard shows it. | "Good enough" needs a number. | [industry] Google SRE Book, Service Level Objectives | judgement | JDG | active |
| OBSV-8 | After an incident, write down what happened, why, and what changes; fix the cause, not the person. | The same failure returns until the cause is removed. | [industry] Google SRE Book, Postmortem Culture | judgement | JDG | active |

## 4. Anti-patterns (do not)

- One `/health` endpoint that restarts the service when the database is down (OBSV-1).
- "Not ready" with no reason (OBSV-2).
- Reporting only average latency (OBSV-3).
- A request that loses its correlation id at the first outbound call (OBSV-4).
- An alert on CPU with no runbook link (OBSV-5).
- A noisy alert that everyone mutes (OBSV-6).
- "Fast enough" with no number (OBSV-7).
- An incident closed with no written cause (OBSV-8).

## 5. Compliance checklist

- [ ] Separate liveness and readiness (OBSV-1)
- [ ] Readiness lists each dependency (OBSV-2)
- [ ] Correlation id accepted or generated at the edge and passed on (OBSV-4)

## 6. Sources, and judgement maturation

No source named above was read to its end for this standard; each is a pointer to where the idea comes from, so
every Basis is JDG until one is read and the row says so.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| OBSV-3 | Partly: a test can scrape the metrics endpoint for the three series. | none | none |
| OBSV-5 | Partly: a check that every alert rule carries a link annotation. | none | none |
| OBSV-6 | Partly: a report of alerts that fired and were closed with no action. | none | none |
| OBSV-7 | Partly: a check that the README names an objective. | none | none |
| OBSV-8 | No: whether the cause was found is a judgement. | none | none, permanent |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR, a removed or reversed one or a changed ID is MAJOR, a wording fix is PATCH.

**ID mapping (2.0.0):** `OBS-n` became `OBSV-n`, same number for every n; no rule was renumbered.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 2.0.0 | 2026-12-13 | Aligned to the standard template format: file renamed `OBSERVABILITY_STANDARD.md`, IDs `OBS-n` became `OBSV-n`, seven-column rule tables, header, `Cites:` line, purpose, principles, anti-patterns, maturation. Rule text unchanged. |
