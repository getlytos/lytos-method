# Example — React App (Next.js)

*This example shows how to use Lytos on a React/Next.js frontend project. All the `.lytos/` files are filled in with realistic data.*

---

## The fictional project

**TaskFlow** — a web application for team task management. Modern interface with drag & drop, filters and a Kanban view.

Stack: TypeScript, Next.js 14 (App Router), Tailwind CSS, Zustand, Vitest, Playwright.

---

## Structure

```
taskflow/
├── .lytos/
│   ├── manifest.md
│   ├── sprint.md
│   ├── memory/
│   │   ├── MEMORY.md
│   │   └── cortex/
│   └── issue-board/
│       └── BOARD.md
├── src/
│   ├── app/
│   ├── components/
│   ├── hooks/
│   ├── stores/
│   └── lib/
├── tests/
├── package.json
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
