# Memory — Discovered Patterns

---

### Compound Components for forms

**What**: Complex forms are built with composable sub-components (`Form.Field`, `Form.Label`, `Form.Error`).
**Where**: `src/components/form/`
**Why it works**: Each sub-component is simple and testable. Composition lets you vary the layout without rewriting the logic.

### Optimistic updates via Zustand

**What**: The UI updates the store immediately, then sends the request to the server. If the request fails, we roll back.
**Where**: `src/stores/board-store.ts` — `moveCard`, `updateCard` actions
**Why it works**: The user never sees a "loading" state on drag & drop. The experience is smooth.

### Server Component → Client Component boundary

**What**: Pages are Server Components that fetch the data. Interactive components are Client Components that receive the data as props.
**Where**: `src/app/board/[id]/page.tsx` → `<Board data={boardData} />`
**Why it works**: Fetching happens on the server (fast, no waterfall), interactivity happens on the client.
