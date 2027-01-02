# Mobile Standard

> **Status:** v1.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every native mobile application of mine (currently Android/Kotlin)
> **Last updated:** 2027-01-01
> **Cites:** SECURITY_STANDARD v2.0.1, LOGGING_STANDARD v2.0.1, TESTING_STANDARD v2.0.0, GIT_WORKFLOW_STANDARD v2.0.0, PRIVACY_STANDARD v1.0.0

---

## 1. Purpose & scope

This standard governs native mobile apps: lifecycle, permissions, offline behaviour, crashes, and store
releases. It does not govern the backend the app talks to (`API_STANDARD`), secret handling in general
(`SECURITY_STANDARD`), or release tagging mechanics (`GIT_WORKFLOW_STANDARD`) — it names the mobile-specific
additions to them.

## 2. Principles

1. The device loses network, battery and memory at any moment; the app's honest mode is offline.
2. A permission is a promise to the user; ask late, explain first, degrade on no.
3. The store is a deployment target with a review board and no rollback button for users who stay offline.
4. What cannot be undone for the user (data loss, wrong sync) must be designed out, not patched later.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| MOB-1 | The manifest declares only permissions the app demonstrably uses; each declared permission has one line of justification in the README, and CI fails when manifest and README lists diverge. | Permission sprawl is the first thing a reviewer and a user distrust. | [team] own practice | CI script diffing manifest permissions against the README list | JDG | active |
| MOB-2 | No secret (API key, signing material beyond the release keystore config, token) is present in source, resources or build output; CI secret-scans the repo and the built artefact. | An APK is a zip anyone can open. | [industry] OWASP Mobile Top 10 (M1: improper platform usage) | CI secret scan on source + artefact | JDG | active |
| MOB-3 | versionCode increases monotonically and every store release is tagged in git with the same version in the tag and the CHANGELOG. | Two builds with the same versionCode cannot be told apart by the store or by a user's bug report. | [vendor] Android versioning guidance (developer.android.com) | CI checks tag/version/CHANGELOG agreement at release | JDG | active |
| MOB-4 | targetSdkVersion is within 12 months of the latest released Android SDK; a stale target is a tracked backlog item, not a surprise at store upload time. | Stores reject old targets and old targets lose OS security fixes. | [vendor] Google Play target API level policy | CI check against the current SDK release date | JDG | active |
| MOB-5 | No work that can take more than one frame runs on the main thread; lint/detekt threads rule or StrictMode in debug builds fails the build on a violation. | ANRs are the most visible failure an app has. | [vendor] Android performance guidance (developer.android.com) | StrictMode (debug) + lint/detekt | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| MOB-6 | Core reads work offline from a local store; network operations are queued and retried with backoff, and the UI says so honestly instead of spinning forever. | Mobile means intermittent by default. | [industry] offline-first pattern | judgement | JDG | active |
| MOB-7 | A runtime permission is requested only in the flow that needs it, after an explanation of why; denial degrades the feature, never the whole app. | Asking at launch trains users to deny everything. | [team] own judgement | judgement | JDG | active |
| MOB-8 | Crash reports carry app version, OS version and device model, and no personal data (PRIVACY_STANDARD governs what must never reach a log or a report). | A crash without context is a rumour. | [team] own judgement | judgement | JDG | active |
| MOB-9 | State survives process death and configuration change: anything the user entered or the app computed is restorable, and a test covers the kill-and-return path for the main flows. | Android kills apps constantly; users notice every lost field. | [vendor] Android process lifecycle guidance | judgement | JDG | active |
| MOB-10 | A store release goes through one internal install (sideload or internal track) on a real device before the public track. | Emulators pass what real devices fail. | [team] own judgement | judgement | JDG | active |

## 4. Anti-patterns (do not)

- Requesting all permissions at first launch (MOB-7).
- Caching "for later" with no eviction and no offline story (MOB-6).
- Logging the full user record in a crash report (MOB-8).
- Bumping versionName but not versionCode, or shipping a tag that matches neither (MOB-3).

## 5. Compliance checklist

- [ ] Manifest permissions == README justification list, CI-checked (MOB-1).
- [ ] CI secret scan over source and artefact clean (MOB-2).
- [ ] Release tag == versionCode == CHANGELOG entry (MOB-3).
- [ ] targetSdk current or a tracked backlog item (MOB-4).
- [ ] StrictMode/detekt main-thread rule green (MOB-5).
- [ ] Kill-and-return test for main flows (MOB-9).

## 6. Sources, and judgement maturation

Read to their end: OWASP Mobile Top 10 (2016 listing, used for the M1 reference only). Android developer
documentation pages on versioning, target API policy and process lifecycle were read as current guidance,
not to their last line. No employer document was consulted.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| MOB-6 | partly — a connectivity-off smoke test can prove reads work, not that every operation queues | project-skeleton test suite | 2027-06-30 |
| MOB-7 | no — flow-level UX judgement | none | none, permanent |
| MOB-8 | partly — a crash-payload test can assert the field list | project test suite | 2027-09-30 |
| MOB-9 | partly — Espresso/UI-test can cover the main flows only | project test suite | 2027-06-30 |
| MOB-10 | no — a human installs it | none | none, permanent |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR; a removed or reversed one, or a changed ID, is MAJOR; a wording fix
is PATCH. A new automated checker for an existing rule is MINOR; a raised enforcement level is MAJOR.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2027-01-01 | First version. |