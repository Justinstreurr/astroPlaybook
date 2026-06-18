# Verification prompt — Astro + Sanity

Paste this prompt to an agent after a scaffolding pass is finished. The agent walks the full checklist, reports pass / partial / fail per category, and returns file references to fix.

---

```
You are auditing an Astro + Sanity project against the universal Astro + Sanity livegang-checklist at docs/astro-sanity/livegang-checklist.md.

TASK:

Walk items A1..A112 of the technical QA (sections 1.1 through 1.14, incl. §1.2b page builder & component reuse). For each, report:

  ✅ PASS    — implemented correctly; include file:line reference.
  🟡 PARTIAL — implemented but insufficient; describe what is missing.
  ❌ FAIL    — absent or broken; describe where it should live.

Group results by checklist section. End with a summary table:

| Section | ✅ | 🟡 | ❌ | Total |

Be exhaustive, terse, and evidence-based. Do NOT propose fixes. Do NOT mutate files.

VERIFICATION STEPS (run in order):

1. Confirm latest Astro major (A1): run `npm ls astro` and compare to the latest on npm via `npm view astro version`. Record both.

2. `npx astro check` → count errors, warnings, hints (A2, A104).

3. `npm run audit:hardcoded` → must pass (A5, A99).

4. `npx astro build` → must succeed (A1, A52, A75).

5. `npm run audit:parity` → must pass (A5, A99, A100).

5b. `npm run audit:images` → must pass (A11, A53). Walks `dist/client/**/*.html` for any bare `cdn.sanity.io` URL missing `auto` / `fit` / `q` / `w` query params. Also warns on `<img>` without explicit `width` / `height`.

5c. `grep -rc 'cdnjs.cloudflare\|font-awesome\|fontawesome\|fonts.googleapis\|fonts.gstatic' dist/client` → must return 0 (A55, A56a, A56b). Neither Font Awesome CDN nor Google Fonts may appear in built HTML — icons come from `astro-icon`, fonts from `@fontsource`.

5c2. `grep -c 'rel="stylesheet"' dist/client/index.html` → must return 0 (A56a). `build.inlineStylesheets: 'always'` in `astro.config.mjs` inlines every CSS bundle into `<style>` tags.

5d. `grep -r 'client:load' src/pages src/components` → should be empty or limited to components that must hydrate above the fold (A4). Default is `client:visible`.

5e. `grep -oE '<link rel="preload"[^>]*as="image"' dist/client/index.html` → must return a match (A56c). The home hero is preloaded.

5f. `grep -oEc '<link rel="preload"[^>]*as="font"' dist/client/index.html` → must return ≥1 (A56d). Critical display webfonts are preloaded.

5g. `grep -oE '@font-face[^}]*Fallback[^}]*size-adjust' dist/client/index.html` → must return a match (A56e). Size-adjusted fallback declared for preloaded webfonts.

6. Inspect `dist/client/**/*.html`:

   - Exactly one `<script type="application/ld+json">` per page (A22, A102).
   - Each script's JSON contains `@graph` with WebSite + Organization + WebPage + BreadcrumbList (A20, A21, A23).
   - Canonical link present; URL matches PUBLIC_SITE_URL (A14, A100).
   - OG + Twitter meta with absolute URLs (A14, A18).
   - `<link rel="icon" sizes="512x512">`, `<link rel="apple-touch-icon">`, `<link rel="manifest">` present (A29, A30, A31, A32).
   - `<meta name="robots" content="noindex, nofollow">` absent when PUBLIC_ENV=production; present on staging (A19).

7. Read `vercel.json`:
   - `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, `Strict-Transport-Security` headers (A59–A63).
   - `/studio/:path*` override with SAMEORIGIN (A60).

8. Read `astro.config.mjs`:
   - `output: 'static'` + `adapter: vercel(...)` (A1, A52).
   - `image.remotePatterns` includes `cdn.sanity.io` (A54).
   - `site:` derives from `process.env.PUBLIC_SITE_URL` with a fallback (A15, A79).
   - `sitemap({ filter })` excludes `/studio` and `/api/` (A26).

9. Read `.env.example`:
   - `PUBLIC_SITE_URL`, `PUBLIC_ENV`, `PUBLIC_GTM_ID`, Sanity IDs/tokens (A78).
   - No secrets have `PUBLIC_` prefix (A64).

10. Read `package.json`:
    - Astro at latest major (A1, A106).
    - React override in place; single React version (npm ls react).
    - Zod present (A69).
    - schema-dts present (A20).
    - `sanity:typegen` script present (A83).

11. Read `src/lib/sanity.ts`:
    - `requireFetch`, `fetchCollection`, `fetchOptional` exports (A7).
    - Throws when PUBLIC_SITE_URL is missing — OR uses a documented fallback.
    - Sanity API version pinned (A10).

12. Read `src/lib/jsonld.ts`:
    - Builders for WebSite, Organization, WebPage, BreadcrumbList, FAQPage, Service, Article, Person (A20, A21).
    - `buildGraph(nodes[])` dedupes by `@id`, sets `@context` at root (A22, A23).

13. Read `src/layouts/BaseLayout.astro`:
    - Renders `<JsonLd>` once per page (A22).
    - Mounts GtmSnippet + AnalyticsTracker (A90, A96).
    - Third-party CMP snippet (Cookiebot / Osano / CookieYes) inlined in `<head>` ABOVE `<GtmSnippet />` (A95, A98).
    - Uses `isProduction` from `src/lib/site.ts` to gate noindex meta (A19).

14. Read every `.astro` page in `src/pages/**`:
    - Passes `graph` prop to `BaseLayout`.
    - Assembles page-specific JSON-LD nodes (WebPage + appropriate page-type).
    - Renders its body through `<PageBuilder blocks={page.pageBuilder} />` — NOT a hand-assembled list of bespoke sections (A109). A page that hard-codes its own section order/components fails.

14b. Page-builder architecture & component reuse (A109–A112):
    - Exactly one renderer: `src/components/PageBuilder.astro` is the only file containing a `_type` switch/map over blocks. `grep -rl "_type ===\|_type:" src/components | grep -v PageBuilder` for stray switches.
    - One component per block type: every `_type` registered in the `pageBuilder` array maps to exactly one file in `src/components/blocks/`. List the array's `of[]` types and the `blocks/` files; they must be 1:1 — no type without a component, no orphan component, no two components for one type.
    - No duplicated components: scan `src/components/blocks/` for near-identical files (same structure, differing only in copy/spacing). Two pages showing the same pattern must reference the same block, distinguished by a `variant` field — not a second component. Report any suspected fork with both file paths.
    - No bespoke `sections/` directory rebuilding what a block already does.
    - `public/block-previews/<type>.<ext>` exists for every block type in the array (A112); count images vs block types.

15. Read `src/components/Breadcrumb.astro`:
    - Emits BreadcrumbList JSON-LD (A25).

16. Read `src/components/forms/ContactForm.tsx`:
    - Submits to `/api/contact` (A68).
    - Honeypot field named `website` (A70).
    - Server-error banner with `role="alert"` (A73).

17. Read `src/pages/api/contact.ts`:
    - Zod schema validation (A69).
    - Honeypot reject (A70).
    - Rate limit (A71).
    - Structured error JSON responses (A73).

18. Read `sanity.config.ts`:
    - Singleton actions locked (no duplicate/delete/unpublish) (A85).
    - Custom structure groups content logically (A89).
    - `projectId` + `dataset` present.

18a-pb. Read the page-builder schemas (A109–A112):
    - A generic `page` document with `title`, `slug`, `seo`, and a `pageBuilder[]` array field.
    - The `pageBuilder` array `of: [...]` registers every block type; one object schema per block under `schemas/blocks/`.
    - `options.insertMenu.views` includes a `grid` view with `previewImageUrl` returning `/block-previews/${type}.<ext>` (A112).
    - Singletons are EXPECTED (home, contact, blog overview, 404). What fails is a BESPOKE singleton: one whose body is hand-built from one-off components instead of `pageBuilder[]` shared blocks. For each singleton page, confirm its render template uses `<PageBuilder>` and its schema body is `pageBuilder[]` (plus optional fixed config) — not a bespoke field set with dedicated one-off components. `siteSettings` (global content) and `notFound` (404 copy) are content singletons without pageBuilder — that's fine.

18b. Validate Sanity document IDs (A11c):
    - `grep -oE "_id: '[a-zA-Z]+\\." scripts/seed.mjs` → must return 0 matches. Dotted IDs (`service.psychisch`) are hidden from anonymous queries — use dashes.
    - Bonus: for each collection type, the anonymous `count(*[_type=="<type>"])` via `https://<projectId>.apicdn.sanity.io/...` must equal the seeded count. If zero, suspect dotted IDs.

19. Read `public/`:
    - `icon-512.png`, `icon-192.png`, `apple-icon.png`, `manifest.webmanifest`, `robots.txt` (A29–A34).
    - **NO `/public/assets/` directory** — editorial images must live in Sanity (A11b, A108). Fail if any `*.{jpg,png,webp,avif,svg}` editorial file exists under `/public/assets/`.
    - No Astro/Sanity starter placeholders.

19b. Read `scripts/`:
    - `upload-assets.mjs` exists and uploads every editorial image to Sanity; writes `audit/asset-map.json` (A11b).
    - `seed.mjs` reads `audit/asset-map.json` and emits asset references (`{ _type: 'image', asset: { _ref, _type: 'reference' } }`), not URL strings.

20. Read `docs/astro-sanity/README.md` — confirms all three docs exist and state "latest Astro major" rule + "every editorial image in Sanity" rule.

RETURN FORMAT:

A markdown report with:
  - Summary table (section × counts).
  - Per-section detailed findings.
  - A "Blockers" list at the end — any ❌ in the Never List (§1.14 items A99–A108).

No proposed fixes. No file mutations.
```
