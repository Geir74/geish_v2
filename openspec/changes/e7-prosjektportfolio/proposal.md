# E7 – Prosjektportfolio

## Why

Forsiden har `ProjectsRow` med fem cards hentet fra `projects`-slicen i
`src/content/locales/no.ts`. Den gjør én jobb i dag: viser navn, beskrivelse,
status og en tag. Den har ingen vei videre – ingen dybde, ingen diskusjon,
ingen egen side.

Geir vil at portfolioen skal dekke **alt han driver med**, ikke bare
subdomener og apper. Utekjøkken, hjemmelab, restaurering, hagebruk hører
inn ved siden av surdeig og Reik. Samtidig skal portfolioen **ikke** være
bloggposter forkledd som prosjekter: cardet er inngangen, med kort info,
status, eventuelt bilde, og lenker videre til bloggposter og Stua-tråd.

To koblinger finnes allerede og skal brukes, ikke bygges på nytt:
`stua_threads.source_slug` (generisk, NULL UNIQUE) og `aggregateTags()`
i blog-capability.

## What Changes

**Ny capability `projects`:**
- Prosjektdata flyttes ut av `projects`-slicen til en egen typed innholdsfil
  med rikere felt: `slug`, `name`, `desc`, `status`, `tag`, valgfritt
  `href`, `image`, `stuaRoom`.
- Ny rute `/prosjekter` som viser full portfolio. Forsidens `ProjectsRow`
  blir et utdrag som lenker dit.
- Hvert card lenker til (a) bloggposter med matchende tag, (b) Stua-rom eller
  -tråd for prosjektet, (c) selve prosjektet hvis det har en URL.

**Endring i `blog`:**
- Ny rute `/blogg/tag/[tag]` som lister poster for én tag. Dette finnes ikke
  i dag – `aggregateTags()` produserer counts til sidebaren, men det er ingen
  side å lenke til. Uten den har prosjekt-cardet ingen blogg-destinasjon.
- **Tag-normalisering.** Prosjekt-tags er i dag skrevet med hash (`#brød`,
  `#hund`), bloggpost-frontmatter uten (`tag: hund`). De matcher ikke slik de
  står. Normaliseres til hash-løs, lowercase slug-form i begge ender.

**Endring i `homepage`:**
- `projects`-slicen fjernes fra `no.ts`-dictionary; `ProjectsRow` leser fra
  projects-capability (samme mønster som `BlogStrip` → blog-capability).
- `ProjectsRow` får «Se alle»-lenke til `/prosjekter`.

## Impact

- **Berørte capabilities:** `projects` (ny), `blog` (MODIFIED), `homepage` (MODIFIED), `navigation` (MODIFIED – lenke til /prosjekter)
- **Berørt kode:** `src/content/locales/no.ts`, `src/content/i18n.ts` (Dictionary-type), `src/components/forside/ProjectsRow/`, `src/app/prosjekter/` (ny), `src/app/blogg/tag/[tag]/` (ny), `src/lib/projects/` (ny), `src/lib/blog/aggregate.ts`
- **Ingen DB-endring.** Stua-koblingen bruker eksisterende `source_slug` og seedede rom.
- **Ingen nye avhengigheter.**
- **Bakoverkompat:** `t().projects` forsvinner fra dictionary. Eneste leser er `ProjectsRow`, som endres i samme change. Homepage-spec sier i dag eksplisitt at `projects` MUST være i no.ts – den requirementen endres her.
