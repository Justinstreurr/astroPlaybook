# SETUP — deze playbook draaien vanaf je eigen account

Deze repo is een **zelfstandige kopie** van `schurq-dave/astro-sanity-playbook`, met de
Google Docs-procesdocumenten erbij in `process-docs/`. Doel: de Werkwijze volledig kunnen
uitvoeren op een laptop zonder toegang tot het originele GitHub-account of de Drive.

Samengesteld op 2026-07-15. Git-historie en de originele tag `v1.0.0` zijn intact; de
procesdocumenten zitten in een extra commit met tag `v1.1.0`.

---

## 1. Deze repo pushen naar je eigen account

```bash
cd bundle
git remote set-url origin https://github.com/Justinstreurr/astroPlaybook.git
git push -u origin main
git push origin --tags        # ZONDER dit werkt de bootstrap-prompt niet
```

Maak de repo eerst **leeg** aan op GitHub (geen README/.gitignore/licentie — anders conflicteert
de push). **Vergeet `--tags` niet** — de hele bootstrap hangt op het klonen van een tag; zonder
tags faalt `git clone --branch v1.1.0` meteen.

Log op die laptop in als `Justinstreurr` (`gh auth login`), niet als `schurq-dave` — dat account
heeft geen push-rechten op `astroPlaybook`.

## 2. Wat je op de andere laptop installeert

| Nodig | Check |
| --- | --- |
| Node 18+ | `node --version` |
| Git | `git --version` |
| GitHub CLI | `gh auth login` — nodig als je de repo privé maakt |
| Cursor | met Claude-login |
| Claude Code ≥ 2.1.139 | `claude` starten, `/status` |

## 3. Accounts die je zelf aanmaakt

- **Sanity** — je maakt het project tijdens de build aan (build-fase 1). `npx sanity@latest login`.
- **Vercel** — voor staging/productie deploys. `vercel login`.
- **CMP** — Cookiebot, Osano óf CookieYes. Harde ground rule uit de Werkwijze: altijd een
  third-party consent banner, laadt vóór GTM, Consent Mode v2. Nodig bij livegang, niet bij de build.
- **GTM / GA4** — voor `PUBLIC_GTM_ID` (build-fase 4).
- **DNS / registrar** — pas bij livegang (fase 5: 301-mapping vóór de DNS-switch).

Alleen Node, Git, Cursor, Claude Code en een Sanity-account heb je nodig om te kúnnen bouwen.
De rest speelt pas bij hardening en livegang.

## 4. De bootstrap-prompt — AANGEPAST

> **Let op:** `process-docs/website-development-werkwijze.docx` bevat de originele
> bootstrap-prompt die naar `schurq-dave/astro-sanity-playbook` en tag `v1.0.0` wijst. Vanaf
> je eigen account klopt dat niet meer. Gebruik onderstaande versie — dat is de enige
> inhoudelijke afwijking van de Werkwijze.

Plak dit in Claude Code, in een verse projectmap (**geen spaties in de mapnaam**):

```
Clone the playbook into this project at a pinned tag:

  git clone --depth 1 --branch v1.1.0 https://github.com/Justinstreurr/astroPlaybook.git docs/astro-sanity

  rm -rf docs/astro-sanity/.git

(If private and the clone fails on auth, use: gh repo clone Justinstreurr/astroPlaybook docs/astro-sanity -- --depth 1 --branch v1.1.0.)

Confirm docs/astro-sanity/master-prompt.md and docs/astro-sanity/templates/ exist. Record tag v1.1.0 + commit SHA in docs/astro-sanity/BUILD-STATE.md.

Then create CLAUDE.md in the project root: build strictly per docs/astro-sanity/master-prompt.md — STANDING RULES + NEVER list; page-builder architecture (one component per block in src/components/blocks/, single PageBuilder.astro, zero duplication, variants via a field); singleton pages still use pageBuilder[]; latest Astro major; all visible content from Sanity; at the START of every phase read BUILD-STATE.md + the relevant docs/design/*.md, at the END update BUILD-STATE.md.

Also install the automation: copy docs/astro-sanity/templates/settings.json to .claude/settings.json and docs/astro-sanity/templates/build-site.command.md to .claude/commands/build-site.md. Show me CLAUDE.md and confirm the .claude files are in place.
```

Daarna: **claude afsluiten en opnieuw starten** (permissies laden bij sessiestart), en dan
`/build-site <handoff>`. De rest van de Werkwijze klopt ongewijzigd.

## 5. Versiebeheer

Deze repo is nu jouw bron van waarheid. Bug of verbetering? Pas de repo aan en tag een
nieuwe release (`v1.2.0`, …); bewerk **nooit** de gepinde kopie in `docs/astro-sanity/` van
een project. De tag in `BUILD-STATE.md` is wat een build reproduceerbaar maakt.

Loopt het origineel later door? Haal wijzigingen op met:

```bash
git remote add upstream https://github.com/schurq-dave/astro-sanity-playbook.git
git fetch upstream --tags
```

## 6. Wat er niet in zit

- **CMS-handleiding Sanity** — staat in het Proceshandboek als *"Nog te maken"*. Bestaat niet.
- **GTM / GA4 Developer Guide** — staat in de bijlagen-tabel maar is niet in Drive gevonden.

Zie `process-docs/INDEX.md` voor het volledige overzicht en de links naar de originelen.
