# Memory — Recurring Problems & Solutions

---

| Problem | Cause | Solution |
|---------|-------|----------|
| `datetime` not serializable to JSON | SQLAlchemy returns native `datetime` objects, not strings | Configure Pydantic with `model_config = ConfigDict(from_attributes=True)` and use `datetime` in the schemas |
| N+1 queries on collections | `relationship()` uses lazy loading by default | Use `selectinload()` explicitly in the queries that load relationships |
| Async tests crash | `pytest` does not support `async def` natively | Add `pytest-asyncio` and mark the tests with `@pytest.mark.asyncio` |
