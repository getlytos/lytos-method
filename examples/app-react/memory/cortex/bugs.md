# Memory — Recurring Problems & Solutions

---

| Problem | Cause | Solution |
|---------|-------|----------|
| Hydration mismatch on dates | The server formats the date in UTC, the client in the local timezone | Use `suppressHydrationWarning` on the date component, or format on the client only |
| Drag & drop does not work on mobile | `@dnd-kit` needs touch sensors | Add `TouchSensor` and `MouseSensor` in `useSensors()` |
| Zustand store empty on the first SSR render | Client stores are not available on the server | Hydrate the store in a `useEffect` after mount, or pass the initial data as props |
