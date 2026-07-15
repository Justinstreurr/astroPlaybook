# Astro + Sanity — universal playbook

This is the **`astro-sanity-playbook` repo** — the single source of truth for every Astro + Sanity
website we build. It is **cloned into each project at a pinned release tag** (`docs/astro-sanity/`),
and that tag + commit is recorded in the project's `BUILD-STATE.md`, so every site is reproducible
against the exact playbook version that built it.

- **Maintainers:** edit here, then cut a new tag (`git tag vX.Y.Z && git push --tags`). Don't edit
  the copy inside a project — that's a pinned snapshot.
- **Operators:** you don't clone this by hand — the **Werkwijze** (single operator doc) and
  `DEV-RUNBOOK.md` A5 give the one bootstrap command. The bootstrap lives *outside* this repo (in
  the Werkwijze), because `master-prompt.md`/`build-site.command.md` only exist *after* the clone.

The playbook (this repo) is machine-consumed; the human **process docs** (Proceshandboek, SOP,
Werkwijze) originate in Google Docs. This fork keeps exported copies in [`process-docs/`](./process-docs/)
so the repo is self-contained — see [`process-docs/INDEX.md`](./process-docs/INDEX.md) for links to the
originals, and [`SETUP.md`](./SETUP.md) for running this playbook from your own account. Key files:

## How a project starts

Every project begins with a **design handoff**, in one of two forms — the process detects and handles both, and both converge on the same `docs/design/*.md` specs so the rest of the build is identical:

- **Claude Design handoff** — from [claude.ai/design](https://claude.ai/design): a gzip tarball (~1–3 MB) of HTML/CSS/JSX prototypes, brand tokens, chat transcripts, and assets. It's **binary** — **download it to a file** (export, or `curl -L "https://api.anthropic.com/v1/design/h/<hash>" -o claude-design.tar.gz`) and point the build at the file. Never `WebFetch` the URL: that returns a useless text summary and is the #1 cause of a build that looks nothing like the design.
- **Gemini HTML handoff** — raw HTML (a single `.html` file, a folder, a `.zip`, or a hosted URL). There's no tokens file or transcript, so the agent **derives** the design tokens from the markup and strips the scaffolding Gemini emits that breaks our rules (Tailwind CDN, Google Fonts links, icon-font CDNs, placeholder images).

See [`master-prompt.md`](./master-prompt.md) § *"Operator prompts → 0. Fetch, extract & spec the design handoff"* (variants **0-C** Claude / **0-G** Gemini) for the full reading order. This precedes everything else — **don't scaffold before ingesting the handoff.**

| Document | Use when |
| --- | --- |
| [`DEV-RUNBOOK.md`](./DEV-RUNBOOK.md) | **Start here.** Beginner-proof, click-by-click instructions: design handoff → open Claude Code in Cursor → which prompts to paste, in order → verify → go live. If you only read one file, read this. |
| [`master-prompt.md`](./master-prompt.md) | Starting a new Astro + Sanity project. Orchestrates sub-agents through scaffolding, design, Sanity integration, and livegang prep. Paste the system prompt into your agent, then work the sequenced prompts top-to-bottom. |
| [`livegang-checklist.md`](./livegang-checklist.md) | Before pushing to production. Walks the full technical QA (A1…), functional QA (F1…), and the "Never List" auto-fail items. Mirrors the Schurq Next.js livegang-checklist but translated for Astro. |
| [`verification-prompt.md`](./verification-prompt.md) | Single-run prompt to hand to a review agent after a scaffolding pass. Returns a pass/fail table per category with file references. |
| [`templates/design-spec.template.md`](./templates/design-spec.template.md) | Copied to `docs/design/<page>.md` (one per page) in Phase -1. Durable, per-page design intent that later agents read instead of the 1–3 MB handoff. |
| [`templates/BUILD-STATE.template.md`](./templates/BUILD-STATE.template.md) | Copied to `docs/astro-sanity/BUILD-STATE.md`. The progress ledger — updated at the end of each phase, re-read at the start of each phase after `/clear`. |
| [`templates/page-builder-previews.prompt.md`](./templates/page-builder-previews.prompt.md) | Run after seeding (Operator prompt 6b) to generate screenshot thumbnails for the Studio insert-menu grid — one real screenshot per block type. |
| [`templates/build-site.command.md`](./templates/build-site.command.md) | Installed to `.claude/commands/build-site.md`. **The process.** `/build-site <handoff-url>` runs the whole build via per-phase sub-agents and the verify-to-green loop, stopping only at three human gates (scope, visual design review, launch sign-off). |
| [`templates/settings.json`](./templates/settings.json) | Installed to `.claude/settings.json`. Default is **`bypassPermissions`** — zero prompts, hands-off; use only in a **dedicated, disposable** build repo (it's full trust). For a real safety boundary, switch `defaultMode` to `acceptEdits` (then the read-only allow-list + `deny` apply and execute/deploy/seed steps prompt). The three human gates fire either way. |

## Why the execution model matters (context limits)

The earlier failure mode — "design → backend + Sanity isn't fully implemented" — was an
*execution* problem, not a prompt problem: the whole build ran in one long context, so design
intent decayed before the pages that needed it were wired, and a single end-of-run verification
had to both diagnose and fix from a saturated window. The master prompt now uses a file-backed
execution model (see its **EXECUTION MODEL** block):

1. **Durable specs** — Phase -1 writes one `docs/design/<page>.md` per page; later agents read only their page's spec, not the whole handoff.
2. **Durable ledger** — `BUILD-STATE.md` carries progress across phases; updated at each phase end, re-read at each phase start.
3. **Fresh context per phase** — `/clear` between phases (or dispatch phases to subagents); the lead context stays small.
4. **Verify to green** — Phase 6 runs the deterministic audits + an independent review subagent in a `/goal` fix-until-green loop, anchored to real command output. (`/loop` is *not* used — it polls on a timer and has no completion condition; `/goal` loops until a verifiable condition holds.)

**How the checklist and verification prompt fit together:** the verification prompt automates the ~60% of the technical QA (items A1–A112 in §1 of the checklist, including the page-builder & component-reuse checks A109–A112) that a review agent can check from code alone. Run the prompt first to knock out the fast checks; then the checklist covers the remaining manual items — §2 functional QA on staging, §3 pre-livegang conditions, §4/§5 domain cutover, §6 post-launch monitoring, §7 rollback. The checklist links back to the verification prompt in its intro note.

## Ground rules that apply to every project

1. **Latest Astro major only.** Current floor is Astro 6. Never start or continue a project on an older major. This is a standing rule — no exceptions without explicit user instruction.
2. **All user-visible content comes from Sanity.** `src/lib/content.ts` style fallback files are forbidden. Verify via `audit-hardcoded` + `verify-content-parity` scripts.
3. **One adapter always.** Even if all pages are static, keep `@astrojs/vercel` (or your host's adapter) installed — `@sanity/astro`'s Studio route requires SSR.
4. **`PUBLIC_SITE_URL` is the source of truth** for canonical URLs, OG tags, JSON-LD `@id`s, sitemap.
5. **Security headers live in `vercel.json`** (or host equivalent). `@astrojs/*` middleware is the fallback when the host can't inject headers.
6. **Always ship a third-party consent banner** (Cookiebot / Osano / CookieYes). We do not scaffold our own. Wire it up during Fase C — see the master prompt and checklist A-item for the exact snippet-placement rule.
7. **Every editorial image lives in Sanity.** Zero hardcoded paths to `/assets/*.{jpg,png,webp,…}` in `.astro` or `.tsx` source. `/public/` only holds PWA chrome (`icon-*.png`, `apple-icon.png`, `manifest.webmanifest`, `robots.txt`). Enforced by `audit:hardcoded` (banned `/assets/*` regex) and `audit:images` (bare `cdn.sanity.io` URL without optimization params fails the build).
8. **Icons are inline SVGs via `astro-icon`** — never a render-blocking icon-font CDN. Install `@iconify-json/fa6-solid` + `@iconify-json/fa6-regular` (or whatever set you need) and render with `<Icon name="fa6-solid:clock" />`. Icons referenced from Sanity strings (e.g. `metaItems[].icon = "fa-solid fa-clock"`) pass through `toIconifyName()` in `src/lib/icons.ts`. No `cdnjs.cloudflare.com` CSS, no webfont download.
9. **React islands are `client:visible`, not `client:load`** — defer hydration until the section scrolls into view. `client:load` only when a component must be interactive *above the fold* (rare).
10. **LCP images use `<link rel="preload" as="image" fetchpriority="high">`** — `BaseLayout.astro` accepts a `preloadImage` prop; home sets it to `hero.image`.
11. **Fonts self-hosted via `@fontsource` / `@fontsource-variable`** — never `<link>` to `fonts.googleapis.com`. `@import` the packages in `src/styles/global.css`; woff2 files are bundled into `/_astro/` and served from our own origin.
12. **CSS is inlined** (`build.inlineStylesheets: 'always'` in `astro.config.mjs`) — zero external `<link rel="stylesheet">` in built HTML. Critical chain has no CSS round-trip.
13. **Critical webfonts (display fonts used above the fold) are preloaded** with `<link rel="preload" as="font" type="font/woff2" crossorigin>` in `BaseLayout.astro`. Import the woff2 file via `?url` on a `@fontsource/*/files/*.woff2` import.
14. **Size-adjusted fallback `@font-face`** declared for each preloaded webfont. Use `size-adjust` + `ascent-override` + `descent-override` + `line-gap-override` on a fallback family (`local('Georgia')` etc.) so the fallback matches the webfont's vertical metrics, eliminating CLS during the brief swap window. Reference it in the font-family chain: `'MyWebfont', 'MyWebfont Fallback', <generic>`.
15. **Page-builder architecture, zero component duplication.** Every page is a `page` document composed from a shared LIBRARY OF BLOCKS via a `pageBuilder[]` array, rendered by a single `<PageBuilder>` that maps `block._type` → exactly one component in `src/components/blocks/`. A pattern that appears on two or more pages is one shared block reused via the array — never a second copy; design variation is a `variant` field on the existing block. Singletons are fine and expected (home, contact, blog overview, 404) — a singleton *page* is just a one-instance, locked document whose body is still `pageBuilder[]` shared blocks; what's forbidden is a *bespoke* singleton with its own one-off components. Content-only singletons (`siteSettings`, `notFound`) need no pageBuilder. The Studio insert menu uses screenshot grid previews per block (see [`templates/page-builder-previews.prompt.md`](./templates/page-builder-previews.prompt.md)). Enforced by checklist A109–A112 and the verification prompt.

## Reference

- Original Next.js livegang-checklist (Schurq internal): drives parity of technical/functional checks.
- Original Werkwijze Design & Development (Schurq internal): drives the design → import → Sanity → livegang cadence.
