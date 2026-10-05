# projects Specification

## ADDED Requirements

### Requirement: Typed prosjektdata i egen innholdsfil

Prosjektdata SHALL ligge i `src/content/projects.ts` som et `as const`-array,
ikke i `no.ts`-dictionary. Hvert prosjekt MUST ha `slug` (hash-løs lowercase,
unik), `name`, `desc`, `status` og `tag`. Feltene `href`, `image` og
`stuaRoom` MUST være valgfrie (`string | null`).

`tag` MUST lagres hash-løst og lowercase (`"brød"`, ikke `"#brød"`) slik at
den matcher bloggpost-frontmatter direkte. Hash er presentasjon og legges på
i rendring.

Modulen MUST eksportere `getAllProjects()` som returnerer prosjektene i
definert rekkefølge, og typen `Project`.

#### Scenario: typo i feltnavn fanges på compile time
- **WHEN** et prosjekt-objekt får et felt som ikke finnes i `Project`-typen
- **THEN** `npm run build` feiler med TypeScript-feil før deploy

#### Scenario: tag er hash-løs
- **WHEN** `getAllProjects()` kalles
- **THEN** ingen `tag`-verdi begynner med `#`, og alle er lowercase

#### Scenario: valgfrie felt kan være null
- **WHEN** et prosjekt uten URL, bilde og Stua-rom defineres
- **THEN** typen validerer, og `href`, `image`, `stuaRoom` er `null`

### Requirement: Rute /prosjekter viser full portfolio

Ruten `/prosjekter` SHALL rendre alle prosjekter fra `getAllProjects()` som
cards. Hvert card MUST vise `name`, `desc` og `StatusBadge`. Cardet MUST vise
`image` når feltet er satt, og rendre uten bildeområde når det er `null`.

Siden SHALL være statisk generert (SSG), uten runtime-datakilde.

#### Scenario: alle prosjekter rendres
- **WHEN** GET sendes til `/prosjekter`
- **THEN** responsen er 200 og inneholder `name` for hvert prosjekt i `getAllProjects()`

#### Scenario: prosjekt uten bilde rendrer uten bildeområde
- **WHEN** et prosjekt har `image: null`
- **THEN** cardet rendres uten `<img>`/`next/image` og uten tom bildeplassholder

#### Scenario: tom portfolio returnerer null
- **WHEN** `getAllProjects()` returnerer tom liste
- **THEN** seksjonen returnerer `null` i stedet for en tom ramme

### Requirement: Card lenker videre til blogg, Stua og prosjektet selv

Hvert prosjekt-card SHALL eksponere inntil tre utganger:

- **Bloggposter:** lenke til `/blogg/tag/<tag>` MUST vises når minst én
  publisert post har samme `tag`. Den MUST skjules når ingen post matcher.
- **Stua:** lenke til `/stua/<stuaRoom>` MUST vises når `stuaRoom` er satt,
  og skjules når den er `null`.
- **Prosjektet:** når `href` er satt MUST cardet lenke dit – ekstern `<a>` med
  `rel="noopener noreferrer"` for `http(s)`, `next/link` for intern path.
  Når `href` er `null` MUST cardet rendres uten lenke-wrapper.

#### Scenario: prosjekt med poster viser blogg-lenke
- **WHEN** et prosjekt har `tag: "hund"` og minst én publisert post har `tag: hund`
- **THEN** cardet inneholder en lenke til `/blogg/tag/hund`

#### Scenario: prosjekt uten poster skjuler blogg-lenke
- **WHEN** ingen publisert post har prosjektets `tag`
- **THEN** cardet inneholder ingen `/blogg/tag/`-lenke

#### Scenario: prosjekt uten Stua-rom skjuler Stua-lenke
- **WHEN** `stuaRoom` er `null`
- **THEN** cardet inneholder ingen `/stua/`-lenke

#### Scenario: ekstern href får noopener
- **WHEN** `href` starter med `http`
- **THEN** lenken er en `<a>` med `rel="noopener noreferrer"`

### Requirement: Statusverdier dekker ikke-programvareprosjekter

`StatusBadge` SHALL utvides fra `"live" | "wip" | "idea"` til å også omfatte
`"ferdig"` og `"pause"`, med tekstetiketter `FERDIG` og `PAUSE`.

Regelen «status med ord, ikke emoji» MUST bevares – ingen emoji i etikettene.

#### Scenario: nye statuser rendrer som ord
- **WHEN** `StatusBadge` får `status="ferdig"` eller `status="pause"`
- **THEN** badgen viser `FERDIG` respektivt `PAUSE`, uten emoji

#### Scenario: eksisterende statuser uendret
- **WHEN** `StatusBadge` får `status="live"`, `"wip"` eller `"idea"`
- **THEN** etikettene er fortsatt `LIVE`, `WIP`, `IDÉ`
