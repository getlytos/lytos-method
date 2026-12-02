# Adapter — Cursor

*How to use Lytos with Cursor IDE. This guide explains how to configure a project so that Cursor loads the manifest, memory, skills and rules.*

---

## Prerequisites

- Cursor IDE installed
- A project with Lytos initialized in `.lytos/`

---

## Structure in the project

```
my-project/
├── .lytos/                    ← Lytos (submodule or copy)
│   ├── manifest.md
│   ├── sprint.md
│   ├── skills/
│   ├── rules/
│   ├── memory/
│   │   └── MEMORY.md
│   └── issue-board/           ← Kanban (folder = status)
├── .cursorrules               ← Cursor configuration
├── src/
└── ...
```

---

## Configuring .cursorrules

The `.cursorrules` file at the project root is read by Cursor as system instructions. It is the equivalent of `CLAUDE.md` for Claude Code.

### Complete example

```
# Working method — Lytos

This project uses Lytos as its human-AI working method.

## Files to read at startup

Read these files in this order to get the context:

1. .lytos/manifest.md — the project constitution
2. .lytos/memory/MEMORY.md — the memory table of contents (not the sub-files)
3. .lytos/rules/default-rules.md — the quality criteria

## When you work on a task

1. Ask which issue is in progress
2. Read the issue in .lytos/issue-board/3-in-progress/
3. Load the matching skill from .lytos/skills/
4. Apply the rules for the whole duration of the task

## Mandatory conventions

- Files < 300 lines — if longer, split them
- PHPDoc/JSDoc on every public function
- No hardcoded values (magic numbers, colors, URLs)
- No console.log/var_dump in production
- Commits: type(scope): message
- Branches: type/ISS-XXXX-slug

## Available skills

- .lytos/skills/code-review.md — how to do a code review
- .lytos/skills/testing.md — how to write tests
- .lytos/skills/documentation.md — how to document
- .lytos/skills/git-workflow.md — Git conventions
- .lytos/skills/code-structure.md — structure and naming

## After each task

- Update the issue status if asked
- Offer to update .lytos/memory/MEMORY.md if something was learned
```

---

## Using it in Cursor

### Inline chat (Cmd+K)

For quick edits, mention the skill in the prompt:

```
Refactor this function following the rules in .lytos/skills/code-structure.md
```

### Chat panel (Cmd+L)

For larger tasks:

```
Read .lytos/issue-board/3-in-progress/ISS-0012-title.md and implement 
the proposed solution, loading the skill .lytos/skills/code-structure.md
```

### Composer (Cmd+I)

For multi-file changes, Composer works well with Lytos:

```
Following .lytos/skills/testing.md, write the unit tests 
for all the services in src/services/
```

---

## Referencing files with @

Cursor lets you reference files with `@`. Use this feature to load Lytos files:

```
@.lytos/manifest.md @.lytos/memory/MEMORY.md
With this context, work on issue ISS-0012.
```

---

## Differences with Claude Code

| Aspect | Claude Code | Cursor |
|--------|-------------|--------|
| Config file | `CLAUDE.md` | `.cursorrules` |
| Auto-loading | At session start | As system instructions |
| Referencing | Paths in the prompt | `@file` or paths |
| Sub-agents | Natively supported | Via multi-file Composer |

The method stays identical — only the loading mechanism changes.

---

## Cursor best practices

- **Keep `.cursorrules` concise** — Cursor has a context limit on this file
- **Use `@` to load Lytos files** on demand rather than putting everything in `.cursorrules`
- **Composer for multi-file tasks** — it handles coordinated changes well
- **Chat panel for gathering context** — more room for reasoning

---

*This adapter bridges Cursor and Lytos. The method stays the same — only the loading is adapted to the tool.*
