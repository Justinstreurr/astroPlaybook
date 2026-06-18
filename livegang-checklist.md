# Livegang-checklist — Astro + Sanity

**Benchmark:** Astro (latest major — currently Astro 6) + Sanity CMS, with Vercel as the default host. Translated from the Schurq Next.js livegang-checklist so items align 1:1 where possible. Items marked **(Astro Δ)** are Astro-specific deltas.

**Use:** Check every box before livegang. A failed item on the Never List (§1.14) is an automatic blocker.

> **Automated pre-flight:** The ~60% of §1 items that can be checked from code live in [`verification-prompt.md`](./verification-prompt.md). Run that prompt first with a review agent to fast-track §1 — then this document covers the remaining manual items (§2 functional QA, §3–§7 livegang steps and post-launch monitoring).

---

## 1. Technische QA — agent / Cursor

### 1.1 Architecture & Type Safety

| # | Check | ☐ |
| --- | --- | --- |
| A1 | Project runs on the latest Astro major (**Astro 6+**); `npm ls astro` shows a single copy. | ☐ |
| A2 | TypeScript strict mode via `astro/tsconfigs/strict`; `npx astro check` = 0 errors. | ☐ |
| A3 | `.astro` components are pure presentational — data fetching lives in frontmatter of `src/pages/**` or `src/layouts/**`, not inside components. | ☐ |
| A4 | React islands (`.tsx`) limited to genuinely interactive leaf nodes (forms, state, browser APIs). Default directive is `client:visible` (defers hydration until scrolled into view); `client:load` only for above-the-fold interactive; `client:only` only when SSR would fail. | ☐ |
| A5 | **No hardcoded user-facing strings** — every sentence visible in the DOM traces to Sanity. Verify via `audit:hardcoded` + `audit:parity`. | ☐ |

### 1.2 Data & Sanity CMS integration

| # | Check | ☐ |
| --- | --- | --- |
| A6 | TypeScript interfaces in `src/lib/types.ts` match Sanity schemas (generate via `npm run sanity:typegen`, commit `sanity.types.ts`). | ☐ |
| A7 | Single `requireFetch()` wrapper (`src/lib/sanity.ts`) for required content; `fetchCollection()` for lists; `fetchOptional()` for maybe-present docs. | ☐ |
| A8 | **(Astro Δ)** Draft preview via Sanity Presentation Tool + `src/pages/api/preview.ts` endpoint — stega-safe client. Full draft-mode cookie flow flagged as "scaffolded" until visual-editing plugin is wired. | ☐ |
| A9 | Webhook configured from Sanity → Vercel deploy hook (or equivalent) so published content triggers a rebuild. | ☐ |
| A10 | Sanity API version pinned to a concrete date (`'2024-10-01'`, not `'vX'`). | ☐ |
| A11 | Sanity images served through `sanityImageUrl()` / `optimizeImage()` (`src/lib/images.ts`) with `auto=format&fit=max&q=75` defaults — **call sites exist** (page frontmatter decorates query results); verify with `npm run audit:images` which fails on any bare `cdn.sanity.io` URL in built HTML. | ☐ |
| A11b | **Every editorial image lives in Sanity** (uploaded via `scripts/upload-assets.mjs`, referenced by `scripts/seed.mjs` as proper asset refs). No `/public/assets/*.{jpg,png,webp,…}` remain. `/public/` only holds PWA chrome (`icon-*.png`, `apple-icon.png`, `manifest.webmanifest`, `robots.txt`). | ☐ |
| A11c | **Sanity document `_id`s use dashes, not dots.** Dotted IDs (`service.psychisch`) are silently hidden from anonymous queries with `reason: "permission"` — Sanity reserves that pattern for system namespaces like `drafts.`. Verify every collection's anonymous count matches the seeded count: `curl "https://<projectId>.apicdn.sanity.io/v2024-10-01/data/query/production?query=count(*[_type==%22<type>%22])"` | ☐ |
| A12 | Portable Text renderer (if any block-content field exists) maps to semantic HTML. | ☐ |
| A13 | Tokens scoped: `SANITY_API_READ_TOKEN` for draft-read; `SANITY_API_WRITE_TOKEN` only server-side, never `PUBLIC_*`. | ☐ |

### 1.2b Page builder & component reuse

| # | Check | ☐ |
| --- | --- | --- |
| A109 | **Page-builder model**, not bespoke singletons. Page bodies render via a single `<PageBuilder>` switching on `block._type`. Singletons are fine (home, contact, blog overview, 404) — but a singleton PAGE's body must be `pageBuilder[]` shared blocks, not a one-off field set with dedicated components. Content-only singletons (`siteSettings`, `notFound`) need no pageBuilder. | ☐ |
| A110 | **One component per block type.** Every `_type` in the `pageBuilder` array maps 1:1 to exactly one file in `src/components/blocks/` — no type without a renderer, no orphan component. | ☐ |
| A111 | **No duplicated components.** A pattern on 2+ pages is one shared block reused via the array; design variation is a `variant` field, never a forked copy. Only `PageBuilder.astro` contains a `_type` switch. | ☐ |
| A112 | **Insert-menu grid previews.** `pageBuilder` array has `options.insertMenu.views` with a `grid` + `previewImageUrl`; `public/block-previews/<type>.<ext>` exists for every block type; `npm run screenshots:blocks` regenerates them. | ☐ |

### 1.3 SEO & metadata

| # | Check | ☐ |
| --- | --- | --- |
| A14 | `BaseLayout.astro` composes `<title>`, `<meta name="description">`, canonical, OG, Twitter, and manifest links from props + Sanity `siteSettings`. | ☐ |
| A15 | **(Astro Δ)** `site` in `astro.config.mjs` comes from `process.env.PUBLIC_SITE_URL`; component code reads `import.meta.env.PUBLIC_SITE_URL` via `src/lib/site.ts`. | ☐ |
| A16 | Every page exposes structured SEO (title, description, canonical path, OG image) from Sanity page doc. | ☐ |
| A17 | Fallback OG image (1200×630) at `public/og-fallback.jpg`. | ☐ |
| A18 | Twitter cards: `summary_large_image`, title, description, image. | ☐ |
| A19 | `<meta name="robots" content="noindex, nofollow">` when `PUBLIC_ENV !== 'production'` (set via `isProduction` from `src/lib/site.ts`). | ☐ |
| A20 | JSON-LD builders in `src/lib/jsonld.ts` (typed via `schema-dts`) cover: `WebSite`, `Organization` / `LocalBusiness`, `WebPage`, `BreadcrumbList`. | ☐ |
| A21 | Page-type–specific JSON-LD where applicable: `Article`, `NewsArticle`, `Service`, `Person`, `FAQPage`, `HowTo`, `Product`, `Event`. | ☐ |
| A22 | Exactly **one** `<script type="application/ld+json">` per page, as a single `@graph` array, via `<JsonLd />` in `BaseLayout.astro`. | ☐ |
| A23 | Every entity has a canonical `@id` (URL-based); entities cross-reference by `@id`. | ☐ |
| A24 | No duplicate `Organization` + `LocalBusiness` on the same page. | ☐ |
| A25 | `BreadcrumbList` JSON-LD on every non-home page (emitted by `Breadcrumb.astro`). | ☐ |
| A26 | `@astrojs/sitemap` generates `sitemap-index.xml` at build time; excludes `/studio/**` and `/api/**` via `filter`. | ☐ |
| A27 | `public/robots.txt` (static) points at `sitemap-index.xml`; env-aware noindex meta covers staging. | ☐ |
| A28 | Validated with Google Rich Results Test **and** Schema.org validator — 0 errors. | ☐ |

### 1.4 Favicon, manifest & asset cleanup (SERP-critical)

| # | Check | ☐ |
| --- | --- | --- |
| A29 | `public/icon-512.png` (512×512). | ☐ |
| A30 | `public/icon-192.png` (192×192). | ☐ |
| A31 | `public/apple-icon.png` (180×180). | ☐ |
| A32 | `public/manifest.webmanifest` with `name`, `short_name`, `theme_color`, `background_color`, icon array (192 + 512, including `purpose: "maskable"`), `start_url: /`. | ☐ |
| A33 | `<html lang="nl">` (or project language) matches `manifest.lang`. | ☐ |
| A34 | **Removed** — Astro starter placeholders (`public/favicon.svg`, `public/astro.svg`, etc.) if scaffolded via starter template. | ☐ |
| A35 | **Overridden** — default Sanity Studio favicon when Studio embedded in the site (via custom `studio.components.logo` in `sanity.config.ts`). | ☐ |
| A36 | DevTools → Application → Manifest shows only project icons. | ☐ |
| A37 | Chrome + Safari + Firefox (cache cleared) all show the tab favicon correctly. | ☐ |

### 1.5 Accessibility (WCAG 2.1 AA)

| # | Check | ☐ |
| --- | --- | --- |
| A38 | `<html lang="…">` set in `BaseLayout.astro`. | ☐ |
| A39 | Skip-to-main-content link as the first focusable element. | ☐ |
| A40 | Semantic HTML (`<nav>`, `<main>`, `<article>`, `<aside>`, `<section>`). | ☐ |
| A41 | Every form input has `<label htmlFor>` or `aria-label`. | ☐ |
| A42 | Errors wired: `aria-invalid` + `aria-describedby` link form errors to their fields. | ☐ |
| A43 | `:focus-visible` styles preserved — never `outline: none` without a replacement. | ☐ |
| A44 | Keyboard reachable tab order across every interactive element. | ☐ |
| A45 | Contrast ≥ 4.5:1 (normal text), ≥ 3:1 (large). | ☐ |
| A46 | Meaningful `alt` text on all informative images; `alt=""` on decorative. | ☐ |
| A47 | axe DevTools: 0 critical violations on every page. | ☐ |

### 1.6 Component & UI standards

| # | Check | ☐ |
| --- | --- | --- |
| A48 | Components organized per feature/domain, not per technical type. | ☐ |
| A49 | Components ≤ 200 lines; split larger ones into subcomponents. | ☐ |
| A50 | Shared UI primitives in `src/components/ui/` (or equivalent). | ☐ |
| A51 | Mobile-first responsive design (use chosen breakpoint system consistently). | ☐ |

### 1.7 Performance

| # | Check | ☐ |
| --- | --- | --- |
| A52 | **(Astro Δ)** Static-first output. Only `src/pages/api/**` opts into SSR via `export const prerender = false`. | ☐ |
| A53 | **(Astro Δ)** Sanity CDN URLs pass through `sanityImageUrl()` / `optimizeImage()` — `auto=format&fit=max&q=75`. Verified by `npm run audit:images`, which walks `dist/client/**/*.html` and fails on any bare `cdn.sanity.io` URL. | ☐ |
| A54 | Remote image hosts allow-listed in `astro.config.mjs` → `image.remotePatterns` (`cdn.sanity.io`, etc.). | ☐ |
| A55 | Fonts **self-hosted via `@fontsource` / `@fontsource-variable`** (not `fonts.googleapis.com`). Default `font-display: swap`. Zero external font-CSS requests in built HTML. | ☐ |
| A56 | Third-party scripts via `<script is:inline>` with `async`/`defer` or `@astrojs/partytown` for heavy analytics. | ☐ |
| A56a | **No render-blocking external stylesheets.** `build.inlineStylesheets: 'always'` in `astro.config.mjs` inlines every bundled CSS into `<style>` tags in `<head>`; built HTML contains 0 external `<link rel="stylesheet">` to any CDN (no `fonts.googleapis.com`, no `cdnjs.cloudflare.com`). | ☐ |
| A56b | **Icons via `astro-icon` (inline SVGs at build time).** `@iconify-json/fa6-solid` / `fa6-regular` installed; every icon renders as an inline `<svg>`. **No Font Awesome CDN** — `cdnjs.cloudflare.com` does not appear in built HTML. Zero webfont download for icons. | ☐ |
| A56c | **LCP image preloaded** in `<head>` via `<link rel="preload" as="image" fetchpriority="high">`. On the home page, the hero photo. | ☐ |
| A56d | **Critical webfonts preloaded.** Every webfont used in above-the-fold text (display / headline fonts) is preloaded with `<link rel="preload" as="font" type="font/woff2" crossorigin>` from a `?url` import. Prevents font-swap CLS. | ☐ |
| A56e | **Size-adjusted fallback `@font-face`** per preloaded webfont (e.g. `'Instrument Serif Fallback'` with `size-adjust` / `ascent-override` / `descent-override`), referenced in the font-family chain. CLS < 0.1 with WebPageTest Slow-4G / disabled cache. | ☐ |
| A57 | Lighthouse Performance ≥ 90 on mobile (prod or `astro preview` build). | ☐ |
| A58 | Core Web Vitals: LCP < 2.5s, CLS < 0.1, INP < 200ms. | ☐ |

### 1.8 Security

| # | Check | ☐ |
| --- | --- | --- |
| A59 | `vercel.json` defines: `X-Content-Type-Options: nosniff`. | ☐ |
| A60 | `X-Frame-Options: DENY` globally; `SAMEORIGIN` override for `/studio/*`. | ☐ |
| A61 | `Referrer-Policy: strict-origin-when-cross-origin`. | ☐ |
| A62 | `Permissions-Policy: camera=(), microphone=(), geolocation=()`. | ☐ |
| A63 | `Strict-Transport-Security` on production. | ☐ |
| A64 | `PUBLIC_*` env vars contain zero secrets. | ☐ |
| A65 | **(Astro Δ)** `astro dev` bound to `127.0.0.1` (default) — avoid `--host 0.0.0.0` on production dev mirrors. | ☐ |
| A66 | Studio route (`/studio/**`) requires Sanity OAuth login in production. | ☐ |
| A67 | HTTPS-only; production redirects http → https. | ☐ |

### 1.9 Forms & API

| # | Check | ☐ |
| --- | --- | --- |
| A68 | **(Astro Δ)** Form submits to `src/pages/api/<endpoint>.ts` (`export const prerender = false`). | ☐ |
| A69 | Zod schema validates both client-side (pre-submit) and server-side. | ☐ |
| A70 | Honeypot field (`website`) must remain empty — server rejects (or fake-succeeds) when filled. | ☐ |
| A71 | Rate limit on the API endpoint (in-memory for MVP; Upstash/Vercel KV for scale). | ☐ |
| A72 | CORS / origin validation on write endpoints. | ☐ |
| A73 | Error responses are structured; no stack traces to the client. | ☐ |
| A74 | Success state has a clear user-visible confirmation (toast, redirect, or inline). | ☐ |

### 1.10 Error handling & 404

| # | Check | ☐ |
| --- | --- | --- |
| A75 | `src/pages/404.astro` with real navigation to main pages (content from Sanity). | ☐ |
| A76 | **(Astro Δ)** `requireFetch()` fails the build on missing singletons — surfaced in CI. | ☐ |
| A77 | Server errors in `/api/**` logged (Vercel function logs for MVP; Sentry in production). | ☐ |

### 1.11 Environment & deployment

| # | Check | ☐ |
| --- | --- | --- |
| A78 | `.env.example` lists `PUBLIC_SITE_URL`, `PUBLIC_ENV`, `PUBLIC_GTM_ID`, Sanity IDs/tokens. | ☐ |
| A79 | `PUBLIC_SITE_URL` drives canonicals, OG, JSON-LD, sitemap. | ☐ |
| A80 | Redirects for migrated URLs in `astro.config.mjs` → `redirects` or `vercel.json` → `redirects`. | ☐ |
| A81 | `vercel.json` with `framework: "astro"`, headers block, and any `redirects`. | ☐ |
| A82 | `.gitignore` covers `.env*` (except `.env.example`), `.astro`, `dist`, `node_modules`, `.vercel`. | ☐ |
| A83 | `sanity.types.ts` (typegen output) **is** committed. | ☐ |
| A84 | Latest Astro major in `package.json` (see A1). | ☐ |

### 1.12 Sanity Studio

| # | Check | ☐ |
| --- | --- | --- |
| A85 | Global content (nav, footer, contact info) as **singletons** with locked structure. | ☐ |
| A86 | Required fields, slug patterns, and references enforced by Sanity validation. | ☐ |
| A87 | Document previews + field descriptions aid non-technical editors. | ☐ |
| A88 | **(Astro Δ)** Presentation Tool configured with `previewUrl` from `PUBLIC_SITE_URL`. | ☐ |
| A89 | Custom `sanity/structure.ts` groups content logically (Settings, Pages, Content) with dividers. | ☐ |

### 1.13 GTM / GA4

| # | Check | ☐ |
| --- | --- | --- |
| A90 | `<GtmSnippet />` renders nothing unless `PUBLIC_GTM_ID` is set. | ☐ |
| A91 | `PUBLIC_GTM_ID` is the only container reference; never hardcoded. | ☐ |
| A92 | `src/lib/analytics.ts` exports `pushDataLayerFormSubmit`, `pushDataLayerClick`, `pushDataLayerPageView`. | ☐ |
| A93 | SHA-256 hashing of email/phone/name via Web Crypto API for Enhanced Conversions. | ☐ |
| A94 | Consent Mode v2 `default` call fires **before** the GTM loader script. | ☐ |
| A95 | Third-party CMP (Cookiebot / Osano / CookieYes) snippet inlined in `BaseLayout.astro <head>`, loaded **before** `<GtmSnippet />`. CMP drives Consent Mode updates. | ☐ |
| A96 | Page-view tracking uses the `astro:page-load` View Transitions event, not GTM History Change. | ☐ |
| A97 | Every form submit emits `form_submit` with `form_name` + `status` **before** reset. | ☐ |
| A98 | CMP account configured for the client's domain; consent categories mapped (necessary / statistics / marketing) and CMP is TCF 2.2 compliant. | ☐ |

### 1.14 Never List — automatic rejection

Any failure here blocks livegang. Fix first.

| # | Check | ☐ |
| --- | --- | --- |
| A99 | **No hardcoded content** — every user-facing string traces to Sanity via `audit:hardcoded` + `audit:parity`. | ☐ |
| A100 | **No hardcoded URLs** — absolute URLs derive from `PUBLIC_SITE_URL`. | ☐ |
| A101 | **No data fetching inside components** — only frontmatter of pages / layouts. | ☐ |
| A102 | **No multiple JSON-LD scripts per page** — always one `@graph`. | ☐ |
| A103 | **No default starter assets** (Astro placeholder favicons / logos, default Sanity Studio favicon). | ☐ |
| A104 | **No implicit `any`** — `astro check` reports 0 errors. | ☐ |
| A105 | **No unauthenticated Studio write routes in production.** | ☐ |
| A106 | **No pre-Astro-6 (or older-than-latest major).** | ☐ |
| A107 | **Certified CMP (Cookiebot / Osano / CookieYes) installed** and loads before GTM. No self-rolled consent banner in the repo. | ☐ |
| A108 | **No hardcoded editorial image paths** — `/assets/*.{jpg,png,webp,…}` in source fails `audit:hardcoded` via banned-regex; every editorial image lives in Sanity. | ☐ |
| A109b | **No duplicated components** — a visual pattern on 2+ pages is one shared block (variant field), never a second copy. One block `_type` ↔ one component; only `PageBuilder.astro` holds a `_type` switch. | ☐ |
| A110b | **No bespoke singleton pages** — fixed-route pages (home, contact, …) may be singletons, but their body composes from the shared block library via `pageBuilder[]`, not hand-assembled one-off sections. | ☐ |

---

## 2. Functionele QA — manual

### 2.1 Responsive & visual

| # | Check | Wie | ☐ |
| --- | --- | --- | --- |
| F1 | Desktop (Chrome, Safari, Firefox). | 🟠 | ☐ |
| F2 | Tablet (iPad formaat). | 🟠 | ☐ |
| F3 | Mobiel (iPhone + Android). | 🟠 | ☐ |
| F4 | Alle afbeeldingen laden correct (geen broken). | 🟠 | ☐ |
| F5 | Animaties / hover-effecten werken zoals ontworpen. | 🟠 | ☐ |
| F6 | Typografie consistent met design (font, grootte, regelafstand). | 🟠 | ☐ |

### 2.2 Functionaliteit

| # | Check | Wie | ☐ |
| --- | --- | --- | --- |
| F7 | Alle interne links werken. | 🟣 | ☐ |
| F8 | Externe links openen in nieuw tabblad (`rel="noopener noreferrer"`). | 🟣 | ☐ |
| F9 | Contactformulier verstuurt correct + bevestiging zichtbaar + server log (of e-mail) ontvangen. | 🟣 | ☐ |
| F10 | Overige formulieren werken (offerte, nieuwsbrief, etc.). | 🟣 | ☐ |
| F11 | Navigatie op alle devices (incl. mobile hamburger). | 🟠 + 🟣 | ☐ |
| F12 | Zoekfunctie werkt (indien aanwezig). | 🟣 | ☐ |
| F13 | 404 pagina toont bij niet-bestaande URL. | 🟣 | ☐ |

### 2.3 CMS & content

| # | Check | Wie | ☐ |
| --- | --- | --- | --- |
| F14 | Content wijziging in Sanity → webhook → verschijnt op staging. | 🟣 | ☐ |
| F15 | Nieuwe pagina aanmaken in Sanity → correct gerenderd. | 🟣 | ☐ |
| F16 | Afbeelding wijzigen in Sanity → correct op frontend. | 🟣 | ☐ |
| F17 | Geen placeholder/lorem ipsum zichtbaar. | 🟠 | ☐ |
| F18 | Presentation Tool preview werkt (zelfs als alleen published perspective, scaffolded). | 🟣 | ☐ |

### 2.4 Accessibility (manual)

| # | Check | Wie | ☐ |
| --- | --- | --- | --- |
| F19 | Tab-volgorde logisch, skip-link werkt, alle interactieve elementen bereikbaar. | 🟣 | ☐ |
| F20 | Screen-reader spot-check (VoiceOver / NVDA) op home + contact. | 🟣 | ☐ |
| F21 | Focus-indicatoren zichtbaar op alle interactieve elementen. | 🟠 | ☐ |

### 2.5 Performance & SEO

| # | Check | Wie | ☐ |
| --- | --- | --- | --- |
| F22 | Lighthouse Performance ≥ 90 (mobile). | 🟣 | ☐ |
| F23 | Lighthouse Accessibility ≥ 90. | 🟣 | ☐ |
| F24 | Lighthouse Best Practices ≥ 90. | 🟣 | ☐ |
| F25 | Lighthouse SEO ≥ 90. | 🟣 | ☐ |
| F26 | Favicon zichtbaar in Chrome/Safari/Firefox (cache geleegd). | 🟠 | ☐ |
| F27 | OG-image preview correct via opengraph.xyz / LinkedIn Post Inspector. | 🟣 | ☐ |
| F28 | Twitter card preview correct via Twitter Card Validator. | 🟣 | ☐ |
| F29 | Rich Results Test + Schema.org validator: 0 errors. | 🟣 | ☐ |
| F30 | securityheaders.com: score ≥ A. | 🟣 | ☐ |

### 2.6 GTM / GA4

| # | Check | Wie | ☐ |
| --- | --- | --- | --- |
| F31 | GTM container gepubliceerd. | 🟣 | ☐ |
| F32 | GTM Preview: `page_view` vuurt bij first load. | 🟣 | ☐ |
| F33 | GTM Preview: `page_view` vuurt op `astro:page-load` (View Transitions). | 🟣 | ☐ |
| F34 | GTM Preview: `click` event vuurt op links/buttons/`[data-track]`. | 🟣 | ☐ |
| F35 | GTM Preview: `form_submit` event vuurt na succesvol versturen + juiste `form_name`. | 🟣 | ☐ |
| F36 | GTM Preview: `enhanced_conversions` object aanwezig met gehashte waarden. | 🟣 | ☐ |
| F37 | GA4 DebugView: events komen binnen. | 🟣 | ☐ |
| F38 | GA4 Realtime: pageviews zichtbaar. | 🟣 | ☐ |
| F39 | DataLayer variabelen in GTM dashboard gedefinieerd. | 🟣 | ☐ |

---

## 3. Voorwaarden livegang

| Check | Wie | ☐ |
| --- | --- | --- |
| §1 Technische QA volledig afgevinkt — geen Never List failures. | 🟣 | ☐ |
| §2 Functionele QA volledig afgevinkt. | 🟠 + 🟣 | ☐ |
| Design feedback verwerkt, klant akkoord. | 🟠 | ☐ |
| Livegang-datum bevestigd met klant. | 🔵 | ☐ |
| Klant geïnformeerd over verwachte downtime. | 🔵 | ☐ |
| DNS-gegevens beschikbaar. | 🔵 | ☐ |
| Content in Sanity staat (of klant eigenaar). | 🔵 | ☐ |

---

## 4. Livegang — nieuw domein

| # | Stap | Wie | ☐ |
| --- | --- | --- | --- |
| 1 | Vercel project aan productie-domein gekoppeld. | 🟣 | ☐ |
| 2 | Productie-env vars in Vercel (incl. `PUBLIC_SITE_URL`, `PUBLIC_ENV=production`). | 🟣 | ☐ |
| 3 | DNS (A of CNAME) naar Vercel. | 🟣 | ☐ |
| 4 | SSL automatisch actief. | 🟣 | ☐ |
| 5 | DNS-propagatie afwachten. | 🟣 | ☐ |
| 6 | Visuele check op productie-domein. | 🟣 | ☐ |
| 7 | HTTPS redirect werkt. | 🟣 | ☐ |
| 8 | www / non-www redirect volgens voorkeur. | 🟣 | ☐ |
| 9 | `sitemap-index.xml` bereikbaar. | 🟣 | ☐ |
| 10 | `robots.txt` allow op productie (geen staging-noindex lekken). | 🟣 | ☐ |
| 11 | `<meta name="robots">` absent in productie-build (envelope van `PUBLIC_ENV`). | 🟣 | ☐ |
| 12 | Google Search Console: domein + sitemap indienen. | 🟣 | ☐ |
| 13 | Rich Results Test op productie-URLs. | 🟣 | ☐ |
| 14 | securityheaders.com: ≥ A. | 🟣 | ☐ |
| 15 | GA4 Realtime: events binnen. | 🟣 | ☐ |
| 16 | Formulieren op productie getest. | 🟣 | ☐ |
| 17 | Sanity → content wijziging → webhook → rebuild → live. | 🟣 | ☐ |
| 18 | Favicon + OG-images op productie-URL (opengraph.xyz). | 🟣 | ☐ |
| 19 | PM informeren. | 🟣 → 🔵 | ☐ |

---

## 5. Livegang — migratie (bestaande site vervangen)

### Voorbereiding

| # | Stap | Wie | ☐ |
| --- | --- | --- | --- |
| M1 | 301 redirect-mapping opstellen (crawl oude sitemap). | 🟣 | ☐ |
| M2 | Redirects in `vercel.json` (of `astro.config.mjs` `redirects`). | 🟣 | ☐ |
| M3 | Redirects testen op staging. | 🟣 | ☐ |
| M4 | Backup oude site. | 🟣 | ☐ |
| M5 | Livegang-tijdstip afspreken. | 🔵 + 🟣 | ☐ |
| M6 | Rollback-plan vastgelegd. | 🟣 | ☐ |

### DNS-migratie

| # | Stap | Wie | ☐ |
| --- | --- | --- | --- |
| M7 | DNS-records naar Vercel. | 🟣 | ☐ |
| M8 | SSL actief. | 🟣 | ☐ |
| M9 | DNS-propagatie. | 🟣 | ☐ |
| M10 | Visuele check. | 🟣 | ☐ |

### Post-migratie

| # | Stap | Wie | ☐ |
| --- | --- | --- | --- |
| M11 | HTTPS redirect. | 🟣 | ☐ |
| M12 | www redirect. | 🟣 | ☐ |
| M13 | 301-steekproef op productie (10+ oude URL's). | 🟣 | ☐ |
| M14 | Geen 404 op belangrijke oude URL's (Screaming Frog). | 🟣 | ☐ |
| M15 | Sitemap bereikbaar + correct. | 🟣 | ☐ |
| M16 | robots op allow. | 🟣 | ☐ |
| M17 | Search Console: sitemap opnieuw indienen, oude 404's monitoren. | 🟣 | ☐ |
| M18 | Rich Results Test op productie. | 🟣 | ☐ |
| M19 | securityheaders.com ≥ A. | 🟣 | ☐ |
| M20 | GA4 Realtime events. | 🟣 | ☐ |
| M21 | Formulieren op productie. | 🟣 | ☐ |
| M22 | Sanity content change → live. | 🟣 | ☐ |
| M23 | Favicon + OG-images op productie. | 🟣 | ☐ |
| M24 | PM informeren. | 🟣 → 🔵 | ☐ |

---

## 6. Post-livegang monitoring (48 uur)

| # | Check | Wie | Wanneer | ☐ |
| --- | --- | --- | --- | --- |
| N1 | Website bereikbaar (no downtime). | 🟣 | Dag 1 | ☐ |
| N2 | Search Console: geen nieuwe crawl-errors. | 🟣 | Dag 2 | ☐ |
| N3 | GA4: traffic en events binnen. | 🟣 | Dag 2 | ☐ |
| N4 | Vercel runtime logs: geen error-spikes. | 🟣 | Dag 1–2 | ☐ |
| N5 | Bij migratie: 301's werken nog. | 🟣 | Dag 2 | ☐ |
| N6 | Klant meldt geen problemen. | 🔵 | Dag 1–2 | ☐ |
| N7 | Monitoring afgerond — melden PM. | 🟣 → 🔵 | Na 48u | ☐ |

---

## 7. Rollback

| Stap | Actie | Wie |
| --- | --- | --- |
| 1 | Probleem identificeren. | 🟣 |
| 2 | PM + klant informeren. | 🔵 |
| 3 | Fix forward (klein probleem, direct oplossen). | 🟣 |
| 4 | **OF** Vercel deployment rollback naar vorige stabiele versie. | 🟣 |
| 5 | Post-mortem. | 🟣 + 🔵 |
| 6 | Nieuwe livegang-datum. | 🔵 |
