# E7 – Prosjektportfolio: oppgaver

## 0. Avklaring før kode (blokkerende)
- [ ] 0.1 D1: utvide `StatusBadge.Status` med `ferdig` + `pause`? (design.md)
- [ ] 0.2 D2: Stua-kobling – valgfritt `stuaRoom` (forslag), ett rom per
      prosjekt, eller fallback til `annet`? (design.md)
- [ ] 0.3 Geir lister prosjektene portfolioen skal inneholde, med status og tag
      (i dag fem software-cards; skal utvides til «alt jeg driver med»)

## 1. Datamodell og innhold
- [ ] 1.1 `src/content/projects.ts`: `Project`-type + `as const`-array +
      `getAllProjects()`. Felt: `slug`, `name`, `desc`, `status`, `tag`,
      `href?`, `image?`, `stuaRoom?`
- [ ] 1.2 Port de fem eksisterende prosjektene fra `no.ts`, normaliser tags
      hash-løst (`#brød` → `brød`) og sett `slug`
- [ ] 1.3 Legg inn prosjektene fra 0.3 med `stuaRoom` der rom finnes
      (`geish-no`, `reik-no`), ellers `null`

## 2. Design-system
- [ ] 2.1 Utvid `Status` + `LABELS` i `StatusBadge` per D1. Behold
      «ord, ikke emoji». Oppdater styleguide-siden med nye varianter
- [ ] 2.2 CSS for nye `data-status`-verdier

## 3. Blog-capability
- [ ] 3.1 `getPostsByTag(tag)` + `getAllTags()` i `src/lib/blog/`, hash-løs
      case-insensitiv matching, draft filtrert bort
- [ ] 3.2 Normaliser tag i `aggregateTags()` slik at sidebar og arkivrute
      bruker samme form
- [ ] 3.3 Rute `src/app/blogg/tag/[tag]/page.tsx` + `generateStaticParams()`
      fra `getAllTags()`. Ukjent tag → `notFound()`
- [ ] 3.4 Responsiv sjekk per `RESPONSIVE.md` (320/380/600/768/1280)

## 4. Prosjektrute
- [ ] 4.1 `src/app/prosjekter/page.tsx` – SSG, alle prosjekter, `StatusBadge`
- [ ] 4.2 Card-komponent med tre utganger: blogg-tag (kun ved treff),
      Stua-rom (kun når satt), prosjekt-href (ekstern/intern/ingen)
- [ ] 4.3 Bilde via `next/image` når `image` er satt; ingen plassholder ellers
- [ ] 4.4 Tom-tilstand: ingen prosjekter → `null`
- [ ] 4.5 Responsiv sjekk per `RESPONSIVE.md`

## 5. Forside og navigasjon
- [ ] 5.1 `ProjectsRow` leser `getAllProjects()`, utdrag på fem, «se alle»-lenke
- [ ] 5.2 Fjern `projects` fra `no.ts` + `Dictionary`; verifiser at ingen annen
      leser finnes (`grep -rn "t().projects"`)
- [ ] 5.3 Legg `/prosjekter` i global nav (navigation-capability)
- [ ] 5.4 Verifiser at forsidens 13 seksjoner fortsatt rendrer (homepage-spec)

## 6. Bilder
- [ ] 6.1 Kjør prosjektbilder gjennom `tools/imgproc/webimg.js` → WebP,
      EXIF/GPS strippet, til `public/prosjekter/<slug>/`

## 7. Verifisering
- [ ] 7.1 `npm run lint` + `npm run build` grønt
- [ ] 7.2 `openspec validate e7-prosjektportfolio --strict`
- [ ] 7.3 Manuell test: card uten bilde, uten Stua-rom, uten poster, uten href
- [ ] 7.4 Manuell test: `/blogg/tag/<tag>` for eksisterende tag + ukjent tag (404)

## 8. Levering
- [ ] 8.1 PR fra `feature/e7-prosjektportfolio` mot `master`, CI grønn,
      Vercel preview-URL i PR-rapporten
- [ ] 8.2 Geir leser diff + preview og merger
- [ ] 8.3 Etter merge PÅ MASTER: `openspec archive e7-prosjektportfolio --yes`
