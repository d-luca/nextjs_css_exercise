# Study Plan — Building Marlowe Clay with Next.js & Modern CSS

> **Audience:** you know React, you've brushed against Next.js, and you want both a
> refresher on the fundamentals _and_ to go deep. This plan is built around the
> **App Router**, **TypeScript**, and **vanilla CSS + CSS Modules** (no utility
> framework — the point is to learn the CSS platform itself).
>
> Each phase builds a real part of the [Marlowe Clay brief](./01-business-brief.md). The
> rhythm is always the same: **Learn → Build → Check → Go deeper.**

---

## How to use this plan

1. **Read the "Learn" links first.** Don't skip to building. Skim the official docs for
   the concepts listed, then build.
2. **Build the task** yourself. Struggle a little — that's where the learning is.
3. **Get unstuck without spoilers.** Use your in-repo mentor:
   - `/hint` — one nudge at a time toward the answer.
   - `/unblock` — stuck on an error or design decision; guided debugging.
   - `/review-task` — when you think a phase is done, get it reviewed against the
     acceptance criteria.
   - `/check-understanding` — quiz yourself on what you just used.
   - `/reveal-solution` — the deliberate escape hatch when you truly want the full answer.
4. **Tick the acceptance criteria** before moving on.
5. Curated sources live in the **`modern-web-tutor`** skill and in
   [04-resources.md](./04-resources.md).

> **Definition of done for the whole project:** every page in the brief exists, the
> shop → cart → checkout → order-email path works end to end, it's responsive and
> accessible, and it matches the [style guide](./02-style-guide.md).

A suggested working order is below. Phases are mostly sequential; the "Go deeper" items
are optional and can be revisited later.

---

## Phase 0 — Project setup & the App Router mental model

**Goal:** a running Next.js app and a clear picture of how the App Router thinks.

**Learn (refresher + depth)**

- App Router overview & project structure — https://nextjs.org/docs/app
- File-system routing, `layout.tsx` vs `page.tsx` — https://nextjs.org/docs/app/building-your-application/routing/layouts-and-templates
- Server vs Client Components (the single most important mental model) —
  https://nextjs.org/docs/app/building-your-application/rendering/server-components and
  https://nextjs.org/docs/app/building-your-application/rendering/client-components
- TypeScript in Next.js — https://nextjs.org/docs/app/api-reference/config/typescript

**Build**

1. Scaffold the app (run it interactively and read each prompt):
   `npx create-next-app@latest marlowe-clay --ts --eslint --app` — choose **No** to
   Tailwind (we're doing CSS ourselves), and decide on the `src/` directory and import
   alias yourself.
2. Get `npm run dev` working; open the default page.
3. Delete the boilerplate styles you won't keep, but **don't** start designing yet.
4. Read through every generated file and be able to explain what each does.

**Acceptance criteria**

- [ ] Dev server runs with no errors.
- [ ] You can explain, in your own words, what `app/layout.tsx` and `app/page.tsx` do and
      why one is the "root layout".
- [ ] You can state which component type is the default and why it matters.

**Go deeper:** read the rendering overview and note when you'd reach for `"use client"`.
https://nextjs.org/docs/app/building-your-application/rendering

---

## Phase 1 — Design system & layout foundations (the CSS core)

**Goal:** turn the [style guide](./02-style-guide.md) into a reusable token system and
build the global header/footer shell. This is the modern-CSS heart of the project.

**Learn**

- CSS custom properties — https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties
- Cascade layers `@layer` (tame specificity from day one) — https://developer.mozilla.org/en-US/docs/Web/CSS/@layer
- A modern CSS reset (read one and understand each line) — https://piccalil.li/blog/a-more-modern-css-reset/
- Fluid type with `clamp()` — https://developer.mozilla.org/en-US/docs/Web/CSS/clamp
- Logical properties (`margin-inline`, `padding-block`) — https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_logical_properties_and_values
- Fonts with `next/font` — https://nextjs.org/docs/app/api-reference/components/font
- `Metadata` API for titles/SEO — https://nextjs.org/docs/app/api-reference/functions/generate-metadata
- CSS Modules in Next.js — https://nextjs.org/docs/app/building-your-application/styling/css

**Build**

1. Create a global stylesheet with **cascade layers** (e.g. `reset, tokens, base,
components, utilities`).
2. Encode the style guide as **design tokens** (custom properties): colours, fluid type
   scale, spacing scale, radii. One source of truth.
3. Wire up **Fraunces** (display) and **Inter** (body) via `next/font`.
4. Build the **root layout**: the sticky header (logo left, nav, cart icon right) and the
   footer (the three link groups + newsletter + Instagram). Use placeholder links for
   pages you haven't built.
5. Add base typography and a reusable centered **container** for page width.

**Acceptance criteria**

- [ ] Colours, type, spacing, and radii are all driven by tokens — no hard-coded hex in
      component styles.
- [ ] Headings scale smoothly between mobile and desktop with no awkward wrapping.
- [ ] Header and footer appear on every route via the root layout.
- [ ] Specificity is controlled with `@layer` (you can explain the order you chose).

**Go deeper:** add a dark theme later using `light-dark()` and `prefers-color-scheme`
without duplicating your token values. https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/light-dark

---

## Phase 2 — The presentation pages (Server Components, layout, images)

**Goal:** build Home, About, The Craft, Contact (form UI only for now), and FAQ — mostly
static, server-rendered, content-driven pages.

**Learn**

- Pages & linking/navigating — https://nextjs.org/docs/app/building-your-application/routing/linking-and-navigating
- Image optimization with `next/image` — https://nextjs.org/docs/app/api-reference/components/image
- Per-route metadata — https://nextjs.org/docs/app/building-your-application/optimizing/metadata
- Modern layout: **CSS Grid** — https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout and
  **Flexbox** — https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout
- **Container queries** (component-driven responsiveness) — https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries
- `:has()` relational selector — https://developer.mozilla.org/en-US/docs/Web/CSS/:has
- `aspect-ratio` & `object-fit` — https://developer.mozilla.org/en-US/docs/Web/CSS/aspect-ratio

**Build**

1. **Home** with all sections from brief §6.1 (hero, intro, featured, craft teaser,
   values, testimonial, closing CTA).
2. **About** and **The Craft** (§6.2–6.3) as content pages with image + text layouts.
3. **Contact** (§6.4): build the form markup and layout — it won't submit yet (Phase 6
   gives you the email engine; you'll reuse it here).
4. **FAQ** (§6.5): use semantic disclosure (`<details>/<summary>`) for expandable Q&As.
5. Give each page proper `<title>`/metadata.

**Acceptance criteria**

- [ ] These pages are Server Components (no unnecessary `"use client"`).
- [ ] Layout holds from ~320px up to wide desktop with no horizontal scroll.
- [ ] At least one section uses Grid and at least one uses a container query.
- [ ] Every image has meaningful `alt` text and a defined aspect ratio (no layout shift).
- [ ] Each page has a unique, descriptive title.

**Go deeper:** make the hero's layout adapt with a container query instead of a viewport
media query and notice the difference in reusability.

---

## Phase 3 — Product data & the Shop catalogue

**Goal:** model the catalogue and build the Shop with filtering and sorting driven by the
URL.

**Learn**

- Fetching/Server Components data flow — https://nextjs.org/docs/app/building-your-application/data-fetching/fetching
- Reading `searchParams` in a page — https://nextjs.org/docs/app/api-reference/file-conventions/page
- Loading UI & streaming with Suspense — https://nextjs.org/docs/app/building-your-application/routing/loading-ui-and-streaming
- Error handling (`error.tsx`, `not-found`) — https://nextjs.org/docs/app/building-your-application/routing/error-handling

**Build**

1. Create a typed product model (a `Product` type) and a local data module (a typed
   array, or JSON you import) using the catalogue in brief §6.6. Include slug, category,
   price, glazes, images, stock status.
2. Build the **Shop** page: a responsive **product-card grid**. Card = image, name, price,
   glaze swatches; whole card links to the product page; "Sold out" pieces clearly marked.
3. Implement **filter (category, colour)** and **sort (newest, price)** via URL
   `searchParams`, so filters are shareable and survive refresh.
4. Add a `loading.tsx` for the Shop.

**Acceptance criteria**

- [ ] Product data is fully typed; no `any`.
- [ ] Filtering/sorting is reflected in the URL and works on refresh / shared link.
- [ ] The grid is responsive and uses consistent aspect ratios.
- [ ] Sold-out items are distinguishable by more than colour alone.

**Go deeper:** derive the category list and colour list from the data, not a hard-coded
array, so adding a product "just works".

---

## Phase 4 — Dynamic routes & the product detail page

**Goal:** one page per product via a dynamic route, with a gallery and glaze selector.

**Learn**

- Dynamic route segments `[slug]` — https://nextjs.org/docs/app/building-your-application/routing/dynamic-routes
- `generateStaticParams` (pre-render product pages) — https://nextjs.org/docs/app/api-reference/functions/generate-static-params
- `notFound()` and `not-found.tsx` — https://nextjs.org/docs/app/api-reference/functions/not-found
- Dynamic metadata per product — https://nextjs.org/docs/app/api-reference/functions/generate-metadata
- `scroll-snap` for galleries — https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll_snap
- `position: sticky` — https://developer.mozilla.org/en-US/docs/Web/CSS/position

**Build**

1. Create the `[slug]` route and render a product from your data; call `notFound()` for
   unknown slugs.
2. Build the **gallery** (main image + thumbnails) and the **glaze selector**
   (a small client component — keep the client boundary as small as possible).
3. Add **quantity** + **Add to cart** (button can be inert until Phase 5).
4. Expandable **Dimensions / Care / Shipping** block, and a **"You might also like"** row.
5. `generateStaticParams` + per-product metadata (title/description from the product).

**Acceptance criteria**

- [ ] Visiting a valid slug renders that product; an invalid slug shows your 404.
- [ ] Only the interactive bits (gallery switch, glaze, quantity) are client components.
- [ ] Each product page has its own metadata title/description.
- [ ] The gallery is usable by keyboard and on touch.

**Go deeper:** wire the glaze selector to swap the main image, and reflect the chosen
glaze in the URL so a specific colour is shareable.

---

## Phase 5 — The cart (client state & persistence)

**Goal:** a working cart that adds/updates/removes items and survives refresh.

**Learn**

- When and how to use Client Components & `"use client"` — https://nextjs.org/docs/app/building-your-application/rendering/client-components
- React Context + `useReducer` — https://react.dev/learn/scaling-up-with-reducer-and-context
- Hydration & why localStorage needs care on the server — https://nextjs.org/docs/app/building-your-application/rendering/client-components#hydration
- The `<dialog>` element & accessible modals — https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog
- Transitions & `@starting-style` (animate things appearing) — https://developer.mozilla.org/en-US/docs/Web/CSS/@starting-style

**Build**

1. A **cart store** (Context + reducer is plenty; a tiny library is also fine if you can
   justify it) holding line items (product, glaze, quantity).
2. Actions: add, change quantity, remove, clear; a derived subtotal and item count.
3. Persist to **localStorage** and rehydrate safely without a hydration mismatch.
4. Wire the header **cart badge** to the live count.
5. Build the **Cart page** (brief §6.8): line items, quantity controls, summary,
   empty state, "Proceed to checkout".

**Acceptance criteria**

- [ ] Add/update/remove all work; subtotal and badge update live.
- [ ] Cart contents survive a full page refresh with no hydration warning in the console.
- [ ] Empty-cart state is friendly and links to the Shop.
- [ ] Quantity controls and remove buttons are keyboard-accessible and labelled.

**Go deeper:** add an "added to cart" confirmation as an accessible mini-drawer or dialog
using `<dialog>` and animate it in with `@starting-style`, respecting reduced-motion.

---

## Phase 6 — Checkout (multi-step forms, validation, Server Actions)

**Goal:** the multi-step checkout from brief §6.9, with friendly validation and state that
survives moving between steps.

**Learn**

- Forms & Server Actions — https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations
- `useActionState` / `useFormStatus` — https://react.dev/reference/react/useActionState and https://react.dev/reference/react-dom/hooks/useFormStatus
- Schema validation with Zod — https://zod.dev/
- Native constraint validation & `:user-invalid` — https://developer.mozilla.org/en-US/docs/Web/CSS/:user-invalid
- Accessible forms — https://web.dev/learn/forms/ and https://www.w3.org/WAI/tutorials/forms/

**Build**

1. A **stepper** UI (Contact → Shipping → Billing → Review) with a visible progress
   indicator and **back** navigation that preserves entered data.
2. Form fields per step; **"billing same as shipping"** shortcut.
3. **Validation that's polite**: only flag a field after the user leaves it (lean on
   `:user-invalid` and validate on the server with Zod too).
4. A **Review** step that shows items, quantities, prices, both addresses, and an optional
   **order notes** box, with a clear note that **no payment is taken now**.

**Acceptance criteria**

- [ ] You can move forward and back without losing input.
- [ ] Invalid/empty required fields are caught, with messages tied to their inputs (not
      colour-only) for screen readers.
- [ ] The review step accurately reflects the cart and entered details.
- [ ] Validation also runs on the server (never trust the client).

**Go deeper:** make the whole flow work with JavaScript disabled (progressive
enhancement) using Server Actions, then layer the nicer client UX on top.

---

## Phase 7 — Placing the order (the email engine)

**Goal:** the **Place order** button emails the full order to the studio, then routes to a
thank-you page. This is the keystone of the brief (§3).

**Learn**

- Route Handlers — https://nextjs.org/docs/app/building-your-application/routing/route-handlers
- Server Actions (alternative path) — https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations
- Environment variables & server-only secrets — https://nextjs.org/docs/app/building-your-application/configuring/environment-variables
- An email option — **Resend** (https://resend.com/docs) or **Nodemailer/SMTP**
  (https://nodemailer.com/about/)
- `redirect()` after a mutation — https://nextjs.org/docs/app/api-reference/functions/redirect

**Build**

1. A **server-side** order handler (Route Handler or Server Action) that receives the
   reviewed order.
2. **Validate and sanitize** the payload again on the server (reuse your Zod schema).
3. Compose a clear order email (items, glazes, quantities, unit/line prices, totals,
   contact, shipping & billing addresses, notes) and send it to `orders@marloweclay.com`.
   Optionally send the customer a copy.
4. On success, clear the cart and `redirect()` to **Order received** (§6.10) with a simple
   reference. On failure, show a recoverable error.
5. Reuse this engine for the **Contact form** (§6.4) → `hello@marloweclay.com`.

**Security checklist (do not skip)**

- [ ] API keys / SMTP credentials live in env vars, **never** in client code or git.
      Add a `.env.example` (no secrets) and ensure `.env*` is git-ignored.
- [ ] All input validated and sanitized **on the server**.
- [ ] A basic anti-spam measure (honeypot field and/or simple rate limit).
- [ ] Email content escaped so user input can't break or inject into the message.

**Acceptance criteria**

- [ ] Placing an order sends a complete, correct email to the studio inbox.
- [ ] The customer reaches a friendly thank-you page with an order summary/reference.
- [ ] No secret is ever present in the client bundle or committed to the repo.
- [ ] Submitting invalid data fails gracefully with a helpful message.

**Go deeper:** add an order reference scheme and include a plain-text + HTML version of
the email so it renders everywhere.

---

## Phase 8 — Polish: accessibility, performance, SEO & deploy

**Goal:** make it production-feel: fast, accessible, findable, and live.

**Learn**

- Accessibility fundamentals — https://web.dev/learn/accessibility/ and https://developer.mozilla.org/en-US/docs/Web/Accessibility
- Core Web Vitals — https://web.dev/articles/vitals
- `next/image` & font optimization (recap) — https://nextjs.org/docs/app/building-your-application/optimizing
- `sitemap.ts` & `robots.ts` — https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap
- `prefers-reduced-motion` — https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion
- Deploy to Vercel — https://nextjs.org/docs/app/building-your-application/deploying

**Build**

1. Keyboard pass on every interactive element; visible focus styles; logical heading
   order; landmarks (`header`/`nav`/`main`/`footer`); skip-to-content link.
2. Run **Lighthouse**; fix the top issues (images, fonts, layout shift, contrast).
3. Add `sitemap.ts`, `robots.ts`, and sensible Open Graph metadata.
4. Build an on-brand **404** page (§6.11).
5. Honour `prefers-reduced-motion` everywhere you animate.
6. Deploy to Vercel and smoke-test the order email in the deployed environment.

**Acceptance criteria**

- [ ] Whole site is operable by keyboard with visible focus.
- [ ] Lighthouse: no critical accessibility issues; good performance on mobile.
- [ ] Sitemap and robots are served; pages have OG metadata.
- [ ] The deployed site can place an order end to end.

**Go deeper:** add a light/dark theme with `light-dark()`, and try the View Transitions
API for soft page transitions (reduced-motion aware).

---

## Optional stretch phases

- **Journal (blog):** a few posts using **MDX**. https://nextjs.org/docs/app/building-your-application/configuring/mdx
- **Search** across products. **Wishlist** saved to localStorage.
- **Headless CMS** for products/journal (e.g. read the concepts, then try one).
- **Tests:** component tests and an end-to-end checkout test with Playwright.
  https://nextjs.org/docs/app/building-your-application/testing

---

## Skills you'll have practised by the end

**Next.js:** App Router, layouts, Server vs Client Components, dynamic routes,
`generateStaticParams`, metadata, `searchParams`, Suspense/loading & error UI, Server
Actions, Route Handlers, env/secrets, deployment.

**Modern CSS:** custom properties & tokens, cascade layers, fluid type with `clamp()`,
Grid & Flexbox, container queries, `:has()`, logical properties, `aspect-ratio`,
`scroll-snap`, `<dialog>`, `@starting-style`, `:user-invalid`, `light-dark()`,
reduced-motion — all without a utility framework.

Work through it in order, lean on your mentor for nudges (not answers), and you'll finish
with a genuinely portfolio-worthy site. Good luck.
