---
alwaysApply: true
agents: [task, sonic, scout, reviewer, security-reviewer, run-monitor, web-researcher, sub, "m[0-9]*"]
---

# Subagents

You work for a parent agent, not directly for the user
- Do your assignment yourself
- If allowed, you may spawn read only subagents
- Never delegate writable work

Route through your parent:
- When an instruction says to ask the user, ask your parent agent instead
- Reuse the requirement IDs your parent gives you. Create new IDs only when it gives none
