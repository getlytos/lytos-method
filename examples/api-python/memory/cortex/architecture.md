# Memory — Architecture & Technical Decisions

---

### 2026-03-15 — Layered architecture (routes → services → repositories)

**Context**: Hesitation between putting everything in the FastAPI routes or separating into layers.
**Decision**: Strict separation into 3 layers. Routes only contain HTTP validation and serialization. Business logic lives in services. Data access lives in repositories.
**Consequence**: More files, but each layer is testable independently. Services know nothing about FastAPI.

### 2026-03-15 — SQLAlchemy 2.0 in async mode

**Context**: SQLAlchemy 1.x in sync mode vs 2.0 async.
**Decision**: SQLAlchemy 2.0 with `AsyncSession` and `create_async_engine`.
**Consequence**: Compatible with FastAPI's async architecture. Requires `asyncpg` as the PostgreSQL driver instead of `psycopg2`.

### 2026-03-16 — PostgreSQL rather than SQLite

**Context**: SQLite would be enough for the MVP, but it causes concurrency problems.
**Decision**: PostgreSQL from the start, SQLite only for unit tests.
**Consequence**: Docker Compose required for local dev. Tests use an in-memory SQLite for speed.
