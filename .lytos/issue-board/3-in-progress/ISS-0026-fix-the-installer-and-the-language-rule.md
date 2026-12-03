---
id: ISS-0026
title: Fix the installer that stops at "Downloading templates", and the contribution rule that asks for French
type: fix
priority: P0-critical
effort: XS
complexity: light
domain: [install, docs]
skill: documentation
skills_aux: []
status: 3-in-progress
depends: [ISS-0025]
created: 2026-12-02
schema_version: 2
assignee: fredericgalline
updated: 2026-12-03
started_at: 2026-12-02
ai_reviewer:
  model: gpt-6.1-terra
  session: "codex:01a23c45-1f6b-7192-aa6a-88777f41163d"
  prompt_ref: skills/code-review/SKILL.md
---
# ISS-0026 — Fix the installer that stops at "Downloading templates", and the contribution rule that asks for French

## Context — measured

While translating the repository (ISS-0025), the work on `install.sh` showed that it **does not complete
today**, with or without that change. The README tells people to run it
(`curl -fsSL .../install.sh -o install.sh && bash install.sh`), and it fails at the "Downloading
templates" step:

```
issue-board/templates/issue-feature.md   404
issue-board/templates/issue-task.md      404
```

The two issue templates live under `templates/issue/`, not under `issue-board/templates/`. Every other
URL the script downloads answers 200 (checked one by one against `main`), so the whole failure is
those two lines. The consequence for a visitor: the one-liner of the method repository dies half-way,
leaving a partial `.lytos/`.

Same pass, a rule that contradicts the repository's own: `CONTRIBUTING.md` and the pull request
template tell contributors that "conceptual content is in French" and that code comments "can be in
French or English". Since ISS-0025 the repository is English-only (French lives under `docs/fr/`),
so the contribution guide asks contributors to break it.

## What to do

- Point the two downloads at `templates/issue/` (the source URL only: the installed paths under
  `.lytos/issue-board/templates/` are right and unchanged).
- Rewrite the language rule of `CONTRIBUTING.md` and of the PR template: English everywhere,
  French translations welcome under `docs/fr/`.

## Relevant files

- `install.sh`
- `CONTRIBUTING.md`, `.github/pull_request_template.md`

## Ready

- **Out of scope** — what the installer installs (it ships 7 of the 10 skills the CLI scaffolds, and
  that gap is a separate decision); pinning the downloaded files to a release instead of `main`;
  `TVA_FRANCE` in `rules/default-rules.md` (three copies, kept in sync with the CLI's, a separate change).
- **Solution** — correct the two URLs; do not restructure the script.
- The DoD has a machine item: a real run of the script, over the network, in an empty directory.

## Definition of done

- [x] Every URL `install.sh` downloads answers 200 on `main` — verify: auto
- [x] A real run of `install.sh` in an empty directory completes and creates the issue templates under `.lytos/issue-board/templates/` — verify: auto
- [x] No file of the repository outside `docs/fr/` tells contributors to write in French — verify: auto
- [ ] The wording of the new language rule is right — verify: human

## Audit — 2026-12-03

**Verdict:** NO_GO

### Checks
- [ ] Tests pass: shell syntax and two local installer runs passed, but no regression test for the fix was found.
- [ ] Machine-verifiable DoD items (`verify: auto`) complete
- [ ] Rules respected (file/fn size, params, coverage as defined in default-rules.md)
- [x] Documentation aligned

### Notes
The findings apply to the current working tree at HEAD `3d4ed98`, not to a declared implementation branch; the issue declares none.

The corrected paths in `install.sh:121` and `install.sh:122` exist in the current tree. `bash -n` passed, and runs in empty directories using local files in place of network downloads produced the two templates: 30 files with `--tool none` and 31 with `--tool claude`.

The commit message reports a successful network run and 14 HTTP 200 responses, but the supplied evidence does not contain their output, and network access was unavailable for this audit. Those two required gates therefore remain unproven. The language search found no remaining instruction to this repository’s contributors to write in French; the git-workflow skill describes other projects’ conventions.

[WARNING] `install.sh:121`: The fix has no committed regression test, although the project rules require a test for every fix. The pre-existing `install.sh` is 513 lines, above the 300-line rule; restructuring it is explicitly outside this issue’s scope.

The human judgment on the wording of the new language rule also remains open.

### To fix before next review
- [ ] Provide verifiable results for every download URL on `main` and a real network run in an empty directory that creates both issue templates.
- [ ] Add a regression test that fails if the installer uses the incorrect issue-template source paths.
