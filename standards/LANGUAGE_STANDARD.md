# Language Standard

> **Status:** v1.0.0 · **Owner:** Sertel Sekerci · **Applies to:** every project of mine, per language used in it
> **Last updated:** 2027-01-01
> **Cites:** CODE_QUALITY_STANDARD v2.0.0, ERROR_HANDLING_STANDARD v2.0.1, MOBILE_STANDARD v1.0.0

---

## 1. Purpose & scope

This standard governs per-language style and tooling for the languages my projects actually use:
Kotlin, Python and Rust. `CODE_QUALITY_STANDARD` governs cross-language hygiene (formatter, linter, naming,
size); this standard names which tools, and the language-specific traps. A new language gets a section here
before its first commit (LANG-6).

## 2. Principles

1. One formatter, one linter, zero debates: the tool decides style, the human decides design.
2. The toolchain version is part of the repo, not part of the machine.
3. The language's sharp edges (null, mutable defaults, unwrap) are handled by types and tools, not by memory.
4. Warnings are errors: a build that tolerates warnings accumulates debt silently.

## 3. Rules (normative)

### 3.1 Machine-checkable

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| LANG-1 | Every language in a repo has exactly one formatter and one linter configured in the repo, and CI fails on any formatting or lint violation. | Unconfigured style is decided by whoever commits last. | [team] own practice | CI format/lint step | JDG | active |
| LANG-2 | Kotlin: nullability is expressed in types; `!!` is banned outside test code; async uses coroutines/Flow, never blocking the main thread (see MOBILE_STANDARD). | `!!` moves an NPE from compile time to 03:00. | [vendor] Kotlin coding conventions (kotlinlang.org/docs/coding-conventions) | detekt rule `UnsafeCallOnNullableType` + ktlint | JDG | active |
| LANG-3 | Python: every public function has type hints; the project runs ruff (lint + format) and mypy in CI; mutable default arguments are banned. | Hints are the API doc that the tool checks. | [vendor] ruff/mypy documentation; Python data model (mutable defaults) | ruff + mypy CI step | JDG | active |
| LANG-4 | Rust: `cargo fmt` and `cargo clippy -- -D warnings` are green in CI; library code returns `Result`/`Option` instead of `unwrap`/`expect` outside examples and tests. | A panic in library code is a denial of service handed to the caller. | [vendor] Rust API guidelines (rust-lang.github.io/api-guidelines) | rustfmt + clippy CI step | JDG | active |
| LANG-5 | The toolchain is pinned in the repo: Gradle wrapper committed (Kotlin/Java), `.python-version` + locked deps (Python), `rust-toolchain.toml` (Rust). | "Works on my machine" starts with the compiler version. | [team] own practice | CI uses the pinned wrapper/toolchain file | JDG | active |
| LANG-6 | A language not listed in §3.1 gets a section here (tools, traps, pinned version) before its first commit in a repo. | An unruled language imports someone else's defaults silently. | [team] own practice | review | JDG | active |

### 3.2 Judgement

| ID | Rule | Why | Source | Enforced by | Basis | Status |
|---|---|---|---|---|---|---|
| LANG-7 | Warnings from the language's own compiler are treated as errors in CI once the codebase is clean of them. | Warning debt compounds at the speed of every build. | [team] own judgement | judgement | JDG | active |
| LANG-8 | Errors are modelled with the language's idiomatic type (sealed class/result in Kotlin, exceptions with context in Python per ERROR_HANDLING_STANDARD, `thiserror` in Rust); error strings are not parsed as control flow. | Parsed error strings break at the first rewording. | [team] own judgement | judgement | JDG | active |
| LANG-9 | Global mutable state is avoided; dependencies are injected or passed, so tests do not need order. | Shared mutable state makes tests flaky by construction. | [team] own judgement | judgement | JDG | active |

## 4. Anti-patterns (do not)

- `!!` to silence the compiler (LANG-2).
- `def f(items=[])` (LANG-3).
- `.unwrap()` in a library to "keep it simple" (LANG-4).
- Relying on the machine's installed interpreter/SDK instead of the pinned one (LANG-5).

## 5. Compliance checklist

- [ ] Formatter + linter configured per language, CI green (LANG-1).
- [ ] detekt/ktlint, ruff/mypy, fmt/clippy steps per language present (LANG-2..4).
- [ ] Wrapper / `.python-version` / `rust-toolchain.toml` committed (LANG-5).
- [ ] New language has a LANG section before first use (LANG-6).

## 6. Sources, and judgement maturation

Read to their end: Kotlin coding conventions page (kotlinlang.org), Rust API guidelines (selected
chapters: C-*, error handling). ruff and mypy documentation read as current tool docs. No employer
document was consulted; Go and Java were listed as candidates and are not covered until LANG-6 forces it.

| ID | Checker feasible? | Backlog item | Target date |
|---|---|---|---|
| LANG-7 | yes — compiler warnings-as-errors is a flag | project-skeleton CI | 2027-03-31 |
| LANG-8 | no — modelling choice is review | none | none, permanent |
| LANG-9 | partly — detekt has a global-scope rule set | project-skeleton CI | 2027-06-30 |

## 7. Versioning & change history

`MAJOR.MINOR.PATCH`. A new obligation is MINOR; a removed or reversed one, or a changed ID, is MAJOR; a wording fix
is PATCH. A new automated checker for an existing rule is MINOR; a raised enforcement level is MAJOR.

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2027-01-01 | First version: Kotlin, Python, Rust. |