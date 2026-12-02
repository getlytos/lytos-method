# Example — Python API (FastAPI)

*This example shows how to use Lytos on a Python REST API project. All the `.lytos/` files are filled in with realistic data.*

---

## The fictional project

**BookShelf API** — a REST API for managing a personal library. Users can add, organize and rate their books.

Stack: Python 3.12, FastAPI, SQLAlchemy, PostgreSQL, Pytest.

---

## Structure

```
bookshelf-api/
├── .lytos/
│   ├── manifest.md              ← project constitution
│   ├── sprint.md                ← current sprint
│   ├── memory/
│   │   ├── MEMORY.md            ← memory table of contents
│   │   └── cortex/              ← specialized areas
│   ├── rules/
│   │   └── bookshelf-rules.md   ← project-specific rules
│   └── issue-board/
│       └── BOARD.md             ← Kanban board
├── app/
│   ├── main.py
│   ├── models/
│   ├── routes/
│   └── services/
├── tests/
├── requirements.txt
└── README.md
```

---

## How to reproduce this on your project

```bash
cd your-project/
git submodule add https://github.com/getlytos/lytos-method .lytos
cp .lytos/templates/manifest.md .lytos/manifest.md
# Fill in the manifest, initialize the memory, and you're off
```

See [QUICKSTART.md](../../docs/en/QUICKSTART.md) for the full guide.
