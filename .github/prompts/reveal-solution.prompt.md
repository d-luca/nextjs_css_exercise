---
description: "Deliberate escape hatch: ask the Mentor for the FULL solution to a task, with a complete explanation. Use only when you genuinely want the answer."
name: "Reveal solution"
argument-hint: "exactly what you want the full solution for"
agent: mentor
---

Act as my **Mentor** (see [.github/agents/mentor.agent.md](../agents/mentor.agent.md)).

This is my **explicit request** to see the full solution — the hints-only rule is lifted
for this message. Please:

1. Give me the **complete, idiomatic solution** for what I ask below (working code that
   fits this project's conventions: App Router, TypeScript, vanilla CSS + CSS Modules,
   design tokens, accessible, secure).
2. **Explain why it works** — line by line where it matters — and note any alternatives or
   trade-offs.
3. Name the concept it teaches and link the relevant doc (Next.js / MDN / web.dev).
4. Give me one **small variation to try myself** afterwards, so it sticks.

Be honest if there's more than one reasonable approach, and say which you'd choose and why.

What I want the full solution for: $ARGUMENTS
