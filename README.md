# Atelier Dekant

**A full-stack e-commerce store for perfume decants** — customers buy small samples (3–20 ml) of designer and niche fragrances before committing to a full bottle. 1,200+ products, a custom admin panel, and Serbian instant payments (NBS IPS QR).

**Live:** [atelier-dekant.vercel.app](https://atelier-dekant.vercel.app) · **Source code:** private, available on request · **Demo admin:** see [Try the admin panel](#try-the-admin-panel)

![Home page](screenshots/home.jpg)

---

## Highlights

- **Catalog of 1,200+ perfumes** with scent profiles (accords, notes, when to wear), filters by scent family and season, and a "showroom" quick view.
- **Search that forgives typos** — exact matches first, then spelling by ear and typos ("sovaz" → Sauvage, "šanel" → Chanel, "aventis" → Aventus), plus shortcuts like YSL; the same ranking in the header and the shop.
- **Discovery bundles** — curated sets plus a *build-your-own* bundle (3–5 perfumes, tiered discount) that the server re-prices from live data.
- **Scent quiz** — six questions, then a ranked recommendation from the catalog (weighted accord matching, gender fit, budget).
- **"Similar perfumes"** — cosine similarity over accords + Jaccard similarity over notes, capped at two per brand.
- **Verified customer reviews** — only a customer whose order with that perfume was delivered can review it, once per perfume; average, per-star breakdown with filter and sort, moderation in the admin, and `aggregateRating` in structured data.
- **Brand pages** — an A–Z brand index and one statically generated page per brand, with its own metadata, breadcrumbs and sitemap entry.
- **Back-in-stock alerts** — customers ask for an email when a sold-out perfume or volume is back; plus "recently viewed" perfumes.
- **Checkout with coupons, free-shipping threshold and live stock** — stock and coupon usage are reserved atomically in Postgres, so two customers can never buy the last decant or the last coupon use at the same time.
- **IPS QR instant payment** — after ordering, the customer gets a QR code (NBS standard, validated against the official NBS validator) to pay from any Serbian banking app.
- **Admin panel** — sales dashboard, orders with a status workflow (confirmed → shipped with a Post Express tracking number → delivered), "payment received" flag, product editor (images, prices per volume, cost-based price calculator, stock), coupons, bundles, review moderation, shop settings and a CSV of customers who opted in to news.
- **Emails** — designed order emails with bottle pictures and order progress, a review request after delivery, back-in-stock and low-stock emails from a daily scheduled job.
- **AI assistant** (Claude) — a shopping advisor chat on the storefront and "fill notes from a screenshot" in the admin.
- **Production details** — dynamic Open Graph images per product, JSON-LD structured data, per-page metadata and canonicals, sitemap, consent-gated analytics with withdrawable consent, Serbian consumer-law pages, custom 404/500 pages, loading skeletons.

### Lighthouse (mobile, simulated slow 4G)

| Page | Performance | Accessibility | Best practices | SEO |
| --- | --- | --- | --- | --- |
| Home | 92 | 100 | 100 | 100 |
| Shop (1,264 products) | 81 | 100 | 100 | 100 |
| Product | 88 | 100 | 100 | 100 |
| Bundles | 100 | 100 | 100 | 100 |

## Screenshots

| Shop | Product |
| --- | --- |
| ![Shop](screenshots/shop.jpg) | ![Product page](screenshots/product.jpg) |
| **Quick view** | **Search that forgives typos** |
| ![Quick view](screenshots/quick-view.jpg) | ![Search](screenshots/search.jpg) |
| **Discovery bundles** | **Scent quiz** |
| ![Bundles](screenshots/bundles.jpg) | ![Quiz](screenshots/quiz.jpg) |
| **Brand index** | **Link preview (generated per product)** |
| ![Brands](screenshots/brands.jpg) | ![Open Graph card](screenshots/share-card.png) |
| **Admin — orders** (sample data) | **Admin — coupons** (codes hidden) |
| ![Admin orders](screenshots/admin-orders.jpg) | ![Admin coupons](screenshots/admin-coupons.jpg) |

<p align="center"><img src="screenshots/mobile-product.jpg" alt="Mobile product page" width="300"></p>

### Emails (sample data)

<p align="center">
  <img src="screenshots/email-customer.png" alt="Order confirmation email" width="380">
  <img src="screenshots/email-owner.png" alt="New order email for the shop owner" width="380">
</p>

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | **Next.js 16** (App Router, Server Components, Route Handlers, `after()`), **React 19**, **TypeScript** (strict, `exactOptionalPropertyTypes`) |
| Database & auth | **Supabase** — Postgres, Row Level Security, RPC functions, Auth, Storage |
| Styling | CSS Modules with a design-token system (dark/light themes) |
| Email | Resend (HTTP API) |
| AI | Anthropic Claude API |
| Images | `next/image`, `next/og` + `sharp` |
| Hosting | Vercel (cron jobs, edge firewall) |
| Testing | **Vitest** (unit), **Playwright** (end-to-end, desktop + mobile) |
| CI | GitHub Actions — lint, type check, unit tests, build, E2E |

## Engineering decisions worth a look

**The server never trusts the cart.** Prices and totals sent by the browser are ignored. The order API uses only product IDs, volumes and quantities: it reloads prices from the database, expands bundles into line items, recomputes the discount, shipping and total, and only then writes the order.

**Race-free stock and coupons.** Stock (in ml per bottle) and coupon usage are changed inside Postgres functions that check and update in the same transaction — stock rows are locked with `FOR UPDATE` in a consistent order to avoid deadlocks, and the coupon limit is a single conditional `UPDATE`. If anything fails after that point, both are released before the error is returned.

**Row Level Security as the last line of defense.** The public database key that every page carries can't read a single shop table: the catalog, prices, bundles and reviews are read only by the server, and orders, stock, costs and coupons are service-role only. A signed-in customer reaches only their own data. The admin API checks the role on every request, and the read-only demo role is enforced server-side.

**Hard to scrape.** Nothing can be pulled straight from the database, the catalog only answers real browsers, the image optimizer serves only the shop's own images, and bot protection runs at the edge.

**Caching that stays correct.** The catalog is cached and tagged; every admin save invalidates the tag, so the shop is fast for visitors and still updates instantly. The most popular product pages are prebuilt; the rest render on first visit and are then cached.

**A 1,264-product shop that stays light.** The shop page ships only the first 24 products in its HTML (in the same order the client uses, so nothing jumps); the full catalog streams in from a cached JSON route shared with search, the quiz and the wishlist. That cut the shop's HTML from ~1.5 MB to ~100 KB.

**Image processing done once, on the server.** Product photos often come on white backgrounds. A flood-fill algorithm removes the background, crops the bottle and estimates the liquid color for the decant animation. It used to run in every visitor's browser (in a Web Worker, which cut the shop's Total Blocking Time from ~670 ms to ~200 ms); now the same pixel code runs once per image with `sharp` when a perfume is saved.

**Search by ear.** Shoppers here often type perfume names the way they say them. French, Italian and English spellings and Serbian phonetics are mapped onto one sound key, with a bounded edit distance — only when a plain match finds nothing, so a correct query behaves like a plain search. On 1,264 products a query takes a few milliseconds.

**Rate limits that hold on serverless.** In-memory counters reset on every cold start and differ per instance, so the AI chat's daily cap and the coupon brute-force limit live in Postgres (one atomic upsert), keyed by an HMAC of the IP rather than the IP itself.

**Bundle pricing that adds up.** The discounted bundle price is rounded down to 10 RSD and distributed proportionally across items, so line items always sum exactly to the bundle price.

**Honest ratings.** External ratings are entered by the admin from the page they're already viewing — no scraping — and shown with their source. They're deliberately *not* emitted as `aggregateRating` in structured data, because Google requires those to come from the site's own customers.

**Reviews only from real buyers.** Database policies let a customer insert or edit a review only if they have a delivered order containing that perfume, so the rule holds even for requests that bypass the site. Product pages stay static: reviews are cached per perfume and every write invalidates only that perfume.

**Instant payments by the spec.** The IPS QR payload follows the NBS standard, the bank account is validated with ISO 7064 MOD 97-10, and no code is generated for an invalid account — a wrong digit would send money to the wrong place.

## Quality

112 unit tests (pricing, coupons, shipping, bundles, IPS QR, search, emails and more) and 8 end-to-end runs (search, full purchase flow, 404 — desktop and mobile). Lint, type check, tests and build run in CI.

## Try the admin panel

A read-only demo account shows the full admin panel. Everything works for browsing; any change is rejected by the server, and customer names, phone numbers, emails and addresses are masked.

- URL: [atelier-dekant.vercel.app/admin](https://atelier-dekant.vercel.app/admin)
- Email: *available on request*
- Password: *available on request*

---

Built by [FlowiXx00](https://github.com/FlowiXx00). © 2026 — all rights reserved.
