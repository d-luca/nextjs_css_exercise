# Website Brief — Marlowe Clay

> **Who this is from:** Mara Lowe, founder of Marlowe Clay (the client).
> **Who this is for:** You — the developer building our new website.
> **What this document is:** Everything we (the business) want on the website: the
> pages, what goes in them, and roughly where things should sit. It deliberately does
> **not** tell you _how_ to build any of it — that's your craft, not ours.

When you see **[Your call]** it means: this detail isn't important to us, decide what
looks best. When you see **[Hint]** it means: here's a rough idea, but feel free to
improve it.

---

## 1. About the business

**Marlowe Clay** is a small, one-person ceramics studio. I (Mara) hand-throw stoneware
in a converted dairy barn in the Hudson Valley. Everything is made in small batches and
meant to be _used_ — mugs you reach for every morning, bowls that go from oven to table.

- **Founded:** 2019
- **Tagline:** _Handmade stoneware for everyday rituals._
- **What we sell:** Mugs, bowls, plates, tumblers, vases, and a few home pieces.
- **What makes us us:** Each piece is hand-thrown (no moulds), glazed by hand, and
  slightly different from the next. We use locally sourced clay, reclaim our water, and
  mix low-waste glazes.
- **Voice / tone:** Warm, calm, honest, unpretentious. We talk about craft and everyday
  rituals, never about "luxury." Short sentences. No exclamation marks everywhere.

### Who visits the site

1. **Browsers / gift-buyers** — found us on Instagram, want to see if we feel
   trustworthy and learn the story before buying.
2. **Returning customers** — know what they want, need a fast path to buy.
3. **Stockists / press** — occasionally want to contact us for wholesale or features.

The site should feel like walking into a calm, light-filled studio — not a busy
e‑commerce megastore.

---

## 2. Goals (in priority order)

1. Make people **trust** the brand and understand the craft (the "presentation" half).
2. Let people **browse products and place an order** (the "store" half).
3. Make it easy to **contact** us.

We are a small shop. The site should be **small/medium** in size. Don't over-build it.

---

## 3. Important note about checkout (please read)

We are **not** taking online payments for now. The store has a full shopping cart and a
checkout where the customer enters their **contact, shipping, and billing details** — but
the final **"Place order"** button does **not** charge a card.

Instead, when the customer confirms, the site should **send an email to our studio inbox**
(`orders@marloweclay.com`) containing the full order: the items, quantities, prices,
totals, and all the customer's details. We then reply by hand to arrange payment and
shipping. The customer should land on a friendly **"thank you / order received"** page,
and ideally also receive a copy of their order by email.

So: a complete checkout _experience_, minus the card payment. That's intentional.

---

## 4. Sitemap (the pages we want)

**Presentation side**

- Home
- About / Our Story
- The Craft (how pieces are made) — _can be a section of About if you prefer_
- Contact
- FAQ

**Store side**

- Shop (all products)
- Product detail (one per product)
- Cart
- Checkout (multi-step)
- Order received (thank-you)

**Utility**

- 404 / not found
- Shipping & Returns (info page)
- Privacy & Terms — **[Your call]** placeholder text is fine; we'll supply real copy later.

---

## 5. Global elements (on every page)

### Header (top of every page)

- **Logo** "Marlowe Clay" on the **left**. Clicking it returns Home.
- **Navigation**: Shop, About, The Craft, FAQ, Contact.
- **Cart icon** on the **far right**, showing a small count of items in the cart.
- The header should stay easy to reach as you scroll. **[Hint]** a slim sticky header
  feels right for us, but **[Your call]**.
- On small screens, collapse the navigation into a menu — **[Your call]** on the pattern.

### Footer (bottom of every page)

- Short brand line: "Marlowe Clay — handmade stoneware, Hudson Valley NY."
- Three groups of links **[Hint]**:
  - **Shop**: All products, and the product categories.
  - **Studio**: About, The Craft, FAQ, Contact.
  - **Legal**: Shipping & Returns, Privacy & Terms.
- Newsletter sign-up: a single email field + "Keep in touch" button. **[Hint]** this can
  just collect the address for now; wiring it up is optional.
- Instagram link (`@marloweclay`).
- Small print: "© Marlowe Clay" + current year.

---

## 6. Page-by-page requirements

### 6.1 Home

The home page should, top to bottom, roughly:

1. **Hero** — a large, calm lead image of a piece in use (mug in hands, steam rising),
   the tagline _"Handmade stoneware for everyday rituals,"_ one short supporting sentence,
   and two buttons: **Shop the collection** (primary) and **Our story** (secondary).
2. **Intro strip** — 2–3 sentences on who we are. **[Hint]** _"Marlowe Clay is a
   one-person studio in the Hudson Valley. Every piece is thrown by hand and made to be
   used every day."_
3. **Featured products** — 3 or 4 hand-picked pieces, each showing image, name, price,
   and linking to its product page. Heading: _"Made this season."_
4. **The craft, briefly** — one image + a short paragraph about hand-throwing, with a
   link to the full **The Craft** page.
5. **Values** — three short points with small icons: _Hand-thrown, not moulded_ /
   _Locally sourced clay_ / _Made to be used_. **[Your call]** on exact icons.
6. **A short testimonial or two** — **[Hint]** _"They're the only mugs I reach for now."
   — Dana R."_ Invent a couple; keep them believable.
7. **Closing call-to-action** — "Find your everyday piece" → links to Shop.

Keep generous whitespace between sections.

### 6.2 About / Our Story

- **Heading + portrait** of Mara (placeholder image is fine).
- **The story** — **[Hint]** 3 short paragraphs:
  - Mara was a graphic designer who burned out on screens.
  - She apprenticed with a local potter, fell for the slowness of the wheel.
  - In 2019 she took over an old dairy barn and started Marlowe Clay.
- **What we believe** — short list of values (small batch, made to be used, low waste).
- **The studio** — 2–3 photos of the space (placeholders fine).
- A link through to **The Craft** and to **Shop**.

### 6.3 The Craft

A simple walk through how a piece is made. **[Hint]** five steps, each a short paragraph
with an image:

1. **Wedging** the clay. 2. **Throwing** on the wheel. 3. **Trimming & drying.**
2. **Bisque firing.** 5. **Glazing & the final firing.**
   End with a line about why no two pieces are identical, and a button to **Shop**.

### 6.4 Contact

- Short intro: _"Questions, wholesale, or just want to say hello? Send a note."_
- **Contact form**: Name, Email, Subject **[Your call]**, Message, Send button.
  - On send, behave like the order email: deliver the message to `hello@marloweclay.com`
    and show a friendly confirmation. **[Hint]** you'll likely reuse whatever you build
    for the order email.
- Alongside the form: studio address (invent a plausible Hudson Valley address),
  email, opening hours **[Your call]**, and the Instagram link.
- A small note: _"We're a one-person studio, so replies can take a day or two."_

### 6.5 FAQ

Group questions under headings. **[Hint]** starter content:

- **Orders & payment** — "How do I pay?" → _Because each piece is unique, we confirm your
  order by email and arrange payment directly with you._ "Can I change my order?" etc.
- **Shipping** — where we ship, rough timing, packaging. **[Your call]** on specifics.
- **Care** — "Are pieces dishwasher safe?" _Yes, though hand-washing keeps glazes their
  best._ Microwave/oven notes.
- **Wholesale** — point stockists to the contact page.

### 6.6 Shop (all products)

- A short page intro/heading: _"The collection."_
- A **grid of product cards**. Each card: product image, name, price, and the glaze
  colour options (small dots/swatches). The whole card links to the product page.
- **Filter** by category (Tableware, Drinkware, Vases & Vessels, Home & Ritual) and
  ideally by colour. **Sort** by newest and by price. **[Hint]** filters can live in a
  sidebar on wide screens and collapse on narrow ones — **[Your call]**.
- Out-of-stock pieces should still show, marked clearly as **Sold out**.

**Categories & sample catalogue** (you can keep these prices/descriptions):

| Category        | Product            | Price | Glazes                               | Notes                         |
| --------------- | ------------------ | ----- | ------------------------------------ | ----------------------------- |
| Tableware       | Everyday Mug       | $34   | Oatmeal, Riverstone, Forest Ash, Ink | 300 ml, our bestseller        |
| Tableware       | Breakfast Bowl     | $38   | Oatmeal, Riverstone, Terracotta Bare | Wide, shallow                 |
| Tableware       | Dinner Plate       | $46   | Oatmeal, Riverstone, Ink             | 26 cm                         |
| Tableware       | Side Plate         | $34   | Oatmeal, Riverstone, Ink             | 19 cm                         |
| Tableware       | Deep Serving Bowl  | $58   | Oatmeal, Forest Ash                  | For sharing                   |
| Drinkware       | Tumbler            | $30   | Riverstone, Terracotta Bare, Ink     | No handle, 250 ml             |
| Drinkware       | Espresso Cup       | $26   | Oatmeal, Ink                         | 80 ml                         |
| Drinkware       | Pour-over Carafe   | $72   | Riverstone, Oatmeal                  | Sold out (made to order)      |
| Vases & Vessels | Bud Vase           | $48   | Terracotta Bare, Forest Ash          | Single stem                   |
| Vases & Vessels | Table Pitcher      | $86   | Oatmeal, Riverstone                  | 1 L                           |
| Vases & Vessels | Planter (small)    | $54   | Terracotta Bare, Forest Ash          | With drainage                 |
| Home & Ritual   | Incense Holder     | $28   | Ink, Riverstone                      |                               |
| Home & Ritual   | Spoon Rest         | $24   | Oatmeal, Forest Ash                  |                               |
| Home & Ritual   | Candle Holder      | $36   | Terracotta Bare, Ink                 | Taper candles                 |
| Sets            | Morning Coffee Set | $90   | Mixed                                | Mug + carafe + tray           |
| Sets            | Dinner for Two     | $150  | Mixed                                | 2 plates, 2 bowls, 2 tumblers |

**Glaze colourways** (these recur across products): **Oatmeal** (warm cream),
**Riverstone** (grey-blue), **Terracotta Bare** (raw, unglazed clay), **Forest Ash**
(soft sage), **Ink** (deep charcoal). Colours and prices map to the style guide.

> For any product where I haven't written a description, **[Hint]** keep it to one or two
> honest sentences: what it is, its size, and a line about how it feels to use. You can
> write these — you don't need to ask me.

### 6.7 Product detail

For a single product, we want:

- A **gallery** — a main image plus 2–3 smaller ones the customer can switch between.
- **Name, price**, and a short description.
- A **glaze selector** (the colour options as swatches). Selecting one updates the main
  image if you can manage it — **[Your call]** if that's too much.
- A **quantity** selector and an **Add to cart** button. After adding, make it obvious it
  worked (and easy to keep shopping or go to the cart).
- A small block of details the customer can expand: **Dimensions**, **Care**,
  **Shipping**. **[Hint]** care text can be shared across products.
- If a piece is sold out, replace Add to cart with a **"Email me when available"** note.
- At the bottom: **"You might also like"** — 3 related pieces.

### 6.8 Cart

- A list of the items in the cart. Each line: thumbnail, name, chosen glaze, unit price,
  a **quantity control**, a line total, and a **remove** action.
- An **order summary**: subtotal, a note that _"Shipping is calculated when we confirm
  your order,"_ and the total so far.
- A **"Proceed to checkout"** button, and a **"Keep shopping"** link.
- If the cart is empty, show a friendly empty state with a button to the Shop.
- The cart should **remember its contents** if the customer refreshes or comes back
  later. **[Hint]** how you persist it is up to you.

### 6.9 Checkout (multi-step)

We'd like this broken into clear **steps** with a visible progress indicator:

1. **Contact** — name, email, phone (phone optional).
2. **Shipping address** — full address fields.
3. **Billing address** — with a **"same as shipping"** shortcut.
4. **Review & place order** — show the full order back to them (items, quantities,
   prices, addresses, and an optional **order notes** box), then the final
   **Place order** button.

Rules from us:

- The customer should be able to move **back** a step without losing what they typed.
- Validate fields **politely** — only complain once they've actually left a field empty
  or wrong, not while they're still typing. **[Your call]** on exact messages.
- The **Place order** button is the one that **sends the order email** to
  `orders@marloweclay.com` (see §3) and then sends the customer to the thank-you page.
- Make it clear, near that button, that **no payment is taken now** and that we'll be in
  touch to arrange it.

### 6.10 Order received (thank-you)

- A warm confirmation: _"Thank you — your order is with us."_
- A short **order summary** and an **order reference** **[Your call]** (any simple
  reference is fine).
- What happens next: _"We'll email you within a day or two to confirm availability and
  arrange payment and shipping."_
- A button back to the Shop.

### 6.11 Utility pages

- **404** — on-brand, friendly, with a link Home and to the Shop.
- **Shipping & Returns** — **[Hint]** a few short paragraphs; you can draft these.
- **Privacy & Terms** — **[Your call]** placeholder is fine for the exercise.

---

## 7. What we care about (and what we don't)

**We care about:**

- It feels calm, warm, and trustworthy, and matches the style guide.
- It works well on a phone.
- The shop → cart → checkout → order email path works end to end.
- It's readable and usable for everyone (good contrast, keyboard-friendly, alt text on
  images).

**We are not asking for (out of scope):**

- Online card payments.
- User accounts / login.
- A blog (nice-to-have only — see below).
- Stock management, discount codes, multi-currency, or an admin panel.

**Nice-to-have, only if you want the practice:** a small **Journal** (blog) with a few
posts about the studio. Skip it without guilt.

---

## 8. Where to find the rest

- Colours, type, spacing, and overall feel → **[Style Guide](./02-style-guide.md)**.
- How you'll actually build all of the above, step by step → **[Study Plan](./03-study-plan.md)**.

Thanks — I'm excited to see it take shape.
— Mara
