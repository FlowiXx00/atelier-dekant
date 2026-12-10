# Atelier Dekant

**A full-stack e-commerce store for perfume decants** — customers buy small samples (3–20 ml) of designer and niche fragrances before committing to a full bottle. 1,200+ products, a custom admin panel, and Serbian instant payments (NBS IPS QR).

**Live:** [atelier-dekant.vercel.app](https://atelier-dekant.vercel.app) · **Source code:** private, available on request · **Demo admin:** see [Try the admin panel](#try-the-admin-panel)



![Home page](screenshots/home.jpg)

---

## Highlights

- **Catalog of 1,200+ perfumes** with scent profiles (accords, notes, when to wear), filters by scent family and season, and a "showroom" quick view.
- **Search that forgives typos** — exact matches first, then spelling by ear and typos ("sovaz" → Sauvage, "šanel" → Chanel, "aventis" → Aventus), plus shortcuts like YSL; the same ranking in the header and the shop.
- **Discovery bundles** — curated sets plus a *build-your-own* bundle (3–5 perfumes, tiered discount) that the server re-prices from live data.
- **Scent quiz** — four questions while a decant vial fills in the colour of the chosen scents, then the best match with a percentage and reasons (weighted accord matching, gender fit, budget), the top three as a one-click discovery bundle, and a 1080×1920 **Instagram story card** of the result (generated with `next/og`, shared through the phone's share sheet).
- **"Parfem nedelje"** — every Monday a well-rated perfume in stock is 10% off until the next Monday (Belgrade time), shown on a lit showroom pedestal with a live day / hour / minute countdown. Nothing is stored: the pick is a rendezvous hash of the week and the perfume ID, so the shop, the product page and the order check always agree and the pick doesn't move when other perfumes sell out.
- **Advent calendar** (`/adventski-kalendar`, and a card on the home page December 1–24) — a New Year night scene (twinkling garland, baubles, fireworks, a countdown to midnight on January 1, confetti when today's door opens) with 24 doors that swing open: every day one perfume is 15% off for that day only, picked like the weekly deal and never the weekly perfume. Earlier doors show what was behind them, later ones say when they open.
- **"Never at a loss" profit guard** — every order is priced on the server by one function that the cart also calls for its total, so the cart never shows a number the order won't keep. Promotions only pick perfumes that stay profitable at their discount (decant cost from the admin price calculator, or a safe 74% of the price when no cost is entered), no line is sold below its cost, and if stacked discounts would still lose money the coupon is cut first and free shipping dropped last. A changed total is never charged silently: the order asks the customer to confirm.
- **Top parfemi** (`/top-parfemi`, and a podium on the home page: number 1 on a velvet throne, 2 and 3 on lower steps) — like the Fragrantica Community Awards: per year the categories Women's, Men's, Unisex, Niche, Men's favourite women's and Women's favourite men's, each with the full top 10 at the real places: perfumes the shop sells link to their page with the price, the others are shown by name with "Trenutno nije na stanju" (currently out of stock); once the owner adds such a perfume to the shop under the same name it links up by itself, with its real image. Every place lights up on hover, like the shop cards. The owner fills them in the admin by pasting the list copied from Fragrantica: places and perfumes are recognised and matched to the catalog automatically; plus an automatic "best rated of all time" list from the Fragrantica rating and vote count (a vote-weighted average, at most two per brand).
- **Admin > Akcije** — the owner chooses the 5 bottles in the home page shop window (or lets the site / the dice choose), switches the weekly deal and the advent calendar on or off, sets their discounts, picks the perfume for any week or advent day by hand or with a "random" button, and keeps the yearly top lists; each perfume shows the biggest discount it can take without a loss, and the server refuses more.
- **Gift vouchers** (`/poklon-vaucer`) — 2.000 / 3.000 / 5.000 RSD, bought like a product and paid by IPS transfer; the code is created and emailed as a gift card only when the admin marks the order paid. It works as a prepaid balance in the cart (perfumes and shipping, several orders, 12 months), redeemed under a row lock and given back if an order is cancelled.
- **Product page extras** — "Isprskaj" (a spray of mist from the bottle with the main accords drifting up), "Kako se miris menja" (a slider through the hours after spraying: opening, heart, base), one-tap questions for the AI advisor, and **"Za tebe X%"**: a taste match computed in the browser only, from what the visitor looked at, put in the cart or wishlist, the quiz and their shelf (cosine over accords), also as a small heart on shop cards for strong matches.
- **"Moja polica"** — the account page shows every perfume the customer has received as bottles on a shelf, with 👍/👎 (which also tune the taste match), collection badges and a suggestion from what they liked.
- **Newsletter with a welcome code** — a card that slides in after a while (and a form in the footer) gives a single-use 5% code for a first order, tied to that email and checked again at checkout.
- **"Na slepo" blind box** — 3 × 5 ml for a fixed price; the customer picks who it's for and optionally a scent family, the server picks well-rated perfumes they haven't ordered before, the decants arrive numbered, and the names are revealed by email two days after delivery (hidden in the order history and emails until then).
- **Loyalty bottle** — every 5th delivered order earns a one-time 1,500 RSD code, shown on the account page as a filling decant and sent by email; a unique row per milestone makes it impossible to earn twice.
- **Perfume duel** (`/uporedi?a=…&b=…`) — two perfumes side by side: accord similarity, mirrored accord and season bars, price per ml, and who "wins" what (a gap too small to matter is a draw). Plus **occasion pages** (`/prilike/posao`, `/prilike/prvi-sastanak`…) built on the quiz scoring, a **"how long will it last"** calculator on every product page, and a **gift option** at checkout (free wrapping, card message, no price in the package).
- **"Similar perfumes"** — cosine similarity over accords + Jaccard similarity over notes, capped at two per brand.
- **Verified customer reviews** — only a customer whose order with that perfume was delivered can review it (enforced by Row Level Security), once per perfume; average, per-star breakdown with filter and sort, editing and deleting your own review, moderation in the admin, and `aggregateRating` in structured data.
- **Brand pages** (`/brendovi`, `/brendovi/dior`) — an A–Z brand index and one statically generated page per brand, with its own metadata, breadcrumbs and sitemap entry.
- **"Javi mi kad bude na stanju"** — customers ask for an email when a sold-out perfume or volume is back; it goes out automatically after a stock top-up, a cancelled order or an admin save. Plus "recently viewed" perfumes (kept only in the browser).
- **Checkout with coupons, free-shipping threshold and live stock** — stock and coupon usage are reserved atomically in Postgres, so two customers can never buy the last decant or the last coupon use at the same time.
- **IPS QR instant payment** — after ordering, the customer gets a QR code (NBS standard, validated against the official NBS validator) to pay from any Serbian banking app.
- **Admin panel** — sales dashboard, orders with status workflow (confirmed → shipped with a Post Express tracking number → delivered), "payment received" flag and customer emails, product editor (images, prices per volume, cost-based price calculator, stock), promotions, coupons, bundles, review moderation, shop settings, and a CSV of customers who opted in to news.
- **After-sale emails** — a daily Vercel Cron job asks for a review a few days after delivery and emails the owner which bottles are running out; guest orders join the customer's account automatically once they sign in with the same confirmed email.
- **AI assistant** (Claude) — a shopping advisor chat on the storefront and "fill notes from a screenshot" in the admin.
- **Motion** — scroll reveal with a cascade for cards, a soft page transition on navigation, a counting total, price "pop" when the volume changes, animated nav underline and button shine; no animation library, never delays the first paint and fully off with "reduce motion".
- **"Kako nastaje dekant"** — the About page shows how a decant is made as a small animation drawn in code: the cap comes off the original bottle, a pipette takes the perfume and drips it through a funnel into a 10 ml glass vial, which gets its atomizer. SVG and one 11-second CSS timeline, a few KB instead of a 1.9 MB photo; it pauses off screen and shows the finished decant and the steps as a list with "reduce motion".
- **Logo as code** — the mark (an arched niche with a decant and a sparkle) and the Bodoni Moda wordmark, outlined into SVG paths, are one React component used by the header, footer, admin, favicon, app icons and the generated share cards: no image files, sharp at any size, and it follows the light or dark theme.
- **Production details** — dynamic Open Graph images per product, JSON-LD structured data, per-page metadata and canonicals, sitemap, consent-gated analytics with withdrawable consent, Serbian consumer-law pages (terms, privacy, cookies, withdrawal form), help pages in one calm template (how to buy as numbered steps, an FAQ accordion that works without JavaScript, the key deadlines and prices up front), custom 404/500 pages, loading skeletons, transactional email.

### Lighthouse (mobile, simulated slow 4G)

| Page | Performance | Accessibility | Best practices | SEO |
| --- | --- | --- | --- | --- |
| Home | 92 | 100 | 100 | 100 |
| Shop (1,264 products) | 81 | 100 | 100 | 100 |
| Product | 88 | 100 | 100 | 100 |
| Bundles | 100 | 100 | 100 | 100 |

## Screenshots

| Shop | Product page ("Za tebe 91%", advent price) |
| --- | --- |
| ![Shop](screenshots/shop.jpg) | ![Product page](screenshots/product.jpg) |
| **Quick view** | **Search that forgives typos** |
| ![Quick view](screenshots/quick-view.jpg) | ![Search](screenshots/search.jpg) |
| **Advent calendar — today's door, open** | **Advent card on the home page** |
| ![Advent calendar](screenshots/advent-calendar.jpg) | ![Advent card](screenshots/advent-home.jpg) |
| **"Isprskaj" — the accords drift up** | **"Kako se miris menja"** |
| ![Spray](screenshots/product-spray.jpg) | ![Scent timeline](screenshots/scent-timeline.jpg) |
| **Gift voucher** | **Cart — voucher line, server-priced total** |
| ![Gift voucher](screenshots/gift-voucher.jpg) | ![Cart](screenshots/cart.jpg) |
| **Discovery bundles** | **Scent quiz** |
| ![Bundles](screenshots/bundles.jpg) | ![Quiz](screenshots/quiz.jpg) |
| **Top parfemi** | **Brand index** |
| ![Top perfumes](screenshots/top-perfumes.jpg) | ![Brands](screenshots/brands.jpg) |
| **Newsletter — 5% welcome code** | **About — "Kako nastaje dekant", drawn in code** |
| ![Newsletter](screenshots/newsletter.jpg) | ![How a decant is made](screenshots/about.jpg) |
| **Admin — Akcije: home page shop window** | **Admin — Akcije: weekly deal planner** |
| ![Admin shop window](screenshots/admin-shop-window.jpg) | ![Admin weekly deal](screenshots/admin-weekly.jpg) |
| **Admin — orders** (sample data) | **Admin — coupons** (codes hidden) |
| ![Admin orders](screenshots/admin-orders.jpg) | ![Admin coupons](screenshots/admin-coupons.jpg) |
| **Link preview (generated per product)** | **Mobile product page** |
| ![Open Graph card](screenshots/share-card.png) | <img src="screenshots/mobile-product.jpg" alt="Mobile product page" width="300"> |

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
| Styling | CSS Modules with a design-token system (light/dark themes); Cormorant Garamond + Inter, self-hosted with `next/font` |
| Email | Resend (HTTP API) |
| AI | Anthropic Claude API |
| Images | `next/image`, `next/og` + `sharp` |
| Hosting | Vercel (cron jobs, edge firewall) |
| Testing | **Vitest** (unit), **Playwright** (end-to-end, desktop + mobile) |
| CI | GitHub Actions — lint, type check, unit tests, build, E2E |

## Engineering decisions worth a look

**The server never trusts the cart.** Prices and totals sent by the browser are ignored. `app/api/orders/route.ts` uses only product IDs, volumes and quantities: it reloads prices from the database, expands bundles into line items, recomputes the discount, shipping and total, and only then writes the order.

**Never at a loss, by construction.** One pricing function (`price-order.ts`) prices both the cart and the order. Decant costs come from the admin's price calculator and never leave the server; promotions only pick perfumes that stay profitable at their discount, every line is floored at its cost, and an order-level guard (`profit-guard.ts`) cuts the coupon before it ever touches free shipping. A test sweeps order sizes to prove the profit can't go negative.

**Race-free stock, coupons and vouchers.** Stock (in ml per bottle), coupon usage and gift voucher balances are changed inside Postgres functions (`consume_perfume_stock`, `redeem_coupon`, `redeem_voucher` — see `db/migrations`) that check and update in the same transaction — stock rows are locked with `FOR UPDATE` in a consistent order to avoid deadlocks, and the coupon limit is a single conditional `UPDATE`. If anything fails after that point, all three are released before the error is returned.

**Row Level Security as the last line of defense.** The public Supabase key that every page carries can't read a single shop table: the catalog, prices, bundles and reviews are read only by the server (service role, cached), and orders, stock, costs, coupons, vouchers and the promotion schedule are service-role only (so nobody can peek at tomorrow's advent door). A signed-in customer reaches only their own profile, addresses, wishlist, alerts and review. The admin API checks the role on every request, and the read-only demo role is enforced server-side, not just hidden in the UI (`require-admin.ts`).

**Built for a traffic spike.** The home, shop, product, brand and info pages are static and served by the CDN; the catalog JSON is CDN-cached; the chat's availability comes with the page; and the cart total is priced from the cached catalog without touching the database or Supabase Auth. Only placing an order, signing in, the account pages, the admin and the AI chat reach the database.

**Hard to scrape.** Nothing can be pulled straight from the database (above). The catalog JSON answers only browsers on the shop's own pages, checked in `proxy.ts`, which runs before the CDN cache. AI-training and SEO crawlers are turned away in `robots.txt`. The image optimizer serves only the shop's own images, so it can't be used as a free image proxy, and product photos can't be saved with a right-click or long-press. Vercel's Bot Protection and AI-bot rules at the edge do the heavy lifting.

**Caching that stays correct.** The catalog, decant costs and promotion settings are cached with `unstable_cache` under one tag; every admin save calls `revalidateTag`, so the shop is fast for visitors and still updates instantly. The weekly and advent picks are computed on read from the cached data, so they switch exactly at midnight. The 60 most popular product pages are prebuilt; the rest render on first visit and are then cached.

**A 1,266-product shop that stays light.** The shop page ships only the first 24 products in its HTML (same "recommended" order the client uses, so nothing jumps); the full catalog streams in from a CDN-cached JSON route shared with search, the quiz and the wishlist. That cut the shop's HTML from ~1.5 MB to ~100 KB. The list carries only what cards and filters need (no notes, one image); the quick view fetches one perfume's notes when it opens.

**Image processing done once, on the server.** Product photos come from many sources, often on white backgrounds. A flood-fill algorithm removes the background, crops the bottle and estimates the liquid color for the decant animation. It used to run in every visitor's browser (in a **Web Worker** with `OffscreenCanvas`, which already cut the shop's Total Blocking Time from ~670 ms to ~200 ms). Now the same pixel code runs **once per image on the server** with `sharp` when a perfume is saved (`render-cutout.ts`), and the shop shows the finished WebP straight from Storage.

**Search by ear.** Shoppers here often type perfume names the way they say them. `search.ts` maps French, Italian and English spellings and Serbian phonetics onto one sound key and falls back to a bounded edit distance — but only when a plain match finds nothing, so a correct query behaves like a plain search. On the 1,266-product catalog a query takes a few milliseconds.

**Rate limits that hold on serverless.** In-memory counters reset on every cold start and differ per instance, so the AI chat's daily cap and the coupon and voucher brute-force limits live in Postgres (`hit_rate_limit`, one atomic upsert), keyed by an HMAC of the IP rather than the IP itself.

**Bundle pricing that adds up.** `priceBundle` rounds the discounted price down to 10 RSD and distributes it proportionally across items, so line items always sum exactly to the bundle price (covered by tests).

**Honest ratings.** Fragrantica ratings are entered by the admin through a bookmarklet that reads the page they're already viewing — no scraping. A title-matching check warns when the open page looks like a different flanker ("Elixir", "Le Parfum"…). Ratings are shown with their source and are deliberately *not* emitted as `aggregateRating` in structured data, because Google requires those to come from the site's own customers — the shop's own verified reviews are.

**Reviews only from real buyers.** The `product_reviews` RLS policies let a customer insert or edit a review only if they have a delivered order containing that perfume, so the rule holds even for requests that bypass the site. A database trigger sets the public name ("Marko P.") from the profile, so nobody can post under another name. Product pages stay static: reviews are cached per perfume and every write invalidates only that perfume's tag.

**Instant payments by the spec.** `features/orders/lib/ips-qr.ts` builds the NBS IPS QR payload, validates the bank account with ISO 7064 MOD 97-10, and refuses to generate a code for an invalid account — a wrong digit would otherwise send money to the wrong place.



## Try the admin panel

A read-only demo account shows the full admin panel. Everything works for browsing; any change is rejected by the server, and customer names, phone numbers, emails and addresses are masked.

- URL: [atelier-dekant.vercel.app/admin](https://atelier-dekant.vercel.app/admin)
- Email: *available on request*
- Password: *available on request*

## Tests

```
✓ unit  183 tests — pricing, profit guard (never negative), coupons, gift vouchers, shipping, bundles, IPS QR, rating matching, demo masking, reviews, brands, stock alerts, tracking, server image processing, bot filter, robots.txt, search, low-stock report, order emails, quiz, weekly deal, advent calendar, admin promotion and shop window picks, top lists (categories, perfumes outside the range, paste import), blind box, loyalty, decant duration, duel, occasions, taste match, shelf, scent timeline, newsletter, header navigation
✓ e2e    28 tests — search (exact and misspelled), quiz to a bundle in the cart, blind box to the cart, duel, occasion page, full purchase flow (product → cart → coupon → checkout as a gift → confirmation), gift voucher checkout without an address, advent door, spray and scent timeline, newsletter code, the product page's floating cart bar, scroll reveal, 404 — desktop and mobile
```

The E2E suite intercepts the order, coupon and newsletter endpoints, so it exercises the real UI without writing to the database. Lint, type check, unit tests, build and E2E run in CI.

---

Built by [FlowiXx00](https://github.com/FlowiXx00). © 2026 — all rights reserved.
