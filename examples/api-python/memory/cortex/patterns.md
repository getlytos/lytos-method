# Memory — Discovered Patterns

---

### Repository pattern

**What**: Each entity has a repository that encapsulates the SQLAlchemy queries.
**Where**: `app/repositories/`
**Why it works**: Services know nothing about SQLAlchemy — you can change ORM without touching the business logic. Tests mock the repository, not the database.

### Separate Pydantic schemas (Create / Update / Response)

**What**: Three schemas per entity — `BookCreate`, `BookUpdate`, `BookResponse`.
**Where**: `app/schemas/`
**Why it works**: Each schema validates exactly what is expected. `BookCreate` requires the mandatory fields, `BookUpdate` makes everything optional, `BookResponse` includes the id and the timestamps.

### FastAPI dependency for the DB session

**What**: The DB session is injected via `Depends(get_db)` in each route.
**Where**: `app/dependencies.py`
**Why it works**: Each request has its own session, closed automatically. No shared global session.
