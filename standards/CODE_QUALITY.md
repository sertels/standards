# Code quality standard

> **Status:** v1.0.0 · applies to every application of mine, any language

| ID | Rule | Why | Enforced by |
|----|------|-----|-------------|
| CQ-1 | One formatter and one linter per language, configured in the repo and run in CI; style is never discussed in review. | Time spent on style is time not spent on logic. | CI format and lint check |
| CQ-2 | Names say what a thing is or does; no abbreviations that need a legend; booleans read as questions (`isActive`). | Code is read ten times for each time it is written. | review |
| CQ-3 | A function does one thing and fits on a screen; nesting deeper than three levels is a sign to extract. | Small units can be tested and understood alone. | linter complexity limit |
| CQ-4 | No duplicated logic past the second copy; extract on the third. | Premature sharing couples things that merely look alike. | review |
| CQ-5 | A comment explains why, never what; commented-out code is deleted (git remembers). | The code says what; only a person knows why. | review |
| CQ-6 | No magic numbers or strings: a named constant or a setting, with its unit in the name (`timeoutSeconds`). | A bare 30 does not say seconds or minutes. | linter |
| CQ-7 | Public interfaces have types; a `TODO` carries a reason and an owner or date, or becomes an issue. | An untracked TODO is a permanent one. | linter |
| CQ-8 | Every change is read by someone or something else before merge: a person, or for solo work, my own diff read once after a break. | The author is the worst reader of the author's code. | review |
| CQ-9 | Dead code, unused dependencies and unused flags are deleted when found. | What is kept must be maintained. | linter |

## Checklist
- [ ] Formatter and linter in the repo and in CI (CQ-1)
- [ ] Constants named, with units (CQ-6)
- [ ] TODOs tracked (CQ-7)
- [ ] Diff reviewed before merge (CQ-8)

## Change history
| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
