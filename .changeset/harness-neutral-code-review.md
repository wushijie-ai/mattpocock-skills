---
"mattpocock-skills": patch
---

Make `code-review` delegate its Standards and Spec axes through the current harness's supported sub-agent mechanism instead of requiring Claude Code's `Agent` tool and `general-purpose` role by name.

The two reviews still use independent contexts and prefer parallel execution, with explicit fallbacks for harnesses that only support sequential delegation or no sub-agents.
