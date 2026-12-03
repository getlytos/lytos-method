---
id: ISS-0027
title: The README points at a starter repository that is gone
type: fix
priority: P1-high
effort: XS
complexity: light
domain: [docs]
skill: documentation
skills_aux: []
status: 2-sprint
depends: []
created: 2026-12-03
schema_version: 2
assignee: fredericgalline
updated: 2026-12-03
---
# ISS-0027 — The README points at a starter repository that is gone

## Context

Option 2 of the install section ("no terminal needed") sends the reader to
`https://github.com/getlytos/starter` and tells them to click "Use this template". That repository
no longer exists (404), and this one is not a template repository, so the button is not there
either. The starter now lives in this repository, in `starter/`. Same text in
`docs/fr/README.md`. Found on 2026-12-03 by a link check of the public READMEs; the website had
the same dead link and was fixed by its ISS-0017.

## What to do

Point Option 2 at `starter/`, and say how to get it without a terminal: GitHub offers a ZIP of
the whole repository (**Code → Download ZIP**), not of one folder. Name what to copy (`.lytos/`,
`CLAUDE.md`), as the website does, and that `.lytos/` is hidden in the macOS Finder.

## Relevant files

- `README.md`
- `docs/fr/README.md`

## Ready

- **Out of scope** — the content of `starter/`; options 1 and 3; the website.
- **Solution** — rewrite the Option 2 heading and paragraph in both READMEs.

## Definition of done

- [x] Outside `.lytos/`, no file of the repository mentions `github.com/getlytos/starter` — verify: auto
- [x] The `starter/` link resolves from both READMEs, and the folder holds `.lytos/` and `CLAUDE.md` — verify: auto
- [ ] The new Option 2 wording, in English and French, is right — verify: human

## Evidence — 2026-12-03

- `git grep 'getlytos/starter' -- . ':!.lytos'`: no match.
- `starter` (from `README.md`) and `docs/fr/../../starter` (from the French README) both resolve to
  the `starter/` folder, which holds `.github/`, `.lytos/`, `CLAUDE.md` and `README.md`.
