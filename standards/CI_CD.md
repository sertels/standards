# CI/CD standard

> **Status:** v1.0.0 · applies to every application of mine that is built and deployed

| ID | Rule | Why | Enforced by |
|----|------|-----|-------------|
| CI-1 | Every push runs the pipeline: install from the lock file, lint, test, build. A red pipeline blocks the merge. | A check that can be skipped will be. | branch protection |
| CI-2 | The pipeline is code in the repo and runs the same commands a developer runs locally (one script or make target each). | "Works on my machine" cannot be reproduced otherwise. | review |
| CI-3 | Build once, promote the same artefact through every environment; never rebuild for production. | The tested artefact is the shipped artefact. | pipeline design |
| CI-4 | Artefacts are versioned and traceable to a commit; the running version is visible (`/version` or a log line at startup). | "What is deployed?" must have a one-second answer. | tests |
| CI-5 | Deployment is automated and repeatable; a manual step is written as a script before it is done twice. | A runbook of clicks is a runbook of mistakes. | review |
| CI-6 | Every deploy has a rollback that is tried at least once before it is needed (previous artefact, or a feature flag). | A rollback never exercised is a guess. | review |
| CI-7 | A failing pipeline is fixed or reverted first; a flaky step is repaired or removed, not retried until green. | A red build nobody trusts stops being a signal. | review |
| CI-8 | Pipeline secrets are held by the CI system, scoped to the job that needs them, and never printed. | CI logs are readable by more people than the vault. | secret scanner |

## Checklist
- [ ] Lint, test, build on every push; merge blocked when red (CI-1)
- [ ] One artefact promoted through environments (CI-3)
- [ ] Deployed version visible (CI-4)
- [ ] Rollback exists and has been tried (CI-6)

## Change history
| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
