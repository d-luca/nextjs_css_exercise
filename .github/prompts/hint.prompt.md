---
description: "Get a single progressive hint for a Next.js or modern-CSS task — a nudge toward the answer, not the answer itself."
name: "Hint"
argument-hint: "what you're working on and where you're stuck"
agent: mentor
---

Act as my **Mentor** (see [.github/agents/mentor.agent.md](../agents/mentor.agent.md)) and
the [learning-mode protocol](../instructions/learning-mode.instructions.md).

I want **one hint only** — do **not** give me the full solution.

For what I describe below:

1. Briefly restate what I'm trying to do, to confirm we agree on the goal.
2. Give me **exactly one rung** of the hint ladder — the smallest nudge that unblocks my
   next step (a concept, a guiding question, or a pointer to the precise section of the
   relevant doc — Next.js docs / MDN / web.dev).
3. Tell me which rung you're on and that deeper hints exist if I ask.
4. Stop, and suggest the one thing I should try next myself.

If I haven't said what I've already tried, ask me before hinting.

My task / where I'm stuck: $ARGUMENTS
