# BUILD-STATE — [PROJECT NAME]

> The durable progress ledger. Updated at the **end of every phase** and re-read at the
> **start of every phase** (after `/clear`). This file lets a fresh context resume the
> build without re-reading the whole conversation. Copy to `docs/astro-sanity/BUILD-STATE.md`.
>
> Rule: a phase is not "done" until its row says how it was **verified** (command + result),
> not just that code was written.

## Project

- **Playbook version:** tag `[vX.Y.Z]` · commit `[sha]` (the `astro-sanity-playbook` release this build was cloned from — for reproducibility)
- **Sanity projectId / dataset:** `[id]` / `production`
- **Host / adapter:** Vercel / `@astrojs/vercel`
- **`PUBLIC_SITE_URL`:** `[https://…]`
- **Astro major:** `[6]`  (must be latest — rule A1)
- **Design specs:** `docs/design/_index.md` + one file per page

## Phase ledger

| Phase | Status | Verified by | Notes |
| --- | --- | --- | --- |
| -1 Handoff extracted + per-page specs written | ☐ todo / ◑ wip / ✅ done | `ls docs/design/*.md` = N pages | |
| 0 Scaffold | ☐ | `astro check` clean | |
| 1 Sanity provisioning | ☐ | CORS set, `.env` written | |
| 2 Design import + schemas | ☐ | tokens ported, schemas compile | |
| 3 Content wiring + seed | ☐ | `audit:parity`, `audit:images` pass | |
| 4 Production hardening | ☐ | headers, JSON-LD, forms verified | |
| 5 Docs | ☐ | four docs present | |
| 6 Verification (review subagent + /goal) | ☐ | 0 ❌ / 0 🟡, `npm run audit` exit 0 | |

## Per-page status

| Page | Spec | Designed | Schema | Wired | Seeded | Per-page control prompt | Verified |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Home | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| [Over ons] | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| … | | | | | | | |

## Open decisions

- [...]

## Known blockers / TODOs

- [ ] CMP snippet (Cookiebot/Osano/CookieYes) — TODO in `BaseLayout.astro` at insertion point above GTM (checklist A98) until client account ready.
- [...]

## Last verification result

> Paste the most recent `npm run audit` / `astro check` / `astro build` output summary and
> the review subagent's pass/partial/fail counts here. This is what `/goal` reads to decide green.

```
[command output summary]
```
