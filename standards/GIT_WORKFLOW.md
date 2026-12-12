# Git workflow standard

> **Status:** v1.0.0 · applies to every repository of mine

| ID | Rule | Why | Enforced by |
|----|------|-----|-------------|
| GIT-1 | `main` always builds and passes its tests; work happens on a short-lived branch (`feat/…`, `fix/…`, `chore/…`) and merges back within days. | A long branch is a merge conflict with interest. | CI on every push |
| GIT-2 | `main` is protected: no force-push, no direct push once the project has a second contributor or a deployment. | History other people built on must not change under them. | branch protection |
| GIT-3 | A commit does one thing and its message says why: a short imperative subject (≤ 72 characters), a blank line, then the reason. | `git log` is the cheapest design record there is. | commit-msg hook |
| GIT-4 | Stage files by name; never `git add -A` or `git add .` without reading `git status`. | Blanket staging is how secrets and build output get committed. | review |
| GIT-5 | Never rewrite a commit that has been pushed and shared (amend, rebase, force-push); fix forward with a new commit. | A rewritten shared commit forks everyone's history. | branch protection |
| GIT-6 | `.gitignore` covers build output, local config, logs and editor files before the first commit; generated files are not committed. | A file that is ignored late is already in history. | review |
| GIT-7 | A release is a tag (`vMAJOR.MINOR.PATCH`) on a commit that passed CI, with the changelog entry in the same commit. | A version number must point at exactly one tree. | CI release job |
| GIT-8 | A large binary or a dataset does not go into git; it lives in artefact storage and the repo holds a pointer. | Git never forgets, and a clone gets slower for ever. | pre-commit size check |

## Checklist
- [ ] `main` protected, CI green before merge (GIT-1, GIT-2)
- [ ] Commits explain why; staged by name (GIT-3, GIT-4)
- [ ] `.gitignore` in place before the first commit (GIT-6)
- [ ] Release is a tag with its changelog entry (GIT-7)

## Change history
| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
