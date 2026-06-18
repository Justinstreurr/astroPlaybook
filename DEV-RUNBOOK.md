# Dev runbook — Astro + Sanity site, design handoff → live

**Who this is for:** the person **directing** Claude Code — the operator. You don't write code,
run build commands, or edit files yourself. **Claude does all of that.**

**This is ONE process for every site.** You do a one-time setup, then run a single command —
`/build-site <handoff-url>` — and the build runs itself. It stops for you at just **three gates**:
a quick scope check, the **visual design review**, and a final launch sign-off. Everything else
is automatic.

**How long:** ~10 min one-time setup, then 1–3 hours of agent time (mostly unattended) depending
on how many pages the site has.

---

## Before you start — gather these 4 things

1. **The design handoff** from the designer — one of two kinds, the process handles both:
   - **Claude Design** — from [claude.ai/design](https://claude.ai/design). It's a binary
     bundle. **Best practice: download it to a file** (export from claude.ai/design, or
     `curl -L "https://api.anthropic.com/v1/design/h/<hash>" -o claude-design.tar.gz`) and drop it
     in the project. A bare URL also works, but a downloaded file is far more reliable — the URL
     can't be read with `WebFetch`, and a botched fetch is the #1 cause of a build that looks
     nothing like the design.
   - **Gemini HTML** — an `.html` file, a folder, a `.zip`, or a link to a hosted HTML design.
     Put the file/folder somewhere local (e.g. drop it in the project), or have the link ready.
2. **Node 18 or newer.** Check with `node --version`. If it's missing/old, install Node LTS first.
3. **A Sanity account** you can log into (you'll create the project during the build).
4. **Cursor** installed, and a **Claude** login.
5. **Git access to the playbook repo.** `git` installed, and the `gh` CLI logged in
   (`gh auth status`) with read access to the private playbook repo
   `schurq-dave/astro-sanity-playbook`. The playbook is cloned into each project at a pinned release
   tag — no Google Drive, no manual copying. The website project is its own folder; the playbook
   is just cloned into `docs/astro-sanity/`.

## The one idea behind this whole process

The build is too big to do in a single conversation — Claude's memory fills up and early
decisions get forgotten. So the process **keeps the state in files, not in the chat**, and runs
each phase in its own fresh sub-agent:

- **`docs/design/*.md`** — one design spec per page (written first, read by every later step).
- **`docs/astro-sanity/BUILD-STATE.md`** — a progress ledger the build updates as it goes.
- Each phase runs in a separate sub-agent with a clean memory that re-reads those files, so the
  build stays sharp from start to finish. (You don't manage any of this — `/build-site` does.)

Pages are built from a **shared block library** (a "page builder"): each visual block is one
component, reused on every page. You never get two copies of the same thing.

> You don't need to understand the internals. Run the one command and respond at the three gates.

---

# PART A — One-time setup (do this once per project)

> Your only manual steps are A1–A2 (make a folder, open it) and A3 (start Claude). After that,
> Claude sets up the playbook for you. You never create files or run build commands yourself.

### A1 · Make the project folder — NO SPACES in the name

In **Finder**, make a new folder named like `acme-website` — **no spaces** ("Acme Website"
breaks the tooling). Put it somewhere simple (your home or a `projects` folder).

### A2 · Open the folder in Cursor

Cursor → **File → Open Folder…** → pick the folder you just made.

### A3 · Open the terminal and start Claude Code

Press **Ctrl + `** (the backtick key, top-left of the keyboard) — or menu **Terminal → New
Terminal**. In the terminal that appears, type:

```bash
claude
```

- **First time only — "command not found"?** Type `npm install -g @anthropic-ai/claude-code`,
  wait for it to finish, then type `claude` again.
- **Accept the trust dialog** when it pops up (required — the Phase 6 auto-check won't run
  without it).
- If it asks you to sign in, type `/login` and finish in the browser.
- **Make sure it's recent enough:** type `/status`. You need version **2.1.139 or newer** (for
  the `/goal` loop in Phase 6). If it's older, type
  `npm install -g @anthropic-ai/claude-code@latest` in the terminal and start `claude` again.

### A4 · Permissions — already hands-off (know the trade-off)

The shipped `.claude/settings.json` defaults to **`bypassPermissions`**: the build runs every
command and MCP call **without asking you**. That's why it's hands-off — your only stops are the
three gates (scope, design review, launch), which are Claude *asking you a question*, not
permission dialogs. **Nothing to enable; it just works.**

The trade-off, stated plainly: `bypassPermissions` is **full trust** — the agent can run anything.
That's fine here *only because the build repo is dedicated and disposable*. **Do not** run the
build in a folder that holds credentials or unrelated work.

If you ever need a real safety boundary instead (non-disposable repo), tell Claude:
> `Edit .claude/settings.json: set permissions.defaultMode to "acceptEdits".`
Then file edits are auto-approved but **every execute/deploy/seed step prompts** — that friction
*is* the boundary. (There's no low-friction middle: a broad `Bash(cmd:*)` allow-list leaks via
`find -exec`, `node -e`, `npm` scripts, etc., so it's effectively the same full trust as bypass.)

### A5 · Clone the playbook (pinned tag) and install it (just paste this)

Claude clones the playbook repo at a **pinned release tag** into the project — deterministic, no
Drive. Replace `<TAG>` with the release tag you're building against (current: `v1.0.0`).

```
Clone the playbook into this project at a pinned tag:
  git clone --depth 1 --branch <TAG> https://github.com/schurq-dave/astro-sanity-playbook.git docs/astro-sanity
  rm -rf docs/astro-sanity/.git
(If the repo is private and the clone fails on auth, use: gh repo clone schurq-dave/astro-sanity-playbook docs/astro-sanity -- --depth 1 --branch <TAG>.)
Confirm docs/astro-sanity/master-prompt.md and docs/astro-sanity/templates/ exist.

Record the playbook tag <TAG> and commit SHA in docs/astro-sanity/BUILD-STATE.md (Project section).

Then create a CLAUDE.md in the project root instructing every future session to build strictly
per docs/astro-sanity/master-prompt.md: follow its STANDING RULES and NEVER list; use the
page-builder architecture (one component per block type in src/components/blocks/, rendered by a
single PageBuilder.astro, zero duplicated components, variants via a field not a fork); singleton
pages (home, contact, blog overview, 404) are allowed but their body is still pageBuilder[]
shared blocks; latest Astro major only; all user-visible content from Sanity. CLAUDE.md must also
say: at the START of every phase read docs/astro-sanity/BUILD-STATE.md and the relevant
docs/design/*.md specs, and at the END of every phase update BUILD-STATE.md.

Also set up the automation: copy docs/astro-sanity/templates/settings.json to
.claude/settings.json, and docs/astro-sanity/templates/build-site.command.md to
.claude/commands/build-site.md (create the .claude/commands folder). Show me the CLAUDE.md and
confirm the .claude files are in place.
```

✅ **Worked when:** Claude reports `docs/astro-sanity/` exists (cloned at `<TAG>`), shows you the
`CLAUDE.md`, and confirms `.claude/settings.json` + `.claude/commands/build-site.md` are in place.
**Setup done.** (Permissions: `settings.json` ships `bypassPermissions` — restart `claude` once so
a fresh session loads it; see A4.)

### A6 · Start the build — ONE command

Type a slash, pick **`/build-site`**, and put your handoff after it — **either kind works**, the
process detects which it is:

```
# Claude Design handoff — downloaded bundle (PREFERRED, most reliable):
/build-site ./claude-design.tar.gz

# Claude Design handoff — bare URL also works (it gets curl-downloaded, not WebFetched):
/build-site https://api.anthropic.com/v1/design/h/<PASTE-THE-HASH-HERE>

# Gemini HTML handoff (a file, folder, .zip, or hosted link):
/build-site ./design/home.html
/build-site https://your-gemini-prototype-link
```

(Drop a downloaded bundle or a Gemini folder/`.zip` in the project first, then point at it —
e.g. `/build-site ./claude-design.tar.gz` or `/build-site ./design/`.)

That's the whole build. Claude now runs every phase — fetch & spec the design, scaffold,
provision Sanity, model the block library, build each block once and compose pages from it, seed
content, generate Studio previews, harden for production, and **loop the audits + an independent
review until everything passes**. Each phase runs in its own fresh sub-agent, so the build
doesn't degrade as it goes; progress is saved to `BUILD-STATE.md` continuously.

**Your job while it runs:** mostly watch. The build runs autonomously and **does not stop after
every phase**. It pauses only at **three points** that need a human — plus the rare genuine
blocker (a missing Sanity login, an unresolvable design question):

| Gate | When | What you do |
| --- | --- | --- |
| **1 · Plan & scope** | After it models the block library, before building components | Skim the page list + block library it shows you. Reply "approve" or name what to change. (~1 min) |
| **2 · Design review** *(visual)* | After pages are built and content seeded | Open **http://localhost:4321** and **/dev/block-gallery**, compare to the design. Reply "approve" or list changes — it applies them and re-shows until you're happy. |
| **3 · Launch sign-off** | After all checks pass green | Read the summary. Then **you** run go-live (Part C). It will not deploy on its own. |

Between those gates you don't need to do anything. Everything else — scaffolding, Sanity, wiring,
seeding, hardening, the fix-until-green verification loop — runs and self-corrects on its own.

Each phase also runs an **automated gate** before it advances (and before any human gate): a
deterministic check it must pass and loop-fix until green — e.g. Phase 1 isn't "done" until a
live query to your Sanity project returns 200, Phase −1 isn't done until the design tokens
actually match the handoff. These catch a phase that *looks* finished but isn't, so a broken step
can't sail through to your review. You don't run them; the build does.

✅ **The build is done when:** Gate 3's summary shows the verification loop ended green
(0 ❌, 0 🟡 in `BUILD-STATE.md`). Then go to **Part C** to launch.

---

# PART B — Reference: what each phase does

> **You don't run these by hand** — `/build-site` (A6) runs them all for you, in fresh sub-agents,
> and pauses only at the three gates above. This section is here so you can *understand* what's
> happening (and where each gate falls), and as a recovery aid: if a run ever gets stuck, you can
> point Claude at a single phase by pasting that phase's prompt. The 🚦 marks where a gate fires.

## Phase −1 · Fetch the design & write the specs

**PASTE** (replace the URL with the real handoff link):

```
Read docs/astro-sanity/master-prompt.md in full, then execute its Operator prompt 0
("Fetch, extract & spec the design handoff") with this handoff — use variant 0-C for a Claude
Design bundle/URL, or 0-G for Gemini HTML. For a Claude Design URL, download it with
`curl -L "<url>" -o /tmp/claude-design.tar.gz` first — never WebFetch the binary:

<PASTE the path to the downloaded .tar.gz/.zip, or the Claude Design URL, or the Gemini HTML path/link>

Write one docs/design/<page>.md per page from
docs/astro-sanity/templates/design-spec.template.md (including the wireframe and the
"Blocks used" table), plus docs/design/_index.md, and initialize
docs/astro-sanity/BUILD-STATE.md from the BUILD-STATE template. Do NOT scaffold yet.
When finished, list the page specs you wrote.
```

**WAIT:** Claude ingests the handoff (a Claude tarball, or the Gemini HTML) and writes the spec files.

✅ **CHECK:** open `docs/design/_index.md` — every page of the site is listed. Open one page
spec — it has a wireframe and a "Blocks used" table. `docs/astro-sanity/BUILD-STATE.md` exists.

→ _Saved to `BUILD-STATE.md`; the build continues automatically (no gate here)._

## Phase 0 · Scaffold the project

**PASTE:**

```
Read docs/astro-sanity/BUILD-STATE.md and docs/astro-sanity/master-prompt.md. Execute
Operator prompt 1 (Scaffold) on the latest Astro major, and Operator prompt 2 (declare the
page types) using the pages listed in docs/design/_index.md. Make a plan first, then build
the empty scaffold — no content yet. Update BUILD-STATE.md when done.
```

✅ **CHECK:** tell Claude:
> `Run npx astro check, then start the dev server, and tell me the result.`

When Claude says the dev server is running, open **http://localhost:4321** in your browser —
you should see a blank scaffold load with no error screen. (Claude reports the `astro check`
result; you don't run anything yourself.)

→ _Saved to `BUILD-STATE.md`; the build continues automatically (no gate here)._

## Phase 1 · Create the Sanity project

**PASTE:**

```
Read docs/astro-sanity/BUILD-STATE.md and docs/astro-sanity/master-prompt.md. Execute the
PROVISIONING part of Operator prompt 6: create the Sanity project via the Sanity MCP, add CORS
for http://localhost:4321, https://<client-domain>, and https://*.vercel.app, write .env, and
commit the projectId to astro.config.mjs. Then stop. Update BUILD-STATE.md with the projectId.
```

⚠️ **If Claude says it can't reach Sanity tools:** the Sanity MCP isn't connected in this
project. Either connect it, or create the project yourself at
[sanity.io/manage](https://www.sanity.io/manage) and paste the **projectId** to Claude so it
can continue.

✅ **CHECK:** `BUILD-STATE.md` shows a real Sanity projectId; a `.env` file exists (and is
git-ignored).

→ _Saved to `BUILD-STATE.md`; the build continues automatically (no gate here)._

## Phase 2 · Design system + the block library

**PASTE:**

```
Read docs/astro-sanity/BUILD-STATE.md, docs/astro-sanity/master-prompt.md, and ALL files in
docs/design/. Execute Operator prompt 3 (port the design tokens into src/styles/global.css)
and the SCHEMA-MODELLING part of Operator prompt 6.

Build the BLOCK LIBRARY: take the deduplicated union of the "Blocks used" tables across every
page spec — same section on two pages means ONE block, not two. Create one object schema per
block under sanity/schemas/blocks/, the pageBuilder array (with insert-menu grid previews),
the generic page document, siteSettings, and the collections. Singleton pages (home, contact,
blog overview) are page docs pinned in structure.ts; their body is pageBuilder[]. List the
final block library. Update BUILD-STATE.md.
```

✅ **CHECK:** ask Claude: *"List every block type and confirm none are duplicates."* The list
should match the sections in your design with no near-identical blocks.

🚦 **GATE 1 — Plan & scope.** `/build-site` stops here and shows you the page list + block library
before building components. Approve or name changes.

## Phase 3 · Build the blocks, wire the pages, seed content, screenshots

This is the biggest phase. `/build-site` handles it by dispatching sub-agents (and, for larger
sites, building pages in batches) so context stays fresh — you don't manage any of that.

**PASTE (3a — block components + page routes):**

```
Read docs/astro-sanity/BUILD-STATE.md and the docs/design/*.md specs. Execute Operator prompts
3–4: build one component per block type in src/components/blocks/ plus the single
PageBuilder.astro, and create the page routes that fetch their page doc and render
<PageBuilder>. Reuse ui/ primitives across blocks; never copy a block. For EACH page, after
building it, run Operator prompt 5 (the after-every-page control prompt) and fix anything it
flags. Update BUILD-STATE.md per page.
```

✅ **CHECK:** ask Claude `Make sure the dev server is running.`, then open
**http://localhost:4321** and click through every page. Layout matches the design (content can
still be placeholder at this point).

**PASTE (3b — queries, types, seed real content & images):**

```
Read BUILD-STATE.md. Execute the wiring + seeding part of Operator prompt 6: write the GROQ
pageBuilder projection in src/lib/queries.ts, the types, then scripts/upload-assets.mjs and
scripts/seed.mjs. Run `node scripts/upload-assets.mjs && node scripts/seed.mjs` so seeded page
docs reference real Sanity asset IDs. Then delete /public/assets/. Verify with
`npm run audit:parity` and `npm run audit:images`. Update BUILD-STATE.md.
```

✅ **CHECK:** reload **http://localhost:4321** — real text and images now appear, pulled from
Sanity. Confirm Claude reported that `npm run audit:parity` and `npm run audit:images` both
passed (it runs them; you just read the result).

**PASTE (3c — Studio insert-menu screenshots):**

```
Read BUILD-STATE.md. Run Operator prompt 6b: execute the playbook at
docs/astro-sanity/templates/page-builder-previews.prompt.md to generate
public/block-previews/<type>.jpg for every block and wire `npm run screenshots:blocks`.
Update BUILD-STATE.md.
```

✅ **CHECK:** open `/studio`, edit a page, open the "add block" insert menu, switch to **grid**
view — each block shows a real screenshot.

🚦 **GATE 2 — Design review (visual, the key gate).** `/build-site` stops here, serves the site at
**http://localhost:4321** and the **/dev/block-gallery**, and waits for you to compare against the
design. Approve, or list changes — it applies them and re-shows until you're happy.

## Phase 4 · Production hardening

**PASTE:**

```
Read docs/astro-sanity/BUILD-STATE.md and docs/astro-sanity/master-prompt.md. Execute Operator
prompt 7 (production hardening): forms + /api endpoint, vercel.json security headers, SEO &
JSON-LD, icons/manifest/OG, image optimization, analytics + GTM + the CMP snippet placeholder.
Drive sub-agents in parallel where files don't overlap. Update BUILD-STATE.md.
```

✅ **CHECK:** tell Claude `Run npx astro build and confirm it succeeds.` — read back its result.

→ _Saved to `BUILD-STATE.md`; the build continues automatically (no gate here)._

## Phase 5 · Project docs

**PASTE:**

```
Read BUILD-STATE.md. Execute Operator prompt 8: produce/refresh
docs/astro-sanity/{README,livegang-checklist,master-prompt,verification-prompt}.md for THIS
project. Update BUILD-STATE.md.
```

→ _Saved to `BUILD-STATE.md`; the build continues automatically (no gate here)._

## Phase 6 · Verify until green (autonomous loop)

`/build-site` runs the audits + an independent review subagent in a loop, **fixing until
everything passes** (`npm run audit` clean, `astro check` 0 errors, `astro build` succeeds, and
the review of `verification-prompt.md` returns 0 ❌ / 0 🟡), or it stops after 15 iterations and
reports what remains. No action needed from you — it self-corrects.

🚦 **GATE 3 — Launch sign-off.** When the loop ends green, `/build-site` posts a summary and
**stops before any deploy**. `BUILD-STATE.md` → "Last verification result" shows 0 ❌ / 0 🟡. Read
the summary, then go to **Part C** to launch — the build never deploys on its own.

> If you ever need to run just this loop by hand (recovery), the equivalent is the `/goal` command:
> `/goal npm run audit exits 0, astro check 0 errors, astro build succeeds, and a fresh review of docs/astro-sanity/verification-prompt.md returns zero FAIL and zero PARTIAL. Re-run the commands each turn and paste output. Stop after 15 turns.`

---

# PART C — Going live

The code is done; launch is a separate checklist (mostly manual: staging QA, DNS, SEO tools).

1. Open `docs/astro-sanity/livegang-checklist.md`.
2. Work **§2 Functional QA** on a staging deploy, then **§3 pre-livegang conditions**.
3. Use **§4** (new domain) or **§5** (replacing an existing site — set up the 301 redirects!).
4. Do the **§6** 48-hour monitoring. Keep **§7** (rollback) handy.

Do **not** go live with any **Never List (§1.14, items A99–A112)** item failing — those are
automatic blockers.

---

# Troubleshooting & golden rules

**Golden rules**
- **One command, three gates.** Run `/build-site <url>` and let it work; you only act at the
  scope check, the visual design review, and launch sign-off.
- **At the design gate, be specific.** Vague "make it nicer" wastes a loop; "the hero heading is
  too small and the testimonials should be a 3-column grid" gets fixed in one pass.
- **Trust the files.** If a run ever seems confused, tell Claude: *"Re-read BUILD-STATE.md and the
  docs/design specs."* That reloads the plan. To resume a stuck run, paste the relevant phase's
  prompt from Part B.

**Common issues**
- *At the design gate the build looks nothing like the Claude design* → Phase −1 almost certainly
  didn't ingest the handoff: the design URL is a **binary tarball** that `WebFetch` can't read, so
  the agent built from a guess. Check `src/styles/global.css` + a `docs/design/*.md` — if the
  colors/fonts/copy are generic, that's it. Fix: **download the bundle to a file**
  (`curl -L "<url>" -o claude-design.tar.gz`), then re-run Phase −1 from the local file (extract,
  re-read, rewrite `docs/design/*.md`, re-port `colors_and_type.css` → `global.css`), and rebuild.
- *Claude keeps asking me to verify every command/tool* → the default is `bypassPermissions`
  (zero prompts), so if you're still being asked, almost always the **`claude` session started
  before `.claude/settings.json` existed** — settings load at launch. Fix: exit and restart
  `claude`, then check `/status`. (If you switched to `acceptEdits`, prompts on execute/deploy
  steps are expected — see **A4**.) Your three gates fire in every mode.
- *`/goal` says "command not found" or does nothing* → version < 2.1.139 (check with `/status`),
  or you didn't accept the trust dialog. Fix: in the terminal run
  `npm install -g @anthropic-ai/claude-code@latest`, start `claude` again, accept the dialog.
- *The playbook clone fails* → usually auth or a bad tag. Check `gh auth status` (you need read
  access to the private repo), confirm the `<TAG>` exists (`git ls-remote --tags <repo-url>`), and
  retry the `gh repo clone` form in A5. The build is reproducible against whatever tag you cloned —
  it's recorded in `BUILD-STATE.md`.
- *Claude can't create the Sanity project* → Sanity MCP not connected. Provision manually at
  sanity.io/manage and hand Claude the projectId.
- *Images don't show / `audit:images` fails* → an image isn't going through `sanityImageUrl()`,
  or a doc `_id` has a dot in it (dotted IDs are hidden from anonymous queries — must use
  dashes). Tell Claude to fix and re-seed.
- *Two components look the same* → that's a duplication bug. Tell Claude:
  *"Merge these into one block with a `variant` field"* (it's a Never-List item, A109b).
- *Claude edited the wrong thing* → press **Esc** to interrupt, or use `/rewind` to step back.

**Where everything lives**
| File | What it is |
| --- | --- |
| `.claude/commands/build-site.md` | The one-command orchestrator (`/build-site <url>`). |
| `.claude/settings.json` | Permissions that keep the build from nagging you. |
| `docs/astro-sanity/master-prompt.md` | The full build instructions Claude follows. |
| `docs/astro-sanity/verification-prompt.md` | The audit the Phase 6 reviewer runs. |
| `docs/astro-sanity/livegang-checklist.md` | The go-live checklist (Part C). |
| `docs/design/*.md` | Per-page design specs (written in Phase −1). |
| `docs/astro-sanity/BUILD-STATE.md` | The progress ledger (updated every phase). |
| `CLAUDE.md` | The always-on rules (loaded automatically every session). |
