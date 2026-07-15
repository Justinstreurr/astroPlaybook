# Process docs — index

De menselijke procesdocumenten. Upstream leven deze in Google Docs (de playbook-README zegt:
"the human process docs live in Google Docs and only *link* here"); dit zijn geëxporteerde
kopieën, opgehaald op 2026-07-15, zodat het geheel zelfstandig werkt zonder Drive-toegang.

## Intern

| Bestand | Origineel in Drive | Rol |
| --- | --- | --- |
| `website-development-werkwijze.docx` | [Doc](https://docs.google.com/document/d/1jPdDEVSR1NVC4E-A7TOFt1kf8KSnfFYQ_T9GapQVtt8) | **Start hier.** Het enige operator-document — alle prompts inline (setup, `/build-site`, gates, recovery). Versie v4, gewijzigd 2026-07-07. |
| `website-development-process.docx` | [Doc](https://docs.google.com/document/d/1-NWOJUaGR8TljGrkOlzbkGkL75JZrAP1OnoPKF7TxMM) | Proceshandboek — wat/wanneer/wie. Versie v2.2. |
| `website-development-sop.docx` | [Doc](https://docs.google.com/document/d/1X63KNc_wdIReQT7zI4PvdcnxahwsxIx4V3QBg4CUCyk) | SOP — taken per rol. |

De rest van de interne referenties (`master-prompt.md`, `DEV-RUNBOOK.md`,
`verification-prompt.md`, `livegang-checklist.md`, `templates/`) staat in de root van deze repo.

## Klant

> **Scope:** deze vier komen uit de bijlagen-tabel van het **Proceshandboek**, niet uit de
> Werkwijze — die noemt ze nergens. Ze horen bij Sales/PM (🔵) in fase A/B, niet bij de
> Operator (🟣). Voor het uitvoeren van een build heb je ze niet nodig; ze staan hier omdat
> ze het klanttraject eromheen compleet maken.

| Bestand | Origineel in Drive | Rol |
| --- | --- | --- |
| `briefingtemplate.md` | [Sheet](https://docs.google.com/spreadsheets/d/1nQtIISWztWKqL2Mp3CnhDCQpIGv2iVNKpUt6HgnHnUE) | Intake-vragenlijst (Proceshandboek §4.1). Per klant dupliceren. |
| `email-template-onboarding-website.md` | [Doc](https://docs.google.com/document/d/1TKdf9pD3tjRKlyOpYse1xBqtLuBkRRe-zUJ7bbdZ-v0) | Verwachtingen, timeline, spelregels. Na verkoop. |
| `email-template-design-homepage.md` | [Doc](https://docs.google.com/document/d/1iJ9RQFUzKo4OREhdgh715aYCdwDegHS53wJQTtzWSBQ) | Onderbouwing + feedbackbullets homepage (taak B3). |
| `email-template-design-overige-paginas.md` | [Doc](https://docs.google.com/document/d/1WdVtaJDEjajPQzVP2JzDfR4PG7D3Kbiqx1RnZnV5Xgg) | Toelichting per pagina + feedbackbullets (taak B6). |

De klantdocumenten zijn als markdown geëxporteerd in plaats van als binair Office-bestand:
diffbaar in Git en direct te kopiëren naar een e-mail. De originelen blijven leidend als je
de opmaak nodig hebt — zie de links.

## Ontbreekt (bestaat nog niet)

Uit de bijlagen-tabel van het Proceshandboek:

- **CMS-handleiding Sanity** (Klant) — staat in het Proceshandboek expliciet als *"Nog te maken"*.
  De Werkwijze §5 en de SOP verwijzen er wél naar bij de client CMS-overdracht.
- **GTM / GA4 — Developer Guide** (Intern, tracking-implementatie) — staat in de bijlagen-tabel,
  maar is op 2026-07-15 nergens in Drive teruggevonden. Mogelijk nooit geschreven.

Beide zijn niet blokkerend voor een build; ze spelen pas bij livegang/oplevering.

## Niet meegenomen

- `website-team-onboarding` — [Doc](https://docs.google.com/document/d/1ncPKPCfDL2W7-qjTPbt-dT3qvEicAzcs1rrGYt4s3D4).
  Interne teamonboarding, staat niet in de bijlagen-tabel en is niet nodig om de Werkwijze uit
  te voeren.
- De losse kopieën van `master-prompt.md` / `DEV-RUNBOOK.md` / `README.md` die in Drive
  rondzwerven (17–18 juni). **Verouderd** — de playbook is sinds v2.2 van het proces naar Git
  verhuisd. Gebruik altijd deze repo, nooit die Drive-kopieën.
