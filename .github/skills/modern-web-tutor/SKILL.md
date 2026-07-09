---
name: modern-web-tutor
description: "Curated teaching resources and concept map for the Marlowe Clay learning project — Next.js App Router and modern CSS, mapped to the study-plan phases. Use when guiding the student, deciding which doc section to point them to, turning a stumble into a guiding question, or finding the right source for a hint. Pairs with the Mentor agent and learning-mode instructions."
user-invocable: false
---

# Modern Web Tutor — concept map & sources

A teaching aid for guiding the student through the
[study plan](../../../docs/03-study-plan.md). For each topic: the **key idea**, the
**canonical source** to point at, and a **common stumble** you can turn into a guiding
question (per the hint ladder). Prefer linking the source over explaining in full.

> Use this to make hints _precise_ — name the exact concept and doc section rather than
> giving the answer.

## Next.js — core mental models

- **Server vs Client Components** (the big one). Idea: components are server-rendered by
  default; `"use client"` opts a subtree into the browser. Source:
  https://nextjs.org/docs/app/building-your-application/rendering
  Stumble → "What in this component actually needs the browser (state, events, effects)?
  Could the rest stay on the server?"
- **Layouts vs pages.** Idea: `layout.tsx` wraps routes and persists; `page.tsx` is the
  route's content. Source:
  https://nextjs.org/docs/app/building-your-application/routing/layouts-and-templates
  Stumble → "Which UI should persist across navigations, and which is per-page?"
- **Linking & navigation.** `next/link`, client-side transitions. Source:
  https://nextjs.org/docs/app/building-your-application/routing/linking-and-navigating
- **Dynamic routes & params.** `[slug]`, `generateStaticParams`, `notFound()`. Sources:
  https://nextjs.org/docs/app/building-your-application/routing/dynamic-routes ·
  https://nextjs.org/docs/app/api-reference/functions/generate-static-params
  Stumble → "Where does the list of valid slugs come from, and what should an unknown slug
  do?"
- **`searchParams` for filter/sort.** Idea: keep filter/sort state in the URL. Source:
  https://nextjs.org/docs/app/api-reference/file-conventions/page
  Stumble → "If a user shares this filtered URL, should it reproduce the same view?"
- **Loading & error UI.** `loading.tsx`, `error.tsx`, Suspense. Source:
  https://nextjs.org/docs/app/building-your-application/routing/loading-ui-and-streaming
- **Metadata / SEO.** Static `metadata` and `generateMetadata`. Source:
  https://nextjs.org/docs/app/api-reference/functions/generate-metadata
- **Images & fonts.** `next/image`, `next/font`. Sources:
  https://nextjs.org/docs/app/api-reference/components/image ·
  https://nextjs.org/docs/app/api-reference/components/font
- **Server Actions & Route Handlers** (forms, the order email). Sources:
  https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations ·
  https://nextjs.org/docs/app/building-your-application/routing/route-handlers
- **Env & secrets.** Server-only vars, `NEXT_PUBLIC_` exposure rules. Source:
  https://nextjs.org/docs/app/building-your-application/configuring/environment-variables
  Stumble → "Will this value end up in the browser bundle? Should it?"

## Modern CSS — the platform (no utility framework)

- **Custom properties / design tokens.** One source of truth for colour/space/type.
  Source: https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties
  Stumble → "Where should this value live so it's defined once and reused?"
- **Cascade layers `@layer`.** Tame specificity by ordering layers. Source:
  https://developer.mozilla.org/en-US/docs/Web/CSS/@layer
  Stumble → "Which layer should this rule live in so it wins/loses predictably?"
- **CSS Modules in Next.js.** Locally-scoped class names. Source:
  https://nextjs.org/docs/app/building-your-application/styling/css
- **Fluid type with `clamp()`.** Scale headings between min and max. Source:
  https://developer.mozilla.org/en-US/docs/Web/CSS/clamp
- **Grid & Flexbox.** Two-dimensional vs one-dimensional layout. Sources:
  https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout ·
  https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout
  Stumble → "Are you arranging in one direction or two? That picks Flexbox vs Grid."
- **Container queries.** Style by container size, not viewport. Source:
  https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries
  Stumble → "Should this card respond to the page width, or to its own container?"
- **`:has()` relational selector.** Style a parent from its children. Source:
  https://developer.mozilla.org/en-US/docs/Web/CSS/:has
- **Logical properties.** `margin-inline`, `padding-block`, etc. Source:
  https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_logical_properties_and_values
- **`aspect-ratio` & `object-fit`.** Stable media boxes, no layout shift. Source:
  https://developer.mozilla.org/en-US/docs/Web/CSS/aspect-ratio
- **`scroll-snap`.** Gallery/carousel behaviour. Source:
  https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll_snap
- **`<dialog>` & `@starting-style`.** Accessible modals/drawers and entry animations.
  Sources: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog ·
  https://developer.mozilla.org/en-US/docs/Web/CSS/@starting-style
- **`:user-invalid`.** Validation styling only after interaction. Source:
  https://developer.mozilla.org/en-US/docs/Web/CSS/:user-invalid
- **`light-dark()` & `prefers-color-scheme`.** Theming from one token set. Source:
  https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/light-dark
- **`prefers-reduced-motion`.** Respect motion preferences. Source:
  https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion
- **A modern reset** (read and understand it). Source:
  https://piccalil.li/blog/a-more-modern-css-reset/
- Broad foundations: https://web.dev/learn/css/ · https://web.dev/learn/design/

## State, forms, accessibility

- **Context + reducer for the cart.** Source:
  https://react.dev/learn/scaling-up-with-reducer-and-context
  Stumble → "What are the cart's actions, and what's the minimal state they operate on?"
- **`useActionState` / `useFormStatus`.** Form result & pending UI. Sources:
  https://react.dev/reference/react/useActionState ·
  https://react.dev/reference/react-dom/hooks/useFormStatus
- **Zod validation** (client _and_ server). Source: https://zod.dev/
- **Accessible forms.** Sources: https://web.dev/learn/forms/ ·
  https://www.w3.org/WAI/tutorials/forms/
  Stumble → "Is every input associated with a `<label>`, and are errors announced, not
  just coloured?"
- **Accessibility foundations.** Sources: https://web.dev/learn/accessibility/ ·
  https://developer.mozilla.org/en-US/docs/Web/Accessibility

## Email & security (the order flow)

- **Resend** or **Nodemailer.** Sources: https://resend.com/docs ·
  https://nodemailer.com/about/
- **Security checklist** (reinforce on every checkout/email review):
  secrets in env vars only; validate & sanitize on the server; escape user input in the
  email body; add a honeypot and/or basic rate limit; never expose keys to the client.
  Stumble → "If a hostile user posts this form directly, what stops bad input or spam?"

## Phase → topics quick map

- **P0 Setup:** App Router, Server/Client model, TS config.
- **P1 Design system:** custom properties, `@layer`, `clamp()`, `next/font`, CSS Modules.
- **P2 Presentation pages:** Server Components, `next/image`, metadata, Grid/Flex,
  container queries, `:has()`.
- **P3 Shop:** typed data, `searchParams`, `loading.tsx`, responsive grid.
- **P4 Product page:** dynamic routes, `generateStaticParams`, `notFound`, `scroll-snap`,
  sticky.
- **P5 Cart:** `"use client"`, context + reducer, localStorage/hydration, `<dialog>`,
  `@starting-style`.
- **P6 Checkout:** Server Actions, `useActionState`, Zod, `:user-invalid`, accessible
  forms.
- **P7 Order email:** Route Handlers/Server Actions, env secrets, sanitization, `redirect`.
- **P8 Polish:** accessibility, Core Web Vitals, `sitemap.ts`/`robots.ts`,
  `prefers-reduced-motion`, deploy.

When unsure which rung to give, name the concept above and hand the student the matching
link — let them read and try before you say more.
