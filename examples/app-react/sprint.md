# Sprint #01 — Interactive Kanban board

> **Goal**: Deliver a working Kanban board with drag & drop and persistence.
> **Start**: 2026-03-20
> **Planned end**: 2026-04-03

---

## Tasks

| Issue | Title | Effort | Skill | Depends | Status |
|-------|-------|--------|-------|---------|--------|
| ISS-0001 | Create the layout and navigation | S | code-structure | — | done |
| ISS-0002 | Implement the Board component (columns + cards) | M | code-structure | ISS-0001 | done |
| ISS-0003 | Add drag & drop (@dnd-kit) | M | code-structure | ISS-0002 | in-progress |
| ISS-0004 | Connect the Zustand store | S | code-structure | ISS-0002 | done |
| ISS-0005 | Implement optimistic updates | S | code-structure | ISS-0003, ISS-0004 | backlog |
| ISS-0006 | Create the add-card form | S | code-structure | ISS-0002 | backlog |
| ISS-0007 | Vitest tests for the components | M | testing | ISS-0005, ISS-0006 | backlog |
| ISS-0008 | Playwright tests for the Kanban flow | M | testing | ISS-0005 | backlog |

---

## Dependency graph

```
ISS-0001 (layout)
└── ISS-0002 (Board)
    ├── ISS-0003 (drag & drop) ──┐
    ├── ISS-0004 (store) ────────┤
    │                            ▼
    │                      ISS-0005 (optimistic updates)
    │                            │
    │                            ├── ISS-0007 (Vitest tests)
    │                            └── ISS-0008 (Playwright tests)
    └── ISS-0006 (card form)
            └── ISS-0007 (Vitest tests)
```
