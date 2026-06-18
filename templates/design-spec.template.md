# Design spec — [PAGE NAME]

> One file per page, written during **Phase -1** by reading the Claude Design handoff.
> This file — not chat memory — is the source of design intent for this page. Every
> later agent (design, wiring, hardening, verification) reads THIS file, not the 1–3 MB
> handoff. Keep it under ~300 lines. Copy this template to `docs/design/<page>.md`.

- **Route:** `/[path]`  (home = `/`)
- **Sanity doc:** `[page instance | singleton page (home/contact/blog-overview, pinned, locked) | collection detail (service/blogPost)]` — body is `pageBuilder[]` either way (utility pages like 404 use a small content singleton instead)
- **Handoff source:** `[Claude: ui_kits/<main>/[file].jsx + index.html | Gemini: <file>.html (+ linked CSS)]`
- **JSON-LD:** `WebPage` + `BreadcrumbList` + `[FAQPage | Service | Article | Person | Event | Product | —]`
- **React islands:** `[ContactForm | none]` — directive `[client:visible | client:load if above-the-fold]`
- **LCP image:** `[hero.image | none]` — preload via `preloadImage` on BaseLayout if present

## Wireframe (top → bottom)

| # | Section | Notes |
| --- | --- | --- |
| 1 | Navbar (`Header.astro`, shared chrome) | |
| 2 | Hero | [headline, sub, CTA, image] |
| 3 | [Section] | [...] |
| … | … | … |
| n | Footer (`Footer.astro`, shared chrome) | |

## Blocks used (page-builder composition)

> Every in-page section is a BLOCK in the shared library — not a bespoke section. For each,
> say whether it REUSES an existing block (name it) or is NEW. Phase 2 builds the block library
> from the deduplicated union of these tables across all pages, so name blocks consistently
> between pages (same section → same block name). Header/Footer are shared chrome, not blocks.

| Order | Block type (`_type`) | Reuse / New | Variant | Maps to component |
| --- | --- | --- | --- | --- |
| 1 | `heroBlock` | reuse / NEW | [default \| compact] | `blocks/HeroBlock.astro` |
| 2 | `[textWithImageBlock]` | reuse / NEW | | `blocks/[…].astro` |
| … | … | … | | |

## Design tokens & utility classes used

- Tokens: `--[brand]-*` referenced (color/space/radius/shadow).
- Utility classes from `colors_and_type.css`: `.[psy]-display`, `.[psy]-h1..h5`, `.[psy]-btn--*`, `.[psy]-card`, …
- Fonts on this page: `[Instrument Serif (display, above-fold → preload + size-adjust fallback), Inter (body)]`

## Content fields → Sanity

For each section, the fields the schema must expose (drives Phase 2 Agent B + Phase 3 wiring).

| Section | Field | Type | Required | Notes |
| --- | --- | --- | --- | --- |
| Hero | `heading` | string | ✓ | |
| Hero | `subheading` | text | ✓ | |
| Hero | `image` | image | ✓ | alt required |
| Hero | `cta` | object {label, href} | | |
| [Section] | … | … | | |

## Images (every editorial image → Sanity, never `/public/assets/`)

| Key | Handoff path | Field it fills | Alt text intent |
| --- | --- | --- | --- |
| hero | `assets/[…]` | `heroBlock.image` | [...] |
| … | … | … | … |

## Design intent

> Capture INTENT and must-keep decisions not obvious from the markup (tone, "use a static grid
> not a carousel", required copy). Claude handoff: pull these from `chats/chat*.md`. Gemini
> handoff: infer from the HTML + any notes the operator sent with the handoff.

## To strip (Gemini handoff only)

> Scaffolding in the source HTML that breaks our standing rules and must NOT carry over. Leave
> blank for Claude handoffs. E.g. Tailwind CDN → token classes; Google Fonts `<link>` →
> @fontsource; icon-font CDN → astro-icon; placeholder/external images → Sanity.

- [...]

## Open questions / blockers

- [...]
