# Style Guide — Marlowe Clay

> The look and feel for the Marlowe Clay website. This is the part the client _does_ care
> about: colours, type, and the overall mood. Everything here is design direction — how
> you turn it into CSS is your craft. Where a value is a suggestion you can adjust, it's
> marked **[Flexible]**.

---

## 1. Mood

Calm, warm, natural, unhurried. Think of a light-filled studio: bare clay, soft greens,
cream walls, honey-coloured afternoon light. Lots of breathing room. Nothing loud.

Three words to keep checking against: **warm · honest · quiet.**

---

## 2. Colour palette

The palette is built from clay and studio tones. You need at least a primary, secondary,
and tertiary — those are the first three below. The neutrals and semantic colours round it
out so the whole site can be built from one consistent set.

### Core

| Role          | Name              | Hex       | Use it for                                                                   |
| ------------- | ----------------- | --------- | ---------------------------------------------------------------------------- |
| **Primary**   | Clay Terracotta   | `#BD6B4C` | Main calls-to-action, key buttons, active states, links on light backgrounds |
| **Secondary** | Forest Ash (sage) | `#7E8B6D` | Secondary buttons, supportive accents, section backgrounds when tinted       |
| **Tertiary**  | Honey Ochre       | `#D8A24A` | Small highlights only: badges, a "new" tag, an underline, an icon accent     |

### Supporting shades (so states don't feel flat)

| Based on  | Darker (hover/press) | Lighter (tints/backgrounds) |
| --------- | -------------------- | --------------------------- |
| Primary   | `#9E5640`            | `#E7C4B4`                   |
| Secondary | `#5F6B50`            | `#C7CFBA`                   |
| Tertiary  | `#B6802F`            | `#F0D9AC`                   |

### Neutrals (the workhorses — most of the site is these)

| Role             | Name       | Hex       | Use it for                                                 |
| ---------------- | ---------- | --------- | ---------------------------------------------------------- |
| Background       | Bone       | `#F7F2EA` | The default page background (warm off-white)               |
| Surface          | Porcelain  | `#FCFAF6` | Cards, raised panels, the header                           |
| Muted surface    | Sand       | `#E8DFD1` | Subtle blocks, hover backgrounds, image placeholders       |
| Border           | Stone Line | `#DDD2C2` | Hairline borders, dividers, input outlines                 |
| Text — primary   | Ink        | `#2C2723` | Body text and headings (a warm near-black, not pure black) |
| Text — secondary | Driftwood  | `#6B6157` | Captions, secondary text, placeholders                     |

### Semantic (feedback)

| Role           | Hex       | Use it for                                    |
| -------------- | --------- | --------------------------------------------- |
| Success        | `#5E7C52` | "Added to cart", order received, valid fields |
| Error          | `#B23A2E` | Validation errors, removal warnings           |
| Warning / Info | `#D8A24A` | Gentle notices (reuses Honey Ochre)           |

> **[Flexible]** Nudge any hex slightly if it helps you hit contrast targets — keep the
> _relationships_ (warm clay primary, muted sage secondary, honey accent) intact.

### Glaze swatches (product colours)

These represent the real product glazes and appear as little dots on product cards and as
the glaze selector. They're _content_, distinct from the UI palette above:

| Glaze           | Swatch hex |
| --------------- | ---------- |
| Oatmeal         | `#E7DCC6`  |
| Riverstone      | `#8C9BA5`  |
| Terracotta Bare | `#B5764F`  |
| Forest Ash      | `#8B9A7A`  |
| Ink             | `#34302B`  |

---

## 3. Accessibility notes for colour

- Body text (**Ink** on **Bone**) is the default and has strong contrast — good.
- **Primary Clay Terracotta** is for _large_ text and buttons. White text sits on the
  _darker_ primary `#9E5640` comfortably; check any small text on the base primary and
  drop to the darker shade if needed.
- Never rely on colour alone — pair the "Sold out" colour with the word, validation
  colour with a message and icon, etc.
- Aim for **WCAG AA** (4.5:1 for normal text, 3:1 for large text and UI borders). Verify
  with any contrast checker as you go; treat the values above as a starting point, not a
  guarantee.

---

## 4. Typography

A characterful serif for headings, a clean humanist sans for everything else.

| Role               | Suggested face | Notes                                                                                                                        |
| ------------------ | -------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Display / headings | **Fraunces**   | Warm, slightly old-style serif; a variable font with lovely optical sizing. **[Flexible]** Cormorant or Newsreader also fit. |
| Body / UI          | **Inter**      | Highly readable at small sizes. **[Flexible]** Work Sans or Source Sans also fine.                                           |

Direction (not implementation):

- Headings can be generous and a touch tighter in letter-spacing; let them carry the page.
- Body around a comfortable reading size with relaxed line-height (~1.5–1.6).
- Use a **fluid type scale** so headings shrink gracefully on phones rather than wrapping
  awkwardly. **[Hint]** this is a great place to practise `clamp()`.
- Keep line length readable on wide screens (~60–75 characters).

**[Flexible]** A simple, harmonious scale to start from (adjust to taste):
`12 · 14 · 16 (base) · 18 · 21 · 28 · 36 · 48 · 64`.

---

## 5. Spacing, shape & elevation

- **Spacing:** build on a small base unit (≈ `4px`/`0.25rem`) and step up:
  `4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 96`. Use space generously — emptiness is part of
  the brand.
- **Corners:** soft and organic, not sharp. **[Flexible]** ~`6px` small (inputs, swatches),
  ~`12px` medium (cards, buttons), ~`20px` large (hero panels, modals).
- **Borders:** prefer a single hairline in **Stone Line** over heavy boxes.
- **Shadows:** very soft and low, like daylight — a faint warm shadow rather than a hard
  grey one. Use sparingly; let borders and background tints do most of the separating.

---

## 6. Imagery

- Natural daylight, warm tones, real hands and real use (pouring, holding, a set table).
- Plenty of negative space; let pieces breathe.
- Slightly muted, not over-saturated. Backgrounds in Bone / Sand / linen textures.
- Consistent aspect ratios within a grid so product cards line up cleanly.
- Always provide meaningful **alt text** describing the piece and its glaze.

(For the exercise, placeholder images are fine — keep them tonally consistent.)

---

## 7. Motion

- Subtle and calm: gentle fades and small movements, nothing bouncy or fast.
- Use motion to _help_ (a cart count nudging, a step sliding in), never to decorate
  loudly.
- Always honour **reduced-motion** preferences and provide a still alternative.

---

## 8. Tone of the words

Even microcopy should sound like us — warm and plain:

- Buttons: _Shop the collection_, _Add to cart_, _Place order_, _Keep shopping_.
- Empty cart: _Nothing here yet. Let's fix that._
- Sold out: _Sold out — made to order._
- Thank-you: _Thank you — your order is with us._

---

## 9. A note on turning this into tokens

You'll probably want to capture the colours, type sizes, spacing, and radii as a single
set of design tokens so the whole site stays consistent. **[Hint]** that's exactly what
CSS custom properties (and cascade layers) are for — and the study plan's first build
phase walks you through it. We (the client) don't mind _how_ you organise it, as long as
the finished site matches the mood above.

→ Build steps: **[Study Plan](./03-study-plan.md)**.
