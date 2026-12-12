# Documentation standard

> **Status:** v1.1.0 · applies to every application of mine

| ID | Rule | Why | Enforced by |
|----|------|-----|-------------|
| DOC-1 | Every repository has a README of one screen: what it is, how to run it, how to test it, where the rest lives. | The first reader is you in six months. | review |
| DOC-2 | A fact has one home; everywhere else links to it and does not restate it. | A second copy is a second place to forget to edit. | review |
| DOC-3 | A rule or requirement with an id (`V-1`, `B-2`) is written in full only in the spec; other documents cite the id. | The copy nobody edits keeps reading as current. | a test that fails on a rule id defined outside the spec |
| DOC-4 | Docs change in the same commit as the behaviour. | Docs written later are written wrong, or never. | review |
| DOC-5 | A decision that costs something to reverse gets a short record (context, decision, consequences), one file each, and an accepted record is replaced, not edited. | The reason is the part that gets lost. | review |
| DOC-6 | A "cannot" or "does not" claim carries the date it was checked. | Capabilities change; an undated claim ages silently. | review |
| DOC-7 | Every standard and public document keeps a change history with a version, a date, and what changed. | A reader can tell what moved since they last read it. | review |
| DOC-8 | The README's run and test commands are executed in CI or by a script, so they cannot rot. | The first command a reader tries must work. | CI job |
| DOC-9 | Every setting, endpoint and exit code a user can meet is documented where they will look for it (see CFG-2, API-5). | Undocumented behaviour is behaviour nobody can rely on. | review |
| DOC-10 | A runbook per service: how to start, stop, roll back, and the first three things to check when it fails. | The person on call at 3 a.m. is not the person who wrote it. | review |
| DOC-11 | Write for one named reader in plain sentences; define a term at first use; a diagram is kept as text (Mermaid) in the repo. | A picture that cannot be diffed goes stale. | review |

## Checklist
- [ ] README fits one screen (DOC-1)
- [ ] No fact has two homes (DOC-2, DOC-3)
- [ ] Docs changed with the behaviour (DOC-4)

## Change history
| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-12-12 | First version. |
| 1.1.0 | 2026-12-12 | DOC-8 to DOC-11 added (README commands tested, user-facing facts, runbook, plain writing). |
