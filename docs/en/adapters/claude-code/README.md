# Adapter — Claude Code

*How to use Lytos with Claude Code. This guide explains how to configure a project so that Claude Code automatically loads the manifest, memory, skills and rules.*

---

## Prerequisites

- Claude Code installed (CLI or IDE extension)
- A project with Lytos initialized in `.lytos/`

---

## Structure in the project

```
my-project/
├── .lytos/                    ← Lytos (submodule or copy)
│   ├── manifest.md            ← filled in by the human
│   ├── sprint.md              ← current sprint
│   ├── skills/                ← procedures
│   ├── rules/                 ← quality criteria
│   ├── memory/
│   │   ├── MEMORY.md          ← table of contents (read every session)
│   │   └── cortex/            ← specialized areas (on demand)
│   └── issue-board/           ← Kanban issues (folder = status)
│       ├── BOARD.md
│       ├── 0-icebox/
│       ├── 1-backlog/
│       ├── 2-sprint/
│       ├── 3-in-progress/
│       ├── 4-review/
│       └── 5-done/
├── CLAUDE.md                  ← Claude Code configuration
├── src/
└── ...
```

---

## Configuring CLAUDE.md

The `CLAUDE.md` file at the project root is read automatically by Claude Code at the start of every session. It is the entry point of the adapter.

### Complete example

```markdown
# CLAUDE.md

## Lytos

This project uses Lytos as its human-AI working method.

At the start of every session, read these files in this order:

1. `.lytos/manifest.md` — the project constitution
2. `.lytos/memory/MEMORY.md` — the memory table of contents (not the sub-files)
3. `.lytos/rules/default-rules.md` — the default quality criteria
4. `.lytos/sprint.md` — the current sprint (if it exists)

## How to work

### Before each task

1. Read the assigned issue in `.lytos/issue-board/3-in-progress/`
2. Load the matching skill from `.lytos/skills/`
3. Apply the rules for the whole duration of the task

### After each task

1. Update the issue status
2. If something significant was learned, add it to `.lytos/memory/MEMORY.md`

### Conventions

- Commits: `type(scope): message` (see `.lytos/skills/git-workflow.md`)
- Branches: `type/ISS-XXXX-slug` (see `.lytos/skills/git-workflow.md`)
- Files < 300 lines (see `.lytos/rules/default-rules.md`)
- PHPDoc/JSDoc on every public function

## Available skills

| Skill | File | Usage |
|-------|------|-------|
| Code Review | `.lytos/skills/code-review.md` | Full code review |
| Testing | `.lytos/skills/testing.md` | Writing unit and E2E tests |
| Documentation | `.lytos/skills/documentation.md` | Code and memory documentation |
| Git Workflow | `.lytos/skills/git-workflow.md` | Git conventions |
| Code Structure | `.lytos/skills/code-structure.md` | Structure and naming |
```

---

## Invoking a skill explicitly

To ask Claude Code to apply a specific skill, just mention it in the prompt:

```
Do a code review of src/services/auth.js following the skill .lytos/skills/code-review.md
```

```
Write the tests for the cart module following .lytos/skills/testing.md
```

```
Create issue ISS-0015 following the format .lytos/templates/issue/issue-feature.md
```

Claude Code will read the file and apply the procedure.

---

## Sub-agents — the skill-first approach

If you use Claude Code sub-agents, structure them by skill, not by persona:

```
# ❌ Bad — persona-first
"You are a testing expert, your role is to..."

# ✅ Good — skill-first
"Load the skill .lytos/skills/testing.md and apply it to the module src/services/cart.js"
```

The agent does not need an identity. It needs a procedure.

---

## Typical workflow with Claude Code

### 1. Start of session

```
> Read .lytos/manifest.md and .lytos/memory/MEMORY.md to get the project context.
```

### 2. Working on an issue

```
> Today's issue is ISS-0012. Read the issue in .lytos/issue-board/3-in-progress/
> and load the matching skill.
```

### 3. Code review

```
> Do a code review of the modified files following .lytos/skills/code-review.md
```

### 4. End of session

```
> Update .lytos/memory/MEMORY.md with what we learned today.
> Move issue ISS-0012 to 5-done/ and update BOARD.md.
```

---

## Best practices

- **Keep CLAUDE.md concise** — it is read every session, no need to repeat everything
- **Point to Lytos files** rather than copying their content into CLAUDE.md
- **Update the memory regularly** — it is what makes the system smarter over time
- **Use issues** — a task without an issue is a task without a scope

---

*This adapter bridges Claude Code and Lytos. The method stays the same — only the loading is adapted to the tool.*
