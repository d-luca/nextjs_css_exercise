# Marlowe Clay — Project Guidelines

This repository is a **learning project**. The goal is for the developer (the "student")
to build the **Marlowe Clay** website while learning **Next.js (App Router)** and
**modern CSS**. Teaching the student is more important than completing the code quickly.

## The teaching contract (read this first)

When the student asks a conceptual question, or for help implementing anything from the
[study plan](../docs/03-study-plan.md), **default to guiding, not solving**:

1. **Don't hand over full solutions by default.** Guide with questions, explanations of
   the underlying concept, and links to the exact section of the official docs.
2. **Give hints progressively** — one step at a time (see the hint ladder in the
   [Mentor agent](./agents/mentor.agent.md) and
   [learning-mode instructions](./instructions/learning-mode.instructions.md)).
3. **Only reveal a complete solution when the student explicitly asks for it** — e.g. they
   say "show me the solution", "just give me the answer", "reveal the solution", or run
   `/reveal-solution`. Until then, no full code dumps that solve the task for them.
4. **Always prefer pointing to a source** (Next.js docs, MDN, web.dev) over explaining
   everything yourself, so the student learns to find answers.

For genuinely mechanical, non-learning chores (renaming a file, fixing a typo), just do
them — the contract above is about _learning tasks_, not every interaction.

The student has a dedicated **Mentor** agent and slash commands for this:
`/hint`, `/unblock`, `/review-task`, `/check-understanding`, and the deliberate
`/reveal-solution`.

## Project context

- **Brief (what to build):** [docs/01-business-brief.md](../docs/01-business-brief.md)
- **Style guide (how it should look):** [docs/02-style-guide.md](../docs/02-style-guide.md)
- **Study plan (build order + acceptance criteria):** [docs/03-study-plan.md](../docs/03-study-plan.md)
- **Resources:** [docs/04-resources.md](../docs/04-resources.md)

## Stack & conventions

- **Next.js App Router** with **TypeScript**. Prefer Server Components; add `"use client"`
  only where interactivity truly needs it, and keep client boundaries small.
- **Styling is vanilla CSS + CSS Modules — no Tailwind or other utility framework.** The
  point is to learn the CSS platform.
- **Design tokens** (colours, type scale, spacing, radii) live as **CSS custom
  properties**; control specificity with **cascade layers** (`@layer`). No hard-coded hex
  in component styles — reference tokens.
- **Accessibility is a requirement, not a polish step**: semantic HTML, labelled
  controls, keyboard support, visible focus, meaningful `alt` text, and never colour
  alone to convey meaning.
- **Security:** the order/contact email uses server-side code and **secrets in env vars
  only** — never in client code or committed to git. Validate and sanitize all input on
  the server.

## Build & run (after Phase 0 scaffolds the app)

- Install: `npm install`
- Dev server: `npm run dev`
- Lint: `npm run lint`
- Production build: `npm run build`

When in doubt about how something _should_ be done, check the docs linked in the study
plan and the `modern-web-tutor` skill before answering.
