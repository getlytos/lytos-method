# Sprint #01 — Books and collections CRUD

> **Goal**: Deliver the CRUD endpoints for books and collections.
> **Start**: 2026-03-15
> **Planned end**: 2026-03-29

---

## Tasks

| Issue | Title | Effort | Skill | Depends | Status |
|-------|-------|--------|-------|---------|--------|
| ISS-0001 | Create the SQLAlchemy models (Book, Collection) | M | code-structure | — | done |
| ISS-0002 | Implement the Book repository | S | code-structure | ISS-0001 | done |
| ISS-0003 | Create the CRUD routes /books | M | code-structure | ISS-0002 | in-progress |
| ISS-0004 | Implement the Collection repository | S | code-structure | ISS-0001 | in-progress |
| ISS-0005 | Create the CRUD routes /collections | M | code-structure | ISS-0004 | backlog |
| ISS-0006 | Unit tests for the repositories | S | testing | ISS-0002, ISS-0004 | backlog |
| ISS-0007 | E2E tests for the routes | M | testing | ISS-0003, ISS-0005 | backlog |
| ISS-0008 | API documentation (docstrings + examples) | S | documentation | ISS-0003, ISS-0005 | backlog |

---

## Dependency graph

```
ISS-0001 (models)
├── ISS-0002 (Book repo) ──── ISS-0003 (/books routes) ───┐
│   └── ISS-0006 (repo tests) ◄───────────────────────────┤
└── ISS-0004 (Collection repo) ── ISS-0005 (/collections routes) ──┤
                                                                    ▼
                                                              ISS-0007 (E2E tests)
                                                              ISS-0008 (documentation)
```
