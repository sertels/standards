# Observability standard

> **Status:** v1.0.0 · applies to every application of mine that runs as a service

| ID | Rule | Why | Enforced by |
|----|------|-----|-------------|
| OBS-1 | A service exposes a liveness check (process is up) and a readiness check (it can serve: dependencies reachable). They are separate endpoints. | Restarting a service because a dependency is down makes it worse. | tests |
| OBS-2 | Readiness reports each dependency's state, not only an overall yes or no. | "Not ready" without a reason sends you to the logs first. | tests |
| OBS-3 | Every service emits request count, error rate and latency (percentiles, not only the average) per route. | These three answer "is it working and is it fast". | review, dashboard |
| OBS-4 | A correlation id is accepted or generated at the edge, passed to every downstream call, and present in every log line. | One request must be followable across services. | tests |
| OBS-5 | An alert fires on a symptom a user would feel (errors, latency, nothing arriving), not on a cause (CPU 80%), and each alert links to what to do. | An alert nobody can act on is noise. | review |
| OBS-6 | Every alert that fired and needed no action is fixed or removed within the week. | Alert fatigue hides the real one. | review |
| OBS-7 | Each service states an objective (for example 99.5% of requests succeed in 500 ms) in its README, and the dashboard shows it. | "Good enough" needs a number. | review |
| OBS-8 | After an incident, write down what happened, why, and what changes; fix the cause, not the person. | The same failure returns until the cause is removed. | review |

## Checklist
- [ ] Separate liveness and readiness (OBS-1, OBS-2)
- [ ] Rate, errors, latency per route (OBS-3)
- [ ] Correlation id end to end (OBS-4)
- [ ] Alerts on symptoms, with a next step (OBS-5)

## Change history
| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
