---
"mattpocock-skills": patch
---

Make `/setup-matt-pocock-skills` choose repository instruction files based on the active and intended agent harnesses instead of file existence alone.

Codex now targets `AGENTS.md`, Claude Code targets `CLAUDE.md`, and repositories that support both keep the generated `## Agent skills` block synchronized in both files without overwriting unrelated content.
