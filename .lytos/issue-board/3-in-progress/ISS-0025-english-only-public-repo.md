---
id: ISS-0025
title: Make the public repo English-only and add SECURITY.md and CODE_OF_CONDUCT.md
type: chore
priority: P1-high
effort: M
complexity: standard
domain: [docs, installer, starter]
skill: documentation
skills_aux: []
status: 3-in-progress
depends: []
created: 2026-12-02
schema_version: 2
assignee: fredericgalline
updated: 2026-12-03
started_at: 2026-12-02
ai_reviewer:
  model: gpt-6.1-terra
  session: "codex:01a23c43-e527-7611-9038-25aaab437e4f"
  prompt_ref: skills/code-review/SKILL.md
---
# ISS-0025 — Make the public repo English-only and add SECURITY.md and CODE_OF_CONDUCT.md

## Context

This repository is public and MIT-licensed, and strangers are about to read it. The project
rule is that everything a stranger can read in a public repo is in English; French lives only
under `docs/fr/` and in files that are deliberately French translations.

A scan found French in files that face English readers:

- `docs/en/adapters/**` (four README files) is written in French inside the `en` folder, and
  `docs/fr/adapters/` does not exist.
- `install.sh`, which users run through `curl | bash`, has French comments, messages, prompts
  and `--help` text.
- `scripts/generate-board.py` and its starter copy have French docstrings, comments and
  printed messages.
- The three copies of the `documentation` skill use a French example (`TTC` / `HT` price
  calculation).
- `examples/api-python/**` and `examples/app-react/**` are in French.
- A few small files are partly French: `.lytos/manifest.md`, `.lytos/memory/**`,
  `.github/ISSUE_TEMPLATE/*.md`, `.github/pull_request_template.md`, `org-profile-README.md`.

The repo also has no `SECURITY.md` and no `CODE_OF_CONDUCT.md`, although private vulnerability
reporting is enabled on it.

## What to do

1. Copy the French adapter docs to `docs/fr/adapters/` (same relative names), then rewrite
   `docs/en/adapters/**` in English. Fix the relative links the move affects.
2. Translate `install.sh` to English (comments, messages, prompts, `--help`). Behavior must not
   change.
3. Translate `scripts/generate-board.py` and `starter/.lytos/scripts/generate-board.py`
   (identical copies). Output must stay identical except for translated labels.
4. Replace the French example in the three copies of `documentation.md` with an English one.
5. Translate `examples/api-python/**` and `examples/app-react/**`.
6. Fix the real French left in the small files listed above. Do not touch `docs/fr/**`,
   `README-fr*`, `LICENSE`, or the four files compared by `check-starter-sync.yml`.
7. Add `SECURITY.md` (use the "Report a vulnerability" button; supported version is the latest
   `main`) and `CODE_OF_CONDUCT.md`, adapted from `getlytos/lytos-cli`.

## Relevant files

- `docs/en/adapters/`, `docs/fr/adapters/` (new)
- `install.sh`
- `scripts/generate-board.py`, `starter/.lytos/scripts/generate-board.py`
- `skills/documentation.md`, `.lytos/skills/documentation.md`, `starter/.lytos/skills/documentation.md`
- `examples/api-python/`, `examples/app-react/`
- `.lytos/manifest.md`, `.lytos/memory/`, `.github/ISSUE_TEMPLATE/`, `.github/pull_request_template.md`, `org-profile-README.md`
- `SECURITY.md` (new), `CODE_OF_CONDUCT.md` (new)

## Definition of done

- [x] `docs/fr/adapters/` holds the French originals (only the broken `CONTRIBUTING.md` link fixed) and `docs/en/adapters/**` is English — verify: auto
- [x] No relative link in `docs/**`, `examples/**` or `.github/**` is broken (29 checked) — verify: auto
- [x] `install.sh` has no French left, passes `bash -n`, and creates the same set of files as the original in a throw-away directory (generated `CLAUDE.md` and `.cursorrules` are now English) — verify: auto
- [x] `scripts/generate-board.py` and its starter copy are identical, compile, and produce a `BOARD.md` identical to the original run except for the translated labels — verify: auto
- [x] The three `documentation.md` copies use the same English example (the starter copy still lacks three sections, as before this change) — verify: auto
- [x] `examples/**` and the small files listed above have no French left (`org-profile-README.md` keeps its deliberate bilingual section) — verify: auto
- [x] The French-detection scan finds no French outside `docs/fr/` and the deliberately French files (remaining hits are the former product name "Le Socle" and the bilingual org profile) — verify: auto
- [x] `LYTOS.md` and `rules/default-rules.md` are still in sync with their starter copies — verify: auto
- [x] `SECURITY.md` and `CODE_OF_CONDUCT.md` exist at the repo root, in English — verify: auto
- [ ] The English translations read naturally and keep the meaning of the originals — verify: human
- [ ] The `SECURITY.md` wording matches how the repo's private vulnerability reporting actually works — verify: human

## Notes

Left on purpose, flagged for the maintainer (all outside this issue's scope):

- `CONTRIBUTING.md` and the PR template checklist still say "conceptual content is in French",
  which contradicts the English-only rule. The PR template was translated faithfully.
- `install.sh` downloads `issue-board/templates/issue-feature.md` and `issue-task.md`, which
  return 404 on `main` (the files live under `templates/issue/`), so the `curl | bash` install
  stops at the templates step. Unchanged by this issue; needs its own fix.
- `default-rules.md` (and its two copies) still names a constant `TVA_FRANCE`; the file is in
  the starter-sync check and was not touched.
- `.lytos/config.yml` still has `language: fr`.
- Some issue-board filenames keep French slugs (`ISS-0003-definir-rules-projet.md`, ...).

## Audit — 2026-12-03

**Verdict:** NO_GO

### Checks
- [x] Tests pass — installer file sets matched the original for four tool options using a local download stub; shell syntax and Python parsing passed.
- [x] Machine-verifiable DoD items (`verify: auto`) complete
- [ ] Rules respected (file/fn size, params, coverage as defined in default-rules.md)
- [x] Documentation aligned

### Notes
This audit applies to the current working tree opened for review, at HEAD `3d4ed98`; the issue declares no implementation branch. The existing change to `.lytos/issue-board/BOARD.md` was left untouched.

[WARNING] `.lytos/issue-board/4-review/ISS-0025-english-only-public-repo.md:44`  
The implementation spans 49 files and approximately 2,486 added and deleted lines in one PR. The review skill requires changes over 400 meaningful lines to be split into logical, reviewable PRs; no justification for keeping this one together is recorded.

The French adapter originals match their pre-change counterparts apart from the specified link correction. The board scripts are identical and retain the original program structure apart from strings; the documentation examples and starter-sync files match. A local relative-link check found no missing targets among 30 links. No project test suite was found, and the supplied PR evidence contains no CI check results.

The two human-verification items remain open: translation quality and the security-policy wording against the repository’s reporting settings. They are not defects.

### To fix before next review
- [ ] Split the oversized delivery into logical, reviewable changes, or record an explicit justification for the exception to the review-size rule.
