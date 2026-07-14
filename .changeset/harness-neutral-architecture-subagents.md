---
"mattpocock-skills": patch
---

Make the architecture-analysis chain delegate through the current harness's supported sub-agent mechanism instead of requiring Claude Code's `Agent` tool and `subagent_type=Explore` parameter by name.

The architecture scan remains read-only and isolated when sub-agents are available, while Design It Twice still produces three or more independent proposals and prefers parallel execution. Both workflows now describe explicit fallbacks for harnesses with limited delegation support.
