# Memory — BookShelf API

*This file is the project memory's table of contents. Load only the sections relevant to the current task.*

> **Last updated**: 2026-04-10
> **Number of entries**: 6

---

## Section index

| File | Content | Load when... |
|------|---------|--------------|
| [architecture.md](./cortex/architecture.md) | SQLAlchemy 2.0, layered structure, PostgreSQL choice | Any structural task |
| [backend.md](./cortex/backend.md) | FastAPI routes, dependencies, middleware | API / routes / services task |
| [patterns.md](./cortex/patterns.md) | Repository pattern, Pydantic schemas | Code review, new code |
| [bugs.md](./cortex/bugs.md) | datetime serialization, SQLAlchemy N+1 | Debug, fix |
| [business.md](./cortex/business.md) | Business rules for collections and readings | Business logic |
| [sprints.md](./cortex/sprints.md) | Sprint #01 in progress | Planning |

---

## Living summary

REST API for managing a library, under development (Sprint #01). Layered architecture (routes → services → repositories) with SQLAlchemy 2.0 in async mode. Book CRUD works; collections and readings are in progress.

---

*The folder is the structure. The file is the content. This table of contents is the map.*
