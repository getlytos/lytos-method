# Manifest — TaskFlow

*This manifest is the constitution of the TaskFlow project. It is read by agents at the start of each work session.*

---

## Identity

| Field | Value |
|-------|-------|
| Name | TaskFlow |
| Description | Web application for team task management |
| Owner | Alex Martin |
| Repo | github.com/example/taskflow |

---

## Why this project exists

Existing task management tools are either too heavy (Jira) or too basic (Todoist for teams). TaskFlow aims for the middle ground: a simple, fast Kanban with just enough features for a team of 2 to 10 people.

---

## What this project is

- A web task management application with a Kanban view
- A real-time collaborative tool (drag & drop, live updates)
- An app optimized for speed (SSR, caching, optimistic updates)

## What this project is not

- Not a full project management tool (no Gantt, no resource planning)
- Not a tool for large teams (optimized for 2-10 people)
- Not a native mobile app (responsive web only)

---

## Tech stack

| Component | Technology |
|-----------|------------|
| Language | TypeScript |
| Framework | Next.js 14 (App Router) |
| Styling | Tailwind CSS |
| State management | Zustand |
| Unit tests | Vitest |
| E2E tests | Playwright |
| CI/CD | GitHub Actions + Vercel |

---

## Project vocabulary

| Term | Definition |
|------|------------|
| Board | A Kanban board with columns (To Do, In Progress, Done) |
| Card | An individual task with title, description, assignee, labels |
| Column | A column of the board, representing a status |
| Workspace | A team's workspace, contains several boards |

---

## Development principles

*When an agent hesitates between two approaches, it consults these principles to decide.*

- **Small components over monolithic ones** — a component does one thing. If a file exceeds 150 lines, split it.
- **Server Components by default** — only use `'use client'` when necessary (interactions, local state, browser hooks).
- **Optimistic updates over waiting for the server** — the UI reacts immediately, then syncs. The user should never have to "wait".
- **Accessibility is non-negotiable** — every interactive component must be keyboard-navigable and have the appropriate ARIA attributes.

---

## AI models by complexity

| Complexity | Usage | Model |
|------------|-------|-------|
| `light` | Documentation, CSS, renaming, boilerplate | GPT-4o-mini |
| `standard` | React components, hooks, tests | GPT-4o |
| `heavy` | State management architecture, rendering optimization, SSR | Claude Opus |

---

## Important links

| Resource | URL |
|----------|-----|
| Main repo | github.com/example/taskflow |
| Design (Figma) | figma.com/example/taskflow |
| Staging | staging.taskflow.example.com |
| Production | taskflow.example.com |

---

*Last updated: 2026-04-08*
