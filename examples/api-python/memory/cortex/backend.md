# Memory — Backend

---

### Key files

| File | Role |
|------|------|
| `app/main.py` | FastAPI entry point, CORS and middleware configuration |
| `app/routes/books.py` | CRUD routes for books |
| `app/services/book_service.py` | Business logic for books |
| `app/repositories/book_repo.py` | Database access (SQLAlchemy) |
| `app/models/book.py` | SQLAlchemy model |
| `app/schemas/book.py` | Pydantic schemas (input/output validation) |

### Dependencies

- **Python 3.12+** — for advanced type hints
- **FastAPI 0.110+** — API framework
- **SQLAlchemy 2.0+** — ORM in async mode
- **Pydantic 2.x** — data validation
- **asyncpg** — async PostgreSQL driver
