# Memory — Frontend

---

### Key files

| File | Role |
|------|------|
| `src/app/layout.tsx` | Root layout, providers |
| `src/app/board/[id]/page.tsx` | Board page (Server Component) |
| `src/components/board/Board.tsx` | Client board component (drag & drop) |
| `src/components/card/Card.tsx` | Individual card component |
| `src/components/column/Column.tsx` | Kanban column component |
| `src/stores/board-store.ts` | Zustand store for the board state |
| `src/hooks/use-drag.ts` | Custom hook for drag & drop |

### Frontend dependencies

- **@dnd-kit/core** — accessible, performant drag & drop
- **clsx + tailwind-merge** — conditional handling of CSS classes
- **zustand** — state management
- **lucide-react** — icons
