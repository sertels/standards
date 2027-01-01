# AGENTS.md

This repo is Sertel Sekerci's personal standards: `standards/<AREA>_STANDARD.md` (one file per area),
`standards/STANDARD_TEMPLATE.md` (the shape every standard follows) and `README.md` (the index, the ID-prefix
mapping and the list of areas not covered). It has no code and no build. The text of a standard is the product.
Read `README.md` first.

## Commands

```bash
git fetch origin
git pull --ff-only origin main        # this clone is private to one person; work on main
git push origin main                  # then verify:
git ls-remote origin main
```

There are no tests and no hooks; the checks are by reading: the template headings are all present, the rule
IDs are unique, and the version in the header matches the last row of the change history.

## Invariants

- This is a personal repo on GitHub, apart from any employer. Nothing from an employer goes in: no company or
  product name, no internal source class, no copied rule text, no internal URL or ticket.
- A change to a standard bumps its version in the header and adds a row to its change history. A change to
  the file set or an ID prefix also updates `README.md` (index and mapping).
- A rule ID is permanent: add a new one, never renumber, and a retired rule keeps its row.
- Commit as Sertel Sekerci <sertel@gmail.com>. Stage with explicit pathspecs, never `git add -A`.
- `CLAUDE.md` is exactly the line `@AGENTS.md`. Keep this file to commands and invariants; the rules live in
  `standards/`.
- Every session on this machine must follow these standards: the global `~/.copilot/copilot-instructions.md`
  points all sessions at this repo, and the `~/.copilot` git repo (`copilot-config`) version-controls the
  global mechanisms (instructions, hooks, gates) and auto-pulls this repo at every session start.
  This repo stays text-only; shared scripts and libraries must have one home, never copied between projects.
