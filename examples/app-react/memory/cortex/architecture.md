# Memory — Architecture & Technical Decisions

---

### 2026-03-20 — Next.js App Router rather than Pages Router

**Context**: The Pages Router is better documented, but the App Router is the future of Next.js.
**Decision**: App Router with Server Components by default.
**Consequence**: Components that need state or events must be marked `'use client'`. More discipline but better performance.

### 2026-03-20 — Zustand rather than Redux or Context

**Context**: Redux is too verbose for this project. Context re-renders too much.
**Decision**: Zustand for global state management.
**Consequence**: Simple stores, no boilerplate. Each store is a hook. Server Components cannot access the stores — state is passed as props or through wrapper Client Components.

### 2026-03-21 — Tailwind rather than CSS Modules

**Context**: The team is comfortable with Tailwind. Consistent with the Next.js/Vercel ecosystem.
**Decision**: Tailwind CSS for all styling.
**Consequence**: No separate CSS files. Variants are handled via `clsx` + `tailwind-merge`.
