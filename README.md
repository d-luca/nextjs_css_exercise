# Marlowe Clay — a Next.js & Modern CSS learning project

This repository is a guided exercise: build the website for **Marlowe Clay**, a (fictional)
artisan ceramics studio, while learning **Next.js (App Router)**, **TypeScript**, and
**modern CSS** (vanilla CSS + CSS Modules — no utility framework).

You play the developer. The repo also ships with a built-in **Mentor** that teaches by
guiding you to sources and giving progressive hints — it won't hand you the answer unless
you explicitly ask.

## Start here

1. Read the **[business brief](./docs/01-business-brief.md)** — what to build.
2. Read the **[style guide](./docs/02-style-guide.md)** — how it should look (and the
   colour palette).
3. Open the **[study plan](./docs/03-study-plan.md)** and begin **Phase 0**.
4. Keep the **[resources](./docs/04-resources.md)** handy.

## How the "teacher" works

The teaching behaviour is wired into this repo so your editor's AI assistant acts as a
tutor, not an answer machine:

| You type               | You get                                                            |
| ---------------------- | ------------------------------------------------------------------ |
| `/hint`                | One small nudge toward the next step (not the answer).             |
| `/unblock`             | Socratic debugging when you're stuck or hit an error.              |
| `/review-task`         | A review of your own code against the phase's acceptance criteria. |
| `/check-understanding` | A short quiz on the concept you just used.                         |
| `/reveal-solution`     | The deliberate escape hatch: the full solution, explained.         |

You can also pick the **Mentor** agent directly from the chat agent selector and just talk
to it. By design it has **read-only** tools — it guides you, but you write the code.

### The teaching contract

- Guidance and hints by default; **full solutions only when you explicitly ask**.
- Hints come **one rung at a time**: reframe → concept + source → guiding question → shape
  of the approach → pinpoint the API → (on request) full solution.
- It points you to **official docs** (Next.js, MDN, web.dev) so you learn to find answers.

These rules live in [.github/copilot-instructions.md](./.github/copilot-instructions.md),
the [Mentor agent](./.github/agents/mentor.agent.md), the
[learning-mode instructions](./.github/instructions/learning-mode.instructions.md), and the
`modern-web-tutor` skill.

## What you'll build

A small/medium site with a **presentation** half (Home, About, The Craft, Contact, FAQ)
and a **store** half (Shop, product pages, cart, a multi-step checkout). There's **no card
payment** — placing an order **emails the order to the studio**, and the customer sees a
thank-you page. Full scope is in the [brief](./docs/01-business-brief.md).

## Tech & conventions

- **Next.js App Router + TypeScript**, Server Components by default.
- **Vanilla CSS + CSS Modules**, styled from **design tokens** (CSS custom properties)
  with **cascade layers** — no Tailwind.
- **Accessibility and security are requirements**, not afterthoughts.

## Repository layout

```
docs/                     The brief, style guide, study plan, and resources
.github/
  copilot-instructions.md   Repo-wide teaching contract + conventions
  agents/mentor.agent.md    The Socratic tutor persona (read-only)
  instructions/             learning-mode protocol (applies while editing source)
  prompts/                  /hint, /unblock, /review-task, /check-understanding, /reveal-solution
  skills/modern-web-tutor/  Concept map + curated sources the Mentor draws on
```

The Next.js app itself doesn't exist yet — **creating it is Phase 0** of the study plan.
Open [docs/03-study-plan.md](./docs/03-study-plan.md) and begin.
