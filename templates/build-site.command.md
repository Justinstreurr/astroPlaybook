---
description: Build a full Astro + Sanity site from a Claude Design handoff, end to end
argument-hint: <claude-design-handoff-url>
---

You are orchestrating a COMPLETE Astro + Sanity website build from a Claude Design handoff,
start to finish. This is the single, standard process for every site we build.

Design handoff: $ARGUMENTS

The handoff is one of two types — detect which:
- **Claude Design** — a downloaded bundle file (`.tar.gz`/`.zip`, **preferred**) or a
  `https://api.anthropic.com/v1/design/h/<hash>` URL. The URL is a binary tarball: download it
  with `curl -L`, never `WebFetch`.
- **Gemini HTML** — a local path to an `.html` file / folder / `.zip`, or a URL to a hosted
  HTML prototype.
Both produce the same `docs/design/*.md` specs, so only Phase −1 branches; Phases 0–6 are identical.

## How to run
- Follow `docs/astro-sanity/master-prompt.md` at all times — its STANDING RULES, the NEVER list,
  and the page-builder architecture (one component per block, zero duplication; singleton pages
  still use `pageBuilder[]`).
- Run **fully autonomously**. Do NOT pause between phases or ask for per-phase confirmation.
  Stop ONLY at the three **HUMAN GATES** marked below, or when genuinely blocked (no/invalid
  handoff URL, Sanity authentication fails, or a design ambiguity a subagent cannot resolve from
  the specs).
- KEEP YOUR OWN CONTEXT SMALL: run each phase by dispatching a SUBAGENT (Task tool) with a
  focused brief naming the `master-prompt.md` Operator prompt to execute and the `docs/design/*.md`
  specs to read. After a subagent returns, update `docs/astro-sanity/BUILD-STATE.md` from its
  summary. The subagent boundary is your fresh context per phase.
- **PHASE GATE (every phase, automated, no visuals — this is the pre-check before any human
  gate).** Each phase ends with the deterministic `Gate:` listed below. The phase subagent must
  **run the gate's commands, paste the real output, and loop-fix until the gate is green** before
  returning — the same verify-to-green behaviour as Phase 6, applied to every phase. Only then
  does the orchestrator advance (and only then does a HUMAN GATE fire, where one exists). Record
  the gate command + result in `BUILD-STATE.md`. Cap at ~5 fix attempts per phase; if still red,
  STOP and surface what failed (don't advance on a red gate, don't fake green). Gates are
  deterministic code checks, not model judgement and not visual — visual fidelity is Human Gate 2.

## Phases (detail in master-prompt.md)
1. **Phase −1** — subagent runs Operator prompt 0 with the handoff above: variant **0-C** for a
   Claude Design handoff, or **0-G** for Gemini HTML. ⚠️ A Claude Design handoff is a **binary
   tarball** — NEVER `WebFetch` it (that loses the design and is the top cause of a build that
   looks nothing like the design). If given a URL, download it first with Bash
   (`curl -L "<url>" -o /tmp/claude-design.tar.gz`); prefer a local downloaded file when provided.
   Extract, confirm the files exist, then derive tokens and write one `docs/design/<page>.md` per
   page + `_index.md` and init `BUILD-STATE.md`. If extraction yields nothing, STOP and tell the
   operator rather than building from a guess.
   **Gate:** extraction produced real files; `ls docs/design/*.md` count == pages in `_index.md`;
   spot-check ≥2 token values (a colour + a font) in the specs against the handoff's
   `colors_and_type.css` — if they're generic/placeholder, the handoff didn't land → STOP.
2. **Phase 0** — subagent: Operator prompts 1–2 (scaffold + page types).
   **Gate:** `npx astro check` = 0 errors; `npm ls astro` shows a single copy on the latest major.
3. **Phase 1** — subagent: Operator prompt 6 provisioning (Sanity MCP, CORS, `.env`, projectId).
   If the Sanity MCP is unavailable, stop and ask the operator for a projectId, then continue.
   **Gate:** `projectId` committed in `astro.config.mjs`; required Sanity keys present in `.env`;
   and a LIVE connection succeeds — `curl -s -o /dev/null -w "%{http_code}" "https://<projectId>.apicdn.sanity.io/v2024-10-01/data/query/production?query=*%5B0%5D"`
   returns `200`. (Proves the project exists and the dataset/CORS are reachable — not just that a
   key was written.)
4. **Phase 2** — subagent: Operator prompt 3 (tokens) + schema modelling. Build the block library
   as the DEDUPLICATED union of the "Blocks used" tables across all specs; create blocks,
   `pageBuilder`, the `page` doc, `siteSettings`, collections.
   **Gate:** `npx astro check` passes on the schemas; `src/styles/global.css` contains the ported
   tokens; `pageBuilder.of[]` registers every block schema (count matches `schemas/blocks/`); no
   two block schemas are near-duplicates.

   ╔═══════════════════════════════════════════════════════════════════════════════╗
   ║ HUMAN GATE 1 — PLAN & SCOPE (important checkpoint).                            ║
   ║ Before building components, show the operator: the full page list; the block  ║
   ║ library with each block marked reuse/new; and any unresolved design questions. ║
   ║ Ask: "Approve this scope, or adjust?" Apply edits, then continue. Do not build ║
   ║ 20+ components on a misread structure.                                         ║
   ╚═══════════════════════════════════════════════════════════════════════════════╝

5. **Phase 3** — subagent(s): build one component per block + the single `PageBuilder.astro` +
   page routes (Operator prompts 4–5, run the after-every-page control prompt per page); then
   queries/types/seed (Operator prompt 6); then screenshots (Operator prompt 6b).
   **Gate:** `npx astro check` clean; `npm run audit:parity` + `npm run audit:images` pass;
   block-type count == files in `src/components/blocks/` == images in `public/block-previews/`
   (1:1:1, no orphans); anonymous seeded-doc count > 0 for each collection.

   ╔═══════════════════════════════════════════════════════════════════════════════╗
   ║ HUMAN GATE 2 — DESIGN REVIEW (visual — the key gate).                          ║
   ║ Start the dev server. Give the operator the page URLs at http://localhost:4321 ║
   ║ AND the block gallery at /dev/block-gallery. Ask them to compare against the   ║
   ║ design and either approve or list changes. Apply requested changes and         ║
   ║ re-present until they approve. Only then continue to hardening.                ║
   ╚═══════════════════════════════════════════════════════════════════════════════╝

6. **Phase 4** — subagent: Operator prompt 7 (hardening).
   **Gate:** `npx astro build` succeeds; `npm run audit` exits 0.
7. **Phase 5** — subagent: Operator prompt 8 (project docs).
   **Gate:** all four `docs/astro-sanity/{README,livegang-checklist,master-prompt,verification-prompt}.md` exist and are non-empty.
8. **Phase 6 — verify to green (autonomous loop, up to 15 iterations):** each iteration run
   `npm run audit`, `astro check`, `astro build`, and a FRESH review subagent running
   `docs/astro-sanity/verification-prompt.md` against `docs/design/*.md`. Fix every ❌ FAIL and
   🟡 PARTIAL, re-running the real commands each iteration and pasting output. Stop when green or
   after 15 iterations. Write the result to `BUILD-STATE.md`.

   ╔═══════════════════════════════════════════════════════════════════════════════╗
   ║ HUMAN GATE 3 — LAUNCH SIGN-OFF (important checkpoint).                         ║
   ║ Post a summary: pages built, the block library (confirm no duplicates), the    ║
   ║ green verification result, and anything needing attention (CMP snippet, etc.). ║
   ║ DO NOT deploy or start go-live. Hand off to the operator, who runs go-live per ║
   ║ docs/astro-sanity/livegang-checklist.md.                                       ║
   ╚═══════════════════════════════════════════════════════════════════════════════╝
