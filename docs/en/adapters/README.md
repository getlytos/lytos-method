# Adapters

*This folder contains the connectors between Lytos and AI tools. Lytos is agnostic — the method is the same, the tool changes. Adapters bridge the two.*

---

## Why adapters

Lytos is a method, not a tool. It works with any LLM or AI assistant that can read markdown files and follow structured instructions.

But each tool has its own specifics:
- Claude Code has its `CLAUDE.md` files and its sub-agents
- Cursor has its `.cursorrules` files and its built-in chat
- The OpenAI API has its system instructions and its assistants

Adapters document how to configure each tool so that it loads and respects Lytos.

---

## Available adapters

| Adapter | Tool | Status |
|---------|------|--------|
| [claude-code](./claude-code/) | Claude Code (CLI + IDE) | Available |
| [cursor](./cursor/) | Cursor IDE | Available |
| [openai](./openai/) | OpenAI API / Assistants | Available |

---

## Creating a new adapter

To add an adapter for a new AI tool:

1. Create a folder `docs/en/adapters/[tool-name]/`
2. Put a `README.md` in it that explains:
   - How to configure the tool to load the manifest + memory at startup
   - How to invoke a skill explicitly
   - How to structure agents without personas (skill-first)
   - A complete configuration example
3. Submit a PR following [CONTRIBUTING.md](../../../CONTRIBUTING.md)

### Principles to follow

- The adapter **never** changes the method — it adapts the tool to the method
- The structure of the `.lytos/` folder stays identical whatever the adapter
- Skills and rules are the same — only the way they are loaded changes
- The adapter must be testable on a real project

---

*Lytos does not depend on any vendor. If a tool dies tomorrow, only the adapter changes — the method, the skills, the memory, everything else persists.*
