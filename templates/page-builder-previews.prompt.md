ome info in# Reusable prompt — screenshot-based page-builder previews for any Sanity site

Paste the block below to Claude Code (or any capable coding agent) in a repo that
has a Sanity page builder. It sets up real-component thumbnails in the Studio
insert-menu **grid** view, replacing blank tiles / abstract wireframes.

It is framework-agnostic (Astro / Next.js / SvelteKit / Remix / Nuxt). The agent
is told to detect the specifics and ground itself in the live Sanity docs first.

---

```
GOAL
Set up screenshot-based previews for the page-builder block array so that, in the
Sanity Studio insert menu's GRID view, every block type shows a real screenshot of
the actual rendered component (not an icon, blank tile, or hand-drawn wireframe).
An editor should be able to recognise which block to insert at a glance.

Work in small, verified steps. Do NOT commit or push unless I explicitly ask.

────────────────────────────────────────────────────────────────────────
STEP 0 — Ground yourself in the current Sanity docs (don't rely on memory)
────────────────────────────────────────────────────────────────────────
If the Sanity MCP server is connected:
  - Call list_sanity_rules, then get_sanity_rules(["page-builder"]). The
    page-builder rule contains the canonical pattern:
        options: { insertMenu: { views: [
          { name: "grid", previewImageUrl: (type) => `/block-previews/${type}.png` },
        ] } }
  - Call get_schema before reading/querying so you have the deployed schema.
  - Use search_docs / read_docs for anything you're unsure about. Relevant pages:
      • "Create richer array item previews"
        https://www.sanity.io/docs/developer-guides/create-richer-array-item-previews
      • "List Previews"  https://www.sanity.io/docs/studio/previews-list-views
      • The Array schema-type reference (search: "array insert menu views
        previewImageUrl") — confirm the current options.insertMenu API.
If the MCP is NOT connected, fetch those URLs from sanity.io/docs directly.

────────────────────────────────────────────────────────────────────────
STEP 1 — Investigate the repo (report findings before changing anything)
────────────────────────────────────────────────────────────────────────
Find and read:
  1. The page-builder ARRAY schema (the `defineType({ type: "array", of: [...] })`
     used by the page document). List every block type registered in `of[]`.
  2. The component that RENDERS the array (the switch/map over `_type`). Note the
     prop shape each block expects and any fields that gate rendering (blocks that
     return null when empty).
  3. The GROQ PROJECTION used to fetch the array (so you can reuse the exact
     resolved shape — especially dereferenced images/references).
  4. The image-URL helper (e.g. `urlFor` / @sanity/image-url). IMPORTANT: it
     usually needs a real Sanity asset ref — fake local-path image objects will
     NOT resolve. This drives the data strategy in Step 3.
  5. How the Studio is hosted: embedded at `/studio` on this site, a standalone
     `*.sanity.studio` deploy, or both. And the framework's static-assets dir
     (`public/` for Astro/Next, `static/` for SvelteKit) and dev server URL/port.
  6. The site's production origin (env like PUBLIC_SITE_URL / NEXT_PUBLIC_SITE_URL).

Then MEASURE coverage with one GROQ query — which block types already exist as
real published content, e.g.:
    { "used": array::unique(*[_type == "<pageDoc>"].<arrayField>[]._type),
      "pages": *[_type == "<pageDoc>"]{ "slug": slug.current,
                                        "types": <arrayField>[]._type } }
Report: which types have real content (render those for free) and which are unused
(you'll synthesize sample data for those).

────────────────────────────────────────────────────────────────────────
STEP 2 — Configure the insert-menu grid view
────────────────────────────────────────────────────────────────────────
On the page-builder array schema, add (per the page-builder rule):
    options: {
      insertMenu: {
        views: [{ name: "list" }, { name: "grid", previewImageUrl }],
      },
    }
Make `previewImageUrl` return a RELATIVE path `/block-previews/${type}.<ext>` so it
resolves against whatever origin serves the Studio (localhost in dev, the preview
deploy, prod — all same-origin when the Studio is embedded). Add a host-aware
fallback ONLY for the standalone studio:
    function blockPreviewUrl(type) {
      const path = `/block-previews/${type}.jpg`;
      if (typeof window !== "undefined" &&
          window.location.hostname.endsWith(".sanity.studio")) {
        return `${PROD_ORIGIN}${path}`;   // standalone studio isn't same-origin
      }
      return path;
    }
Put `grid` first in `views` if I want it to be the default view. Add a short
comment telling future devs to re-run the screenshot script when a block changes.

────────────────────────────────────────────────────────────────────────
STEP 3 — Build a gallery route that renders one instance of every block
────────────────────────────────────────────────────────────────────────
Create an internal, non-indexed route (e.g. `/dev/block-gallery`) that renders the
SAME production renderer once per block type, each wrapped in a screenshot target:
    <div data-preview="<type>"> <Renderer content={[block]} /> </div>

Data strategy (this is the crux):
  - For block types that EXIST in published content: fetch all pages through the
    real GROQ projection, pick the first block of each type, and render that —
    real copy, real images, real components.
  - For UNUSED types: synthesize representative sample data matching the projection
    shape the renderer expects. For image slots, REUSE a real Sanity image object
    harvested from the fetched real blocks (so it resolves through the image helper);
    do not invent local-path image objects.
  - Order the list to match the array's `of[]` order.
  - Emit a visible WARNING in the page for any type with neither real nor synthetic
    data, so gaps are loud, not silent.

Make the page render reliably for capture:
  - noindex (`<meta name="robots" content="noindex,nofollow">`) and EXCLUDE it from
    the sitemap (e.g. Astro sitemap `filter`, or Next robots/sitemap config).
  - Import the site's global CSS so brand fonts/colours apply.
  - If sections start hidden behind scroll-reveal animations or set their own
    background via a client script, neutralise that on this page (force
    `.reveal{opacity:1;transform:none}` and apply any `data-bg` classes inline) so
    nothing is blank/transparent in the screenshot.
  - Put a CSS height cap on the target so very tall sections clip to their top:
        [data-preview]{ max-height: 1100px; overflow: hidden; }
    This lets the script use a plain element.screenshot() (correct framing) instead
    of fragile manual clip math.

────────────────────────────────────────────────────────────────────────
STEP 4 — Screenshot script (Playwright)
────────────────────────────────────────────────────────────────────────
Add `playwright` as a devDependency, run `npx playwright install chromium`, and add
a script (e.g. `scripts/screenshot-block-previews.mjs`) + an npm script
`"screenshots:blocks"`. The script should:
  - Launch chromium, viewport width ~1280 (so desktop `md:` breakpoints apply).
  - Goto `${GALLERY_URL ?? http://localhost:<devport>}/dev/block-gallery`,
    waitUntil "networkidle".
  - Scroll the full page top→bottom→top to trigger lazy images and any
    client-hydrated islands; await document.fonts.ready; small settle timeout.
  - For each `[data-preview]` element: scrollIntoViewIfNeeded, skip if box height
    is ~0 (warn loudly), else element.screenshot() to
    `<staticDir>/block-previews/<type>.jpg` with { type:"jpeg", quality:72 }.
    JPEG keeps total payload small — the grid loads ALL thumbnails at once when the
    insert menu opens; photo-heavy PNGs can balloon to 10MB+.
  - Print a per-file ✓ and a final N/total summary.

────────────────────────────────────────────────────────────────────────
STEP 5 — Generate, verify, iterate
────────────────────────────────────────────────────────────────────────
  - Start the dev server. Curl the gallery route → expect HTTP 200 and a
    data-preview count equal to the number of block types; ensure no WARNING.
  - Run the screenshot script. Confirm one image per block type.
  - VISUALLY inspect a sample (open several images): no blank tiles, headings not
    cut, hydrated/data-driven blocks rendered, synthetic blocks look plausible.
    Fix sample data / settle time / height cap and re-run until all look right.
  - Sanity-check total output size (target a few MB, not tens of MB).

────────────────────────────────────────────────────────────────────────
STEP 6 — Maintenance & handoff
────────────────────────────────────────────────────────────────────────
  - The previews are screenshots: they DRIFT when a component or its sample data
    changes. Document `npm run screenshots:blocks` as the refresh step and update
    the array-schema comment + any "adding a new block" checklist to include it.
  - Offer to wire it into CI / a pre-deploy hook so previews regenerate automatically.
  - The images must be DEPLOYED for the dev/prod Studio grid to load them (they're
    served as static assets). Locally they work as soon as the dev server serves
    `<staticDir>/block-previews/`.
  - Remind me that the insert menu defaults to LIST view — I may need to toggle to
    grid (or you set grid first in Step 2).

ACCEPTANCE CRITERIA
  - Every block type in the array has a `/block-previews/<type>.<ext>` image.
  - Opening the insert menu → grid shows a real screenshot for each block.
  - The route is noindex + out of the sitemap; total image payload is modest.
  - Re-running the script reproduces the previews deterministically.
```

---

## Documentation references

- **Sanity page-builder best-practices** — the canonical `options.insertMenu.views`
  grid + `previewImageUrl` snippet. Load via the Sanity MCP:
  `list_sanity_rules` → `get_sanity_rules(["page-builder"])`.
- **Create richer array item previews** —
  https://www.sanity.io/docs/developer-guides/create-richer-array-item-previews
- **List Previews** (preview config concepts) —
  https://www.sanity.io/docs/studio/previews-list-views
- **Array schema-type reference** (the `options.insertMenu` API) — confirm the
  current page via Sanity MCP `search_docs("array insert menu views previewImageUrl")`,
  since this page's URL has moved across Studio versions.
- Per Sanity's own MCP guidance: always `search_docs` / `read_docs` before writing
  Studio code, as features change after model training.

## Notes from the reference implementation (this repo)
- 31/36 block types had real published content; only 5 needed synthesized samples.
- `urlFor`/@sanity/image-url needs a real asset ref — synthetic blocks reused a real
  image object harvested at runtime from the fetched blocks.
- A coordinate mismatch between `boundingBox()` and `page.screenshot({clip})` cut
  headings on tall blocks; the CSS `max-height` + `element.screenshot()` approach
  avoids it entirely.
- JPEG q72 took the total from ~12 MB (PNG) to ~2.9 MB for 36 blocks.
